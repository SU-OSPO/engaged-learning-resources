# Technical Reference

A complete account of how TeachOrange is built, how a request flows through it, and
how code reaches production. This is the deep reference; the focused documents go
further on their own subjects:

[architecture.md](architecture.md) · [development.md](development.md) ·
[configuration.md](configuration.md) · [operations.md](operations.md) ·
[er_diagram.md](er_diagram.md)

If you are **not** a developer, read [handover-guide.md](handover-guide.md) instead.

---

## 1. What this system is

A Django 4.2 application serving a catalogue of engaged-teaching activities at
**[teachorange.com](https://www.teachorange.com)**. Instructors browse and search
freely; a `.edu` account is required only to preview or download the files attached
to an activity. Staff manage all content through the Django admin — there is no
custom authoring interface.

| Layer | Choice |
|---|---|
| Runtime | Python 3.12.8 |
| Framework | Django 4.2 (LTS) |
| Database | PostgreSQL 16 |
| WSGI server | gunicorn, 3 sync workers |
| Edge | nginx, CloudPanel-managed |
| Static files | WhiteNoise in middleware; nginx serves from disk in production |
| Email | Mailjet over SMTP |
| Host | Hostinger VPS |
| CI/CD | GitHub Actions → SSH |

Roughly 2,900 lines of Python and 4,200 lines of templates. There is no JavaScript
build step, no frontend framework, and no asset bundler — every page is server-
rendered HTML with inline `<style>` and `<script>`.

## 2. Repository layout

```
config/            project package
  settings.py        all configuration, env-driven
  urls.py            root URLconf
  media_serve.py     @login_required wrapper around static.serve
  email_status.py    detects a non-delivering mail backend
  error_handlers.py  json_error_response (opt-in, not project-wide)
  context_processors.py
accounts/          registration, login, password reset - NO models
activities/        the catalogue
  models.py          Category, Tag, Activity, ActivityTag, Material
  views.py           ~600 lines; browse, detail, materials, contact, static pages
  forms.py           ContactForm
  admin.py           staff-facing CRUD
  templatetags/      activity_icons
  tile_images.py     deterministic Unsplash cover selection
templates/         20 files, ~4,200 lines
static/            source assets (collectstatic → staticfiles/, gitignored)
scripts/           seed_demo.py
.github/workflows/ ci.yml, deploy.yml
deploy.sh          production deploy, run on the server
```

`accounts` has no `migrations/` directory because it defines no models. Users are
plain `django.contrib.auth.models.User` with **the email address stored as
`username`**, which is why sign-up rules live in forms rather than on a model.

## 3. Request lifecycle

```mermaid
flowchart LR
    c([Client]) -->|https| n[nginx :443]
    n -->|/static/*| d[/disk: staticfiles//]
    n -->|everything else| g[gunicorn :8090]
    g --> m["Django middleware<br/>Security · WhiteNoise · Session<br/>CSRF · Auth · Messages"]
    m --> v[View]
    v --> db[(PostgreSQL)]
    v --> t["Template<br/>server-rendered HTML"]
    t --> c
```

nginx terminates TLS and answers `/static/` straight off disk. Everything else is
reverse-proxied to gunicorn on `127.0.0.1:8090`. Django sees plain HTTP from the
proxy, so `SECURE_PROXY_SSL_HEADER` is set to trust `X-Forwarded-Proto`.

**`/media/` is deliberately not served by nginx.** `config/urls.py` routes
`media/<path:path>` to `protected_media`, a `@login_required` wrapper around
`django.views.static.serve`. Serving uploads through Python is slower, but an nginx
`alias` would hand every file to anonymous users and silently defeat the access
rules in §6.

## 4. Data model

Five tables. Full diagram in [er_diagram.md](er_diagram.md).

| Model | Key fields | Notes |
|---|---|---|
| `Category` | `name`, `description` | `ordering = ["name"]`, index on `name` |
| `Tag` | `name` | Case-insensitively unique, enforced in `TagAdminForm` |
| `Activity` | `slug` (unique), `category` FK, `title`, `description` | `ordering = ["-created_at"]`; indexes on `title`, `category`, `created_at` |
| `ActivityTag` | `activity` FK, `tag` FK, `created_at` | Explicit through-model; `unique_together`; indexed both ways |
| `Material` | `activity` FK, `file`, `preview_pdf`, `material_type` | `ordering = ["-uploaded_at"]` |

Design points worth knowing:

- **`Activity.slug` is the public URL key.** Unique, auto-populated, added by
  migration `0004`. Detail pages are `/activities/<slug>/`, never `/<id>/`.
- **`ActivityTag` is explicit** rather than a bare `ManyToManyField`, so each tag
  assignment carries its own `created_at`.
- **`Material.preview_pdf`** is an optional PDF rendering used when the main `file`
  is not itself a PDF — the mechanism behind in-browser preview of Word documents.
- **`description` carries an embedded duration.** `_split_duration()` parses it out
  at render time rather than storing it in a column. A schema change would be
  cleaner; this is deliberate debt, not an oversight.

### Migration hazards

| Migration | Hazard |
|---|---|
| `0003_add_performance_indexes` | Non-concurrent `AddIndex` — locks the table |
| `0004_add_activity_slug` | Raw `RunSQL` inside `SeparateDatabaseAndState`, plus a `RunPython` whose reverse is a **no-op**. **Not safely reversible** |
| `0006_add_curriculum_categories` | Data migration seeding 10 categories. Its reverse deletes by name and would cascade |

Treat migrations as forward-only. Rollback means restoring a database dump.

## 5. The activities app

### Browse — `activity_list`

The most involved view in the codebase. It supports:

- **Full-text-ish search** (`?q=`) across title, description and tag name
- **Multi-select faceting** on category (`?category=`) and tags (`?tag=`)
- **Materials filter** (`?materials=`)
- **Sorting** (`?sort=`) and pagination

Two helpers carry most of the weight:

- `_get_filtered_queryset(request, ignore=())` builds the queryset. The `ignore`
  parameter is the interesting part: facet counts must be computed as though *that
  facet* were not applied, otherwise selecting a tag would show every other tag with
  a count of zero.
- `_browse_facets(request)` produces the sidebar, with counts and toggle URLs.
  `_query_toggle()` and `_query_without()` build hrefs that add or remove one filter
  while preserving the rest — which is why the sidebar links work without JavaScript.

Querysets use `select_related("category")` and `prefetch_related("tags", "materials")`
throughout to avoid N+1 queries on list pages.

### Detail — `activity_detail`

Looks up by slug, renders materials, and computes **related activities**:

```python
Activity.objects.exclude(pk=activity.pk)
    .filter(Q(category_id=activity.category_id) | Q(tags__id__in=tag_ids))
    .annotate(shared=Count("tags", filter=Q(tags__id__in=tag_ids), distinct=True))
    .order_by("-shared", "-created_at")
```

Candidates share a category *or* at least one tag, ranked by how many tags they
share. A single query, no scoring table.

### Materials and previews

`_preview_kind()` maps a file extension to a display strategy:

| Extension | Strategy |
|---|---|
| `.pdf` | inline PDF |
| images | inline `<img>` |
| `.mp4` `.webm` `.ogg` | inline `<video>` |
| `.txt` `.md` `.csv` | inline text |
| Office formats | Office Online viewer — **requires a publicly reachable URL** |
| anything else | download only |

`_preview_kind_for_material()` prefers `preview_pdf` when present. `Material.file`
falls back to download when no strategy matches.

`_content_type_for_filename()` uses an explicit extension map *before* `mimetypes`,
because `mimetypes` often returns `application/octet-stream`, which combined with
`X-Content-Type-Options: nosniff` forces a download instead of a preview.

> The Office Online path cannot work for login-gated files, since Microsoft's
> servers must fetch the URL. `_is_localhost_request()` exists to degrade this
> gracefully in development.

### Cover images

`tile_images.py` picks a cover deterministically: `activity.id % 12` indexes a fixed
pool of education-themed Unsplash photos, with keyword overrides for certain themes.
Stable per activity, no storage cost — but **hotlinked**, so the pool depends on
Unsplash staying up.

## 6. Accounts and access control

### The access matrix

| Area | Anonymous | Signed in |
|---|---|---|
| Home, Team, Consulting, Contact | ✅ | ✅ |
| Browse, activity detail | ✅ | ✅ |
| `/tags/`, `/categories/` JSON | ✅ | ✅ |
| **Material preview / download** | 302 → login | ✅ |
| `/media/<path>` | 302 → login | ✅ |
| `/admin/` | ❌ | staff only |

Browsing is public; only files are gated. Enforcement is exactly two decorators:
`@login_required` on `material_open` / `material_download`, and on `protected_media`.

### The `.edu` rule

One function, `validate_faculty_email()` in `accounts/forms.py`, driven by one
setting (`ALLOWED_EMAIL_SUFFIXES = (".edu",)`), enforced at three points:

1. `SignUpForm.clean_username` — registration
2. `TeachOrangeAuthenticationForm.clean_username` — login
3. `EduPasswordResetForm.clean_email` — password reset

Two client-side mirrors exist for faster feedback (`register.html`, `login.html`) and
are never authoritative.

> **`ContactForm.email` is a plain `EmailField` with no suffix rule.** Anyone may
> contact the team. Copying the `.edu` check there would reject legitimate senders —
> a mistake that has been made and reverted once already.

### Password reset

`EduPasswordResetForm` overrides `send_mail` so **delivery errors propagate**.
Django 4.2 logs and swallows them, which would tell a user "check your email" when
nothing was sent. This override is why a failed send produces a 500 rather than a
silent lie — deliberate, and worth preserving.

## 7. Configuration

Every setting is environment-driven; see [configuration.md](configuration.md) for the
full table. Three behaviours matter architecturally:

**`DJANGO_SECRET_KEY` is mandatory when `DEBUG=0`.** `settings.py` raises
`ImproperlyConfigured` rather than falling back to the committed development key.
With automated deploys a silent fallback would ship a key published in this
repository, making session cookies and CSRF tokens forgeable with no error anywhere.

**Turning off `DEBUG` turns on HTTPS enforcement** — `SECURE_SSL_REDIRECT`, secure
cookies, HSTS, and the proxy header. This is why **the test suite must not run with
`DJANGO_DEBUG=0`**: every test-client request becomes a 301 to https and most of the
suite fails with misleading assertions.

**The email backend is chosen by inference.** If `DJANGO_EMAIL_HOST` and
`DJANGO_EMAIL_HOST_USER` are both set → SMTP; otherwise → console. With `DEBUG=0`
and console, `email_delivery_available()` returns False and the contact form and
password reset return **HTTP 503** while every other page looks healthy.

## 8. CI/CD

```mermaid
flowchart TD
    push(["Push to main"]) --> ci["ci.yml<br/>47 tests · postgres:16 service<br/>+ check --deploy"]
    ci -- fail --> stop([Nothing deployed])
    ci -- pass --> ssh["deploy.yml → SSH"]
    ssh --> boot["Bootstrap:<br/>git checkout origin/main -- deploy.sh"]
    boot --> sh["./deploy.sh"]
    sh --> dump[("pg_dump → db-backups/")]
    dump --> mig["migrate"] --> col["collectstatic"] --> hup["SIGHUP gunicorn"]
    hup --> hc{"200 within ~50s?"}
    hc -- yes --> ok([Deployed])
    hc -- no --> rb["git reset --hard previous SHA"] --> fail(["Failed<br/>code reverted, DB not"])
```

Three non-obvious details, each the result of a failure:

- **`ci.yml` declares `on: workflow_call`.** `deploy.yml` reuses it; without that
  declaration the deploy run fails at startup with zero jobs created and no logs.
- **`DJANGO_DEBUG` is scoped per step** — `1` for tests, `0` for `check --deploy`.
  See §7.
- **The deploy bootstraps `deploy.sh` before running it.** A checkout predating the
  script cannot run the script that updates it. `git checkout origin/main -- deploy.sh`
  fetches only that file and does not move `HEAD`, so the rollback target stays correct.

`check --deploy` fails on **errors only**. It still reports
`SECURE_HSTS_INCLUDE_SUBDOMAINS` and `SECURE_HSTS_PRELOAD`; both are deliberate
decisions about the domain — preload is effectively irreversible — so CI surfaces
rather than forces them.

## 9. Production environment

| | |
|---|---|
| Host | Hostinger VPS, CloudPanel 2.5.4 |
| Site user | `teachorange` |
| App directory | `/home/teachorange/htdocs/www.teachorange.com` |
| Virtualenv | `venv/` — **not** `.venv/` |
| Database | `teaching_activities`, user `teachorange_app` |
| Config | `.env` in the app directory, untracked |

**gunicorn runs as a bare process.** No systemd unit, no supervisor; the site user's
only `sudo` right is `clpctlWrapper`. Reload is therefore `SIGHUP` to the master,
which gracefully replaces workers on the new code without dropping requests —
possible only because gunicorn runs without `--preload`.

> **Nothing supervises that master.** If it dies, the site stays down until a human
> notices. `deploy.sh` starts one if it finds none, but only during a deploy. Putting
> gunicorn under a real process manager is the highest-value outstanding fix.

`git reset --hard` does not touch untracked files, so `.env`, `media/` and `venv/`
survive deploys.

## 10. Testing

47 tests across `activities/tests.py`, `accounts/tests.py`, `accounts/tests_email.py`.
All subclass `django.test.TestCase` and require a real PostgreSQL server (the runner
creates `test_teaching_activities`, so the role needs `CREATEDB`). No test touches the
network: email uses the `locmem` backend and SMTP failures are simulated with
`mock.patch`.

Two conventions the suite encodes:

- Project-wide 404s render **HTML**. `error_handlers.json_error_response` is opt-in
  and no `handler404` is registered, so asserting a JSON 404 body is wrong.
- Migration `0006` seeds categories, so **tests must not assume an empty table**.

## 11. Known constraints

Ordered by risk. Tracked in [operations.md](operations.md#known-gaps).

1. **gunicorn is unsupervised** — a crash means downtime until noticed
2. **`media/` is not backed up** — `pg_dump` captures rows, not uploaded files; if
   the VPS were lost, records recover and materials do not
3. **Email lands in spam** — mail relays through Mailjet but claims a `gmail.com`
   From address, which Google's SPF does not authorise. Blocked on GoDaddy DNS
   access. **Changing the From address before SPF/DKIM exist makes it worse**:
   `teachorange.com` publishes `p=quarantine` with no records
4. **CloudPanel's TLS certificate expired in 2020**, so panel logins are unverifiable
5. **`CONTACT_EMAIL` defaults to a personal address** hardcoded in a public repo
6. **Cover images are hotlinked** from Unsplash
7. **Duration is parsed out of `description`** rather than stored as a column
