# EGPLM — Eging La Maddalena

Web app e PWA per il monitoraggio delle condizioni marine e dell'eging nell'Arcipelago de La Maddalena e Caprera (`41.214°N, 9.406°E`).

## Contenuto del repository
- `index.html`: applicazione completa con mappa interattiva, ridosso costiero, batimetrie, timeline oraria, grafici maree/onde/solunari e calendario fasi lunari.
- `manifest.webmanifest`: configurazione PWA con icone HD (`192x192` e `512x512`).
- `sw.js`: service worker per gestione cache.
- `icon-192.png` e `icon-512.png`: icone HD con sfondo blu marino e calamaro rosso/rosa.

## Pubblicazione su GitHub Pages
1. Carica tutti i file nella root del branch `main`.
2. Vai in **Settings → Pages**, imposta **Source: Deploy from a branch**, **Branch: main / (root)** e salva.
3. Apri `https://rayzorrr.github.io/Eging-pro-La-Maddalena-/` da browser o da **PWABuilder** per generare l'APK Android.
