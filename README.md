# Build Your Own Interactive Textbook: High School AI Workshop

A 60-minute hands-on workshop and student toolkit for grades 9 through 12 (ages 14 to 18). Instead of using AI to shortcut homework, students use reusable prompt **Recipes** to turn verified class material into playable HTML simulations, printable one-page A4 exam posters, audio study guides, and Socratic practice sessions.

## Live Workshop Kit

Every file in this repository is self-contained HTML, CSS, SVG, and vanilla JavaScript with zero build step. Open any page locally via `file://` or host the root folder on GitHub Pages (`https://aarora79.github.io/high-school-ai/`):

| File | Purpose |
| :--- | :--- |
| **[`index.html`](index.html)** | **Student Companion Hub (QR Landing Page):** Interactive topic picker across grades 9-12 STEM and humanities, live auto-filled copy-paste Recipes, a built-in browser HTML runner for locked-down Chromebooks, and free study tool links. |
| **[`slides.html`](slides.html)** | **16:9 Presenter Slide Deck:** 14-slide browser deck with keyboard navigation (`ArrowRight` / `ArrowLeft`, `N` for speaker notes), the interactive "Spot the AI Lie" warmup slide, and Print-to-PDF support. |
| **[`handout.html`](handout.html)** | **One-Page Printable A4 Student Handout:** Single-sheet (`210mm x 297mm`) take-home reference covering the three Recipes, the four-tool study stack, and the three verification rules. |
| **[`examples/projectile-motion-explainer.html`](examples/projectile-motion-explainer.html)** | **Sample Pre-Built High School Explainer:** Interactive Physics Projectile Motion simulator built with Recipe 1, featuring angle/speed/gravity sliders, live trajectory canvas, worked numbers before formulas, Top 3 Exam Traps, and a 3-question self-check quiz. |
| **[`docs/session-plan.md`](docs/session-plan.md)** | **Facilitator Guide & Run-of-Show:** Minute-by-minute 55-minute schedule (+ 5-minute buffer), teacher pre-flight IT checklist, and Chromebook fallback modes. |

## 60-Minute Session Map

1. **00:00 - 00:07 | Cold Open & 45-Second Live Build:** Demo real self-teaching projects ([Orbital Data Centers](https://github.com/aarora79/orbital-data-centers) 3D animations and A4 posters, plus [Personal Knowledge Base](https://github.com/aarora79/personal-knowledge-base)), then paste Recipe 1 live to turn a student's class topic into an interactive simulation in 45 seconds.
2. **00:07 - 00:16 | Five Shifts in Modern AI:** Generative interfaces, step-by-step reasoning models, tool-using agents via Model Context Protocol ([MCP Gateway Registry](https://github.com/agentic-community/mcp-gateway-registry)), offline laptop models (Ollama), and the gigawatt cooling frontier ($Q = \epsilon \sigma A T^4$).
3. **00:16 - 00:22 | Why One-Line Prompts Fail + "Spot the AI Lie":** Anatomy of a structured Recipe ([my-ai-assets](https://github.com/aarora79/my-ai-assets)) followed by a 60-second classroom hallucination hunt.
4. **00:22 - 00:45 | Two-Round Hands-On Studio Lab:** Round 1 builds an interactive explainer on an upcoming exam topic; Round 2 audits the output for mistakes, fixes one weak spot, or generates a printable A4 poster, closing with student demos.
5. **00:45 - 00:52 | Free Student AI Stack & Three Habits:** NotebookLM, Gemini Canvas / Claude Artifacts, Perplexity, and GitHub Pages, paired with the Close-the-Lid Test.
6. **00:52 - 00:55 | Q&A & Weekend Challenge** *(+ 5-minute bell buffer)*.

## Further Learning Paths

- **[`ai-everyday-life`](https://github.com/aarora79/ai-everyday-life):** Weekend introduction to practical AI workflows for non-coders.
- **[`ai-learning-path`](https://github.com/aarora79/ai-learning-path):** Six-week hands-on curriculum covering Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), local models, and agents.
- **[`my-ai-assets`](https://github.com/aarora79/my-ai-assets):** Production prompt skills for technical explainers, print-ready A4 posters, and clean writing.
- **[`k8s-book`](https://aarora79.github.io/k8s-book/):** Example of learning complex systems by rebuilding them from scratch on GitHub Pages.

## Local Preview

Open `index.html` directly in any modern browser, or start a local static server:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## License

MIT
