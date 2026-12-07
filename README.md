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

This is a small, local CLI application. `index.js` is the entry point: it reads `data/questions.json`, presents category and quiz-length choices, and coordinates the game loop. The `Quiz` class in `src/quiz.js` handles question order, answer checking, progress, scoring, and result output. `src/input.js` wraps Node's `readline` for prompt-based interaction, while `src/colors.js` provides ANSI terminal formatting. The question bank is maintained separately as JSON data.
