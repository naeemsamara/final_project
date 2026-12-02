# final_project
# ClassPulse 2.0 — Final Project Proposal

**Course:** Introduction to Software Engineering (OOP/OOD), Ariel University

| Name | ID |
|---|---|
| נעים סמארה | 214450645 |
| אמיר דעיבס | 214681710 |

Repository: 

## The idea

ClassPulse 1.0 (Ex2) is a web tool for the classroom. Students check in from their phones, the lecturer verifies the count with a photo of the room, and attendance is exported to Excel. It also has polls, questions and AI summaries.
**ClassPulse 2.0 turns it into a tool for a whole semester**, and fixes the problems we found when we used it for real.

## Problems found in 1.0

| # | Problem |
|---|---|
| P1 | Every lecture stands alone, with no course and no semester view |
| P2 | Check-in state is saved on the phone, so clearing it allows a second check-in |
| P3 | Screens ask the server for updates every 3 seconds |
| P4 | The AI provider sometimes fails (`503`) with no fallback |

## Planned improvements

| # | Improvement | Fixes | Priority |
|---|---|---|---|
| I-1 | Courses: class list, attendance % per student, list of students at risk | P1 | Must |
| I-2 | Live updates (Server-Sent Events) instead of checking every 3 s | P3 | Must |
| I-3 | Device token signed by the server, so one phone checks in once | P2 | Must |
| I-4 | More accurate photo count, with manual correction by tapping | Must |
| I-5 | Semester Excel report: a summary sheet plus a sheet per lecture | P1 | Must |
| I-6 | AI retry and a backup provider; the summary is published to students | P4 | Should |
| I-7 | Lecturer and TA accounts with different permissions | — | Should |

## Technology

Python (stdlib server, `sqlite3`), HTML/CSS/JS without a build step, TensorFlow.js for the photo count in the browser, `unittest` with GitHub Actions.

## Timeline



## Success criteria

- A check-in appears on the lecturer's screen in under 1 second.
- The photo count is within 10% of a manual count.
- All tests pass automatically on every push.
