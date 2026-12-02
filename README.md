<!--
Student Names: Ulsana Yegemberdi, Shugyla Ayarbek, Damir Kanatuly
Student IDs: 240116045, 240116075, 240116050
Course: PED 379 — Web Programming
Section: 3
Assignment: Midterm 2 Project
-->

# Mistake Museum — Exam Hall & Exhibits

## 1. Project concept

**Mistake Museum** is an AI study agent for PED 379 students. It joins two ideas in one app:

| Agent | What the student does | What the agent returns |
|---|---|---|
| **The Examiner** (Mock Examiner) | Chooses a topic and answers one oral-defense question | A score from **0 to 10**, a short review and a tip |
| **The Curator** (Mistake Museum) | Chooses a subject and pastes a mistake from code or a task | An **exhibit card** with a title, why it happens, how to fix it and a memory trick |

**How the two ideas are connected:** after the Examiner grades an answer, the student can press
**"Donate this mistake to the museum"** and go to the Curator's Desk. The student can turn a mistake
into an exhibit. This makes one learning loop: *practise → get graded → understand the mistake → remember the fix*.

The topics in the Exam Hall are the same topics as our real Midterm 2 defense
(semantic HTML, CSS box model / Flexbox / Grid, JavaScript, DOM, forms and validation,
fetch() / async/await / JSON, API keys and security).

## 2. Target users

- PED 379 students who are preparing for the **individual oral technical defense**.
- Any beginner web-programming student who wants to practise explaining code out loud.
- Students who keep repeating the same small mistakes (typos in method names, wrong selectors, missing `preventDefault()`).

## 3. Pages of the application

The app is one `index.html` file with five pages. Each page is a `<section>` with an `id`.
The navigation links point to these ids (`#home`, `#exam`, `#curator`, `#exhibit`).
Only the page whose id is in the address bar is shown (CSS `:target`); without an id the Home page is shown.

| Page | id | Contents |
|---|---|---|
| 1. Home | `#home` | Short introduction, hero image, 3 how-to steps, buttons to the two agents |
| 2. Exam Hall | `#exam` | Form A: topic (`#topic-form`), Examiner's question, Form B: answer (`#answer-form`) |
| 3. Verdict | `#verdict` | Score 0–10, review, tip, button "Donate this mistake to the museum" |
| 4. Curator's Desk | `#curator` | Form: subject + mistake text (`#mistake-form`) |
| 5. Exhibit card | `#exhibit` | Title, why it happens, how to fix it, memory trick |

## 4. Canva design and its connection to the interface

- **Canva clickable prototype:** https://canva.link/i9n6fqmsf83746j

The site has five top-level page sections: Home, Exam Hall, Verdict, Curator's Desk and Exhibit.
CSS displays the page selected by `:target`; the `[hidden]` rule hides elements marked `hidden`.

How the design is translated into code:

| In Canva | In the code |
|---|---|
| Images | `logo.png` in the header; `hero.png` on Home; `topics.png`, `examiner.png` and `curator.png` in Home's steps; `examiner.png`, `symbol.png` and `plugs.png` in the Exam Hall; `curator.png` in the Curator's Desk; `medal.svg` on Verdict and Exhibit; `empty-frame.svg` in the empty Exhibit state |
| Fonts | `--font-heading` and `--font-body` in `styles.css` both use Yeseva One; `body` uses the body font variable |
| Colors and page background | `:root` sets navy `#1B2A4A`, card `#24365E`, gold `#F2B632`, cream `#F5F1E8` and text `#E3E9F5`; the page background gradient uses `#1E3A6E`, `#3B5BA9` and `#8FB3E8` |
| Design sizing | CSS variable `--u` scales Canva pixel values through `calc(N * var(--u))`; at desktop it is `calc(100vw / 1920)`. Content cards use `min-height` so long AI answers can grow without overflowing a fixed height |
| Layout | The header uses Flexbox; `.steps`, `.two-col` and `.verdict-grid` use CSS Grid |
| Responsive design | Media queries at 768px and 1024px adjust layouts for wider screens |

**Accessibility:** the HTML uses semantic page elements, form controls have matching labels, meaningful
images have descriptive `alt` text, and status/error messages use ARIA attributes. Forms do not use
`<fieldset>` or `<legend>`.

## 5. Project structure

```
project-root/
├── index.html
├── styles.css
├── app.js
├── README.md
├── AGENTS.md
├── config.example.js
├── .gitignore
├── data/
│   └── lectures.json
└── assets/
    └── images/
        ├── logo.png
        ├── hero.png
        ├── examiner.png
        ├── curator.png
        ├── topics.png
        ├── symbol.png
        ├── plugs.png
        ├── medal.svg
        └── empty-frame.svg
```

config.js (the local file with the real API key) is not in the repository because it is listed in .gitignore.

## 6. Group members and roles

| Member | Role | Main files |
|---|---|---|
| Ulsana Yegemberdi | Member 1 — Canva design, HTML structure, CSS, images, README concept & design sections | `index.html`, `styles.css`, `assets/images/` |
| Damir Kanatuly | Member 2 — form validation, AGENTS.md, testing | `app.js` (validation), `AGENTS.md` |
| Shugyla Ayarbek | Member 3 — AI API, fetch/async/await, states, GitHub, .gitignore | `app.js` (API), `.gitignore`, `README.md` (API part) |

## 7. API information

The app uses the **Google Gemini API** and its `generateContent` endpoint:
`https://generativelanguage.googleapis.com/v1beta/models/{MODEL_NAME}:generateContent`.
The model is set by `MODEL_NAME` in `app.js` (`gemini-3.5-flash-lite`). Each request sends the
API key in the `x-goog-api-key` header.

| Agent task | JSON fields returned |
|---|---|
| Examiner question | `question` |
| Examiner grading | `score` (integer from 0 to 10), `review`, `tip` |
| Curator exhibit | `title`, `why`, `fix`, `trick` |

The interface shows four request states:

| State | Where it appears |
|---|---|
| Loading | In the Exam Hall status area for questions and grading; in the Curator's Desk status area for exhibits |
| Success | The question appears in the Exam Hall; the grade appears on the Verdict page; the exhibit appears on the Exhibit card |
| Empty result | In the Exam Hall status area for an empty question or verdict; in the Curator's Desk status area for an empty exhibit |
| Error | In the Exam Hall error panel for Examiner requests; in the Curator's Desk status area for exhibit requests |

After the Examiner's question is received, the topic dropdown is locked until the verdict is shown, so the student cannot change the topic in the middle of a question.

The API key is kept out of GitHub: the local `config.js` file is listed in `.gitignore`, and
`config.example.js` is a safe template containing a placeholder instead of a real key. Never commit
`config.js` or share your API key.

### Lecture knowledge

`data/lectures.json` contains short notes made from the PED 379 lecture slides. Each note includes
topics and keywords. On startup, `loadLectures()` fetches the file once. `findLectureChunks()` scores
notes by topic and keywords and selects the best 3-4 matches; `formatLectureContext()` adds them to
the AI prompt so answers can use the lecture material. If the file cannot be loaded, the app continues
to work without lecture notes.

## 8. Setup instructions

1. Clone the repository and open its project folder:
   ```sh
   git clone <repository-url>
   cd <repository-folder>
   ```
2. Get a Google Gemini API key at <https://aistudio.google.com/apikey>.
3. Copy `config.example.js` to a new file named `config.js` in the project root.
4. Open `config.js`, replace `PASTE_YOUR_KEY_HERE` with your own Gemini API key, and save the file.
5. Open `index.html` with the Live Server extension in Visual Studio Code. Live Server is required
   because the app fetches `data/lectures.json`; opening the file directly may block that request.
6. Run `git status` and confirm that `config.js` is not listed.

## 9. AI assistance disclosure

**Member 1 (Ulsana):**
- I used AI help (Claude for the concept, Canva design and first draft; GitHub Copilot for reviewing).
  I checked everything against the lectures and can explain every line.

**Member 2 (Damir):**
- I used AI help (Claude) to plan the validation, to write the first version of `app.js` and `AGENTS.md`.
  I tested every form in the browser and I can explain how each validation works.


 **Member 3 (Shugyla):**

My role was the AI API, `fetch()` / async-await, the four page states, the lecture knowledge and GitHub setup.

- **Planning (Claude):** I used Claude to plan the order of the work and to write the prompts that I gave to GitHub Copilot.
  Claude also read the PED 379 lecture slides with OCR and prepared `data/lectures.json`: 53 short study notes
  with topics and keywords, written in its own words from the slides. I checked all 53 notes against the lecture slides one by one. They matched the slides, so I did not need to change them.
- **Coding (GitHub Copilot):** I used Copilot Chat in Agent mode with my own step-by-step prompts. Copilot wrote the first
  version of `callAgent()`, `describeError()`, `askExaminer()`, `gradeAnswer()`, `createExhibit()`, the lecture
  functions (`loadLectures()`, `findLectureChunks()`, `formatLectureContext()`) and the text of README sections 7 and 8.
  I reviewed every change before pressing Keep.
- **Integrating the new design (Claude + GitHub Copilot):** after Member 1 updated the design to match the Canva prototype, I used Claude to compare the prototype with the site and to write step-by-step prompts for Copilot. With Copilot I made these changes in `app.js`: the topic dropdown is locked while a question is active (`lockTopic()`), the "YOUR EXHIBIT" label is hidden on the empty Exhibit page, a duplicated empty-state text was fixed, and the Examiner's prompt now speaks to the student with "you" in a kind tone. I reviewed every change with `git diff` before committing. I also tested the full flow in the browser with a real API key (the Examiner, the Curator and the error states).
- **My own work:**
  - I created my Gemini API key and kept it only in `config.js`, which is listed in `.gitignore`.
    I created `config.example.js` and checked with `git status` that `config.js` is never committed.
  - I tested the app myself: normal flow, a wrong API key, offline mode and the Retry button,
    a missing `lectures.json` file, an empty AI answer, an empty form and the mobile size (390 px).
  - **Additional fixes to shared files:** while testing the project I found two problems in the
  files written earlier by Member 2 and fixed them myself with GitHub Copilot:
  (1) the secret-detection pattern in `app.js` blocked normal words such as "API key", "token" and
  long variable names, so I rewrote it to match only real secret shapes (AIza…, sk-…, ghp_… and
  `password = "value"`) and added the same check to `validateAnswer`;
  (2) I expanded `AGENTS.md` to cover the full project rules.
  I tested the result with five inputs: three normal mistakes were accepted, and a real-looking
  API key and `password = "hunter2"` were blocked.
  - I managed the GitHub repository, my commits and the Moodle `.zip`.
- **Responsible use:** I did not use the AI answers without checking them. I tested the generated code in the browser
  and I can explain it, including how `async/await`, `try/catch/finally`, `response.ok`, `AbortController`,
  `JSON.parse` and the lecture search work.


Final files were uploaded to GitHub by one team member; each member's contribution is described in the table above.