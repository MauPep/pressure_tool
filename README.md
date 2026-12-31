# Manometro BLE (`pressure_tool`)

Progressive Web App (PWA) single-file per leggere, visualizzare e usare per il training un manometro Bluetooth Low Energy (`ManometroBLE`).

## Funzionalità

L'app è organizzata in tre schede separate:

1. **Plot**: lettura live in `hPa` e `atm` (pressione relativa), massimo e media sulla finestra selezionata (`10s`, `30s`, `1m`, `5m`), ispezione punto per punto (mouse o dito), zoom (rotella/pinch) e spostamento, pausa/ripresa, azzeramento (tara) ed esportazione screenshot PNG.
2. **Learn**: sette livelli lungo il cavo di discesa, con il record personale: `Eq check`, `Minimo sforzo`, `Impulsi rapidi`, `Tenuta`, `Alla cieca`, `Mouthfill`, `Simulazione tuffo`. Ogni livello ha il grafico in alto, con il tempo che scende lungo il cavo, e un ingranaggio per le impostazioni, salvate per browser/dispositivo e ripristinabili. La calibrazione adatta gli obiettivi alla pressione comoda di chi usa l'app.
3. **Play**: *Avventura subacquea* con modalità ad impulso (`Facile`, `Intermedio`, `Difficile`) e controllo continuo `Mouthfill` (`0–50 hPa`).

Senza manometro connesso restano visibili l'elenco dei livelli, le descrizioni e la presentazione del gioco; grafico guida, impostazioni e avvio di esercizi e gioco si sbloccano con la connessione. È un deterrente, non una protezione: il codice arriva comunque al browser.

## Protocollo BLE

| Elemento | UUID | Formato |
| --- | --- | --- |
| Servizio | `19b10000-e8f2-537e-4f6c-d104768a1214` | — |
| Pressione (Notify) | `19b10001-e8f2-537e-4f6c-d104768a1214` | `Float32` little-endian (`hPa`), 4 byte |
| Azzera / Tara (Write) | `19b10002-e8f2-537e-4f6c-d104768a1214` | `Uint8Array([1])` |

La ricerca BLE filtra i dispositivi che espongono `SERVICE_UUID` oppure hanno prefisso nome `Manometro`.

## Installazione come PWA e requisiti

- **Browser**: Chrome / Edge / Chromium (Web Bluetooth non è supportato su Firefox o Safari/iOS).
- **Origine sicura**: servire i file tramite **HTTPS** o `http://localhost` (necessario sia per Web Bluetooth sia per il Service Worker).
- **Installazione**: quando supportato dal browser compare il pulsante **Installa App** nell'header.
- **Asset PWA**:
  - `manifest.webmanifest`
  - `sw.js` (cache offline con strategia network-first per HTML e cache-first per risorse statiche)
  - `icons/icon-192.png`, `icons/icon-512.png`, `icons/icon-maskable-512.png`, `icons/apple-touch-icon.png`
  - `fonts/` (Barlow e Barlow Condensed, licenza OFL, inclusi per l'uso offline)

## Modificare i numeri dei livelli

Tutti i valori di fabbrica sono in `LEVEL_NUMBERS`, all'inizio dello script in `index.html`. Subito sotto ci sono i limiti di sicurezza (`MAX_TARGET_HPA`, `HIGH_PRESSURE_HPA` per l'avviso rafforzato, `SAFETY_STOP_HPA` e il suo margine) e lo sblocco progressivo (`UNLOCK_PERCENT`: `0` = tutto aperto, `75` = serve il 75% nel livello precedente).

Le pressioni sono riferite a una pressione comoda di `REFERENCE_COMFORT_HPA`. Chi ha salvato impostazioni proprie continua a usare quelle finché non ripristina i valori di fabbrica. Il record vale solo per le impostazioni con cui è stato ottenuto.

Nella `Simulazione tuffo`, `firstTen` è il numero di compensazioni nei primi 10 metri. Lì la pressione ambiente raddoppia (da 1 a 2 bar), quindi ogni compensazione corrisponde a un aumento di `2^(1/firstTen) − 1`: con 7 circa il 10,4%. Lo stesso aumento vale fino al fondo. Se `ratio` contiene una percentuale, vale quella al posto di `firstTen`; `null` la calcola in automatico.

I campi racchiusi in `advanced(...)` compaiono sotto *Impostazioni avanzate*. L'ordine dei campi fa parte della chiave dei record: cambiarlo nasconde quelli già ottenuti.

## Stile grafico

I colori dell'interfaccia sono le variabili in `:root`. I colori dei grafici, il mare, il cavo e i personaggi (`ART`) sono nella sezione `Disegno` dello script.

## Aggiungere un nuovo livello in Learn

1. Aggiungi i valori di fabbrica in `LEVEL_NUMBERS`.
2. Aggiungi una voce in `LEARN_LEVELS` con `id`, `title`, `hint` (riga breve nell'elenco), `subtitle`, `fields`, `build` e, se serve, `check` per validare le impostazioni.
3. Scrivi la funzione `build(config)`, che restituisce durata, obiettivo da disegnare, testo di guida e punteggio (vedi il commento `Level runs`).
