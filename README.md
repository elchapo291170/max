# 🏪 STOREMAX

Lo store personale online delle app create per **MAX**, tipo Play Store.

## Aprire lo store

- Pagina web: attiva GitHub Pages (vedi sotto) e apri
  `https://elchapo291170.github.io/max/`
- App Android **STOREMAX**: legge il catalogo online e scarica/installa le app.
- Catalogo: `https://raw.githubusercontent.com/elchapo291170/max/main/catalog.json`

## Come funziona

- `catalog.json` elenca le app con nome, versione, categoria e descrizione.
- Gli APK sono in `apps/` codificati in testo base64 (`.apk.b64`, in più
  parti `.partN.b64` per i file grandi): la pagina web e l'app STOREMAX li
  ricompongono e li scaricano come file `.apk` installabile.
- Ogni app ha un percorso stabile: quando un'app viene aggiornata, il nuovo
  file sostituisce la versione precedente allo stesso percorso e il catalogo
  viene aggiornato. Resta sempre solo l'ultima versione.

## Attivare la pagina web (GitHub Pages)

1. Apri il repository su GitHub → **Settings** → **Pages**.
2. In **Build and deployment → Source** scegli **Deploy from a branch**.
3. Branch: **main**, cartella: **/ (root)** → **Save**.
4. Dopo qualche minuto lo store è online su
   `https://elchapo291170.github.io/max/`

## Installazione

L'installazione chiede sempre la conferma di Android. Play Protect può
chiedere «Altri dettagli → Installa comunque»: non si può bypassare.
