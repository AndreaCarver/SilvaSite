# SilvaSite — migration to a new GitHub + Firebase account

What this site actually is, so the steps make sense:

- **Hosting:** GitHub Pages serving `index.html` from the `main` branch of
  `github.com/AndreaCarver/SilvaSite`, at the custom domain `silvasite.com`
  (the tracked `CNAME` file sets it).
- **DNS today:** apex `silvasite.com` → GitHub's four shared IPs
  (185.199.108–111.153); `www.silvasite.com` → CNAME `andreacarver.github.io`.
- **Backend:** Firebase project `silvasite-4be9b` — Realtime Database +
  Email/Password Auth only. No Cloud Storage, no Functions, no Analytics, no
  build step, no CI.
- **The one dangerous detail:** a Firebase Auth UID is hardcoded in the page.
  `index.html:416` → `DEFAULT_TEACHER_UID = "0EehpKZp12Q6jnoygjtHYozzFf22"`,
  and every record lives under `teachers/<uid>/…`. `classroomCodes/<CODE>` also
  maps a student code to a UID. **If UIDs change, the data and every student
  `?c=CODE` link break.** Keeping UIDs stable is the whole game.

---

## Decision first: move the Firebase project, or rebuild it?

### Path 1 — Transfer the existing Firebase project (strongly recommended)

A Firebase project is a Google Cloud project. You can hand it to another Google
account without touching the data: same project ID, same database URL, same API
key, **same UIDs**, same passwords, same classroom codes. Zero code changes,
zero downtime, nothing to export.

Pick this unless you need the old Google account completely severed from the
project, or the project is locked to a Google Workspace organization (see the
caveat in Part A1).

### Path 2 — Build a fresh Firebase project and migrate the data

Needed if Path 1 is blocked. More work, and it has a real failure mode: new
accounts get new UIDs. The procedure below preserves UIDs via
`firebase auth:import`, which needs the old project's password-hash parameters.
Get those *before* you delete anything.

The GitHub half (Part B) is the same either way.

---

# Part A1 — Firebase, Path 1: transfer the project

1. In the **old** Google account, open
   `https://console.cloud.google.com/iam-admin/iam?project=silvasite-4be9b`.
2. **Grant access** → principal = the new Google account's email → role
   **Owner** → Save.
3. Sign in as the **new** account, accept the invitation (check its inbox), and
   confirm the project is visible at `https://console.firebase.google.com/`.
4. Check billing: Cloud console → **Billing**. If the project is linked to a
   billing account owned by the old account, link it to one owned by the new
   account instead. (If it's on the free Spark plan there's nothing to do — this
   app's usage fits Spark comfortably.)
5. Only after the new account can see the project and its data: back in IAM,
   **remove the old account's Owner role**. Do this last — removing it first can
   leave the project orphaned.
6. Nothing in `index.html` changes. Skip to **Part B**.

**Caveat:** `andrea@empa3d.com` may be a Google Workspace account, in which case
this project might belong to the `empa3d.com` organization. A project inside an
org can only be moved out by a Workspace/org admin, and org policy can forbid
granting Owner to outside accounts. If step 2 errors, or the new owner can't
accept, that's this — use Path 2.

---

# Part A2 — Firebase, Path 2: new project, migrate data

## A2.1 — Capture the hash parameters (do this first, from the OLD project)

Firebase Console → `silvasite-4be9b` → **Authentication** → **Users** tab → the
**⋮** menu at the top right of the user list → **Password hash parameters**.
Copy all four values somewhere safe:

- `hash_key` (base64, long)
- `salt_separator`
- `rounds`
- `mem_cost`

Without these you cannot import passwords, and every teacher has to do a
password reset.

## A2.2 — Export everything from the old project

Install the CLI and sign in as the **old** Google account:

```powershell
npm install -g firebase-tools
```

```powershell
firebase login
```

Export the whole database and the user list into a folder outside the repo:

```powershell
mkdir C:\Kass\silvasite-backup
```

```powershell
firebase database:get / --project silvasite-4be9b -o C:\Kass\silvasite-backup\db-full.json
```

```powershell
firebase auth:export C:\Kass\silvasite-backup\users.json --format=json --project silvasite-4be9b
```

Open `db-full.json` and sanity-check it: you should see a `teachers` key with
`0EehpKZp12Q6jnoygjtHYozzFf22` under it (holding `records`, `tokens`, `config`,
`groups`, `profile`), a `classroomCodes` map, possibly an `admins` map, and
possibly legacy top-level `records` / `tokens` / `config`. Note the file size —
if it's a few bytes, the export failed.

**Freeze writes now.** Anything a teacher or student saves after this export is
lost on cutover. The simplest freeze: Realtime Database → **Rules** → replace
with `{ "rules": { ".read": true, ".write": false } }` → Publish. Do the whole
migration in one sitting, or re-export right before cutover.

## A2.3 — Create the new project

As the **new** Google account, at `https://console.firebase.google.com/`:

1. **Add project.** Name it whatever you like; the **project ID** must be new —
   `silvasite-4be9b` is permanently reserved even if you delete the old project.
   Something like `silvasite-prod` is fine. Google Analytics: decline, the app
   doesn't use it.
2. **Build → Realtime Database → Create Database.** Choose **us-central1** so
   the URL has the same `…default-rtdb.firebaseio.com` shape as before (not
   required, but it keeps things recognizable). Start in **locked mode**.
3. **Build → Authentication → Get started → Email/Password → Enable.** Leave
   email link (passwordless) off.
4. **Authentication → Settings → Authorized domains → Add domain**, and add all
   of:
   - `silvasite.com`
   - `www.silvasite.com`
   - `<new-github-username>.github.io`

   (`localhost` and the two `*.firebaseapp.com` / `*.web.app` entries are there
   by default.) Sign-in fails on any domain not in this list.
5. **Project settings → General → Your apps → Add app → Web** (`</>`). Register
   it, then copy the whole `firebaseConfig` block it shows you.

## A2.4 — Import the users, preserving UIDs

```powershell
firebase login --reauth
```

```powershell
firebase auth:import C:\Kass\silvasite-backup\users.json --hash-algo=SCRYPT --hash-key="<hash_key>" --salt-separator="<salt_separator>" --rounds=<rounds> --mem-cost=<mem_cost> --project <new-project-id>
```

Then verify in the console: **Authentication → Users** should list the same
emails, and the **User UID** column must show `0EehpKZp12Q6jnoygjtHYozzFf22`
for your account. If it does, nothing in `index.html` needs its UID changed and
all classroom codes keep working.

If the UIDs did *not* carry over, go to **A2.7**.

## A2.5 — Import the database and publish the rules

```powershell
firebase database:set / C:\Kass\silvasite-backup\db-full.json --project <new-project-id>
```

Then Console → **Realtime Database → Rules**, paste the entire contents of
[database.rules.json](database.rules.json), and **Publish**. Don't retype it —
copy the file, the rules are load-bearing (they're what stops students writing
each other's records).

Optional, if you'd rather deploy rules from the repo in future: add a
`firebase.json` containing `{ "database": { "rules": "database.rules.json" } }`
and run `firebase deploy --only database --project <new-project-id>`.

## A2.6 — Point the app at the new project

Replace the config block at [index.html:399](index.html:399)–406 with the one
you copied in A2.3 step 5. Paste the console's values verbatim — especially
`databaseURL`, whose shape changes if you picked a non-us-central1 region.

```js
const firebaseConfig = {
    apiKey: "…",
    authDomain: "<new-project-id>.firebaseapp.com",
    databaseURL: "https://<new-project-id>-default-rtdb.firebaseio.com",
    projectId: "<new-project-id>",
    storageBucket: "<new-project-id>.firebasestorage.app",
    messagingSenderId: "…",
    appId: "…"
};
```

The old API key stays in git history forever. That's harmless — Firebase web API
keys are public by design, and the Realtime Database rules are the actual
security boundary. Don't rewrite history over it. Do delete the old project at
the end (Part D) so the old key stops pointing at live data.

## A2.7 — Only if UIDs did NOT carry over

You now have a new UID, and the imported data sits under the old one. Fix both
sides:

1. Sign in to the new project and find your new UID in
   **Authentication → Users**.
2. In `db-full.json`, rename the key `teachers.0EehpKZp12Q6jnoygjtHYozzFf22` to
   your new UID, and change every value in `classroomCodes` that reads
   `0EehpKZp12Q6jnoygjtHYozzFf22` to the new UID. Do the same for any `admins`
   entry. Re-run the `database:set` from A2.5.
3. Change `DEFAULT_TEACHER_UID` at [index.html:416](index.html:416) to the new
   UID.
4. Repeat for every *other* teacher account that got a new UID — each one's
   `teachers/<uid>` subtree and `classroomCodes` entries.

---

# Part B — GitHub

## Option A — Transfer the repo (keeps history, issues, and a redirect from the old URL)

1. As the old account: `github.com/AndreaCarver/SilvaSite` → **Settings** →
   bottom, **Danger Zone** → **Transfer ownership** → type the new account or
   org name → confirm.
2. The new account accepts the transfer from its email or notifications.
3. New account: repo **Settings → Pages**. Confirm **Source = Deploy from a
   branch**, branch `main`, folder `/ (root)`. Set **Custom domain** to
   `silvasite.com` and save. Leave **Enforce HTTPS** unchecked until the
   certificate is issued (see Part C).
4. Update your local clone's remote:

   ```powershell
   git remote set-url origin https://github.com/<new-account>/SilvaSite.git
   ```

## Option B — Fresh repo on the new account

Only if a transfer isn't possible. You lose the history unless you push it, and
there's a domain-ownership trap:

1. **Old account first:** repo **Settings → Pages** → clear the **Custom
   domain** field and save. Also check the old account's
   **Settings → Pages → Verified domains**; if `silvasite.com` is verified
   there, remove it. GitHub refuses the domain on the new repo while either is
   in place, with a "domain is already taken" error.
2. New account: create an empty repo named `SilvaSite` — no README, no
   `.gitignore`, no license.
3. Repoint and push your existing history:

   ```powershell
   git remote set-url origin https://github.com/<new-account>/SilvaSite.git
   ```

   ```powershell
   git push -u origin main
   ```

4. New repo **Settings → Pages**: Source = branch `main`, folder `/ (root)`,
   Custom domain = `silvasite.com`.

## B.3 — DNS (both options)

At whichever registrar or DNS host holds `silvasite.com`:

- **Apex `silvasite.com` A records:** leave alone. 185.199.108.153,
  185.199.109.153, 185.199.110.153 and 185.199.111.153 are GitHub's shared Pages
  IPs, identical for every account.
- **`www` CNAME:** currently `andreacarver.github.io`. **Change it** to
  `<new-account>.github.io`.

---

# Part C — Cut over and verify

Order matters: get the new backend working before you touch what the public hits.

1. **Test the backend off the live domain.** Before setting the custom domain on
   the new repo, open `https://<new-account>.github.io/SilvaSite/` and check:
   - the student view loads records and token counts (data came through);
   - you can sign in with your existing email and password (auth import worked);
   - the admin view shows your groups and your classroom code — and the code is
     the *same one* as before;
   - `https://<new-account>.github.io/SilvaSite/?c=<YOURCODE>` resolves to your
     classroom;
   - you can create a task and then delete it (writes pass the new rules);
   - `/wings-of-time/` loads (it's static, no Firebase).

   Keep DevTools → Console open while you do this. Firebase permission failures
   show up there and nowhere else.
2. **Set the custom domain** on the new repo's Pages settings, and update the
   `www` CNAME. Expect `silvasite.com` to be unreachable, or to show a
   certificate warning, for anywhere from a few minutes to a few hours while
   GitHub issues a new Let's Encrypt certificate — so do this in the evening,
   not mid-class.
3. When Pages reports the certificate as issued, tick **Enforce HTTPS**.
4. Re-run the whole checklist from step 1 against `https://silvasite.com`, and
   confirm `https://www.silvasite.com` redirects to it.
5. If you froze the rules in A2.2, confirm the real rules from
   `database.rules.json` are published now, not the frozen read-only ones. The
   giveaway: teachers can't save anything.

---

# Part D — Clean up, after a week of the new setup working

- Delete the old Firebase project: Console → `silvasite-4be9b` →
  **Project settings → General → Delete project**. This is the step that makes
  the old API key in git history inert. Don't rush it — deletion has a grace
  period, but the data is gone after that.
- Delete or archive the old GitHub repo (Option B only — Option A already moved
  it).
- Keep `C:\Kass\silvasite-backup\` somewhere durable. It's your only copy of the
  pre-migration state.
- Update the three stale `silvasite-4be9b` curl URLs in
  [.claude/settings.local.json](.claude/settings.local.json) — or just delete
  those three allow-entries.
- Delete this file once you're done.

---

# Rollback

Until you delete the old Firebase project, rollback is quick:

- **Backend bad?** Revert the `firebaseConfig` block in `index.html` to the old
  values, and republish the old project's rules. The old data is untouched by
  the export and import.
- **Hosting bad?** Put the custom domain back on the old repo's Pages settings
  and point the `www` CNAME back at `andreacarver.github.io`. Allow the same
  certificate delay.

The only irreversible steps are deleting the old Firebase project, and any
writes teachers make to the new database after cutover — which is why Part D
waits a week.
