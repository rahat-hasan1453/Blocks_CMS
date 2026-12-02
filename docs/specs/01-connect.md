# Spec 01 — Connect: from "bring my site" to "CMS has read it"

| | |
|---|---|
| Status | Draft for review |
| Covers | Stage 1 of Connect → Edit → Publish |
| Starts | The owner pastes a GitHub link, uploads a zip, or asks their own agent to connect the site |
| Ends | The CMS has read the site: pages, shared parts and editable text are stored in Blocks, Version 0 is saved, and the editor can open |
| Context | [`docs/planning/overview.md`](../planning/overview.md) |

Values marked **(proposed)** are defaults to confirm, not decisions.

---

## 1. Goal

Turn an owner's website into a set of plain, editable text fields, **without changing a single byte of the owner's code**,
and remember exactly where each text lives so it can be written back safely later.

### In scope
- Three ways in: GitHub link, zip upload, agent connect.
- Copying and pinning the site's code.
- Removing secrets.
- Checking the site type is supported.
- A baseline build and screenshots.
- Finding pages, shared parts and editable text, with anchors.
- A preview build linked to fields.
- Live progress, a final summary, and Version 0.

### Out of scope (other specs)
- Editing UI and drafts (Spec 02).
- Publishing, checks, versions after 0 (Spec 03).
- Sync when the code changes elsewhere.
- Private GitHub repos.
- Hosting.
- The owner reviewing and unticking found fields before saving.

---

## 2. Principles

1. **Read-only.** Connect never writes to the owner's repo or changes their files.
2. **Secrets stop here.** Secrets are removed before anything is stored or sent to AI.
3. **One pipeline.** All three ways in end by creating a `Site` record; everything after that is identical.
4. **Blocks is the source of truth.** Every state change is written to Blocks first. The worker keeps nothing, so any step can be retried.
5. **Plain language.** The owner never sees words like code, repository, branch, commit, build or schema.
6. **Code analysis first, AI second.** Exact, cheap code analysis does what it can; AI answers only what it can't.
7. **Fail early and cleanly.** Stop as soon as we know we can't safely edit the site, before spending the AI budget.

---

## 3. Actors and parts

| Actor / part | Role |
|---|---|
| **Owner** | Signed-in CMS user who brings the site |
| **Owner's agent** | Lovable, Cursor, Claude Code, etc., acting for the owner |
| **CMS web app** | Browser app; talks only to Blocks (SDK) |
| **Blocks** | Sign-in, Data, Storage, Workflow, Functions, Secrets, Proxy, Notifier, Mail |
| **Orchestrator** | Trusted part of the worker; holds Blocks credentials; calls AI through the Blocks proxy; writes results to Blocks |
| **Sandbox** | Untrusted part of the worker; installs, builds and runs the site; holds no keys; fresh per job |

Where the worker runs: see the overview, section 5.

---

## 4. Ways in

All three ways in produce the same thing: a **`Site` record with status `connecting`** and a **`ConnectJob` record with status `queued`**.

### 4.1 GitHub link

**Owner sees:** a field "Paste your site's GitHub link" and a **Connect** button.

1. The app validates the link format (`https://github.com/<owner>/<repo>`, optional `/tree/<branch>`).
2. The app creates the `Site` record (`source = github`, `repoUrl`, `branch` if given) and the `ConnectJob` record.
3. **MVP:** public repos only. If the repo is private or missing, Step 1 fails with *"We can't open this link. Make sure the site is public."*

### 4.2 Zip upload

**Owner sees:** a drop area "Drop your site's zip file here", plus a progress bar.

1. The browser uploads the zip **directly to Blocks storage**, into `sites/<siteId>/uploads/`.
2. The app creates the `Site` record (`source = zip`, `uploadFileId`) and the `ConnectJob` record.
3. Checks in the browser, before uploading:
   - The file is `.zip`.
   - The size is ≤ **200 MB (proposed)**.

### 4.3 Agent connect

**Owner says to their agent:** "Connect this site to Blocks_CMS."

1. **Permission (open decision; proposed):**
   - In the CMS app, the owner clicks **Connect with my assistant**.
   - The app shows a one-time **connect code**, valid for 15 minutes.
   - The owner gives the code to the agent, which exchanges it for a short-lived token tied to that owner.
2. The agent calls the Blocks function **`connect-site`** (HTTP, token required) with one of:
   - `repoUrl` (+ optional `branch`), or
   - a zip, uploaded first with a storage upload link the function returns.
3. Optional **hints** from the agent:

   | Hint | Example | Used by |
   |---|---|---|
   | `framework` | `vite-react` | Step 3 (checked, never trusted blindly) |
   | `contentPaths` | `["src/pages", "src/content"]` | Step 6 (searched first) |
   | `buildCommand` | `npm run build` | Step 4 |
   | `siteName` | `Luigi's Trattoria` | Display name |

4. The function checks the token, creates the `Site` and `ConnectJob` records for that owner, and returns `siteId`.
   It stays well inside the 30 s function limit.
5. The agent can call **`site-status`** (Blocks function) with `siteId` to follow progress. The owner also sees it in the app.

**Why a function:** agents can't use the browser app. A small token-protected endpoint gives them the same single door: create a `Site` record.

### 4.4 Common rule
- A Blocks **workflow** triggers on every new `ConnectJob` and calls the orchestrator with `jobId`.
- A **scheduled workflow** (every 5 minutes, proposed) re-sends jobs stuck in `queued` or `running` past their deadline.

---

## 5. The pipeline

The owner sees **seven steps**. Each step updates the `ConnectJob` record **first**, then sends a Notifier push to the owner.

```
queued → 1 Getting your site → 2 Keeping your site safe → 3 Checking your site type
       → 4 Making sure your site works → 5 Finding your pages → 6 Finding your text
       → 7 Connecting text to your preview → ready
```

Any step can end the job as `unsupported` or `failed` (section 9).

### Step 1 — "Getting your site"

| | |
|---|---|
| **Runs in** | Orchestrator fetches the source; the sandbox receives a copy |
| **GitHub** | Resolve the default branch (or the given one) and **record the exact commit ID**. Download that commit as an archive through the Blocks proxy. Never clone history. |
| **Zip** | Download the zip from Blocks storage. Unpack with protections. |
| **Output** | Source files on worker disk; `Site.pinnedCommit` (GitHub) or `Site.uploadChecksum` (zip) |

**Zip unpacking protections:**
- Reject paths containing `..` or absolute paths.
- Ignore symlinks.
- Stop past **1 GB unpacked or 50,000 files (proposed)**.
- If everything sits in one top folder, treat that folder as the site root.

**Skipped on unpack:** `node_modules/`, `.git/`, `dist/`, `build/`, `.next/`, `.vercel/`, `.DS_Store`.

**Why pin:** Publish must change exactly the version we analysed, and anchors only make sense against that version.

### Step 2 — "Keeping your site safe"

| | |
|---|---|
| **Runs in** | Orchestrator, before anything is stored or sent to AI |
| **Finds** | Secret files and secret values |
| **Does** | Removes them from the working copy; records a `SecretFinding` per item **without the value** |
| **Owner sees** | "We found 2 private keys in your site and left them out. Your site will keep working where they're stored." (or nothing, if none were found) |

**Detection rules:**

| Kind | Examples | Action |
|---|---|---|
| Secret files | `.env`, `.env.local`, `.env.production`, `*.pem`, `*.key`, `id_rsa*`, `*.p12`, `credentials.json`, `service-account*.json` | Remove the file |
| Example env files | `.env.example`, `.env.sample` | Keep, but scan values and blank any that look real |
| Known key formats in any file | Cloud provider keys, GitHub tokens, Stripe keys, private key blocks, database URLs with passwords | Replace the value with an empty placeholder |
| High-entropy strings in config files | Long random strings assigned to names like `key`, `secret`, `token`, `password` | Replace the value with an empty placeholder |

**Rules:**
- Values are never logged, stored or shown.
- `SecretFinding` stores only the file, line, kind and action.
- Secret-like values in front-end code (e.g. a public analytics ID) are reported to the owner but **not** removed when the kind is known to be public. Unknown kinds are removed.

**Then:** create the **cleaned snapshot** (`sites/<siteId>/snapshots/v0.tar.gz`) in Blocks storage. For zip sites, **delete the original upload**.

**Why here:** later steps store the code and send parts of it to AI. A secret that gets past Step 2 leaks everywhere after it.

### Step 3 — "Checking your site type"

| | |
|---|---|
| **Runs in** | Orchestrator (reads files only; runs nothing) |
| **Reads** | `package.json`, lockfiles, framework config files, `.nvmrc` / `engines` |
| **Detects** | Framework, router, package manager, Node version, build command, output folder |
| **Output** | `Site.framework`, `Site.packageManager`, `Site.nodeVersion`, `Site.buildCommand` |

**Detection:**

| Signal | Means |
|---|---|
| `vite` + `react` in dependencies, `vite.config.*` | Vite + React |
| `react-router` / `react-router-dom` | Client-side routes defined in code |
| `next` | Next.js |
| `astro` | Astro |
| `package-lock.json` / `pnpm-lock.yaml` / `yarn.lock` / `bun.lockb` | npm / pnpm / yarn / bun |
| No `package.json`, only `.html` files | Static HTML site |

**Support list (proposed for MVP):** Vite + React, with or without React Router.

**Unsupported:**
- The job ends as `unsupported`. Nothing else runs and no AI budget is spent.
- The owner sees: *"We can't edit this kind of site yet. We've saved your place and will let you know when we can."*
- An `UnsupportedSite` record is logged for the team, with the detected framework and signals.
- The cleaned snapshot is kept, so the site can be connected later without re-uploading.

**Agent hints** are compared with what's detected. If they disagree, the detected value wins and the hint is noted.

### Step 4 — "Making sure your site works"

| | |
|---|---|
| **Runs in** | **Sandbox** (this is where the owner's code first executes) |
| **Does** | Install dependencies (using the lockfile), run the build command, serve the output, discover routes, take screenshots |
| **Network** | Package registry only during install, then none |
| **Limits** | Install ≤ 5 min, build ≤ 5 min (proposed) |
| **Output** | `BuildResult` (success, duration, logs kept for the team only), screenshots per page |

**Screenshots:**
- Every discovered route, at two widths: **desktop 1440 px** and **mobile 390 px (proposed)**.
- Stored at `sites/<siteId>/screenshots/v0/<pageId>-<width>.png`.

**Build fails:**
- The job ends as `failed` with reason `baseline_build_failed`.
- The owner sees: *"Your site has a problem that stops it from loading, so we can't safely edit it yet. We've let our team know."*
- The team receives the build log. The owner never does.

**Why build before changing anything:** if the site doesn't build now, we can't promise it builds after Publish. This also separates
"already broken" from "we broke it". The screenshots are the "before" picture for Publish's checks.

### Step 5 — "Finding your pages"

| | |
|---|---|
| **Runs in** | Orchestrator (code analysis, no AI) |
| **Reads** | Router setup, page components, layout components |
| **Output** | `Page` records, `SharedPart` records |

**Pages:**
- Taken from the router setup (React Router route tables, JSX `<Route>` elements) or from file-based routing where the framework uses it.
- Cross-checked with the routes actually reached in Step 4.
- Each page gets a plain name from its route and visible heading ("Home", "Menu", "About us").

**Shared parts:**
- Components rendered on **two or more pages**, or inside a layout that wraps them (e.g. `Header`, `Navbar`, `Footer`).
- Named plainly: "Top menu", "Footer".

**Why no AI here:** routes and component use are facts in the code. Reading them directly is exact, repeatable and free.

### Step 6 — "Finding your text"

| | |
|---|---|
| **Runs in** | Orchestrator: code analysis finds candidates; AI (through the Blocks proxy) classifies them |
| **Output** | `Field` records with anchors and occurrences |
| **Budget** | AI spend for the whole job ≤ **USD 8** |

**6a. Candidates (code analysis).** Collect every string that might be shown to visitors:

| Where | Example |
|---|---|
| Text between JSX tags | `<h1>Welcome to Luigi's</h1>` |
| Text props on an allowlist | `title`, `alt`, `placeholder`, `aria-label`, `label`, `subtitle`, `description`, `buttonText` |
| String constants and arrays of objects that are rendered | `const team = [{ name: "Anna", role: "Chef" }]` |
| Content files | `.json`, `.md`, `.mdx` under the source folder |
| Page metadata | `<title>`, meta description |

**Never candidates:**
- `className` and style values, import paths, URLs, route paths, object keys, test files, config files, enum-like values.
- Strings that aren't text (e.g. `"btn-primary"`, `"/api/menu"`).

If the agent gave `contentPaths`, those folders are read first.

**6b. Classification (AI).** Candidates are sent in batches per file, with a little surrounding code. For each one, the AI returns:

| Output | Example |
|---|---|
| `isContent` | `true` for "Open daily 11–22"; `false` for `"submit"` used as a form value |
| `label` | "Homepage – main heading", "Footer – phone number" |
| `kind` | `heading`, `paragraph`, `button`, `link text`, `image description`, `list item`, `page title` |
| `group` | Repeated items recognised as a list: "Team members" (4 items, fields `name`, `role`) |

Only `isContent = true` becomes a `Field`. If the budget runs out, the remaining candidates are kept as
**unclassified** (not shown in the editor) and the job continues. The team is alerted.

**6c. Anchors.** Every field stores **exactly where it lives** in the code:

| Anchor part | Purpose |
|---|---|
| `file` | Path in the snapshot |
| `kind` | `jsx-text`, `jsx-prop`, `string-literal`, `json-value`, `markdown-block` |
| `location` | Position in the code's syntax tree (stable path), plus line and column as a fallback |
| `originalText` | The exact text found |
| `hash` | Fingerprint of the text and its surroundings, used to detect if the code changed |

**6d. Occurrences.**
- The same text in several places (e.g. the phone number in the header and the footer) becomes **one field with several occurrences**.
- Matching is on normalised text (trimmed spaces, same case), and only when the labels agree.
- This drives the "appears in N places" notice in the editor.

**Why anchors matter most:** Publish uses them to change exactly the right spot and nothing else. Sync later uses the hash to
notice that the code itself changed.

### Step 7 — "Connecting text to your preview"

| | |
|---|---|
| **Runs in** | Sandbox |
| **Does** | Build a **preview-only** copy where each field's on-screen element carries its field ID; render every page; check each field appears |
| **Output** | Preview build at `sites/<siteId>/preview/v0/`; `Field.foundOnPage` per page |

**Rules:**
- Tags are added only to the preview copy. The cleaned snapshot and the owner's real site never carry them.
- A field not found on any rendered page is marked `hiddenInEditor` and reported to the team, not shown to the owner.

**Why:** clicking text in the preview jumps to its field, and the preview follows the editor. Both need this link between screen and field.

### Done — "Here's what we found"

1. Create **Version 0**, pointing to the snapshot, the screenshots and the preview.
2. Set `Site.status = ready` and `ConnectJob.status = done`.
3. Notifier push and Mail: *"Your site is ready to edit."*
4. The owner sees a summary: **"We found 5 pages, 2 shared parts and 84 texts you can edit"**, plus any secret warning from Step 2. Then the **Start editing** button.

---

## 6. Records (Blocks Data)

Access rules: an owner reads only their own records; `support` reads all; only the orchestrator's credentials write pipeline output.

| Record | Key fields |
|---|---|
| **Site** | `id`, `ownerId`, `name`, `source` (`github` \| `zip` \| `agent-github` \| `agent-zip`), `repoUrl`, `branch`, `pinnedCommit`, `uploadChecksum`, `framework`, `packageManager`, `nodeVersion`, `buildCommand`, `status` (`connecting` \| `ready` \| `unsupported` \| `failed`), `currentVersionId`, `createdAt` |
| **ConnectJob** | `id`, `siteId`, `status` (`queued` \| `running` \| `done` \| `unsupported` \| `failed`), `step` (1–7), `stepMessage`, `startedAt`, `deadlineAt`, `attempt`, `aiSpendUsd`, `failureReason`, `agentHints` |
| **SecretFinding** | `id`, `siteId`, `file`, `line`, `kind`, `action` (`removed-file` \| `blanked-value` \| `reported-only`) — **never the value** |
| **Page** | `id`, `siteId`, `name`, `route`, `order`, `screenshotIds` |
| **SharedPart** | `id`, `siteId`, `name`, `component`, `pageIds` |
| **Field** | `id`, `siteId`, `label`, `kind`, `value`, `originalValue`, `group`, `groupIndex`, `occurrences[]` (each: `pageId` or `sharedPartId`, `anchor`), `foundOnPage`, `hiddenInEditor` |
| **Version** | `id`, `siteId`, `number` (0), `snapshotFileId`, `screenshotFolderId`, `previewFolderId`, `pinnedCommit`, `createdAt` |
| **UnsupportedSite** | `id`, `siteId`, `detectedFramework`, `signals` |

## 7. Files (Blocks storage)

```
sites/<siteId>/
  uploads/original.zip            # zip sites only; deleted after Step 2
  snapshots/v0.tar.gz             # cleaned code, no node_modules/.git/build output
  screenshots/v0/<pageId>-1440.png
  screenshots/v0/<pageId>-390.png
  preview/v0/...                  # preview-only build with field tags
```

Only the owner (read) and the orchestrator (write) can reach a site's folder.

---

## 8. Progress the owner sees

| Step | Message |
|---|---|
| queued | "Getting ready…" |
| 1 | "Step 1 of 7: Getting your site" |
| 2 | "Step 2 of 7: Keeping your site safe" |
| 3 | "Step 3 of 7: Checking your site type" |
| 4 | "Step 4 of 7: Making sure your site works" (shows a time estimate) |
| 5 | "Step 5 of 7: Finding your pages" |
| 6 | "Step 6 of 7: Finding your text" |
| 7 | "Step 7 of 7: Connecting text to your preview" |
| done | "We found 5 pages, 2 shared parts and 84 texts you can edit" |

- Live updates come from Notifier. When the page opens or reconnects, the app reads `ConnectJob` so progress never looks frozen.
- The owner can close the tab; the job continues, and Mail tells them when it's ready.
- All messages are localised (`en-US`, `de-DE`, `bn-BD`).

---

## 9. Failures

Every failure stops cleanly. The owner's code is never touched, and the owner sees a plain message. Technical detail goes to the team only.

| Reason | When | Owner sees | Retry |
|---|---|---|---|
| `link_unreachable` | Step 1, repo private, missing or renamed | "We can't open this link. Make sure the site is public." | Owner fixes the link |
| `upload_invalid` | Step 1, not a zip, corrupt, over limits | "This file doesn't look like a website we can read." | Owner uploads again |
| `unsupported` | Step 3 | "We can't edit this kind of site yet…" | Later, when supported |
| `baseline_build_failed` | Step 4 | "Your site has a problem that stops it from loading…" | After the site is fixed |
| `no_text_found` | Step 6, zero fields | "We couldn't find any text to edit on this site." | Team reviews |
| `budget_exceeded` | Step 6 | (Job continues with partial results) | Team reviews |
| `timeout` | Any, past 15 min total | "This is taking longer than expected. We'll keep trying." | Automatic, up to 2 more attempts |
| `internal_error` | Any | "Something went wrong on our side. We'll keep trying." | Automatic, up to 2 more attempts |

Steps are written so that re-running them gives the same result: same snapshot, same records, no duplicates.

---

## 10. Security and privacy

- The sandbox runs the owner's code with **no keys** and **no network after install**. It's fresh per job and destroyed after.
- The GitHub token and AI key are Blocks secrets, used only through the Blocks proxy.
- The orchestrator signs in to Blocks with its own client credentials, limited to the records and folders it writes.
- No copy containing secrets is kept; the original zip is deleted after Step 2.
- AI receives only cleaned code snippets, never whole repositories or secrets.
- Logs never contain secret values or the owner's personal details.
- Data stays in the chosen region (proposed: EU).

## 11. Limits (proposed)

| Limit | Value |
|---|---|
| Zip size | 200 MB |
| Unpacked size / file count | 1 GB / 50,000 files |
| Install / build time | 5 min each |
| Whole job | 15 min |
| AI spend per job | USD 8 |
| Automatic retries | 2 |
| Parallel jobs per owner | 1 |

---

## 12. Acceptance criteria

1. A public Vite + React site connected by GitHub link reaches `ready`, with pages, shared parts and fields stored, and Version 0 created.
2. The same site uploaded as a zip produces the same pages and fields.
3. The same site connected by an agent through `connect-site` produces the same result, and `site-status` reports each step.
4. A site containing `.env` and a private key ends `ready`. The snapshot contains neither, `SecretFinding` records exist without values, and the owner sees the warning.
5. A Next.js site ends `unsupported` before Step 4, with no AI spend and an `UnsupportedSite` record.
6. A site whose build fails ends `baseline_build_failed`, and the owner never sees a build log.
7. The owner's GitHub repo has no new commits, branches or changes after Connect.
8. Every field has an anchor pointing to its exact location in the snapshot, and `originalText` matches the snapshot.
9. A phone number shown in both header and footer is **one** field with two occurrences.
10. Clicking any visible field text in the preview identifies its field ID.
11. Closing the tab mid-job doesn't stop the job; reopening shows the current step.
12. Killing the worker mid-job leads to an automatic retry and a correct final result with no duplicate records.

---

## 13. Open decisions

1. **Agent permission:** one-time connect code (proposed) or Blocks login for the agent.
2. **Support list for MVP:** Vite + React only (proposed)?
3. **Limits** in section 11.
4. **Where the worker runs** (overview, section 5).
5. **Should the owner review found fields before they're saved?** Currently out of scope; the summary is shown after saving.
6. **Static HTML sites:** support in MVP, or later?
