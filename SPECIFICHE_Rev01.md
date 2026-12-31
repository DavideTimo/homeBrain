# Casa Timò (homeBrain) — Specifiche di progetto

**Revisione 1, 31/12/2026** — prima emissione.

Descrive il sistema **come risulta dal codice** e, separatamente, ciò che è solo pianificato. Dove il codice e il `README.md` divergono, fa fede il codice; le divergenze sono elencate al §10. Il README resta il riferimento per il diario di sviluppo e i dettagli degli step futuri.

Legenda: ✅ implementato · 🟡 parziale · ⬜ pianificato

---

## 1. Scopo

Web app domestica che raccoglie e storicizza i dati degli impianti di casa, gestisce bollette e scadenze e li presenta in un'unica dashboard, accessibile anche da mobile.

Principi:
- i dispositivi pubblicano su un bus MQTT comune, i servizi consumano in modo indipendente;
- un sidecar per ogni integrazione, sostituibile senza toccare il resto;
- esecuzione locale su mini PC, con dati in casa.

## 2. Requisiti funzionali

| ID | Requisito | Stato |
|---|---|---|
| RF-01 | Acquisire i dati della pompa di calore Viessmann Vitocal 222-S | ✅ |
| RF-02 | Acquisire i dati di fotovoltaico e batteria Huawei LUNA 2000 | 🟡 sidecar scritto per l'API cloud, che richiede un account installer (§6.2) |
| RF-03 | Storicizzare ogni lettura ricevuta via MQTT | ✅ |
| RF-04 | Esporre ultimo valore e storico via API REST | ✅ |
| RF-05 | Mostrare lo stato della pompa di calore, con aggiornamento ogni 60 s | ✅ |
| RF-06 | Mostrare fotovoltaico, batteria, wallbox e grafici storici | ⬜ |
| RF-07 | Modificare le configurazioni dei connettori da interfaccia admin | 🟡 salvate a DB, ma nessun servizio le legge |
| RF-08 | Importare le bollette da Gmail (PDF → dati → DB) | ⬜ solo modello dati |
| RF-09 | Gestire reminder per scadenze e manutenzioni | ⬜ solo modello dati |
| RF-10 | Uso come PWA e accesso remoto via Cloudflare Tunnel | ⬜ |
| RF-11 | Videosorveglianza Reolink con eventi AI nativi | ⬜ |
| RF-12 | Integrare clima Daikin, wallbox Gewiss (OCPP), VMC Vitovent | ⬜ |

## 3. Requisiti non funzionali

| ID | Requisito | Stato |
|---|---|---|
| RNF-01 | Nessun segreto nel repository | 🟡 vedi §10, D-01 |
| RNF-02 | Scritture API protette da JWT | ✅ |
| RNF-03 | Autenticazione su letture API e broker MQTT prima dell'esposizione remota | ⬜ |
| RNF-04 | CORS limitato alle origini configurate | ✅ |
| RNF-05 | Un errore di polling non deve fermare il sidecar | ✅ |
| RNF-06 | Riconnessione automatica del recorder al broker | ⬜ |
| RNF-07 | Politica di conservazione dello storico e backup del DB | ⬜ da definire |

## 4. Architettura

```
Cloud Viessmann ─► sidecar-viessmann ─┐
Cloud Huawei ────► sidecar-huawei ────┤  MQTT  casatimo/{deviceId}/{metric}
                                      ▼
                  ┌──── CasaTimo.Workers ─────────────┐
                  │ broker MQTT embedded :1883        │
                  │ MqttClientService → HistoryRecorder│
                  └──────────────┬────────────────────┘
                                 ▼
                         data/casatimo.db (SQLite)
                                 ▲
                       CasaTimo.Api :5233 (REST)
                                 ▲
                       CasaTimo.Web :5288 (Blazor WASM)
```

| Componente | Tecnologia | Responsabilità |
|---|---|---|
| `CasaTimo.Core` | .NET 10 | Modelli condivisi |
| `CasaTimo.Infrastructure` | EF Core 8 + SQLite, MQTTnet 4 | DbContext, broker, client MQTT, `HistoryRecorder`, `ViessmannConnector` |
| `CasaTimo.Workers` | .NET Worker | Ospita broker, client, recorder e health check |
| `CasaTimo.Api` | ASP.NET Core Minimal API | REST e JWT |
| `CasaTimo.Web` | Blazor WebAssembly | Interfaccia utente |
| `CasaTimo.Api.Tests` | xUnit | 7 test di integrazione |
| `sidecar-viessmann`, `sidecar-huawei` | Python 3.12, `requests`, `paho-mqtt` 1.x | API esterne → MQTT |

`docker-compose.yml` copre **solo i sidecar**; API, Workers e Web si avviano con `dotnet run`. `ViessmannConnector` (C#) è uno scaffold: interroga e scrive a log, non pubblica dati.

## 5. Contratto MQTT

- **Topic:** `casatimo/{deviceId}/{metric}`
- **Payload:** `{"value": <numero>, "unit": <stringa|null>}`, oppure un numero semplice
- **Retain:** sì per Viessmann, no per Huawei. **QoS:** 0
- **Porta:** 1883, senza autenticazione né TLS

Regole del `HistoryRecorder`:
- il timestamp è l'ora UTC di **ricezione**, non quella della misura;
- topic con meno di 3 segmenti: ignorato; segmenti oltre il terzo: scartati;
- `value` non numerico: messaggio scartato con warning;
- oggetto JSON senza `value`: salvato come **0**.

Le ultime due regole contano per i topic telecamere previsti nel README: `casatimo/cameras/01/person` con `{"active": true}` diventa oggi `cameras/01 = 0`. Il recorder va esteso prima di RF-11.

| Topic | Unità | Significato |
|---|---|---|
| `casatimo/pdc/outdoor_temp` | °C | Temperatura esterna |
| `casatimo/pdc/return_temp` | °C | Ritorno impianto |
| `casatimo/pdc/supply_temp` | °C | Mandata |
| `casatimo/pdc/dhw_temp` | °C | Acqua calda sanitaria |
| `casatimo/pdc/compressor_active` | – | 0 / 1 |
| `casatimo/pdc/mode_code` | nome modalità | Codice modalità (sotto) |
| `casatimo/fv/power_active` | kW | Produzione istantanea |
| `casatimo/fv/energy_today` | kWh | Energia prodotta oggi |
| `casatimo/fv/battery_soc` | % | Stato di carica |
| `casatimo/fv/battery_power` | kW | + carica, − scarica |
| `casatimo/fv/grid_power` | kW | + immissione, − prelievo |
| `casatimo/fv/load_power` | kW | Consumo di casa |

`mode_code`: 0 standby · 1 heating · 2 cooling · 3 dhwAndHeating · 4 dhwAndCooling · 5 dhw · 6 forcedNormalMode · 7 off · −1 sconosciuta.

## 6. Integrazioni

### 6.1 Viessmann ✅
- API `https://api.viessmann-climatesolutions.com/iot/v2`; OAuth2 PKCE su `iam.viessmann-climatesolutions.com`, scope `IoT offline_access`.
- Token su file, rinnovato 120 s prima della scadenza; se il refresh fallisce, nuova autenticazione completa.
- All'avvio individua la **prima** installazione, il primo gateway e il dispositivo di tipo `heating`.
- Polling predefinito: 300 s. Una feature non disponibile viene saltata (log a livello debug).

### 6.2 Huawei 🟡
- **Codice attuale:** API northbound FusionSolar (`eu5.fusionsolar.huawei.com`), con `FUSIONSOLAR_USER` e `FUSIONSOLAR_SYSCODE`; polling 300 s, 1 s tra le chiamate, nuovo login su `failCode` 401.
- **Direzione indicata nel README:** Modbus TCP locale con `python-huawei-solar` (porta 6607, ogni 30 s), perché l'API cloud richiede un account installer. **Non ancora scritto**; serve l'IP dell'inverter.
- I segni di potenza sono quelli forniti dall'API, senza conversione: da verificare sull'impianto.

## 7. Modello dati

SQLite, file unico `data/casatimo.db`, schema creato con `EnsureCreated()` (nessuna migrazione: modificare un modello non aggiorna un DB esistente).

| Entità | Campi | In uso |
|---|---|---|
| `SensorReading` | Id, DeviceId, Metric, Value (double), Unit?, Timestamp | ✅ |
| `ConnectorConfig` | Id, ConnectorName, SettingsJson, UpdatedAt | ✅ |
| `Device` | Id (string), Name, Type?, Location?, IsActive | ⬜ |
| `Bill` | Id, Type, Issuer, Amount, DueDate, PeriodFrom?, PeriodTo?, PdfPath?, EmailId?, CreatedAt, IsPaid | ⬜ |
| `Reminder` | Id, BillId, DueDate, DaysBefore, IsSent, Message? | ⬜ |
| `MaintenanceRecord` | Id, DeviceId, Description?, Date, Cost?, NextDueDate? | ⬜ |

- `BillType`: Electricity, Water, Tari, Maintenance, Other.
- Indici: `SensorReading(DeviceId, Timestamp)`; `Bill.EmailId` univoco se valorizzato.
- `DeviceId` e `BillId` sono riferimenti logici, senza chiave esterna. `Reminder` si lega solo a una bolletta: per le manutenzioni (RF-09) il modello va esteso.

## 8. API REST

Base di sviluppo: `http://localhost:5233`

| Metodo | Percorso | Auth | Descrizione |
|---|---|---|---|
| GET | `/` | – | Messaggio e versione |
| GET | `/health` | – | `status`, `uptime` (in realtà l'ora UTC corrente) |
| POST | `/api/auth/token` | – | `{"password"}` → `{"token"}`; 401 se errata |
| GET | `/api/sensors/live` | – | Ultima lettura per ogni coppia deviceId/metric |
| GET | `/api/sensors/history` | – | Filtri `deviceId`, `metric`, `from`, `to`, `limit` (predefinito 500, senza massimo); dal più recente |
| GET | `/api/sensors/devices` | – | Coppie deviceId/metric con conteggio e ultima lettura |
| GET | `/api/connectors` | – | Tutte le configurazioni |
| GET | `/api/connectors/{name}` | – | Singola configurazione; 404 se assente |
| PUT | `/api/connectors/{name}` | JWT | Crea o aggiorna; corpo salvato così com'è, senza validare il JSON; 400 se vuoto |

JWT HMAC-SHA256, unico ruolo `Admin`, durata predefinita 24 h. I timestamp sono UTC ma serializzati **senza suffisso `Z`**.

Pianificati: `/api/bills`, `/api/reminders`, `/api/maintenance`, canale real-time SignalR `/ws/live`.

### Interfaccia web

| Pagina | Contenuto |
|---|---|
| `/` | Schede di riepilogo e roadmap. I badge di stato sono **testo fisso**, non rilevati |
| `/impianti` | Temperature esterna, ritorno e ACS, compressore, modalità; "Dati vecchi" dopo 15 min. Segnaposto per FV e wallbox |
| `/connectors` | Login admin, editor JSON, diagnostica Viessmann. Token solo in memoria |

L'URL dell'API è scritto nel codice delle pagine (`http://localhost:5233`): va reso configurabile prima dell'uso da altri dispositivi.

## 9. Configurazione ed esecuzione

Prerequisiti: .NET SDK 10, Docker per i sidecar.

```bash
mkdir -p data                                # obbligatorio al primo avvio
dotnet run --project src/CasaTimo.Workers    # broker + recorder
dotnet run --project src/CasaTimo.Api
dotnet run --project src/CasaTimo.Web
docker compose up viessmann-sidecar
dotnet test                                  # test
```

**API e Workers** (`appsettings.json`, user-secrets o variabili d'ambiente **senza prefisso**, con `__` al posto di `:`):

| Chiave | Uso |
|---|---|
| `AdminPassword`, `Jwt__Key` (≥ 32 caratteri) | Autenticazione API |
| `Jwt__Issuer`, `Jwt__Audience`, `Jwt__ExpiresHours` | Parametri JWT |
| `AllowedOrigins__0` … | Origini CORS |
| `ConnectionStrings__CasaTimoDb` | Percorso DB, API e Workers |
| `Mqtt__Host`, `Mqtt__Port`, `Mqtt__Username`, `Mqtt__Password`, `Mqtt__UseTls` | Client MQTT dei Workers |

**Sidecar** (`.env` letto da Docker Compose): `VIESSMANN_USER`, `VIESSMANN_PASS`, `VIESSMANN_CLIENT_ID`, `VIESSMANN_POLL_INTERVAL`, `FUSIONSOLAR_USER`, `FUSIONSOLAR_SYSCODE`, `HUAWEI_POLL_INTERVAL`.

## 10. Difetti e divergenze note

"Verificato" = riprodotto eseguendo il codice; "lettura" = dedotto dal sorgente.

| ID | Problema | Evidenza | Azione proposta |
|---|---|---|---|
| D-01 | Password admin e chiave JWT di sviluppo versionate in `appsettings.Development.json` | lettura | Spostarle in user-secrets e cambiarle se usate altrove |
| D-02 | Le variabili `CASATIMO_API__*` e `CASATIMO_WORKERS__*` di `.env.example` sono ignorate: nessun codice registra il prefisso | verificato (API) | Togliere il prefisso o registrarlo |
| D-03 | Senza la cartella `data/`, assente dal repository, l'API termina con "unable to open database file"; i Workers aprono il DB allo stesso modo | verificato (API) | Creare la cartella all'avvio |
| D-04 | L'health check di `Worker` fallisce a ogni ciclo (10 s): riceve un `HttpClient` senza `BaseAddress` | verificato | Usare `IHttpClientFactory` con client nominato |
| D-05 | Le letture API, configurazioni connettori comprese, sono pubbliche | lettura | Richiedere JWT prima dell'accesso remoto |
| D-06 | `HistoryRecorder` rinuncia se MQTT non è connesso entro 30 s e il client non si riconnette | lettura | Usare il `ManagedClient`, già referenziato |
| D-07 | `setup_token.py` ignora `TOKEN_FILE`: nel container `viessmann-setup` salva in `/app/data`, fuori dal volume | lettura | Leggere `TOKEN_FILE`. Impatto limitato: il sidecar si autentica da solo |
| D-08 | `.env.example` non contiene le variabili dei sidecar e indica la porta CORS 5228 invece di 5288 | lettura | Aggiornare il file |
| D-09 | In Development `ViessmannConnector` interroga ogni 30 s un vecchio endpoint, senza credenziali | verificato (la richiesta parte) | Svuotare `ApiBaseUrl` o rimuovere lo scaffold |
| D-10 | Il broker non parte su host privi di IPv6 | verificato | Rendere configurabile l'endpoint IPv6 |
| D-11 | Pacchetti con vulnerabilità alte segnalate da NuGet: `SQLitePCLRaw.lib.e_sqlite3` 2.1.6, `Microsoft.Extensions.Caching.Memory` 8.0.0, `Microsoft.Extensions.Validation` 10.0.0 | verificato (build) | Aggiornare le dipendenze |
| D-12 | README: Huawei "completato" via Modbus, ma il codice usa il cloud; topic `pdc/mode`, ma il codice usa `pdc/mode_code`; Step 9 "da fare", ma `/impianti` esiste | lettura | Allineare il README |

**Stato alla revisione 1:** build senza errori; 7 test su 7 superati; flusso MQTT → DB → API verificato con messaggi simulati (su host senza IPv6, disattivando l'endpoint IPv6 del broker). Non verificati: sidecar contro i servizi reali e interfaccia nel browser. I test non coprono sensori, recorder, sidecar e frontend.

## 11. Sviluppi pianificati

Ordine proposto; i dettagli tecnici sono nel README.

1. Correzione dei difetti D-01 … D-06.
2. Huawei via Modbus TCP, poi schede FV/batteria e grafici (RF-02, RF-06).
3. Bollette da Gmail e relativa sezione web (RF-08).
4. Reminder e notifiche (RF-09): canale da scegliere tra Web Push, Telegram ed email.
5. PWA, containerizzazione di API/Workers/Web e accesso remoto (RF-10), solo dopo D-01 e D-05.
6. Telecamere (RF-11), poi Daikin, wallbox e VMC (RF-12).

## 12. Punti da decidere

- Durata di conservazione dello storico e frequenza dei backup.
- Utenza unica o utenti distinti per i membri della famiglia.
- Canale dei reminder.
- Disponibilità dell'IP dell'inverter e di Modbus TCP attivo.
