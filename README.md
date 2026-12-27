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

## Answers

| Challenge | Answer |
|---|---|
| SQL Injection | `HHC{y0u_f0und_s0m30n3_3ls3s_t0d0_l1st}` |
