# Plan: Captain click-to-move — "I can't control myself by clicking the mouse"

## Goal

Make the Captain (the player character, `G.crew[0]`) walk wherever you click on the floor (and to stations you click), using the same locked-door-aware pathfinding the AI crew already use — while keeping WASD as the primary, always-available control and leaving AI crew ordering exactly as it is.

## Current context / assumptions

- **Repo**: `/home/divide/Space_farer` (git, remote `github.com/DivideZAR/space-farer`, branch `main`, HEAD `8bdab27`). Single self-contained game file: **`index.html`** (~2,261 lines, vanilla JS + canvas, no build step, no dependencies). Change only this file.
- **The report is a missing feature, not a regression.** The Captain moves *only* via WASD. Confirmed by reading the code:
  - `updatePlayer(dt)` (lines 945–993) is pure WASD velocity movement + hold-E work. There is **no path-following** for the Captain anywhere.
  - `selectCrew(i)` (line 1746) early-returns for the player (`if (... || c.player) return`), so the Captain can never be "selected".
  - `orderToGoto` / `orderToStation` (lines 625 / 614) early-return for the player.
  - The mousedown handler (lines 1778–1810): clicking the Captain's body is a **no-op** (`if (!c.player) selectCrew(...)`), and clicking the floor only issues an order when `G.selected>=0` (an AI is selected). With nothing selected, a floor click does nothing.
- **History that matters:** the V2 spec had a deliberate fix — "clicking the Captain (idx 0) should not attempt to issue AI orders." That's why the Captain is excluded from selection/orders today. This plan does **not** regress that: the Captain will still never be routed through the AI `orderToStation`/`orderToGoto` (those keep their `c.player` guards). Instead the Captain gets a dedicated player-controlled move (`orderCaptainTo`), which is a different thing from an "AI order."
- **Reusable pieces that already exist:**
  - `pathTo(fx,fy,tx,ty)` (line 596) — returns a waypoint list through door centers, or `null` if a door on the route is locked. Already used by AI; we reuse it for the Captain.
  - AI path-following logic (lines 710–731 in `updateCrewAI`) — waypoint advance at `d<7`, stuck-nudge at `stuckT>1.2`. We mirror it for the Captain.
  - `syncChips()` — refreshes the crew bar; called after selection changes.
  - Debug hooks on `window.__SF` (line 2243): `G`, `proj`, `startGame`, `selectCrew`, etc. We'll add `orderCaptainTo` to it for testing.
- **Test method (read before testing — the quirks are real):**
  - Use the Hermes `browser_exec` tool. Manual fallback: open `index.html` in a browser and paste the same snippets into DevTools console.
  - **Always start each `browser_exec` call with** `new_tab('file:///home/divide/Space_farer/index.html?v=N')` + `wait_for_load()` — bump `N` every time (file:// caching), and tabs are **closed after ~2 min idle**, so never assume a tab survives between calls.
  - **Hidden tabs freeze `requestAnimationFrame`.** Never rely on real-time progression; step the sim manually with `for(let i=0;i<N;i++) window.update(1/60)`.
  - Top-level `function` declarations (`update`, `startGame`, `syncChips`, …) and `const`s (`keys`, `dist`, `proj`, …) are reachable from evaluated code.
  - Install the error collector first in every session: `js("window.__errs=[]; window.addEventListener('error',e=>window.__errs.push(e.message+' @'+e.lineno))")`.
  - To click a world point, compute `const p=__SF.proj(wx,wy,z)` and dispatch a `mousedown` at `clientX=p.x, clientY=p.y` on `#c` (proj output is in CSS-pixel space, which matches `e.clientX/Y`).

## Architecture / proposed approach

Add one small function `orderCaptainTo(x,y)` that pathfinds and sets the Captain's `c.path`/`c.pathI`/`c.state='move'`, and make `updatePlayer` follow that path when no WASD key is held (WASD and hold-E both cancel it, so direct control always wins). Rewire the mousedown handler so a floor/station click with **no AI selected** sends the Captain, and clicking the Captain (body or chip) **deselects** any selected AI (returns control to you). No changes to AI crew behavior, the `c.player` guards, selection rings, or dispatch.

**Design decision (flagged in Open Questions):** click-to-move is the *default* floor-click behavior — with nothing selected, clicking the floor moves the Captain. This is the classic, zero-friction click-to-move model and matches "just clicking the mouse to move." The alternative (require selecting the Captain first) adds a step the user already found confusing, so we don't do it.

## Step-by-step tasks

> Work top-to-bottom. Task 0 writes and runs the failing tests (RED). Tasks 1–6 implement. Task 7 re-runs the tests (GREEN), soaks, commits, pushes. Each code task gives the exact anchor and the exact replacement.

### Task 0 — Write the RED probes and confirm they fail

Run each probe below in a fresh `browser_exec` session (install the error collector first). **All four must FAIL now** (that proves the feature is genuinely absent and the rig works). Do not commit yet.

**Probe A — floor click moves the Captain** (expect FAIL: `hasPath:false, moved:0`):
```js
(() => {
  __SF.startGame();
  const g=__SF.G, cap=g.crew[0];
  const sx=cap.x, sy=cap.y;
  const p=__SF.proj(350,210);                       // corridor centre, walkable
  document.getElementById('c').dispatchEvent(new MouseEvent('mousedown',{clientX:p.x,clientY:p.y,button:0,bubbles:true}));
  const hasPath=!!cap.path;
  for(let i=0;i<180;i++) window.update(1/60);        // 3 sim-seconds
  const moved=Math.round(Math.hypot(cap.x-sx,cap.y-sy));
  const arrived=Math.hypot(cap.x-350,cap.y-210)<12;
  return JSON.stringify({hasPath,moved,arrived,pass:(hasPath&&moved>30&&arrived)});
})()
```

**Probe B — WASD cancels click-to-move** (expect FAIL: `hasPath:false`):
```js
(() => {
  __SF.startGame();
  const g=__SF.G, cap=g.crew[0];
  const p=__SF.proj(350,210);
  document.getElementById('c').dispatchEvent(new MouseEvent('mousedown',{clientX:p.x,clientY:p.y,button:0,bubbles:true}));
  const hasPath=!!cap.path;
  keys['d']=true;
  for(let i=0;i<10;i++) window.update(1/60);
  keys['d']=false;
  const pathCleared=!cap.path;
  return JSON.stringify({hasPath,pathCleared,pass:(hasPath&&pathCleared)});
})()
```

**Probe C — clicking the Captain deselects AI** (expect FAIL: `selAfterCaptain:1`):
```js
(() => {
  __SF.startGame();
  const g=__SF.G;
  __SF.selectCrew(1);
  const selAfterNova=g.selected;
  const cap=g.crew[0];
  const p=__SF.proj(cap.x,cap.y,14);
  document.getElementById('c').dispatchEvent(new MouseEvent('mousedown',{clientX:p.x,clientY:p.y,button:0,bubbles:true}));
  const selAfterCaptain=g.selected;
  return JSON.stringify({selAfterNova,selAfterCaptain,pass:(selAfterNova===1&&selAfterCaptain===-1)});
})()
```

**Probe D — clicking a station sends the Captain** (expect FAIL: `hasPath:false`):
```js
(() => {
  __SF.startGame();
  const g=__SF.G, cap=g.crew[0];
  const p=__SF.proj(582,52,12);                      // coolant station
  document.getElementById('c').dispatchEvent(new MouseEvent('mousedown',{clientX:p.x,clientY:p.y,button:0,bubbles:true}));
  const hasPath=!!cap.path;
  for(let i=0;i<400;i++) window.update(1/60);        // 6 sim-seconds (long cross-ship route)
  const nearCoolant=Math.hypot(cap.x-582,cap.y-88)<30; // standing spot (582,88)
  return JSON.stringify({hasPath,nearCoolant,pass:(hasPath&&nearCoolant)});
})()
```

### Task 1 — Add the `orderCaptainTo` helper

File: `index.html`. Anchor on the **end of `orderToGoto`** (unique because of the `{type:'goto', x, y}` line), around line 630:

```js
  c.order={type:'goto', x, y};
  c.autoTask=null;
  c.path=pts; c.pathI=0; c.state='move'; c.stuckT=0; c.workT=0;
  sfx.ui();
}
```

Replace with (appends the new function right after `orderToGoto`):

```js
  c.order={type:'goto', x, y};
  c.autoTask=null;
  c.path=pts; c.pathI=0; c.state='move'; c.stuckT=0; c.workT=0;
  sfx.ui();
}
/* Click-to-move for the Captain (the player character). The Captain is excluded
   from updateCrewAI, so the path is followed inside updatePlayer; this only sets it.
   Distinct from an AI "order": orderToStation/orderToGoto keep their c.player guards. */
function orderCaptainTo(x,y){
  const c=G.crew[0];
  if (!c || !c.alive) return;
  const pts=pathTo(c.x,c.y,x,y);
  if (!pts){ alertMsg('DOOR LOCKED — ROUTE BLOCKED','bad',2); floatTxt(c.x,c.y,'SEALED','#ff5d73'); return; }
  c.order={type:'goto',x,y};
  c.path=pts; c.pathI=0; c.state='move'; c.stuckT=0;
  sfx.ui();
}
```

**Verify:** Probe A still FAILS (nothing follows the path yet). Probe B/C/D unchanged.

### Task 2 — Make `updatePlayer` follow the path (and cancel it on WASD / E)

File: `index.html`, in `updatePlayer` (~line 950). Anchor on:

```js
  if (dx||dy){
    const m=Math.hypot(dx,dy), spd=155;
    const nx=c.x+dx/m*spd*dt, ny=c.y+dy/m*spd*dt;
    if (walkable(nx,c.y,11)) c.x=nx;
    if (walkable(c.x,ny,11)) c.y=ny;
    c.order=null; c.state='station';
  }
```

Replace with:

```js
  if (dx||dy){
    /* WASD cancels any click-to-move and takes direct control */
    c.path=null; c.order=null; c.state='station';
    const m=Math.hypot(dx,dy), spd=155;
    const nx=c.x+dx/m*spd*dt, ny=c.y+dy/m*spd*dt;
    if (walkable(nx,c.y,11)) c.x=nx;
    if (walkable(c.x,ny,11)) c.y=ny;
  } else if (c.path){
    /* follow the click-to-move path (same waypoint logic as the crew AI) */
    if (c.pathI>=c.path.length){
      c.path=null; c.order=null; c.state='station';
    } else {
      const wp=c.path[c.pathI];
      const d=dist(c.x,c.y,wp.x,wp.y);
      const px=c.x, py=c.y;
      if (d<7){ c.pathI++; }
      else {
        const spd=155;
        c.x+=(wp.x-c.x)/d*spd*dt;
        c.y+=(wp.y-c.y)/d*spd*dt;
        c.stuckT=(dist(px,py,c.x,c.y)<spd*dt*0.3)?c.stuckT+dt:0;
        if (c.stuckT>1.2){ c.pathI++; c.stuckT=0; }   /* nudge past obstacle */
      }
      c.state='move';
    }
  }
```

Then, in the **hold-E block** right below (~line 962), anchor on:

```js
  /* hold-E: weld breach > extinguish fire > repair system */
  if (keys['e']){
    let bestB=null,bd=46,bestF=null,fd=46;
```

Replace with (stop walking the moment you hold E, so you don't wander off mid-weld):

```js
  /* hold-E: weld breach > extinguish fire > repair system */
  if (keys['e']){
    c.path=null;   /* holding E = stand and work; cancels click-to-move */
    let bestB=null,bd=46,bestF=null,fd=46;
```

**Verify:** Probe A should now PASS (`hasPath:true, moved>30, arrived:true`). Probe B should now PASS (`hasPath:true, pathCleared:true`). Probes C/D still FAIL (mousedown not rewired yet).

### Task 3 — Rewire the mousedown handler

File: `index.html` (~line 1783). Anchor on the whole block from the crew comment through the floor branch:

```js
  /* crew? (clicking the Captain does nothing — no AI orders for you) */
  for (const c of G.crew){
    if (!c.alive) continue;
    const p=proj(c.x,c.y,14);
    if (dist(mx,my,p.x,p.y)<24){
      if (!c.player) selectCrew(c.idx);
      return;
    }
  }
  /* door? -> toggle lock */
  for (const d of DOOR_ENTITIES){
    const p=proj(d.x,d.wallY,WALL_H*0.5);
    if (dist(mx,my,p.x,p.y)<30){ toggleDoorLock(d); return; }
  }
  /* station? -> order selected crew */
  for (const st of STATIONS){
    const p=proj(st.x,st.y,12);
    if (dist(mx,my,p.x,p.y)<30){
      if (G.selected>=0) orderToStation(G.selected, st);
      return;
    }
  }
  /* floor -> move order */
  const w = screenToWorld(mx,my);
  if (walkable(w.x,w.y,12) && G.selected>=0){
    orderToGoto(G.selected, w.x, w.y);
  }
```

Replace with:

```js
  /* crew? — click an AI to select them; click the Captain to return control to yourself */
  for (const c of G.crew){
    if (!c.alive) continue;
    const p=proj(c.x,c.y,14);
    if (dist(mx,my,p.x,p.y)<24){
      if (c.player){ if (G.selected!==-1){ G.selected=-1; syncChips(); } }
      else selectCrew(c.idx);
      return;
    }
  }
  /* door? -> toggle lock */
  for (const d of DOOR_ENTITIES){
    const p=proj(d.x,d.wallY,WALL_H*0.5);
    if (dist(mx,my,p.x,p.y)<30){ toggleDoorLock(d); return; }
  }
  /* station? -> order selected crew, or send the Captain if none is selected */
  for (const st of STATIONS){
    const p=proj(st.x,st.y,12);
    if (dist(mx,my,p.x,p.y)<30){
      if (G.selected>=0) orderToStation(G.selected, st);
      else orderCaptainTo(st.x, st.y + (st.y<200 ? 36 : -36));   /* same standing offset orderToStation uses */
      return;
    }
  }
  /* floor -> move the selected crew, or the Captain if none is selected */
  const w = screenToWorld(mx,my);
  if (walkable(w.x,w.y,12)){
    if (G.selected>=0) orderToGoto(G.selected, w.x, w.y);
    else orderCaptainTo(w.x, w.y);
  }
```

**Verify:** Probe C should now PASS (`selAfterCaptain:-1`). Probe D should now PASS (`hasPath:true, nearCoolant:true`).

### Task 4 — Captain chip returns control

File: `index.html`, in `buildChips` (~line 1987). Anchor on:

```js
    if (!c.player) el.addEventListener('click',()=>selectCrew(c.idx));
```

Replace with:

```js
    if (c.player) el.addEventListener('click',()=>{ if (G.selected!==-1){ G.selected=-1; syncChips(); } });
    else el.addEventListener('click',()=>selectCrew(c.idx));
```

**Verify:** manual — click the "YOU" chip while an AI is selected; the AI selection clears. (No probe needed; same code path as Probe C's captain-click.)

### Task 5 — Update the intro controls text

File: `index.html` (~line 240). Anchor on:

```html
    <b>WASD / ARROWS</b> — move &nbsp;·&nbsp; <b>E</b> (hold) — weld · extinguish · repair<br>
    <b>CLICK</b> crew (or <b>1 2 3</b>) — select &nbsp;·&nbsp; <b>CLICK</b> station/floor — order &nbsp;·&nbsp; <b>CLICK DOOR</b> — lock/unlock<br>
```

Replace with:

```html
    <b>WASD / ARROWS</b> or <b>CLICK FLOOR</b> — move the Captain &nbsp;·&nbsp; <b>E</b> (hold) — weld · extinguish · repair<br>
    <b>CLICK</b> crew (or <b>1 2 3</b>) — select &nbsp;·&nbsp; <b>CLICK</b> floor/station — order them &nbsp;·&nbsp; <b>CLICK DOOR</b> — lock/unlock<br>
```

### Task 6 — Expose `orderCaptainTo` for testing

File: `index.html`, in the `window.__SF` object (~line 2246). Anchor on:

```js
  startGame,selectCrew,orderToStation,orderToGoto,
```

Replace with:

```js
  startGame,selectCrew,orderToStation,orderToGoto,orderCaptainTo,
```

### Task 7 — GREEN gate, soak, commit, push

1. Re-run Probes A–D in a fresh session → **all four `pass:true`.**
2. Soak for runtime errors:
```js
(() => { __SF.startGame(); for(let i=0;i<600;i++) window.update(1/60); return JSON.stringify({errs:window.__errs||[]}); })()
```
   Expect `{"errs":[]}`.
3. Manual sanity in the preview pane (`desktop_preview` → `/home/divide/Space_farer/index.html`): click the floor → Captain walks; click a crew member → selection ring; click the Captain → ring clears; click the helm → Captain walks over and the helm chip shows `AT HELM`; WASD still moves instantly and overrides a click-walk.
4. Commit + push:
```bash
cd /home/divide/Space_farer && git add index.html && git commit -m "Captain click-to-move

Clicking the floor (or a station) with no AI selected now walks the Captain
there via the existing locked-door-aware pathfinding; WASD and hold-E cancel
it, so direct control always wins. Clicking the Captain (body or chip)
deselects any selected AI to return control to you. AI crew ordering, the
c.player guards on orderToStation/orderToGoto, and EMERGENCY dispatch are
unchanged — the Captain still never takes AI orders.

Adds orderCaptainTo() + path-following in updatePlayer. RED->GREEN probes:
floor click moves, WASD cancels, captain-click deselects, station click sends." && git push
```

## Tests / validation summary

| Probe | What it proves | RED (before) | GREEN (after) |
|---|---|---|---|
| A — floor click | Captain pathfinds to clicked tile | `hasPath:false, moved:0` | `hasPath:true, moved>30, arrived:true` |
| B — WASD cancel | Direct control overrides click-walk | `hasPath:false` | `hasPath:true, pathCleared:true` |
| C — captain click | Clicking self returns control (deselects AI) | `selAfterCaptain:1` | `selAfterCaptain:-1` |
| D — station click | Clicking a station sends the Captain | `hasPath:false` | `hasPath:true, nearCoolant:true` |
| Soak | No runtime errors over 10 sim-seconds | — | `{"errs":[]}` |

TDD note: Probes are written and run **before** the implementation (Task 0, all RED), then re-run after (Task 7, all GREEN). They're ephemeral browser checks, not committed files; the committed artifact is the game change.

## Risks, tradeoffs, and open questions

1. **Design decision — default click-to-move.** With nothing selected, a floor click moves the Captain. This is the classic, zero-friction model and matches the request, but it means a stray floor click will start walking the Captain. Mitigations: the click must land on a `walkable` tile; WASD/E instantly override. **If you'd rather require an explicit "select yourself" step (or a modifier key) before floor clicks move the Captain, say so and I'll switch the model** — it's a small change to Task 3.
2. **Station clicks now send the Captain** when no AI is selected. This is a behavior change (previously a no-op) and makes the interaction consistent ("click where you want to go / what you want to do"). The standing offset (`st.y<200 ? 36 : -36`) is copied from `orderToStation` so the Captain lands in the same manning spot the AI use. Flagged in case you'd prefer station clicks stay AI-only.
3. **No selection ring on the Captain.** The Captain is the default mover and is never `G.selected`, so no ring draws on them (avoids implying they're "another unit"). If you want a subtle persistent indicator that the Captain is click-movable, that's a small `drawCrew` addition — left out as YAGNI.
4. **Path-following has no per-step collision** (same as AI). This is safe because `pathTo` routes through door centers and room interiors; straight lines between waypoints stay walkable. The `stuckT` nudge handles the rare pinch. WASD movement keeps its collision checks.
5. **Click-walk during pause** sets the path but doesn't move until unpause (update is gated on `phase==='play'`) — consistent with how AI orders already queue during pause.
6. **Hold-E cancels the walk** even if there's nothing to work on nearby (you stop standing still). Predictable ("E = stop and work"); if you'd rather E only pause the walk when a weld/fire/repair target is actually in range, that's a slightly larger change to Task 2.
7. **Not covered (deliberately):** click-to-move for the Captain does not auto-route around a *newly locked* door mid-walk — if you lock a door the Captain is walking through, the existing `pathTo` was already computed, so they'll continue to the pre-lock route's end. Same limitation the AI have. Out of scope for this fix.

---

## Execution notes (completed 2026-12-21, commit `3d48f8f`)

Executed as written, plus **three review additions** and **one bug discovered during testing**:

**Review additions (all shipped):**
1. `c.bob += dt*6` in the `else if (c.path)` branch of `updatePlayer` — Captain bobs while click-walking instead of sliding stiffly.
2. `sfx.ui()` fires when a self-click (body or YOU chip) *actually* clears an AI selection (guarded by `G.selected!==-1`, so no sound when already on captain control).
3. Faint pulsing destination ring (`#54e0ff`, alpha `0.22+0.14·sin(5t)`, `16×8·ISO.s` ellipse) drawn in `buildDrawList` at `c.order`'s target while `c.path` is active — depth-sorted at `tx+ty-3` so it sits under crew at the destination.

**Bug found during testing — `screenToWorld` inverse was wrong (pre-existing since V2):**
`proj` compresses the `(x+y)` axis by `0.5`, but `screenToWorld` never un-compressed it, so `screenToWorld(proj(x,y))` returned a point squashed toward the bridge (`proj(350,210)` → `(210,70)`). This silently mis-targeted **every floor click** (crew floor-orders walked to the wrong place). Fixed by doubling `b`: `const b=((sy-ISO.oy)/ISO.s)*2`. Verified: round-trip exact for 7 points; floor-click probe now arrives at the clicked tile. Only the floor branch uses `screenToWorld` (crew/door/station hit-tests use `proj`, which was always correct), so the fix is strictly an improvement.

**Test-rig note:** the first GREEN run's floor-click probes failed because the chosen test point `proj(350,210)` landed **22px from the sensors/medbay door hit-circles** (radius 30px) at the small headless viewport (`ISO.s≈0.40`), so the *door* branch consumed the click. Not a game bug — the probes were re-run at an auto-discovered clean corridor point (max clearance from crew/doors/stations) and pass. Lesson: pick click-test points with clearance, or force a larger viewport.

**Final verification (all GREEN, zero errors):** round-trip 7/7 exact · floor-click moves+arrives (door untouched) · WASD cancels · self-click deselects · station-click sends Captain · locked door blocks with alert · ring active + bob increments · 10s soak clean.
