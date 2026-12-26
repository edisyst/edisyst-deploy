# edisyst-deploy

Schema del flusso di deploy che uso per le mie applicazioni Laravel: dal push su GitHub all'applicazione online su un VPS gestito con Coolify, esposta tramite Cloudflare Tunnel.

I casi reali da cui è ricavata sono **iron-gym** e **scuola-guida**, due gestionali il cui codice applicativo non è pubblico. Qui ci sono soltanto i file che riguardano il rilascio, con nomi, domini e valori sostituiti da segnaposto. Non è un progetto da clonare ed eseguire: è la descrizione, con i file veri alla mano, di come porto online un'applicazione.

## Il flusso

```mermaid
flowchart LR
    push(["git push su demo"]) --> quality

    subgraph actions ["GitHub Actions"]
        quality["quality<br>Pest, PHPStan, Pint"] --> build["build<br>immagine Docker"]
        build --> deploy["deploy<br>webhook Coolify"]
    end

    build -->|push| ghcr[("GHCR")]
    deploy -->|"POST + token"| coolify

    subgraph vps ["VPS"]
        coolify["Coolify"] -->|"pull immagine"| app["app, worker,<br>scheduler, redis"]
        tunnel["cloudflared"] --> traefik["Traefik"] --> app
        app --> mysql[("MySQL condiviso")]
        app -->|"SMTP :587"| postfix["Postfix<br>firma DKIM"]
    end

    ghcr -.-> coolify
    utente(["utente"]) --> cf["Cloudflare"] --> tunnel
    postfix -->|"SMTP :25"| mx(["server di posta<br>dei destinatari"])
```

Se il grafo non viene visualizzato, [apri la versione immagine](docs/deploy-flow.png).

Un push sul branch `demo` avvia la pipeline GitHub Actions ([`app/.github/workflows/deploy.yml`](app/.github/workflows/deploy.yml)), fatta di tre job in sequenza. `quality` ripete i controlli della CI: test Pest su MySQL e Redis veri, analisi statica con PHPStan, stile del codice con Pint. `build` costruisce l'immagine Docker e la pubblica su GitHub Container Registry. `deploy` chiama il webhook di Coolify. Se un job fallisce i successivi non partono, quindi online finisce solo codice che ha superato tutti i controlli.

In Coolify l'auto-deploy è spento: il rilascio parte solo dalla pipeline. Il server non builda nulla, scarica l'immagine già pronta e ricrea i servizi.

## Sul server

Il VPS ospita Coolify e più applicazioni, ognuna su un proprio sottodominio. Le risorse sono divise in due tipi di progetto Coolify.

Il progetto **infra** è condiviso da tutte le applicazioni. Tre servizi sono risorse one-click di Coolify: MySQL, un'unica istanza con un database e un utente dedicati per ciascuna applicazione; phpMyAdmin per l'amministrazione; cloudflared per il tunnel. Il quarto, il relay SMTP, è una risorsa Docker Compose scritta a mano ([`coolify/infra/smtp-relay.yaml`](coolify/infra/smtp-relay.yaml)), descritta nella sezione sulla posta.

Ogni applicazione ha poi il suo progetto, con una risorsa Docker Compose di quattro servizi ([`coolify/compose.yaml`](coolify/compose.yaml)). `app` risponde alle richieste web, `worker` esegue i job in coda, `scheduler` le attività pianificate, `redis` fa da cache, store delle sessioni e backend delle code. I primi tre usano la stessa immagine con un comando diverso. Per raggiungere il MySQL del progetto infra si agganciano alla rete `coolify`, creata da Coolify all'installazione.

Il traffico web non arriva direttamente al VPS: i sottodomini delle applicazioni puntano al tunnel Cloudflare, cloudflared inoltra le richieste al proxy di Coolify (Traefik) e da lì al container. Per questo l'IP del server non compare nei loro record DNS; è pubblico solo per la posta, come spiegato sotto.

## Posta in uscita

Tutte le applicazioni spediscono la posta attraverso un unico relay Postfix nel progetto infra, con l'immagine `boky/postfix`: invia e basta, non ha caselle e non riceve. Il compose non pubblica nessuna porta sull'host, e il relay è agganciato alla rete `coolify` come le applicazioni.

Una mail fa questo percorso. L'applicazione si collega a Postfix sulla porta 587 attraverso la rete `coolify`, senza credenziali: Postfix accetta solo connessioni dalle reti elencate in `POSTFIX_mynetworks` (il container stesso e la subnet della rete `coolify`) e solo mittenti del dominio `mail.example.com`. rspamd, dentro lo stesso container, firma il messaggio con la chiave DKIM. Postfix cerca il server di posta del destinatario e glielo consegna direttamente sulla porta 25, uscendo in IPv4. Il server del destinatario controlla SPF, DKIM e DMARC sul DNS e confronta il reverse DNS dell'IP con il nome dichiarato da Postfix.

Il tunnel non entra in gioco, perché gestisce solo il traffico HTTP in entrata: per la posta Cloudflare fa solo da DNS. I record sono tutti sul sottodominio `mail.example.com`, in modalità DNS only:

| Tipo | Nome | Contenuto |
|---|---|---|
| A | `mail` | IPv4 del VPS |
| TXT | `mail` | `v=spf1 ip4:<IPv4 del VPS> -all` |
| TXT | `mail._domainkey.mail` | parte pubblica della chiave DKIM generata dal container |
| TXT | `_dmarc.mail` | `v=DMARC1; p=none` |

Fuori da Cloudflare servono altre due cose, entrambe dal pannello del provider: il reverse DNS dell'IPv4 impostato su `mail.example.com` e lo sblocco della porta 25 in uscita, che il firewall del provider blocca di default.

Il mittente è un sottodominio dedicato e non quello di un'applicazione. I sottodomini delle applicazioni puntano al tunnel, e su quei nomi non si può aggiungere il record TXT di SPF. In più, con un solo dominio mittente bastano un solo SPF, una sola chiave DKIM e un solo DMARC per tutte le applicazioni.

Alcune impostazioni del compose vengono da problemi incontrati durante la configurazione. `POSTFIX_inet_protocols: ipv4` serve perché la rete `coolify` ha anche IPv6, che non ha reverse DNS né SPF, e Gmail rifiuta i messaggi in arrivo da lì. `POSTFIX_smtpd_tls_security_level: none` toglie lo STARTTLS verso le applicazioni: il traffico resta sulla rete interna, e altrimenti Symfony Mailer rifiuterebbe il certificato self-signed di Postfix. Verso i destinatari il TLS resta attivo. Il file `dkim_signing.conf` montato con `use_esld = false` impedisce a rspamd di ridurre `mail.example.com` al dominio padre, dove non troverebbe la chiave e non firmerebbe. La chiave DKIM sta in un volume, così sopravvive ai redeploy.

Il compromesso è che record A e reverse DNS rendono pubblico l'IP del VPS, che per il traffico web resta dietro il tunnel. Per questo la porta 587 non va mai pubblicata né instradata nel tunnel: Postfix accetta senza password tutto quello che arriva dalle reti fidate, ed esposto diventerebbe un open relay. Docker scavalca `ufw` per le porte pubblicate, quindi l'unica garanzia è non pubblicarle.

## Struttura del repository

```
edisyst-deploy/
├── app/                          # file che vivono nel repository dell'applicazione
│   ├── .github/workflows/
│   │   └── deploy.yml            # pipeline quality -> build -> deploy
│   ├── docker/production/
│   │   ├── Dockerfile            # multi-stage: asset Vite, dipendenze Composer, runtime FrankenPHP
│   │   ├── entrypoint.sh         # attesa del DB, migration, cache di Laravel
│   │   └── opcache.ini
│   ├── .dockerignore
│   └── .gitattributes
├── coolify/                      # configurazione lato Coolify
│   ├── compose.yaml              # risorsa Docker Compose dell'applicazione
│   ├── .env.example              # variabili da impostare in Coolify
│   └── infra/
│       └── smtp-relay.yaml       # relay Postfix condiviso del progetto infra
└── docs/
    └── deploy-flow.png           # versione immagine del grafo
```

Il workflow sta in `app/.github/workflows/` e non nella root proprio perché GitHub esegue solo i workflow della root: qui resta un file da leggere.

## Scelte

**L'immagine si costruisce in CI.** Asset front-end e dipendenze Composer si buildano sui runner GitHub, con la cache di BuildKit; il VPS si limita a scaricare l'immagine. A ogni build viene riscaricata anche l'immagine base (`pull: true`), così gli aggiornamenti di PHP e Debian entrano senza interventi manuali.

**Un'immagine, tre ruoli.** app, worker e scheduler partono dalla stessa immagine. Le migration le esegue solo `app` (`RUN_MIGRATIONS=true`); worker e scheduler aspettano che `app` risulti healthy, così non lavorano mai su uno schema a metà.

**Cache di Laravel all'avvio, non in build.** Le variabili d'ambiente arrivano da Coolify solo quando il container parte, quindi `config:cache`, `route:cache`, `view:cache` ed `event:cache` girano nell'entrypoint. Prima l'entrypoint aspetta che MySQL risponda e a ogni tentativo fallito stampa l'ultima riga dell'errore: un "connection refused" durante l'avvio si distingue subito da una password sbagliata.

**Healthcheck senza curl.** Il controllo su `/up` usa PHP, che nell'immagine c'è sempre.

**Laravel dietro il tunnel.** Tra il client e l'applicazione ci sono cloudflared e Traefik, quindi Laravel deve fidarsi degli header `X-Forwarded-*`, ma solo quando arrivano da indirizzi di reti private. In `bootstrap/app.php`:

```php
->withMiddleware(function (Middleware $middleware): void {
    // Cloudflare Tunnel -> Traefik: fidati solo degli hop su reti private,
    // così isSecure() vede https e ip() restituisce l'IP reale del client
    $middleware->trustProxies(at: [
        '127.0.0.1',
        '10.0.0.0/8',
        '172.16.0.0/12',
        '192.168.0.0/16',
    ]);
})
```

**È una demo.** L'ambiente serve a mostrare l'applicazione ad altri sviluppatori: nell'immagine ci sono anche le dipendenze dev (i seeder usano Faker) e Redis non persiste su disco.

## Segreti

Nel repository non c'è nessun valore reale. I segreti della pipeline sono GitHub Actions secrets: `COOLIFY_WEBHOOK_URL` e `COOLIFY_TOKEN` per il deploy, mentre il push su GHCR usa il `GITHUB_TOKEN` del workflow. Quelli dell'applicazione, come `APP_KEY` e la password del database, sono variabili della risorsa in Coolify ([`coolify/.env.example`](coolify/.env.example)). Nel compose sono scritti come `${VAR:?}`: se una variabile manca, il deploy si ferma invece di avviare un container con un valore vuoto. La chiave privata DKIM non esce mai dal container del relay: viene generata al primo avvio nel volume `postfix-dkim`, e su Cloudflare si pubblica solo la parte pubblica.

## Una nuova applicazione

1. Copiare i file di `app/` nel repository dell'applicazione e adattare nomi ed estensioni PHP.
2. Creare database e utente dedicati sul MySQL del progetto infra.
3. Creare il progetto Coolify con la risorsa Docker Compose, impostare le variabili (compreso `MAIL_HOST`, il nome del container Postfix) e, con l'immagine privata, autenticare il server su GHCR.
4. Aggiungere il sottodominio al tunnel Cloudflare.
5. Creare in Coolify il token API e copiare token e deploy webhook nei secrets del repository.
6. Spegnere l'auto-deploy della risorsa e fare push sul branch `demo`.
