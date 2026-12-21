# Plan: Sensors "Active Scan" — make manning the sensors console matter

## Goal

Make the SENSORS station a real decision: powering it (1 bar) keeps the existing 6-second hazard warning, but **manning the console extends it to a 10-second "active scan"** — with a live `T-Ns` countdown on the warning toast and a visibly faster/brighter radar sweep so players can see the bonus working (the same legibility problem the helm had, fixed the same way).

## Current context / assumptions

- **Repo**: `/home/divide/Space_farer` (git, remote `github.com/DivideZAR/space-farer`, branch `main`, HEAD `fc18ea4`). Single self-contained game file: **`index.html`** (~2,240 lines, vanilla JS + canvas, no build step, no dependencies). Do not touch anything else.
- **The game**: isometric ship-management vertical slice. Crew: captain (player, `G.crew[0]`) + 3 AI (`G.crew[1..3]`; REX is the sensor tech and **starts manning the sensors console** at (347,88), console at (347,52), manning radius 48).
- **Sensors today** (all in `index.html`):
  - `sensorsAlerts()` (~line 578): `return G.ship.power.alloc.sensors>0 && G.ship.systems.sensors.hp>0;` — power bar + undamaged system.
  - `updateHazards(dt, manned)` (~line 781): when a micrometeorite/flare timer fires and `sens` is true, it sets `hz.warn={type,room?,t:6}` and shows a 5s toast; when false, the hazard hits **immediately with no warning**.
  - `mannedMap()` (existing) already computes `m.sensors` (any alive crew within 48 of the sensors station) and `updateHazards` **already receives the `manned` dict** (added for the helm fix). The manning hook is free.
  - `drawStation(st, manned)` (~line 1406): sensors console draws a radar sweep (`G.t*2.2` rad/s, alpha 0.5) whenever powered; `manned` is the per-station boolean parameter.
  - `alertMsg(txt, kind, dur)` (~line 510): creates a toast div, appends to `#alerts` (bottom-left), auto-removes after `dur` seconds, caps at 3 visible. **Currently returns nothing.**
  - Crew chips already show `AT SENSORS` when manning (via `c.manning`) — no chip work needed.
- **Test method (read this before testing — the quirks are real):**
  - Use the Hermes `browser_exec` tool. Manual fallback: open `index.html` in any browser and paste the same snippets into DevTools console.
  - **Always start a browser_exec call with** `new_tab('file:///home/divide/Space_farer/index.html?v=N')` + `wait_for_load()` — bump `N` each time (file:// caching), and tabs are **closed after ~2 min idle**, so never assume a tab survives between calls.
  - **Tabs are hidden → `requestAnimationFrame` is frozen.** Never rely on real-time progression. Step the sim manually instead: `for(let i=0;i<N;i++) window.update(1/60)`.
  - Top-level functions (`update`, `updateHazards`, `syncHud`, `render`, `startGame`…) are on `window` and callable directly from `js()`.
  - Install the error collector first in every session: `js("window.__errs=[]; window.addEventListener('error',e=>window.__errs.push(e.message+' @'+e.lineno))")`.
  - Debug hooks live on `window.__SF`: `startGame`, `allocPower(sys,n)`, `G` (getter for live state), `crewPos()`, `breach(room)`, etc.
- **Verified baseline** (do this once before changing anything): the probes below must reproduce the *current* behavior (`mannedT:6`), proving the test rig works.

## Architecture / proposed approach

No new systems: extend the existing warning pipeline. A small pure helper `sensorScanWindow(manned)` returns `0 | 6 | 10` (unpowered / powered / powered+manned); both warning branches in `updateHazards` use it, stamp a `label` onto `hz.warn`, and keep the returned toast element as `hz.warnEl` so `syncHud` can rewrite its text with a live `T-Ns` countdown every frame. The radar sweep in `drawStation` reads its existing `manned` parameter to spin faster and brighter. Total surface: ~25 lines changed, one new 4-line function, zero new state beyond `warnEl`/`label`.

## Step-by-step tasks

> Work top-to-bottom. Tasks 0→2 are the RED→GREEN core; 3 is the countdown; 4 is the visual; 5 is discoverability; 6 is the final gate. Commit where indicated.

### Task 0 — Baseline probes (RED): prove the rig and capture current behavior

In a fresh `browser_exec` session (`new_tab … ?v=s1`, install error collector):

Run **Probe A** (warning durations):

```js
(() => {
  __SF.startGame();
  __SF.allocPower('sensors',1);
  const g=__SF.G;
  const M={helm:false,sensors:true,coolant:false,engineering:false,lifesupport:false};
  const U={helm:false,sensors:false,coolant:false,engineering:false,lifesupport:false};
  g.hazard.flareT=999;
  g.hazard.warn=null; g.hazard.breachT=0.001;
  window.updateHazards(0.002,M);
  const mannedT=g.hazard.warn?g.hazard.warn.t:null;
  g.hazard.warn=null; g.hazard.breachT=0.001;
  window.updateHazards(0.002,U);
  const unmannedT=g.hazard.warn?g.hazard.warn.t:null;
  return JSON.stringify({mannedT,unmannedT,pass:(mannedT===10&&unmannedT===6)});
})()
```

**Expected NOW (RED):** `{"mannedT":6,"unmannedT":6,"pass":false}` — both branches warn at 6s; the manned case must become 10.
**Expected AFTER implementation (GREEN):** `{"mannedT":10,"unmannedT":6,"pass":true}`.

Notes: sensors are *powered* in both calls, so both take the warn path (no breach spawns, hull untouched). `flareT=999` prevents flare interference. The probe leaves a `warn` pending — harmless; `__SF.startGame()` in the next probe resets it.

Run **Probe B** (render/error sanity, expected to pass even now):

```js
(() => { window.render(); window.syncHud(); return JSON.stringify({errs:window.__errs||[]}); })()
```

**Expected:** `{"errs":[]}`.

No commit for Task 0 (probes are re-run, not saved).

### Task 1 — `alertMsg` returns its element; `hazard` gains `warnEl`

File: `index.html`

1a. In `alertMsg` (~line 510), make it return the toast element. Replace:

```js
  setTimeout(()=>{ if(el.parentNode) el.parentNode.removeChild(el); }, dur*1000);
}
```

with:

```js
  setTimeout(()=>{ if(el.parentNode) el.parentNode.removeChild(el); }, dur*1000);
  return el;
}
```

1b. In `newGame()` (~line 455), replace:

```js
    hazard:{breachT:rnd(16,26), flareT:rnd(40,55), warn:null},
```

with:

```js
    hazard:{breachT:rnd(16,26), flareT:rnd(40,55), warn:null, warnEl:null},
```

**Verify:** re-run Probe A → still RED (`pass:false`, unchanged behavior). Re-run Probe B → `{"errs":[]}`.

### Task 2 — `sensorScanWindow()` + both warning branches use it

File: `index.html`

2a. Directly **after** the `sensorsAlerts()` function (~line 580), add:

```js
/* sensor scan window: powered = 6s warning; manned console = 10s active scan */
function sensorScanWindow(manned){
  if (!sensorsAlerts()) return 0;
  return (manned && manned.sensors) ? 10 : 6;
}
```

2b. In `updateHazards`, the micrometeorite branch — replace:

```js
      if (sens){
        hz.warn={type:'breach', room, t:6};
        alertMsg('MICROMETEORITE INBOUND — '+ROOMS[room].name,'info',5);
        sfx.warn();
      } else spawnBreach(room);
```

with:

```js
      if (sens){
        const wt=sensorScanWindow(manned);
        const label='MICROMETEORITE INBOUND — '+ROOMS[room].name;
        hz.warn={type:'breach', room, t:wt, label};
        hz.warnEl=alertMsg(label+'  T-'+wt+'s','info',wt+1);
        sfx.warn();
      } else spawnBreach(room);
```

2c. The solar-flare branch — replace:

```js
    if (sens){
      hz.warn={type:'flare', t:6};
      alertMsg('SOLAR FLARE IMMINENT — REACTOR HEAT SPIKE','info',5);
      sfx.warn();
    } else {
```

with:

```js
    if (sens){
      const wt=sensorScanWindow(manned);
      const label='SOLAR FLARE IMMINENT — REACTOR HEAT SPIKE';
      hz.warn={type:'flare', t:wt, label};
      hz.warnEl=alertMsg(label+'  T-'+wt+'s','info',wt+1);
      sfx.warn();
    } else {
```

(Toast `dur` becomes `wt+1` so the countdown toast outlives the warning itself.)

**Verify:** re-run Probe A in a fresh session → **GREEN**: `{"mannedT":10,"unmannedT":6,"pass":true}`. Probe B → `{"errs":[]}`.

### Task 3 — Live `T-Ns` countdown in `syncHud`

File: `index.html`

In `syncHud`, find the route-bonus block (~line 2070, added by the helm fix):

```js
  /* route bonus: helm manned + undamaged */
  const helmActive = sh.systems.helm.hp>0 && G.crew.some(c=>c.alive && dist(c.x,c.y,115,52)<48);
  el.routeBonus.classList.toggle('active', helmActive);
```

Append immediately after it:

```js
  /* live hazard-warning countdown */
  if (G.hazard.warn && G.hazard.warnEl && G.hazard.warnEl.parentNode){
    G.hazard.warnEl.textContent=G.hazard.warn.label+'  T-'+Math.max(0,Math.ceil(G.hazard.warn.t))+'s';
  }
```

(The `parentNode` guard covers the case where the toast was removed by the 3-alert cap.)

**Verify — Probe C** (fresh session; expects GREEN):

```js
(() => {
  __SF.startGame();
  __SF.allocPower('sensors',1);
  const g=__SF.G;
  g.hazard.flareT=999; g.hazard.warn=null; g.hazard.breachT=0.001;
  window.updateHazards(0.002,{helm:false,sensors:true,coolant:false,engineering:false,lifesupport:false});
  window.syncHud();
  const txt1=[...document.querySelectorAll('.alert')].map(a=>a.textContent).join(' | ');
  for(let i=0;i<180;i++) window.update(1/60);
  window.syncHud();
  const txt2=[...document.querySelectorAll('.alert')].map(a=>a.textContent).join(' | ');
  return JSON.stringify({txt1,txt2,pass:/T-10s/.test(txt1)&&/T-7s/.test(txt2)});
})()
```

**Expected (GREEN):** `txt1` contains `MICROMETEORITE INBOUND — <ROOM>  T-10s`; after 3 stepped sim-seconds `txt2` contains `T-7s`; `pass:true`.
**Expected before Task 3 (RED):** no `T-` text at all → `pass:false`.

**Commit 1** (Tasks 1–3, core mechanic):

```bash
cd /home/divide/Space_farer && git add index.html && git commit -m "Sensors: manning the console extends hazard warning 6s -> 10s active scan

- sensorScanWindow(): 0 unpowered / 6 powered / 10 manned
- warn toast carries label + live T-Ns countdown (syncHud rewrite)
- alertMsg returns its element; hazard.warnEl tracks it" && git push
```

### Task 4 — Radar sweep reacts to manning

File: `index.html`, in `drawStation` (~line 1406). Replace:

```js
    const ang=(G.t*2.2)%(Math.PI*2);
    ctx.globalAlpha=0.5;
```

with:

```js
    const ang=(G.t*(manned?4.5:2.2))%(Math.PI*2);
    ctx.globalAlpha=manned?0.85:0.5;
```

(`manned` here is `drawStation`'s existing per-station boolean — no new plumbing. The existing manned ring + `AT SENSORS` crew chip complete the feedback loop.)

**Verify:**

```js
(() => { window.render(); window.syncHud(); return JSON.stringify({errs:window.__errs||[]}); })()
```

**Expected:** `{"errs":[]}`. (Radar speed/alpha is visual — eyeball it in the preview pane: park the captain at the sensors console and watch the sweep speed up and brighten.)

**Commit 2:**

```bash
cd /home/divide/Space_farer && git add index.html && git commit -m "Sensors: radar sweep spins faster and brighter while manned" && git push
```

### Task 5 — Power-panel tooltips (discoverability)

File: `index.html`, the `#powerPanel` rows (~line 175). Add a `title` attribute to each `.prow` div (attributes only — no class/structure changes):

```html
      <div class="prow" data-sys="engines" title="Travel speed — each bar also adds reactor heat"><span class="pname" style="color:#54e0ff">ENGINES</span>
```

```html
      <div class="prow" data-sys="chillers" title="Cools the cargo crates — zero bars and the med begins to warm"><span class="pname" style="color:#7db4ff">CHILLERS</span>
```

```html
      <div class="prow" data-sys="lifesup" title="Restores O2 in every room — countering breaches and fires"><span class="pname" style="color:#7dff8a">LIFE SUP</span>
```

```html
      <div class="prow" data-sys="sensors" title="1 bar: early hazard warning — man the console for a 10s active scan"><span class="pname" style="color:#c77dff">SENSORS</span>
```

**Verify:** `js("[...document.querySelectorAll('.prow')].map(r=>r.title)")` → four non-empty strings, sensors one mentions "10s active scan". Probe B → `{"errs":[]}`.

**Commit 3:**

```bash
cd /home/divide/Space_farer && git add index.html && git commit -m "Sensors: power-panel tooltips explaining each bar (manned scan included)" && git push
```

### Task 6 — Final gate

1. Fresh session, `?v=final`: install error collector → `__SF.startGame()` → step 600 frames (`for(let i=0;i<600;i++) window.update(1/60)`) → `window.__errs` must be `[]`.
2. Re-run Probe A and Probe C → both `pass:true`.
3. Open the preview pane (`desktop_preview` → `/home/divide/Space_farer/index.html`) and play ~60s: confirm the `T-Ns` countdown ticks down on a warning and the radar visibly changes when someone mans the console.
4. Confirm `git log --oneline -3` shows the three new commits and `git status` is clean.

## Tests / validation summary

| Check | Command (js() in browser_exec) | RED (before) | GREEN (after) |
|---|---|---|---|
| Warning durations | Probe A | `{"mannedT":6,"unmannedT":6,"pass":false}` | `{"mannedT":10,"unmannedT":6,"pass":true}` |
| Countdown live | Probe C | no `T-` text, `pass:false` | `T-10s` → `T-7s`, `pass:true` |
| No runtime errors | Probe B / Task 6 soak | `{"errs":[]}` | `{"errs":[]}` |
| Tooltips | Task 5 check | — | 4 titles, sensors mentions 10s |
| Radar | visual in preview | — | faster/brighter when manned |

TDD note: Probe A is written and run **before** Task 2 (it fails), then re-run after (it passes) — the red/green cycle for this feature. Probes are ephemeral (run in the browser, not committed); the committed artifact is the game change plus its verification log in commit messages.

## Risks, tradeoffs, and open questions

1. **Scope — life support is the sibling dead spot.** The original proposal also covered manning the LIFE SUP console (+50% O₂ restore). This plan deliberately covers **sensors only** (what was asked). If wanted later, it's the same pattern: in `updateO2`, multiply `rate` by `(manned.lifesupport?1.5:1)` — `manned` is already passed… note `updateO2(dt)` does **not** currently receive `manned`; you'd add the parameter like `updateHazards` did.
2. **Is 10s the right number?** It lives in exactly one place (`sensorScanWindow`) — retuning is a one-character change. 6→10 is +67% reaction time; bigger numbers make sensors mandatory and flatten the power tension.
3. **Damaged sensors still give the full window.** Decision: manning a *damaged* (hp>0, ≤50%) sensors system still yields 10s — the power requirement in `sensorsAlerts()` is the only gate. Alternative: halve the window when damaged (mirrors coolant's 4→2 penalty). Chose simplicity (YAGNI); flag if playtests say otherwise.
4. **Toast staleness.** If the 3-alert cap evicts the countdown toast, `hz.warnEl.parentNode` is null and the guard skips the rewrite — the warning still resolves on schedule, only the countdown text freezes. Acceptable; a dedicated warning element would be over-engineering for a vertical slice.
5. **Countdown only ticks while `syncHud` runs** (every rAF frame). On a hidden/backgrounded tab rAF is frozen — the countdown visually pauses while the sim also pauses in practice (same rAF). No divergence in real play.
6. **Unmanned-but-powered behavior is untouched** (6s, now with a countdown too) — the countdown is an improvement for everyone; manning simply buys more of it. This keeps the change additive and low-risk.

---

## Execution notes (completed 2026-12-20, commit `4cf90d1`)

Executed as written, plus three review tweaks folded in before implementation:

1. **Sticky warning toast (review edge case — real bug caught):** `alertMsg` now supports `dur<=0` (skips the real-world `setTimeout`); the hazard toast is created sticky and `syncHud` removes/nulls `G.hazard.warnEl` the moment `G.hazard.warn` resolves. Fixes: stale `T-0s` toast lingering ~8.5s at 4× speed, and the toast vanishing while paused/in a minigame before the hazard actually hits.
2. **`[ACTIVE SCAN]` tag** appended to the label when `wt===10`, so the manning bonus is unmistakable on the toast itself (not just the radar).
3. **Typo fix** in the chillers tooltip ("the meds begin to warm"), and **Probe A now asserts `powerFree()>0`** before allocating, per the review's assumption check.

**Verification (all GREEN, zero errors):**
- Probe A: `{mannedT:10, mannedLabel:"…MEDBAY [ACTIVE SCAN]", unmannedT:6, unmannedLabel:"…ENGINEERING"}` (no tag)
- Probe C: toast text `T-10s` → `T-7s` after 3 stepped sim-seconds
- Probe D (new, sticky-toast): after the warn resolves, `warn===null`, `warnEl===null`, no `T-` text left in `#alerts`
- Tooltips: all four present; sensors mentions "10s active scan"

**Deviation from plan:** single commit instead of the planned 3-way split — the changes were verified together as one cohesive ~30-line feature, and staging partial hunks of a single HTML file non-interactively is error-prone for no real benefit.
