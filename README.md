# Build Your Own Interactive Textbook: High School AI Workshop

<img src="img/logo.png" alt="Interactive Textbook AI Studio Logo" width="88" align="left" style="margin-right:16px;margin-bottom:8px">

A 60-minute hands-on AI workshop and student toolkit for grades 9 through 12 (ages 14 to 18). Students use reusable prompt **Recipes** to turn verified class notes into playable HTML simulations, printable A4 exam posters, two-host audio study guides, and no-spoilers Socratic practice sessions.

**Live Workshop Hub:** [https://aarora79.github.io/high-school-ai/](https://aarora79.github.io/high-school-ai/) · **Logo Assets:** [`img/logo.svg`](img/logo.svg) · [`img/logo.png`](img/logo.png)

<br clear="left">

## Live Workshop Kit

Every web asset in this repository is self-contained HTML, CSS, SVG, and vanilla JavaScript with zero build step, paired with ready-to-print PDF exports.

> **Note on clickable PDF links:** GitHub's `blob/main/*.pdf` code viewer flattens PDF pages into static images and disables hyperlinks. Use the **Live Web / Clickable PDF** links below (served via GitHub Pages) or download the `.pdf` files and open them in Chrome, Safari, or Preview so every link and QR card is clickable.

| Asset | Live Web / Clickable PDF | Repo Source | Purpose |
| :--- | :--- | :--- | :--- |
| **Student Companion Hub** | [**Open Hub**](https://aarora79.github.io/high-school-ai/) | [`index.html`](index.html) | Interactive topic picker across grades 9-12 STEM and humanities, auto-filled copy-paste Recipes, built-in Chromebook HTML runner, and free study tool links. |
| **16:9 Presenter Slide Deck** | [**Live Slides**](https://aarora79.github.io/high-school-ai/slides.html) · [**Clickable PDF**](https://aarora79.github.io/high-school-ai/slides.pdf) | [`slides.html`](slides.html) · [`slides.pdf`](slides.pdf) | 14-slide deck in the Meru colour system (`ArrowRight` / `ArrowLeft`, `N` for speaker notes, interactive "Spot the Two AI Lies" warmup on Slide 7). |
| **Two-Page A4 Poster & Handout** | [**Live Poster**](https://aarora79.github.io/high-school-ai/handout.html) · [**Clickable PDF**](https://aarora79.github.io/high-school-ai/handout.pdf) | [`handout.html`](handout.html) · [`handout.pdf`](handout.pdf) | Front-and-back A4 poster in the Meru poster system with embedded fonts, study-loop diagram, all three Recipes, and the four-tool free stack. |
| **Sample Physics Explainer** | [**Open Physics Lab**](https://aarora79.github.io/high-school-ai/examples/projectile-motion-explainer.html) | [`examples/projectile-motion-explainer.html`](examples/projectile-motion-explainer.html) | Interactive AP Physics Projectile Motion simulator (speed, angle, and gravity sliders, live velocity vectors, air-drag toggle, Top 3 Exam Traps, and quiz). |
| **Sample Biology Explainer** | [**Open Biology Lab**](https://aarora79.github.io/high-school-ai/examples/enzyme-reaction-explainer.html) | [`examples/enzyme-reaction-explainer.html`](examples/enzyme-reaction-explainer.html) | Interactive Biology Enzyme & Denaturation lab (temperature, pH, and substrate sliders, activation-energy hurdle graph, unfolding active site, and quiz). |
| **Sample Economics Explainer** | [**Open Economics Lab**](https://aarora79.github.io/high-school-ai/examples/supply-demand-explainer.html) | [`examples/supply-demand-explainer.html`](examples/supply-demand-explainer.html) | Interactive Economics Supply, Demand & Price Ceilings simulator (curve shifts, binding vs. non-binding caps, shortages, deadweight loss, and quiz). |

## Event Flyer Options (`flyers/`)

| Date Option | Live HTML | Clickable Print PDF | Repo Files |
| :--- | :--- | :--- | :--- |
| **Monday, Jan 4, 2027 · 6 to 7 p.m.** | [Open HTML](https://aarora79.github.io/high-school-ai/flyers/flyer-2027-01-04.html) | [**Open Clickable PDF**](https://aarora79.github.io/high-school-ai/flyers/flyer-2027-01-04.pdf) | [`flyer-2027-01-04.html`](flyers/flyer-2027-01-04.html) · [`.pdf`](flyers/flyer-2027-01-04.pdf) |
| **Wednesday, Jan 20, 2027 · 6 to 7 p.m.** | [Open HTML](https://aarora79.github.io/high-school-ai/flyers/flyer-2027-01-20.html) | [**Open Clickable PDF**](https://aarora79.github.io/high-school-ai/flyers/flyer-2027-01-20.pdf) | [`flyer-2027-01-20.html`](flyers/flyer-2027-01-20.html) · [`.pdf`](flyers/flyer-2027-01-20.pdf) |
| **Wednesday, Feb 3, 2027 · 6 to 7 p.m.** | [Open HTML](https://aarora79.github.io/high-school-ai/flyers/flyer-2027-02-03.html) | [**Open Clickable PDF**](https://aarora79.github.io/high-school-ai/flyers/flyer-2027-02-03.pdf) | [`flyer-2027-02-03.html`](flyers/flyer-2027-02-03.html) · [`.pdf`](flyers/flyer-2027-02-03.pdf) |

## Further Open-Source Learning Paths

- **[`ai-everyday-life`](https://github.com/aarora79/ai-everyday-life):** Weekend introduction to practical AI workflows for non-coders.
- **[`ai-learning-path`](https://github.com/aarora79/ai-learning-path):** Six-week hands-on curriculum covering Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), local models, and agents.
- **[`meru`](https://github.com/aarora79/meru):** Private personal AI assistant running open-weight models locally on Mac, Linux, and Windows via Ollama.
- **[`my-ai-assets`](https://github.com/aarora79/my-ai-assets):** Reusable prompt skills for technical explainers, print-ready A4 posters, and clean writing.
- **[`aarora79.github.io`](https://aarora79.github.io/):** Full gallery of technical explainers, architecture infographics, and online books (such as [`k8s-book`](https://aarora79.github.io/k8s-book/)).

## Local Preview & Re-Printing PDFs

Open `index.html` directly in any modern browser, or start a local static server:

```sh
python3 -m http.server 8000
```

## License

MIT
