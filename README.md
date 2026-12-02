# HAR Viewer

Pagina HTML **solo client-side** per esplorare un file `.har`: si trascina il file sulla pagina e le chiamate vengono elaborate nel browser (nessun dato esce dalla macchina, nessuna dipendenza, nessun build).

## Funzionalità

- **Caricamento**: drag & drop del file `.har` (o pulsante "Scegli file…"). L'elaborazione avviene in un Web Worker con barra di avanzamento, quindi la UI resta reattiva anche con file da decine di MB.
- **Raggruppamento**: le chiamate sono raggruppate per metodo e nome (ultimo segmento dell'URL, es. `GetSfide`), con numero di chiamate totali e di risposte distinte. Le `OPTIONS` sono nascoste di default. Filtro di ricerca per nome/URL.
- **Esplosione**: cliccando su un gruppo si espandono le istanze, escludendo le ripetute (stessa response); le duplicate sono accorpate con contatore `×N` e orari.
- **Dettaglio**: cliccando su un'istanza si vede la response in modalità **Preview** (compatta, tabelle per le liste, sezioni comprimibili) o **Raw** (JSON formattato con syntax highlight).
- **Request header**: in ogni istanza, sezione "Request header" chiusa di default, espandibile, in vista **Preview** o **Raw**. I parametri custom (es. `id_responsabile`, `id_venditore`) sono evidenziati; il token è mostrato abbozzato (`eyJ0eXAi…xxxxxx`). Un clic su parametro o token ne copia il valore completo negli appunti.
- **Immagini base64**: i campi della response che contengono un'immagine (data URI o base64 puro: png, jpeg, gif, webp, bmp, svg, ico) sono rilevati automaticamente; in Preview compare un pulsante "Mostra immagine" con tipo e dimensione, che apre/chiude l'anteprima su richiesta.
- I campi JSON serializzati come stringa (es. `result`) vengono decodificati automaticamente.
- UI responsive con tema chiaro/scuro automatico.

## Uso in locale

Apri `index.html` nel browser (anche con doppio clic) e trascina un file `.har`.

## Pubblicazione su GitHub Pages

Il workflow `.github/workflows/pages.yml` pubblica `index.html` a ogni push su `main` (o manualmente da *Actions → Deploy to GitHub Pages → Run workflow*).

Configurazione una tantum:

1. Crea un repository su GitHub e collega il remoto:
   ```powershell
   git remote add origin https://github.com/<utente>/<repo>.git
   git add .
   git commit -m "HAR viewer"
   git push -u origin main
   ```
2. Su GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. Al termine del workflow la pagina è disponibile su `https://<utente>.github.io/<repo>/`.

> `.gitignore` esclude `*.har`: i file HAR possono contenere token e dati sensibili e non vanno pubblicati.

## File

| File | Descrizione |
|------|-------------|
| `index.html` | Applicazione completa (HTML/CSS/JS, worker inline) |
| `favicon.svg` | Icona mostrata come favicon nel browser |
| `.github/workflows/pages.yml` | Deploy automatico su GitHub Pages |
| `.gitignore` | Esclude i file `.har` |
