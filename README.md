# Build Your Own Interactive Textbook: High School AI Workshop

<img src="img/logo.png" alt="Interactive Textbook AI Studio Logo" width="88" align="left" style="margin-right:16px;margin-bottom:8px">

A 60-minute hands-on AI workshop and student toolkit for grades 9 through 12 (ages 14 to 18). Students bring one page of class notes, turn it into a playable HTML simulation with a structured Recipe, catch the AI's mistakes, and explain the idea back with the laptop shut. The session closes with three ideas for thinking about AI. The kit also covers printable A4 exam posters, two-host audio guides, and Socratic practice drills.

**Live Workshop Hub:** [https://aarora79.github.io/high-school-ai/](https://aarora79.github.io/high-school-ai/) · **Logo Assets:** [`img/logo.svg`](img/logo.svg) · [`img/logo.png`](img/logo.png)

<br clear="left">

## Session Arc (60 Minutes)

The deck opens with a demo and saves the big-picture talk for the end, after students have built something.

1. **Hook (Slides 1-3, 00:00 to 00:08):** A live build from a topic a student names, then a 60-second game: two polished AI paragraphs, three wrong facts.
2. **Method (Slides 4-6, 00:08 to 00:14):** The study loop (your notes and a Recipe go in, a tool you can poke comes out, you check it), the four steps of the Feynman technique, and one idea worked through two tries on paper.
3. **Worked examples (Slides 7-9, 00:14 to 00:18):** A one-line prompt beside Recipe 1, one finished explainer with the Recipe rule behind each part, and three finished explainers to open (Physics, Biology, Economics). Every screenshot links to the live page under `examples/`.
4. **Studio (Slides 10-13, 00:18 to 00:48):** Round 1 build (15 min), a close-the-lid test on paper (3 min), Round 2 check and fix (8 min), and a student demo reel (4 min). Students spend 23 minutes at the keyboard.
5. **Bigger picture (Slides 14-18, 00:48 to 00:56, then Q&A):** Three ideas from [**On AI: three ideas that are informing my thinking**](https://aarora79.github.io/explainers/on-ai/) (David Deutsch, Sayash Kapoor and Arvind Narayanan, Terence Tao), each tied to what the room just did; two recent changes students can check for themselves (Olympiad math and laptop models); the free four-tool stack; three study habits; and a weekend challenge.

Ask students to bring one page of class notes, and bring blank paper for the close-the-lid test.

## Live Workshop Kit

Every web asset in this repository is self-contained HTML, CSS, SVG, and vanilla JavaScript with zero build step, paired with ready-to-print PDF exports.

> **Note on clickable PDF links:** GitHub's `blob/main/*.pdf` code viewer flattens PDF pages into static images and disables hyperlinks. Use the **Live Web / Clickable PDF** links below (served via GitHub Pages) or download the `.pdf` files and open them in Chrome, Safari, or Preview so every link and QR card is clickable.

| Asset | Live Web / Clickable PDF | Repo Source | Purpose |
| :--- | :--- | :--- | :--- |
| **Student Companion Hub** | [**Open Hub**](https://aarora79.github.io/high-school-ai/) | [`index.html`](index.html) | Interactive topic picker across grades 9-12 STEM and humanities, a class-notes box that feeds every Recipe, auto-filled copy-paste Recipes, built-in Chromebook HTML runner, and free study tool links. |
| **16:9 Presenter Slide Deck** | [**Live Slides**](https://aarora79.github.io/high-school-ai/slides.html) · [**Clickable PDF**](https://aarora79.github.io/high-school-ai/slides.pdf) | [`slides.html`](slides.html) · [`slides.pdf`](slides.pdf) | 18-slide deck in the Meru colour system (`ArrowRight` / `ArrowLeft`, `N` for speaker notes, countdown timers on the lab slides, the "three wrong facts" game on Slide 3, the study-loop diagram on Slide 4, the Feynman worked example on Slide 6, linked sample explainers on Slides 8 and 9, and the `on-ai` pictures on Slide 14). Screenshots live in `img/shots/`. Present from the live HTML: the PDF prints the Slide 3 answers. |
| **Two-Page A4 Poster & Handout** | [**Live Poster**](https://aarora79.github.io/high-school-ai/handout.html) · [**Clickable PDF**](https://aarora79.github.io/high-school-ai/handout.pdf) | [`handout.html`](handout.html) · [`handout.pdf`](handout.pdf) | Front-and-back A4 poster in the Meru poster system with embedded fonts, study-loop diagram, all three Recipes, three ideas and two recent changes in AI, and the four-tool free stack. |
| **Sample Physics Explainer** | [**Open Physics Lab**](https://aarora79.github.io/high-school-ai/examples/projectile-motion-explainer.html) | [`examples/projectile-motion-explainer.html`](examples/projectile-motion-explainer.html) | Interactive AP Physics Projectile Motion simulator (speed, angle, and gravity sliders, live velocity vectors, air-drag toggle, Top 3 Exam Traps, and quiz). |
| **Sample Biology Explainer** | [**Open Biology Lab**](https://aarora79.github.io/high-school-ai/examples/enzyme-reaction-explainer.html) | [`examples/enzyme-reaction-explainer.html`](examples/enzyme-reaction-explainer.html) | Interactive Biology Enzyme & Denaturation lab (temperature, pH, and substrate sliders, activation-energy hurdle graph, unfolding active site, and quiz). |
| **Sample Economics Explainer** | [**Open Economics Lab**](https://aarora79.github.io/high-school-ai/examples/supply-demand-explainer.html) | [`examples/supply-demand-explainer.html`](examples/supply-demand-explainer.html) | Interactive Economics Supply, Demand & Price Ceilings simulator (curve shifts, binding vs. non-binding caps, shortages, deadweight loss, and quiz). |

## Event Flyer Options (`flyers/`)

| Date Option | Live HTML | Clickable Print PDF | Repo Files |
| :--- | :--- | :--- | :--- |
| **Monday, Jan 4, 2027 · 6 to 7 p.m.** | [Open HTML](https://aarora79.github.io/high-school-ai/flyers/flyer-2027-01-04.html) | [**Open Clickable PDF**](https://aarora79.github.io/high-school-ai/flyers/flyer-2027-01-04.pdf) | [`flyer-2027-01-04.html`](flyers/flyer-2027-01-04.html) · [`.pdf`](flyers/flyer-2027-01-04.pdf) |
| **Wednesday, Jan 20, 2027 · 6 to 7 p.m.** | [Open HTML](https://aarora79.github.io/high-school-ai/flyers/flyer-2027-01-20.html) | [**Open Clickable PDF**](https://aarora79.github.io/high-school-ai/flyers/flyer-2027-01-20.pdf) | [`flyer-2027-01-20.html`](flyers/flyer-2027-01-20.html) · [`.pdf`](flyers/flyer-2027-01-20.pdf) |
| **Wednesday, Feb 3, 2027 · 6 to 7 p.m.** | [Open HTML](https://aarora79.github.io/high-school-ai/flyers/flyer-2027-02-03.html) | [**Open Clickable PDF**](https://aarora79.github.io/high-school-ai/flyers/flyer-2027-02-03.pdf) | [`flyer-2027-02-03.html`](flyers/flyer-2027-02-03.html) · [`.pdf`](flyers/flyer-2027-02-03.pdf) |

## Further Reading & Open-Source Learning Paths

- **[`explainers/on-ai`](https://aarora79.github.io/explainers/on-ai/):** Visual essay on three ideas anchoring how to think about AI (David Deutsch, Sayash Kapoor & Arvind Narayanan, and Terence Tao).
- **[`aarora79.github.io`](https://aarora79.github.io/):** Full gallery of technical explainers, architecture infographics, and online books (such as [`k8s-book`](https://aarora79.github.io/k8s-book/)).
- **[`ai-everyday-life`](https://github.com/aarora79/ai-everyday-life):** Weekend introduction to practical AI workflows for non-coders.
- **[`ai-learning-path`](https://github.com/aarora79/ai-learning-path):** Six-week hands-on curriculum covering Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), local models, and agents.
- **[`meru`](https://github.com/aarora79/meru):** Private personal AI assistant running open-weight models locally on Mac, Linux, and Windows via Ollama.
- **[`my-ai-assets`](https://github.com/aarora79/my-ai-assets):** Reusable prompt skills for technical explainers, print-ready A4 posters, and clean writing.

## Local Preview & Re-Printing PDFs

Open `index.html` directly in any modern browser, or start a local static server:

```sh
python3 -m http.server 8000
```

The PDFs are printed from the HTML with headless Chrome. After you edit an HTML file, re-print its PDF from the repo root:

```sh
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
for f in slides handout flyers/flyer-2027-01-04 flyers/flyer-2027-01-20 flyers/flyer-2027-02-03; do
  "$CHROME" --headless=new --no-pdf-header-footer --print-to-pdf="$f.pdf" "file://$PWD/$f.html"
done
```

## License

MIT
