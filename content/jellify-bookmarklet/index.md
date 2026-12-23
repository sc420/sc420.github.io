+++
title = "Jellify bookmarklet"
date = 2021-10-31
updated = 2026-12-23
+++

This is the journey of how I created a bookmarklet that turns any webpage into jiggling jelly using 2D physics engine library [Matter.js](https://brm.io/matter-js/) and CSS transforms, while keeping the page readable and clickable.

- **Online Demo:** <https://sc420.github.io/jellify-ur-website/>
- **GitHub:** <https://github.com/sc420/jellify-ur-website>

![Jellify Your Website demo (28MB, may take a second to load)](https://raw.githubusercontent.com/sc420/jellify-ur-website/main/screenshots/screenshot.gif)

---

## The idea

The hardest part of a side project is actually the idea itself. Since the previous side project I did was about a Google Sheet and pretty business focused, I wanted to make something contrasting it, aiming for a more fun one.

The idea evolved in three steps:

1. **ANTLR + JS quiz (dropped).** I wanted to practice [ANTLR](https://www.antlr.org/) from work by building a quiz where bad JavaScript explodes on a canvas. Too many unfamiliar pieces at once (ANTLR + a physics engine), and a bit dry for most people.
2. **Webpage elements as physics objects (almost).** Browsing the [Matter.js gallery](https://github.com/liabru/matter-js) made me want to turn real DOM elements into physics bodies. The catch: if elements just collide and collapse into a pile, you can no longer browse the page, so the novelty dies in five seconds.
3. **Soft-body jelly + bus inertia (final).** The Matter.js [Soft Body demo](https://brm.io/matter-js/demo/#softBody) gave me the answer. If elements are tied together with spring constraints, they wobble and snap back to their original spots, so links stay clickable and it has a fun troll vibe. To trigger the wobble without hijacking mouse clicks, I treated the browser viewport like a bus and page elements like standing passengers. Scroll fast, and everything leans back from inertia.

---

## Bookmarklet survey and script injection

A bookmarklet is the easiest way to let people run this on any site. I looked at a few popular ones first:

| Bookmarklet                                                                                  | What it does                                                          | Tech takeaway        |
| -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- | -------------------- |
| [Kick Ass](https://kickassapp.com/)                                                          | Turns any page into Space Invaders (even lets you customize the ship) | Great UX benchmark   |
| [fontBomb](https://fontbomb.ilex.ca/)                                                        | Plants bombs that blow text apart (needs a manual fix to work now)    | Uses CSS `transform` |
| [Katamari Hack](http://kathack.com/)                                                         | Rolls page elements into a Katamari ball                              | Uses CSS `transform` |
| [Slightly Evil JavaScript](https://codebox.net/pages/monkeyshine-javascript-practical-jokes) | Collection of prank bookmarklets                                      | Injection patterns   |

Most of them chain `script.onload` callbacks to wait for injected libraries. That got messy fast, so I used `setInterval` to poll every 100ms until jQuery and Matter.js are loaded. Load speed does not matter much here, and the code is way easier to maintain.

---

## Prototyping Matter.js soft bodies

I had never touched a physics engine before, so I prototyped in isolation before wiring anything into the bookmarklet, just to avoid debugging hell if I just went straight to coding the full product.

1. **Baseline.** Started from a [CodePen Soft Body example](https://codepen.io/Shokeen/pen/EmOLJO) I found by googling.

   ![Matter.js Soft Body CodePen baseline](soft-body-1.gif)

2. **Non-grid layouts.** Webpage elements do not sit in uniform grids. I shifted the top row's x-coordinate by +10 ([`soft_body.js`](https://github.com/sc420/jellify-ur-website/blob/main/ref/soft_body.js)) and confirmed it still works. Reading `Composites.mesh` source showed it is just circular bodies connected by spring-like `Constraint` objects.

   ![Testing non-grid soft body layout](soft-body-2.gif)

3. **Rectangles + CSS transform.** Replaced circles with rectangles linked at their corners ([`composite_test.js`](https://github.com/sc420/jellify-ur-website/blob/main/ref/composite_test.js)), then mapped the leftmost rectangle's position and rotation onto a real button via CSS `transform`. That proved the core loop works.

   ![Rectangles linked with constraints driving a DOM button](soft-body-3.gif)

---

## Architecture: DOM tree to Matter.js

Once I had the idea in my head, my first instinct was to use jQuery to walk the DOM and build a tree. I immediately hit a wall: real webpages mix `relative` and `absolute` positioning, so in a chain like `A -> B -> C`, `A` visually contains `C`, while `B` has zero size or hides as a `1x1` box in the top-left corner. Because I wanted big elements to carry smaller ones so they wobble together, I needed to strip out `B` without losing the `A -> C` relationship.

I grabbed a random online drawing tool ([Sketchpad](https://sketch.io/sketchpad/)) to sketch how a separate **visual tree** would drop invisible nodes (like `100x0`) and reconnect their children (`3x10` and `30x50`) back to `100x300`:

![Removing invisible intermediate nodes and reconnecting parent to child](chrome_2021-09-29_23.54.10.png)

Before wiring up Matter.js, I drew CSS borders around every node in the visual tree so I could catch layout bugs before mixing them with physics bugs:

![Visual tree nodes rendered as borders on the page](chrome_2021-09-28_22.38.44.png)

Yeah, looked fine to me, so I moved on to the physics engine. (Spoiler: a hidden flaw in how I built this tree ended up costing me hours of debugging later.)

In Matter.js, I broke each visual tree node into three pieces so siblings wobble together and still snap back to their original spots:

- **Body:** A rectangle matching the element's bounding box.
- **Inter constraint:** Springs connecting sibling bodies on the same level (none if there is only one sibling, more as sibling count grows).
- **Diagonal constraint:** Four springs connecting a sibling group's corners to the nearest corners of its parent `Body`, acting as anchors so elements return to place after wobbling.

![Diagram of Body, inter constraints, and diagonal constraints](chrome_2021-10-31_15.27.43.png)

Here is the matching visual tree (`A` contains `B`, and `B` contains `C` and `D`):

![Visual tree corresponding to the constraint diagram](chrome_2021-10-31_15.27.54.png)

---

## Six bugs and how I fixed them

### 1. Overlapping boxes and detached elements in the visual tree

- **Symptom:** After hooking up Matter.js, elements that should move as one unit split apart. Dragging a box with the mouse sometimes left an orphan box just floating around all by itself with no constraints attached.
- **How I debugged:** A real webpage has tons of DOM elements and Matter.js rectangles, so I first isolated a single broken node ID and printed its state with `console.log`. Looks kinda dumb, I know, but logging beat Chrome DevTools breakpoints here because I needed to scan my own logic across steps rather than pause on a null error.

```javascript
if (node.getID() !== 'id("root")/DIV[1]/MAIN[1]/SECTION[7]/P[1]') return;

console.log(`Parent node: ${node.getID()}`);
console.log(`Bounding box = ${JSON.stringify(node.getBoundingBox())}`);
```

- **Cause:** My first visual tree algorithm deleted invisible nodes and repaired edges **bottom-up**. When `B` and `C` both walked upward and saw `A` containing them, the tree linked both `A -> B` and `A -> C`.

![Bottom-up repair creating overlapping A-B and A-C links](chrome_2021-10-31_16.08.18.png)

- **Aha moment & fix:** Even after spotting that, I had to ask myself why those links felt wrong. The real rule I wanted was simple: **no overlapping rectangles**. `B` is often just a layout wrapper the user barely notices, so having both `B` and `C` as overlapping bodies breaks the constraints. I switched to building the visual tree **top-down** ([commit](https://github.com/sc420/jellify-ur-website/commit/d53c8b3d8f314811272ea8006bf21a9baa60d1ad)) so `A` links to `B` without creating a separate overlapping body for `C` (shaking `B` moves `C` along with it anyway).

### 2. Gummy bears drifting on a different screen

- **Symptom:** Everything worked on my desktop and I had already deployed the demo site. When I tested on my laptop, a green gummy bear drifted off on its own at rest. It had wired its inter constraint to a distant orange gummy bear instead of the blue one right next to it.

![Green gummy bear drifting on laptop screen](chrome_2021-10-29_22.30.33.png)

![Isolated green gummy bear in Matter.js debug canvas](chrome_2021-10-29_22.30.13.png)

- **How I debugged:** Same trick as before. I restricted the algorithm to just the leftmost green gummy bear, turned on the Matter.js debug canvas, and logged every decision.
- **Cause:** Without angle limits, inter constraints can link corners at twisted angles and stop boxes from ever settling back into place. So I locked each corner to search only its own 90-degree quadrant (top-right: 0-90, top-left: 90-180, bottom-left: 180-270, bottom-right: 270-360). On my laptop's resolution, two edge cases broke that check:
  1. `Matter.Vector.angle(p1, p2)` returns 180 degrees when two points nearly overlap.
  2. `Element.getBoundingClientRect()` can return tiny floating-point offsets even when two edges look aligned.
  3. (Minor) I had used `Matter.Vector.distanceSquared` instead of `Matter.Vector.distance`, which did not break the algorithm but made debug numbers harder to read.

![Quadrant angle restrictions for each corner](chrome_2021-10-31_16.40.11.png)

- **Fix:** Skip the angle restriction when two points are within `<= 1` pixel, and switch to `Matter.Vector.distance` so logs are easier to read.

### 3. Mapping visual tree nodes to Matter.js bodies

- **Motive:** Because I create all Matter.js `Body` objects first and wire constraints in a second pass, I needed a lookup map from my `TreeNode` class to its `Body`. I googled how to use a class instance as a key and tried ES6 `Map`, then ran a quick sanity check:

```javascript
const map1 = new Map();

class Test {
  constructor(key) {
    this.key = key;
  }
}

const test1 = new Test("a");
const test2 = new Test("a");
const test3 = new Test("b");

map1.set(test1, 1);
map1.set(test2, 2);
map1.set(test3, 3);

console.log(map1.get(test1)); // 1
console.log(map1.get(test2)); // 2 (different key than test1)
console.log(map1.get(test3)); // 3
```

- **Cause:** `Map` keys objects by reference, so two `TreeNode` instances representing the same element would act as different keys. I did not want subtle reference bugs later, so I wanted a unique string key instead.
- **Fix:** I remembered you can copy an element's XPath in Chrome DevTools, grabbed [a StackOverflow snippet](https://stackoverflow.com/a/2631931) to generate XPaths at runtime, and used that as the key. Huge debugging bonus: I could paste any logged XPath into DevTools with `$x(...)` to immediately locate the exact element on the page.

### 4. CSS transform breaking `fixed`, `absolute`, and `sticky` layouts

- **Symptom:** After finishing the bookmarklet and testing it on real sites like the Matter.js docs, the left sidebar scrollbar vanished and some layouts fell apart completely.
- **Cause:** I noticed the broken elements were always `position: fixed` or `position: absolute`. Googling confirmed that applying CSS `transform` to an element (or any of its ancestors) changes its containing block and breaks `fixed`, `absolute`, and `sticky` positioning ([StackOverflow](https://stackoverflow.com/a/15256339)).
- **Fix:** While building the visual tree, check whether the element or any ancestor uses `fixed`, `absolute`, or `sticky`, and skip it if so. Somehow that just fixed everything, lol. That is also why navbars stay frozen when you run the bookmarklet.

### 5. Laggy scroll response from three `requestAnimationFrame` loops

- **Symptom:** Scrolling the page caused a noticeable freeze before elements started wobbling.
- **Cause:** Most Matter.js examples use `Matter.Runner`, so I started with that too. Later I added two more `requestAnimationFrame` loops for measuring scroll acceleration and applying CSS transforms. Since `Matter.Runner` runs its own internal `requestAnimationFrame`, three loops were running out of sync:
  1. `Matter.Runner` (internal physics loop)
  2. Scroll acceleration measurement
  3. CSS `transform` updates

  Whenever one loop ticked ahead without syncing state, the animation stuttered.

- **Fix:** Looked up how to drive the engine manually without `Matter.Runner` and merged all three into one `requestAnimationFrame` callback calling `Matter.Engine.update`. It takes `delta` and `correction` to compensate for uneven frame timing, though on slow pages big spikes make bodies shake way too violently. Capping the effective FPS to 30-60 kept those spikes in check.

### 6. Sluggish performance on long pages like Reddit

- **Symptom:** Testing more sites led me to the final boss: [Reddit](https://www.reddit.com/). It has tons of elements stacked into a very tall page, which forced Matter.js to build a huge world and simulate way too many bodies at once.

![World coordinates vs viewport diagram](Computer-Graphics-Window.png)
_(Image source: [TutorialAndExample](https://www.tutorialandexample.com/computer-graphics-window/))_

- **Motive:** Users only see a tiny slice of the page (the viewport) at any given time, so simulating off-screen elements is wasted work. I expanded the active window to 5x the viewport size and wanted to pause everything outside it.
- **How I solved it:** I dug into the Matter.js source code for `Matter.Engine.update` to see how it skips bodies and found this check:

```javascript
if (body.isStatic || body.isSleeping)
    continue;
```

I was worried that pausing a body mid-motion would wipe out its velocity and angular inertia. Reading the source showed that `Body.setStatic` actually saves those values while `Sleeping.set` does not. (Tbh I assumed the exact opposite from the naming and only caught my mistake while writing this explanation, lol. Went back and fixed the code before finishing this paragraph.) Switching off-screen bodies to static got rid of the lag.

---

## Takeaways

- **School physics and geometry actually mattered.** I honestly hated physics in computer science, but understanding acceleration-to-force conversion, damping, and stiffness made Matter.js click much faster. Half the bookmarklet is basic geometry (bounding-box containment in `GeometryUtil` and vector angles via `Matter.Vector`).
- **Start with a tiny prototype.** Testing soft bodies in a standalone file before touching real DOM trees saved hours of debugging.
- **Bonus learning:** I also built the demo site in React for the first time, which is just another opportunity to learn React.js.
