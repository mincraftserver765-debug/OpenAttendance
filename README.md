# Flexible QR Attendance System (GitHub Pages + Google Apps Script)

Zero-cost attendance web app for a hospital doctor teaching 3rd-year medical
students (propedeutics). Students scan a QR code on the doctor's phone/tablet
and submit their name + student ID. No student Google login, no custom domain,
no paid services.

## Why GitHub Pages + Google Apps Script?

Opening a raw `https://script.google.com/macros/s/.../exec` URL directly on a
mobile browser breaks with **"Google Drive: Sorry, unable to open the file at
this time"** whenever the phone has multiple Google accounts or a managed
university/work Workspace account signed in.

Hosting `index.html` and `doctor.html` statically on **GitHub Pages** and
talking to `Code.gs` via `fetch(..., { credentials: 'omit' })` sends **zero
Google cookies** (identical to Incognito) while keeping your Google Sheet +
Apps Script backend completely free. All assets (`qrcode.min.js`, `config.js`)
are self-contained with zero external CDNs.

## Files

| File | Purpose |
|---|---|
| `index.html` | Student check-in page for GitHub Pages (`fetch` + `credentials: 'omit'`) |
| `doctor.html` | PIN-protected Doctor dashboard for GitHub Pages (auto-derives student QR URL, live headcount, manual check-in, full Settings) |
| `config.js` | Holds `window.ATTENDANCE_API_URL` (your Apps Script `/exec` backend URL) |
| `qrcode.min.js` | Local vendored `qrcodejs@1.0.0` (zero external CDN requests) |
| `Code.gs` | Apps Script backend: Sheet setup, HMAC tokens, locking, `doGet` JSON (`ping` / `initStudent`) + `doPost` JSON API |
| `appsscript.json` | Manifest: timezone `Europe/Prague`, executed as deploying user, anonymous access |
| `legacy-gas/` | Original `Doctor.html` / `Student.html` templates for pure Apps Script `HtmlService` fallback |

## Setup

### Part A — Google Sheet & Apps Script Backend

1. **Create (or open) the Sheet**
   - Go to <https://sheets.new> and name it e.g. `QR Attendance` (skip if already created).

2. **Open the Apps Script editor**
   - `Extensions ▸ Apps Script`.

3. **Copy backend files in**
   - Replace `Code.gs` with [Code.gs](./Code.gs).
   - `⚙ Project Settings` → check **"Show appsscript.json file in editor"**,
     then replace `appsscript.json` with [appsscript.json](./appsscript.json).
   - *(Optional legacy fallback: add `Doctor` / `Student` HTML files from `legacy-gas/`.)*

4. **Initialize the sheets & PIN (first-time setup)**
   - Reload the Sheet → `Attendance ▸ Initialize / Reset Sheets` (creates `Config` and `Attendance` tabs; idempotent).
   - `Attendance ▸ Set Doctor PIN` *(optional — default is `1234`)*.

5. **Deploy (or update) the Web App**
   - **First time:** `Deploy ▸ New deployment ▸ Web app`
     - *Execute as:* **Me**
     - *Who has access:* **Anyone**
     - Authorize when prompted and copy the `/exec` URL.
   - **Updating an existing deployment:** `Deploy ▸ Manage deployments ▸ ✏ Edit ▸ Version: New version ▸ Deploy`.
     *(This keeps your exact `/exec` URL unchanged.)*

### Part B — GitHub Pages Frontend

1. **Verify `config.js`**
   - Open `config.js` and ensure `window.ATTENDANCE_API_URL` matches your `/exec` URL (already pre-filled with the current deployment URL).

2. **Publish to GitHub Pages**
   - Create a **public** GitHub repository (e.g. `qr-attendance`).
   - Upload or `git push` the repository files (`index.html`, `doctor.html`, `config.js`, `qrcode.min.js`, etc.).
   - Go to **Settings ▸ Pages**:
     - *Source:* **Deploy from a branch**
     - *Branch:* **`main`**, Folder: **`/ (root)`** → **Save**.

3. **Open the Doctor dashboard**
   - Wait ~1 minute for GitHub Pages to build, then open:
     `https://<your-github-username>.github.io/<repo-name>/doctor.html`
   - Bookmark it on your phone/tablet and unlock with your PIN.
   - `doctor.html` automatically derives the student check-in URL (`https://<your-github-username>.github.io/<repo-name>/?t=...`) from its own address — no manual Sheet URL setup needed.

4. **Configure the schedule**
   - In `doctor.html`, tap **⚙ Settings** — day chips, start/end times, QR rotation, buddy lock, and PIN are all configurable live.
   - Or edit the `Config` tab directly: `ALLOWED_DAYS`, `START_TIME` / `END_TIME`, `MANUAL_MODE` (`AUTO` / `FORCE_OPEN` / `FORCE_CLOSED`), `QR_ROTATION_ENABLED`, `QR_ROTATION_SECONDS`, `DEVICE_LOCK_ENABLED`, `SESSION_GRACE_SECONDS`, `ARCHIVE_DAYS`.
     Booleans accept `TRUE/true/yes/1/on` and `FALSE/false/no/0/off`.

## How it works

- **Cross-origin zero-cookie transport:** `index.html` and `doctor.html` call `window.ATTENDANCE_API_URL` using `fetch(..., { credentials: 'omit' })` and `Content-Type: text/plain;charset=utf-8` (CORS-safelisted simple request, avoiding `OPTIONS` preflight and Google multi-account cookies).
- **Rotating QR (`QR_ROTATION_ENABLED=TRUE`):** the QR encodes `<GITHUB_PAGES_ROOT>?t=<token>` where the token is a 16-char URL-safe Base64 of `HMAC-SHA256(secret, timeBucket)`. Validation accepts the current and previous bucket, so a scan stays valid ~2× the rotation period.
- **Static QR (`FALSE`):** the QR is the root GitHub Pages URL; only the time window / `MANUAL_MODE` gates access.
- **Session nonce:** every successful `initStudent` call issues a single-use UUID stored in `CacheService` with a TTL of `SESSION_GRACE_SECONDS`; it is consumed on submit so a page can't be submitted twice.
- **Duplicate protection:** Student ID (trimmed, uppercased) is deduplicated per day, always. When `DEVICE_LOCK_ENABLED=TRUE`, the server also rejects a second QR check-in from the same browser (HMAC-hashed device id) and `index.html` blocks itself via `localStorage` after a success.
- **Concurrency:** every write runs under `LockService` (`tryLock(10s)`), so a burst of 15–30 simultaneous scans is safe.
- **Manual check-in:** the doctor can check in a student from `doctor.html` at any time (works even with `FORCE_CLOSED`); rows are logged with `Method=Manual`, `Device Hash=MANUAL_BY_TEACHER`.
- **Archiving:** `Attendance ▸ Archive Old Attendance Data` moves rows older than `ARCHIVE_DAYS` (default **365**) into an `Attendance_Archive` tab, keeping the active tab small and fast.
- **Time enforcement:** always server-side using the configured timezone (`Europe/Prague`); the student's device clock is never trusted.

## Test / verification checklist

1. **Multi-account phone test:** open `https://<user>.github.io/<repo>/doctor.html` on a phone signed into multiple Google accounts (normal tab, NOT Incognito) → PIN screen loads and unlocks without any Google Drive error.
2. **Valid scan:** scan the QR inside the time window → `index.html` shows form → submit → row appears in `Attendance` with `Method = QR`, `Status = Present`.
3. **QR rotation:** with `QR_ROTATION_ENABLED = TRUE`, screenshot the QR and open it ~30 s later → `"QR code expired"` error. With `FALSE`, the static URL keeps working for the open window.
4. **Device lock:** with `DEVICE_LOCK_ENABLED = TRUE`, submitting a second student from the same phone is blocked (`DEVICE_USED`). With `FALSE`, a second student can check in via `"Check in another student"`, while the *same Student ID* twice is still rejected.
5. **Manual check-in:** set `MANUAL_MODE = FORCE_CLOSED` → `index.html` shows `"Attendance is currently closed"`, while manual check-in from `doctor.html` succeeds and updates the live headcount.
6. **Live toggles:** flip Rotating QR / Buddy Lock / schedule in `doctor.html` → `Config` tab updates and behavior changes within ~7 s.

---

Current Apps Script backend URL (already set in `config.js`):
`https://script.google.com/macros/s/AKfycbwiEvFHenXZVVC3gCGvJBYl66PE0t65ZqO2Gi6bcpP5dGOT0TW6H6P1CC9sanqLNZD3oA/exec`
