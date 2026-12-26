# Visual style: full-screen game worlds

Every game opens like a film poster and is played inside a living world. The scene fills the screen, the title is huge, and the lesson sits in one panel in front. Design each world yourself. Never copy an existing site, template, artwork or character.

## Choose a template

| Template | Look | Suits | Moves like |
|---|---|---|---|
| **Cinematic** | Dark, dramatic light, mist, glass panel, wide heavy title | Physics, history, geography, engineering, storytelling | Slow camera travel, weather, beams of light |
| **Toy world** | Bright pastels, rounded shapes, soft shadows, chunky round title | Languages, biology, younger beginners, everyday skills | Bouncing, wobbling, popping into place |
| **Poster** | One flat strong color, one giant object, enormous type, lots of space | Business, marketing, literature, law, psychology | Object turns slowly, type slides in |
| **Blueprint** | Deep single color, glowing thin lines, technical labels | Coding, networks, electronics, math, architecture | Lines draw themselves, signals travel along paths |

Use the learner's choice, or pick the best match. Take the colors from the subject itself, not from the template. Use one main color, one support and one sharp accent. These starting colors work well:

| Template | Page | Panel | Text on the panel | Main button |
|---|---|---|---|---|
| Cinematic | Near-black plum | The same plum, 76% opaque, with background blur | Warm cream | Brick red with white text |
| Toy world | Pale candy pink | White, 86% opaque | Dark aubergine | Raspberry with white text |
| Poster | Strong golden yellow | Almost black, 94% opaque | Pale cream | Vermilion with white text |
| Blueprint | Deep cobalt blue | Darker navy, 86% opaque | Icy white | Bright yellow with navy text |

On the Poster opening screen the text sits directly on the yellow, so make it near-black there. Corners are very round in Toy world, round in Cinematic, slightly round in Blueprint and nearly square in Poster.

## The five screens

1. **Opening:** the whole world in view, the title at 8-13% of the screen width, two short columns of story and rules, one large start button. All of it fits on one laptop screen.
2. **Challenge:** the camera moves to the part of the world being repaired, built or explored. The panel holds one question.
3. **Answer:** the world reacts first, then the panel explains. Something lights up, grows, opens or arrives after a right answer. A small shake follows a wrong one.
4. **Level complete:** the camera travels to the next place and the world is visibly better than before.
5. **Win:** the widest and most beautiful view, with the biggest movement in the game.

## Page layout

- The scene is a fixed layer that fills the whole window. Everything else sits in front of it.
- The question panel is at the end side of the screen: right for English, left for Arabic. It is up to 560 pixels wide, never more than half the window, vertically centered, with a 20 pixel gap around it.
- The challenge itself, such as a circuit, map or equation, stays on a plain light surface with dark ink inside the panel. Never put it straight on the moving scene.
- On the opening screen the panel disappears. The title spans the full width at the bottom of the window, between 44 and 124 pixels tall. Under it, three columns hold the story, the rules and the start button. A gradient of the page color, clear at the top and almost solid at the bottom, keeps the text readable.
- Below 860 pixels of width, use the phone layout: the scene shows in the top third, the panel starts at 38% of the window height and fills the width with a 10 pixel margin. The panel is at least 90% opaque, without blur. The opening screen becomes one column.
- Use a wide, heavy display typeface for titles and one readable typeface for text. Arabic needs a heavy Arabic display typeface, a title line height of at least 1.02 and a text line height of 1.7.

## Sound and motion icons

- Two round icon buttons, 44 pixels wide, sit in the top corner at the start side: left for English, right for Arabic. They are over the scene, in the same place on every screen, and never inside the question panel.
- The speaker icon controls sound and the wave icon controls motion. A line crosses the icon when the feature is off.
- Each has an accessible name and an on or off state for screen readers. A small label with the name and state appears on hover and keyboard focus. Translate these labels.
- The icons are white on a dark, partly transparent circle, so they are visible on every template.

## The 3D stage

Use a well-known 3D library that the page is allowed to load, at a fixed version. If it is missing or 3D is not supported, show a drawn, layered scene in the same colors. The game must be fully playable without 3D.

- **Views:** give every screen a camera position and a point to look at. When the screen changes, ease the camera toward the new view over about one second. Never cut.
- **Free space:** shift the picture so the main object is centered in the space beside the panel, not in the middle of the window. On a phone, shift it up into the visible top part. On the opening screen, place the object at the side opposite the title.
- **Lens:** a vertical field of view near 42 degrees on wide screens and 56 on tall ones. Move the camera about a quarter farther back on phones.
- **Mouse:** let the camera drift slightly with the pointer, two or three units at most. Ignore touch.
- **Reactions:** a right answer pushes the camera gently forward and lets it settle. A wrong answer shakes it lightly for under half a second.
- **Motion off:** stop the frame loop, jump to the final view, and draw one complete still picture after every change. Do the same when the device asks for reduced motion.
- **Slow devices:** limit pixel density to about 1.6. If most frames in a row take longer than a thirtieth of a second, lower it in steps.
- **Color:** convert material colors to the space the library uses for lighting. If this is skipped, colors look washed out. For flat backgrounds, keep the scene transparent and let the page color show through.

Build objects from simple shapes with good light. Do not load models, photos, videos or music from other sites.

## Make simple shapes look good

- **Light:** one strong colored light from behind or the side, one soft light from the front, and a gentle light from all around. The rim of light around the object does most of the work.
- **Depth:** something near, the main object, and something far. Fade far things into the color of the horizon.
- **Backdrop:** a gradient of three related colors, never one flat color, except in the Poster, Toy world and Blueprint templates.
- **Glow:** a soft round spot that adds light behind lamps, screens and magic. Do not use full-screen glow filters, because they are slow.
- **Repeat small parts:** railings, windows, bolts, leaves, books. Detail at a small scale makes a simple shape believable.
- **Tell the story in the world:** link progress to one visible thing, such as weather clearing, a city lighting up, a terrace filling with guests or an object being built piece by piece.
- **By template:** Cinematic uses mist, a low camera and warm light against cold shadow. Toy world uses high soft light, rounded edges, and squash and stretch. Poster uses a flat background and one large object with a soft shadow under it. Blueprint uses only the edges of shapes, with small dots traveling along the lines.

## Check

- Panel text has strong contrast on every screen.
- The opening screen has no overlapping text and fits a window of 1280 by 800 without scrolling.
- On a phone of 390 by 844 the main object is visible above the panel, the title does not cover it, and labels inside drawings are at least 13 pixels tall on screen.
- In every camera view, the thing that changes after a right answer is inside the free space, not behind the panel or off the edge.
- Buttons do not move when the pointer is over them.
- With motion off, one complete and attractive still picture remains.
- The game still works when the 3D library is blocked.
