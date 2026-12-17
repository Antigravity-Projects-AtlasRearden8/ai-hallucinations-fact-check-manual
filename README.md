# AI Hallucinations & Fact-Check Manual

A plain-English, step-by-step field manual for everyday AI users and students. Learn how to spot fabricated citations, fake dates, and plausible-sounding nonsense—without wasting half an hour blindly Googling every sentence.

Created by **Asdale Dynamics, LLC**.

## What Is Inside

- **[01. Why AI Makes Things Up](docs/01-why-ai-hallucinates.md)** — How large language models predict words instead of looking up facts, and the five biggest red flags to watch for.
- **[02. Spotting Fake Citations, Dates, and Stats](docs/02-spotting-fake-citations-and-dates.md)** — Concrete examples of fabricated academic papers, bogus legal cases, invented historical dates, and how to verify them in under 60 seconds.
- **[03. The 3-Minute Fact-Check Checklist](docs/03-three-minute-fact-check-checklist.md)** — A repeatable triage workflow (Green, Yellow, Red claims) so you only verify what actually matters.
- **[04. Prompt Habits That Cut Hallucinations](docs/04-prompt-habits-that-prevent-errors.md)** — Copy-paste prompts that force AI to show its uncertainty, separate facts from guesses, and stop inventing sources.
- **[Static HTML Site](site/index.html)** — A clean, offline-ready web version of the manual with interactive checklists and copy-paste prompt cards.

## Usage

You can read the Markdown guides directly in `docs/`, or view the offline-ready static HTML site in your browser.

### Option 1: Open the static site locally with Python

```bash
cd site
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser.

### Option 2: Open the HTML file directly

```bash
xdg-open site/index.html
```

(On macOS, use `open site/index.html`.)

### Option 3: Read the Markdown manual

Start with [docs/01-why-ai-hallucinates.md](docs/01-why-ai-hallucinations.md) and follow the links at the bottom of each chapter.

## License

MIT License — Copyright (c) 2026 Asdale Dynamics, LLC. See [LICENSE](LICENSE) for details.
