# Manometro BLE (`pressure_tool`)

Progressive Web App (PWA) single-file per leggere, visualizzare e usare per il training un manometro Bluetooth Low Energy (`ManometroBLE`).

## Funzionalità

L'app è organizzata in tre schede separate:

1. **Grafico**: lettura live in `hPa` e `atm` (pressione relativa), massimo e media sulla finestra selezionata (`10s`, `30s`, `1m`, `5m`), pausa/ripresa, azzeramento (tara) ed esportazione screenshot PNG.
2. **Gioco**: *Avventura subacquea* con modalità ad impulso (`Facile`, `Intermedio`, `Difficile`) e controllo continuo `Mouthfill` (`0–50 hPa`).
3. **Learning**: catalogo estensibile di esercizi guidati (`LEARNING_EXERCISES`). Attualmente include **Segui la curva**, con curva obiettivo a picchi configurabili (salita, mantenimento, discesa) e calcolo dell'accuratezza finale.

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

## Aggiungere un nuovo esercizio in Learning

1. Aggiungi un nuovo blocco HTML dentro `#panelLearning` con un proprio `id` (es. `exercise-nuovo`).
2. Registra l'esercizio nell'array `LEARNING_EXERCISES` in `index.html` con `id`, `name`, `description` e `panelId`.
