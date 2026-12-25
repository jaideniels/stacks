# CLAUDE.md

This file guides Claude Code when working in this repository.

## Project

This is the Flask REST backend for **Stacks**, a flashcard app. The SwiftUI iOS client lives in the sibling folder `../stacks-client`. This Flask app is the real backend: it runs both locally and in production on DigitalOcean (`https://stacks-tpzmh.ondigitalocean.app/v1/`). `../stacks-go` is an experimental Go port and isn't deployed, so make API changes here.

The stack: Flask, Flask-SQLAlchemy on MySQL (through `pymysql`), Flask-Migrate (Alembic), marshmallow-sqlalchemy, flask-smorest, and Flask-HTTPAuth.

## Git and deployment

- **`dev` is the main branch.** Do new work on a feature branch created from `dev`, and open PRs with `dev` as the base (`gh pr create --base dev`).
- **Production deploys from `release-do-ap`.** DigitalOcean App Platform pulls that branch. To ship, merge `dev` into `release-do-ap`. (On 2026-12-24, `dev` was fast-forwarded to `release-do-ap`, so they started out equal.)
- **Ignore `master` and the other old branches.** `master` is GitHub's default branch but holds only the 2020 initial commit. The rest are stale.
- **Keep `Dockerfile` off deployed branches.** App Platform builds with a `Dockerfile` when one is present, which would change how production builds. `Dockerfile`, `docker-compose.yml`, `skaffold.yaml` and `kubernetes/` were removed for that reason and are still in git history.

## Layout

- `stacks.py` is the entry point. `.flaskenv` sets `FLASK_APP=stacks.py` and `FLASK_DEBUG=1`.
- `app/__init__.py` creates the app, the database, Marshmallow, Migrate, the smorest `Api` and the token auth, then registers the blueprints.
- `app/models.py` holds the SQLAlchemy models.
- `app/schemas.py` holds the marshmallow `SQLAlchemyAutoSchema` classes, all with `load_instance=True`.
- `app/routes.py` holds every endpoint, grouped into the `admin`, `stacks`, `cards` and `scores` blueprints, all under `/v1`.
- `config.py` defines `Config` (local MySQL) and `ProductionConfig` (the DigitalOcean MySQL).
- `migrations/` is Alembic, with one `create` revision so far.
- `boot.sh` starts gunicorn on `:8080` from `venv/`. As of 2026-12-24 the local `venv/` is broken, because its Python no longer exists. Recreate it with Python 3.12 from `requirements.txt` before running locally.
- **Python and dependencies:** `.python-version` pins **Python 3.12**, and `requirements.txt` (pip) is the **only** dependency file.
  - DigitalOcean's buildpack refuses to build when more than one dependency file is present, which is why `Pipfile` and `Pipfile.lock` were removed.
  - It no longer supports Python 3.9 or 3.11 and older.
  - pyenv also reads `.python-version`, so `python3` in this folder needs `pyenv install 3.12`.
- **Keep `setuptools` pinned in `requirements.txt`.** `flask-marshmallow` 0.14 imports `distutils`, which Python 3.12 removed. The `setuptools` package provides a replacement. Upgrading `flask-marshmallow` instead would require a newer Flask.
- **Before changing dependencies,** check that every pin has a prebuilt Linux build for 3.12, so DigitalOcean doesn't have to compile anything: `pip download --only-binary=:all: --platform manylinux2014_x86_64 --python-version 3.12 --no-deps <pin>`.
- `todo` is a loose task list.

## Running

- `FLASK_ENV` must be set. `app/__init__.py` reads `os.environ['FLASK_ENV']` directly and raises `KeyError` if it's missing. When it's `production`, `ProductionConfig` is used.
- Environment variables (stored in `.env`, which holds secrets, so don't print or commit its values):
  - Local DB: `STACKS_MYSQL_HOST`, `STACKS_MYSQL_USER`, `STACKS_MYSQL_ROOT_PASSWORD`, `STACKS_MYSQL_PORT`
  - Production DB: `STACKS_MYSQL_DO_HOST`, `STACKS_MYSQL_DO_USER`, `STACKS_MYSQL_DO_PASSWORD`, `STACKS_MYSQL_DO_PORT`
  - Auth tokens: `STACKS_USER_TOKEN_1` (user `jaydan`) and `STACKS_USER_TOKEN_2` (user `jessie`)
- The database name is always `stacks`.
- **Local MySQL** is a Homebrew service (`brew services`, `127.0.0.1:3306`, user `root`).
- **The production DB credentials are in the shell environment** as `STACKS_MYSQL_DO_*`. Running locally with `FLASK_ENV=production` connects to the **production** database, so keep `FLASK_ENV=development` for local work.
- **Testing without MySQL:** import `app`, set `app.config["SQLALCHEMY_DATABASE_URI"] = "sqlite://"` before the database is first used, call `db.create_all()`, and use `app.test_client()`. Set `FLASK_ENV` and `STACKS_USER_TOKEN_1`/`_2` to dummy values first.
- The client expects the local server on port 5000 (`flask run`).
- Swagger UI is at `/docs/swagger`.

## Data model

- `User` ↔ `Stack` is many-to-many through `UserStack`.
- `Stack` ↔ `Card` is many-to-many through `StackCard`.
- A `Card` has many `Fact`s and many `Clue`s.
- `Clue` ↔ `Fact` is many-to-many through `ClueFact`. A clue is a group of facts shown together as a prompt.
- A `Score` is keyed by (`user`, `clue`, `game`), with `score` from 1 to 5. The client treats a missing score as 1. Only `game_id = 1` (`learn`) is used.
- The many-to-many links are `association_proxy`s over link models whose backrefs use `cascade='all, delete-orphan'`.

**Clues are 1:1 with facts for now.** The design allows one clue to group several facts, or a fact to have no clue, but every endpoint currently creates exactly one clue per fact. The client and `PATCH` rely on this: `PATCH` compares `clue.facts[0]`.

## API (all under `/v1`, all require `Authorization: Bearer <token>`)

| Method | Path | Notes |
|---|---|---|
| GET/POST | `/users/`, GET `/users/<id>` | Admin endpoints |
| GET | `/stacks/` | Only the current user's stacks, with nested cards, facts and clues |
| POST | `/stacks/` | Body `{"name": ...}`. Adds the stack to the current user. |
| GET | `/stacks/<id>` | Returns 404 unless the stack is in the caller's stacks |
| DELETE | `/stacks/<id>` | **Removes the stack from the caller's stacks**: deletes only that `UserStack` row. The stack, cards, clues and scores stay, and other users keep it. Returns 204, or 404 if it isn't in the caller's stacks. The app labels this "Remove". |
| GET | `/stacks/<id>/cards` | |
| POST | `/stacks/<id>/cards` | Body `{"name", "facts": [{"fact"}]}`. Builds the card by hand from the JSON and makes one clue per fact. |
| PATCH | `/stacks/<id>/cards` | Loads the card by its id and adds or removes clues to match its facts |
| POST | `/cards/` | Makes an orphan card. Marked "delete this", and it's broken: it calls `Fact(value)` and `Clue([fact])` positionally. |
| GET/PUT | `/scores` | PUT upserts on (user, game 1, clue_id) |
| any | `/recreatedb/` | **Drops and recreates every table**, then seeds sample data. Any valid token can call it. |

## Gotchas

- **Auth:** tokens are a hard-coded dict that maps an environment variable's value to a username. `auth.current_user()` returns that name, and routes look up the `User` by name. There's no user management.
- **Missing authorization checks:** the card endpoints (`/stacks/<id>/cards`) don't check that the stack belongs to the caller. There are `TODO`s noting this. `GET` and `DELETE` on `/stacks/<id>` do check.
- **Orphans are expected for now:** removing a stack can leave stacks with no users, and cards with no stacks. Leave them; cleanup waits for card and stack ownership, which doesn't exist yet.
- **Card order:** `stack.cards` has no `order_by`. In practice it comes back in insertion order, and the client's learning deck (the first 5 unlearned cards) depends on that.
- **`PUT /scores`** returns the incoming `score` object, not the saved `db_score`.
- **`ScoreSchema`** sets `dump_only` twice, so only `('user_id')` takes effect, and that's a string, not a tuple. The same `('id')` string-not-tuple mistake appears in the other schemas.
- **Mismatched decorators:** the card POST and PATCH in `CardsByStackById` use `@stacks_blp.arguments` and `@stacks_blp.response`, even though the route is on `cards_blp`.
- **Seed data:** `/recreatedb/` seeds a `colors` stack (Chinese 红/蓝/橙) and a `hangul` stack (ㄱ ㄴ ㄷ ㄹ ㅁ) for user `jaydan`.
- **No tests.**

## Bulk content

To load decks, don't write to the database directly. Use the client's importer: `../stacks-client/tools/import_stacks.py` reads a CSV (for example `../stacks-client/content/hangul.csv`) and calls `POST /stacks/` and `POST /stacks/<id>/cards`.
