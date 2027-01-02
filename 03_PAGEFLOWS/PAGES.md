# Pages and Redirects

## Page map
```
Home ── Login ── Course list ── Course ── Files
                      │             ├──── Exam
                      │             └──── Artifacts ── Artifact
                      ├── Profile
                      └── Privacy Policy / Terms of Use
```

## Redirects
| From | Action | Goes to |
|---|---|---|
| Home | Login, or "Try Ask Maven for Free" | Login |
| Login | Submit the form | Course list |
| Course list | Select a course card | Course, Files tab |
| Course list, course, artifact | Select the logo | Course list |
| Any page with a picture icon | Select the icon | Profile |
| Profile | Save, or Back | Previous page |
| Artifact | Save, or "Back to artifacts" | Previous page |
| Profile | Log out | Home |
| Footer on Home or course list | Privacy Policy or Terms of Use | Legal page |
| Legal page | Back | Previous page |
| Legal page, not logged in | Login | Login |
| Page load, student already logged in | Automatic | Course list |

## Back behavior
- "Back" opens the page that the student visited before.
- The site keeps this list in memory. Log out clears it.
- The page address (URL) does not change.
- The browser Back button does not use this list.

## Main flows
**Read a file**
1. Open a course.
2. Select a file.
3. Read it. Use the floating arrows to change the page.
4. Select X to close the file.

**Practise**
1. Open Exam.
2. Set the preferences.
3. Select "Generate questions".
4. Answer each question.
5. Select "Finish".
6. Read the review.
7. Select "Try again" or "Grind again".

**Stop early (wide screens)**
1. Select "End session".
2. Confirm.
3. Select "Resume questions" to continue later.
