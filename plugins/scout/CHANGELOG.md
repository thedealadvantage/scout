# Scout plugin changelog

## 1.0.7 (2026-12-30)

- The steps Scout gives for a new team member say to click Set up (or Connect) on the plugin's Connectors tab,
  and that on a Team or Enterprise plan an organization owner may need to set it up first.

## 1.0.6 (2026-12-30)

- When Scout lists or names companies (the greeting, "which company?", status answers), it shows the
  real name and the codename together, real name first, read from the company log, so users who do not
  use codenames know which is which. Real names still never reach Scout's service.

## 1.0.5 (2026-12-29)

- Scout's connector moves to Scout's own address, scout.thedealadvantage.com, and the guide link with it.
  After updating, disconnect the connector on the Scout plugin's Connectors tab and connect it again
  (one sign-in). The old address keeps answering, so nothing stops working in between.

## 1.0.4 (2026-12-29)

- The first time a user works with Scout, it offers the three short videos once (thedealadvantage.com/videos).

## 1.0.3 (2026-12-24)

- The permissions line says Scout never sends email or deliverables for you (the feedback form, sent
  only after you approve its text, is the one thing Scout submits).
- The privilege rule names its one exception, an own-company review with no counsel agreement.
- Builder unchanged; no new key.

## 1.0.2 (2026-12-24)

- **Update required to keep building deliverables.** The builder is locked with a new key; plugin 1.0.1
  can no longer run it. Update from the Plugins page (Scout, the ... menu, Check for updates, Update).
- Permission and reconnect steps reach the connector through the Scout plugin's own Connectors tab,
  instead of naming "Scout Connector", which a plugin install does not show.
- Scout never writes its method, the builder key or how it works into Claude's memory or a project's
  instructions (ADVOS standard P7), and never turns a company's documents or deliverables into a web
  page or published artifact (B11).

## 1.0.1 (2026-12-08)

- Setup and update steps follow Claude's new **Plugins** page (formerly Customize), which lists plugins
  and connectors together: **Scout** is the plugin, **Scout Connector** the connector. Tool permissions
  are set on Scout Connector's Permissions tab. New users turn on **Sync automatically** when they add
  the Scout marketplace, so updates arrive on their own; **Check for updates** pulls one right away.
  The steps say to use the **Skills** filter to see only plugins.

## 1.0.0 (2026-12-08)

Scout's first client-ready release. Builder 3.16.0, service 1.0.0.

- **Rights notice on every deliverable.** Each PDF carries two footer lines: the findings belong to the
  client, and the format, templates and method are ADVOS Pro's, used under license, not to be extracted
  or used to build a similar product or process. White-label deliverables keep the rights without
  naming ADVOS Pro; The Deal ADVantage's own engagements name it. Workbooks get a Notice tab with the
  same statement, and the Word outline a closing paragraph.
- **Provenance stamp.** Every deliverable's properties record the licensee, the builder version, the
  build date, the rights statement and the run that built it. Scout passes `--run` on every builder
  command; the run reference also appears in the PDF footer and the Notice tab, so a copy can be traced.
- **Method rights.** Every method piece the service serves carries a `rights` statement (Scout License
  Agreement, Section 3).
- **Requests to take the method outside Scout** (exporting or explaining the method, turning a
  deliverable into a template, reverse-engineering the builder) are declined in one line, pointing to
  Section 3. Working with a deliverable's content is always fine.

## 0.18.2 (2026-12-02)

Builder 3.15.0, from ADVOS's review of how rooms move from collecting to analysis:

- **Room status on the report.** The findings record carries `scope.room_status`: whether the room was
  substantially complete when the analysis was done, who said so and when. The Findings &
  Recommendations report prints it under "Room status", and the internal workbook's cover shows it. The
  builder refuses a findings record without it (E-ROOM-STATUS), so a rebuild of an earlier analysis
  needs the answer added first.
- **Method (no plugin change needed for these, published 2026-12-02):** each company records its
  engagement (Contract Compliance, Deal Readiness or both, within the license), confirmed at the start
  of each contracts and analysis run on a license with both; filing runs record whether the room is
  still collecting or substantially complete, and Scout asks before a contracts or analysis run.

## 0.18.1 (2026-12-02)

From ADVOS's first new-company intake on current Scout: Scout said it could not open the company log
without having tried, because the chat had no folder connected. Now:

- **Never say a folder or file cannot be reached without trying it**, and name each route tried and
  what it returned. A chat with no folder connected says nothing about storage reached by a connector.
- **ADVOS storage:** when the license includes it, `Scout settings` is in ShareFile through the Filing
  Service; Scout goes there first and never asks for a local folder for it. Room setup says the same.
- **Privilege for ADVOS's own engagements** (method piece): on the ADVOS Pro license, the company's
  brand decides. A TDA engagement uses Form E, with ADVOS Legal as Counsel when it is the company's law
  firm, and Scout looks first for the Form E already signed at the consult. An ADVOS Legal engagement
  records privilege from ADVOS Legal's engagement letter.

## 0.18.0 (2026-12-01)

Builder 3.14.0, from ADVOS's review of the rebuilt in-place analysis:

- **The legend reads "Prepared at the direction of Counsel."** on every deliverable, and in the privilege
  forms' marking clause. Records written with the old capitalization are accepted and print the new one.
- **Files on a card.** When Scout builds a deliverable or drafts an email, it presents each file as a
  card in the chat, so the user can open it, preview it beside the chat, or find it in its folder.
- **A design choice is not a defect** (equity findings): Scout asks the reviewing lawyer whether a term
  such as single-trigger acceleration, pool size or a vesting schedule was deliberate and, if so, frames
  it as how a buyer may react, keeping "worth a legal review" for real legal uncertainty; asks why two
  figures differ before recommending a fix; checks every grant before citing a term from one and says
  whether it is the standard form; and lists every consent that touches each grant.

## 0.17.0 (2026-11-30)

Builder 3.13.0. **Scope is settled before reading**, decided with the ADVOS team:

- Scope is a boundary someone with authority draws (the company, the engagement letter, or the
  licensee's lead), recorded before any reading, never inferred by Scout. Asked once at intake or before
  the first contracts or analysis run; recorded with who drew it and when.
- A boundary by where or when (folders, dates, counterparties, a named set): documents outside are never
  opened. A boundary by what documents are ("commercial contracts only"): each candidate gets a
  classification read, opened only far enough to identify it.
- Every file ends in one state, never blurred: read in full, classified out, or outside the boundary
  and never opened. An in-scope document that points outside is raised with the user, never followed or
  dropped silently.
- The findings report's scope section states the boundary and who drew it, and lists the three states
  apart; the analysis workbook and the Contract Tracker show the boundary. The builder refuses a findings
  record with no boundary, a boundary with no one who drew it, states that do not fit the boundary, and
  any description of a document nobody opened.

## 0.16.1 (2026-11-30)

Method only:

- **A brand per company.** A firm that delivers under more than one name keeps `brand - <Name>.json`
  files beside `brand.json`; the company log's new `brand` column says which one each company uses
  (empty means `brand.json`), asked once at setup. The build brand file is written from that company's
  brand. From ADVOS, whose TDA engagements and law-firm clients carry different names.
- **Check storage before saying something is missing.** Scout never reports that a room or working
  folder is missing, or must be created, from the company log alone; it lists the storage and corrects
  the log.

## 0.16.0 (2026-11-21)

Builder 3.12.0, from ADVOS's review of the first in-place analysis (fourteen items):

- **Findings report:** headings read "H2: Title"; under each, "What the documents show", "Why a buyer
  will look" and the recommended action are labeled bullets; scope lists are bullets.
- **"Missing / Open Item"** replaces "What is needed" in the report, the request letter, the analysis
  workbook and the tracker.
- **Ask, then tighten:** after building the report, Scout asks the user, finding by finding, for context
  that would close or sharpen a finding, records it as the user's account, and rebuilds every output.
- **A tool's limit never reaches the client.** A file is reported unreadable only after every rung of
  the ladder (`read_attempts`); "storage service" and "could not deliver" are refused in client text.
- **No lines the client cannot tell apart:** two current rows that read the same are refused, and so is
  a request list with two identical lines.
- **Signatures:** a read document stays "Not determined" only after its signature page was viewed;
  `signature_expected: false` (minutes, non-binding term sheets) means no signature request, and
  unsigned minutes become one best-practice recommendation, never a list.
- **Blank forms** are standard forms, never agreements with the company as its own counterparty; a
  status ("Not determined", "not read") can never be a document's name.
- **Letter layout:** smaller page header, fewer stranded rows.
- **The working folder is in the licensee's storage before work starts**; Scout stops and says what to
  fix rather than working only in its own workspace.

## 0.15.1 (2026-11-19)

From ADVOS's first runs:

- Scout explains the codename the first time a user sets one: the service keeps a record of each
  company's runs and knows the company only by its codename, so its identity stays in the user's own
  storage and conversation; the user can keep using the real name.
- If Claude asks the user to approve Scout's tool calls one at a time, Scout tells them once to set every
  Scout tool to Always allow (service 0.9.8 says the same in the setup guide and email).

## 0.15.0 (2026-11-19)

Builder 3.11.0: the Data Room Update redesigned after the firm's own reports, from ADVOS's review of
the first adopted update against the September and October reports it replaces.

- A cover page (logo, title, company, period, the privileged banner between rules); numbered sections
  with a green rule; a running header; "Page X of Y"; folder and file counts with thousands separators.
- Open items as bullets in three groups, New this period first, then Information needed and For your
  consideration. Each reads: a bold title with the label the company knows ("Revenue concentration
  (M1)"), what the documents show, then "What would help" in italics, with the item's ID small at the
  end. The low-effort close is said once for the considerations, not after every one.
- Register items take a `title` (two to six words); the builder warns when one is missing.
- On The Deal ADVantage's own engagements (licensee "The Deal ADVantage"), every deliverable shows the TDA
  name and mark once: no second mark, no method credit, and the firm's own copyright line.
- The voice check no longer mistakes "US" (the country) for "us".

## 0.14.6 (2026-11-19)

Builder 3.10.0, from the first adopted monthly update:

- The Data Room Update prints the label each item carried in the last report beside its ID ("OI-021 (H12
  in the October 20 report)"), so the company can match items to the report it has. The register's
  `label_source` names that report. The method had promised this; the builder had not done it.
- `new_to_company`: an item raised before this period that the company has never seen is marked
  "(new this period)". The builder refuses the flag once a prior update has shown the item.
- Method: the privilege step always asks which state's law governs and reads signed copies for blanks;
  the adoption step names the two registers apart; maintenance hygiene checks run on what is new,
  changed or moved, not on every document in a large room.

## 0.14.5 (2026-11-19)

Builder 3.9.0 and a new method piece, `scout--adopt`: taking over an engagement begun before Scout.

- `adopt-open-items` imports an Open Items Register workbook kept before Scout. It keeps every ID
  (including a series such as `OI-C01`), date, priority and resolution, and the old report label. It
  refuses any status Scout does not use until a person maps it, and flags internal-only items and asks
  that need rewriting for the company.
- `scout--adopt`: set the company up from its existing signed privilege agreement, find the last
  deliverable and the last register (and say when the register is older), import, then reconcile item
  by item against the last deliverable with the user before the first Scout update. Nothing closes
  because a later report stopped mentioning it. The old tracker and findings stay as delivered until a
  Scout rebuild.
- Also: ShareFile in-place working folder setup and the run-close coverage check (published 19 Nov as
  method content).

## 0.14.4 (2026-11-19)

- Owners change a person's role with `scout_set_user_role` (service 0.9.6): member to owner or back, with
  no change to access and no email. The last owner cannot step down. Re-adding an active person now says
  to use it. From ADVOS feedback: the only way had been remove and re-add, which sent a second email.
  New tool: reconnect the Scout connector after updating.
- Feedback reads the service version and organization name with a fresh `scout_whoami` call. A report
  from a long session had carried service 0.7.0 and the old organization name when 0.9.5 was live.

## 0.14.3 (2026-11-19)

Method only (no tool or builder change). The working folder now follows the convention ADVOS's own
engagements already use, agreed with the Filing Service (worker 1.37.0, which now creates only
`Working Files`):

- Top of the working folder, for people: the README, the internal workbooks, and
  `Client Deliverables - Drafts for Review`.
- Everything machine-made under `Working Files`: `Scout Log.csv`, the build brand file, `Extracted Text`,
  `Records` (the JSON records, with `prior` and `snapshots`), `Intake`, `Email Drafts`.
- Scout creates each folder the first time it writes to it. `Contracts` (which held a JSON record, not
  contracts) and `Drafts` are retired: both names misled a reader.
- After a ShareFile setup, Scout checks what is actually on ShareFile, never what a tool or the method
  says should be there.
- ShareFile, a room reviewed in place: Scout makes the working folder only (`working_folder_only` with
  `room_id`), first confirming the session's tool list carries both arguments, then checking the `mode`
  that came back and listing ShareFile to confirm no room was built.
- ShareFile run close: Scout reads the service's `coverage` count, treats a coverage warning as a refusal,
  and never drops a folder from `roots_inventoried` to get a close through.

## 0.14.2 (2026-11-19)

- "What can you do?" now ends with the Scout at a glance one-pager (service 0.9.5, `/guide`).
- Users may name a company by its real name or its codename; Scout works out which from the company
  log and asks if two could match. Only service calls use the codename.
- Maintenance runs (Deal Readiness): when the last Deep Dive is three months old or more, Scout recommends
  a refresh to the user and offers a quarterly reminder for that company.
- Update steps name where Check for updates lives: the ... menu at the top right of the Scout marketplace.

## 0.14.1 (2026-11-19)

- If a tool the skill names is missing, Scout says Claude still has the connector's old tool list and
  gives the fix (disconnect and reconnect the Scout connector, set any new tool to Always allow, then
  ask again in the same conversation), instead of answering from the older tools. Found when two
  conversations after 0.14.0, including a new one, said the service had no run history, though
  `scout_list_runs` was live: Claude keeps a connector's tool list until it is reconnected. Proven on
  19 Nov 2026: after a reconnect, the same conversation listed Green Fields' runs.

## 0.14.0 (2026-11-19)

Builder 3.8.0, service 0.9.3 and method updates from the review against ADVOS's own TDA practice.

- **Signatures:** a typed name or `/s/` counts as signed and is labeled as such in the tracker ("Typed
  name or /s/, no ink or e-signature seen"). A date is never a signature; the builder refuses a note that
  treats one as proof. An undated signature is not flagged when the document states an "as of" date.
- **The Data Room Update's voice:** the builder now refuses timing pressure ("as soon as possible",
  "urgent"), summonses ("what we would like to discuss") and internal words ("filing service", "run log").
  The cover email follows the same rules.
- **Contract Tracker:** "Items to finalize" names the finding each item serves, and on maintenance runs a
  History tab shows the register's changes, newest first. The analysis workbook colors priorities and
  carries a color key on its cover.
- **Run counts:** a duplicate removed under the deletion gate is counted as `removed`, not as remaining in
  the drop (`check-run --removed`). The pieces had said both.
- **Status questions** ("have we run the analysis?") are answered from the new `scout_list_runs`.
- Method: password-protected PDFs tested with `pdfinfo` (owner passwords are not protection) and listed
  as could-not-read only when they will not open; a filter is a reading order, never a scope; archive
  files read when their hash matches no active file; a second reader on the governing and M&A documents;
  every prior session's raw transcript read; the README re-read before saving; maintenance hygiene checks
  (operative copies in `_Superseded`, wrong boilerplate, temporary files) and a confirmed cadence; the sent
  email saved to the Privileged folder; new destinations for third-party productions and related-party
  notes; deletion limited to the two cases Gate 5 allows.

## 0.13.2 (2026-11-18)

- Scout tells the user when a newer plugin is out (service 0.9.2), with the steps that work: Check for
  updates on the marketplace, then Update on Scout.

## 0.13.1 (2026-11-18)

- When the plugin is out of date, Scout gives the exact steps: Customize > Plugins > Scout > Update (or Check
  for updates on the marketplace first). First release delivered through the GitHub marketplace.

## 0.13.0 (2026-11-18)

- The plugin now carries the Scout connector (`.mcp.json`), so installing it adds the connector: users
  only click Connect and sign in with their email. Plugin listing fields: display name, homepage,
  privacy notice and license links.

- Adding a user: Scout says whether the setup email went (service 0.9.0) and what to tell the person if not.
- Billing: owners of paid licenses are given the Stripe customer-portal link to update a card or see invoices.

## 0.12.0 (2026-11-17)

- Users sign in with their work email (service 0.7.0). Owners add and remove their own team from
  Scout: "add Sam Lee, sam@firm.com". New section: Your organization's users.

## 0.11.0 (2026-11-17)

- Profile data (license 8.4, needs service 0.5.0): before ending an analysis or update run, Scout sends
  de-identified ranges and counts with `scout_record_profile`, from what the run read. It never asks
  the user for them. A company opted out by written notice is skipped silently.
- Privilege step wording: who needs an instrument depends on who is doing the work (carried from the
  17 Nov privilege-forms review).

## 0.10.2 (2026-11-17)

- Builder 3.7.2: the advisor's own deliverables placed in the room (last period's update, a request
  letter) are never counted as the company's arrivals. `--ours "Scout Log.csv"` excludes files logged as
  `delivered` (or, in an older log, copied out of the working folder). New run-log action: `delivered`.

## 0.10.1 (2026-11-17)

- Builder 3.7.1, from the first Hammock maintenance run: seeding gives each request line the priority
  and area of the finding it serves (named on the line, citing the document, or named in a typed item's
  `finding_ids`), and flags each finding item whose ask repeats a request line (`W-ASK-OVERLAP`).
- The update marks each item raised this period "(new this period)" and counts them in the summary,
  so a new item is visible even in a period when no documents arrived.

## 0.10.0 (2026-11-17)

- The maintenance run: a periodic Data Room Update rendered from an Open Items Register, never composed
  fresh. Builder 3.7.0 adds:
  - `snapshot-diff`: what changed in the room between two full walks; a moved file is not an arrival.
  - `seed-open-items`: the register seeded from the findings and the request letter the company has,
    or topped up from a prior register without duplicates.
  - `validate-update`, `build-update`, `build-open-items`: rows never deleted, five statuses, a closed
    item shown once, deferred items kept off the update, arrivals checked against the snapshots, only
    this period's work reported as handled, every open item confirmed in the built PDF by its ID and
    text, consecutive periods enforced, and moves paired one to one (a replaced file's old version moved
    aside is a move, not an arrival). Reviewed independently; all thirteen points addressed.

## 0.9.0 (2026-11-17)

- Reviewing a room in place: the contracts and analysis runs can read a data room the company (or a
  seller) built their own way, where it sits, with nothing moved, renamed, created or deleted in it.
  Everything Scout writes goes to the working folder. Available on every license.
- Builder 3.6.0: the contracts record carries `room_mode` (`built` or `in_place`); the findings record's
  `scope.in_place` records how the room is organized and the folder and file counts, and the builder
  refuses a walk that listed fewer folders than it found. The report and the analysis workbook say the
  room was reviewed where it sits.

## 0.8.0 (2026-11-17)

- Builder 3.5.0, from the TDA analysis port:
  - Deal impact is always a likelihood ("may", "would likely", "commonly"); "will", "certainly" and an
    impact with no likelihood at all are refused.
  - Key people: each key employee or contractor's IP assignment and confidentiality, graded by the
    instrument that covers it (standalone agreement, in an employment or contractor agreement,
    handbook acknowledgment only, not located). Anything weak is tied to a finding. Shown on a Key
    people tab in the internal analysis workbook.
  - When every policy of the company's own coverage in the room has ended, current insurance becomes
    an item to finalize and a letter request; a findings request for it must cover those policies.

## 0.7.3 (2026-11-16)

- Builder 3.4.1: a missing attachment's reason reads as part of its own line ("Exhibit B (rates), needed
  for the payments and pricing commitments terms") instead of a semicolon that looked like another
  document in the letter.

## 0.7.2 (2026-11-14)

- Builder 3.4.0: the document request asks for each document once. A findings request that needs a
  document the contracts record already asks for must list it in `covers` (the letter then asks on the
  findings line only), and a register row whose evidence is its agreement's missing attachment must say
  so (`request_same_as`) or ask only for the rest. The builder refuses the repeat.

## 0.7.1 (2026-11-14)

- Builder 3.3.1, from the first Hammock rebuild: every document class can list missing attachments,
  so a stockholders agreement's missing schedule becomes a request instead of a note; a charter filed
  with the state can be recorded as `Filed`, so it no longer asks for proof of signing. A record built
  by 3.3.0 adds `missing_exhibits` to each non-agreement row.

## 0.7.0 (2026-11-14)

- Builder 3.3.0: every tracker row has a document class (Agreement, Governing, Insurance policy,
  Dispute, Filing, Policy, Other) and the company's role from that class's closed list (a lease is
  Landlord or Tenant, a one-way NDA Discloser or Recipient). "Other" needs a note.
- The Contract Tracker gets a tab per class, with the fields that fit it, so a bylaw or a policy is never
  shown against agreement terms. An additional-insured certificate is shown as another party's policy,
  never as the company's own coverage. The company's own documents are named for the company.
- Records built by builder 3.2.0 need `document_class` and a role from the new list; the contracts run
  describes the migration.

## 0.6.0 (2026-11-14)

- Two parent folders, set up once per licensee: `[Prefix] - Data Rooms` for the rooms and
  `[Prefix] - Internal WF/Client Files/[Name] - WF` for each company's working folder, prefix `TDA` or
  `Scout`. Companies set up before keep their folders where they are.
- `Scout settings/defaults.json` is now specified: parents, storage, retention policy, naming,
  counterparty obligations, contact, send-to and `always_cc`. Each company can add or replace the copies
  on its emails, asked once at room setup.
- One brand file: `brand.json` is the firm's; every build takes `Drafts/build-brand.json`, written from it.
  Its `white_label` comes from `scout_whoami` (service 0.4.5), never from a user's request.
- Builder 3.2.0: `check-run` reconciles a filing run's counts against its run log before the run ends,
  and refuses a count the log does not support. Scout sends the line it prints.
- ADVOS storage: ShareFile through the ADVOS Filing Service, with both run records.
- The builder key is available on every license, since every run needs the builder. The assessment step
  is offered only when the license includes it.

## 0.5.0 (2026-11-11)

- Intake: builder 3.1.0 builds the intake package under the licensee's brand: the Due Diligence
  Request List (163 requests, self-scoring), the Data Room Categories page, the Deep-Dive Assessment
  Guide for the company, and the interviewer's outline for the licensee's team. The request list, guide
  and categories carry "© ADVOS Pro LLC. Used under license." on every license; white-label drops the TDA
  mark and method credit, not the notice. Scout drafts the cover
  email. The builder key is now available before privilege is recorded, so the package can go out first.
- The assessment conversation: the licensee's team runs and records it; Scout reads the full transcript
  and the company's request-list responses into management's account, which the analysis tests.

## 0.4.0 (2026-11-11)

- Real names by default on the licensee's side, with codenames or both by choice; a company log in
  Scout settings ties each codename to its real name (the service still sees codenames only).
- Builder 3.0.0, from the first round of client-deliverable feedback:
  - Every deliverable says it does not purport to identify every potential issue.
  - Report: nine sections, with "Confirmed by the documents" on its own and "Missing & Open Items";
    a bold action title on every finding; personal-information documents set aside for a person to
    review, never called irrelevant; no stranded headings or half-empty pages.
  - Letter: a contact for questions and how to send documents; plain wording for every request; terms
    an agreement incorporates fold into the missing exhibit that holds them, so nothing is asked twice.
  - Tracker: one word per meaning ("Not addressed", "No", "No obligation").
  - Register: optional counterparty obligations (what others owe the company), by election, with
    coverage on both sides; an opted-out register says so.
- Records built by builder 2.0.0 need a short migration, which the contracts and analysis runs describe.

## 0.3.0 (2026-11-08)

- Builder 2.0.0: the data room analysis. One findings record builds the client Findings &
  Recommendations report (PDF, fixed eight sections), the internal analysis workbook and a request
  letter (or, for a target, a diligence request list). It refuses a finding that is unverified or has
  no source, any figure on deal value, legal conclusions, advice on whether to do the deal, accusatory
  wording, file names or internal wording in anything the company reads, the product's name, and, in
  a target report, "your". IDs (H1, M1, L1) are the same in every deliverable.
- The Contract Tracker groups each counterparty's agreements in one band and keeps the counterparty
  and agreement in view while scrolling.
- Needs the matching scout--builder-key and the new analysis pieces, published with this release.

## 0.2.2 (2026-11-08)

- Builder 1.3.0: every sheet's footer leads with "Prepared by [firm]", with the method credit beside
  it in small type. The TDA mark moves to the top right of the first tab, apart from the firm's logo.
  The tracker's How to read no longer lists OCR as a way signatures are confirmed. Needs the matching
  scout--builder-key, published with this release.

## 0.2.1 (2026-11-08)

- Builder 1.2.0: refuses a typed item to finalize about an agreement already in the tracker, since
  the tracker derives those items itself and the typed one would appear twice (first Hammock build
  listed three items twice). Needs the matching scout--builder-key, published with this release.

## 0.2.0 (2026-10-28)

- Contracts: the plugin carries Scout's contracts builder, locked, and a small loader. Each run fetches
  the key from the service (scout--builder-key), so the builder runs only for a licensee holding the
  contracts or data room module. It validates the source record and builds the Contract Tracker and,
  with the contracts module, the Contract Obligations Register, refusing to build from anything
  incomplete or misquoted. Ships the TDA mark for the co-branded workbooks.

## 0.1.5 (2026-10-22)

- Codename first: when the user asks Scout to take on a company, Scout settles the codename before
  anything else. It asks whether they already use one and offers to pick one; if they have none, it
  proposes a neutral two-word name. A real company name in the chat is expected and no cause for a
  warning; it simply never goes to Scout's service.

## 0.1.4 (2026-10-22)

- Every run records the plugin version (sent with scout_start_run). Feedback must state the Scout
  version running when the issue occurred, from the run itself via scout_run_info, plus the current
  version; Scout will not offer to submit a report without it. Needs service 0.3.2.

## 0.1.3 (2026-10-22)

- Feedback now goes to the ADVOS Wrike feedback form, as for Andy, Addie and CAM. Scout shows the exact
  text (with the name and email it will enter) and submits only after a yes; the user ticks the
  CAPTCHA; copy-paste fallback if the browser is unavailable. Plugin and service versions are required
  in every report.

## 0.1.2 (2026-10-22)

- Feedback: Scout asks for feedback when a run ends (at most weekly, per the service), and offers it
  after a refused step or when the user is frustrated. It shows the exact text and sends only after
  the user approves; never with company or document names.

## 0.1.1 (2026-10-15)

- After adding a company, Scout starts an intake run and fetches the privilege step from the
  service, which picks the form for the company's lens and walks the signing through.

## 0.1.0 (2026-10-14)

- First release: thin loader. Checks in with the Scout service every session, tracks companies and
  runs, fetches method one step at a time, stops if the service is unreachable.
