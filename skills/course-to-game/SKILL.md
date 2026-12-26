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
- an animated background and reactions, with a visible motion button
- missed ideas returning later in a different form
- an end screen with the score, weak topics and where to review them in the material
- a replay button that shuffles the challenges

Rules:
- Most challenges should ask the learner to apply an idea, not recall a word.
- Use at least two ways to play in each game, such as choosing, putting in order, moving a slider to set a value, tracing a route on a map, sorting, or repairing something. Match them to the real work of the subject.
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
- Show a small round speaker icon in the top corner of every screen to turn sound off, with an accessible name, usable from the keyboard.
- Never use sound as the only signal. Show the same result with text and a visual change.
- If audio is unavailable, the game must still work silently.
- In a chat text adventure, skip sound effects.

### Make it look like a film, not a form

Before writing the page, read the visual style guide in this skill's references folder. It describes the layout, four visual templates (Cinematic, Toy world, Poster, Blueprint), the 3D stage and the checks. Write the page code yourself from that description.

- Fill the whole screen with the game world. Open with a huge title over it, like a film poster.
- Put lessons and answers in one panel in front of the world, and keep the challenge itself on a plain light surface.
- Move the camera to a new place for each level, and save the widest, most beautiful view for the win.
- If the learner names a style, use it. Otherwise pick the template that fits the subject and say in one line that they can ask for another.
- Take ideas from styles the learner likes, but never copy a specific site, template or artwork.

### Bring the world to life with motion

- Animate the background with slow, looping movement that belongs to the setting, such as waves and drifting clouds for a harbor, or steam and passing customers for a café.
- Let the background follow the story: it changes as the learner progresses, such as a storm that clears or a town that lights up.
- React to every answer: a short celebration when it is right, a small gentle shake when it is wrong, and a visible change when a life is lost.
- Make the winning moment the biggest animation in the game.
- Keep movement behind or beside the text, never under it. Text must be readable within half a second of appearing.
- Add a matching small motion icon next to the speaker icon, and turn motion off when the device asks for reduced motion. The game must look complete when still.
- No fast flashing, and nothing that flashes more than 3 times a second.
- Animate only position, scale, rotation and opacity where possible, and avoid animating blurs or filters, so phones stay smooth.

### Arabic and other right-to-left languages

Write in the language of the material, or the one the learner asks for. For Arabic, use simple Modern Standard Arabic unless they ask for a dialect. For Arabic, Hebrew, Persian or Urdu:

- Set the page language and right-to-left direction, and use CSS logical properties for spacing and alignment, so the layout follows the reading direction.
- Isolate every equation, code snippet and formula and set it left to right. Without this, 12 ÷ 6 = 2 appears backwards.
- Set right-to-left direction on text inside SVG drawings too. There, the start of a label is its right edge.
- Don't mirror diagrams that have a fixed direction, such as circuits, graphs and maps. Mirror arrows that mean next or back.
- Load a font with full support for the script and use a taller line height. Never add letter spacing to Arabic.
- Leave extra room for labels, because unit names are longer as words: "أمبير" instead of "A".
- Use the technical terms from the material. If it has none, use the usual school term and give the English in brackets once.
- Use the digits the material uses, 123 or ١٢٣, and don't mix them.
- Follow the language's number grammar, such as شمعة، شمعتان، 3 شموع.
- Read number-key shortcuts from the physical position of the key, not the character it types, so they work on any keyboard layout.
- Fit names and places to the learner's culture instead of translating them word for word.

## 5. Keep it accurate

When material was supplied, take facts only from it. If it is unclear or seems wrong, tell the learner instead of guessing. When only a topic was given, say that the content comes from general knowledge and should be checked before an exam.

## 6. Check before delivering

- Every answer marked correct is correct according to the material.
- Every key idea appears in at least one challenge.
- Every puzzle has exactly one best answer, or accepts all equally good ones. Check calculated answers and routes with code.
- The game can be won, lost and replayed without errors. If you can run a browser, play it through each way instead of only reading the code.
- On a phone-sized screen, progress and the winning moment are visible, and no label covers another part of the picture.
- The setting, actions and rewards clearly belong to the course topic.
- In a right-to-left game, equations read in the right order and every label fits its shape.
- Every story explanation ends with the plain idea, and no invented detail could be mistaken for a course fact.
- Each sound plays after the first tap, and mute silences all of them.
- The opening screen fits a laptop without scrolling, and the game still works if 3D is not available.
- Motion is smooth, the motion button stops all of it, and nothing important is lost when it is off.

## 7. Finish

Say in one or two sentences what the game covers. Suggest replaying it after 1 day, 3 days and 1 week. Offer one next step: the next chapter, a harder version, or a level on the weak topics.
