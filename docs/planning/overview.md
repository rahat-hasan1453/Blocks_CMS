# Blocks_CMS — Planning Overview

Status: planning. No application code exists yet.
This document records the decisions and open questions from the first planning session.
Detailed specs live in [`docs/specs/`](../specs/). A Bangla summary is in [`summary-bn.md`](summary-bn.md).

---

## 1. The product in one paragraph

A non-technical site owner brings a website they can't, or don't want to, code (often built with Lovable, Bolt or v0).
Blocks_CMS finds every piece of visitor-facing text on the site and turns it into simple fields.
The owner edits those fields beside a live preview and presses **Publish**. The CMS writes the changes back into the
site's code, checks nothing broke, and puts the change live. The owner never sees code.

**Three stages: Connect → Edit → Publish.**

| Stage | What the owner does | What the CMS does |
|---|---|---|
| **Connect** | Pastes a GitHub link, uploads a zip, or tells their own coding agent to connect the site | Copies the site, removes secrets, checks it builds, finds pages and text, records where each text lives in the code |
| **Edit** | Changes text beside a live preview | Saves changes as a draft; nothing goes live |
| **Publish** | Presses Publish | Writes each change into its exact place in the code, builds, checks, puts it live, saves a version |

Spec for Connect: [`docs/specs/01-connect.md`](../specs/01-connect.md). Edit and Publish specs are still to be written.

---

## 2. Architecture: the CMS is built on SELISE Blocks

```
┌──────────────────────┐      ┌──────────────────────────────┐      ┌─────────────────────┐
│  CMS web app         │ SDK  │  BLOCKS (the backbone)       │ HTTP │  Site worker        │
│  (owner's browser)   │◄────►│  sign-in · data · files ·    │◄────►│  (outside Blocks)   │
│  dashboard, editor,  │      │  workflows · functions ·     │      │  clone, build,      │
│  preview             │      │  secrets · proxy · push msgs │      │  analyse, write back│
└──────────────────────┘      └──────────────────────────────┘      └─────────────────────┘
```

- **CMS web app.** React app scaffolded with `blocks new web`, deployed with Blocks Release. Talks only to Blocks.
- **Blocks.** Owns sign-in, every record, every file, keys, job triggering and live updates. **Blocks is the source of truth.**
- **Site worker.** The only part outside Blocks. Cloning, `npm install`, building, screenshots and AI analysis take minutes
  and gigabytes; Blocks functions are limited to 30 s and 128 MB. The worker is **stateless**: it reads input from Blocks,
  does the heavy work, writes results back to Blocks, and keeps nothing.

**Why:** if the worker fails or is replaced, nothing is lost and any job can be retried, because every state change is a
Blocks record first.

### Blocks services and their jobs

| Blocks service | Job in the CMS |
|---|---|
| IAM + SSO/OIDC | Owner sign-up and sign-in; roles (`owner`, `support`) |
| Data Gateway (schemas + access rules) | Site, Page, Field, Draft, Version, Job records; owners see only their own sites |
| Data storage (files) + storage provider | Uploaded zips, cleaned code snapshots, screenshots, preview builds |
| Workflow | Reacts to new records (new Site, Publish request) and calls the worker; scheduled retry of stuck jobs |
| Functions | Small fast endpoints, e.g. the agent's `connect-site` call |
| Secrets | GitHub token, AI provider key, worker credentials |
| Proxy | Worker calls GitHub and the AI provider through Blocks, so keys never leave Blocks |
| Notifier | Live progress and results pushed to the owner's screen |
| Localization | The CMS's own interface text |
| Mail | "Your site is ready", "Publish failed" |
| Release | Builds and deploys the CMS app itself |

---

## 3. The three flows on Blocks

### Flow 0 — Sign in
Owner → Blocks hosted login (OIDC) → back to the app with a session. All SDK calls carry that session; Blocks access rules
decide what the owner can read and write.

### Flow 1 — Connect
Every way in (repo, upload, agent) ends by creating a **`Site` record** in Blocks Data. A Blocks workflow fires on that record
and calls the worker. The worker copies the site, removes secrets, checks the site type, builds it, finds pages and text, and
writes results back to Blocks. Progress is pushed live with Notifier. Full detail: [`01-connect.md`](../specs/01-connect.md).

### Flow 2 — Edit
- The app reads pages and fields from Blocks Data and loads the preview build from Blocks storage.
- Typing updates the preview **inside the browser**: instant, with no worker and no rebuild.
- Every change is saved automatically as a **Draft** record. Visitors never see drafts.
- A text used in several places (menu, footer) shows "appears in N places" and is updated in all of them.
- Edit never touches the code, so it can't break the site.

### Flow 3 — Publish
1. The app creates a `PublishRequest` record → workflow → worker.
2. The worker loads the pinned snapshot from Blocks storage and writes each changed field into its exact place in the code (using the field's anchor).
3. **Checks:** the site still builds; the new text appears where expected; nothing else moved (compared with the "before" screenshots).
4. **All pass:**
   - Repo sites: commit to the owner's GitHub (through the Blocks proxy).
   - Upload sites: deploy to hosting.
   - Save the new snapshot and a new **Version**. Clear the draft.
5. **Any fail:** nothing goes live; the owner gets a plain reason; the draft stays.
6. The owner is told the result (Notifier + Mail). **Restore** = the same flow from an older version's snapshot.

### Write-back approach (decision)
**Edit in place, via anchors** (recommended for MVP): Publish changes only the exact spots the anchors point to; the diff is tiny,
and Lovable or a developer can keep editing the same files.
The alternative was to move all text into a content file on first setup. It makes sync simpler, but it means a large one-time
rewrite of the owner's code, and a regenerating tool may undo it. Kept as a possible later option.

---

## 4. Where the site's code is stored

| Where | What | How long | Why |
|---|---|---|---|
| Worker disk (temporary) | Full clone / unzipped files, `node_modules`, build output | Only during a job | Reading and building need real files |
| Blocks storage | One cleaned snapshot per version, e.g. `sites/<siteId>/snapshots/v0.tar.gz` | Kept | The CMS's own trusted copy: Publish changes it, versions restore from it |
| Blocks storage | Screenshots, preview build | Kept, replaced on publish | Editor preview; visual checks |
| Blocks Data | Site, pages, fields with anchors, drafts, versions | Kept | All the editor needs; it never opens code |

Order: copy to worker disk → remove secrets there → save the cleaned snapshot to Blocks storage (without `node_modules`,
build output or `.git`) → delete the original upload. **No copy containing secrets is ever kept.**

Why keep our own copy when GitHub has the code:
- zip users have no GitHub
- Publish must change exactly the version we analysed
- every version must stay restorable
- one storage rule for all three ways in

---

## 5. Where the worker runs

### Requirements
- About 2 vCPU, 4 GB RAM and 5–10 GB disk per job; jobs run up to 15 minutes.
- Node.js (several versions), npm/pnpm/yarn and Chromium.
- Near-zero cost when idle; many jobs in parallel.
- **Runs untrusted code safely.** `npm install` and `npm run build` execute the owner's code and their packages' scripts on our machine.

### Split the worker in two

| Orchestrator (trusted) | Sandbox (untrusted) |
|---|---|
| Talks to Blocks; holds Blocks credentials (`client_credentials`) | Runs install, build, serve, screenshots |
| Calls the AI through the Blocks proxy | Holds **no** keys |
| Writes results to Blocks | Network limited to the package registry during install, then off |
| Small, always on | Fresh per job, destroyed afterwards; VM-level isolation (microVM / Hyper-V / gVisor) |

### Options

| | Azure Container Apps | Managed sandbox service (e.g. Vercel Sandbox, E2B, Modal) | Own Kubernetes (AKS + gVisor/Kata) | Plain VM with Docker |
|---|---|---|---|---|
| Isolation for untrusted code | Good (Hyper-V dynamic sessions) | Good (microVM) | Good (gVisor) | Weak |
| Time to start | Medium | Fastest | Slow | Fast |
| Idle cost | ~0 | ~0 | Ongoing | Ongoing |
| Close to Blocks | Same Azure | External | Same Azure | Depends |
| Operations effort | Low | Lowest | High | Low |
| Data residency | We choose | Vendor's | We choose | We choose |

Blocks functions are **not** an option (30 s / 128 MB). They're only for small calls like `connect-site`.

### Recommendation
- **Orchestrator:** Azure Container Apps, EU region, near Blocks (Blocks storage is on Azure).
- **Sandbox:** first verify that Azure Container Apps dynamic sessions meet the 15-minute / 4 GB need. If they don't, use a managed sandbox service.
- **Later, at high volume:** move sandboxes to own Kubernetes. The orchestrator doesn't change.

### Rules for the worker, wherever it runs
1. No keys in the sandbox.
2. Network limited during install, then off.
3. A fresh sandbox per job, destroyed afterwards. One owner's code is never visible to another job.
4. A 15-minute job timeout.
5. An AI budget cap of USD 8 per connect.
6. A pre-built image with the Node versions, pnpm, yarn and Chromium.
7. A scheduled Blocks workflow re-sends stuck jobs.

---

## 6. Rules that hold everywhere

- The owner never sees words like code, branch, commit or schema.
- The owner's code changes only at Publish, and only after every check passes.
- Secrets never leave the Connect stage.
- The worker keeps nothing; every state change is a Blocks record first.

## 7. Risks of depending on Blocks

| If Blocks… | Effect | Mitigation |
|---|---|---|
| sign-in is down | Nobody can open the CMS | Accepted dependency |
| Data or storage is down | Editor can't load; jobs pause | Jobs are records, so they retry when Blocks is back |
| a workflow doesn't fire | Connect or Publish stuck | Scheduled workflow re-sends stuck jobs |
| a Notifier push is lost | Progress looks frozen | App also reads the Job record when the page opens |

---

## 8. Current Blocks project state

| | |
|---|---|
| Project | `Blocks_CMS`, environment `dev` |
| Key | `De3ff0ccd45d546c38504bd914dc5f8cf` (also in `blocks.json`) |
| App domain | `https://dbsxny-eupun.slsblx.com` |
| Login | **OIDC off, no OIDC client.** This is the first setup task. |
| Data | No schemas yet |
| Languages | English (`en-US`, default), German (`de-DE`), Bengali (`bn-BD`) |

The Blocks skills and rules are vendored in this repo (`AGENTS.md`, `.agents/skills/`).

---

## 9. Open decisions

1. **Supported site types first.** Proposed: React + Vite (Lovable, Bolt, v0).
2. **Hosting for upload-only sites.** Blocks Release deploys apps whose repo is linked to a Blocks project. Hosting owner sites on Blocks would likely mean one Blocks project per site, and `blocks projects create` accepts the Blocks terms each time. Alternatives: external hosting, or a "download your updated site" button for now.
3. **Where the worker runs.** Is SELISE on Azure? Can owner code go to a third-party vendor? Which data region?
4. **How the owner's agent gets permission.** A one-time connect code shown in the app, or signing the agent in through Blocks login.
5. **Expected volume at launch** (sites per day), which drives cost and parallelism.
6. **Version retention** per site (proposed: last 20).
