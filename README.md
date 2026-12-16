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

## Contributing

Pull requests are welcome! Ideas for contribution:

- Add more tense/mood combinations
- Improve dialect-specific rules
- Enhance the UI or add new export formats

## License

This project is licensed under the [MIT License](LICENSE).
