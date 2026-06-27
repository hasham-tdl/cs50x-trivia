# Trivia — Interactive Quiz Page

**A single-page trivia quiz with a multiple-choice section and a free-response section, providing instant visual feedback on correct and incorrect answers.**

## What It Does

- **Multiple choice** — four buttons for a BVR missile range question; clicking the correct answer turns it green, wrong answers turn red, with a feedback message below
- **Free response** — a text input checked on submit; correct/incorrect indicated by background colour and a message

All interactivity is handled with vanilla JavaScript — no libraries, no frameworks.

## Tech Stack

`HTML` · `CSS` · `JavaScript` (DOM events, `querySelector`, `style.backgroundColor`)

## The Hard Part

Using `event.target.id` to distinguish the correct button from the wrong ones and the confirm button from the answer buttons — all registered on the same `querySelectorAll("button")` event delegation loop. One `addEventListener` call handles every button via conditional id checks.

## How to Open

Open `index.html` directly in any browser.

---
*CS50x — Week 8: HTML/CSS/JavaScript*
