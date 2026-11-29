# Inglés — English Vocabulary Learning Tools

**▶ Play online: [alejduin.github.io/ingles](https://alejduin.github.io/ingles/)**

A suite of interactive, client-side web applications designed to help Spanish-speaking children (ages 8+) learn English vocabulary through gamified experiences. Built with vanilla HTML, CSS, and JavaScript — no build tools or server required.

## Games

| Game | File | Type | Vocabulary |
|------|------|------|------------|
| **Trivia Unidad 5** | [`vocabulario-unidad.html?data=words-05.json`](https://alejduin.github.io/ingles/vocabulario-unidad.html?data=words-05.json) | Reusable multiple-choice quiz | Unit 5: Adjectives, Colors, Animals, Nature, Clothing, Verbs (89 words) |
| **Trivia Unidad 1** | [`vocabulario-unidad.html?data=words-01.json`](https://alejduin.github.io/ingles/vocabulario-unidad.html?data=words-01.json) | Reusable multiple-choice quiz | Unit 1: Events, Sports, Feelings (-ed), Descriptions (-ing) (26 words) |
| **Trivia Unidad 2** | [`vocabulario-unidad.html?data=words-02.json`](https://alejduin.github.io/ingles/vocabulario-unidad.html?data=words-02.json) | Reusable multiple-choice quiz | Unit 2: Actions, Nature, Gerunds (27 words) |
| **Trivia Unidad 10** | [`vocabulario-unidad.html?data=words-10.json`](https://alejduin.github.io/ingles/vocabulario-unidad.html?data=words-10.json) | Reusable multiple-choice quiz | Unit 10: Transport, Energy, Quantifiers, Places (27 words) |
| **Adivinanzas Unidad 5** | [`trivia.html?data=riddles-05.json`](https://alejduin.github.io/ingles/trivia.html?data=riddles-05.json) | Reusable riddle quiz — read an English clue, pick what it describes | Unit 5 (12 questions) |
| **Adivinanzas Unidad 10** | [`trivia.html?data=riddles-10.json`](https://alejduin.github.io/ingles/trivia.html?data=riddles-10.json) | Reusable riddle quiz — read an English clue, pick what it describes | Unit 10 (12 questions) |
| **Science · Sentidos y cuerpo** | [`vocabulario-unidad.html?data=words-science-cuerpo.json`](https://alejduin.github.io/ingles/vocabulario-unidad.html?data=words-science-cuerpo.json) | Reusable multiple-choice quiz | Science: Senses, Organ Systems, Food/Nutrients, Teeth (50 words) |
| **Science · Comida y verbos** | [`vocabulario-unidad.html?data=words-science-comida.json`](https://alejduin.github.io/ingles/vocabulario-unidad.html?data=words-science-comida.json) | Reusable multiple-choice quiz | Science: Food/Body, Teeth, Action Verbs, Adjectives (55 words) |

Every word-quiz entry also gets two more buttons in the menu, built from the same JSON with nothing to add to `units.json`: **Tarjetas** (flashcards, [`vocabulario.html?data=words-NN.json`](https://alejduin.github.io/ingles/vocabulario.html?data=words-05.json)) before it and **Unir** (matching, [`emparejar.html?data=words-NN.json`](https://alejduin.github.io/ingles/emparejar.html?data=words-05.json)) after it.

The old `vocabulario-science.html` and `triviaScience.html` are now one-line redirects to the two Science entries above, so bookmarks keep working.

## How to Use

**Online:** visit [alejduin.github.io/ingles](https://alejduin.github.io/ingles/) — nothing to install.

**Locally:** open any `.html` file directly in a modern web browser. No server or installation needed.

### Game Mechanics

- **Tarjetas** (`vocabulario.html`): flip cards with the emoji and the English word; tap to see the Spanish. A 🔊 button on each card speaks the word without flipping it. Topic filters come from the JSON's `cat` (a sliding row on phones). The old `vocabulario.html` link with no `?data=` opens Unit 5.
- **Trivia** (`vocabulario-unidad.html`): played in **rounds of 10**, with a pause screen between rounds. The order and current round are saved, so the child can leave and pick up where they stopped. Three modes from the same `words-NN.json`, chosen at the start (or with `&modo=`):
  - **Reconocer** — English → Spanish. Listening first is mandatory by design: the options stay covered (🔒) until the 🔊 button or the card is tapped.
  - **Recordar** — Spanish → English, options in English. No listen button (it would give the answer away); the word is spoken after a correct answer instead.
  - **Escribir** — type the English word. Case, extra spaces and punctuation are ignored; `a / b` accepts either. 💡 Pista fills in one more letter. After two misses the word is shown and must be typed to continue. Also spoken after a correct answer.
  - Wrong options come **from the same category** when it has enough words, so the question can't be solved by elimination.
  - Only first-try answers score (a hint counts as a miss). The end screen shows "X de N a la primera", lists the missed words and offers a review round with only those.
  - Audio: the system's `en-US` voice (`speechSynthesis`) first; Google Translate TTS only if the device has no English voice.
- **Unir** (`emparejar.html`): two columns, English | Spanish. Tap a word on each side to join them; tapping an English word also speaks it. Rounds of 5–6 pairs (split evenly, so no tiny last round) that fit a 390 px phone without scrolling. A wrong pair shakes and that English word goes to the end-of-round list. Round progress is saved; on return it asks "¿Seguimos?". It records only the star score, not "words to review", so the menu doesn't count the same words twice.
- **Progress** is saved per device in `localStorage` (`ingles:progreso`, `ingles:ultimo`). The menu turns it into stars (best first-try score: 90 %+ three, 70 %+ two, otherwise one), a "Sigue aquí" tag on the last game opened, and a "palabras por repasar" counter. If storage is blocked the games and menu still work.

## Tech Stack

- **HTML / CSS / JavaScript** — no frameworks or bundlers
- **Tailwind CSS** (CDN) — utility-first styling
- **Google Fonts** — Baloo 2 (headings), Nunito (text), Noto Color Emoji (consistent emoji across systems)
- **Google Translate TTS** — audio pronunciation
- **Web Speech API** — fallback TTS

## Vocabulary Data

There are two storage strategies in this repo:

**1. Reusable quiz (`vocabulario-unidad.html`)** — loads its vocabulary from an external JSON file selected by the `?data=` query parameter (e.g. `vocabulario-unidad.html?data=words-01.json`). This is the recommended approach for new units: no HTML duplication, just drop a new `words-NN.json`.

The JSON schema (see `words-10.json` for a full example):

```jsonc
{
  "schemaVersion": 1,
  "meta": {
    "unit": "10",
    "title": "Unidad 10",
    "subtitle": "Transporte, energía y cuantificadores",
    "theme": "sky"                       // sky | amber | emerald | violet | rose
  },
  "categories": [                        // optional: nice labels for the category badge
    { "name": "Transporte", "label": "Transporte (Transportation)", "icon": "🚑" }
  ],
  "words": [
    { "en": "ambulance", "es": "ambulancia", "icon": "🚑", "cat": "Transporte" }
  ]
}
```

Notes:
- `id` is **not** written by hand. The loader assigns it from the array position, so you can insert or remove words without renumbering.
- `icon` and `cat` are optional (defaults: `📘` / `General`).
- A plain array `[ {...}, {...} ]` is also accepted for compatibility.
- The theme can also be forced via `?theme=amber`.

**2. Riddle quiz (`trivia.html`)** — same `?data=` mechanism, different content shape. Drop a new `riddles-NN.json` to add a unit (see `riddles-10.json`):

```jsonc
{
  "schemaVersion": 1,
  "meta": {
    "unit": "10",
    "title": "Unidad 10",
    "subtitle": "Lee la pista y adivina de qué se habla",
    "theme": "sky"
  },
  "questions": [
    {
      "question": "It uses flashing lights when it drives on busy streets.",
      "correct_answers": ["ambulance"],          // always an array, even with one
      "incorrect_answers": ["taxi", "carpool"]
    },
    {
      "question": "Which of these make clean energy? Choose ALL the correct answers.",
      "correct_answers": ["wind turbine", "solar panel"],
      "incorrect_answers": ["traffic jam"]
    }
  ]
}
```

Notes:
- `correct_answers` is **always an array**. When it holds more than one answer the question switches itself to "choose all that apply": options become toggles and a **Comprobar** button appears. A question is scored right only if the selected set matches exactly.
- Options shown = correct + incorrect, shuffled. Three total is the norm; the page does not hardcode it.
- `id` is **not** written by hand, same as `words-NN.json`.
- A plain array and the older `"correct_answer": "string"` field are both still accepted, so files written before this schema keep working.
- Validation is strict and the error names the offending question, e.g. *"La pregunta 3 repite «taxi» como correcta e incorrecta a la vez"*.

There are no inline word lists left: every game reads a JSON file.

## Project Structure

```
ingles/
├── index.html                    # landing page, builds its menu from units.json
├── units.json                    # manifest: games, units, next exam
├── vocabulario.html              # Reusable flashcards, same words-*.json
├── trivia.html                   # Reusable riddle quiz, reads ?data=<file>.json
├── vocabulario-unidad.html       # Reusable word quiz, reads ?data=<file>.json
├── emparejar.html                # Reusable matching game, same words-*.json
├── words-01.json                 # Unit 1 vocabulary
├── words-02.json                 # Unit 2 vocabulary
├── words-05.json                 # Unit 5 vocabulary
├── words-10.json                 # Unit 10 vocabulary
├── riddles-05.json               # Unit 5 riddles
├── riddles-10.json               # Unit 10 riddles
├── words-science-cuerpo.json     # Science: senses and body
├── words-science-comida.json     # Science: food and verbs
├── vocabulario-science.html      # redirect to the Science quiz (old link)
├── triviaScience.html            # redirect to the Science quiz (old link)
└── .nojekyll                     # serve files as-is on GitHub Pages
```

Each HTML file is self-contained (HTML + CSS + JS in one file). No shared modules, no build step. `vocabulario-unidad.html` and `trivia.html` read their data from the sibling `words-*.json` / `riddles-*.json` files.

### The menu manifest (`units.json`)

`index.html` holds no game cards. It renders them from `units.json`, so **publishing a game is a data change, not an HTML change** — which is what lets an automated pipeline add a unit without editing markup.

```jsonc
{
  "schemaVersion": 1,
  "exam": {                            // optional: the "next exam" block at the top
    "title": "Examen del 3er trimestre",
    "date": "2026-12-07",              // YYYY-MM-DD; hidden once the date has passed
    "hrefs": ["vocabulario-unidad.html?data=words-13-14.json"]
  },
  "units": {                           // optional: how each unit card looks
    "10": { "icon": "🚑", "topic": "Transporte, energía y materiales" },
    "13-14": { "title": "Unidades 13–14", "icon": "⚙️", "topic": "..." },
    "science": { "title": "Science", "icon": "🔬", "topic": "...", "subject": "ciencia" }
  },
  "categories": [ { "id": "trivia", "icon": "🎯", "label": "Trivia" } ],
  "games": [
    {
      "title": "Trivia – Unit 5",
      "href": "vocabulario-unidad.html?data=words-05.json",
      "icon": "🎯",
      "desc": "Insectos, adjetivos y el mundo que nos rodea.",
      "category": "trivia",            // "vocabulario" = flashcards, "ciencia" = Science subject
      "unit": "5",                     // optional: otherwise taken from words-NN in href
      "label": "Trivia"                // optional: button text (default by game type)
    }
  ]
}
```

Notes:
- Games are **grouped by unit**, newest first, Science last. The unit comes from `unit` or from `words-NN` in the `href`. A unit missing from `units` still renders, as "Unidad N" with the game's `desc` (first letter capitalised), so a unit published by the bot shows up with no manual step; adding it to `units` just gives it a better icon and topic.
- Filters are by subject (Todo / Inglés / Ciencia) and only appear when there is more than one subject.
- The bot merges `games` by `href` and keeps every other top-level key, so `exam` and `units` survive a publish. Hand-added fields on a game (`unit`, `label`) also survive, but fields the bot writes (`icon`, `desc`, `title`) are overwritten if that same unit is republished.
- Hidden categories (`CATEGORIAS_OCULTAS` in `index.html`, today `adivinanzas`) are filtered out in the page, not in the JSON, because the bot rewrites the JSON.
- Adding a unit end to end = write `words-NN.json`, then append one entry to `games`. Nothing else.

### The reusable pages

Both read their content from an external JSON chosen with `?data=`, so a new unit means a new JSON file, never a new HTML file.

| Page | Activity | Data files |
|------|----------|------------|
| `vocabulario-unidad.html` | Translate a single English word into Spanish | `words-NN.json` |
| `trivia.html` | Read an English clue and pick what it describes | `riddles-NN.json` |
| `emparejar.html` | Match English and Spanish words in two columns | `words-NN.json` (the same files as the word quiz) |
| `vocabulario.html` | Flip cards to study before playing | `words-NN.json` (the same files as the word quiz) |

They exercise different skills. The word quiz drills vocabulary recall; the riddle quiz drills reading comprehension, since the answer is only reachable by understanding a whole sentence. Keep them separate rather than merging them. `emparejar.html` and `vocabulario.html` reuse the word-quiz data on purpose: same words, different exercises. The menu adds their buttons automatically around each `vocabulario-unidad.html` entry (`conDerivados` in `index.html`), in the order Tarjetas, Trivia, Unir: study first, then practise.

Both accept `?theme=` to override the palette (`sky`, `amber`, `emerald`, `violet`, `rose`).

## Deployment

Hosted on **GitHub Pages**, served from the `main` branch (root). Deployment is automatic — every push to `main` republishes the site in ~30 seconds:

```sh
git add -A && git commit -m "your message" && git push
```

There is no build step or workflow file; GitHub Pages serves the HTML directly. The `.nojekyll` file disables Jekyll preprocessing.

### Publishing a unit from a phone

New units don't have to be written by hand. A Telegram bot backed by n8n reads photographs of the textbook pages and commits the JSON:

```
iniciar  →  send the photos  →  procesar  →  confirm  →  committed
```

It writes `words-NN.json`, `riddles-NN.json`, and merges the new cards into `units.json`. The unit number is read from the printed page; `procesar 5` forces it when it can't be found.

`words-05.json` and `riddles-05.json` were produced this way — which is why their word counts and categories differ in style from the hand-written `words-01`/`02`/`10`. See `CLAUDE.md` for the pipeline's architecture and its failure modes.

## Color Themes

| Files | Brand Color |
|-------|-------------|
| `vocabulario.html` | Amber/Yellow (fixed; category colours on the cards) |
| `vocabulario-unidad.html` (default), `trivia.html` (default) | Sky Blue |
| Science JSON files (`meta.theme`) | Green |

The word quiz, Unir and the riddle quiz take their palette from `meta.theme` in the JSON, overridable with `?theme=`. The rest hardcode theirs.

## License

Educational use.
