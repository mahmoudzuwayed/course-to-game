---
name: course-to-game
description: Use when the user wants to turn a course, chapter, PDF, slides, notes, transcript or topic into a playable learning game, or to learn something by playing.
---

# Course to game

Turn study material into a game that teaches it. Playing well must require understanding the material.

## 1. Get the essentials

You need the material or topic, the learner's level, and their goal (exam, work, curiosity). Ask only for what is missing, in one message. If they don't answer, assume a beginner who is curious, and say so.

If the material covers more than one chapter, list the chapters as a level map and build only the first. Add the others when asked, in the same style.

## 2. Extract the learning goals

Read the material and list 8-10 key ideas. For each, note:
- what the learner should be able to do with it
- a common mistake or misconception
- where it appears in the material (page, slide or section)

Show this list briefly, then continue without waiting for approval.

## 3. Build the game world from the course topic

The game must feel like the subject. Someone who sees a screenshot should be able to guess the course.

- **Setting:** a place where the subject really happens
- **Player's role:** someone who uses this knowledge
- **Actions:** what the player does should be the real work of the subject, not a generic quiz with a themed background
- **Points, lives and levels:** named and drawn as things from that world

| Course | World and role | What the player does |
|---|---|---|
| Accounting | New bookkeeper in a small shop | Sort receipts, balance the books before closing |
| Cell biology | Tiny explorer inside a cell | Deliver molecules to the right organelle |
| Networking | Technician in a city of cables | Route packets, find the broken link |
| Project management | Leader of a building site | Order tasks, handle delays and budget |
| Spanish | Traveler in a Spanish-speaking town | Order food, ask the way, solve small problems |

These are examples. Invent a world for each course and don't default to space, castles or dungeons unless the topic calls for them. If the topic is serious, such as illness, war or abuse, use a respectful setting and a calm tone.

Then choose the game type. Use the learner's choice if they gave one. Otherwise match the content:

| Content | Game |
|---|---|
| Facts, vocabulary | Memory match, quiz battle |
| Processes, history | Ordering puzzle, timeline builder |
| Business, management, ethics | Branching story with consequences |
| Math, physics, coding | Puzzle levels |
| Languages | Conversation missions |
| Diagnosis, law, troubleshooting | Detective case |

## 4. Build it

Make one self-contained interactive HTML page and publish it as an artifact if possible. Otherwise deliver the HTML file. If the learner prefers chat, run it as a text adventure: one challenge at a time, wait for the answer, and keep score.

Include:
- a one-screen introduction with the goal and the rules
- at least 3 levels: recognize, apply, then combine ideas
- points, 3 lives and visible progress
- an optional hint for each challenge, costing points
- a short story explanation after every answer, right or wrong
- sound effects with a visible mute button
- missed ideas returning later in a different form
- an end screen with the score, weak topics and where to review them in the material
- a replay button that shuffles the challenges

Rules:
- Most challenges should ask the learner to apply an idea, not recall a word.
- Wrong options must be plausible and similar in length to the right one. Vary the position of the right answer.
- Running out of lives restarts the level, not the whole game. Ideas missed before the restart earn half points, so the final score shows what the learner really knew.
- Use the learner's language. Make it work on a phone and with a keyboard.
- Use original characters and art, not known ones.
- Keep progress in memory. If you use browser storage, wrap it in try/catch.

### Explain through storytelling

Tell one continuous story across the levels, with a main character, a goal and a problem that only the course ideas can solve.

- Teach each idea in a short scene before testing it: the character meets a problem, tries something, and the idea explains what happens.
- After an answer, show its consequence in the story first. Then give the idea in one plain sentence labeled "The idea", so the learner knows what to remember.
- For a wrong answer, show why that choice fails in the story. Never mock the learner.
- Keep each scene to 2-4 short sentences and let the learner skip it.
- End each level with a small turning point, and resolve the story at the end.
- The story may invent characters and events, never facts, figures or rules about the subject. For history or real people, label invented parts as fiction.

### Add sound effects

- Create sounds in code with the Web Audio API. Do not load audio files or use existing music or recordings.
- Include at least: button tap, correct, wrong, life lost, level complete and game won. Make them fit the world, such as a cash-register ring for a shop or a soft bubble for a cell.
- Create or resume the audio context on the player's first tap or key press, because browsers block sound before that.
- Keep sounds short and quiet. The wrong-answer sound should be gentle, not harsh. No looping background music unless the learner asks.
- Show a labeled mute button on every screen, usable from the keyboard.
- Never use sound as the only signal. Show the same result with text and a visual change.
- If audio is unavailable, the game must still work silently.
- In a chat text adventure, skip sound effects.

## 5. Keep it accurate

When material was supplied, take facts only from it. If it is unclear or seems wrong, tell the learner instead of guessing. When only a topic was given, say that the content comes from general knowledge and should be checked before an exam.

## 6. Check before delivering

- Every answer marked correct is correct according to the material.
- Every key idea appears in at least one challenge.
- The game can be won, lost and replayed without errors. If you can run a browser, play it through each way instead of only reading the code.
- On a phone-sized screen, progress and the winning moment are visible, and no label covers another part of the picture.
- The setting, actions and rewards clearly belong to the course topic.
- Every story explanation ends with the plain idea, and no invented detail could be mistaken for a course fact.
- Each sound plays after the first tap, and mute silences all of them.

## 7. Finish

Say in one or two sentences what the game covers. Suggest replaying it after 1 day, 3 days and 1 week. Offer one next step: the next chapter, a harder version, or a level on the weak topics.
