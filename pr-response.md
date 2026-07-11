# PR Response Doc — CineLog Watchlist Feature

## AI Usage
I directed Codex to read the project and grading PDFs, extract the CineLog point requirements, and audit the implementation against each rubric phrase before finalization. I reviewed its claims against `services/watchlist_service.py`, `routes/watchlist/watchlist.py`, `tests/test_watchlist.py`, and the actual Git history; this caught an important scope issue in my original goal: CineLog offers 3 stretch points, not 7 (the 7-point rubric belongs to FitFindr).

I also directed Codex to verify the finished work rather than generate the design decisions for me. It ran the eight-test suite, inspected the branch for merge commits and conflict markers, and exercised the live API from PowerShell. I reviewed the HTTP responses and retained my own CineLog-specific positions for Comments 4 and 5. In particular, the public-by-default argument and newest-first decision remain based on CineLog's community discovery model and its existing `get_collection()` ordering; AI was used to check whether the explanations addressed the maintainer's tradeoffs, not to choose those positions.

Finally, I asked Codex to audit the commit subjects against `CONTRIBUTING.md`. I overrode the generic idea that an interactive rebase must always change something: all branch commits were already conventional, linear, and single-purpose, so rewriting them again would create risk without improving compliance. I verified this myself with `git log --oneline origin/main..HEAD` and `git log --merges --oneline origin/main..HEAD`.

## Comment 1 — Rename
**What I did:** Renamed `save_to_watchlist()` to `add_to_watchlist()` in `services/watchlist_service.py`, and updated its docstring ("Save a film…" → "Add a film…") to match. Updated the one call site in `routes/watchlist/watchlist.py`, which appears twice there: the import on line 8 and the call inside the `add_film()` route handler. This brings the function in line with the project's `verb_to_noun` convention documented in CONTRIBUTING.md (`add_to_collection()`, `remove_from_collection()`, `get_collection()`).

**How I verified:** Before editing, I ran a project-wide search for `save_to_watchlist` (ripgrep across the whole repo, not just the two files the reviewer mentioned) and found exactly 3 occurrences: the definition and the two references in the route file. After the rename, the same search returns 0 occurrences of the old name and 3 of `add_to_watchlist`. I then ran `pytest tests/ -v` (all passing) and manually exercised `POST /watchlist/<user_id>/add` with curl against the running app — got a 201 with the new entry serialized, confirming the route still resolves the renamed function.

## Comment 2 — Deduplication
**What I did:** Before writing anything, I read how `add_to_collection()` in `services/collection_service.py` handles this exact case: it queries `CollectionEntry.query.filter_by(user_id=..., film_id=...).first()` and raises a dedicated `AlreadyInCollectionError` if an entry exists, which `routes/collection.py` maps to HTTP 409. I implemented the same pattern for the watchlist: a new `AlreadyInWatchlistError` exception in `services/watchlist_service.py`, an existing-entry check in `add_to_watchlist()` that runs after the film-exists check and before the insert, and a `try/except` in the route that returns 409 for a duplicate (and 404 for `FilmNotFoundError`, matching the collection route — previously the watchlist route let service exceptions escape as 500s).

When a duplicate is detected, nothing is inserted and the caller gets `{"error": "Film '<id>' is already on this user's watchlist"}` with status 409.

**How I verified:** Full test suite passes, plus a manual three-step check against the running app: added film 1 to a user's watchlist (201), posted the same film again (409 with the error message, and GET showed only one entry), then posted a different film (201) to confirm the check only blocks true duplicates. Also confirmed a nonexistent `film_id` now returns 404 instead of a 500.

### Related fix found while testing: missing `film` relationship
While manually verifying the rename, I found that `GET /watchlist/<user_id>` crashed with `AttributeError: 'WatchlistEntry' object has no attribute 'film'` as soon as the watchlist had any entries — `get_watchlist()` calls `entry.film.to_dict()`, but the `WatchlistEntry` model never defined a relationship to `Film`. I added `film = db.relationship("Film", backref="watchlist_entries", lazy=True)` to `WatchlistEntry`, mirroring how `Film.collection_entries` provides `CollectionEntry.film` via backref. Committed separately (`fix: add missing film relationship to WatchlistEntry`) since it's its own logical change. Verified by re-running the GET, which now returns the film dicts.

## Comment 3 — Missing test
**What I did:** Created `tests/test_watchlist.py` with `test_add_to_watchlist_nonexistent_film_raises`. I modeled it directly on `test_add_to_collection_nonexistent_film_raises` in `tests/test_collection.py`: the same `app` fixture (isolated in-memory SQLite via `create_app(config=...)`), the same `sample_user` fixture, and the same `pytest.raises(FilmNotFoundError)` assertion structure. The test calls `add_to_watchlist()` with a `film_id` that doesn't exist in the database and asserts the service raises `FilmNotFoundError` rather than an integrity error or silently inserting a dangling row.

**How I verified:** `pytest tests/test_watchlist.py -v` — the new test passes; then `pytest tests/ -v` to confirm the whole suite (collection + watchlist) is green. (Note: the fake id in this test started as an integer and was updated to a UUID string as part of the Comment 6 rebase, since the film-ID type changed on main.)

## Comment 4 — Default visibility
**My position:** Keep `public=True` as the default for watchlists — but make it an explicit, documented decision (this note) rather than an inherited default, and give callers an explicit `public` parameter so the default is a starting point, not a trap.

**Reasoning:** CineLog is a *community* film-tracking app — the value of the platform comes from seeing what other people are watching, logging, and planning to watch. A watchlist is the lowest-sensitivity data CineLog stores: it's a statement of intent ("I want to see Blade Runner"), not a judgment (ratings), not behavior (the collection log of what you actually watched and when). Public watchlists are also the feature's main growth surface: they're what makes "what should we watch tonight?" browsing, friend recommendations, and film-page counters ("2,300 people have this on their watchlist") possible. If watchlists defaulted to private, the median user — who never touches settings — would contribute nothing to that discovery layer, and the social features would be built on a sliver of opted-in data. Defaulting public optimizes for the passive majority whose watchlists are harmless to share and valuable in aggregate.

**Tradeoff acknowledged:** A private-by-default design optimizes for user trust and least surprise — nobody can ever be upset that something they assumed was private was visible. That is the right call for sensitive data, and I'd argue *for* private-by-default if this were, say, viewing history. For a want-to-watch list the realistic harm is low, but not zero (a watchlist can still reveal taste or interests someone would rather keep quiet), so the default needs an escape hatch that's discoverable at the moment of adding — which is why this PR also adds an explicit `public` parameter to `POST /watchlist/<user_id>/add` (see Stretch Features below) instead of leaving visibility controllable only by a hidden column default. If product data later shows users being surprised by public watchlists, flipping this one default is a cheap, contained change.

## Comment 5 — Sort order
**My position:** Agree with the maintainer — I changed `get_watchlist()` to return entries by `date_added` descending (newest first) and removed the alphabetical `Film.title` ordering.

**Reasoning:** Two arguments, one about users and one about the codebase. Users: a watchlist is a queue, not a catalog. The dominant interaction is "I just saw a trailer / a friend's log and added something — is it there? what am I excited about lately?" — recency is the natural axis for that. Alphabetical order serves lookup ("is *Alien* on my list?"), but lookup is better served by search/filtering than by sort order, and on a long watchlist alphabetical order buries the newest addition in the middle of the list where the user has no idea where to find it. Codebase: `get_collection()` already returns `date_added.desc()` — the two list-returning endpoints CineLog exposes should paginate and sort the same way, so API consumers don't need per-endpoint special cases. Adopting date-added makes the watchlist consistent with the established convention instead of introducing a second ordering scheme.

**Engagement with reviewer's point:** The maintainer's claim — "most users want to see what they added recently" — matches both the collection precedent in this codebase and how watchlist-style features behave elsewhere (Letterboxd's watchlist defaults to "when added"). So I'm agreeing with evidence rather than just deferring: the newest-first collection ordering was already CineLog's answer to this exact question, and I couldn't produce a counter-argument for alphabetical that didn't reduce to "lookup," which sorting can't solve well anyway (that's a search feature). If lookup demand shows up later, the right move is an optional `?sort=title` query parameter on top of the date-added default, not flipping the default back.

## Comment 6 — Rebase
**What conflicted:** `models.py`. While this PR was open, main's refactor (`refactor: migrate film IDs from integer to UUID`) rewrote the models file: `Film.id` and `CollectionEntry.film_id` changed from `Integer` to `String(36)` UUIDs — and, because the watchlist only existed on this branch, the refactored `models.py` on main no longer contained the `WatchlistEntry` model at all. When `git rebase origin/main` replayed my branch commits, the commit touching `WatchlistEntry` in `models.py` couldn't apply: my side had the full `WatchlistEntry` class (with integer `film_id`), main's side had no such class.

**How I resolved it:** I kept main's UUID version of the file as the base and restored the `WatchlistEntry` class beneath `CollectionEntry`, then staged and `git rebase --continue`d. To keep each commit one logical change, I did the ID-type migration as its own follow-up commit (`fix: update WatchlistEntry film_id to UUID after main branch refactor`) rather than burying it in the conflict resolution. That commit changed: `WatchlistEntry.film_id` from `db.Integer` to `db.String(36)`, the service docstring (`film_id (int)` → `film_id (str): UUID`), the route docstring body example (`{"film_id": <int>}` → `{"film_id": "<uuid>"}`), and the test's fake id from an integer to `"00000000-0000-0000-0000-000000000000"` (matching the fake UUID used in `test_collection.py`).

**How I verified no conflict remains:** `git status` clean and `git log --oneline origin/main..HEAD` shows the branch commits replayed linearly on top of main; `git log --merges` on the branch returns nothing (no merge commits). A repo-wide search for conflict markers (`<<<<<<<`/`>>>>>>>`) returns nothing. `pytest tests/ -v` passes (both test files), and a full manual pass against a fresh database confirmed the feature works with UUID ids end to end: seeded film got a UUID id, add → 201 with the UUID `film_id`, duplicate → 409, unknown UUID → 404, GET returns the film.

## Stretch Features

### remove_from_watchlist()
Implemented `remove_from_watchlist(user_id, film_id)` in `services/watchlist_service.py`, following the project's existing patterns end to end: it mirrors `remove_from_collection()` — look up the `(user_id, film_id)` entry with `filter_by(...).first()`, raise a dedicated exception if it isn't there, otherwise delete, commit, and return `True`. The exception, `NotInWatchlistError`, parallels the collection service's `NotInCollectionError`, and the name follows the `verb_from_noun` convention set by `remove_from_collection()`. **When the film isn't on the watchlist**, the service raises `NotInWatchlistError` and the new `DELETE /watchlist/<user_id>/remove` route (mirroring `routes/collection.py`'s remove endpoint) returns 404 with the error message — nothing is deleted and the request is safe to retry. Tests were written for it (see the `test:` commit): the happy path (entry deleted, `True` returned, row count 0) and the not-on-list case (`pytest.raises(NotInWatchlistError)`).

### Second test
Beyond the reviewer-requested nonexistent-film test, I added `test_add_to_watchlist_duplicate_raises` (its own `test:` commit). **Why this edge case:** it locks in the Comment 2 deduplication behavior with a regression test — the exact bug the reviewer caught (silent duplicate insertion) is the one most likely to be reintroduced if someone later refactors `add_to_watchlist()`, and the assertion goes beyond the exception (`count == 1` proves no row was inserted). It also completes the three-test contract CONTRIBUTING.md sets for new service functions: happy path, duplicate/conflict handling, and nonexistent ID — the duplicate case was the one still missing for `add_to_watchlist()`.

### Visibility toggle (public parameter)
`add_to_watchlist()` now accepts `public=True` as an optional keyword argument and passes it into the `WatchlistEntry` constructor, and the route reads it from the request body: `POST /watchlist/<user_id>/add` with `{"film_id": "<uuid>", "public": false}` creates a private entry. **Default:** omitting the field keeps `public=True` — the documented default from Comment 4 — via `data.get("public", True)`, so existing callers are unaffected. **How a caller uses it:** send `"public": false` in the JSON body to make the entry private at creation time; the response echoes the stored value (`"public": false`) so the caller can confirm. Verified manually: explicit `false` → entry stored and returned with `public=False`; field omitted → `public=True`.

## Commit History
![Linear conventional commit history](docs/git-log.png)

The screenshot was generated from `git log --pretty=format:"%s" origin/main..HEAD`. It shows a linear history of conventional, single-purpose commit subjects. `git log --merges --oneline origin/main..HEAD` returned no entries.

## PR Description
### CineLog watchlist review updates

This PR finishes CineLog's watchlist feature and addresses all six maintainer comments. Users can add UUID-identified films without creating duplicates, retrieve their watchlist newest-first, choose public or private visibility when adding, and remove films safely; missing films and invalid removals return specific errors.

**Design decisions:** Watchlist entries remain **public by default** because CineLog is a community discovery product and public intent-to-watch data supports friend recommendations, while the explicit `public` parameter preserves a private choice. Watchlists use **date-added descending** because users primarily revisit recent additions and this matches CineLog's existing collection ordering; alphabetical lookup is better handled by a future search or optional sort control.

### Manual testing instructions

1. Create and activate a virtual environment, install `requirements.txt`, and launch the API with `python -c "from app import create_app; create_app().run()"`.
2. Seed or identify one user UUID and two film UUIDs. The `/films/` endpoint can be used to inspect films already in the database.
3. Add the first film with `POST /watchlist/<user_id>/add` and JSON `{"film_id":"<film_uuid>"}`. Confirm HTTP 201 and `"public": true`.
4. Repeat the same request. Confirm HTTP 409 and that `GET /watchlist/<user_id>` still contains only one copy.
5. Add the second film with JSON `{"film_id":"<second_film_uuid>","public":false}`. Confirm HTTP 201 and `"public": false`.
6. Call `GET /watchlist/<user_id>`. Confirm the second, most recently added film appears first, proving date-added descending order rather than alphabetical order.
7. Post the all-zero UUID `00000000-0000-0000-0000-000000000000`. Confirm HTTP 404 with a specific “No film found” message.
8. Remove a saved film with `DELETE /watchlist/<user_id>/remove` and JSON `{"film_id":"<film_uuid>"}`. Confirm HTTP 200, then repeat and confirm HTTP 404 with a specific “not on this user's watchlist” message.
9. Run `pytest tests/ -v`. Confirm all eight tests pass, including the required nonexistent-film test and stretch tests for duplicates and removal.

### Verified results

- Automated: `pytest tests/ -v` — **8 passed** on July 11, 2026.
- Manual live API: add `201`; duplicate `409`; nonexistent film `404`; newest-first list `200`; remove `200`; repeated remove `404`; explicit private stored as `false`; omitted visibility stored as `true`.
