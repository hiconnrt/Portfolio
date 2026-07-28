# JAVA — portfolio

One file: `index.html`. No build step, no dependencies, no CDN except Google Fonts.
Open it in a browser and it runs.

---

## What I still need from you

**Your links.** Four buttons are hidden because their URLs are empty. They appear the
moment you fill them in. Bottom of `index.html`, find `CONFIG`:

```js
var CONFIG = {
  github:       '',   // https://github.com/your-username
  linkedin:     '',   // https://www.linkedin.com/in/you
  resume:       '',   // assets/resume.pdf  (drop the PDF there first)

  safelinkDemo: 'https://safe-link-gdg.vercel.app',
  safelinkRepo: '',   // SafeLink repository URL
  carzoneDemo:  'https://carzone-seven.vercel.app/',
  carzoneRepo:  '',   // CarZone repository URL
  tyfDemo:      'https://poe.com/Tech_Your_Future-1'
};
```

A missing link hides its button rather than shipping a dead `#`. The three demo links are
live and wired; the two repo links and your profile links are still blank.

---

## Adding content

Everything renders from three places near the bottom of the file.

| To add | Where | How |
|---|---|---|
| A project | `PROJECTS` array | one object — card, detail view, gallery and prev/next all follow |
| A technology | `TECH` object | `{n:'Name', i:'i-icon', c:'#brandcolor', c2:'#second'}` |
| A screenshot | a project's `gallery` array | joins the lightbox automatically |
| A certificate | `<figure class="cert">` in `#credentials` | copy the block, drop the image in `assets/certificates/` |
| A skill | `<li class="skill">` in `#skills` | set `style="--tc:#brandcolor"` and point `<use href>` at a sprite icon |
| A milestone | `<li class="record__row">` in `#milestones` | — |
| A dock item | `<li>` in `#dockList` | add a matching `<symbol>` to the sprite |

No project HTML is written twice — cards and detail views come from the same objects.

---

## What changed in this pass (third revision)

**Loader → hero, one orbit.** There is now exactly one orbit on the page and it lives in
the hero. While the page loads it is lifted above the backdrop and transformed to the
middle of the screen with the percentage in its centre; when loading finishes the transform
is released and the same element travels home, the percentage fades out and the particle
wordmark fades in. Nothing is cloned, so two orbits can never be on screen at once and
there is no second particle canvas.

The counter runs on three weighted signals — fonts, first layout, `load` — with a curve
that approaches 88 and never arrives, so it always moves, never moves backwards, and only
shows 100 when the page is genuinely ready. `font-variant-numeric: tabular-nums` stops the
digits jittering. Reduced motion cross-fades in place instead of travelling. Repeat visits
in the same session get a short version via `sessionStorage`, and a hard refresh still runs
it. Four independent things can lift the curtain: the controller, a guard timer that works
in background tabs where `requestAnimationFrame` never fires, a 5 s document-level backstop,
and an `error` handler.

**Hero orbit — technology icons fixed.** The icons were positioned with
`translateY(-43%)` on a 0×0 point. A percentage translate resolves against the element's
own box, so every icon was stacked dead centre and none had ever reached a ring. They are
now offset with `top` against the orbit, which is the measurement that was intended. Linux
is out of the orbit (it stays in Skills, in its brand colours); seven icons remain.

**Dock.** Magnification pulled back from 1.52×/11 px to 1.22×/5 px with a tighter gaussian,
so an icon reacts without leaving the bar it belongs to. The scroll-progress hairline is
now clamped, painted on first load, and recomputed on resize, orientation change, `load`,
font settle, every late image and any body resize — `scrollHeight` is wrong until images
have claimed their space, and a bar measured against the wrong height lands on 80% at the
real bottom. It reports total page progress only; the active section stays a separate
signal, the dot under each icon.

**Builds.** Three projects now. CarZone has its real screenshot, its live demo and a full
case study. Tech Your Future — the TECH360 team chatbot — is documented from the team
document and product pitch, with its conversation order drawn as a diagram in the image
slot rather than a fabricated product shot. SafeLink and CarZone both carry live demo
buttons that open in a new tab with `rel="noopener noreferrer"`, separate from the button
that opens the case study.

**About** is down to two paragraphs from four. **Education** shows the real school logo on
its own light plate instead of the `CIP` initials. **Now / Next** is gone and the contact
card's second column now carries the availability chip and every action.

**Particle wordmark.** Cursor pushes particles away; they spring home. Guards against every
issue you listed: division by zero when the cursor sits exactly on a particle, named
handlers that can actually be removed, `setTransform` instead of compounding `scale`, DPR
capped at 2, a coarser sample step on phones, `document.fonts.ready` before sampling,
IntersectionObserver pausing when off-screen, reduced-motion static render, and a text
fallback plus `role="img"`/`aria-label`.

**Card anatomy.** A 16:10 image area on top (`object-fit: contain` — screenshots are never
cropped), name, category, status, summary, coloured tech chips, then a foot with the live
demo and a "View project" action. "View project" opens a full-screen overlay with the
complete case study: purpose, users, role, technologies, features, screens, challenges,
solutions, process, lessons, future work, prev/next navigation, focus trap, and Escape.
Screenshots inside it open in the lightbox.

**Technology icons.** Brand colours are on at rest, never hover-gated. Python and Vite are
genuinely two-tone. GitHub, Linux and Express are achromatic brands, so they flip between a
light and dark value per theme instead of vanishing into the canvas.

**Kept as-is:** Programs, Credentials, Milestones, Chess, About, Education, Skills, Contact,
Footer. Order now matches the dock: Home → About → Skills → Builds → Programs → Credentials
→ Milestones → Chess → Contact.

---

## Refinement pass

**Pacing.** The loading window is 3.4s rather than 2.6s, the counter follows its
target more gently, 100 is held for 620ms before the hand-off, and the orbit's flight
home runs 1250ms. Nothing waits on a timer it does not need: everything real finishing
early still ends it early.

**The orbit was not static — it was too slow to see.** A circle looks identical at every
angle, so at 34s per turn (10°/second) only the dashed edge and the traveller dot carried
any motion and the whole thing read as frozen. Rings now run 18s / 13s / 26s and the node
ring 20s. The node ring and the counter-rotation on each icon must share a duration or the
icons slowly tip over; both are 20s.

**Dock.** `align-items:flex-end` was bottom-aligning the 22px divider against 44px icons,
putting its centre 11px below theirs — the misalignment next to the theme toggle.
Centred now, and verified equal to the pixel. Separately, `overflow-x:auto` forces
computed `overflow-y` to `auto` whatever you declare, which had quietly turned the dock
into a scroll box that clipped its own tooltips off at the top edge; scrolling is now
switched on only below 620px, where the row genuinely stops fitting. Magnification is
budgeted against the padding — a centre transform origin, 1.20× and a 5px lift inside
10px of room — so at full magnification an icon still sits 1.4px inside the pill.

**Card actions.** `margin-left:auto` plus wrapping put "Open Chatbot" and "View project"
on two different rows, 44px apart, on the Tech Your Future card. The foot is a two-column
grid now: same width, same height, same gap on every card.

**Numbered labels.** The `01`–`05` ordinals in Skills were decoration standing in for a
label the heading already provided. Gone, replaced with an accent tick; the per-group
tallies stay and now carry accessible labels.

**About.** Shortening the prose had left the text column ending ~80px above the facts.
Columns are closer to even, both start at the top, the lead paragraph carries more weight,
and the facts read as one panel instead of five loose rows.

**Project detail.** A single uniform gap gave the title-and-description block the same
separation from the first section as two unrelated sections have from each other, so the
description floated. The head now sits closer to what follows, with its own rule beneath.

**Contact.** One panel holds status, email, résumé and profiles. GitHub is live; LinkedIn
and Instagram stay on the page as inert placeholders marked "soon" rather than vanishing —
a `<span>`, never an `<a>` without an `href`, so nothing dead is focusable.

**Covers.** A portrait screenshot in a 16:10 frame shrinks to a strip with empty gutters,
so tall images opt into `--fit:cover` on the card while the detail view still shows the
whole image. Badges float over screenshots of wildly different brightness, so they carry
their own backing instead of depending on what is behind them.

## Bugs found and fixed in this pass

- **The hero's technology icons had never been on the rings.** `translateY(-43%)` on an
  element with `width: 0; height: 0` resolves to `translateY(0)`, because a percentage
  translate is measured against the element's own box. All seven icons were stacked in the
  exact centre of the orbit, underneath the wordmark. They are positioned with `top`
  against the orbit now.
- **A background tab could strand the whole page.** `requestAnimationFrame` never fires in
  a hidden tab, so the loader's counter never reached 100 and never called its own
  completion. The document-level backstop lifted the curtain but left the orbit parked in
  the middle of the screen with every section still `inert`. There is now a timer-based
  guard that runs where rAF does not, and whoever lifts the curtain also tears down the
  hand-off.
- **Background tabs throttle timers hard enough to reorder the landing.** A step scheduled
  for 300 ms could run *after* the 5 s backstop had already cleaned up, re-adding a class
  to an element that was finished. Each step now checks whether the hand-off is over.
- **The particle canvas would have been built at the wrong resolution.** It measured itself
  with `getBoundingClientRect()`, which includes transforms — and the orbit is scaled two to
  three times during the hand-off. It uses `offsetWidth`/`offsetHeight` now, which ignore
  transforms.
- **The orbit could not have escaped the backdrop.** `.shell` carries `z-index: 1`, a
  stacking context the orbit's `z-index: 95` could never leave. The hero drops its context
  for the duration of loading.

Earlier passes: dock base opacity, `contain: paint` clipping the traveller dots, the
particle mark's `init()` bailing before attaching its ResizeObserver, particles resting on
fractional pixels, Escape peeling two dialog layers at once, and the lightbox releasing the
scroll lock while the overlay was still open.

## Verified

- 375 / 1014 / 1280 / 1559 px — no horizontal overflow
- 0 console errors
- All 7 images load at their exact declared dimensions
- Scroll progress reads exactly `1.0` at the true bottom of the document
- All 7 orbit icons sit at their intended radius; none at the centre
- Three demo links resolve, all `target="_blank" rel="noopener noreferrer"`
- All three case studies render every section; none shows an "awaiting details" note
- Loader completes and removes itself; orbit lands with no residual transform, no
  leftover classes, no `inert` attributes and no loader element in the DOM
- Both demos confirmed live: SafeLink and CarZone

## Note on architecture

You asked for React + TypeScript + Framer Motion with `app/projects/[slug]/page.tsx`, and
also said to adapt rather than force a structure onto an existing project. This site is a
single dependency-free HTML file you can drag onto Netlify, so I kept that and applied the
same separation in place: central `PROJECTS` / `TECH` data, one render function per
component, no duplicated markup. If you'd rather have the real React app with routed
project pages, say so — it's a port, not a rewrite, and the data objects move across
unchanged.

## Deploying

Drag the folder onto [netlify.com/drop](https://app.netlify.com/drop), or push to GitHub and
enable Pages.

## Backups

- `index.v2.backup.html` — previous version
- `index.v1-claude.backup.html` / `index.v1-chatgpt.backup.html` — the two source portfolios
- `index.backup.html` — the original site
