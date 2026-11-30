# Creative Light 27 & The Foundry

## Technical and operating manual

**Release V15 | 30 November 2026 | Owner: Bina’an Yalmi**

**Purpose:** A reference for the project owner, future developers and authorised maintainers. This manual describes the deployed-source package, how participants use it, the data model and external integrations, and how to maintain and publish the site without a costly backend.

### Contents

1. Product purpose and scope
2. Architecture and source files
3. Public website and content management
4. Foundry membership and creative tools
5. Local data, backups and recovery
6. Google Forms and Sheets integration
7. Privacy, security and operating boundaries
8. GitHub repository setup and local development
9. Cloudflare deployment, release and rollback
10. Testing, troubleshooting and future development

## 1. Product purpose and scope

Creative Light 27 is a Christian creative formation initiative, particularly oriented towards writing, storytelling and ideas, but not exclusive to writers. Its theme is “Let there be light.” The website introduces the philosophy, offers readings and an illustrated story, and directs prospective participants to registration. The Foundry is the community of practice: a place for creative exchange, learning, feedback and making.

The four programme movements are **Discover, Gather, Imagine and Make**. Stillness and incubation bridge gathering and illumination. The workspace supports three corresponding practices: the Storehouse gathers fragments; the Quiet Room gives them time to develop; the Review Desk prepares work for feedback. The Foundry Review is a proposed community publication, not an automatically published magazine.

| Component | Purpose |
|---|---|
| Public website | Introduce Creative Light, its writings, story, facilitator and registration. |
| Membership gateway | Introduce the workspace and encourage registration; remember a shared invitation code. |
| Personal workspace | Enable gathering, reflection, drafting and backups on a member's browser. |
| External forms | Receive deliberate registrations and creative submissions. |
| WhatsApp | Community conversation, induction, exchange and distribution of the access code. |
| Facilitator workflow | Manage private registration and submission sheets, provide feedback and request permission before publication. |

V15 has no central member account, cloud archive, real-time collaborative editor, attendance tracking, analytics dashboard, payment processing or automatic publication system. There is no enforced 50-member cap. The programme owner determines community capacity through admission and facilitation, not the current code.

## 2. Architecture and source files

### System architecture

```text
Cloudflare Pages serves static files to the browser.
|
+-- Public site (/)
|   +-- Registration Form -> private Google Sheet
|   +-- Form confirmation -> WhatsApp invitation
|
+-- Foundry (/foundry/)
    +-- Invitation gate -> workspace
        +-- localStorage: personal archive, stays on device
        +-- Review Desk: deliberate Google Form submission
            -> private Google Sheet -> facilitator review
```

The browser renders static HTML and CSS and executes vanilla JavaScript. Cloudflare serves the files; it does not store Foundry creative archives. Google hosts the separate forms and linked response spreadsheets. WhatsApp, Substack and Spotify are outbound destinations. The application uses system fonts and local artwork rather than a framework or third-party client library. There is no build command, package manifest, API server, service worker or database configuration in V15. The source is not an installable offline PWA; a cached page may work temporarily offline but offline access is not guaranteed.

### Source inventory (19 deployment files)

| Path in `site/` | Responsibility |
|---|---|
| `index.html` | Public layout, navigation, registration links, section copy, FAQ, dialog markup, metadata. |
| `style.css` | Public responsive layout, palette, typography, interaction styles. |
| `content.js` | `window.CL_ARTICLES`: six reading-room records and their text. |
| `script.js` | Mobile navigation, article filtering and reader, modal focus, comic navigation. |
| `assets/comic-01.webp` through `comic-07.webp` | Seven illustrated story pages. |
| `assets/hero.webp` | Main hero artwork. |
| `assets/portrait.webp` | Facilitator portrait. |
| `assets/logo-dark.png`, `logo-light.png` | Logo variants for contrasting backgrounds. |
| `assets/favicon.png` | Browser icon. |
| `assets/social-preview.jpg` | Social sharing artwork (1200 × 630 declared). |
| `foundry/index.html` | Entire Foundry UI, inline CSS, gateway, application state and form integration. |
| `foundry/icon.webp` | Foundry brand icon. |

The original ZIP contains 19 files and is about 4.24 MB (4.04 MiB). Its largest file is under 0.7 MB. In the GitHub package these are unchanged under `site/`; documentation sits outside the deployment directory. All local HTML asset references resolve. The three JavaScript sources (including Foundry's inline script) pass Node syntax checks.

### Routes and design tokens

The homepage is `/` and the workspace is `/foundry/`. Public sections are `#home`, `#register`, `#philosophy`, `#world`, `#writings`, `#foundry`, `#facilitator` and `#faq`. The workspace uses hash navigation: `#home`, `#store`, `#quiet`, `#review` and `#backup`. These are views of the same document, not separate server routes.

| Token | Public CSS | Foundry CSS |
|---|---|---|
| Main ink | `#151462` | `#21104b` |
| Deep background | `#101047` | `#160b36` |
| Paper | `#f9f5ed` | `#f8f4eb` |
| Accent | `#d8fb36` | `#d8fb36` |
| Typography | Arial/Helvetica, Georgia, Courier New | Arial/Helvetica, UI monospace/Consolas |

Maintain the high-contrast editorial identity, responsive grid, readable type, focus indicators, accessible labels and meaningful image alt text. The public page uses relative assets except root-relative social preview metadata; see section 9 before moving to a subpath host.

## 3. Public website and content management

| Section | Content and interaction |
|---|---|
| Home / Register | Theme, hero art, invitation, registration button and next-step explanation. |
| Philosophy | Four movements with stillness and incubation incorporated in Gather and Imagine. |
| The World | Binaanius & Champ illustrated adventure; seven-page dialog reader with previous/next, dots and arrow-key navigation. |
| Writings | Six records, category buttons, search, in-page article reader, external original links where supplied. |
| Audio | Sound Words; Fitly Spoken podcast link to Spotify. |
| The Foundry | Community philosophy, Inklings inspiration, conceptual table illustration, link to workspace. |
| Facilitator | Biography, Momentum26 background, three published book title cards (not original covers), writing and podcast links. |
| FAQ and closing | Participation questions, Christian grounding, writing focus and registration calls to action. |

### Reading room catalogue

| Record ID | Title | Category / format |
|---|---|---|
| `bezalel` | The Secrets Of Bezalel | Craft / full essay |
| `imagination` | Unleashing the Force of Imagination | Imagination / full essay |
| `critical-mass` | Creative Critical Mass | Practice / editorial preview and source link |
| `stillness` | The Art and Practice of Stillness | Stillness / full essay and references |
| `narrative` | You Have a Story (and it is glorious!) | Narrative / full essay |
| `sparks` | Sparks and Light | Poetry / excerpt |

The catalogue is defined in `site/content.js`. Each record contains `id`, `title`, `subtitle`, `category`, `type`, `date`, `summary`, `content` and optionally `url`. `script.js` searches title, subtitle, category, type and summary (not full body text). The reader splits content at blank lines, renders paragraphs as text, and recognises specific headings for the narrative and stillness records. Article wording and scientific or historical claims remain the author's responsibility; editorial verification is separate from software verification.

### How to add another article or comic

1. Make a copy/branch of the current release. Add a unique record to `window.CL_ARTICLES` using valid JavaScript object/JSON syntax; escape quotes and line breaks correctly. Preserve attribution, date and source URL.
2. Use an existing category or add a matching `data-filter` button in `index.html`. Update the reading-room description if the number or format of texts changes. Check special heading rendering in `readArticle()` if required.
3. For a new comic page, add an optimised WebP to `assets/` and append an object with `src`, `alt` and `caption` to the `pages` array in `script.js`. Update any narrative references and test all page buttons.
4. Preview on desktop and mobile. Commit, deploy and check the original links. Do not replace a full essay with a summary without identifying the change.

## 4. Foundry membership and creative tools

### Membership workflow

A visitor follows the public Foundry link. The gateway shows the Storehouse, Quiet Room and Review Desk and offers a registration call to action. Registration uses Google Forms; its confirmation page is intended to provide the WhatsApp invitation. The facilitator distributes the access code during induction. The browser compares the entered code, ignoring surrounding spaces and case, and remembers access in localStorage. Returning browsers with the current remembered token skip the gateway.

**Change the invitation code:** open `site/foundry/index.html` in a text editor and locate `const ACCESS_CODE=` near the beginning of the inline script. Replace the value inside the quotation marks with a chosen ASCII code (letters, numbers and hyphens work well); keep the surrounding JavaScript syntax. The current V15 value is in that source. Test the new code, confirm the old code is rejected on a fresh page, and redeploy. A changed code invalidates the old remembered token on subsequent loads, but does not erase creative data. A previously open tab may remain entered until reload. Do not treat this as an account revocation system.

`ACCESS_KEY` is `cl27.foundry.access.v1`; the value is a Base64 encoding of the code, not an encrypted credential. The Forget access action removes the access preference and reloads; it does not delete the archive. The gateway does not check a registration row, WhatsApp membership or the number of members.

### The Storehouse — Gather

The member enters an optional title, category, required fragment body, source and tags. Categories are Idea, Observation, Quotation, Question, Story fragment, Research and Other. Members can save, edit, delete, search by title/body/source/tags and filter by category; recent updates appear first. “Use in Quiet Room” sends the title or a short excerpt to the meditation focus field. Unfinished input is saved while typing. HTML limits: title 180 characters, body 30,000, source 500, tags 200.

### The Quiet Room — Incubate

Four timer durations (5, 10, 15, 25 minutes), with 15 minutes as the default. Six prompts rotate, including Psalm 46:10 and Psalm 39:3. The timer supports start, pause, resume and reset, uses a wall-clock deadline to catch up when the tab becomes visible, and does not persist a running timer through reload. Device sleep or browser throttling can delay visual updates; do not rely on it as a guaranteed alarm. Members record a focus and reflection, save notes or add them as Storehouse ideas. Unfinished reflections are saved while typing. Focus limit: 180 characters; reflection: 30,000.

### The Review Desk — Express

Members write or paste a work, choose its category, development stage and feedback type, optionally add an email/link/context, and save automatically. The current editor holds one active draft; “Save a copy to drafts” archives snapshots, which can be reopened, downloaded or deleted. Opening a saved copy may replace the active draft after confirmation. An ownership acknowledgement, name, title and content/description are required to prepare a submission. Email may be left empty in the workspace but is required by the supplied form design. The local body limit is 60,000 characters. The form remains the final confirmation step; no draft is automatically submitted or marked received.

The home view shows only the member's own fragment, reflection and draft counts, not scores or leaderboards. The facilitator does not see these counts. The workspace is a tool for practice rather than an attendance or grading system.

## 5. Local data, backups and recovery

### Storage model

`localStorage` is scoped to the web origin (scheme, hostname and port) and browser profile. The archive uses key `cl27.foundry.v1` with schema `version: 1`. It is independent of the invitation key. Replacing files on the same HTTPS origin normally preserves storage; switching domains, subdomains, profiles or devices does not. Incognito/private browsing and storage-clearing policies may remove it. A Bitly redirect does not store the archive itself; the actual final website origin does.

| Property | Content |
|---|---|
| `version` | Schema version, currently 1. |
| `entries[]` | id, title, kind, body, source, tags, created, updated. |
| `notes[]` | id, focus, body, created. |
| `review` | Active draft or null: author, email, kind, stage, title, body, link, feedback, note, saved, confirm. |
| `reviewDrafts[]` | Saved draft snapshots with distinct IDs. |
| `pending` | In-progress Storehouse and Quiet Room input, including edit ID when applicable. |
| `lastBackup` / `lastSaved` | ISO timestamps or null; the backup timestamp records an export request, not proof a file reached safe storage. |

Writes serialise the full state into one JSON value. When storage is unavailable, corrupt, full or changed by another tab, a warning indicates that work may exist only in memory. The conflict detector compares the stored snapshot and listens for storage events; it reduces overwrites but is not a transactional multi-tab database. The user should use one editing tab and export before reloading a conflicting tab. Browser quotas vary; large writing archives may reach localStorage limits before the 20 MB import-file limit.

### Backup and restore

| Option | Use |
|---|---|
| Export JSON (`Foundry_Backup_YYYY-MM-DD.json`) | Complete restorable workspace archive. Contains private material in plaintext. |
| Export text (`Foundry_Personal_Archive.txt`) | Human-readable collection of fragments, reflections, drafts and unfinished inputs. Not a restorable database. |
| Export Markdown (`Foundry_Archive.md`) | Readable writing archive; not a lossless replacement for JSON. |
| Restore selected backup | Validates a JSON version-1 file and replaces local state after confirmation. Export the current state first. |
| Merge selected backup | Adds distinct fragments, notes and archived drafts; handles ID collisions; may archive a conflicting active draft or recover unfinished material as a fragment. It is not a semantic version merge. |
| Delete all local workspace data | Clears the archive after confirmation; does not revoke the invitation or erase already submitted Google Form responses. |

A backup reminder appears after seven days without an export request when material exists. For transfer to another device, export JSON, transfer it privately, open the same production workspace on the new device, enter the invitation code, and choose Restore or Merge. Confirm the counts and open key drafts before deleting the original copy. JSON validation may truncate fields exceeding the import normaliser's limits; keep the original backup.

**Recovery priority:** if the browser reports unsaved or conflicting data, do not close or reload immediately. Export JSON and/or copy the critical text. Open a single fresh tab, export its existing version, then merge the recovered archive. If no backup exists and browser data has been deleted, V15 has no server copy from which to recover it.

## 6. Google Forms and Sheets integration

### Registration and community entry

Public registration URL: https://bit.ly/CLight27Reg. The site links to this form; it does not implement a registration API. The earlier registration setup script specifies name, email, WhatsApp number, location, creative interests, goals, experience and contact consent. It creates a private response sheet and puts the WhatsApp invitation on the confirmation screen. The live form and response sheet may have been edited since setup; verify them in the owner's account. The actual WhatsApp membership is not programmatically verified. If capacity is limited, close or revise the form and update the site's registration wording; existing members can continue using the workspace.

### Creative submission form

Responder URL: https://forms.gle/uKeAnoCqT9eV1RHRA. The Review Desk uses the long Google Forms respondent address from the prefilled link provided by the owner. The following mappings are in `formFields` in `site/foundry/index.html`.

| Local field | Google Forms entry ID |
|---|---|
| `author` | 944628226 |
| `email` | 1165840886 |
| `title` | 38926460 |
| `kind` | 1903832160 |
| `stage` | 323957360 |
| `body` | 728957558 |
| `link` | 1840211551 |
| `feedback` | 1610523530 |
| `note` | 1324631226 |
| Publication permission | 2100402668 — deliberately not prefilled |
| Community sharing | 2073672406 — deliberately not prefilled |
| Submission agreement | 927698827 — deliberately not prefilled |

The base form is `https://docs.google.com/forms/d/e/1FAIpQLSesXsYs1dwxsbH6bp9ymr6r1IXltL8_KPBuxygq1b4Ytcxa4g/viewform`. The owner supplied the IDs; these are respondent-field identifiers, not credentials. The exact live form and spreadsheet permissions are managed in Google Forms/Drive.

### Submission sequence

1. The member prepares a submission in the Review Desk. Local validation checks author, title, body/description, optional email/link and local ownership acknowledgement.
2. `buildPrefill()` constructs a URL with `usp=pp_url` and `entry.<ID>` parameters via `URLSearchParams`. Empty fields are skipped. If adding a field exceeds 6,000 encoded URL characters, it is removed and shown in the copy fallback list. This is an application heuristic, not a guaranteed Google/browser limit. Body is tried last.
3. The member chooses Open pre-filled form; Google receives the selected draft data in the request URL. A blank form and per-field copy controls are available for sensitive or very long works. The submission preview is not proof of transmission or receipt.
4. In Google Forms the member completes remaining fields, confirms all permissions and presses Submit. Google Forms records the response in its linked Sheet if configured. The workspace cannot detect completion or verify delivery.
5. The facilitator opens the private response sheet, records review status and feedback, and asks for separate publication approval. The workspace has no automatic feedback dashboard or delivery status sync.

### Maintaining the form

Keep the form published with the intended respondent access (test in an incognito session); disable public response summaries and unnecessary mandatory sign-in. Avoid file-upload questions if anonymous-to-Google access is desired. A changed form can invalidate IDs or option text, particularly choice labels. Generate a new prefilled link with distinctive test answers, compare every entry ID and update `formBase`, `formFields`, the blank-form link and Review Desk option values. Test one dummy response and remove it from both form responses and the linked Sheet if appropriate. Do not add consent IDs to the prefill map. The V15 app does not need Apps Script, API keys or a custom endpoint at runtime.

## 7. Privacy, security and operating boundaries

| Risk / limitation | Mitigation |
|---|---|
| Invitation code visible in public JavaScript and shareable | Use as a social boundary only; rotate for intakes as needed. Do not put confidential member-only material in static source. |
| No authenticated identity or central access control | Use registration records and facilitator judgement for genuine membership; if strong protection becomes necessary, add server-enforced authentication in a future release. |
| Local archives not encrypted | Use a private browser profile/device; export privately; clear archive and forget access on shared devices. |
| Data loss or localStorage quota | Regular JSON backups, single editing tab, recovery procedure in section 5. |
| Prefilled form URL may expose content in history or service logs | Warn members; offer blank form for sensitive work and copy only chosen fields; avoid confidential third-party information. |
| Public form can receive outsiders or spam | Review the registration list, inspect unexpected submissions, adjust responder settings if needed. The invitation gate cannot secure the external form. |
| Unpublished work and consent | Restrict response-sheet access to authorised reviewers; obtain permission for community sharing and separate publication approval. |
| Repository exposure | Keep private until intentionally releasing source/artwork; no member exports, response data, invite credentials, tokens or private work in Git. |

Registration and submission data are held by Google under the account owner's settings. WhatsApp membership can expose profile details depending on platform settings. The site does not contain an explicit analytics integration in V15; normal hosting and third-party service logs may still exist. No independent security audit, legal compliance certification or accessibility certification has been performed. Adopt a short published privacy notice covering purpose, storage, retention, access, deletion/contact and third-party services before collecting sensitive information. As owner, decide the applicable privacy and retention obligations and communicate them to participants.

Cost model: the static site and existing Google Forms/Sheets arrangement need no new paid backend or member-account subscription. Existing hosting, Google account, storage, quota and third-party service terms still apply. Larger usage can introduce limits or administrative workload; “free” is not a perpetual guarantee. GitHub stores source code, not the live participant database. A private repository does not make the served JavaScript private.

## 8. GitHub repository setup and local development

### Recommended: GitHub for source, Cloudflare for hosting

The GitHub-ready folder separates `site/` (production assets) from `docs/` (maintainer documentation), includes a README and change history, and ignores common local artifacts and member exports. Use a private repository initially: it contains original writing, artwork, form identifiers and the weak invitation code. Do not automatically select an MIT or other open-source licence without deciding what rights you wish to grant. A public repository is optional for a portfolio; it does not need to be public for version control.

### Method A — Upload in the GitHub browser

1. Download and extract the GitHub repository ZIP to a local folder. You should see `README.md`, `CHANGELOG.md`, `.gitignore`, `docs/` and `site/`. Enable hidden-file visibility if needed.
2. Visit https://github.com/new. Choose your account, repository name `creative-light-27`, description (e.g., “Creative formation website and local-first Foundry workspace”), and Private visibility. Do not initialise with a README, licence or gitignore because this package already supplies the files it needs.
3. Click Create repository. On the empty repository's Quick Setup page use the upload-existing-files link; on an existing repository use Add file > Upload files. Drag in the extracted contents, including directories, not the ZIP itself. Confirm the folder paths appear correctly and that `.gitignore` is included; add it separately if your OS or browser hides it.
4. Commit with message `Initial V15 release: Creative Light and Foundry` to `main`. Open the README, check `site/index.html` and `site/foundry/index.html`, and verify the asset directories. All original site files are well below GitHub's browser file-size limit of 25 MiB. Keep the repository URL for your records.

GitHub Desktop is another convenient option for ongoing changes: create or add the local repository, publish it as private, commit edits and push. GitHub upload alone does not change the Cloudflare deployment.

### Method B — Git command line (optional)

Install Git and authenticate through the Git credential helper, GitHub CLI or SSH. Open Git Bash or a terminal in the extracted repository folder. Create an empty private repository first, then use its actual remote URL.

```bash
git init -b main
git add .
git commit -m "Initial V15 release: Creative Light and Foundry"
git remote add origin https://github.com/YOUR-USERNAME/creative-light-27.git
git push -u origin main
```

Set `git config user.name` and `git config user.email` if Git requests identity. Use your actual username in the remote URL. Never paste account passwords or API tokens into source files. For updates: `git pull`, edit files, preview, `git add .`, `git commit -m "Describe change"`, `git push`. Use `git status` and inspect the diff before committing. Avoid force-pushing shared history.

### Local preview

From the repository folder run `python -m http.server 8000 --directory site` (Windows: `py` if needed). Open `http://localhost:8000/` and `http://localhost:8000/foundry/`. Stop with Ctrl+C. This is a local development server, not production hosting. Preview via localhost instead of relying on file:// storage, because file URL behaviour varies. A separate origin/profile means local test notes are not production notes. No npm install or build is needed.

## 9. Cloudflare deployment, releases and rollback

### Keep the existing Pages project

If your current project was created using Direct Upload, Cloudflare documents that you cannot convert it into native Git integration. The least disruptive option is to keep the project and use GitHub as the canonical source. This preserves the current production address and browser-storage origin. Do not delete or rename a working Pages project just to add GitHub.

| Deployment approach | Effect |
|---|---|
| Manual Direct Upload | Extract GitHub package; upload `site/` folder or ZIP its contents. Keep existing project. No automation required. |
| Wrangler CLI (optional) | Deploy the `site/` directory from local Git checkout to existing Pages project. Requires Node/npm and authorised Cloudflare access. |
| GitHub Actions + Wrangler (later) | Automate deployment to existing Direct Upload project using scoped Cloudflare credentials stored in GitHub secrets. Requires deliberate setup and testing. Not included in V15. |
| New native Git-integrated Pages project | Connect repository, choose `main`, no framework, no build command, output directory `site`. New project address may differ; migrate existing domain carefully. |

### Manual release workflow

1. Before changing the live site, record the current deployment and keep the last known-good ZIP. Ask participants to keep backups before significant workspace changes.
2. Commit the new release to GitHub. Zip only the contents of `site/` (the ZIP root must contain `index.html`, `style.css`, `content.js`, `script.js`, `assets/`, and `foundry/`). Do not upload the repository ZIP to Cloudflare; it has an extra `site/` directory.
3. In Cloudflare Workers & Pages, open the existing project, select Create a new deployment, choose Preview first if available, and upload the site ZIP or folder. Verify the preview.
4. Deploy to Production in the same project. Open the actual existing production URL, then follow the public shortlink https://bit.ly/CreativeLight27. Confirm both point to the expected release. Preview origins have separate storage, so test production preservation separately.
5. Run the acceptance checklist in section 10 and record results. Tag the corresponding Git commit (e.g., `git tag -a v15 -m "V15 release"`, `git push origin v15`). Keep Git history and deployed versions aligned.

### Optional terminal deployment

From the repository root, after installing Node.js/npm and signing in to Cloudflare: `npx wrangler login`, then `npx wrangler pages deploy site --project-name YOUR-EXISTING-PROJECT --branch main`. Replace the project name and use the production branch configured for that Pages project; verify the deployment targets production before relying on it. Wrangler expects a directory, not a ZIP. No API credential belongs in the repository.

### Rollback and domain continuity

If a release fails, use the existing Pages project's previous production deployment rollback control if available, or redeploy the last known-good site ZIP. A code rollback does not undo participant browser edits or Google submissions. Preserve the storage key and schema across updates; a future schema change needs a tested migration. Do not clear localStorage during normal releases. A new hosting domain does not automatically transfer archives; require JSON export/import when moving origins. The shortlink alone cannot solve origin migration.

### GitHub Pages versus Cloudflare

GitHub Pages is optional, not needed for this setup. If hosting from a project URL under `github.io/repo/`, root-relative social metadata such as `/assets/social-preview.jpg` will need adjustment to an absolute canonical image URL. GitHub Pages branch-based publishing accepts root or `/docs`, not this repository's `site/` folder directly; use an appropriate Pages Actions workflow or a deliberate publish branch instead of repurposing the maintainer docs. Keep the production origin on Cloudflare unless intentionally migrating.

## 10. Testing, troubleshooting and future development

### Release acceptance checklist

Use a test browser and dummy data. Actual live verification is the responsibility of the deployment owner; the following checks should be recorded as pass/fail for each release.

| Test | Expected result |
|---|---|
| Public homepage / mobile menu | Logo, images, layout and navigation load; links work. |
| Registration | Form opens; dummy response reaches private registration sheet; confirmation shows correct WhatsApp next step. |
| Reading room | Six records; category/search filters; Stillness and narrative render; external links work. |
| Comics | Seven pages, image alt text, keyboard navigation and close controls. |
| Gateway | Wrong code rejected, valid code opens, reload remembers access; Forget access returns to gate but retains data. |
| Storehouse | Create, edit, search, filter, reload and delete dummy fragment; transfer focus to Quiet Room. |
| Quiet Room | Start/pause/resume/reset; record reflection; add to Storehouse; reload preserves notes. |
| Review Desk | Auto-save, archive copy, open copy, prepare submission, local validation and export. |
| Prefilled form | Dummy text including Unicode and punctuation maps correctly; consent options unselected; long manuscript fallback works. |
| Submission delivery | Press Submit on dummy form; inspect linked Sheet for exact values; no private archive data included. |
| Backup/restore/merge | JSON download; restore on fresh profile; merge with existing notes; cancel invalid or destructive actions. |
| Storage failure / two tabs | Warnings appear; prevent expected overwrites; export before reload. |
| Update continuity | Save dummy data on production, redeploy same origin, verify archive remains. |
| Responsive and keyboard | Test Android/iOS and desktop; tab focus, form labels, reader controls and zoom. |

### Troubleshooting reference

| Symptom | Action |
|---|---|
| Homepage shows 404 after upload | Confirm ZIP root contains `index.html`; upload `site/` contents, not repository wrapper. |
| Missing comic, logo or styles | Check directory names/case and relative URLs; verify all 19 files included. |
| Correct code rejected | Confirm actual production version, current code, JavaScript enabled; reload and try in private test browser. |
| Missing drafts on another device | Same account/email is not enough; restore a JSON backup on that browser. Confirm origin and profile. |
| Storage warning | Export immediately; check available browser storage, conflicting tabs and browser restrictions. |
| Form fails or choices missing | Check published respondent access and regenerate prefill IDs/options; use blank form meanwhile. |
| No row in response spreadsheet | Verify the user pressed Submit, that the correct form is linked to the correct sheet, and that responses are enabled. |
| Changes on GitHub not visible live | GitHub is source control only until deployment or automation is configured. Deploy the intended commit. |
| Link preview stale | Social networks may cache metadata; verify production image URL and use platform refresh tools where available. |

### Maintenance roadmap (proposed, not implemented)

First stabilise V15: verify production form delivery, explain backups during induction, establish an editorial review process and privacy notice, and maintain a release log. Next consider a curated Foundry Review gallery, manual review status in the response spreadsheet, and opt-in collaboration or opportunities forms. Avoid collecting private journals or adding competitive metrics. Later, if demonstrated needs justify it, evaluate authenticated accounts, cloud synchronisation, server-side invitation verification and a true editorial dashboard. These need a security design, data migration plan, permissions, retention, quotas and ongoing operational support; they are not prerequisites for creative fellowship.

### Reference documentation

- GitHub: [Creating a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository); [Adding a file](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository); [Importing local code](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github).
- Cloudflare: [Direct Upload](https://developers.cloudflare.com/pages/get-started/direct-upload/); [Git integration](https://developers.cloudflare.com/pages/configuration/git-integration/).
- Google: [Send and share forms](https://support.google.com/docs/answer/2839588); [Choose where to save responses](https://support.google.com/docs/answer/2917686).
- MDN: [Window.localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage); [URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams).

**Document control:** V15 is the inspected source baseline. Keep this manual with the repository. On every future release update the changelog, file inventory if needed, integration field map, test results and version label. Keep deployment packages, member backups and response spreadsheets in their appropriate private locations rather than in source control.
