# Prakrit Verb Conjugation

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/svyoma/prakrit-verb-app)](https://github.com/svyoma/prakrit-verb-app/commits/main)
[![Repo Size](https://img.shields.io/github/repo-size/svyoma/prakrit-verb-app)](https://github.com/svyoma/prakrit-verb-app)
[![Issues](https://img.shields.io/github/issues/svyoma/prakrit-verb-app)](https://github.com/svyoma/prakrit-verb-app/issues)
[![Pull Requests](https://img.shields.io/github/issues-pr/svyoma/prakrit-verb-app)](https://github.com/svyoma/prakrit-verb-app/pulls)

A web application that generates Prakrit verb conjugations across tenses, moods, voices, and dialects.

**Live App:** [prakrit-verb-app.vercel.app](https://prakrit-verb-app.vercel.app)

**Related Projects:**
- [Prakrit Noun Form Generator](https://prakrit-noun.vercel.app) — Generate noun declension forms in Prakrit
- [Prakrit Verb Form Analyzer](https://prakrit-verb-parser.onrender.com) — Analyze and parse Prakrit verb forms

## Features

- **Tense & Mood:** Present, Past, Future tense and Imperative mood conjugations
- **Three Dialects:** Maharashtri, Shauraseni, and Magadhi Prakrit
- **Active & Passive Voice** support
- **Dual Script Output:** Devanagari and Harvard-Kyoto transliteration
- **Vowel-Ending Separation:** Forms from vowel-ending roots are grouped by stem variant (with and without -a)
- **Copy to Clipboard** and **CSV Export** for easy sharing
- **Accepts Devanagari or Harvard-Kyoto** input
- **Responsive** layout for mobile and desktop

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Python (Flask)
- **Transliteration:** [Aksharamukha](https://github.com/virtualvinodh/aksharamukha)
- **Hosting:** [Vercel](https://vercel.com)

## Deployment

This project includes a `vercel.json` for zero-config deployment on Vercel.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fsvyoma%2Fprakrit-verb-app)

To deploy manually, connect your GitHub repository to Vercel and it will deploy automatically on every push.

## Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/svyoma/prakrit-verb-app.git
   cd prakrit-verb-app
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate        # macOS/Linux
   venv\Scripts\activate           # Windows
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Run the app:
   ```bash
   python app.py
   ```

5. Open [http://localhost:5000](http://localhost:5000) in your browser.

## Usage

The page posts to `POST /generate` with the form fields `word` (the root), `gender` (the tense: `present`, `past`, `future` or `imperative`), `voice` (`active` or `passive`) and `dialect` (`maharastri`, `shauraseni` or `magadhi`):

```bash
curl -s -d word=gam -d gender=present -d voice=active -d dialect=maharastri http://localhost:5000/generate
```

The reply has `baseStem`, `vowelEnding` and `forms`, a list of rows. Part of the first row, with the Unicode unescaped:

```json
{"case": "Third Person",
 "hk": {"sg": ["gama_i", "gamae", "game_i"]},
 "devanagari": {"sg": ["गमइ", "गमए", "गमेइ"]}}
```

For roots ending in i or u the final vowel is changed to e or o in most cases but, by design, not in about 1 request in 20, so results for such roots can differ between runs.

## Contributing

Pull requests are welcome! Ideas for contribution:

- Add more tense/mood combinations
- Improve dialect-specific rules
- Enhance the UI or add new export formats

## License

[MIT](LICENSE). You are free to use, copy and modify this software, including commercially, provided the copyright and licence notice is kept in all copies or substantial portions.

To credit it, keep the `LICENSE` file with the code and, where you describe your project, add:

> Based on Prakrit Verb Conjugation by Vyom A. Shah (https://github.com/svyoma), MIT License.

Transliteration is provided by [Aksharamukha](https://github.com/virtualvinodh/aksharamukha), a separate project under its own licence.
