# GRE Word Studio

`GRE Word Studio` is a single-file browser app for GRE vocabulary review and practice. It combines an adaptive review system, flashcards, multiple GRE-style question modes, progress tracking, notes, favorites, and JSON backup support without requiring a build step, account, or backend.

The full app currently lives in one standalone file:

- `GRE_Word_Studio_Adaptive_Review.html`

## Overview

This project is designed as a self-contained GRE study tool that can run directly in the browser. Instead of acting like a static word list, it behaves more like a lightweight learning system:

- a large built-in vocabulary deck
- spaced-style adaptive review
- flashcards with rating controls
- multiple quiz formats
- persistent progress using browser storage
- export and import for backups

## Features

- Reviews a 510-word GRE vocabulary deck in the browser
- Schedules words for repeat review with ratings such as `again`, `hard`, `good`, and `easy`
- Tracks favorites, notes, mastery level, accuracy, due dates, and review counts
- Supports flashcard study with keyboard shortcuts and pronunciation via text-to-speech
- Includes GRE-style practice such as definition matching, text completion, typed recall, sentence equivalence, and reading-based prompts
- Saves all progress locally with JSON backup export/import support

## How It Works

### Adaptive review

Each word stores its own progress data, including review history and next due date. Missed words come back sooner, while stronger words move further out.

### Flashcards

The flashcard system supports:

- card flipping
- replaying difficult words
- favoriting words
- rotating contextual examples
- rating answers with `again`, `hard`, `good`, and `easy`
- keyboard shortcuts for faster review

### Practice modes

The app includes more than one quiz style, which makes it more useful than pure flashcard review:

- multiple choice definition questions
- contextual word selection
- typed answer recall
- GRE-style text completion
- sentence-based vocabulary practice

### Progress and backup

Study data is stored in browser `localStorage`, so progress stays on the same device and browser. The export/import tools let you back up or restore progress manually as JSON.

## Tech Stack

- HTML
- CSS
- Vanilla JavaScript
- Browser `localStorage`
- Web Speech API for pronunciation support when available

## Running the Project

No installation is required.

### Option 1: Open directly

Open `GRE_Word_Studio_Adaptive_Review.html` in your browser.

### Option 2: Serve locally

If your browser restricts local file behavior, run a simple local static server from the project folder. For example:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Using the App

Typical workflow:

1. Open the app in your browser.
2. Start with flashcards or a practice mode.
3. Rate words as you go to update future review timing.
4. Favorite difficult words or add notes.
5. Export a backup JSON file periodically so you can restore your progress later.

## Project Structure

```text
greprep-main/
├── GRE_Word_Studio_Adaptive_Review.html
└── README.md
```

This single-file structure makes the app easy to share and run, though it also means UI, styling, data, and logic are tightly coupled in one place.

## Strengths

- portable single-file delivery
- no build tools or backend required
- adaptive review instead of one-pass memorization
- multiple practice modes in one interface
- local persistence without account creation

## Limitations

- progress is tied to the current browser unless you export backups
- all logic, styling, and data live in one large HTML file
- there is no hosted deployment configuration yet

## Suggested Next Improvements

- split the single HTML file into separate HTML, CSS, and JavaScript files
- move the vocabulary deck into structured JSON
- add filters for due words, favorites, and mastery level
- add retention analytics and study history charts
- deploy a hosted version for easier access across devices

## Author

Created by [Charis Xiong](https://github.com/karrixxa).
