# Design System — Temporary CTO & Architetto IT

Design system per il sito personale: sintetizza l'esperienza e presenta i servizi di Temporary CTO e architetto IT. HTML e CSS puri, senza build né dipendenze.

## Contenuto

```
.
├── index.html              Pagina di documentazione (principi, colori, tipografia, componenti)
├── css/
│   ├── tokens.css          Colori, font, raggi, spaziature (da qui si cambia tutto)
│   ├── base.css            Reset, tipografia, layout e utilità
│   ├── components.css      Bottoni, card, timeline, header, footer, immagini, CTA
│   └── docs.css            Solo per index.html, non serve nel sito finale
├── fonts/                  Inter (woff2) + licenza OFL
└── .github/workflows/
    └── pages.yml           Pubblicazione automatica su GitHub Pages
```

## Come pubblicarlo su GitHub

1. Crea un nuovo repository su GitHub (ad esempio `design-system`).
2. Carica tutti i file di questa cartella, mantenendo la struttura. Dalla pagina del repository: **Add file → Upload files** e trascina il contenuto della cartella, comprese le cartelle nascoste (`.github`). In alternativa, da terminale:
   ```bash
   git init
   git add .
   git commit -m "Primo commit: design system"
   git branch -M main
   git remote add origin https://github.com/TUO-UTENTE/design-system.git
   git push -u origin main
   ```
3. Su GitHub apri **Settings → Pages** e in **Build and deployment → Source** scegli **GitHub Actions**.
4. Al push successivo il workflow pubblica la pagina su `https://TUO-UTENTE.github.io/design-system/`.

## Come usarlo nel tuo sito

Nelle pagine del sito collega i tre file CSS, in quest'ordine:

```html
<link rel="stylesheet" href="css/tokens.css">
<link rel="stylesheet" href="css/base.css">
<link rel="stylesheet" href="css/components.css">
```

Poi usa le classi: `.btn`, `.btn ghost`, `.card`, `.badge`, `.proj`, `.cta`, `.tl`, `.site-header`, `.site-footer`. Gli esempi di markup sono in `index.html`. Se il sito sta in un'altra cartella, copia anche `fonts/` e mantieni il percorso relativo `../fonts/` rispetto a `tokens.css`.

## Palette

| Ruolo | Variabile | Codice |
| --- | --- | --- |
| Sfondo principale (60%) | `--bg` | `#FFFFFF` |
| Sfondo secondario, card | `--surface` | `#F3F4F6` |
| Testo principale (30%) | `--ink` | `#131921` |
| Header, footer, bande scure | `--nav` | `#232F3E` |
| Accento, CTA (10%) | `--accent` | `#FF9900` |
| Hover, dettagli | `--accent-dark` | `#E47911` |

Regole d'uso: sui pulsanti arancioni il testo è sempre `#131921`, mai bianco. Arancione e ambra non si usano come colore del testo su bianco (contrasto basso).

## Tipografia

Una sola famiglia, **Inter**, ospitata in `fonts/` (pesi 400, 500, 600, 700). I font sono quelli del sottoinsieme latino, che copre l'italiano.

## Licenze

- **Inter**: SIL Open Font License 1.1, testo in `fonts/OFL-LICENSE.txt`. Uso commerciale e self-hosting permessi.
- **Il resto (CSS, HTML, documentazione)**: nessuna licenza è inclusa. Senza una licenza il codice resta di tua proprietà con tutti i diritti riservati. Se vuoi permetterne il riuso, aggiungi un file `LICENSE` (ad esempio MIT) dalla pagina del repository.

## Da personalizzare

Nome, ruoli, numeri, progetti e testi in `index.html` sono segnaposto. Sostituisci le immagini segnaposto (`.ph`) con `<img>` reali, rispettando le proporzioni indicate nella sezione Immagini.
