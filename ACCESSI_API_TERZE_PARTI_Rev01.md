# Casa Timò (homeBrain) — Accessi alle API di terze parti

**Revisione 1, 31/12/2026** — prima emissione. Complementare a `SPECIFICHE_Rev01.md`.

> ⚠️ **Il repository è pubblico: non scrivere valori reali in questo file.** Qui ci sono solo i nomi dei dati necessari e dove ottenerli. I valori vanno in `.env` (già escluso da git) e in un gestore di password.

## 1. Riepilogo

| Servizio | Dati necessari | Dove si ottengono | Integrazione nel codice |
|---|---|---|---|
| Viessmann (pompa di calore, VMC) | Email e password ViCare, Client ID | App ViCare + developer portal | ✅ pompa di calore; VMC ⬜ |
| Huawei, API cloud | Utente northbound, system code | Installatore o Huawei | ✅ scritta, richiede l'account |
| Huawei, Modbus locale | IP inverter, porta, unit ID | Router + app FusionSolar | ⬜ |
| Daikin Onecta | Client ID, Client Secret, redirect URI, refresh token | Developer portal Daikin | ⬜ |
| Gmail | Client ID, Client Secret, refresh token | Google Cloud Console | ⬜ |
| Claude API (lettura bollette) | API key | Console Anthropic | ⬜ |
| Gewiss (wallbox) | Nessuna chiave: URL del nostro server OCPP e identità della wallbox | Interfaccia della wallbox | ⬜ |
| Reolink (telecamere) | IP, utente e password di ogni camera | App Reolink | ⬜ da acquistare |
| Telegram (se scelto per i reminder) | Bot token, chat ID | @BotFather | ⬜ |
| Cloudflare Tunnel | Token del tunnel, dominio | Dashboard Cloudflare | ⬜ |

**Per usare ciò che esiste oggi bastano i tre dati Viessmann.**

## 2. Servizi già integrati

### 2.1 Viessmann

| Dato | Variabile |
|---|---|
| Email dell'account ViCare | `VIESSMANN_USER` |
| Password dell'account ViCare | `VIESSMANN_PASS` |
| Client ID | `VIESSMANN_CLIENT_ID` |

1. Accedi a <https://developer.viessmann-climatesolutions.com> con lo **stesso account** dell'app ViCare.
2. Crea un client con redirect URI esattamente `vicare://oauth-callback/everest` e reCAPTCHA disattivato: il sidecar accede senza browser.
3. Copia il Client ID in `.env`. Non serve un client secret (OAuth2 con PKCE).
4. Avvia `docker compose up viessmann-sidecar`. Il token viene ottenuto, salvato e rinnovato da solo.

| Parametro | Valore |
|---|---|
| Autorizzazione | `https://iam.viessmann-climatesolutions.com/idp/v3/authorize` |
| Token | `https://iam.viessmann-climatesolutions.com/idp/v3/token` |
| API | `https://api.viessmann-climatesolutions.com/iot/v2` |
| Scope | `IoT offline_access` |

Installazione, gateway e dispositivo vengono rilevati in automatico.

**Limite di chiamate.** Home Assistant riporta 120 chiamate ogni 10 minuti e **1.450 ogni 24 ore**, con blocco di 24 ore se superate; sul portale verifica il valore del tuo piano. Il sidecar fa 6 chiamate a ciclo: con i 300 s predefiniti sono circa **1.728 al giorno, oltre quel limite**. Valore consigliato: `VIESSMANN_POLL_INTERVAL=420` (circa 1.234 al giorno).

Se `VIESSMANN_CLIENT_ID` manca, Docker Compose usa `viessmann.vicare.android`, che non è un client registrato da te: imposta sempre il tuo.

### 2.2 Huawei FusionSolar, API cloud

| Dato | Variabile |
|---|---|
| Utente API northbound | `FUSIONSOLAR_USER` |
| System code (la password dell'utente API) | `FUSIONSOLAR_SYSCODE` |

- **Non sono le credenziali dell'app FusionSolar**: serve un utente API distinto.
- Lo crea un amministratore aziendale in *System → Company Management → Northbound Management*. Di norma va quindi chiesto all'**installatore**; in alternativa le guide indicano `eu_inverter_support@huawei.com`.
- Chiedi accesso all'impianto e ai dati in tempo reale di impianto, inverter, batteria e contatore.
- Base URL nel codice: `https://eu5.fusionsolar.huawei.com`. Se il tuo portale ha un altro prefisso, va cambiato in `sidecar-huawei/main.py`.
- Login: `POST /thirdData/login` con `userName` e `systemCode`. Limiti di frequenza severi e una sola sessione per utente.

## 3. Servizi da integrare

Le variabili di questa sezione sono **nomi proposti** (quelle Huawei e Reolink vengono dal README): il codice non le legge ancora.

### 3.1 Huawei, Modbus TCP locale — alternativa consigliata al cloud

| Dato | Variabile |
|---|---|
| IP dell'inverter o della chiavetta SDongle | `HUAWEI_INVERTER_HOST` |
| Porta: `6607` (firmware da dicembre 2021) o `502` (precedenti) | `HUAWEI_INVERTER_PORT` |
| Unit ID, di solito `1` | `HUAWEI_INVERTER_UNIT_ID` |

- Nessun account cloud. Riserva l'IP nel DHCP del router.
- Abilita Modbus TCP dall'app: *Impostazioni → Configurazione comunicazione → Parametri dongle → Modbus-TCP*, meglio limitato all'IP del mini PC.
- Può servire l'accesso **installatore**: chiedi all'installatore di abilitarlo.
- Un aggiornamento firmware può disattivarlo di nuovo.

### 3.2 Daikin Onecta

| Dato | Variabile proposta |
|---|---|
| Client ID | `DAIKIN_CLIENT_ID` |
| Client Secret | `DAIKIN_CLIENT_SECRET` |
| Redirect URI, identico a quello registrato e in `https` | `DAIKIN_REDIRECT_URI` |
| Refresh token, dopo il primo consenso | file escluso da git |

1. Collega i climatizzatori all'app **Onecta**.
2. Accedi al developer portal Daikin (link dalla [pagina ufficiale](https://www.daikin.eu/en_us/product-group/control-systems/daikin-developer-portal.html)) con la stessa email e lo stesso metodo di accesso dell'app.
3. Crea un'applicazione con strategia *Onecta OIDC* e salva subito il secret.

Limite: **200 chiamate al giorno**. Interroga tutti i dispositivi con una sola chiamata, non più spesso di ogni 10 minuti (144 al giorno).

### 3.3 Gmail

| Dato | Variabile proposta |
|---|---|
| Client ID OAuth | `GMAIL_CLIENT_ID` |
| Client Secret OAuth | `GMAIL_CLIENT_SECRET` |
| Refresh token, dopo il primo consenso | file escluso da git |
| Mittenti delle bollette da filtrare | `GMAIL_BILL_SENDERS` |

1. Su <https://console.cloud.google.com> crea un progetto e abilita **Gmail API**.
2. Configura la schermata di consenso e aggiungi il tuo indirizzo come utente di test.
3. Crea credenziali OAuth di tipo **App desktop**.
4. Richiedi solo `https://www.googleapis.com/auth/gmail.readonly`.

In stato "Testing" il refresh token **scade dopo 7 giorni**; con "In production" no. Lo scope è classificato come *restricted* e può richiedere verifica: controlla le condizioni per uso personale prima di sviluppare. La password Gmail non serve e non va mai salvata.

### 3.4 Claude API

| Dato | Variabile proposta |
|---|---|
| API key | `ANTHROPIC_API_KEY` |

Si crea su <https://platform.claude.com>. È a consumo e separata dall'abbonamento Claude: imposta un limite di spesa. Il testo delle bollette viene inviato a un servizio esterno.

### 3.5 Wallbox Gewiss (OCPP)

Il verso è inverso: **è la wallbox a collegarsi al nostro server**.

| Dato | Variabile proposta |
|---|---|
| Porta del server OCPP | `OCPP_PORT` |
| ChargeBox Identity (di norma il numero di serie) | `OCPP_CHARGEBOX_ID` |

Nell'interfaccia o nel software di configurazione della wallbox imposta *Central System URL*, per esempio `ws://<IP-mini-PC>:<porta>/`. Da verificare con Gewiss: che il modello GWJ3002A supporti OCPP 1.6 (confermato solo per modelli affini) e che il cambio di server non disattivi l'app JOINON.

### 3.6 Reolink

| Dato | Variabile (una serie per camera) |
|---|---|
| Nome | `CAMERA_01_NAME` |
| IP | `CAMERA_01_HOST` |
| Utente e password locali | `CAMERA_01_USER`, `CAMERA_01_PASS` |

Porte predefinite: HTTP 80, HTTPS 443, RTSP 554, ONVIF 8000, Media 9000. Su alcuni modelli sono disattivate: si abilitano in *Impostazioni di rete avanzate → Impostazioni server*. Non esporle su Internet.

**Prima dell'acquisto:** Reolink indica che la **E1 Pro**, consigliata nel README per gli interni, **non supporta HTTP/HTTPS**. Verifica che `reolink-aio` la gestisca o scegli un altro modello.

### 3.7 Telegram e Cloudflare

| Servizio | Dato | Variabile proposta | Come |
|---|---|---|---|
| Telegram | Bot token | `TELEGRAM_BOT_TOKEN` | `/newbot` a @BotFather |
| Telegram | Chat ID | `TELEGRAM_CHAT_ID` | Scrivi al bot, poi leggi `getUpdates` |
| Cloudflare | Token del tunnel | `CLOUDFLARE_TUNNEL_TOKEN` | Creazione del tunnel nella dashboard; serve un dominio gestito da Cloudflare |

## 4. Modello `.env`

Da copiare in `.env` nella radice e compilare **solo lì**.

```dotenv
# Usate oggi
VIESSMANN_USER=
VIESSMANN_PASS=
VIESSMANN_CLIENT_ID=
VIESSMANN_POLL_INTERVAL=420
FUSIONSOLAR_USER=
FUSIONSOLAR_SYSCODE=
HUAWEI_POLL_INTERVAL=300

# Future: non ancora lette dal codice
HUAWEI_INVERTER_HOST=
HUAWEI_INVERTER_PORT=6607
HUAWEI_INVERTER_UNIT_ID=1
DAIKIN_CLIENT_ID=
DAIKIN_CLIENT_SECRET=
DAIKIN_REDIRECT_URI=
GMAIL_CLIENT_ID=
GMAIL_CLIENT_SECRET=
GMAIL_BILL_SENDERS=
ANTHROPIC_API_KEY=
OCPP_PORT=
OCPP_CHARGEBOX_ID=
CAMERA_01_NAME=
CAMERA_01_HOST=
CAMERA_01_USER=
CAMERA_01_PASS=
TELEGRAM_BOT_TOKEN=
TELEGRAM_CHAT_ID=
CLOUDFLARE_TUNNEL_TOKEN=
```

## 5. Regole di sicurezza

- Prima di ogni commit controlla che `.env` e i file token non compaiano in `git status`. Oggi `.gitignore` esclude solo il token Viessmann: aggiungi quelli Gmail e Daikin quando li crei.
- Non salvare segreti dalla pagina `/connectors`: le configurazioni sono leggibili senza login.
- Una credenziale finita nel repository va **revocata e rigenerata**: cancellarla dal file non basta, resta nella cronologia.
- Password distinta per ogni servizio e verifica in due passaggi sugli account Google e Cloudflare.

## 6. Fonti

Portali e limiti cambiano: consultati il 31/12/2026 tramite ricerca web, senza accedere ai portali. Le procedure senza fonte qui sotto (reCAPTCHA Viessmann, Claude, Telegram, Cloudflare) sono da confermare al momento della registrazione.

- Viessmann: [FAQ sviluppatori](https://developer.viessmann-climatesolutions.com/start/faq.html), [limiti riportati da Home Assistant](https://www.home-assistant.io/components/vicare/)
- Huawei cloud: [guida Solytic](https://kb.solytic.com/en/knowledge/set-up-api-key-huawei-fusionsolar), [guida meteocontrol](https://help-center.meteocontrol.com/en/vcom-cloud/latest/huawei-fusionsolar-api-1), [API Reference ufficiale](https://support.huawei.com/enterprise/en/doc/EDOC1100492747)
- Huawei Modbus: [wiki huawei_solar](https://github-wiki-see.page/m/wlcrs/huawei_solar/wiki/Connecting-to-the-inverter)
- Daikin: [developer portal](https://www.daikin.eu/en_us/product-group/control-systems/daikin-developer-portal.html), [daikin_onecta](https://www.github.com/jwillemsen/daikin_onecta)
- Google: [schermata di consenso OAuth](https://support.google.com/cloud/answer/10311615)
- Gewiss: [guida Monta](https://monta.com/help/en_US/integrations/Gewiss%20Integration%20Guide)
- Reolink: [configurazione delle porte](https://support.reolink.com/hc/en-us/articles/900000621783-How-to-Configure-Reolink-Ports-Settings)
