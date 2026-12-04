---
title: Graph and SQL Cookbook and ITRSS Operations History - Plan
type: docs
date: 2026-12-04
topic: graph-sql-cookbook-and-ops-history
artifact_contract: ce-unified-plan/v1
artifact_readiness: implementation-ready
product_contract_source: ce-plan-bootstrap
execution: code
---

# Graph and SQL Cookbook and ITRSS Operations History - Plan

**Target repos:** this repository (EntraSource, public) for U1-U4; the private `itrss-policies` repository (local clone `CILogon2/repositories/itrss-policies`, outside this repo) for U5-U6. Paths below are relative to the repository named in each unit.

## Goal Capsule

- **Objective:** A colleague learning to support the ITRSS Registry can check Entra, the plugin's stored data, and the sync job by hand, and knows the deployment's past incidents, without the plugin author's raw notes.
- **Means:** Distill the author's private design notes into a new cookbook page in the EntraSource docs, small corrections to existing EntraSource pages, and a new operations page in `itrss-policies` (KTD1, KTD2).
- **Product authority:** The plugin author decides scope and accepts the docs. Requirements win on what the docs say; KTDs win on how they are written.
- **Execution profile:** Documentation only, two repositories. No PHP, schema, or view changes.
- **Stop conditions:** Stop and report if a recipe cannot be checked against current code, the existing docs, or Microsoft's Graph v1.0 reference for a read-only call covered by the granted permissions, if a fact needed from the raw notes is a secret or personal data with no safe placeholder, or if a change would require editing plugin code.
- **Who finishes:** The implementing agent edits and commits locally on a feature branch in each repository. It does not push. For EntraSource the developer may later ask for the `bot` shipping flow in `CLAUDE.md`; for `itrss-policies` the developer pushes.
- **Open blockers:** None.

---

## Product Contract

### Summary

Add a Graph and SQL cookbook page to the EntraSource docs and link each troubleshooting step that needs a hands-on check to the matching recipe. Correct the Entra contract's guessed Graph permissions with the permissions Missouri actually granted. Add an operations page to `itrss-policies` that holds the deployment's hostnames, hands-on Registry checks, and a dated history of two incidents.

### Problem Frame

The plugin author kept a 1,470-line private note while learning Microsoft Graph and building EntraSource. The note holds the only record of how to query Entra by hand, which Graph permissions were granted, and how two production incidents happened and were repaired. It also holds live client secrets, REST passwords, tokens, and personal data, so it cannot be shared. The existing EntraSource docs explain why the plugin behaves as it does but contain no runnable checks, so a new support person can follow the troubleshooting chain but cannot test its first link ("is the user in the Entra group right now?"). Much of the rest of the note is already documented elsewhere: the campus-code table in the ItrsseppnAssigner docs, the OIDC sub derivation in the ItrsscilogonAssigner docs, and the CO's configuration in `ITRSS-Solution-Architecture.md`.

### Actors

- A1. Support colleague: new to the deployment; has shell, database, and container access on TEST and PROD.
- A2. Plugin author: reviews and accepts the docs.

### Requirements

**EntraSource cookbook (public)**
- R1. A cookbook page gives copyable Microsoft Graph recipes for: getting an app-only token with the values in the Registry's OAuth2 Server record; checking which permissions the token carries; looking up a user by UPN, object id, or mail with the extension properties; finding a group by mailNickname; listing source groups with their gidNumber; listing a group's transitive user members; listing a user's transitive group memberships; telling whether an object id is a user or a group; and following `@odata.nextLink` paging.
- R2. The cookbook gives read-only SQL checks against the plugin's tables for: the stored source groups, a user's stored record and memberships, the configured extension properties, and when the last full inventory started.
- R3. The cookbook shows how to run the Registry sync job by hand for one OIS and for one source record, labeled as a Registry change rather than a check, with the run times observed in January 2025, dated.
- R4. Each `troubleshooting.md` step that asks the reader to check Entra or the plugin's stored data links to the recipe that performs the check.

**EntraSource corrections (public)**
- R5. `entra-contract.md` states the Graph application permissions Missouri granted, dated by a current check, replacing the inferred ones, and records that the original request did not include `Group.Read.All`.
- R6. The design reasons not yet stated are added where they belong: why the plugin does not use Graph delta queries, and why only user objects are kept from transitive membership.

**itrss-policies (private)**
- R7. An operations page lists the TEST, PROD, and DEV Registry hostnames and where the sync job and database are reached, and gives hands-on Registry checks (Core API person lookup by identifier, CO Group member listing) with placeholder credentials.
- R8. The operations page carries a dated history of the `@missou.edu` ePPN incident (cause, detection queries, repair approach) and of the expunged Org Identity that was not recreated (cause, the manual fix, and its status in the fork).
- R9. The "Registry configuration" section of `ITRSS-Solution-Architecture.md` gains the setup facts it lacks: the OAuth2 and HTTP Server records the EntraSource OIS needs, and the UnixCluster localization override.
- R10. The two repositories link to each other: the cookbook to the operations page, and the operations page to the cookbook and to the Assigner docs that already own the campus and OIDC sub material.

**Sensitivity (both repos)**
- R11. No secret, token, authorization code, delta or skip token, eptid, personal userinfo, real user object id, or person's name appears in either repository; tenant and client ids appear only as placeholders.
- R12. The EntraSource docs contain no hostnames and no Missouri Pipeline or provisioner configuration names (its `CLAUDE.md` rule); real hostnames appear only in `itrss-policies`.

### Scope Boundaries

- The campus-code table, the `N` code, and the OIDC sub derivation are linked, not rewritten; their owners are the ItrsseppnAssigner and ItrsscilogonAssigner docs.
- The CO's end-state configuration in `ITRSS-Solution-Architecture.md` is not restated; R9 adds only what it lacks.
- Excluded from both repos: meeting notes (enrollment flow and COU discussions, FERPA), the Pipeline-alternative design brainstorming, and the OA4MP dbService experiments.
- No change to plugin code, Registry code, or the Registry fork.

#### Deferred to Follow-Up Work

- Redacting the raw Obsidian note and rotating any credential in it that is still valid: the developer's decision, outside both repositories.
- Porting the second `commit()` in `createOrgIdentity()` into the `cilogon/comanage-registry` fork, if the incident analysis shows it is still needed.

### Sources

- Raw note (private, not in any repo): `Documents/Obsidian/CILogon/Missouri/Missouri Design Raw Notes.md`.
- Existing pages this plan extends: `docs/troubleshooting.md`, `docs/entra-contract.md` (Graph call table and "Permissions for each call"), `docs/configuration.md`, `docs/assumptions-and-gaps.md`, `README.md`; in `itrss-policies`: `ITRSS-Solution-Architecture.md`, `README.md`.
- Owners of material linked instead of rewritten: `ItrsseppnAssigner/docs/README.md` ("The N campus code"), `ItrsscilogonAssigner/docs/README.md` ("Eppns requested, and OIDC sub values to expect").

---

## Planning Contract

### Key Technical Decisions

- KTD1. **Fold into existing docs, adding one new page per repository.** The cookbook is a new page because no existing page owns runnable checks; troubleshooting steps link to its anchors rather than embedding queries, so each query exists once. (session-settled: user-directed — chosen over a standalone summary and over embedding queries in each checklist step: one place per fact, links from where the reader is.)
- KTD2. **Split by owner.** Plugin facts go in EntraSource; deployment facts (hostnames, incidents, Registry setup) go in `itrss-policies`. (session-settled: user-directed — chosen over putting everything in EntraSource: each fact lives with what it describes, and deployment specifics stay private.)
- KTD3. **The public repo's `CLAUDE.md` overrides the brainstorm's hostname allowance.** The brainstorm allowed hostnames in EntraSource; the repo forbids them. The extension ID, campus codes, and the `rss-` group naming pattern stay allowed. (session-settled: user-approved — chosen over the brainstorm's middle-ground hostname allowance: the repo rule is explicit and the repo is public.)
- KTD4. **Recipes use placeholders and keep secrets off the command line.** Tenant id, client id, and client secret come from the Registry's OAuth2 Server record into shell variables (`TENANT`, `CLIENT_ID`, `CLIENT_SECRET`); recipes never show a value. Secrets are read with `read -rs`, never assigned inline, and reach `curl` through stdin or a mode-600 file rather than argv; tokens go only into a shell variable; "before you start" says to `unset` them when done. The same applies to the Core API password in U5. Example identifiers are shaped placeholders such as `<user-object-id>` and `rss-<name>`.
- KTD5. **Verify, then date.** Recipes are checked against the Graph call table in `entra-contract.md` and current code; anything only the raw note can attest (granted permissions, run times, incidents) carries "as of <month year>". (session-settled: user-directed — chosen over asking the author item by item: checkable claims get checked, the rest is dated.)
- KTD6. **Permissions come from a checked grant, not inference.** The raw note records the approval of `User.Read.All` and `GroupMember.Read.All` and a decoded token whose `roles` claim lists exactly those two (September 2024); the group list (call 1) worked with that grant. Because the grant is live-checkable, the author runs the cookbook's token-decode recipe (or reads the app registration) before U3 lands, and the page dates the grant to that check. If no current check is possible, the page gives the September 2024 grant with that date and keeps a "confirm against the app registration" pointer.
- KTD7. **A separate operations page in `itrss-policies`, not a longer architecture page.** `ITRSS-Solution-Architecture.md` explains how the system fits together; how-to checks and incident history are a different reader task. Only configuration facts (R9) go into the architecture page.
- KTD8. **The missing-commit fix is recorded as history with its fork status.** The `cilogon/comanage-registry` `main` branch has a single `commit()` after `executePipeline()` in `OrgIdentitySource::createOrgIdentity()`; the page says the second commit was a manual PROD fix and is not in the fork's `main`.

### Assumptions

- The recipe for running the sync job uses the CoreJob Sync parameters in the fork (`ois_id`, `source_key`, `force`); the exact shell flags and the meaning of `-s` are confirmed against the Registry job shell during U1.
- The January 2025 run times (about 22 minutes for about 3,000 users and 770 groups) are history; PROD counts have grown since.

---

## Implementation Units

### U1. Cookbook page

- **Goal:** A new `docs/cookbook.md` with the Graph, SQL, and sync-job recipes, indexed from `README.md`.
- **Requirements:** R1, R2, R3, R11, R12; KTD1, KTD4, KTD5.
- **Dependencies:** None.
- **Files:** `docs/cookbook.md` (new), `README.md`, `CLAUDE.md` (add the cookbook to the "keep each fact on the page that owns it" list).
- **Approach:**
  - Sections: before you start (where the OAuth2 Server record's values are; token lifetime of about an hour); token and permissions; users; groups; membership; user or group; paging; stored data (SQL); running the sync job.
  - Each recipe states what it answers, the command, and how to read the result, in the voice and audience of the existing pages.
  - Graph recipes mirror the calls in the `entra-contract.md` call table (same paths, `$select`, `$top=999`, `ConsistencyLevel: eventual` only where Graph requires it) and link to that table instead of re-explaining permissions.
  - The group gidNumber extension name comes from `docs/assumptions-and-gaps.md`, where it is already public. User extension property names are not hard-coded: recipes show them as `<user-extension-property>` placeholders and point to the R2 SQL recipe and `docs/configuration.md` for the configured names.
  - SQL uses the `cm_` table prefix and the tables in `Config/Schema/schema.xml`; queries are read-only.
  - The single-record sync uses the Entra object id as the source key.
  - Each sync recipe states that it writes to the Registry (creates or updates the Org Identity, runs the Pipeline, and can provision), says to try it on TEST first, and names all four SyncJob parameters (`ois_id`, `source_key`, `force`, `reference_id`), noting that the recipe does not use `reference_id`.
  - Link to the `itrss-policies` operations page for hostnames, in the same private-repo style as the README's architecture link.
- **Patterns to follow:** The heading style and "This page is for CILogon staff who..." opening of `docs/troubleshooting.md`; function citation by name, not line number (`CLAUDE.md`).
- **Test scenarios:**
  - Each Graph recipe matches a row in the `entra-contract.md` call table, or is a documented read-only Graph call covered by the granted permissions.
  - Every SQL query names columns that exist in `Config/Schema/schema.xml`.
  - Sensitivity scan: no `eyJ`-prefixed token, no `~8Q~`-style secret, no GUID other than placeholders, no hostname, no person's name.
- **Verification:** The page renders on GitHub, every internal anchor resolves, and the sensitivity scan finds nothing.

### U2. Troubleshooting links

- **Goal:** Each troubleshooting step that asks for a hands-on check links to its cookbook recipe.
- **Requirements:** R4.
- **Dependencies:** U1.
- **Files:** `docs/troubleshooting.md`.
- **Approach:** Add a short "Check: [recipe](cookbook.md#...)" line to the steps that check Entra membership, the source group filter, retrieve for one user, the stored `memberOf`, the stored gidNumber, and when the last full inventory started. Leave the reasoning text unchanged.
- **Test scenarios:** Each added link resolves to an existing heading in `docs/cookbook.md`; no step gains a pasted query.
- **Verification:** A reader can go from each of the three checklists to a runnable check without leaving the chain.

### U3. Entra contract corrections

- **Goal:** The permissions are recorded rather than inferred, and the two missing design reasons are stated.
- **Requirements:** R5, R6; KTD6.
- **Dependencies:** U1 (links to the token-decode recipe).
- **Files:** `docs/entra-contract.md`, and `docs/assumptions-and-gaps.md` if an inferred-permissions caveat appears there.
- **Approach:**
  - Replace the per-call "inferred" permissions and the summary line with the granted set, dated per KTD6, note that the original request did not include `Group.Read.All`, and point to the recipe for re-checking.
  - Under "Membership is transitive", add the reason only user objects are kept: a nested group's object id taken as a member made a sync fail with "Backend did not provide a valid Primary Name" (January 2025).
  - Add that Graph documents no delta query for transitive membership, so every inventory reads full memberships.
- **Test scenarios:** No "inferred" permission statement remains that contradicts the granted set; the Microsoft reference links still in the table remain valid.
- **Verification:** The permissions section reads as fact with a date, and the cookbook link resolves.

### U4. EntraSource sensitivity and link pass

- **Goal:** The EntraSource changes satisfy R11 and R12 before commit.
- **Requirements:** R11, R12.
- **Dependencies:** U1, U2, U3.
- **Files:** All files changed in U1-U3.
- **Approach:** Run the literal-value scan (Verification Contract). Scan the diff for the known secret and token shapes, GUIDs, hostnames (`umsystem.edu`, `missouri.edu` hosts, `cilogon-sandbox`), people's names from the raw note, and Missouri Pipeline or provisioner names. Check every relative link and anchor. Commit on a feature branch with a `docs:` message; do not push.
- **Test expectation:** none -- review gate; the checks are the scans above.
- **Verification:** The scans find nothing and the branch holds one coherent docs commit.

### U5. itrss-policies operations page

- **Goal:** A new `ITRSS-Operations.md` with hostnames, hands-on Registry checks, and dated incident history, indexed from `README.md` and linked from the architecture page.
- **Requirements:** R7, R8, R10, R11; KTD2, KTD7, KTD8.
- **Dependencies:** U1 (link target).
- **Files:** `ITRSS-Operations.md` (new), `README.md`, `ITRSS-Solution-Architecture.md` (one link near "Registry configuration").
- **Approach:**
  - Environments: TEST, PROD, and DEV Registry hostnames, where the sync job is run and the database is reached in each, CO ID, and the OIS ids as of writing, marked with the date read.
  - Registry checks: Core API lookup of a CO Person by identifier and the CO Group members listing, with `<api-user>` and `<api-password>` placeholders; a pointer to the EntraSource cookbook for Graph and plugin-table checks.
  - History, `@missou.edu` (January 2025): ePPNs with the misspelled scope were created in the CILogon user database by the first Entra-driven run; no Registry identifier carried it; the detection queries and the repair approach (merge into an existing `@mizzou.edu` row, otherwise rewrite the scope; stop the job first and fix the scope before restarting). Omit the row counts.
  - History, expunged Org Identity not recreated: an email-matched enrollment left the CO Person Pending Confirmation; after expunge, sync did not recreate the Org Identity because the create rolled back; a second `commit()` after `executePipeline()` in `createOrgIdentity()` fixed it on PROD; the fork's `main` does not contain it (KTD8). Link the existing email-matching assumption in the architecture page rather than restating it.
  - Link to the ItrsseppnAssigner and ItrsscilogonAssigner docs for campus and OIDC sub material.
- **Test scenarios:**
  - No credential, token, or person's name; hostnames present only here.
  - Each history entry has a date and says what is known now versus then.
- **Verification:** The page renders, links resolve, and the sensitivity scan finds nothing beyond allowed hostnames.

### U6. Architecture page setup facts

- **Goal:** "Registry configuration" lists the server records and localization override the CO needs.
- **Requirements:** R9.
- **Dependencies:** None.
- **Files:** `ITRSS-Solution-Architecture.md`.
- **Approach:** Add the OAuth2 Server record (client credentials grant, Graph `.default` scope, token URL shape with a tenant placeholder) and the HTTP Server record (Graph v1.0 base URL, bearer authentication), each marked as read on a date. Add the UnixCluster localization override that names a new personal group after the account (`pl.unixcluster.fd.co_group_id.new.name` = `%1$s`, `en_US`). Note that extension properties are managed in the plugin's UI, linking `configuration.md`.
- **Test scenarios:** No client id, tenant id, or secret value appears; the section's existing "Read from the TEST Registry" date convention is followed.
- **Verification:** The section describes every Registry object the EntraSource OIS depends on.

### U7. itrss-policies sensitivity and link pass

- **Goal:** The `itrss-policies` changes satisfy R11 before commit.
- **Requirements:** R11.
- **Dependencies:** U5, U6.
- **Files:** All files changed in U5-U6.
- **Approach:** Mirror U4, with hostnames allowed. Run the literal-value and shape scans on the diff, check links, and commit only the changed files on a feature branch with a `docs:` message. Leave the untracked `docs/` folder untracked; do not push.
- **Test expectation:** none -- review gate; the checks are the Verification Contract scans.
- **Verification:** The scans find nothing beyond allowed hostnames, and `git status` shows `docs/` still untracked.

---

## Verification Contract

| Gate | Applies to | How |
| --- | --- | --- |
| Sensitivity scan (shapes) | U1-U7 | `grep` the diffs for `eyJ`, `~8Q~`, GUID patterns, `client_secret=` with a value, the people's names in the raw note, and (EntraSource only) deployment hostnames and Missouri Pipeline or provisioner names. Zero hits outside placeholders. |
| Sensitivity scan (literal values) | U4, U7 | Write the literal secret values from the raw note (client secrets, REST passwords, tokens, eptids, real object ids) to an untracked file in the session scratchpad, outside both repos; run `grep -F -f <file>` over the staged diff in each repo, expecting zero hits; delete the file. |
| Link check | U1-U7 | Every relative link and `#anchor` resolves in the working tree. Links between the repos are checked against the target file and heading on the other repo's local feature branch; the final report says they resolve only after push and merge. |
| Recipe cross-check | U1, U3 | Each Graph recipe corresponds to the `entra-contract.md` call table or a read-only call the granted permissions cover; each SQL column exists in `Config/Schema/schema.xml`. |
| Code-fact check | U1, U5 | Sync-job flags match the fork's CoreJob `SyncJob::parameterFormat()` and job shell; the `createOrgIdentity()` statement matches the fork's `main`. |
| Optional live check | U1 | With the author's agreement, run the token, user-lookup, and group-member recipes once against TEST. |

There is no automated test suite (`CLAUDE.md`); no PHP changes, so `php -l` does not apply.

## Definition of Done

- The cookbook, troubleshooting links, and Entra contract corrections are committed on a feature branch in EntraSource; nothing is pushed.
- The operations page and architecture additions are committed on a feature branch in `itrss-policies`; nothing is pushed, and the untracked `docs/` folder there is left untouched.
- Every gate in the Verification Contract passes.
- No content from the excluded categories (Scope Boundaries) appears in either repo, and no abandoned drafts remain in either working tree.
