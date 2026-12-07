# Quiz CLI

Quiz CLI is an interactive terminal game for practicing JavaScript, Node.js, and general programming fundamentals. It runs locally with Node.js and uses a question bank stored in the repository.

## Project Overview

The application loads questions from `data/questions.json`, lets the player choose a category and quiz length, and then presents the selected multiple-choice questions in randomized order. After each answer it shows whether the answer was correct and, when supplied, an explanation. At the end it displays a score and reviews incorrect answers. The player can then choose whether to replay.

The repository's question bank has three categories—JavaScript Basics, Node.js Fundamentals, and General Programming—with five questions in each category.

## Key Features

- Select a question category and choose all questions, 3 questions, or 5 questions (shorter options are offered only when the category has enough questions).
- Randomize the selected questions using the Fisher–Yates shuffle algorithm.
- Answer questions using numbered terminal selections with input validation.
- View quiz progress, immediate correctness feedback, and question explanations.
- Review incorrect answers and the correct answers after seeing the final score.
- Replay without restarting the process.
- Use ANSI terminal styling without third-party packages.

## Technology Stack and Tools

- **JavaScript with ES modules** (`"type": "module"` in `package.json`).
- **Node.js 18.0.0 or later**, as declared in the package engine requirement.
- **Node.js built-in modules:** `node:fs/promises`, `node:url`, `node:path`, and `node:readline`.
- **Node.js test runner:** the `npm test` script invokes `node --test`.
- **JSON:** local quiz content format.
- **npm:** runs the scripts declared in `package.json`.

There are no third-party npm dependencies declared in `package.json`.

## Project Architecture

This is a local command-line application with a small separation of responsibilities:

1. `index.js` loads the JSON question bank, presents category and quiz-length choices, and coordinates the game and replay loop.
2. `src/input.js` creates a Node `readline` interface and provides prompt, selection, confirmation, and Enter-to-continue helpers.
3. `src/quiz.js` implements the `Quiz` class, including question shuffling, progress tracking, answer checking, scoring, feedback, and incorrect-answer review.
4. `src/colors.js` provides ANSI escape-code formatting for terminal output.
5. `data/questions.json` stores the categories and question content used by the CLI.

All question data is local. The application does not require a server, database, or remote API based on the inspected source and configuration.

## Project Structure

```text
.
├── README.md             # Project documentation
├── index.js              # CLI entry point and application loop
├── package.json          # Project metadata, Node.js requirement, and npm scripts
├── data/
│   ├── questions.json    # Three categories with five multiple-choice questions each
│   └── d                 # Present in the repository; purpose is not identified
└── src/
    ├── colors.js         # ANSI terminal style helpers
    ├── input.js          # Readline prompts and input-selection helpers
    ├── quiz.js           # Quiz behavior, scoring, progress, and result review
    └── c                 # Present in the repository; purpose is not identified
```

The repository also contains `.DS_Store`, a macOS Finder metadata file that is not required to run the application.

## Prerequisites

- Node.js **18.0.0 or later**.
- npm (normally installed with Node.js).
- A terminal that supports interactive standard input and output. ANSI colors and Unicode symbols may render differently depending on the terminal.

## Installation and Setup

1. Clone the repository and enter its directory:

   ```bash
   git clone https://github.com/Sreeja-3/test-app.git
   cd test-app
   ```
2. Confirm that Node.js and npm are available:

   ```bash
   node --version
   npm --version
   ```
3. No dependency installation is required: `package.json` declares no third-party packages. There is no `install` script.

## Environment Configuration

No environment variables or `.env` file are required by the application. The question bank is loaded from `data/questions.json` relative to the location of `index.js`.

## How to Run the Application

From the repository root, run:

```bash
npm start
```

This invokes `node index.js`. You can also start the application directly:

```bash
node index.js
```

Follow the prompts to select a category and quiz length. Enter the number shown beside an answer choice, and press Enter when prompted to continue. After the results, respond to the replay prompt with `y` or `n`.

### Example Quiz Output

The question order is randomized each time, so your session may differ. The example below shows a JavaScript Basics quiz; terminal colors are omitted for readability. The selected answers happen to be correct, so no incorrect-answer review is shown.

```text
Choose a category:

  1. JavaScript Basics
  2. Node.js Fundamentals
  3. General Programming

Your choice (enter number): 1

How many questions?

  1. All questions
  2. 3 questions
  3. 5 questions

Your choice (enter number): 2

Starting quiz...
Select your answer by entering the number.

Press Enter to continue...

[░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░] 0%
Question 1 of 3

What keyword is used to declare a constant in JavaScript?

  1. var
  2. let
  3. const
  4. define

Your choice (enter number): 3

✓ Correct!
💡 The 'const' keyword declares a block-scoped constant that cannot be reassigned.

Press Enter to continue...

[██████████░░░░░░░░░░░░░░░░░░░░] 33%
Question 2 of 3

Which method adds an element to the end of an array?

  1. unshift()
  2. push()
  3. pop()
  4. shift()

Your choice (enter number): 2

✓ Correct!
💡 push() adds elements to the end, while unshift() adds to the beginning.

Press Enter to continue...

[████████████████████░░░░░░░░░░] 67%
Question 3 of 3

What does '===' check for?

  1. Value only
  2. Type only
  3. Value and type
  4. Reference

Your choice (enter number): 3

✓ Correct!
💡 The strict equality operator (===) checks both value and type without coercion.

══════════════════════════════════════════════════
  📊 QUIZ RESULTS
══════════════════════════════════════════════════

  Category: JavaScript Basics
  Score: 3/3 (100%)

  🏆 Perfect score! Amazing!

══════════════════════════════════════════════════

Would you like to play again? (y/n): n

Thanks for playing! Keep learning! 🚀
```

## How to Run Tests

The configured test command is:

```bash
npm test
```

It invokes Node.js's built-in test runner with `node --test`. No test files are present in the reviewed project structure, so there is currently no project test suite to run.

## Build and Deployment Instructions

There is no build step or deployment configuration in the inspected repository. The application runs directly from its JavaScript source with Node.js. To run it on another machine, provide the project files and install Node.js 18 or later.

## External Dependencies and Integrations

The application uses Node.js built-in modules and local JSON data. No third-party npm packages, database, remote API, or other external service are declared or identified in the reviewed files.

## Troubleshooting and Common Issues

- **Node.js is too old:** Check with `node --version` and use Node.js 18.0.0 or later.
- **Question data fails to load:** Run the command from the project checkout and check that `data/questions.json` exists and is valid JSON. The application resolves the data file relative to `index.js`.
- **A selection is not accepted:** Enter one of the displayed option numbers; the selection helper asks again when the value is outside the available range.
- **Terminal colors or symbols look unusual:** ANSI and Unicode rendering depend on terminal support. The styling is presentation-only; input and quiz logic do not depend on color rendering.
- **`npm test` runs no tests:** No test files are currently present in the reviewed project structure. Add tests with Node's built-in test conventions as test coverage is introduced.

## Contributing Guidelines

No formal contribution process is documented in the reviewed repository files. When making changes, keep question content in `data/questions.json` and preserve the existing separation between CLI orchestration, input handling, quiz logic, and terminal styling. Validate the JSON after editing questions; each question's `answer` value is a zero-based index into its `options` array. Check changes with `npm start` and, when tests are added, `npm test`. Confirm any repository-specific review or branching conventions with the maintainers.
