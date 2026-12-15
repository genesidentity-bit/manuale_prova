# Manuale di identità visiva — template con CMS

Un sito statico per i manuali di brand. Un repository per ogni brand.
Contenuti, immagini e file si gestiscono da Pages CMS. Non serve toccare il codice.

## Struttura

- `index.html` — il sito (grafica e logica). Non va modificato.
- `content/brand.json` — nome, colori, font, logo.
- `content/manual.json` — capitoli e tavole.
- `uploads/` — immagini e file caricati dal CMS.
- `.pages.yml` — i moduli del CMS.

Le tavole si numerano da sole (A.01, A.02…) in base all'ordine.

## Prima volta: crea il modello su GitHub

1. Crea un nuovo repository su GitHub (es. `manuale-template`) e carica tutti questi file.
2. Vai in Settings → General. Attiva "Template repository".

## Per ogni nuovo brand

1. Nel repository modello, premi "Use this template" → "Create a new repository" (es. `manuale-elmeg`).
2. Nel nuovo repository: Settings → Pages → Source "Deploy from a branch" → branch `main`, cartella `/ (root)` → Save.
3. Dopo 1–2 minuti il sito è online su `https://TUONOME.github.io/manuale-elmeg/`.
4. Apri pagescms.org, entra con GitHub e scegli il repository.
5. In "Brand" inserisci nome, colori, font e logo.
6. In "Capitoli e tavole" aggiungi, sposta o elimina tavole. Carica immagini e file da scaricare.
7. Salva. Ogni salvataggio aggiorna il sito in circa un minuto.

## Dominio del cliente (facoltativo)

Settings → Pages → Custom domain (es. `manuale.cliente.it`).
Poi, dal provider del dominio, crea un record CNAME che punta a `TUONOME.github.io`.

## Note

- Il sito non si apre con un doppio clic su `index.html`: i contenuti si caricano solo da un server (GitHub Pages va bene).
- Su GitHub Pages i repository e i siti sono pubblici con un account gratuito. Per un manuale riservato serve un'altra soluzione (es. password).
- Ottimizza le immagini prima di caricarle (JPG/PNG/SVG leggeri): il repository ha limiti di spazio.
