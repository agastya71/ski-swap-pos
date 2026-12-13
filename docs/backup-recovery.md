# Database Backup & Recovery

Routine for backing up the Ski Swap POS SQLite databases (every database in
`backend/` — `registry.db`, legacy `swap.db`, and the per-event databases in
`backend/events/`), and the exact procedure to recover from a backup. Set up
on the event machine (2026-09-02, branch `feat/db-backup-routine`); extended
2026-10-16 to cover the registry-mode layout (multi-database, per-stem naming);
extended 2026-12-13 with the Google shared drive offsite sync (§2).

---

## 1. What runs, and when

| | |
| --- | --- |
| **Script** | `scripts/backup_db.py` (repo) |
| **Schedule** | every 6 hours — `0 */6 * * *` (00:00, 06:00, 12:00, 18:00 local) |
| **Installed via** | user crontab (`crontab -l` to view) with `flock` guard |
| **Destination** | `~/skiswap-backups/` — **outside the repo**, so a repo wipe cannot take backups with it |
| **Retention** | 30 days local (≈ 120 files); oldest pruned automatically each run |
| **Log** | `~/skiswap-backups/backup.log` (appended by cron) |

Worst-case data-loss window: **up to 6 hours of sales** (plus anything since the
last completed backup). On event days, take an extra manual backup before doors
open and consider tightening the cadence (see §5).

### How the backup is taken (and why not `cp`)

The script opens each backend database **read-only** and uses the SQLite online
backup API (`sqlite3.Connection.backup`). That produces a consistent snapshot
even while uvicorn is writing — a naive `cp` of a live SQLite file can tear
pages mid-write and yield a corrupt copy. Each backup is verified with
`PRAGMA integrity_check` before being promoted to its final
`<stem>-YYYYmmdd-HHMMSS.db` name (`swap-…`, `registry-…`, or
`<event-name>-…`, one per database); failed/partial files are deleted, not
kept. WAL-mode sources are converted back to delete-journal mode so no
`-shm`/`-wal` sidecars linger next to backups.

Manual ad-hoc backup (safe anytime, even mid-event):

```bash
/usr/bin/python3 /home/ramdev-wudali/code/ski-swap-pos/scripts/backup_db.py
```

Options: `--dest DIR`, `--keep-days N`, `--quiet`. Run it with the same
interpreter as cron (`/usr/bin/python3`); the backend venv is **not** required.

---

## 2. Where backups should be stored (strategy)

Three tiers; the first is implemented, the second's procedure is defined in
§2.1 pending execution on the primary machine, the third is manual:

1. **Local disk — `~/skiswap-backups/` (implemented).** Protects against DB
   corruption, a bad migration, a mistaken delete, or a failed `alembic`
   upgrade. Does **not** protect against disk or machine loss — backups on the
   same disk die with the disk.
2. **Offsite copy — Google shared drive via rclone (procedure defined 2026-12-13).**
   `~/skiswap-backups/` is synced to the NPO's Google shared drive with `rclone`,
   ~30 minutes after each local backup. The remote is named `gdrive` and its
   root is the shared drive itself (configured via the "Shared Drive" prompt,
   not `--drive-shared-with-me`). The remote uses **our own Google OAuth
   client_id**, not rclone's shared one — Google will heavily rate-limit the
   shared client_id from 2027-04-01 (announced 2026-11-26), which would break
   a scheduled cron backup; see §2.1 steps 2–3. File layout on the drive mirrors local:
   `gdrive:skiswap-backups/<stem>-YYYYmmdd-HHMMSS.db`. Setup and operating
   steps are in §2.1; the short version of the cron line (primary machine,
   `$HOME` = `/home/ramdev-wudali`):

   ```cron
   # 30 min after each 6-hourly local backup; rclone copy never deletes remote
   # files, so the Drive keeps everything ever copied (a deeper history than the
   # 30-day local prune) while remote growth stays ~2–3 GB/yr at current sizes.
   30 0,6,12,18 * * *  flock -n /tmp/skiswap-gdrive.lock rclone copy \
       $HOME/skiswap-backups gdrive:skiswap-backups \
       --quiet >> $HOME/skiswap-backups/backup-gdrive.log 2>&1
   ```

   Remote retention is therefore "everything until manually trimmed"; cap it
   with a monthly/quarterly `rclone delete gdrive:skiswap-backups --min-age 365d -q`
   if the drive's quota ever starts to matter. If the shared drive becomes
   unavailable, the alternates in order of fit were **Backblaze B2**
   (~$6/TB-month, S3-compatible) and **AWS S3 / GCS** (sensible if the NPO
   already holds cloud credits — the hosting-options spec §5 lists Google
   Cloud for Nonprofits / AWS promotional credits as likely sources).

   For encrypted/deduplicated versioning instead of plain copies, `restic`
   against a B2/S3 backend is the heavier-duty alternative — overkill at this
   data size, but the right call if other project data joins the pool.

### 2.1 Step-by-step: rclone → Google shared drive

Run these on the primary DB machine (`ramdev-wudali@192.168.4.136`) — that is
where `~/skiswap-backups/` lives and where the cron job must run. Paths are
written `$HOME`-relative so the steps also work on any other machine/username.

Prerequisites:

- A Google account that is a **member of the shared drive** with Contributor
  access or better (Content manager recommended). Personal Gmail accounts can
  join an existing shared drive but cannot create one; if the Workspace org
  blocks external members, have an org member set this up.
- A second device with a browser for the OAuth step (primary may be headless).
- sudo for the installer, or the no-sudo fallback in step 1.

1. **Install rclone**:

   ```bash
   curl https://rclone.org/install.sh | sudo bash
   rclone version                # expect v1.60+ (any modern build supports shared drives)
   ```

   No-sudo fallback: grab the amd64 zip from https://downloads.rclone.org,
   unzip the `rclone` binary into `~/.local/bin` (ensure it is on PATH).

2. **Create your own Google OAuth client_id (one-time, ~15 min).** rclone's
   built-in (shared) `client_id` is over Google's shared quota and will be
   heavily rate-limited from 2027-04-01 — do not leave `client_id` blank. Any
   Google account can register the project once; it does not need to be the
   backup-drive account. In https://console.cloud.google.com:

   a. Project picker (top-left) → **New project** → name it (e.g.
      `skiswap-rclone`) → Create; make sure it is the selected project.
   b. Search **Google Drive API** → open it → **Enable**.
   c. Left panel **Credentials** (not "Create credentials") →
      **Configure consent screen** → Get started: App name `skiswap-rclone`,
      your email as user-support email, Audience **External**, contact email,
      agree, Create. (Choose **Internal** instead only if the account belongs
      to the Workspace org and usage stays inside it.)
   d. Left panel **Data Access** → Add or remove scopes → "Manually add
      scopes" → paste, then Add to table → Save:

      ```text
      https://www.googleapis.com/auth/docs
      https://www.googleapis.com/auth/drive
      https://www.googleapis.com/auth/drive.metadata.readonly
      ```

   e. Left panel **Audience** → Test users → **Add users** → add the Google
      account(s) that will run the auth flow (the one driving rclone)
      → Save.
   f. Left panel **Clients** → create client → Application type
      **Desktop app** → default name → Create. **Copy the Client ID and
      Client secret now** — the secret is not shown again after the dialog
      closes.
   g. **Publish the app** (Audience → Publish app) rather than leaving it in
      Testing: Testing-mode grants expire after ~7 days and a scheduled cron
      backup would then fail until someone re-authorises. For a personal/<100
      user app no Google verification is required — expect one "unverified
      app" warning screen during the first sign-in (Advanced → "Go to
      (app name) (unsafe)" → Allow). If Publish is greyed out, complete the
      Branding page first (home page + privacy-policy URL — a free GitHub
      Pages site is acceptable, per rclone's guide).

   A Desktop app type is mandatory: any other type fails rclone's OAuth with
   `redirect_uri_mismatch`.

3. **Create the remote** — `rclone config`, answer as follows:

   ```
   n                                     # new remote
   name> gdrive
   Storage> drive
   client_id> <client ID from step 2.f>  # own client REQUIRED — shared one
                                         # is rate-limited from 2027-04-01;
                                         # leaving it blank also ignores config
                                         # wizard defaults past this line
   client_secret> <client secret from step 2.f>
   scope> drive          # REQUIRED: the narrower drive.file scope cannot
                         # reach shared drives
   root_folder_id>       (blank)
   service_account_file> (blank)
   Use web browser to automatically authenticate? n   # headless-safe
   # rclone prints a URL — open it on ANY other computer, sign in with the
   # Google account that is a member of the shared drive, click through the
   # unverified-app warning (Accept), and paste the verification code back
   # into the terminal.
   Configure this as a Shared Drive (Team Drive)? y   # then pick the shared
                                                      # drive from the list
   Keep this "gdrive" remote? y
   q                                     # quit config
   ```

   The OAuth token is stored in `~/.config/rclone/rclone.conf` (0600). The
   `drive` scope grants that account's full Drive access to rclone — keep the
   file on the primary machine only, never ship it around or into backups.
   Already configured with a blank client_id? Fix in place and **re-authorise
   (the token does not carry over)**:

   ```bash
   rclone config update gdrive client_id <CLIENT_ID> client_secret <SECRET>
   rclone config reconnect gdrive:    # answer Y when asked to replace token
   rclone lsf gdrive:                 # confirm it works again
   ```

4. **Smoke test**:

   ```bash
   rclone lsf gdrive: --max-depth 1     # should list the shared drive's folders
   echo rclone-test > /tmp/rc-test
   rclone copy /tmp/rc-test gdrive:skiswap-backups/
   rclone lsf gdrive:skiswap-backups/   # should show rclone-test
   rclone delete gdrive:skiswap-backups/rc-test
   ```

5. **First manual sync + parity check**:

   ```bash
   rclone copy ~/skiswap-backups gdrive:skiswap-backups
   ls ~/skiswap-backups/*.db | wc -l                 # local count
   rclone lsf gdrive:skiswap-backups | wc -l         # must match (plus log files
                                                     # excluded — see note)
   ```

   Tip: the local directory also holds `backup.log`; copy only `.db` files if
   you want the Drive to hold exactly the databases (see cron line below,
   which uses the default of copying everything — delete the log from the
   Drive once with `rclone delete gdrive:skiswap-backups/backup-gdrive.log`
   if you prefer, or add `--exclude "*.log"` to the cron command).

6. **Install the cron job** — `crontab -l` shows the existing
   `0 */6 * * * ... backup_db.py` line; add a sibling 30 minutes after each:

   ```cron
   30 0,6,12,18 * * *  flock -n /tmp/skiswap-gdrive.lock rclone copy \
       $HOME/skiswap-backups gdrive:skiswap-backups \
       --quiet >> $HOME/skiswap-backups/backup-gdrive.log 2>&1
   ```

   (cron runs the job with `$HOME` set from the crontab owner's passwd entry,
   so `$HOME` expands correctly; substitute the absolute
   `/home/ramdev-wudali/skiswap-backups` if your cron vendor has issues.)

7. **Verify**:

   ```bash
   # force an off-schedule run by hand once
   rclone copy ~/skiswap-backups gdrive:skiswap-backups; echo $?
   tail -5 ~/skiswap-backups/backup-gdrive.log
   ```

   Then do a **restore-drill from the Drive** (end-to-end proof):

   ```bash
   NEWEST=$(rclone lsf gdrive:skiswap-backups --files-only | grep '^registry-' | sort | tail -1)
   mkdir -p /tmp/restore-check && rclone copy "gdrive:skiswap-backups/$NEWEST" /tmp/restore-check
   python3 - <<EOF
   import sqlite3
   print(sqlite3.connect("file:/tmp/restore-check/$NEWEST?mode=ro", uri=True).execute("PRAGMA integrity_check").fetchone())
   EOF
   ```

   `('ok',)` proves the file survived the round trip intact.

8. **Operating notes**:

   - Token problems later: `rclone config reconnect gdrive:` (re-run happens
     after password changes or admin revocations; also re-run after adding or
     changing the client_id — see step 3).
   - Rate-limit symptoms: frequent `403 userRateLimitExceeded` in
     `backup-gdrive.log` means the remote is sharing a heavily-limited
     client_id — confirm `rclone config show gdrive: | grep client_id` is
     our own ID from step 2, not blank.
   - Machine loss: `rclone.conf` is per-device — on a replacement machine,
     redo steps 1–2 (the data is safe on the Drive); restore-procedure steps
     are §3.6. Recovery from the Drive uses §3 as-is once the file is copied
     down (`rclone copy gdrive:skiswap-backups/<file> ~/skiswap-backups/`).
   - Shared drive trash: deleted backups land in the shared drive's trash and
     Workspace admins can restore them — an accidental local `rm` plus a
     sync is still recoverable via `rclone deletetrasher`… (or ask the admin)
     — but don't rely on it; the retention trim in §2 is the only deletion
     path the routine takes.
3. **Air-gapped final copy (event-day belt-and-braces).** After the event,
   copy the last backup to a USB stick alongside the exported reports. Cheap
   insurance; already half-covered by the manual `POST /admin/backup` ZIP
   endpoint, which remains available for one-off hand-offs.

Note: `backend/swap.db.bak` (2026-08-19) is a stale one-off copy from the
quantity-model migration work and predates this routine — kept for now as an
extra artifact, but not part of the routine.

---

## 3. Recovery procedure (from a backup)

Assumptions: the repo is present (or re-cloned) and `start.sh` works. The
backup carries its own `alembic_version`, so it is self-describing.

### 3.1 Pick the backup to restore

```bash
ls -lt ~/skiswap-backups/            # newest first; filenames carry UTC timestamps
```

Choose the newest file that predates the problem — per database stem:
`swap-YYYYmmdd-HHHMMSS.db` (legacy), `registry-…` (event catalogue + login
accounts), or `<event>-…` (one file per event, named after the event, from
`registry.db`'s `db_filename`). `swap-20260903-003334.db` means
2026-09-03 00:33:34 UTC (cron runs on the hour: 00/06/12/18 local = CDT,
UTC−5 here; double-check the offset against the log). A full restore needs
the newest `registry-…` AND the matching `<event>-…` file(s) for every event
the registry lists — or a legacy-only layout, where `swap-…` alone suffices.

### 3.2 Stop the server

```bash
pgrep -af uvicorn                    # note the PID (look for --port 8001)
kill <PID>                           # graceful; wait, then repeat / -9 if needed
```

(Leave Caddy running; it will just 502 until the app is back.)

### 3.3 Swap in the restored database

```bash
cd /home/ramdev-wudali/code/ski-swap-pos/backend
mv swap.db swap.db.damaged-$(date +%Y%m%d-%H%M%S)   # keep the evidence
cp ~/skiswap-backups/swap-YYYYmmdd-HHMMSS.db swap.db
rm -f swap.db-wal swap.db-shm        # safety no-op with journal_mode=delete,
                                     # but stale sidecars after a crash would
                                     # corrupt the restored copy — always remove
```

### 3.4 Start the server

```bash
cd /home/ramdev-wudali/code/ski-swap-pos && bash start.sh
```

`start.sh` runs `alembic upgrade head` first:

- **Code newer than the backup** (usual case — restoring last week's file onto
  current `main`): alembic applies only the migrations the backup is missing.
  Safe and expected; the backup's `alembic_version` tells alembic where to
  resume.
- **Code older than the backup**: alembic errors out — check out a repo state
  at-or-after the backup's date first.
- The seed step is a no-op after a restore as long as the restored DB contains
  an active event (it will).

### 3.5 Verify the restore

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8001/health   # expect 200
```

Then spot-check data volume against what you expect (the drill used this):

```bash
python3 - <<'EOF'
import sqlite3
db = sqlite3.connect('file:backend/swap.db?mode=ro', uri=True)
for t in ['item', 'seller', 'sale', 'sale_item', 'intake', 'event', 'user']:
    print(t, db.execute(f"SELECT COUNT(*) FROM {t}").fetchone()[0])
EOF
```

Log in via the UI with a real cashier/intake account and confirm an event,
a seller, and an item look right. If a backup is suspected corrupt, the script
already ran `PRAGMA integrity_check` on it at creation time — any `ok` backup
in the log is trustworthy; pick an older one otherwise.

### 3.6 Restore onto a different machine

Clone the repo → `bash start.sh` once (creates venv, deps) → stop the server →
follow §3.3 with the copied backup file → start again. `JWT_SECRET` lives in
`backend/.jwt_secret` (gitignored); if it is *not* carried over, existing login
tokens from the old machine are invalidated and everyone logs in again — data
is unaffected. If it *is* carried over, keep it out of any backup you share.

---

## 4. Where this is documented / operated

- Script: `scripts/backup_db.py` (self-documenting `--help`)
- Cron: `crontab -l` → `0 */6 * * * ...` line (added 2026-09-02) plus the
  `30 0,6,12,18` offsite `rclone copy` line (§2, added 2026-12-13)
- Log: `~/skiswap-backups/backup.log` (local backups) and
  `~/skiswap-backups/backup-gdrive.log` (offsite sync); remote root is the
  shared drive configured in `rclone` remote `gdrive`
- Runbook: see §1 "Architecture" for the surrounding topology; this file is the
  authority for backups/recovery.
- Related: `POST /admin/backup` (manual ZIP of the DB, §6 of the runbook) —
  still available for one-off downloads, but the cron routine above is the
  scheduled safety net.

## 5. Cadence trade-off

6-hourly was chosen to bound loss at ≤ 6 h of sales while keeping the local
footprint trivial (~125 KB × 4/day × 30 days ≈ 15 MB). If an event weekend
needs tighter protection, temporarily raise the cron frequency for the weekend
(e.g. `0 * * * *` hourly) or fire manual backups at intake surges — the script
is stateless and safe to run concurrently with itself (flock + read-only
source).
