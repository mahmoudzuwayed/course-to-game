# Visual style: full-screen game worlds

Every game opens like a film poster and is played inside a living world. The scene fills the screen, the title is huge, and the lesson sits in one panel in front. Design each world yourself. Never copy an existing site, template, artwork or character.

## Choose a template

| Template | Look | Suits | Moves like |
|---|---|---|---|
| **Cinematic** | Dark, dramatic light, mist, glass panel, wide heavy title | Physics, history, geography, engineering, storytelling | Slow camera travel, weather, beams of light |
| **Toy world** | Bright pastels, rounded shapes, soft shadows, chunky round title | Languages, biology, younger beginners, everyday skills | Bouncing, wobbling, popping into place |
| **Poster** | One flat strong color, one giant object, enormous type, lots of space | Business, marketing, literature, law, psychology | Object turns slowly, type slides in |
| **Blueprint** | Deep single color, glowing thin lines, technical labels | Coding, networks, electronics, math, architecture | Lines draw themselves, signals travel along paths |

Use the learner's choice, or pick the best match. Take the colors from the subject itself, not from the template. Use one main color, one support and one sharp accent.

## The five screens

1. **Opening:** the whole world in view, the title at 8-13% of the screen width, two short columns of story and rules, one large start button. All of it fits on one laptop screen.
2. **Challenge:** the camera moves to the part of the world being repaired, built or explored. The panel holds one question.
3. **Answer:** the world reacts first, then the panel explains. Something lights up, grows, opens or arrives after a right answer. A small shake follows a wrong one.
4. **Level complete:** the camera travels to the next place and the world is visibly better than before.
5. **Win:** the widest and most beautiful view, with the biggest movement in the game.

## Rules that keep it playable

- The challenge itself, such as a circuit, map or equation, stays on a plain light surface with dark ink. Never put it straight on the moving scene.
- Panel text needs strong contrast: panel at least 72% opaque on a computer, 90% on a phone.
- On a computer the panel is at the side and the main object is centered in the free space. On a phone the scene is the top third and the panel is below it.
- For right-to-left languages the panel moves to the left and the scene to the right.
- Reaction to the mouse is slight, and is ignored on touch screens.
- Build objects from simple shapes with good light. Do not load models, photos, videos or music from other sites.
- If 3D is not available, show a drawn SVG or CSS scene in the same colors. The game must be fully playable without 3D.
- Only build the scene in 3D when it helps the subject. A drawn, layered scene with the same layout is also good.

## Page frame

```html
<main id="game" class="hero" data-style="cinematic">
  <div id="view" aria-hidden="true"></div>
  <div id="tools">
    <button id="mute" aria-label="Sound" aria-pressed="true" data-tip="Sound: on"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 9.5v5h3.5L12 18.5v-13L7.5 9.5z" fill="currentColor"/><path class="w" d="M15.5 9a4.2 4.2 0 010 6M18 6.5a7.8 7.8 0 010 11"/><path class="x" d="M4 4l16 16"/></svg></button>
    <button id="move" aria-label="Motion" aria-pressed="true" data-tip="Motion: on"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 9q3-3.5 6 0t6 0 6 0M3 15.5q3-3.5 6 0t6 0 6 0"/><path class="x" d="M4 4l16 16"/></svg></button>
  </div>
  <section id="side">
    <div id="bar"><span id="level"></span><span id="score"></span></div>
    <div id="panel"></div>
  </section>
</main>
```

The sound and motion buttons are two small round icons in the top corner over the scene, in the same place on every screen and never inside the question panel. `aria-pressed` is `true` when the feature is on, a line crosses the icon when it is off, and `data-tip` shows the name and state. Translate the labels.

Put the opening screen in `#panel` as `<h1>`, `<div class="lead">`, `<ul>`, `<div class="cta">`. Remove the class `hero` when play starts.

```css
*{box-sizing:border-box;min-width:0}
body{margin:0;overflow-x:clip;font:16px/1.55 var(--body,system-ui,sans-serif)}
#game{--bg:#160d2b;--panel:rgba(24,14,42,.76);--solid:rgba(24,14,42,.92);--text:#fff4ec;--line:rgba(255,255,255,.22);--accent:#c9391f;--on:#fff;--r:28px;
  position:relative;display:grid;grid-template-columns:minmax(0,1fr);align-content:center;min-height:100vh;min-height:100svh;background:var(--bg);color:var(--text)}
#game[data-style=toy]{--bg:#ffd9e4;--panel:rgba(255,255,255,.86);--solid:rgba(255,255,255,.95);--text:#3a2145;--line:rgba(58,33,69,.16);--accent:#c2255c;--r:36px}
#game[data-style=poster]{--bg:#f2b807;--panel:rgba(20,18,12,.94);--solid:rgba(20,18,12,.96);--text:#fff8e2;--line:rgba(255,255,255,.2);--accent:#d9341c;--r:6px}
#game[data-style=blueprint]{--bg:#0a2a6b;--panel:rgba(6,24,66,.86);--solid:rgba(6,24,66,.94);--text:#eaf2ff;--line:rgba(150,195,255,.4);--accent:#ffd23f;--on:#0a1f4d;--r:12px}
#view{position:fixed;inset:0}#view canvas{display:block;width:100%;height:100%}
#side{position:relative;z-index:1;justify-self:end;width:min(560px,48vw);margin:20px;padding:22px clamp(18px,2.2vw,32px) 28px;border:1px solid var(--line);border-radius:var(--r);background:var(--panel);backdrop-filter:blur(18px)}
#bar{display:flex;flex-wrap:wrap;gap:8px 18px;align-items:center;margin-bottom:16px}
button{font:inherit;font-weight:600;min-height:44px;padding:10px 18px;border-radius:999px;border:1px solid var(--line);background:transparent;color:inherit;cursor:pointer}
#tools{position:absolute;z-index:3;top:16px;inset-inline-start:16px;display:flex;gap:8px}
#tools button{position:relative;width:44px;height:44px;min-height:0;padding:10px;border-radius:50%;background:rgba(20,12,34,.58);border:1px solid rgba(255,255,255,.4);color:#fff}
#tools button[hidden]{display:none}#tools svg{display:block;width:100%;height:100%;fill:none;stroke:currentColor;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}
#tools .x{display:none}#tools [aria-pressed=false] .x{display:block;stroke-width:2.6}#tools [aria-pressed=false] .w{display:none}
#tools button::after{content:attr(data-tip);position:absolute;top:50px;inset-inline-start:0;padding:5px 10px;border-radius:8px;background:rgba(20,12,34,.92);color:#fff;font-size:14px;font-weight:500;line-height:1.4;white-space:nowrap;opacity:0;pointer-events:none}
#tools button:hover::after,#tools button:focus-visible::after{opacity:1}
button:focus-visible{outline:3px solid var(--accent);outline-offset:3px}.go{background:var(--accent);color:var(--on);border-color:transparent}
h1,h2{font-family:var(--head,inherit);line-height:1.15;margin:0 0 12px;text-wrap:balance}
.work{background:#fffaf5;color:#23172f;border:1px solid var(--line);border-radius:calc(var(--r)*.7);padding:12px}
#game.hero{align-content:end}
#game.hero[data-style=poster]{color:#1b1407;--line:rgba(27,20,7,.45);--accent:#b3240f}
.hero #side{justify-self:stretch;width:auto;margin:0;padding:20px clamp(18px,4vw,64px) 34px;background:none;border:0;backdrop-filter:none}
.hero #bar{position:absolute;inset-inline:128px 20px;top:26px;margin:0}#game.hero #side{position:static}#game.hero #panel{position:relative;z-index:1}
.hero h1{font-size:clamp(44px,8vw,124px);line-height:.98;grid-column:1/-1}
.hero #panel{display:grid;grid-template-columns:1.1fr 1.25fr .8fr;gap:0 clamp(20px,3vw,48px)}
#game.hero #view::after{content:"";position:absolute;inset:0;background:linear-gradient(transparent 40%,color-mix(in srgb,var(--bg) 60%,transparent) 66%,color-mix(in srgb,var(--bg) 92%,transparent))}
@media(max-width:860px){#game{align-content:end}#side,.hero #side{justify-self:stretch;width:auto}#side{margin:38svh 10px 10px;background:var(--solid);backdrop-filter:none}.hero #side{margin-top:34svh}.hero #panel{display:block}.work text{font-size:18px}}
```

Load a wide, heavy display font for `--head`, and one readable font for `--body`. Arabic script needs a heavy Arabic display font, a line height of at least 1.02 for the title and 1.7 for text.

## 3D stage

Load `https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js` just before the game's own script. This helper handles the camera, the free space beside the panel, the motion button, slow devices and missing 3D.

```js
function makeStage({build, views, start = 'intro', phoneZoom = 1.25}) {
  let gl;
  try { gl = window.THREE && new THREE.WebGLRenderer({antialias: true, alpha: true}); } catch (e) {}
  if (!gl) return null;                       // caller then shows the drawn scene
  const box = document.getElementById('view'), side = document.getElementById('side'), game = document.getElementById('game');
  const rtl = document.documentElement.dir === 'rtl' ? -1 : 1, calm = matchMedia('(prefers-reduced-motion:reduce)');
  box.prepend(gl.domElement);
  gl.outputEncoding = THREE.sRGBEncoding; gl.toneMapping = THREE.ACESFilmicToneMapping;
  const color = c => new THREE.Color(c).convertSRGBToLinear();   // use for every material color
  const scene = new THREE.Scene(), cam = new THREE.PerspectiveCamera(42, 1, .1, 900);
  const update = build({scene, cam, color, THREE}) || (() => {});
  const v = a => new THREE.Vector3(...a), pos = v(views[start][0]), look = v(views[start][1]);
  let to = views[start], w = 1, h = 1, ox = 0, oy = 0, tx = 0, ty = 0, mx = 0, my = 0, sx = 0, sy = 0, shake = 0, punch = 0;
  let ratio = Math.min(devicePixelRatio || 1, 1.6), last = 0, time = 0, raf = 0, off = false, slow = 0, n = 0;
  const size = () => {
    w = box.clientWidth || 1; h = box.clientHeight || 1; gl.setPixelRatio(ratio); gl.setSize(w, h, false);
    cam.aspect = w / h; cam.fov = w < h ? 56 : 42;
    const wide = innerWidth > 860, hero = game.classList.contains('hero');
    tx = !wide ? 0 : hero ? -rtl * w * .25 : rtl * (side.offsetWidth + 20) / 2;
    ty = wide ? 0 : h * (hero ? .26 : .27);
    if (!raf) frame();
  };
  const frame = now => {
    const live = now !== undefined, dt = live ? Math.min(.05, (now - last) / 1000 || .016) : 0;
    if (live) last = now; time += dt;
    const k = live ? 1 - Math.exp(-dt * 1.9) : 1;
    pos.lerp(v(to[0]), k); look.lerp(v(to[1]), k); ox += (tx - ox) * k; oy += (ty - oy) * k; sx += (mx - sx) * k; sy += (my - sy) * k;
    shake *= Math.exp(-dt * 5); punch *= Math.exp(-dt * 3);
    const z = w < h ? phoneZoom : 1;
    cam.position.set(pos.x * z + sx * 2.5 + Math.sin(time * 31) * shake, pos.y - sy * 1.5 + Math.cos(time * 37) * shake, pos.z * z - punch * 2);
    cam.lookAt(look); cam.setViewOffset(w, h, ox, oy, w, h);
    update(time, dt, live); gl.render(scene, cam);
    if (!live) return;
    if (dt > .034) slow++;
    if (++n === 70) { if (slow > 35 && ratio > .75) { ratio = Math.max(.75, ratio - .35); size(); } n = slow = 0; }
    raf = requestAnimationFrame(frame);
  };
  const run = () => {
    const still = off || calm.matches;
    if (still) { cancelAnimationFrame(raf); raf = 0; frame(); }
    else if (!raf) { last = performance.now(); raf = requestAnimationFrame(frame); }
  };
  addEventListener('pointermove', e => { if (e.pointerType === 'mouse') { mx = e.clientX / innerWidth * 2 - 1; my = e.clientY / innerHeight * 2 - 1; } });
  calm.addEventListener('change', run); new ResizeObserver(size).observe(box); size(); run();
  return {
    go(name) { to = views[name]; size(); run(); },          // move the camera to a named view
    right() { punch = 1; }, wrong() { shake = .28; },        // answer reactions
    motion(on) { off = !on; run(); }                         // motion button
  };
}
```

`views` holds a camera position and a point to look at for each screen, for example `{intro: [[-14, 6, 50], [0, 12, 0]], level1: [[-9, 7, 26], [0, 8, 0]], win: [[0, 19, 56], [0, 14, 0]]}`. `build` adds the lights and objects and returns a function that runs every frame. For a flat background, leave `scene.background` empty and the page color shows through exactly. Call `go` again after adding or removing the class `hero`, because the free space changes.

## Make simple shapes look good

- **Light:** one strong colored light from behind or the side, one soft light from the front, and a hemisphere light. The rim of light around the object does most of the work.
- **Depth:** something near, the main object, and something far. Fade far things into the color of the horizon.
- **Sky or backdrop:** a gradient of three related colors, never one flat color, except in the Poster template.
- **Glow:** a soft round sprite with additive blending behind lamps, screens and magic. Do not use full-screen glow filters, because they are slow.
- **Repeat small parts:** railings, windows, bolts, leaves, books. Detail at a small scale makes a simple shape believable.
- **Tell the story in the world:** link progress to one visible thing, such as weather clearing, a city lighting up, a plant growing or a map filling in.
- **Cinematic:** fog, low camera, warm light against cold shadow. **Toy world:** high soft light, rounded edges, squash and stretch. **Poster:** flat background, one large object with a crisp shadow. **Blueprint:** `EdgesGeometry` with `LineSegments`, small dots traveling along the lines.

## Check

- The opening screen has no overlapping text and fits 1280 × 800 without scrolling.
- On a 390 × 844 phone the main object is visible above the panel, and labels inside drawings are at least 13px on screen.
- In every camera view, the thing that changes after a right answer is inside the free space, not behind the panel or off the edge.
- With motion off, one complete and attractive still picture remains.
- The game still works when the 3D library is blocked.
