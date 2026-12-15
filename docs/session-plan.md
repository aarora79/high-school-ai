# Facilitator Guide & 60-Minute Session Plan (Grades 9-12)

**Workshop Title:** Build Your Own Interactive Textbook: Learning Faster with AI Recipes  
**Audience:** Grades 9 through 12 (ages 14 to 18, mixed STEM and humanities, no coding required)  
**Timing:** 55-minute active run-of-show + 5-minute transition buffer  
**Student Landing Page:** [`index.html`](../index.html) (`https://aarora79.github.io/high-school-ai/`)  
**Presenter Deck:** [`slides.html`](../slides.html)  
**Printable Handout:** [`handout.html`](../handout.html)

---

## 1. Design Notes for Live High School Classrooms

1. **Front-load a live 45-second generation demo:** A 60-minute school block leaves 52 to 55 usable minutes after seating and Wi-Fi login. Building a playable simulation live in the first 7 minutes hooks ninth through twelfth graders before any conceptual slides appear.
2. **Run one shared default mission in Round 1:** Giving thirty students three long prompts at the start of the lab burns 10 minutes on reading. Every student starts together on **Recipe 1 (Feynman Interactive Explainer)** in Round 1, then critiques it or switches to **Recipe 2 (One-Page A4 Poster)** in Round 2.
3. **Eliminate blank-page freeze:** [`index.html`](../index.html) ships with 8 one-click high school topics across STEM and humanities that auto-populate `[TOPIC]`, `[GRADE]`, and `[CLASS NAME]` inside every Recipe.
4. **Handle Chromebook filters and under-18 age gates:** Consumer `claude.ai` accounts enforce an 18+ requirement, and school Google Workspace accounts sometimes disable built-in Canvas previews. [`index.html`](../index.html) includes an embedded **Paste & Run HTML Sandbox** so students using *any* text-only chatbot can paste raw HTML code, run their interactive simulation right inside the browser tab, and download the `.html` file offline.
5. **Bridge high school physics to frontier AI:** Connecting mega-constellation space data centers ([`orbital-data-centers`](https://github.com/aarora79/orbital-data-centers)) to the Stefan-Boltzmann thermal radiation law ($Q = \epsilon \sigma A T^4$) shows students that classroom physics and algebra power real-world AI engineering.

---

## 2. Minute-by-Minute Run of Show

### Block 1: Cold Open & Live 45-Second Build (00:00 - 00:07, 7 min)
- **00:00 - 00:04 | Show three real artifacts you built to learn hard subjects:**
  1. Show a playable 3D browser orbit model and single-sheet A4 poster from [`orbital-data-centers`](https://github.com/aarora79/orbital-data-centers).
  2. Show [`personal-knowledge-base`](https://github.com/aarora79/personal-knowledge-base): raw reading notes compiled into a connected wiki and visual graph.
  3. Open [`examples/projectile-motion-explainer.html`](../examples/projectile-motion-explainer.html) to show what Recipe 1 produces for a high school physics unit.
- **00:04 - 00:07 | Live speed-build:** Ask a student in the front row for a topic from this week's biology, math, or history class. Fill it into Recipe 1 on [`index.html`](../index.html), click **Copy Recipe**, and paste it into Gemini Canvas or Claude Artifacts on the projector.

### Block 2: Five Shifts in Modern AI (00:07 - 00:16, 9 min)
Use Slides 3 through 5 in [`slides.html`](../slides.html):

| Shift | Classroom Takeaway | Real Project Anchor |
| :--- | :--- | :--- |
| **1. Generative Interfaces** | AI writes working HTML simulations, SVG posters, and two-host audio podcasts on demand instead of plain chat text. | `my-ai-assets` Explainer & Poster skills; NotebookLM audio scripts |
| **2. Step-by-Step Reasoning** | Reasoning models pause to test logic and check math before answering, yet still fail when fed false assumptions. | First-principles verification checks |
| **3. Agents & Tool Plugs (MCP)** | Model Context Protocol acts like a universal USB-C port connecting AI agents to calculators, files, and databases behind security rules. | `agentic-community/mcp-gateway-registry` |
| **4. Private Laptop Models** | Open-weight models run offline on a standard laptop via Ollama with zero cloud fees and full privacy. | Local personal AI assistants (*Project Meru*) |
| **5. The Energy & Cooling Wall** | AI clusters draw gigawatts of electricity, pushing engineers to study solar-powered orbital clusters cooled by $Q = \epsilon \sigma A T^4$. | `aarora79/orbital-data-centers` |

### Block 3: Anatomy of a Recipe + "Spot the AI Lie" (00:16 - 00:22, 6 min)
- **00:16 - 00:19 | One-Line Prompt vs. Recipe (Slide 6):** Compare `"Explain photosynthesis"` against the 6-part Feynman Explainer contract: plain hook, 6-word term definitions before jargon, interactive sliders, concrete numbers before general formulas, Top 3 Exam Traps, and a hidden-answer quiz.
- **00:19 - 00:22 | Classroom Game: Spot the AI Lie (Slide 7):** Project the confident AI paragraph on Slide 7 (which slips a subtle physics and history error into polished prose). Give students 60 seconds to vote on the hidden mistake, then click the **Reveal the Trap** button on the slide.

### Block 4: Two-Round Hands-On Studio Lab (00:22 - 00:45, 23 min)
Display Slide 8 (QR code + instructions) and point everyone to [`index.html`](../index.html).

- **00:22 - 00:24 | Topic Pick (2 min):** Students click one of the 8 starter chips on `index.html` (Mitosis vs. Meiosis, Quadratic Parabolas, Causes of World War I, Ionic vs. Covalent Bonding, Projectile Motion, Supply & Demand Price Ceilings, Federalist Debates, or Derivatives) or type a topic from an upcoming test.
- **00:24 - 00:33 | Round 1: Generate Your Interactive Explainer (9 min):** Students copy the auto-filled **Recipe 1**, run it in Gemini Canvas or Claude Artifacts (or paste the generated HTML back into the **Live HTML Sandbox** tab on `index.html`), and test the interactive sliders.
- **00:33 - 00:40 | Round 2: Audit, Fix, or Print-Format (7 min):** Every student inspects their explainer against class notes and sends at least one critique prompt:
  - Fix a wrong unit, missing edge case, or cluttered diagram label.
  - Or run **Recipe 2 (One-Page A4 Exam Poster)** to produce a single-page printable review sheet.
- **00:40 - 00:45 | Student Demo Reel (5 min):** Invite 2 or 3 students (pick at least one STEM topic and one humanities topic) to show what they built for 90 seconds each.

### Block 5: Free Student AI Stack & Three Habits (00:45 - 00:52, 7 min)
Walk through Slides 10 and 11 (mirrored on [`handout.html`](../handout.html)):
1. **NotebookLM:** Upload teacher PDFs, slides, and notes so answers stay grounded in class material, and generate two-host Audio Overviews.
2. **Gemini Canvas & Claude Artifacts:** Render interactive explainers and printable A4 sheets from saved Recipes.
3. **Perplexity:** Find primary sources with clickable citations (and click every link before citing).
4. **GitHub Pages:** Publish saved `.html` explainers into a free student portfolio (`yourname.github.io`).

Close with the **Three Study Habits**:
- **Close-the-Lid Test:** Close the screen and explain the concept on blank paper. If you stall, you have not learned it yet.
- **Bring Your Own Sources:** Feed your teacher's rubric or textbook notes into the tool so terminology matches your exam.
- **Quiz Before Spoilers:** Use Recipe 3 (Socratic Coach) to make the AI test your steps without giving away answers.

### Block 6: Q&A & Weekend Challenge (00:52 - 00:55, 3 min + 5-min buffer)
Leave Slide 14 up with the QR code and Weekend Challenge: turn next week's hardest test chapter into one NotebookLM audio guide and one printable A4 study poster.

---

## 3. Host Teacher Pre-Flight Checklist (Send 1 Week Ahead)

1. **Student Devices:** Will students use school-managed Chromebooks, personal laptops, or phones?
2. **Whitelisted Tools & Age Rules:** Which AI tools load on school Wi-Fi for 14-to-17-year-old accounts: **Google Gemini**, **NotebookLM**, **ChatGPT**, **Claude** *(note: consumer `claude.ai` requires 18+)*, or **Perplexity**?
3. **GitHub Pages Check:** Confirm `https://aarora79.github.io/high-school-ai/` opens on a student device (so students can copy Recipes and use the built-in HTML Sandbox).
4. **AV Check:** USB-C/HDMI projector video + room audio for a 20-second NotebookLM podcast demo.

### Fallback Matrix

| School Device Setup | Lab Workflow |
| :--- | :--- |
| **Mode A: Canvas / Artifacts Enabled** | 1:1 solo build inside Gemini Canvas, Claude Artifacts, or ChatGPT Canvas. |
| **Mode B: Text-Only Chatbot Allowed** | Students copy the generated HTML code block from any allowed chatbot and paste it straight into the **Live HTML Runner** on `index.html` to interact with it and download `.html`. |
| **Mode C: Strict Device Lock** | Pair students in 2-3 person pods on personal devices, explore pre-built explainers on `index.html`, and run three live "Crowd-Driver" builds on the presenter laptop from student topic prompts. |
