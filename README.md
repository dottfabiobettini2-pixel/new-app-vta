# Censimento Arboreo & Valutazione VTA — Pacchetto PWA Completo per Netlify

Questo pacchetto contiene tutti i file necessari per pubblicare l'app su **Netlify** come **Progressive Web App (PWA)** installabile su smartphone, tablet e PC e funzionante anche **offline in campo**:

- `index.html`: Interfaccia completa (Scheda Rilievo VTA fedele al template, solo Circonferenza Fusto, revisione IA Gemini sulle tre osservazioni, Archivio locale, Ortofoto GPS ed esportazione Word/PDF A3 verticale).
- `manifest.json`: Manifesto PWA per l'installazione sulla schermata Home (Android, iOS, Desktop).
- `sw.js`: Service Worker per il salvataggio in cache dell'app e l'utilizzo offline durante i rilievi nei parchi/alberate.
- `icon-192.png` e `icon-512.png`: Icone dell'applicazione generate con la palette botanica (`#1b4332` / `#b7e4c7`).
- `netlify.toml` e `_redirects`: Configurazione ufficiale per Netlify (intestazioni no-cache per `sw.js` e routing SPA).

## Come pubblicare su Netlify
1. Estrai `vta_censimento_netlify_pwa.zip` in una cartella sul tuo computer.
2. Accedi a [app.netlify.com](https://app.netlify.com/) → **Sites**.
3. Trascina la cartella estratta nell'area **"Drag and drop your site output folder here"**.
