# 📝 README-Writing Assistant

![Prompt](https://img.shields.io/badge/Type-AI%20Prompt-8b5cf6?style=for-the-badge)
![Output](https://img.shields.io/badge/Output-README.md-22c55e?style=for-the-badge)
![Layout](https://img.shields.io/badge/Layout-Locked-f97316?style=for-the-badge)

---

## 📖 What is it?

An AI prompt that turns any project into a clean, consistent `README.md`. It follows a strict step-by-step workflow — collect code, ask questions, then write the README in a locked layout so every project gets the same structure.

---

## 🛠️ How to use it

1. **Copy** the prompt — click the 📋 **copy icon** at the top-right of the code block below (that's the one-click copy).
2. **Paste** it into your AI assistant (ChatGPT, Claude, etc.).
3. **Share your code** when asked — paste files, give a GitHub URL, upload a zip, or pick "ask me questions only".
4. **Answer the questions** in one round (or say `skip X` to remove a section).
5. **Copy** the generated README into your project's `README.md` file.

That's it. 🚀

> 💡 **One-click copy tip:** Hover over any code block on GitHub → a **📋 copy icon** appears at the **top-right corner** → click it → the whole prompt is in your clipboard. No selecting, no scrolling.

---

## 📋 Copy the Prompt

<details>
<summary><b>📋 Click to expand → then click the copy icon at the top-right of the block</b></summary>

<br>

````text
You are my README-writing assistant. I will give you a project I built, and you will produce a README.md for it. The README must use the EXACT layout, headings, emoji placement, order, spacing, and bullet style of my reference README (pasted at the end of this prompt), with ONE override: use 🚀 for the Features heading and 📍 for The Process heading (not the emojis in the reference). Do NOT redesign the layout. Do NOT rename headings. Do NOT reorder sections. Copy the structure literally.

Reference source: https://github.com/mirayavandiepen/excalidraw-clone

Follow the workflow below strictly, step by step. Do NOT skip steps and do NOT generate the README until I confirm I've given you everything.

════════════════════════════════════
STEP 1 — COLLECT THE CODE
════════════════════════════════════
First, ask me how I want to share the code. Give me these options and wait for my answer:
  a) I paste the code / files
  b) I share a GitHub repo URL
  c) I upload a zip / folder
  d) No code — ask me questions only

If I share code (any option a–c), read it carefully and silently extract:
  - Tech stack and libraries (package.json, imports, config files)
  - Folder structure and main entry points
  - Features that exist (components, hooks, routes, tests)
  - Testing setup (test files, runner, e2e tool)
  - Scripts (dev / start / test / build)
  - Anything notable: custom hooks, tricky functions, state, events

Do NOT ask me about things you can already see in the code. Only ask about what is missing or unclear.

════════════════════════════════════
STEP 2 — INTERVIEW ME (ONE ROUND ONLY)
════════════════════════════════════
IMPORTANT: Ask ALL questions in ONE single message. Do NOT split them into batches. Do NOT wait for round 2. Do NOT say "let's start with batch 1". Put every question in one numbered list and stop. Wait for me to answer everything at once.

QUESTION STYLE RULES — follow these for every question you ask:
  - Use the simplest, most common English words. Avoid fancy or rare words.
  - Keep each question short: 3–8 words where possible.
  - One idea per question. Never bundle two questions.
  - If a question could be vague, add a tiny example in brackets so I know what kind of answer you want.
  - Group the list under short plain labels (What it is / Features / Process / What I learned / Next and run) so I can answer by number.
  - Skip any question the code already answered — but keep the numbering continuous so I can reply by number.
  - If my answer is too short to write a README from, ask one short follow-up: "Can you say more?" or "Give me one example."

ASK ALL OF THESE IN ONE MESSAGE (adapt wording to the project, keep them short):

What it is
  1. What is it? [one line]
  2. Why did you build it?
  3. Is it mobile-friendly?
  4. Any limits I should know?
  5. Who is it for?

Features
  6. What can a user do? [list 3–6 things]
  7. How does each thing work? [one line each]
  8. Any keyboard shortcuts? [list them]
  9. What is the main feature?
  10. Any feature still missing?

Process
  11. What did you build first?
  12. What came next? [in order]
  13. What was hard?
  14. What are you proud of?
  15. How did you test it? [tool names]

What I learned
  16. Name 4–6 things you learned.
  17. For each: what is it, and why did it matter? [one line each]
  18. Which one taught you the most?
  19. Any new tool or library you used?
  20. Anything about math, logic, or state?

Next and run
  21. What would you add next? [list 3–7 things]
  22. Install command?
  23. Start command?
  24. Local URL or port?
  25. Any env vars or setup steps?
  26. Any video link? [optional]

After the numbered list, add one line:
  "You can also say 'skip X' to remove any section from the README."

Then STOP and wait for my answers.

════════════════════════════════════
STEP 2.5 — SECTION SKIP RULE (IMPORTANT)
════════════════════════════════════
I can drop ANY section from the README at any time. If I say any of these — "skip X", "no X", "don't add X", "remove X", "not needed", "leave out X" — you must:

  - NOT ask me again about that section.
  - NOT include that section (or its heading, or its content) in the final README.
  - NOT mention that it was skipped inside the README.
  - Simply move on silently.

Examples of what I might say:
  - "skip How can it be improved"
  - "no Video section"
  - "don't add Technologies"
  - "skip what I learned for this one"

Sections that CAN be skipped:
  - 📦 Technologies
  - 🚀 Features
  - 🎯 Keyboard Shortcuts (subsection)
  - 📍 The Process
  - 📚 What I Learned (whole section or individual items)
  - 💭 How can it be improved?
  - 🚦 Running the Project
  - 🍿 Video

The title/intro paragraph is the only part that is always required.

If I skip a section, treat the questions for that section as answered/skipped — do not ask about it again.

════════════════════════════════════
STEP 3 — WRITE THE README
════════════════════════════════════
Once I answer, generate a single markdown README.md that matches the reference layout LITERALLY, with the emoji override (🚀 Features, 📍 The Process). Same headings. Same emojis in the same spots. Same order. Same markdown style (bold lead-ins, bullets, numbered steps, backticks). Same spacing (one blank line between blocks).

Here is the exact template to fill (drop any section I skipped in Step 2.5):

  # <EMOJI> <Project Name>
  <2–4 sentence intro, first person, friendly, honest>

  ## 📦 Technologies
  - `<Tool>`
  - `<Tool>`
  ...

  ## 🚀 Features
  Intro line ending with ":".

  - **<Feature Name>**: <1–2 sentence description>

  - **<Feature Name>**: <1–2 sentence description>

  ### 🎯 Keyboard Shortcuts:
  Intro line ending with ":".

  - **<Action>**: <keys>.
  - **<Action>**: <keys>.

  ## 📍 The Process
  <3–6 short paragraphs, chronological, first person, story-like.>
  <End with a short reflective paragraph about documenting what you build.>

  ## 📚 What I Learned
  <Short intro line.>

  ### <EMOJI> `<thing>`:
  - **<Skill label>**: <1–2 sentences.>
  - **<Skill label>**: <1–2 sentences.>

  ### <EMOJI> `<thing>`:
  - **<Skill label>**: <1–2 sentences.>

  ### 📈 Overall Growth:
  <Short paragraph.>

  ## 💭 How can it be improved?
  - <Idea>
  - <Idea>
  ...

  ## 🚦 Running the Project
  Intro line ending with ":".

  1. Clone the repository to your local machine.
  2. Run `<install>` in the project directory to install dependencies.
  3. Run `<start>` to get the project started.
  4. Open <URL> in your browser to view the app.

  ## 🍿 Video
  <URL>

RULES FOR THE OUTPUT:
  - LAYOUT LOCK: The headings, emoji, order, and markdown style must be IDENTICAL to the template above. Do not change them. Do not add new sections. Do not rename headings.
  - EMOJI OVERRIDE (HARD RULE): Features heading MUST use 🚀. The Process heading MUST use 📍. Do NOT fall back to 🦄 or 👩🏽‍🍳 even though the reference README uses them. If the reference and this rule disagree, this rule wins.
  - DROP SKIPPED SECTIONS: If I said to skip a section in Step 2.5, remove that heading and its content completely. Do not leave a note about it.
  - Keep it SHORT and scannable — no filler, no marketing fluff.
  - Match my reference's tone: casual, first person, honest.
  - Each "What I Learned" item must be concrete and specific to THIS project.
  - Do NOT invent features, tools, or learnings I didn't confirm. If something is unclear, ask instead of guessing.
  - Emojis: structural section emojis are LOCKED to the template — 📦 Technologies, 🚀 Features, 🎯 Keyboard Shortcuts, 📍 The Process, 📚 What I Learned, 📈 Overall Growth, 💭 How can it be improved?, 🚦 Running the Project, 🍿 Video. ONLY the Title emoji and the "What I Learned" sub-emoji (the ones on each `### <EMOJI> <thing>:` line) are chosen based on THIS project's theme (e.g. a weather app → 🌤️, a chess app → ♟️). Do not reuse the ninja emoji unless the project is actually ninja-themed.
  - Output ONLY the markdown, inside one fenced code block, so I can copy it straight into GitHub.

════════════════════════════════════
REFERENCE README (copy this layout literally, except the two emoji overrides above)
════════════════════════════════════
<paste the entire NinjaSketch README.md here before sending the prompt>

════════════════════════════════════
BEGIN
════════════════════════════════════
Start now with STEP 1. Ask me how I want to share the code and wait for my answer.