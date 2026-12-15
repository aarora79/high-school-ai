# Build Your Own Interactive Textbook: High School AI Workshop

A 60-minute hands-on AI workshop and student toolkit for grades 9 through 12 (ages 14 to 18). Students use reusable prompt **Recipes** to turn verified class notes into playable HTML simulations, printable A4 exam posters, two-host audio study guides, and no-spoilers Socratic practice sessions.

## Live Workshop Kit

Every web asset in this repository is self-contained HTML, CSS, SVG, and vanilla JavaScript with zero build step, paired with ready-to-print PDF exports (`https://aarora79.github.io/high-school-ai/`):

| File | Purpose |
| :--- | :--- |
| **[`index.html`](index.html)** | **Student Companion Hub (QR Landing Page):** Interactive topic picker across grades 9-12 STEM and humanities, live auto-filled copy-paste Recipes, a built-in browser HTML runner for locked-down Chromebooks, and free study tool links. |
| **[`slides.html`](slides.html) & [`slides.pdf`](slides.pdf)** | **16:9 Presenter Slide Deck (Meru Colour System):** 14-slide browser deck (`ArrowRight` / `ArrowLeft`, `N` for speaker notes, interactive "Spot the Two AI Lies" warmup on Slide 7) plus clickable PDF export. |
| **[`handout.html`](handout.html) & [`handout.pdf`](handout.pdf)** | **Two-Page Printable A4 Poster & Student Handout (Meru Poster System):** Front-and-back A4 sheet with embedded fonts, study-loop architecture diagram, all three Recipes, the four-tool free stack, and clickable PDF links. |
| **[`examples/projectile-motion-explainer.html`](examples/projectile-motion-explainer.html)** | **Sample Pre-Built High School Explainer:** Interactive AP Physics Projectile Motion simulator built with Recipe 1 (speed, angle, and planetary-gravity sliders, live velocity vectors, air-drag toggle, worked numbers before formulas, Top 3 Exam Traps, and a 3-question quiz). |
| **[`flyers/`](flyers/)** | **Printable US Letter Event Flyers (HTML + Clickable PDF):** Three date variants for January and February 2027 (`flyer-2027-01-04`, `flyer-2027-01-20`, `flyer-2027-02-03` at 6:00 p.m.). |

## Event Flyer Options (`flyers/`)

| Date Option | HTML Source | Clickable Print PDF |
| :--- | :--- | :--- |
| **Monday, Jan 4, 2027 · 6 to 7 p.m.** | [`flyers/flyer-2027-01-04.html`](flyers/flyer-2027-01-04.html) | [`flyers/flyer-2027-01-04.pdf`](flyers/flyer-2027-01-04.pdf) |
| **Wednesday, Jan 20, 2027 · 6 to 7 p.m.** | [`flyers/flyer-2027-01-20.html`](flyers/flyer-2027-01-20.html) | [`flyers/flyer-2027-01-20.pdf`](flyers/flyer-2027-01-20.pdf) |
| **Wednesday, Feb 3, 2027 · 6 to 7 p.m.** | [`flyers/flyer-2027-02-03.html`](flyers/flyer-2027-02-03.html) | [`flyers/flyer-2027-02-03.pdf`](flyers/flyer-2027-02-03.pdf) |

## Further Open-Source Learning Paths

- **[`ai-everyday-life`](https://github.com/aarora79/ai-everyday-life):** Weekend introduction to practical AI workflows for non-coders.
- **[`ai-learning-path`](https://github.com/aarora79/ai-learning-path):** Six-week hands-on curriculum covering Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), local models, and agents.
- **[`meru`](https://github.com/aarora79/meru):** Private personal AI assistant running open-weight models locally on Mac, Linux, and Windows via Ollama.
- **[`my-ai-assets`](https://github.com/aarora79/my-ai-assets):** Reusable prompt skills for technical explainers, print-ready A4 posters, and clean writing.
- **[`k8s-book`](https://aarora79.github.io/k8s-book/) & [`orbital-data-centers`](https://aarora79.github.io/orbital-data-centers/):** Examples of learning advanced engineering and physics domains by building interactive models from first principles.

## Local Preview & Re-Printing PDFs

Open `index.html` directly in any modern browser, or start a local static server:

```sh
python3 -m http.server 8000
```

To regenerate PDFs with clickable links via headless Chrome on macOS:

```sh
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
  --no-pdf-header-footer --print-to-pdf=slides.pdf "file://$PWD/slides.html"

"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
  --no-pdf-header-footer --print-to-pdf=handout.pdf "file://$PWD/handout.html"
```

## License

MIT
