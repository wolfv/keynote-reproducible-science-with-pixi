---
# Tufte-inspired theme — extracted to ./slidev-theme-tufte
theme: ./slidev-theme-tufte
title: Reproducible Science with Pixi
info: |
  ## Reproducible Science with Pixi
  Wolf Vollprecht · prefix.dev
  Guest lecture — invited by Prof. Johannes Köster (Bioconda)
class: text-center
drawings:
  persist: false
transition: slide-left
comark: true
duration: 50min
highlighter: shiki
---

<div class="relative mx-auto w-64 mb-4">
  <img src="/paxton.png" class="w-full" alt="Paxton" />
</div>


# Reproducible Science with Pixi

## Finishing, sharing, and trusting research software

<div class="mt-24 text-sm opacity-80">
Wolf Vollprecht at <img src="/prefix-logo.svg" class="inline align-middle h-5 mx-1" alt="prefix.dev" />
<br/>
<span class="italic">invited by Prof. Johannes Köster · Bioconda</span>
</div>


---

# Who am I?


<img src="/wolf.jpeg" class="absolute right-24 top-24 w-44 rounded-full" alt="Wolf" />
<div class="absolute right-12 bottom-24 w-72 h-44">
  <img v-click="[4, 5]" src="/logos/mamba.png" class="absolute inset-0 w-full h-full object-contain" alt="mamba" />
  <img v-click="[5, 6]" src="/logos/robostack.png" class="absolute inset-0 w-full h-full object-contain rounded shadow" alt="Robostack" />
  <img v-click="[6, 7]" src="/prefix-logo.svg" class="absolute inset-0 w-full h-full object-contain" alt="prefix.dev" />
  <RiveAnimation v-click="7" src="/paxton_animation.riv" class="absolute inset-0 w-full h-full" />
</div>

<v-clicks depth="2">

- Wolf Vollprecht
  - Github: [wolfv](https://github.com/wolfv)
- Studied Mechanical Engineering, then Robotics at ETH Zurich
- Founder of <img src="/prefix-logo.svg" class="inline align-middle h-5 mx-1" alt="prefix.dev" />

</v-clicks>


---

# The Reproducibility Crisis

### "It worked on my machine"

<v-clicks depth="2">

- A *Nature* survey of 1,500 scientists: **>70%** failed to reproduce another's experiments; **>50%** failed to reproduce their *own*.
- A huge share of computational results can't be re-run a year later:
  - the exact compiler / BLAS / CUDA version is gone,
  - a transitive dependency silently changed,
  - the `README` says *"just pip install and run"* — it doesn't.
- The code is often fine. **The environment rotted.**

</v-clicks>

<div v-click class="mt-6 text-center text-[var(--tufte-accent,#c14a26)]">
<em>Reproducibility = code + data + <strong>the exact environment it ran in</strong>.</em>
</div>

<!--
Open on the pain the audience feels. Don't oversell numbers; the point is
that environments rot, and that's the part we can actually fix.
-->

---

# Research Software Doesn't Get *Finished*

<img src="/paxton.png" class="absolute right-12 bottom-12 w-52" alt="Paxton" />

<v-clicks depth="2">

- A PhD writes a brilliant tool. It lives as:
  - a folder of scripts, a `conda env` someone remembers, a `requirements.txt` from 2022.
- It works for *them*, on *their* laptop, until they graduate.
- The last 10% — **packaging it so anyone can install it** — never happens:
  - it feels hard, boring, and unrewarded,
  - "I'll do it after the paper" (narrator: they did not).
- Result: great science that nobody else can run.

</v-clicks>

<div v-click class="mt-4 italic text-[var(--tufte-muted,#888)]">
This talk: how Pixi & the conda ecosystem can help!
</div>

<!--
This is Johannes' core point: people don't package their software to the
end. Land it emotionally — everyone in the room has a tool like this.
-->

---

# An Open-Source Journey

### the long road into package management

<div class="oss-flow mt-6">

<svg viewBox="0 0 1080 250" class="w-full" preserveAspectRatio="xMidYMid meet">
  <defs>
    <marker id="oss-arrow" viewBox="0 0 10 10" refX="9" refY="5"
      markerWidth="9" markerHeight="9" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#c14a26" />
    </marker>
  </defs>

  <!-- baseline -->
  <line x1="26" y1="130" x2="1054" y2="130" class="oss-base" />

  <g v-click="1">
    <image href="/silverstripe-symbol-blue.png" x="87" y="40" width="36" height="36" preserveAspectRatio="xMidYMid meet" />
    <text x="105" y="86"  class="oss-era">~2010</text>
    <rect x="26"  y="92"  width="158" height="76" rx="4" class="oss-box" />
    <text x="105" y="122" class="oss-name">Silverstripe</text>
    <text x="105" y="142" class="oss-role">PHP CMS,</text>
    <text x="105" y="158" class="oss-role">first OSS community</text>
  </g>

  <g v-click="2">
    <line x1="185" y1="130" x2="198" y2="130" class="oss-link" marker-end="url(#oss-arrow)" />
    <image href="/uberwriter_logo.svg" x="261" y="40" width="36" height="36" preserveAspectRatio="xMidYMid meet" />
    <text x="279" y="86"  class="oss-era">2012</text>
    <rect x="200" y="92"  width="158" height="76" rx="4" class="oss-box" />
    <text x="279" y="118" class="oss-name">UberWriter</text>
    <text x="279" y="138" class="oss-role">Ubuntu App Showdown —</text>
    <text x="279" y="154" class="oss-role">my first (painful!) .deb</text>
  </g>

  <g v-click="3">
    <line x1="359" y1="130" x2="372" y2="130" class="oss-link" marker-end="url(#oss-arrow)" />
    <image href="/quantstack.svg" x="435" y="40" width="36" height="36" preserveAspectRatio="xMidYMid meet" />
    <text x="453" y="86"  class="oss-era">QuantStack</text>
    <rect x="374" y="92"  width="158" height="76" rx="4" class="oss-box" />
    <text x="453" y="118" class="oss-name">xtensor · Jupyter</text>
    <text x="453" y="138" class="oss-role">NumPy-for-C++,</text>
    <text x="453" y="154" class="oss-role">xeus kernels &amp; widgets</text>
  </g>

  <g v-click="4">
    <line x1="533" y1="130" x2="546" y2="130" class="oss-link" marker-end="url(#oss-arrow)" />
    <image href="/logos/mamba.png" x="609" y="40" width="36" height="36" preserveAspectRatio="xMidYMid meet" />
    <text x="627" y="86"  class="oss-era">2019</text>
    <rect x="548" y="92"  width="158" height="76" rx="4" class="oss-box" />
    <text x="627" y="122" class="oss-name">mamba</text>
    <text x="627" y="142" class="oss-role">a fast conda,</text>
    <text x="627" y="158" class="oss-role">written in C++</text>
  </g>

  <g v-click="5">
    <line x1="707" y1="130" x2="720" y2="130" class="oss-link" marker-end="url(#oss-arrow)" />
    <image href="/logos/conda-mark.png" x="783" y="40" width="36" height="36" preserveAspectRatio="xMidYMid meet" />
    <text x="801" y="86"  class="oss-era">conda-forge</text>
    <rect x="722" y="92"  width="158" height="76" rx="4" class="oss-box" />
    <text x="801" y="122" class="oss-name">conda-forge</text>
    <text x="801" y="142" class="oss-role">community packaging</text>
    <text x="801" y="158" class="oss-role">+ RoboStack (ROS)</text>
  </g>

  <g v-click="6">
    <line x1="881" y1="130" x2="894" y2="130" class="oss-link" marker-end="url(#oss-arrow)" />
    <image href="/prefix-logo.svg" x="957" y="40" width="36" height="36" preserveAspectRatio="xMidYMid meet" />
    <text x="975" y="86"  class="oss-era">today</text>
    <rect x="896" y="92"  width="158" height="76" rx="4" class="oss-box oss-box--now" />
    <text x="975" y="122" class="oss-name">prefix.dev</text>
    <text x="975" y="142" class="oss-role">pixi · rattler · resolvo</text>
    <text x="975" y="158" class="oss-role">rattler-build</text>
  </g>
</svg>

</div>

<div v-click="7" class="oss-foot mt-2">
<em>that first <code>.deb</code> really made me sweat - and distribution on macOS / Windows still elusive.</em>
</div>

<style scoped>
.oss-flow { display: flex; justify-content: center; }
.oss-flow svg { font-family: var(--tufte-serif); max-width: 100%; max-height: 12rem; }
.oss-base { stroke: var(--tufte-rule, #ccc); stroke-width: 1; stroke-dasharray: 3 3; }
.oss-box {
  fill: #fffff8;
  stroke: #333;
  stroke-width: 1.4;
  filter: drop-shadow(0 2px 3px rgba(0,0,0,0.14));
}
.oss-box--now { stroke: #c14a26; }
.oss-name { font: bold 17px "et-book", serif; fill: #111; text-anchor: middle; }
.oss-role { font: italic 11.5px "et-book", serif; fill: #555; text-anchor: middle; }
.oss-era  { font: italic 12px "et-book", serif; fill: var(--tufte-accent, #c14a26); text-anchor: middle; }
.oss-link { stroke: #c14a26; stroke-width: 1.6; fill: none; }
.oss-badge { fill: #fffff8; stroke: var(--tufte-accent, #c14a26); stroke-width: 1.4; filter: drop-shadow(0 1px 2px rgba(0,0,0,0.15)); }
.oss-badge-mono { font: 600 19px "et-book", serif; fill: var(--tufte-accent, #c14a26); text-anchor: middle; }
.oss-foot {
  font-family: var(--tufte-serif);
  font-style: italic;
  font-size: 0.9rem;
  color: var(--tufte-accent, #c14a26);
  text-align: center;
}
.oss-flow g.slidev-vclick-target { transition: opacity 350ms ease-out; }
.oss-flow g.slidev-vclick-hidden { opacity: 0; }
</style>

<!--
The through-line: Silverstripe (PHP) → QuantStack (C++/Jupyter) → mamba →
conda-forge → prefix.dev. Tell it as "I kept landing in package-management
problems in every ecosystem I touched."
-->

---
layout: center
class: text-center
---

# Under the Hood
### *for the curious* — how Pixi is built

---

# How did we get here?

<div v-click="[1, 5]" class="absolute right-12 top-24 w-80 flex items-center justify-center">
  <img src="/logos/ros2.svg" class="w-full h-44 object-contain" alt="ROS" />
</div>

<v-clicks at="1">

- Wanted to use ROS,
- but ROS shipped only as `apt` packages on specific Ubuntu versions,
- Fedora, macOS, Windows users were stuck,
- so I spent a weekend hacking with `libsolv`:

</v-clicks>

<PainPoint v-click="6" class="pain-1">
  On Fedora, ROS just wasn't packaged. Every install ended in messy hacks.
</PainPoint>
<PainPoint v-click="7" class="pain-2">
  Helping anyone run ROS on macOS or Windows felt impossible.
</PainPoint>

<img v-click="5" src="/logos/paxton-frying-pan.svg" class="absolute paxton-frying-pan" alt="Paxton with a frying pan" />

<style scoped>
/* Playful arrangement: each pain note pinned at a slight tilt, like
 * post-its dropped onto the slide; Paxton angled in the bottom-right
 * holding the pan up toward them. */
.pain-1 {
  position: absolute;
  right: 4rem;
  top: 5.5rem;
  transform: rotate(-3deg);
  z-index: 2;
}
.pain-2 {
  position: absolute;
  right: 0.5rem;
  top: 17rem;
  transform: rotate(2.5deg);
  z-index: 2;
}
.paxton-frying-pan {
  width: 16rem;
  bottom: 1rem;
  right: 15rem;
  transform: scale(120%) scaleX(-1) rotate(-7deg);
  filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.15));
  z-index: 1;
}
</style>

---

# From libsolv to Mamba

<div class="grid grid-cols-12 gap-6 mt-2">

<div class="col-span-7">

<v-clicks>

- Conda packages are nice: cross-platform, cross-language,
- Superior to Docker for local development,
- Built **RoboStack**: distroless ROS on conda-forge (finally!),
- Then wrote **mamba** & **micromamba** in C++, a much faster conda

</v-clicks>

</div>

<div class="col-span-5 logo-col relative">

<div v-click="1" class="logo-pair conda-pair">
  <img src="/logos/conda-mark.png" alt="conda" class="logo-main conda-mark" />
  <img src="/logos/python.svg" alt="python" class="sticker python-sticker" />
</div>

<div v-click="3" class="logo-pair robostack-row">
  <img src="/logos/robostack.png" alt="robostack" class="logo-main robostack-mark" />
</div>

<div v-click="4" class="race">
  <div class="racer racer-conda">
    <img src="/logos/conda-mark.png" alt="conda" class="logo-mini" />
    <span class="speed-label slow">slow…</span>
  </div>
  <div class="racer racer-mamba">
    <img src="/logos/mamba.png" alt="micromamba" class="logo-mamba" />
    <img src="/logos/cpp.svg" alt="C++" class="sticker cpp-sticker" />
    <span class="speed-label fast">fast!</span>
  </div>
</div>

</div>

</div>

<style scoped>
.logo-col { min-height: 22rem; }
.logo-pair { position: absolute; display: inline-flex; align-items: center; }
.logo-main { width: 7rem; height: auto; filter: drop-shadow(0 3px 6px rgba(0,0,0,0.18)); }
.sticker {
  position: absolute;
  width: 2.4rem;
  height: 2.4rem;
  background: #fffff8;
  border-radius: 50%;
  padding: 0.25rem;
  box-shadow: 0 2px 4px rgba(0,0,0,0.18);
}

.conda-pair { top: 0.2rem; right: 6.5rem; transform: rotate(-4deg); }
.conda-pair .python-sticker { right: -1rem; bottom: -0.6rem; transform: rotate(8deg); }

.robostack-row { top: 7.5rem; right: 1.5rem; transform: rotate(5deg); }
.robostack-row .robostack-mark { width: 6rem; border-radius: 12px; }

.race {
  position: absolute;
  bottom: 0.5rem;
  left: 0;
  right: 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 0 0.5rem;
}
.racer { position: relative; display: flex; flex-direction: column; align-items: center; }
.logo-mini { width: 4.5rem; height: auto; filter: drop-shadow(0 2px 4px rgba(0,0,0,0.18)); }
.logo-mamba { width: 9rem; height: auto; filter: drop-shadow(0 3px 6px rgba(0,0,0,0.2)); }

.racer-mamba .cpp-sticker { position: absolute; right: -0.2rem; top: -0.6rem; transform: rotate(10deg); }

.speed-label {
  font-family: var(--tufte-serif);
  font-style: italic;
  font-size: 0.85rem;
  margin-top: 0.25rem;
}
.speed-label.slow { color: var(--tufte-muted, #888); }
.speed-label.fast { color: var(--tufte-accent, #c14a26); font-weight: 700; }

.racer-conda .logo-mini {
  animation: conda-crawl 3.2s ease-in-out infinite;
  filter: drop-shadow(0 2px 4px rgba(0,0,0,0.18)) grayscale(0.2);
  opacity: 0.85;
}
@keyframes conda-crawl {
  0%, 100% { transform: translateX(0) rotate(-2deg); }
  50%      { transform: translateX(0.6rem) rotate(2deg); }
}

.racer-mamba { animation: mamba-zoom 0.55s cubic-bezier(0.2, 0.9, 0.3, 1.4) both; }
@keyframes mamba-zoom {
  0%   { transform: translateX(-3rem) scale(0.6); opacity: 0; }
  60%  { transform: translateX(0.4rem) scale(1.08); opacity: 1; }
  100% { transform: translateX(0) scale(1); opacity: 1; }
}
.racer-mamba::before {
  content: '';
  position: absolute;
  left: -2.4rem;
  top: 45%;
  width: 2.2rem;
  height: 2px;
  background: linear-gradient(to right, transparent, var(--tufte-accent, #c14a26));
  border-radius: 2px;
  opacity: 0.7;
  box-shadow:
    0 -0.45rem 0 -0.5px var(--tufte-accent, #c14a26),
    0  0.45rem 0 -0.5px var(--tufte-accent, #c14a26);
}
</style>

---

# Wished for Something Better

<div class="grid grid-cols-[1fr_auto] gap-8 items-center">
<div>

<v-clicks>

- Mamba was C++, so I knew the domain there,
- Started **prefix.dev** and got funding,
- Hired Tim and another developer,
- I wanted to keep using C++,
- but the team voted Rust, 2 against 1!
- **So we rewrote it in Rust**

</v-clicks>

</div>
<div v-click="5" class="text-center relative w-64 mx-auto">
  <img src="https://rustacean.net/assets/rustacean-flat-happy.svg" class="w-64" alt="Ferris" />
  <div class="absolute text-6xl" style="top: 30%; left: 8%; transform: rotate(-20deg);">🏆</div>
</div>
</div>

---

# Why I care about this

<v-clicks>

- Working on package managers is a great *enabler* for science,
- Both algorithmic and engineering problems — fun for a CS crowd,
- People are genuinely grateful when "install" just works,
- Active Discord, ~250 online of 2500 members.

</v-clicks>

<div class="testimonials absolute right-12 top-28 w-[28rem] flex flex-col gap-3">

  <a v-click="5" href="https://github.com/prefix-dev/pixi/issues/1128" class="testimonial">
    <img src="https://avatars.githubusercontent.com/u/22605641?v=4" alt="Ben-Epstein" />
    <div class="body">
      <p>"Thanks for the awesome package and work! I'd love for pixi to become my go-to package manager, the python ecosystem really needs it."</p>
      <footer>— <strong>Ben-Epstein</strong> · <span>#1128</span></footer>
    </div>
  </a>

  <a v-click="6" href="https://github.com/prefix-dev/pixi/issues/3457" class="testimonial">
    <img src="https://avatars.githubusercontent.com/u/381141?v=4" alt="tringenbach" />
    <div class="body">
      <p>"I really like how pixi follows what I think of as the nodejs / <code>node_modules</code> pattern. I run <code>pixi install</code> and, thanks to the lock file, I get exactly what every other developer using pixi gets."</p>
      <footer>— <strong>tringenbach</strong> · <span>#3457</span></footer>
    </div>
  </a>

  <a v-click="7" href="https://github.com/prefix-dev/pixi/issues/5230" class="testimonial">
    <img src="https://avatars.githubusercontent.com/u/67614381?v=4" alt="garylvov" />
    <div class="body">
      <p>"I'm looking forward to using Pixi this New Year! As always, I've been enjoying using Pixi on my project."</p>
      <footer>— <strong>garylvov</strong> · <span>#5230</span></footer>
    </div>
  </a>

</div>

<style scoped>
.testimonials .testimonial {
  display: flex;
  gap: 0.7rem;
  align-items: flex-start;
  padding: 0.7rem 0.8rem;
  background: var(--tufte-bg);
  border: 1px solid var(--tufte-rule);
  border-radius: 4px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.08), 0 1px 2px rgba(0, 0, 0, 0.06);
  text-decoration: none !important;
  color: inherit;
  border-bottom: 1px solid var(--tufte-rule) !important;
  transition: transform 200ms ease, box-shadow 200ms ease;
}
.testimonials .testimonial:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.12), 0 1px 2px rgba(0, 0, 0, 0.08);
  border-bottom-color: var(--tufte-accent) !important;
}
.testimonials .testimonial img {
  width: 2.6rem;
  height: 2.6rem;
  border-radius: 50%;
  flex-shrink: 0;
  object-fit: cover;
  border: 1px solid rgba(0, 0, 0, 0.08);
}
.testimonials .testimonial .body { flex: 1; }
.testimonials .testimonial p {
  font-style: italic;
  font-size: 0.78rem;
  line-height: 1.35;
  color: var(--tufte-text);
  margin: 0;
}
.testimonials .testimonial p code {
  font-style: normal;
  font-family: var(--tufte-mono) !important;
  font-size: 0.85em !important;
}
.testimonials .testimonial footer {
  font-size: 0.7rem;
  color: var(--tufte-muted);
  margin-top: 0.25rem;
  font-style: normal;
}
.testimonials .testimonial footer strong {
  font-weight: 400;
  font-style: italic;
  color: var(--tufte-text);
}
.testimonials .testimonial footer span {
  font-family: var(--tufte-mono);
  font-size: 0.9em;
}
</style>

---

# Meet Pixi

<img src="/paxton.png" class="absolute right-12 w-64" alt="Paxton" />

### Open Source on Github: https://github.com/prefix-dev/pixi (7k)
<br />
<v-clicks>

- Built on top of conda and conda-forge
- *Global* and *Local* environments
- `pixi.toml` as its main manifest with a lock file: `pixi.lock`.
- Supports *binary* and *source* dependencies.
- Especially useful in project combining multiple programming languages
  - Robotics
  - Data Science
  - etc.

</v-clicks>

<div v-click="6">

## I'll explain more of this in depth

</div>

---

# Philosophy of Pixi

<v-clicks>

- Pixi values:
  - Fast.
  - User Friendly.
  - Isolated Environments.
  - Single tool.
  - Fun.
- First class Windows support
- `pixi run start` should be all you need

</v-clicks>


---
layout: two-cols
---

# Who's using `pixi`?

### Some repositories on GitHub with a `pixi.toml`

<div class="users-grid" :class="`clicks-${Math.min($clicks, 6)}`">

| stars | repository | how they use it |
|------:|:-----------|:-----------|
| **73k** | [python/cpython](https://github.com/python/cpython/tree/main/Tools/pixi-packages) | Build Environment for compiling CPython |
| **32k** | [numpy/numpy](https://github.com/numpy/numpy) | Dev environment for Contributors |
| **31k** | [FreeCAD/FreeCAD](https://github.com/FreeCAD/FreeCAD) | 5-platform C++/Python build & task runner |
| **26k** | [modular/modular](https://github.com/modular/modular) | recommended way to install MAX & Mojo |
| **5.4k** | [ros2/ros2](https://github.com/ros2/ros2) | windows installation, partial linux |
| **3.2k** | [NVIDIA/cuda-python](https://github.com/NVIDIA/cuda-python) | monorepo runner with CUDA 12 / 13 envs |

</div>

<style scoped>
.users-grid table {
  margin-top: 0.6rem;
  font-size: 0.95rem;
}
.users-grid th { font-weight: 400; font-style: italic; }
/* Each tbody row stays in the layout but starts muted, then brightens
 * cumulatively as its matching logo appears (clicks 1–5). */
.users-grid tbody tr {
  color: var(--tufte-muted);
  opacity: 0.4;
  transition: opacity 250ms ease, color 250ms ease;
}
.users-grid tbody tr a { color: inherit; }
.users-grid.clicks-1 tbody tr:nth-child(-n+1),
.users-grid.clicks-2 tbody tr:nth-child(-n+2),
.users-grid.clicks-3 tbody tr:nth-child(-n+3),
.users-grid.clicks-4 tbody tr:nth-child(-n+4),
.users-grid.clicks-5 tbody tr:nth-child(-n+5),
.users-grid.clicks-6 tbody tr:nth-child(-n+6) {
  color: var(--tufte-text);
  opacity: 1;
}
.logo-cloud {
  position: relative;
  width: 100%;
  height: 100%;
}
.logo-cloud img {
  position: absolute;
  object-fit: contain;
  filter: drop-shadow(0 2px 6px rgba(0, 0, 0, 0.12));
}
.logo-cloud .l-python  { top: 4%;  left: 18%; width: 28%; transform: rotate(-6deg); }
.logo-cloud .l-numpy   { top: 10%; right: 4%; width: 34%; transform: rotate(4deg); }
.logo-cloud .l-freecad { top: 36%; left: 4%;  width: 26%; transform: rotate(8deg); }
.logo-cloud .l-modular { top: 40%; right: 18%; width: 20%; transform: rotate(-3deg); }
.logo-cloud .l-nvidia  { bottom: 18%; left: 26%; width: 32%; transform: rotate(2deg); }
.logo-cloud .l-ros2    { bottom: 4%;  right: 6%; width: 32%; transform: rotate(-4deg); }
</style>

::right::

<div class="logo-cloud">
  <img v-click="1" src="/logos/python.svg"  class="l-python"  alt="Python" />
  <img v-click="2" src="/logos/numpy.svg"   class="l-numpy"   alt="NumPy" />
  <img v-click="3" src="/logos/freecad.svg" class="l-freecad" alt="FreeCAD" />
  <img v-click="4" src="/logos/modular.svg" class="l-modular" alt="Modular" />
  <img v-click="5" src="/logos/ros2.svg"    class="l-ros2"    alt="ROS 2" />
  <img v-click="6" src="/logos/nvidia.svg"  class="l-nvidia"  alt="NVIDIA" />
</div>

<!--
Counts pulled from a github code-search for `filename:pixi.toml`,
deduped to ~500 repos, then queried via GraphQL for stargazerCount and
sorted. Skipped prefix-dev/pixi itself and pixi-adjacent tooling.
-->

---

# The conda ecosystem

<img src="/conda.png" class="absolute right-12 w-64" alt="conda" />

### A cross-platform, cross-language package ecosystem

<br />

<v-clicks>

- Ships C, C++, Rust, Fortran, R, Java, ... whole native stacks
- Packages live on **channels**, basically indexes
- Isolated environments similar to `.venv`
- Origins in scientific computing now used in a bunch of places.

</v-clicks>

<!--
Frame conda as a generic native-package system. The talk's earlier
"this could be bigger" beat lands here. Drop `/conda.png` in public/.
-->

---

# conda-forge

<img v-click="[1, 5]" src="/conda-forge.png" class="absolute right-12 w-64" alt="conda-forge" />
<div v-click="5" class="absolute right-0 top-72 w-164">
<img src="/prefix-screenshot.png" class="rounded-xl" alt="conda-forge" />
<div v-click="6" class="prefix-stamp">
  <img src="/rust-logo.svg" alt="Rust" />
</div>
</div>

<style scoped>
.prefix-stamp {
  position: absolute;
  top: 0%;
  right: 2%;
  transform: rotate(14deg);
  padding: 0.6rem;
  border: 3px solid black;
  border-radius: 22%;
  background: rgba(255, 255, 255, 1);
  pointer-events: none;
}
.prefix-stamp img {
  width: 5rem;
  height: 5rem;
  display: block;
}
</style>

### The community channel that powers most of the ecosystem

<br />

<v-clicks>

- Community-maintained channel, **~28,000 feedstocks**
- One **recipe** (feedstock) per package, one CI per recipe
- Curated packages, need to get through a review first.
- Differs from `pypi`, `crates.io` etc. **No developer-machine publishing**

</v-clicks>

---

# Bioconda

<img src="/conda.png" class="absolute right-12 w-56 opacity-90" alt="conda" />

### conda-forge's sister channel — for the life sciences

<br/>

<v-clicks depth="2">

- **>10,000 bioinformatics tools**: aligners, variant callers, assemblers, …
- Same model as conda-forge: one recipe per tool, community review, CI builds for Linux/macOS.
- The de-facto way to install bioinformatics software — and the backbone of pipelines (Snakemake, Galaxy, nf-core).
- Started by your host, **Prof. Johannes Köster**, and a large community.
- *Bioconda, Nature Methods 2018* — one of the most-cited reproducibility papers in the field.

</v-clicks>

<div v-click class="mt-5 text-center text-[var(--tufte-accent,#c14a26)]">
<em>If your field has a channel, packaging your tool means joining an ecosystem — not shipping a lonely tarball.</em>
</div>

<!--
Nod to the host. The point for students: there's already a curated home
for their software; "finishing" it means a PR, not a private server.
-->

---

# ...and emscripten-forge

### conda-forge's sister channel — for the *browser* (WebAssembly)

<br/>

<v-clicks depth="2">

- Same recipe model, different target: every package **recompiled to WebAssembly** (Emscripten).
- Brings the conda ecosystem into the browser — **Python, R, C++, Octave**, even legacy Fortran libs.
- Community-run, hosted on prefix.dev, built with the same rattler / rattler-build stack.
- Powers **JupyterLite** and **`notebook.link`** — conda environments with *no server* (we'll see it shortly).

</v-clicks>

<div v-click class="mt-5 text-center text-[var(--tufte-accent,#c14a26)]">
<em>Bioconda, HEP, emscripten-forge — one recipe model, many specialized communities.</em>
</div>

<!--
The "sub-communities" point: the recipe model isn't just life sciences.
emscripten-forge targets WASM and powers the browser notebooks later.
-->

---

# How conda-forge ships a package

<div class="cf-stage cf-ships-slide relative mt-6">

<img src="./assets/conda-forge-flow.svg" class="w-full" alt="conda-forge flow" />

<RecipeCard v-click="1" side="left" side-offset="30%" top="4%" width="60%" font-size="0.7rem">

```yaml
# recipe.yaml
package:
  name: btop
  version: "1.4.5"

source:
  url: https://github.com/aristocratos/btop/archive/v${{ version }}.tar.gz
  sha256: 4a4d…

build:
  number: 0
  script: make && make install PREFIX=$PREFIX

requirements:
  build:
    - ${{ compiler('cxx') }}
    - make
  host:
    - libcxx
```

</RecipeCard>

</div>

<style>
.slidev-layout:has(.cf-ships-slide) {
  overflow: visible !important;
}
</style>

<!--
sources + recipe → CI → binary packages → channel.
Say it in plain English while the diagram does the lifting.
-->

---

# Where conda-forge Fits

### one matrix, five ecosystems

<div class="eco-cmp mt-4">

| | Debian `apt` | PyPI / CRAN | Docker | Nix | **conda-forge + pixi** |
|---|:---:|:---:|:---:|:---:|:---:|
| cross-platform (Lin/mac/Win) | ✗ | ✓ | ~ | ~ | **✓** |
| cross-language | ✓ | ✗ | ✓ | ✓ | **✓** |
| prebuilt binaries | ✓ | ~ | ✓ | ✓ | **✓** |
| lock file / reproducible | ✗ | ~ | ✗ | ✓ | **✓** |
| curated / reviewed | ✓ | ~ | ✗ | ~ | **✓** |
| no root needed | ✗ | ✓ | ~ | ✓ | **✓** |
| per-project envs | ✗ | ✓ | ✓ | ✓ | **✓** |

</div>

<div v-click class="mt-4 eco-foot">
<em>Nix is the closest on reproducibility — conda-forge adds Windows, prebuilt scientific binaries, and a gentler on-ramp.</em>
</div>

<style scoped>
.eco-cmp table { width: 100%; font-size: 0.8rem; border-collapse: collapse; }
.eco-cmp th { font-weight: 400; font-style: italic; padding: 0.2rem 0.3rem; border-bottom: 1px solid var(--tufte-rule); }
.eco-cmp td { padding: 0.18rem 0.3rem; text-align: center; }
.eco-cmp td:first-child, .eco-cmp th:first-child { text-align: left; font-style: italic; color: var(--tufte-muted, #555); }
.eco-cmp th:last-child, .eco-cmp td:last-child {
  background: rgba(193,74,38,0.06);
  color: var(--tufte-accent, #c14a26);
}
.eco-foot {
  font-family: var(--tufte-serif); font-style: italic; font-size: 0.85rem;
  color: var(--tufte-accent, #c14a26); text-align: center;
}
</style>

<!--
Quick mental map before diving into pixi. Be fair: Debian/apt is curated
but Linux-only & system-wide; PyPI is one language & open publishing
(CRAN is reviewed, hence the ~); Docker drifts unless pinned; Nix is the
real reproducibility rival. Don't dwell — it orients, then move on.
-->

---
layout: two-cols
---

# A `pixi.toml`: basics

<br/>

<v-clicks at="1">

1. *`pixi`*` add python`
2. *`pixi`*` add --feature test pytest`
3. *`pixi`*` project environment add test --feature test`
4. *`pixi`*` task add greet '...'`
5. *`pixi`*` run greet` 
6. *`pixi`*` run -e test pytest`

</v-clicks>

<!--
One slide, six clicks. Each click runs a real pixi command and the
manifest on the right morphs to match. The seventh click swaps the
manifest for the file tree showing the two isolated environments pixi
materialised on disk.
-->

::right::

<div v-click.hide="7">

````md magic-move {at:1, lines: true}
```toml
[workspace]
channels = ["conda-forge"]
name = "demo"
platforms = ["osx-arm64"]
version = "0.1.0"

[tasks]

[dependencies]
```
```toml
[workspace]
channels = ["conda-forge"]
name = "demo"
platforms = ["osx-arm64"]
version = "0.1.0"

[tasks]

[dependencies]
python = ">=3.14.4,<3.15"
```
```toml
[workspace]
channels = ["conda-forge"]
name = "demo"
platforms = ["osx-arm64"]
version = "0.1.0"

[tasks]

[dependencies]
python = ">=3.14.4,<3.15"

[feature.test.dependencies]
pytest = "*"
```
```toml
[workspace]
channels = ["conda-forge"]
name = "demo"
platforms = ["osx-arm64"]
version = "0.1.0"

[tasks]

[dependencies]
python = ">=3.14.4,<3.15"

[feature.test.dependencies]
pytest = "*"

[environments]
test = ["test"]
```
```toml
[workspace]
channels = ["conda-forge"]
name = "demo"
platforms = ["osx-arm64"]
version = "0.1.0"

[tasks]
greet = "python -c 'print(\"hello, meetup\")'"

[dependencies]
python = ">=3.14.4,<3.15"

[feature.test.dependencies]
pytest = "*"

[environments]
test = ["test"]
```
```bash
$ pixi run greet
hello, meetup
```
```bash
$ pixi run -e test pytest --version
pytest 9.0.3
```
````

</div>

<div class="env-stack">

<div v-click="[7, 8]" class="env-layer">

<FileTree
  rootLabel=".pixi/envs/"
  :tree="[
    { name: 'default', type: 'dir', comment: '`pixi run`', children: [
      { name: 'bin', type: 'dir', children: [
        { name: 'python', type: 'file' },
        { name: 'pip', type: 'file' },
      ]},
      { name: 'conda-meta', type: 'dir', children: [
        { name: 'python-3.14.4-h0_0.json', type: 'file' },
      ]},
      { name: 'lib/python3.14/site-packages/', type: 'dir' },
      { name: 'include/', type: 'dir' },
      { name: 'share/', type: 'dir' },
    ]},
    { name: 'test', type: 'dir', comment: '`pixi run -e test`', children: [
      { name: 'bin', type: 'dir', children: [
        { name: 'python', type: 'file' },
        { name: 'pytest', type: 'file' },
        { name: 'pip', type: 'file' },
      ]},
      { name: 'conda-meta', type: 'dir', children: [
        { name: 'python-3.14.4-h0_0.json', type: 'file' },
        { name: 'pytest-9.0.3-py_0.json', type: 'file' },
      ]},
      { name: 'lib/python3.14/site-packages/', type: 'dir', comment: 'pytest, _pytest, …' },
      { name: 'include/', type: 'dir' },
      { name: 'share/', type: 'dir' },
    ]},
  ]"
/>

</div>

<div v-click="8" class="env-layer">

<img src="./assets/pixi-env-reflinks.svg" class="w-full" alt="pixi envs reflinking from the global package cache" />

</div>

</div>

<style scoped>
.env-stack {
  position: relative;
}
.env-layer {
  position: absolute;
  inset: 0;
}
</style>


<style>
/* Disable the theme's slide-scoped overflow scroll for this one slide so
 * the rotated recipe card can extend past the SVG without being clipped. */
.slidev-layout {
  overflow: visible !important;
}
</style>


---
layout: two-cols
---

# The Lock File *is* Reproducibility

<br/>

<v-clicks depth="2">

- `pixi add` resolves once, then writes **`pixi.lock`**:
  - every package pinned to an **exact build**,
  - with a **sha256 hash** of each artifact,
  - for **every platform** you target — in one file.
- Commit it next to your code. A year later, on another machine:
  - `pixi install` rebuilds the *same* environment, bit-for-bit.
- Lockfile **v7** is portable: no machine-specific absolute paths.
- This is the difference between *"pip install and pray"* and **reproducible**.

</v-clicks>

::right::

```yaml
# pixi.lock  (excerpt)
environments:
  default:
    packages:
      osx-arm64:
      - conda: https://conda.anaconda.org/conda-forge/
               osx-arm64/numpy-2.0.2-py312_0.conda
        sha256: 4a4d8f…   # pinned + verified
      linux-64:
      - conda: https://conda.anaconda.org/conda-forge/
               linux-64/numpy-2.0.2-py312_0.conda
        sha256: 91cef8…
```

<div class="mt-3 text-xs opacity-70">
Same manifest → same lock → same environment, on every OS.
</div>

<!--
The single most important slide for a reproducibility talk. The lock file
is the artifact that makes the science re-runnable. Hashes = you also know
nothing was swapped under you.
-->

---
layout: center
<!--class: text-center-->
---

# Some more demo's

---
layout: two-cols
---

# Demo: Global installations (`btop`)

<v-clicks at="1">

- One manifest, one isolated env per tool
- `pixi global install btop`, get its own env
- Trampoline in `~/.pixi/bin` (on `$PATH`)

</v-clicks>

<br/>

<div v-click="1">

```toml {lines: true}
# ~/.pixi/manifests/pixi-global.toml
# .. other things
[envs.btop]
channels = ["conda-forge"]
dependencies = { btop = "*" }
exposed = { btop = "btop" }
```

</div>

::right::

<div v-click="3">

<FileTree
  rootLabel="~/.pixi/"
  :tree="[
    { name: 'bin', type: 'dir', comment: 'everything exposed sits here', children: [
      { name: 'btop', type: 'link'},
      { name: 'eza', type: 'link' },
      { name: 'jj', type: 'link' },
      { name: '…', type: 'link' },
    ]},
    { name: 'manifests', type: 'dir', children: [
      { name: 'pixi-global.toml', type: 'file', comment: 'contains your global env' },
    ]},
    { name: 'envs', type: 'dir', children: [
      { name: 'btop', type: 'dir', comment: 'isolated conda env', children: [
        { name: 'bin/btop', type: 'file' },
        { name: 'conda-meta', type: 'dir', children: [
          { name: 'btop-1.4.5-h49c215f_0.json', type: 'file' },
          { name: 'libcxx-22.1.3-h55c6f16_0.json', type: 'file' },
        ]},
        { name: 'lib/', type: 'dir' },
        { name: 'share/btop/themes/', type: 'dir' },
      ]},
      { name: 'eza', type: 'dir' },
      { name: 'jj', type: 'dir' },
    ]},
  ]"
/>

</div>

---
layout: center
class: text-center
---

# Finishing your software

### the last 10% — from *"a folder of scripts"* to *"`pixi add mytool`"*

<div class="mt-6 text-left max-w-2xl mx-auto">
<v-clicks>

- A package = your code + a **recipe** that says how to build it.
- conda-forge / Bioconda already have the compilers and the CI.
- The claim: this is an **afternoon**, not a quarter.

</v-clicks>
</div>

---

# Building Packages: `Pixi` as a Polyglot

<v-clicks>

- conda-forge has: C++, Rust, R, Fortran etc. compilers
- Normally conda packages are binary.
- We have `pixi build`: *source directory* into a conda package
- **backend** per language

</v-clicks>


<div v-click class="mt-4">
<img src="./assets/pixi-multilang-flow.svg" class="w-full" alt="pixi multi-language build flow" />
</div>

<!--
Source → conda package, language-specific backend, one lock.
Don't read the bullets; let them land. Pivot straight to the demo.
-->

---

# Build backends: one per language

<v-clicks>

- A *backend* is a separate executable shipped as its own conda package
- Job: take a **source dir + manifest** → produce a **`.conda`**
- The frontend speaks **JSON-RPC 2.0 over stdio**
- One backend per ecosystem — each knows its own conventions

</v-clicks>

<div class="grid grid-cols-2 gap-x-8 gap-y-1 mt-3 text-sm">
  <div v-click>• <code>pixi-build-rust</code> — Cargo projects</div>
  <div v-click>• <code>pixi-build-python</code> — pyproject / setuptools</div>
  <div v-click>• <code>pixi-build-cmake</code> — CMake</div>
  <div v-click>• <code>pixi-build-r</code> — R packages</div>
  <div v-click>• <code>pixi-build-mojo</code> — Mojo</div>
  <div v-click>• <code>pixi-build-ros</code> — ROS</div>
  <div v-click>• <code>pixi-build-rattler-build</code> — full <code>recipe.yaml</code></div>
  <div v-click>• … or roll your own</div>
</div>

<div v-click class="mt-4">

```text
  frontend                          backend (spawned process)
     │                                 │
     │ ── negotiate_capabilities ────▶ │   "what api do we speak?"
     │ ◀── capabilities, api_version   │
     │                                 │
     │ ── initialize (manifest) ─────▶ │   "here's the source + workspace"
     │ ◀── init metadata               │
     │                                 │
     │ ── conda/build_v1 (env) ──────▶ │   "build it, here's host/build prefix"
     │ ◀── path to built .conda        │
```

</div>

<!--
The wire format is small on purpose: anyone can write a backend.
The handshake mirrors LSP — capability negotiation, then init, then work.
-->

---
layout: two-cols
---

# Source deps in `pixi.toml`

<br/>

<v-clicks>

- Conda deps come from a channel as *binary*
- But you can also depend on *source*:
  - **`path`** — a local checkout next to you
  - **`git`** — a remote repo at a `rev` / `branch` / `tag`
- `pixi-build` is what turns either into a conda package
- The build runs in its own isolated env, like conda-forge does
- Same resolver, same lock file, same install path

</v-clicks>

::right::

```toml
[workspace]
channels  = ["conda-forge"]
platforms = ["osx-arm64"]
preview   = ["pixi-build"]

[dependencies]
python = ">=3.13"

# local source dependency
mylib = { path = "../mylib" }

# git source dependency
boltz = { git    = "https://github.com/prefix-dev/boltz.git",
          rev    = "a1b2c3d" }
```

<!--
Two new flavors of dependency. Don't dwell — just point at path/git
and say "pixi-build is the thing that fills the gap to a .conda".
-->


---
layout: two-cols
---

# Caching: immutable git, mutable paths

<br/>

<v-clicks>

- **Git refs are immutable.** A `rev` resolves to a full commit SHA — once.
- Stored under `~/.cache/pixi/git/`:
  - `db/{hash}/` — bare repo per remote
  - `checkouts/{hash}/{sha}/` — hardlinked snapshot
  - `locks/` — serialize parallel fetches
- **Path deps can change at any time.** `pixi-glob` watches them:
  - newest **mtime** across matched files, or
  - **sha256** of contents (normalized line endings)
- Built `.conda` is cached per `work_directory`
- Lock-file pins it: `PinnedGitSpec(sha)` / `PinnedPathSpec(path, hash)`

</v-clicks>

::right::

```yaml
# pixi.lock  (excerpt)
- kind: source
  name: mylib
  path: ../mylib
  input-hash: sha256:bf3e…

- kind: source
  name: boltz
  git: https://github.com/prefix-dev/boltz.git
  rev: a1b2c3d4e5f6789…   # pinned forever
```

<div class="mt-3 text-xs opacity-70">
git: <code>rev</code> → SHA → never re-fetched.<br/>
path: rebuild when mtime / hash moves.
</div>

<!--
Two regimes, one lock. Git is content-addressed by SHA so the cache is
a write-once store. Path deps are the awkward case — we don't own them,
so we fingerprint and re-check on every pixi run.
-->


---

# A Real Recipe: `varlociraptor`

<v-clicks depth="2">

- Your host's own variant caller — written in **Rust**, lives on **Bioconda**.
- One recipe → `pixi add -c bioconda varlociraptor`, on every platform.
- It uses `rust-htslib`, which links the **C** library `htslib`:
  - conda-forge ships `htslib` + the compression libs too,
  - so the *polyglot* build (Rust + C) just works — no system packages.
- `cargo-auditable` bakes an **SBOM** into the binary *(callback to trust)*.

</v-clicks>

<RecipeCard v-click="2" side="right" class="vlr-recipe">

```yaml
# bioconda recipe.yaml
context:
  version: "8.7.0"

package:
  name: varlociraptor
  version: ${{ version }}

source:
  url: https://github.com/varlociraptor/varlociraptor/archive/v${{ version }}.tar.gz
  sha256: 4a4d8f…

build:
  number: 0
  script:
    - cargo-auditable install --no-track --locked
        --root ${{ PREFIX }} --path .

requirements:
  build:
    - ${{ compiler('c') }}
    - ${{ compiler('rust') }}
    - cargo-auditable
    - cmake
    - make
  host:
    - htslib
    - openssl
    - zlib
    - bzip2
    - xz
```

</RecipeCard>

<div class="absolute left-12 bottom-6 text-xs italic opacity-60">
recipe shape is illustrative; varlociraptor is maintained by the Köster lab.
</div>

<style>
.slidev-layout:has(.vlr-recipe) {
  overflow: visible !important;
}
</style>


---
layout: two-cols
---

# Publish to Your Own Channel: `pixi publish`

### the instant route — no review queue

<v-clicks depth="2">

- Built a package? **`pixi publish https://prefix.dev/<your-channel>`** builds *and* uploads in one step.
- Anyone can use it right away: `pixi add -c https://prefix.dev/<channel> mytool`.
- Targets beyond prefix.dev: **anaconda.org, quetz, Artifactory, S3** — your channel, your rules.
- Perfect for **internal/lab tools, pre-release builds**, or before you're ready for public review.

</v-clicks>

::right::

```bash
# build + upload in one step
$ pixi publish https://prefix.dev/my-lab

# …or two steps, for more control
$ pixi build --output-dir ./out
$ pixi upload prefix \
    --channel my-lab ./out/*.conda

# then, anyone, anywhere:
$ pixi add -c https://prefix.dev/my-lab mytool
```

<div class="mt-4 text-sm text-[var(--tufte-accent,#c14a26)]">
<em>Two routes, one recipe: your channel <strong>now</strong> — or conda-forge for curated, community reach (next).</em>
</div>

<!--
The self-publish route, contrasted with the conda-forge community route on
the next slide. Same recipe.yaml feeds both. Stress the "internal tool /
pre-release" use case — very relevant for a lab.
-->

---
layout: two-cols
---

# Get it onto conda-forge

### one PR, then bots do the rest

<v-clicks depth="2">

- Fork **`staged-recipes`**, drop in a `recipe.yaml`, open a PR.
- A maintainer reviews; CI builds on **Linux, macOS, Windows** for you.
- Merge → you get a **feedstock** repo and your package is live.
- From then on, bots keep it alive:
  - `regro-cf-autotick-bot` opens a PR on every new upstream release,
  - rebuilds when a dependency bumps its ABI.
- Your tool is now `pixi add mytool` for *the whole world* — and reproducible.

</v-clicks>

::right::

```yaml
# recipe.yaml — that's the whole thing
package:
  name: mytool
  version: "0.3.1"

source:
  url: https://github.com/me/mytool/archive/v0.3.1.tar.gz
  sha256: 9c1e…

build:
  number: 0
  script: python -m pip install . -vv

requirements:
  host:
    - python
    - pip
  run:
    - python >=3.10
    - numpy

tests:
  - python:
      imports: [mytool]
```

<!--
The "afternoon, not a quarter" payoff. Stress: you don't run the builds,
you don't maintain the matrix, the bots chase upstream for you.
-->

---
layout: two-cols
---

# Case Study: a Whole Field Coordinating

### High-Energy Physics, packaged on conda-forge — with a live dashboard

<v-clicks depth="2">

- HEP software (ROOT, LHAPDF, Pythia, …) used to mean CVMFS, bespoke builds, *"works only on lxplus"*.
- **HEP Packaging Coordination** (IRIS-HEP, M. Feickert et al.) is getting **cross-platform** builds onto conda-forge.
- Their org page is a **status dashboard**: every tool × every platform, version badges — grouped by *Analysis, Simulation, ATLAS / CMS / LHCb, Scikit-HEP, …*
- Payoff: `pixi add root pyhf lhapdf` — reproducible analysis on your laptop (even **arm64 Mac**), CI, and the grid.
- Facilities follow: the **Purdue Analysis Facility** migrated conda → pixi.

</v-clicks>

::right::

<div v-click="1" class="hep-dash">
<div class="dash-head">hep-packaging-coordination · on conda-forge</div>

<table>
<thead><tr><th>tool</th><th>linux-64</th><th>osx-arm64</th><th>win-64</th></tr></thead>
<tbody>
<tr><td>root</td><td>✓</td><td>✓</td><td>—</td></tr>
<tr><td>lhapdf</td><td>✓</td><td>✓</td><td>✓</td></tr>
<tr><td>pythia8</td><td>✓</td><td>✓</td><td>—</td></tr>
<tr><td>collier</td><td>✓</td><td>✓</td><td>✓</td></tr>
<tr><td>eko</td><td>✓</td><td>✓</td><td>✓</td></tr>
<tr><td>pyhf</td><td>✓</td><td>✓</td><td>✓</td></tr>
</tbody>
</table>

<div class="dash-chips">
<span>Analysis</span><span>Simulation</span><span>Grid</span><span>ATLAS</span><span>CMS</span><span>LHCb</span><span>Scikit-HEP</span>
</div>
</div>

<div class="mt-2 text-xs italic opacity-60">
illustrative — the real dashboard lives at github.com/hep-packaging-coordination
</div>

<style scoped>
.hep-dash {
  border: 1px solid var(--tufte-rule);
  border-radius: 6px;
  background: var(--tufte-bg, #fffff8);
  box-shadow: 0 2px 6px rgba(0,0,0,0.10);
  padding: 0.6rem 0.8rem;
}
.hep-dash .dash-head {
  font-family: var(--tufte-mono);
  font-size: 0.72rem;
  color: var(--tufte-muted, #888);
  margin-bottom: 0.4rem;
}
.hep-dash table { width: 100%; font-size: 0.8rem; border-collapse: collapse; }
.hep-dash th {
  font-weight: 400; font-style: italic; text-align: center;
  color: var(--tufte-muted, #888); border-bottom: 1px solid var(--tufte-rule);
  padding: 0.15rem 0.3rem;
}
.hep-dash td { text-align: center; padding: 0.18rem 0.3rem; }
.hep-dash td:first-child, .hep-dash th:first-child {
  text-align: left; font-family: var(--tufte-mono); color: var(--tufte-text);
}
.hep-dash tbody td:not(:first-child) { color: #2a8c3e; font-weight: 600; }
.hep-dash .dash-chips {
  display: flex; flex-wrap: wrap; gap: 0.3rem; margin-top: 0.6rem;
}
.hep-dash .dash-chips span {
  font-family: var(--tufte-serif); font-style: italic; font-size: 0.62rem;
  color: var(--tufte-muted, #888);
  border: 1px solid var(--tufte-rule); border-radius: 10px;
  padding: 0.05rem 0.45rem;
}
</style>

<!--
The "you're not alone" slide. A whole experiment ecosystem coordinates
its packaging on conda-forge and tracks it on a public dashboard. Ties
back to Bioconda — communities, not lonely tarballs. Cross-platform incl.
arm64 Mac is the headline.
-->

---
layout: center
class: text-center
---

# Security & Trust
### who built the thing you just installed?

---

# The Supply-Chain Problem

<v-clicks depth="2">

- A package manager runs **other people's code on your machine** — at install *and* at runtime.
- The 2024 **`xz`/liblzma** backdoor: a malicious maintainer nearly shipped an SSH backdoor to every Linux distro.
- On `pypi` / `npm`: anyone can publish anything, from any laptop, instantly. Typosquats and account takeovers are routine.
- For science this is also a *correctness* problem: a swapped binary silently changes your results.

</v-clicks>

<div v-click class="mt-6 text-center text-[var(--tufte-accent,#c14a26)]">
<em>Reproducible isn't enough — you also want to know <strong>what</strong> you reproduced.</em>
</div>

---

# How conda-forge raises the bar

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

<v-clicks depth="2">

- **No developer-machine publishing.** Every artifact is built by conda-forge's CI from a reviewed recipe.
- **Human review** of each new feedstock (and of who can touch it).
- **Pinned + hashed** in your `pixi.lock`: an install either matches the hash or fails.
- Recipes can embed an **SBOM** — e.g. `cargo-auditable` bakes the dependency tree into the binary.

</v-clicks>

</div>

<div>

<v-clicks depth="2">

- We went further: **Sigstore attestations** for conda packages *(CEP — I wrote it)*:
  - **Fulcio** issues a short-lived cert tied to the *GitHub identity* that built the package,
  - **Rekor** is an append-only **transparency log** — every signature is public and tamper-evident,
  - so you can prove *"this `.conda` was built by conda-forge's CI, from that commit"* — keyless, no secrets to leak.

</v-clicks>

</div>

</div>

<div v-click class="mt-5 text-center text-[var(--tufte-accent,#c14a26)]">
<em>Curated build + lock-file hashes + transparency log = a chain you can actually verify.</em>
</div>

<!--
I can speak to the Sigstore CEP first-hand. Keep it concrete: Fulcio =
"who", Rekor = "publicly logged so removal is detectable", attestation
ties artifact ↔ source ↔ builder.
-->

---
layout: two-cols
---

# Conda / Pixi vs. Containers

### the question I always get

<v-clicks depth="2">

- A **container** ships a whole OS image: opaque, large, great for *deployment*.
- A **pixi env** ships a manifest + lock: transparent, native, great for *development*.
- Containers drift too: a `Dockerfile` with `apt-get install python3` is **not** reproducible — it's "whatever was newest that day".
- A `pixi.lock` *inside* a container makes the image itself reproducible.

</v-clicks>

::right::

<div class="cmp mt-2">

| | **Container** | **Pixi env** |
|---|---|---|
| reproducible by default | only if pinned | ✓ lock file |
| transparent contents | layers / opaque | ✓ explicit deps |
| size | GBs | MBs–GBs |
| edit & iterate | rebuild image | instant |
| runs without root / daemon | often needs both | ✓ |
| HPC-friendly | needs Apptainer | ✓ + Apptainer |
| great for *shipping* | ✓✓ | ✓ |

</div>

<div class="mt-3 text-xs italic opacity-70">
Not either/or. Develop with pixi; ship the lock file <em>in</em> a container.
</div>

<style scoped>
.cmp table { font-size: 0.8rem; }
.cmp th { font-weight: 400; font-style: italic; }
.cmp td:first-child { color: var(--tufte-muted); font-style: italic; }
</style>

<!--
Johannes asked for this explicitly. Punchline: it's not a competition.
The Dockerfile-drift point usually lands — most "reproducible" images
aren't.
-->

---
layout: two-cols
---

# Best of Both: Pixi *in* a Container

<v-clicks depth="2">

- **`pixi-docker`**: official base images with pixi preinstalled — `FROM ghcr.io/prefix-dev/pixi`, then `pixi install`. The lock file makes the layer deterministic.
- **`pixitainer`**: a pixi extension — `pixi containerize` turns your workspace into an **Apptainer / Singularity / Docker** image, in one command.
  - HPC clusters love Apptainer (rootless, no daemon); bioinformatics pipelines already speak it.
  - `--as-is` makes the container obey the `pixi.lock` exactly — no surprise installs.

</v-clicks>

::right::

```dockerfile
# pixi-docker: deterministic image from your lock
FROM ghcr.io/prefix-dev/pixi:latest
COPY . /app
WORKDIR /app
RUN pixi install --locked   # honour pixi.lock
CMD ["pixi", "run", "start"]
```

<div v-click class="mt-4">

```bash
# pixitainer: one command → an HPC-ready image
$ pixi global install -c https://prefix.dev/raphaelribes \
    -c conda-forge pixitainer
$ pixi containerize -s          # → pixitainer.sif (Apptainer)

$ apptainer run pixitainer.sif my-task
```

</div>

<div class="mt-3 text-xs italic opacity-70">
pixitainer · community extension by Raphael Ribes (Zenodo DOI, BSD-3).
</div>

<!--
The reconciliation slide. pixi for the env, the container for the cluster.
The lock file is what makes the container honest. Demo pixi containerize
live if there's time.
-->

---
layout: two-cols
---

# Conda in the Browser: `notebook.link`

### share a notebook that just runs — no install, no server

<v-clicks depth="2">

- **emscripten-forge**: the conda ecosystem recompiled to **WebAssembly** — and **not just Python: full R and C++ kernels** run client-side too, plus Octave and legacy Fortran libs.
- **JupyterLite** runs Jupyter *entirely in the browser*: a static site, no backend, no kernel server.
- **`notebook.link`** (prefix.dev) ties them together: publish a notebook → get a link → anyone runs it live in their browser.
- Same modern stack underneath — rattler/mamba solve, packages served from prefix.dev.
- Reproducibility win: **zero-install** sharing for reviewers, students, and paper supplements.

</v-clicks>

::right::

<div class="nbl-art">
<svg viewBox="0 0 300 210" class="w-full" preserveAspectRatio="xMidYMid meet">
  <!-- browser frame -->
  <rect x="10" y="10" width="280" height="190" rx="8" class="nbl-win" />
  <rect x="10" y="10" width="280" height="30" rx="8" class="nbl-bar" />
  <circle cx="26" cy="25" r="4" class="nbl-dot" />
  <circle cx="40" cy="25" r="4" class="nbl-dot" />
  <circle cx="54" cy="25" r="4" class="nbl-dot" />
  <rect x="70" y="17" width="210" height="16" rx="8" class="nbl-url" />
  <text x="80" y="29" class="nbl-url-text">notebook.link/abc123</text>
  <!-- a cell -->
  <rect x="26" y="56" width="248" height="26" rx="3" class="nbl-cell" />
  <text x="36" y="73" class="nbl-code">import numpy as np; np.arange(6)**2</text>
  <!-- output -->
  <text x="36" y="104" class="nbl-out">array([ 0, 1, 4, 9, 16, 25])</text>
  <!-- plot-ish -->
  <rect x="26" y="118" width="248" height="50" rx="3" class="nbl-plot" />
  <polyline points="34,160 70,148 106,150 142,132 178,138 214,116 250,120" class="nbl-line" />
  <!-- wasm badge -->
  <rect x="150" y="176" width="124" height="20" rx="10" class="nbl-badge" />
  <text x="212" y="190" class="nbl-badge-text">running in WebAssembly</text>
</svg>
</div>

<div class="mt-1 text-xs italic opacity-60">
Python · R · C++ · Octave — all in the tab, nothing installed.
</div>

<style scoped>
.nbl-art svg { max-height: 9rem; display: block; margin: 0 auto; }
.nbl-art .nbl-win { fill: #fffff8; stroke: #333; stroke-width: 1.4; filter: drop-shadow(0 2px 4px rgba(0,0,0,0.15)); }
.nbl-art .nbl-bar { fill: #f0efe6; stroke: #333; stroke-width: 1.4; }
.nbl-art .nbl-dot { fill: var(--tufte-muted, #aaa); }
.nbl-art .nbl-url { fill: #fffff8; stroke: var(--tufte-rule, #ccc); stroke-width: 1; }
.nbl-art .nbl-url-text { font: 10px "IBM Plex Mono", monospace; fill: var(--tufte-accent, #c14a26); }
.nbl-art .nbl-cell { fill: rgba(193,74,38,0.05); stroke: var(--tufte-rule, #ccc); stroke-width: 1; }
.nbl-art .nbl-code { font: 11px "IBM Plex Mono", monospace; fill: #222; }
.nbl-art .nbl-out  { font: 11px "IBM Plex Mono", monospace; fill: #555; }
.nbl-art .nbl-plot { fill: #fff; stroke: var(--tufte-rule, #ccc); stroke-width: 1; }
.nbl-art .nbl-line { fill: none; stroke: var(--tufte-accent, #c14a26); stroke-width: 1.6; }
.nbl-art .nbl-badge { fill: rgba(193,74,38,0.08); stroke: var(--tufte-accent, #c14a26); stroke-width: 1; }
.nbl-art .nbl-badge-text { font: italic 9.5px "et-book", serif; fill: var(--tufte-accent, #c14a26); text-anchor: middle; }
</style>

<!--
Pairs with pixi-pdf: two ways to ship a runnable artifact. The headline:
the whole conda stack, compiled to WASM, runs in a browser tab with no
server. Great for paper supplements and teaching.
-->


---
layout: two-cols
---

# GPUs without the `module load`

<v-clicks depth="2">

- conda-forge ships the **whole CUDA stack as packages** — `cuda-version`, `cudnn`, `pytorch` GPU builds.
- No `module load cuda/12.2`, no root, no hand-built Docker image.
- Tell pixi the machine has a GPU via **`system-requirements`**:
  - it then resolves **GPU builds**; without it you get CPU builds.
- `__cuda` is a **virtual package** — pixi detects the driver and solves against it.
- One manifest, **two environments** (cpu / gpu) — the lock file pins the exact CUDA build.

</v-clicks>

::right::

```toml
[workspace]
channels  = ["conda-forge"]
platforms = ["linux-64", "osx-arm64"]

[dependencies]
python = ">=3.12"

# GPU lives in its own feature/env
[feature.gpu.system-requirements]
cuda = "12"

[feature.gpu.dependencies]
cuda-version = "12.*"
pytorch = { version = "*", channel = "conda-forge" }

[environments]
gpu = ["gpu"]          # pixi run -e gpu ...
default = []           # CPU-only
```

<div class="mt-3 text-xs italic opacity-70">
Same lock file → same CUDA build on your laptop's check and the GPU node.
</div>

<!--
Bio framing: GPU basecalling (nanopore), AlphaFold-style folding, deep
variant callers. The win: no cluster module gymnastics, reproducible CUDA.
-->

---
layout: two-cols
---

# Deploying to an HPC Cluster

<v-clicks depth="2">

- Clusters are hostile to reproducibility: ancient system Python, `module load` roulette, **no root**.
- Pixi installs into the **project dir** (`.pixi/`) — no admin, no touching system packages.
- The **lock file** travels: login node, every compute node, your laptop → the *same* env.
- Multi-platform lock: develop on `osx-arm64`, run on `linux-64`, from **one manifest**.
- Locked-down node with no network? Wrap it with **`pixitainer`** → one Apptainer image.
- Plays nicely with the pipeline managers your field already uses:
  - **Snakemake** *(also from the Köster lab)*, Nextflow, nf-core.

</v-clicks>

::right::

```bash
# On the login node — no sudo, no modules
$ curl -fsSL https://pixi.sh/install.sh | sh
$ git clone mylab/variant-pipeline && cd variant-pipeline

# Rebuild the exact locked env (incl. CUDA build)
$ pixi install --locked

# Submit the job — compute node runs the same env
$ sbatch run.sh
#   └─ pixi run -e gpu snakemake --cores 32
```

<div v-click class="mt-4 text-sm text-[var(--tufte-accent,#c14a26)]">
<em>The cluster runs exactly what passed on your laptop — by construction.</em>
</div>

<!--
This is the "deployment to HPC / bio use cases" payoff. Concrete: a
Snakemake variant-calling pipeline, GPU basecalling, all reproducible
because the lock file is the source of truth.
-->

---
layout: two-cols
---

# A Thesis That Carries Its Own Env

### `pixi-pdf` — a fun proof-of-concept

<v-clicks depth="2">

- A PDF can hold **file attachments** — so why not the environment?
- **`pixi-pdf`** embeds your `pixi.toml` + `pixi.lock` straight into the document.
- Hand someone *just the PDF* of your thesis or paper:
  - **extract** the project and `pixi install` the exact env, or
  - **run** the embedded project right from the PDF.
- The reproducibility dream: the artifact *is* the environment — code and paper travel together.
- Experimental & hacky — but it makes the point. *(prefix-dev/pixi-pdf)*

</v-clicks>

::right::

<div class="pdf-art">
<svg viewBox="0 0 260 230" class="w-full" preserveAspectRatio="xMidYMid meet">
  <!-- document -->
  <rect x="40" y="14" width="180" height="200" rx="6" class="pdf-page" />
  <text x="130" y="44" class="pdf-title">thesis.pdf</text>
  <line x1="64" y1="62"  x2="196" y2="62"  class="pdf-rule" />
  <line x1="64" y1="76"  x2="196" y2="76"  class="pdf-rule" />
  <line x1="64" y1="90"  x2="160" y2="90"  class="pdf-rule" />
  <!-- embedded env "paperclip" card -->
  <rect x="74" y="116" width="112" height="78" rx="5" class="pdf-env" />
  <text x="130" y="136" class="pdf-env-cap">📎 embedded</text>
  <text x="130" y="158" class="pdf-env-file">pixi.toml</text>
  <text x="130" y="178" class="pdf-env-file">pixi.lock</text>
</svg>
</div>

```bash
$ pixi-pdf embed thesis.pdf     # tuck env inside
$ pixi-pdf extract thesis.pdf   # years later…
$ cd thesis && pixi install     # exact env, rebuilt
```

<style scoped>
.pdf-art svg { max-height: 9rem; display: block; margin: 0 auto; }
.pdf-art .pdf-page { fill: #fffff8; stroke: #333; stroke-width: 1.4; filter: drop-shadow(0 2px 4px rgba(0,0,0,0.15)); }
.pdf-art .pdf-title { font: italic 14px "et-book", serif; fill: #111; text-anchor: middle; }
.pdf-art .pdf-rule { stroke: var(--tufte-rule, #ccc); stroke-width: 2; }
.pdf-art .pdf-env { fill: rgba(193,74,38,0.06); stroke: var(--tufte-accent, #c14a26); stroke-width: 1.4; stroke-dasharray: 4 3; }
.pdf-art .pdf-env-cap  { font: italic 11px "et-book", serif; fill: var(--tufte-accent, #c14a26); text-anchor: middle; }
.pdf-art .pdf-env-file { font: 13px "IBM Plex Mono", Consolas, monospace; fill: #333; text-anchor: middle; }
</style>

<!--
The crowd-pleaser. It's a hack, say so — but "your paper carries its own
environment" is the reproducibility ideal in one image.
-->


---
# This is converting the ecosystem to rust
src: ./pages/converting-to-rust.md
---

---

# Resolvo, our SAT Solver

<img src="/logos/paxton-juggler.png" alt="resolvo" class="absolute right-12 top-8 w-20 drop-shadow-md" />

<div class="solver-flow mt-2">

<svg viewBox="0 0 880 170" class="w-full" preserveAspectRatio="xMidYMid meet">
<defs>
<marker id="rs-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="9" markerHeight="9" orient="auto-start-reverse">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#c14a26" />
</marker>
<marker id="rs-back-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#888" />
</marker>
</defs>

<text x="115" y="20" class="rs-cap">request</text>
<rect x="20" y="32" width="190" height="110" rx="6" class="rs-box" />
<text x="115" y="60" class="rs-row">numpy &gt;=2.0</text>
<text x="115" y="84" class="rs-row">scipy &gt;=1.13</text>
<text x="115" y="108" class="rs-row">python 3.12.*</text>

<line x1="216" y1="87" x2="288" y2="87" class="rs-arrow" marker-end="url(#rs-arrow)" />

<text x="440" y="20" class="rs-cap">resolvo</text>
<rect x="294" y="32" width="292" height="110" rx="6" class="rs-box rs-box--solver" />

<text x="440" y="50" class="rs-search-cap">Package Resolution</text>

<text x="318" y="75" class="rs-search-step rs-search-step--ok">2.</text>
<text x="395" y="75" class="rs-search-node rs-search-node--ok">scipy 1.13</text>
<text x="448" y="75" class="rs-search-arrow-tok">→</text>
<text x="498" y="75" class="rs-search-node rs-search-node--ok">numpy 2.0.2</text>
<text x="563" y="75" class="rs-search-mark rs-search-mark--ok">✓</text>

<path d="M 308 110 C 295 100, 295 90, 310 82" class="rs-search-backtrack" marker-end="url(#rs-back-arrow)" fill="none" />
<text x="358" y="97" class="rs-search-tag">↺ backtrack</text>

<text x="318" y="120" class="rs-search-step rs-search-step--fail">1.</text>
<text x="395" y="120" class="rs-search-node rs-search-node--fail">scipy 1.14</text>
<text x="475" y="120" class="rs-search-mark rs-search-mark--fail">✗ conflict</text>

<line x1="592" y1="87" x2="664" y2="87" class="rs-arrow" marker-end="url(#rs-arrow)" />

<text x="765" y="20" class="rs-cap">a consistent set</text>
<rect x="670" y="32" width="190" height="110" rx="6" class="rs-box rs-box--out" />
<text x="765" y="60" class="rs-row rs-row--picked">numpy 2.0.2</text>
<text x="765" y="84" class="rs-row rs-row--picked">scipy 1.13.1</text>
<text x="765" y="108" class="rs-row rs-row--picked">python 3.12.7</text>

<text x="440" y="162" class="rs-foot">…that's the job. now: how do you make it ecosystem-agnostic?</text>
</svg>

</div>

<div class="grid grid-cols-12 gap-6 mt-2">

<div v-click="1" class="col-span-7 trait-snippet">

<div class="snippet-cap">the whole interface, in one trait</div>

```rust {all|2-5|7-9|11-13|all}
trait DependencyProvider: Interner {
  async fn get_candidates(&self, name: NameId)
    -> Option<Candidates>;

  async fn get_dependencies(&self, s: SolvableId)
    -> Dependencies;

  async fn filter_candidates(&self,
    cs: &[SolvableId], vs: VersionSetId,
    inverse: bool) -> Vec<SolvableId>;

  async fn sort_candidates(&self, ...);
}
```

</div>

<div v-click="2" class="col-span-5 conda-glue self-end">

<div class="snippet-cap">conda support is just an <code>impl</code> of that trait, in <code>rattler_solve</code>:</div>

```rust
impl DependencyProvider
  for CondaDependencyProvider<'_>
{ ... }

impl Interner
  for CondaDependencyProvider<'_>
{ ... }
```

</div>

</div>

<style scoped>
.resolvo-credit {
  font-family: var(--tufte-serif);
  font-style: italic;
  font-size: 0.85rem;
  color: var(--tufte-muted, #888);
  margin-top: 0.4rem;
}
.resolvo-credit code {
  font-family: var(--tufte-mono);
  font-style: normal;
  font-size: 0.92em;
  background: rgba(193, 74, 38, 0.06);
  padding: 0 0.18em;
  border-radius: 2px;
}
.solver-flow svg { font-family: var(--tufte-serif); max-height: 9rem; }
.solver-flow .rs-cap { font: italic 12px "et-book", serif; fill: #888; text-anchor: middle; }
.solver-flow .rs-box {
  fill: #fffff8;
  stroke: #333;
  stroke-width: 1.4;
  filter: drop-shadow(0 2px 3px rgba(0,0,0,0.14));
}
.solver-flow .rs-box--solver { stroke: #c14a26; }
.solver-flow .rs-box--out    { stroke: #333; }
.solver-flow .rs-row {
  font: 13px "IBM Plex Mono", Consolas, monospace;
  fill: #222;
  text-anchor: middle;
}
.solver-flow .rs-row--picked { fill: var(--tufte-accent, #c14a26); }
.solver-flow .rs-foot        { font: italic 12px "et-book", serif; fill: #555; text-anchor: middle; }
.solver-flow .rs-arrow {
  stroke: #c14a26;
  stroke-width: 1.6;
  fill: none;
}
.solver-flow .rs-search-cap   { font: italic 11.5px "et-book", serif; fill: #888; text-anchor: middle; }
.solver-flow .rs-search-step       { font: bold 11.5px "et-book", serif; text-anchor: end; }
.solver-flow .rs-search-step--fail { fill: #888; }
.solver-flow .rs-search-step--ok   { fill: var(--tufte-accent, #c14a26); }
.solver-flow .rs-search-node       { font: 11.5px "IBM Plex Mono", Consolas, monospace; text-anchor: middle; }
.solver-flow .rs-search-node--fail { fill: #888; text-decoration: line-through; }
.solver-flow .rs-search-node--ok   { fill: var(--tufte-accent, #c14a26); }
.solver-flow .rs-search-mark       { font: 12px "IBM Plex Mono", Consolas, monospace; text-anchor: middle; }
.solver-flow .rs-search-mark--fail { fill: #888; font-style: italic; }
.solver-flow .rs-search-mark--ok   { fill: #2a8c3e; font: 14px serif; }
.solver-flow .rs-search-arrow-tok  { font: 12px "IBM Plex Mono", Consolas, monospace; fill: var(--tufte-accent, #c14a26); text-anchor: middle; }
.solver-flow .rs-search-backtrack {
  stroke: #888;
  stroke-width: 1.2;
  fill: none;
}
.solver-flow .rs-search-tag {
  font: italic 10px "et-book", serif;
  fill: #888;
  text-anchor: start;
}
.trait-snippet :deep(pre), .conda-glue :deep(pre) {
  font-size: 0.72rem !important;
  line-height: 1.4 !important;
  margin: 0 !important;
}
.snippet-cap {
  font-family: var(--tufte-serif);
  font-style: italic;
  font-size: 0.78rem;
  color: var(--tufte-muted, #888);
  margin-bottom: 0.25rem;
}
.snippet-cap code {
  font-family: var(--tufte-mono);
  font-style: normal;
  font-size: 0.9em;
  background: rgba(193, 74, 38, 0.06);
  padding: 0 0.18em;
  border-radius: 2px;
}
</style>

---

# Rattler, Conda Primitives

<div class="grid grid-cols-12 gap-6 mt-2">

<div class="col-span-9">

<v-clicks>

- A *library*-first reimplementation of conda's primitives in Rust.
- Used by `pixi`, `prefix.dev`, `py-rattler` (Python bindings), `mise`, parts of `mamba`, and now `conda` itself (`conda --solver rattler`).
- Async I/O, Multithreaded

</v-clicks>

</div>

<div class="col-span-3 flex justify-center">
  <img src="/logos/paxton-rattler.png" alt="rattler" class="w-32 drop-shadow-md" />
</div>

</div>

<div v-click="4" class="rattler-map mt-2">

<svg viewBox="0 0 760 230" class="w-full" preserveAspectRatio="xMidYMid meet">
  <defs>
    <marker id="rt-arrow" viewBox="0 0 10 10" refX="9" refY="5"
      markerWidth="9" markerHeight="9" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#c14a26" />
    </marker>
  </defs>

  <!-- Foundation: conda_types, full width across the top -->
  <rect x="200" y="10" width="360" height="46" rx="4" class="rt-box rt-box--base" />
  <text x="380" y="32" class="rt-name">rattler_conda_types</text>
  <text x="380" y="48" class="rt-role">Version, MatchSpec, RepoData, NoArchType, …</text>

  <!-- Three middle crates -->
  <rect x="20"  y="100" width="220" height="54" rx="4" class="rt-box" />
  <text x="130" y="124" class="rt-name">rattler_repodata_gateway</text>
  <text x="130" y="142" class="rt-role">fetch &amp; parse the index</text>

  <rect x="270" y="100" width="220" height="54" rx="4" class="rt-box" />
  <text x="380" y="124" class="rt-name">rattler_solve</text>
  <text x="380" y="142" class="rt-role">resolvo glue for conda</text>

  <rect x="520" y="100" width="220" height="54" rx="4" class="rt-box" />
  <text x="630" y="124" class="rt-name">rattler_package_streaming</text>
  <text x="630" y="142" class="rt-role">read / write .conda archives</text>

  <!-- Top-level: rattler -->
  <rect x="270" y="184" width="220" height="40" rx="4" class="rt-box rt-box--top" />
  <text x="380" y="210" class="rt-name">rattler</text>

  <!-- Dotted lines from base down to the three middle crates -->
  <line x1="380" y1="56" x2="130" y2="100" class="rt-link rt-link--dotted" />
  <line x1="380" y1="56" x2="380" y2="100" class="rt-link rt-link--dotted" />
  <line x1="380" y1="56" x2="630" y2="100" class="rt-link rt-link--dotted" />

  <!-- Solid arrows from middle crates into rattler -->
  <line x1="130" y1="154" x2="320" y2="184" class="rt-link" marker-end="url(#rt-arrow)" />
  <line x1="380" y1="154" x2="380" y2="184" class="rt-link" marker-end="url(#rt-arrow)" />
  <line x1="630" y1="154" x2="440" y2="184" class="rt-link" marker-end="url(#rt-arrow)" />

  <text x="380" y="76" class="rt-caption">shared types</text>
</svg>

</div>

<div v-click="5" class="rattler-foot mt-2">
…and a dozen more (cache, networking, shell, lock, index, menuinst, …): pick what you need.
</div>

<style scoped>
.rattler-map svg { font-family: var(--tufte-serif); max-width: 100%; max-height: 11rem; }
.rattler-map .rt-box {
  fill: #fffff8;
  stroke: #333;
  stroke-width: 1.4;
  filter: drop-shadow(0 2px 3px rgba(0,0,0,0.14));
}
.rattler-map .rt-box--base { stroke: #888; }
.rattler-map .rt-box--top  { stroke: #c14a26; }
.rattler-map .rt-name {
  font: 13px "IBM Plex Mono", Consolas, monospace;
  fill: var(--tufte-accent, #c14a26);
  text-anchor: middle;
}
.rattler-map .rt-role {
  font: italic 11px "et-book", serif;
  fill: #555;
  text-anchor: middle;
}
.rattler-map .rt-caption {
  font: italic 10.5px "et-book", serif;
  fill: #888;
  text-anchor: middle;
}
.rattler-map .rt-link {
  stroke: #c14a26;
  stroke-width: 1.4;
  fill: none;
}
.rattler-map .rt-link--dotted {
  stroke: #888;
  stroke-width: 1;
  stroke-dasharray: 3 2;
}
.rattler-foot {
  font-family: var(--tufte-serif);
  font-style: italic;
  font-size: 0.85rem;
  color: var(--tufte-accent, #c14a26);
  text-align: center;
}
.snippet-cap {
  font-family: var(--tufte-serif);
  font-style: italic;
  font-size: 0.78rem;
  color: var(--tufte-muted, #888);
  margin-bottom: 0.25rem;
}
</style>

---

# Rattler-Build, the Package Builder

<div class="grid grid-cols-12 gap-6 mt-2">

<div class="col-span-9">

<v-clicks>

- A from-scratch replacement for `conda-build`, written in Rust.
- Standalone binary, *no Python in the build pipeline*.
- New, stricter `recipe.yaml` schema (CEP-13/14), Jinja-templated.
- Cross-platform: Linux, macOS, Windows; reproducible-ish.
- Already used to build many `conda-forge` packages.

</v-clicks>

</div>

<div class="col-span-3 flex justify-center">
  <img src="/logos/paxton-builder.png" alt="rattler-build" class="w-32 drop-shadow-md" />
</div>

</div>

<div v-click="6" class="rb-flow mt-2">

<svg viewBox="0 0 760 110" class="w-full" preserveAspectRatio="xMidYMid meet">
  <defs>
    <marker id="rb-arrow" viewBox="0 0 10 10" refX="9" refY="5"
      markerWidth="9" markerHeight="9" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#c14a26" />
    </marker>
  </defs>

  <rect x="10"  y="20" width="150" height="60" rx="4" class="rb-box" />
  <text x="85"  y="48" class="rb-name">recipe.yaml</text>
  <text x="85"  y="66" class="rb-role">+ Jinja vars</text>
  <line x1="162" y1="50" x2="198" y2="50" class="rb-arrow" marker-end="url(#rb-arrow)" />

  <rect x="200" y="20" width="170" height="60" rx="4" class="rb-box" />
  <text x="285" y="44" class="rb-name">build env</text>
  <text x="285" y="62" class="rb-role">solve, fetch, link</text>
  <text x="285" y="76" class="rb-role">(uses rattler)</text>
  <line x1="372" y1="50" x2="408" y2="50" class="rb-arrow" marker-end="url(#rb-arrow)" />

  <rect x="410" y="20" width="170" height="60" rx="4" class="rb-box" />
  <text x="495" y="44" class="rb-name">run script</text>
  <text x="495" y="62" class="rb-role">capture file list</text>
  <text x="495" y="76" class="rb-role">+ patch prefixes</text>
  <line x1="582" y1="50" x2="618" y2="50" class="rb-arrow" marker-end="url(#rb-arrow)" />

  <rect x="620" y="20" width="130" height="60" rx="4" class="rb-box rb-box--out" />
  <text x="685" y="48" class="rb-name">.conda</text>
  <text x="685" y="66" class="rb-role">archive</text>
</svg>

</div>

<style scoped>
.rb-flow svg { font-family: var(--tufte-serif); max-width: 100%; max-height: 7rem; }
.rb-box      { fill: #fffff8; stroke: #333; stroke-width: 1.4; filter: drop-shadow(0 2px 3px rgba(0,0,0,0.14)); }
.rb-box--out { stroke: #c14a26; }
.rb-name     { font: 16px "et-book", serif; font-weight: bold; fill: #111; text-anchor: middle; }
.rb-role     { font: italic 11px "et-book", serif; fill: #555; text-anchor: middle; }
.rb-arrow    { stroke: #c14a26; stroke-width: 1.6; fill: none; }
</style>

---

# Why so fast?

<div class="text-left mt-4">
<v-clicks>

- **`Rattler`**. Parallel download, extract and link, bounded by an IO semaphore.
- **`Rattler`**. Reflinks first, then hardlinks, then copy. Fresh envs cost almost nothing.
- **`Rattler`**. Sparse `.conda` fetches over HTTP range requests. Often skip the full archive.
- **`Rattler`**. Sharded `zstd` repodata, conditional GET. Warm start is nearly free.
- **`Resolvo`**. Lazy CDCL solving. Only fetches metadata for packages it actually considers.

</v-clicks>
</div>

<div v-click class="text-center mt-8 text-[var(--tufte-accent,#c14a26)]">
<em>Owning the stack means every layer can pull its weight.</em>
</div>

<!--
Verified in the source: rattler `crates/rattler/src/install/installer/mod.rs` (FuturesUnordered, IO semaphore), `link.rs` (LinkMethod::Reflink/Hardlink/Copy + memmap2 prefix patch), `package_streaming/src/reqwest/sparse.rs` (range requests), `repodata_gateway/src/gateway/sharded_subdir/` (sharded zstd msgpack), resolvo `src/solver/` (CDCL/watched-literals/VSIDS) + lazy DependencyProvider.
-->

---

# Putting It All Together

<div class="grid grid-cols-2 gap-x-10 gap-y-2 mt-4">

<div>

<v-clicks depth="2">

- **The environment is the hard part** — pin it with a `pixi.lock`, commit it, and your results survive.
- **Finish your software.** A `recipe.yaml` + a PR to conda-forge / Bioconda turns a script into `pixi add mytool` for everyone.
- **Trust what you install:** curated builds, hashed lock files, Sigstore transparency.

</v-clicks>

</div>

<div>

<v-clicks depth="2">

- **Pixi and containers aren't rivals** — develop with pixi, ship the lock file inside an Apptainer/Docker image (`pixitainer`, `pixi-docker`).
- **GPUs and HPC, reproducibly** — the CUDA stack is just packages; the lock file runs the same on your laptop and the cluster.
- It's **fast, cross-platform, and fun** — and it's the same ecosystem your field already uses.

</v-clicks>

<div v-click class="mt-5 text-center text-[var(--tufte-accent,#c14a26)]">
<em>Do the last 10%. Future-you (and your reviewers) will thank you.</em>
</div>

</div>

</div>

---

# Come Build With Us

### I hope this was inspiring — now jump in

<div class="cta-cards mt-6 grid grid-cols-2 gap-6">

<a v-click="1" href="https://discord.gg/kKV8ZxyzY4" class="cta-card">
  <div class="cta-head">Prefix Discord</div>
  <p>Pixi, rattler & rattler-build — chat with the developers and ~250 others online.</p>
  <div class="cta-link">discord.gg/kKV8ZxyzY4</div>
</a>

<a v-click="2" href="https://conda-forge.zulipchat.com/" class="cta-card">
  <div class="cta-head">conda-forge Zulip</div>
  <p>Recipes, feedstocks & packaging help from the whole conda-forge community.</p>
  <div class="cta-link">conda-forge.zulipchat.com</div>
</a>

</div>

<div v-click="3" class="cta-offer mt-6">
<strong>Got scientific software that isn't packaged yet?</strong><br/>
Bring it to me — I'll help you get it onto conda-forge / Bioconda, hands-on.
<div class="cta-contact">Wolf Vollprecht · <a href="mailto:hi@prefix.dev">hi@prefix.dev</a></div>
</div>

<style scoped>
.cta-cards .cta-card {
  display: block;
  padding: 0.9rem 1rem;
  background: var(--tufte-bg, #fffff8);
  border: 1px solid var(--tufte-rule);
  border-radius: 6px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.08);
  text-decoration: none !important;
  color: inherit;
  border-bottom: 1px solid var(--tufte-rule) !important;
  transition: transform 200ms ease, box-shadow 200ms ease, border-color 200ms ease;
}
.cta-cards .cta-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 12px rgba(0,0,0,0.12);
  border-bottom-color: var(--tufte-accent) !important;
}
.cta-cards .cta-head {
  font-family: var(--tufte-serif);
  font-style: italic;
  font-size: 1.05rem;
  color: var(--tufte-text);
  margin-bottom: 0.35rem;
}
.cta-cards p {
  font-size: 0.85rem;
  line-height: 1.4;
  color: var(--tufte-muted, #555);
  margin: 0 0 0.5rem 0;
}
.cta-cards .cta-link {
  font-family: var(--tufte-mono);
  font-size: 0.8rem;
  color: var(--tufte-accent, #c14a26);
}
.cta-offer {
  text-align: center;
  font-family: var(--tufte-serif);
  font-size: 1.05rem;
  line-height: 1.5;
  color: var(--tufte-text);
  border-top: 1px solid var(--tufte-rule);
  padding-top: 1rem;
}
.cta-offer strong { color: var(--tufte-accent, #c14a26); }
.cta-offer .cta-contact {
  font-size: 0.85rem;
  color: var(--tufte-muted, #888);
  margin-top: 0.5rem;
}
.cta-offer .cta-contact a {
  font-family: var(--tufte-mono);
  color: var(--tufte-accent, #c14a26);
}
</style>

<!--
The emotional close: inspiring → join the community → and my personal
offer to help package their tools. Say the offer out loud; it lands.
-->

---
layout: center
class: text-center
---

# Thanks For Listening
### Feel Free to ask me Anything

<div class="grid mt-10 grid-cols-2 gap-x-8 gap-y-6 my-6 justify-items-center">
  <a href="https://github.com/prefix-dev/pixi"><img src="/logos/pixi-banner.png" alt="pixi" class="max-h-30 object-contain drop-shadow-md" /></a>
  <a href="https://github.com/conda/rattler"><img src="/logos/rattler-banner.webp" alt="rattler" class="max-h-30 object-contain drop-shadow-md" /></a>
  <a href="https://github.com/prefix-dev/rattler-build"><img src="/logos/rattler-build-banner.webp" alt="rattler-build" class="max-h-30 object-contain drop-shadow-md" /></a>
  <a href="https://github.com/prefix-dev/resolvo"><img src="/logos/resolvo-banner.webp" alt="resolvo" class="max-h-30 object-contain drop-shadow-md" /></a>
</div>
