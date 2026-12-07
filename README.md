# Quiz CLI

An interactive terminal quiz game for practicing JavaScript, Node.js, and general programming fundamentals.

## Project Overview

Quiz CLI is a Node.js command-line application. It loads multiple-choice questions from a local JSON file, lets the player choose a topic and quiz length, randomizes the selected questions, gives immediate feedback and explanations, and displays a score with a review of incorrect answers. Players can start another quiz when the results are shown.

## Key Features

- Three built-in categories: JavaScript Basics, Node.js Fundamentals, and General Programming.
- Choose all available questions, or a shorter 3- or 5-question quiz where the category has enough questions.
- Randomized question order and interactive numbered answers.
- Immediate correctness feedback, explanations, a progress bar, final score, and incorrect-answer review.
- Terminal styling implemented with ANSI escape codes and Node.js built-in modules; no third-party runtime packages are listed.

## Technology Stack and Tools

- **JavaScript (ES modules)**, configured through `"type": "module"` in `package.json`.
- **Node.js 18 or later**.
- **Node.js built-in modules:** `node:fs/promises`, `node:url`, `node:path`, `node:readline`, and the built-in test runner command (`node --test`).
- **npm**, used to run the scripts declared in `package.json`.
- **JSON**, used as the question bank format.

No external service, database, API, or third-party package dependency is declared in the project files inspected.

## Project Architecture

This is a small, local CLI application. `index.js` is the entry point: it reads `data/questions.json`, presents category and quiz-length choices, and coordinates the game loop. The `Quiz` class in `src/quiz.js` handles question order, answer checking, progress, scoring, and result output. `src/input.js` wraps Node's `readline` for prompt-based interaction, while `src/colors.js` provides ANSI terminal formatting. The question bank is maintained separately as JSON data. The checked-in files `data/d` and `src/c` have no visible application role; they appear to be empty placeholders.

## Project Structure

```text
.
├── index.js             # CLI entry point, question loading, and main interaction loop
├── package.json         # Project metadata, Node.js engine requirement, and npm scripts
├── data/
│   ├── questions.json   # Categories and multiple-choice question content
│   └── d                # Empty placeholder file; purpose is not documented
└── src/
    ├── colors.js        # ANSI terminal color/style helpers
    ├── input.js         # Readline interface and prompt/selection helpers
    ├── quiz.js          # Quiz state, shuffled questions, scoring, and results
    └── c                # Empty placeholder file; purpose is not documented
```

`.DS_Store` is a macOS Finder metadata file and is not used by the application.

## Prerequisites

- Node.js **18.0.0 or later** (as declared in `package.json`).
- npm, which is normally installed with Node.js.
- A terminal that supports interactive standard input/output. ANSI color and Unicode glyph rendering depend on terminal support.

## Installation and Setup

1. Clone the repository and enter its directory:

   ```bash
   git clone <repository-url>
   cd test-app
   ```

   Replace `<repository-url>` with the clone URL for your repository.
2. Check the installed versions:

   ```bash
   node --version
   npm --version
   ```
3. Install dependencies if needed. The project declares no third-party packages, so this step is not required for runtime; there is no dependency installation script in `package.json`.

## Environment Configuration

No environment variables or `.env` configuration are used by the application. It reads its question bank from `data/questions.json` relative to the project entry point.

## How to Run the Application

From the project root, start the quiz with:

```bash
npm start
```

Alternatively, run the entry point directly:

```bash
node index.js
```

Choose a category and quiz length by entering the displayed option number. Answer each question by number, press Enter when prompted to continue, and answer `y` or `n` when asked whether to play again.

### Example Quiz Output

The question order is randomized, and terminal colors are omitted here for readability. A typical question and results screen look like this:

```text
Question 1 of 3

What keyword is used to declare a constant in JavaScript?

  1. var
  2. let
  3. const
  4. define

Your choice (enter number): 3

✓ Correct!
💡 The 'const' keyword declares a block-scoped constant that cannot be reassigned.

==================================================
  📊 QUIZ RESULTS
==================================================

  Category: JavaScript Basics
  Score: 2/3 (67%)

  👍 Good effort! Keep learning!

==================================================

📝 Review these questions:

1. What does '===' check for?
   Your answer: Value only
   Correct: Value and type
```

The example is illustrative; the actual questions, order, score, and review depend on the selected quiz and your answers.

## How to Run Tests

Run the configured test command:

```bash
npm test
```

This executes Node's built-in test runner (`node --test`). No test files are present in the inspected project structure, so the command may report that no tests were found. Add test files using Node's supported test conventions when introducing automated tests.

## Build and Deployment Instructions

No build or deployment pipeline is configured in the available project files. The application runs directly with Node.js and has no compilation step. To distribute it, provide the project files and ensure the target environment has Node.js 18 or later.

## External Dependencies and Integrations

The application has no declared third-party npm dependencies and no identified database, remote API, or external service. It uses Node.js built-ins and local question data only.

## Troubleshooting and Common Issues

- **Node.js version error or unsupported syntax:** Check `node --version` and use Node.js 18 or later.
- **Questions cannot be loaded:** Run the command from the project root and confirm `data/questions.json` exists and contains valid JSON. The code resolves this file relative to `index.js`.
- **Input choices are rejected:** Enter one of the displayed option numbers. The selection prompt repeats until a valid number is entered.
- **Colors or symbols display incorrectly:** Use a terminal with ANSI escape-code and Unicode support; plain functionality does not depend on colors.
- **Test command finds no tests:** There are no test files in the inspected structure. This is not evidence of a failing application test; add tests before relying on automated coverage.

## Contributing Guidelines

No formal contribution guidelines are included in the available project files. When contributing, keep question content in `data/questions.json`, keep CLI interaction and game logic in their existing modules, and verify changes by running `npm start` and `npm test`. Ensure each question's `answer` is a zero-based index into its `options` array, and keep the JSON valid. Coordinate any repository-specific review or branching conventions with the project maintainers.
