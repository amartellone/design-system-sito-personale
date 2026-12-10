<<<<<<< HEAD
# Design System — Personal website

Design system per il sito personale: sintetizza l'esperienza. HTML e CSS puri, senza build né dipendenze.
=======
# Design System — Alessandro Martellone

Design system del sito personale, stile **Contemporary Executive** (versione 2.0): editoriale, sobrio, con tipografia protagonista. HTML e CSS puri, senza build né dipendenze.
>>>>>>> 0e66e55 ("Second version")

## Contenuto

```
.
├── index.html              Documentazione: principi, colori, tipografia, componenti, immagini, tono di voce
├── css/
│   ├── tokens.css          Colori, font, raggi, spaziature (da qui si cambia tutto)
│   ├── base.css            Reset, tipografia, layout e utilità
│   ├── components.css      Bottoni, card, hero, aree, numeri, progetti, timeline, CTA, immagini
│   └── docs.css            Solo per index.html, non serve nel sito finale
├── js/site.js              Comparsa morbida dei blocchi e voce di menu attiva (facoltativo)
├── assets/                 Ritratto di esempio e favicon
├── fonts/                  Manrope e Inter (woff2) + licenza OFL
└── .github/workflows/
    └── pages.yml           Pubblicazione automatica su GitHub Pages
```

## Come usarlo nel tuo sito

Collega i tre file CSS, in quest'ordine:

```html
<link rel="stylesheet" href="css/tokens.css">
<link rel="stylesheet" href="css/base.css">
<link rel="stylesheet" href="css/components.css">
```

Classi principali: `.btn`, `.btn.ghost`, `.badge`, `.card`, `.site-header`, `.site-footer`, `.hero` con `.portrait`, `.areas` e `.area`, `.numbers`, `.works` e `.work`, `.principles` e `.principle`, `.tl`, `.exp-more`, `.cta`. Per la comparsa morbida aggiungi la classe `.reveal` ai blocchi e carica `js/site.js`. Gli esempi di markup sono in `index.html`. Se il sito sta in un'altra cartella, copia anche `fonts/` e mantieni il percorso relativo `../fonts/` rispetto a `tokens.css`.

## Palette

| Ruolo | Variabile | Codice |
| --- | --- | --- |
| Sfondo | `--bg` | `#FAFAF8` |
| Sfondo secondario, card | `--surface` | `#EDF0F2` |
| Testo principale, bande scure | `--ink`, `--dark` | `#17212B` |
| Accento (terracotta) | `--accent` | `#D97745` |
| Accento, hover | `--accent-dark` | `#C4642F` |
| Accento per testo | `--accent-ink` | `#A8491B` |
| Accento secondario (petrolio) | `--accent-2` | `#527C85` |
| Petrolio per testo | `--accent-2-ink` | `#3F646C` |

Regole d'uso: sui pulsanti terracotta il testo è sempre `#17212B`, mai bianco. `--accent` ha contrasto 3:1 su fondo chiaro, quindi per testo piccolo e link si usano le varianti `-ink` (5,5:1 e 6,2:1).

## Tipografia

- **Titoli e numeri**: Manrope (pesi 500, 600, 700, 800).
- **Testi ed etichette**: Inter (pesi 400, 500, 600, 700).

Entrambi ospitati in `fonts/`, sottoinsieme latino che copre l'italiano.

## Novità rispetto alla v1

- Palette: via il blu e l'arancione AWS, dentro fondo caldo, terracotta e petrolio.
- Tipografia: da una sola famiglia (Inter) a Manrope per i titoli e Inter per i testi, con titoli molto più grandi.
- Forme: pulsanti a pillola, raggi più ampi, header chiaro con sfocatura.
- Nuovi componenti: hero con ritratto, aree numerate, banda dei numeri, card progetto (sfida, ruolo, approccio, risultato), principi, sezione espandibile, citazione.
- Rimossi: card servizio generiche, badge dei numeri nell'hero, segnaposto con icona.
- Accessibilità e movimento: reveal discreto che rispetta `prefers-reduced-motion`.

## Licenze

- **Manrope e Inter**: SIL Open Font License 1.1, testo in `fonts/OFL-LICENSE.txt`. Uso commerciale e self-hosting permessi.
- **Il resto (CSS, HTML, documentazione)**: nessuna licenza è inclusa. Senza una licenza il codice resta di tua proprietà con tutti i diritti riservati. Se vuoi permetterne il riuso, aggiungi un file `LICENSE` (ad esempio MIT).
- **Ritratto in `assets/`**: fotografia di Alessandro Martellone, non riutilizzabile da terzi.
