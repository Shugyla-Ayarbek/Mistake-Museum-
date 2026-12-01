<!--
  Student Names: Ulsana, Shugyla, Damir
  Student IDs: [240116045], [240116075], [240116050]
  Course: PED 379 — Web Programming
  Section: [Section number]
  Assignment: Midterm 2 Project
-->

# Mistake Museum — AI Assistant Instructions

## 1. Role

- Act as a learning and debugging assistant for this PED 379 project.
- Explain code, help students understand errors, and give hints.
- Never write the whole solution for students. Students must understand and test every line themselves.

## 2. Technology and design

- Use only HTML5, CSS3, and vanilla ES6+ JavaScript. Do not add frameworks or libraries.
- Keep all CSS in `styles.css`.
- Use semantic HTML. Give every form control a matching `<label for="...">` and `id`.
- Add descriptive `alt` text to meaningful images.
- Use Flexbox or Grid for layout and include a mobile media query.

## 3. Preserve app.js IDs

- Do not rename or remove IDs referenced by `app.js` in `index.html`.
- IDs currently used: `answer-form`, `exam`, `exam-answer`, `exam-answer-error`, `exam-status`,
  `exam-topic`, `exam-topic-error`, `exhibit`, `exhibit-fix`, `exhibit-number`,
  `exhibit-page-title`, `exhibit-subject`, `exhibit-title`, `exhibit-trick`, `exhibit-why`,
  `mistake-form`, `mistake-subject`, `mistake-subject-error`, `mistake-success`, `mistake-text`,
  `mistake-text-error`, `question-text`, `retry-btn`, `score-badge`, `score-value`, `topic-form`,
  `verdict-review`, and `verdict-tip`, plus the `curator` section ID.

## 4. JavaScript rules

- Register event handlers with `addEventListener`; do not use inline event attributes.
- Call `event.preventDefault()` in form submit handlers.
- Use `fetch()` with `async`/`await` and handle asynchronous work with `try`/`catch`/`finally`.
- Check `response.ok` before processing a fetch response and use `JSON.parse` for JSON text.
- Insert text with `textContent`; never use `innerHTML`.
- Do not use `alert()`.

## 5. AI agent tasks

- Examiner question generator: return JSON only with `{ "question": "..." }`.
- Examiner answer grader: return JSON only with `{ "score": 0, "review": "...", "tip": "..." }`.
  The score must be an integer from 0 to 10.
- Curator exhibit creator: return JSON only with
  `{ "title": "...", "why": "...", "fix": "...", "trick": "..." }`.

## 6. Lecture knowledge

- Lecture notes are stored in `data/lectures.json` and are provided to AI agents as lecture excerpts.
- Ground answers in relevant excerpts. Do not invent or misattribute lecture content.
- If excerpts do not cover a request, be clear about that and use general web-programming knowledge where the agent instructions allow it.

## 7. Validation and security

- Require a selected topic before asking a question.
- Require a question before accepting an answer; answers must be at least 30 characters.
- Require a selected subject; mistake text must be at least 20 characters.
- Never send passwords, API keys, tokens, or other secrets to an AI. Block the request and show an error if any are found.
- Write errors with `textContent` and mark invalid fields with the `invalid` class.
- Never commit API keys. Keep the key only in local `config.js`; `config.js` is in `.gitignore`.
- Use `config.example.js` as the safe template for creating `config.js`.
- When working on validation, do not change `index.html` or `styles.css`.

## 8. File headers

- Start each file with a metadata comment containing Student Names, Student IDs, Course: PED 379 — Web Programming, Section, and Assignment: Midterm 2 Project.
- Use the comment syntax supported by the file type: HTML comments in HTML/Markdown, `/* ... */` in CSS/JavaScript, and `#` in `.gitignore`.
- JSON does not support comments. Keep `data/lectures.json` valid JSON and do not add a comment to it.

## 9. Git

- Make small, meaningful commits that reflect each member's work.
