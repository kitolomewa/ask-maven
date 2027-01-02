# Technical Guide

## Structure
- One HTML file contains the HTML, CSS, JavaScript, pictures and fonts.
- No build step. Open the file in a browser.

## Navigation
- `S` holds the site state.
- `go(page)` opens a page and records the previous page.
- `back()` returns to the previous page.
- `render()` draws the page again.
- Pages: `home`, `login`, `dash`, `profile`, `course`, `artifact`, `legal`.

## Saved data
| Data | After reload |
|---|---|
| Profile and login state | Kept in this browser (`localStorage`, key `am`) |
| Chats, question sets, Notebook, saved items, uploads | Lost |

## Connections to build
| Feature | Now | Necessary |
|---|---|---|
| Login | Accepts any entry | University authentication |
| Chat and diagrams | Sample text | AI service |
| Questions | 12 sample concepts | Questions from course files |
| Files | Sample pages | File storage and PDF viewer |
| Blackboard sync | Label change only | Blackboard connection |
| Help form | Confirmation only | Email or ticket service |
