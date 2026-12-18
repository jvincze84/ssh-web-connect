# CLAUDE.md
@PLAN.md

Mielőtt dolgozni kezdesz, olvasd el a PLAN.md-t. Egy feladat végén frissítsd:
pipáld ki a kész lépéseket, add hozzá az új teendőket és a döntéseket.
Ha új tudás kerül a projektbe (parancs, gotcha, invariáns), frissítsd a CLAUDE.md-t is.

Guidance for Claude Code when working in this repository.

## What this is

A web SSH client: FastAPI + asyncssh backend, xterm.js front end, runs in Docker
behind an OAuth proxy. Hosts and allowed users come from a YAML config. Auth is
private key only, pasted base64 per connection. See README.md for user docs.

The UI, logs, code comments and docs are all **in English**.

## Layout

- `app/main.py`: app factory `create_app(cfg=None)`, middleware (identity/trusted
  proxy, security headers), `/api/hosts`, `/healthz`, WebSocket `/ws/ssh`, per-user
  session registry.
- `app/ssh_session.py`: `SSHBridge`, which connects with asyncssh and pumps data
  between WebSocket and PTY, plus the idle watchdog and audit events per session.
- `app/config.py`: strict pydantic models (`extra="forbid"`), `load_config()`. The YAML
  is group based: `groups[].hosts[]`. `AppConfig.hosts` is a derived, flattened list in
  which each host carries its group (`host.group`/`group_name`); a host must not set
  `group` itself. Code and tests should use `cfg.hosts`, build configs with `groups`.
- `app/audit.py`: JSON-lines audit logger. `audit(event, **fields)`.
- `app/keys.py`: base64/PEM key decoding with user-safe error messages; `KeyError_`
  subclasses carry a stable `code`.
- `app/errors.py`: `classify_error(exc, host, known_hosts_path, username)` maps connect
  failures to `(error_code, user_message, detail)`. `detail` is audit-only.
- `app/stats.py`: fixed `STATS_COMMAND` (run via `conn.run` on a separate exec channel) and
  `parse_stats()` -> `{cpu, mem, disk}` percentages plus `load` ([1, 5, 15] min) and `cores`. `STATS_MIN_INTERVAL = 10` s.
- `static/`: `index.html`, `assets/app.js` (an IIFE, no build step), `assets/style.css`.
- `frontend/package.json` + lock: pinned xterm.js and `@fontsource/*` font packages. The
  Dockerfile copies the xterm UMD bundles to `static/assets/vendor/`, and
  `frontend/build-fonts.mjs` copies the fonts (latin + latin-ext, 400/700, woff2) to
  `vendor/fonts/` and generates `vendor/fonts/fonts.css` from the packages' own CSS. That
  folder is gitignored and not committed.
- `tests/test_app.py`: unit tests and an end-to-end test using an in-process asyncssh
  server.

## Paste confirmation

Multi-line paste (right-click, Ctrl+V, middle click) goes through `Session.requestPaste()`,
which shows the editable `#paste-dialog`; only then is `term.paste()` called. Keep every
paste path routed through it. Pasted text is never logged or stored.

## WebSocket protocol (`/ws/ssh`)

Client → server, JSON text frames:
- `{"type":"connect","host_id","username","key","passphrase","cols","rows"}`: must be first, within 120 s
- `{"type":"input","data":"..."}`
- `{"type":"resize","cols","rows"}`
- `{"type":"ping"}`
- `{"type":"stats"}`: asks for one status bar sample (server ignores it if disabled, one is running, or the last was < 10 s ago)

Server → client: **binary** frames carry raw terminal output. JSON text frames are
`status` (`connecting|connected|closed`, `closed` has a `reason`), `error`
(`{"type":"error","code":"<error_code>","message":"..."}`), `idle_warning`
(`{"type":"idle_warning","seconds_left":N}`) and `pong`, and `stats` (`{"type":"stats","cpu":N,"mem":N,"disk":N,"load":[N,N,N],"cores":N}`, cpu/mem/disk in %, or `{"type":"stats","error":true}`). Never put `error_detail` in a
browser message.

## Front end behaviour notes

- `Session.doFit()` is coalesced with `requestAnimationFrame` and skips `fit()` when the
  proposed cols/rows equal the current ones. Do not call `fit.fit()` directly from a
  `ResizeObserver`: in fullscreen it caused jitter and resize-message floods.
- Tab reordering uses HTML5 drag & drop on `.tab` elements; `syncTabOrder()` keeps
  `state.tabs` (a Map) in the same order as the DOM. Order is not persisted.
- Status bar (`.statusbar` under `.term-host` in each pane): the client polls with `{"type":"stats"}`
  every `effectiveStatsInterval()` seconds (server default `ui.stats_interval` 60, per-browser
  override in localStorage, min 10). The terminal lives in `.term-host`; the `ResizeObserver` watches
  that element, not the pane. Stats traffic must not count as idle activity.
- Close split button (`#close-group`): `Close` closes the active tab (`closeSession()`); the menu has
  "Close others" (`closeOthers()`, all tabs except the active one, single confirm) and "Close inactive"
  (`closeInactive()`, tabs in status `closed` or `error`, see `isInactive()`; no confirm).
  Every tab close goes through `Session.destroy()`, which closes the WebSocket with code 1000 so the
  server shuts the SSH connection down cleanly (`client_closed` in the audit log).
- Terminal font: `TERMINAL_FONTS` in `app.js` must match `PACKAGES` in `frontend/build-fonts.mjs`.
  The choice (font id) is kept in localStorage; "System default" is the original font stack.
  A web font is passed to xterm.js only after `document.fonts.load()` finished
  (`state.loadedFonts`), because xterm measures the cell size when `fontFamily` changes.
- Settings dialog: Apply (`applySettingsForm()`) previews on open terminals without closing; Save
  applies and closes. `openSettings()` takes a snapshot, and the dialog's `close` event restores it
  unless Save or "Use default" cleared it (Cancel/Escape revert Apply). New settings must be added
  to the snapshot too. The settings dialog has a lighter `::backdrop` so the preview is visible.
- Double-click word selection uses `ui.word_separator` (string of separator chars, from `/api/hosts`
  `ui`) as the xterm.js `wordSeparator` option.
- Double-clicking a host in the connect dialog submits the form when the key is filled
  (`requestSubmit()`, so `submitDialog` validation still applies).

## Commands

No local venv (python3-venv is not installed on the dev host). Use Docker:

```bash
# tests
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -v "$PWD":/w -w /w python:3.13-slim \
  sh -c "pip install -q --user -r requirements-dev.txt && python -m pytest -q -p no:cacheprovider tests"

# build image / run
docker build -t ssh-manager .
docker compose up -d --build
```

## Security invariants (do not break)

- Never log, persist or echo private keys, passphrases or terminal data. `audit()`
  drops keys named `key`, `passphrase`, `password`, `data`, etc. Keep it that way.
- Only connect to hosts from config, by `host_id`. Never accept a hostname from the
  client. The username must be in `host.users`.
- asyncssh options stay locked down: `config=None`, `agent_path=None`, no
  forwarding, `password_auth/kbdint_auth/gss_auth/host_based_auth=False`.
- Host key checking is on by default. Missing known_hosts fails startup.
- The WebSocket checks Origin and the identity header. HTTP goes through `IdentityMiddleware`.
- CSP: no inline `<script>`, no inline event handlers, no CDNs. `style-src` allows
  `'unsafe-inline'` only because xterm.js injects `<style>` elements.
- The front end must never store the key in localStorage, sessionStorage or cookies.
  (Only the non-secret scrollback, font size, font choice and stats interval are kept in localStorage.) Reconnect
  and duplicate may reuse the key only when the user ticked "Keep key"; never retain
  it silently.
- Run a single uvicorn worker: the session limits are kept in process memory.
- The container runs as UID 10001 with a read-only root fs. Only `/var/log/ssh-manager`
  and `/tmp` are writable.

## Gotchas

- The stats command is a fixed string wrapped in `sh -c '...'` (login shell independent); never
  interpolate client data into it. Linux only (`/proc`, `df`); elsewhere the bar shows "n/a".
- The image is built for amd64, arm64 and arm/v7. On arm/v7 `cffi`, `httptools` and `uvloop` have
  no wheels and are compiled, so the Dockerfile's `builder` stage installs a compiler on `armhf` only.
  A dependency bump may need more build packages there.
- asyncssh calls `getpass.getuser()`. `ssh_session.py` sets `USER` as a fallback
  so arbitrary container UIDs work.
- Encrypted OpenSSH-format keys need `bcrypt` (`asyncssh[bcrypt]`).
- An encrypted key with no passphrase raises `KeyImportError`, not
  `KeyEncryptionError`. `keys.py` handles both.
- Clipboard read (right-click paste) works only in a secure context (HTTPS/localhost).
- When bumping dependencies, update `requirements.txt` (pinned), and for xterm
  update `frontend/package.json` and regenerate `package-lock.json` (e.g. with
  `docker run --rm -v "$PWD/frontend":/w -w /w node:22-alpine npm install --package-lock-only`).
  Check that the UMD global names (`Terminal`, `FitAddon.FitAddon`,
  `WebLinksAddon.WebLinksAddon`) still match `app.js`.
