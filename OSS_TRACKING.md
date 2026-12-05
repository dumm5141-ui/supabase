# OSS contribution tracking

Upstream: https://github.com/supabase/supabase

Tracking only; never merge this branch or base contribution PRs on it.

## Rules
- Verify upstream contribution and AI policies, instructions, PR template, CI and historical rejected PRs. Disclose AI assistance truthfully; respect assignment and approval rules.
- Select open, unassigned issues regardless of author association, without active competing PRs or claimed work; check timelines, comments, linked PRs and current code. Recheck before submission.
- One active upstream PR per organization. Independently base fixes on current upstream target; no stacked PRs. Minimal cohesive change with regression tests, no unrelated refactoring.
- Reproduce, run relevant tests and check fork CI without adding secrets. Record exact SHAs, commands, results and limitations. Do not claim unrun checks passed or submit if validation cannot be established.
- Review diff for scope, compatibility, style, test quality and security. Leave approval/merge to maintainers. Monitor own PR comments and CI and address substantive feedback; do not spam.
- Record issue selection, exclusions, PR links, reviews, CI, blockers and next steps here; no secrets or private details. Pursue an interview through appropriate hiring channels after accepted work.

## Log
- 2026-12-04: Upstream parent verified; tracking initialized. No new contribution submitted.

## 2026-12-04 — initial screening
- First page of open issues/PRs and first 100 open unassigned issue search results contained no confirmed maintainer/member-authored candidates. Continue paging and review repository policies before any fix.
- No implementation or PR submitted; initial scan only.

## 2026-12-04 — follow-up screening
- Screened all 145 unassigned open bug-labelled issues, none MEMBER/OWNER/COLLABORATOR. General open unassigned results page 3 yielded #22054 (AWS SES docs), which is already claimed with linked PRs #22096 and #44468. Exclude; page 4 still needs screening.

## 2026-12-04 — revised workflow
- User removed the maintainer-authorship eligibility restriction; all issue authors may qualify. Repository-specific approval, no duplicate/claimed work, independent PR base, tests and CI gates remain unchanged.
- The hourly schedule is read-only PR status notification; no repository writes, implementation, CI triggers, reviews or tracking updates from the schedule. Implementation, validation and PR creation are separate interactive work.

## 2026-12-04 — continuation
- Cycles 7–12: #53112/#54151/#53764/#53124/#53106/#50108 have fixes #53113/#54152/#53765/#53125/#53108/#50109. #36255/#34214/#31116 have related PRs #36493/#46167/#49126. Docs #49577/#45347/#36303/#50627/#51205 already have related implementations. #37841 is labelled external PostgREST; #37848 is open, no assignees/comments and no related PR surfaced in number search, but hosted authentication repro is not established. No source changes.

## 2026-12-04 — cycle 13: #37848 validation
- Current EdgeFunctionTesterSheet.tsx prefers publishable key to legacy anon; buildEdgeFunctionTestHeaders deliberately never generates Authorization, preserves explicit custom headers, and merges case-insensitively. Related PRs #47159 and #49650 surfaced. The source blob 52759fe1a141aef7cc21dc8f548f22dc739325b1 was copied locally, git hash-object verified exact match, then Node 22.16.0 --experimental-strip-types --test ran four standalone tests: publishable key uses apikey only, legacy fallback not bearer, explicit Authorization preserved, case-insensitive override. 4/4 passed. This is isolated helper validation, not full Studio/hosted JWT end-to-end proof. Hosted endpoint source was not found at attempted paths; clone DNS still blocked. Do not submit duplicate fix. No upstream PR.

## 2026-12-04 — cycle 22
- Remaining zero-comment docs and unlabeled reports screened: #54261→#54262, #54095→#54096, #53733→#53734, #53731→#53732, #53669→#53789, #39233→#39234/#44461, #38476→#38682, #52582→#52584, #54591→#54592, #54580→#54581, #54449→#54453, #54370→#54415, #54209→#54210, #54401→#54402, #51916→#52527/#51999/#51920, #49688→#49689/#49730/#50874, #53634→#53664/#54173. Related PRs identified; not all states verified. Avoid duplicate work. #54579 hosted Edge Function body limits explicitly removed in 2024 as inaccurate; authoritative platform limits needed, do not infer from self-hosted runtime. No patch or contribution PR.

## 2026-12-04 — cycle 45: independent candidate screening while Optics CI runs
- #53783 table-editor saves dropping concurrent edits: linked PR #53784 verified open; exclude as duplicate.
- #54180 self-hosted demo API keys expiration: PR #54181 verified closed unmerged, maintainer explicitly said none of the .env.example credentials should be used as-is. Do not resubmit key-extension approach. An alternative setup-documentation improvement would require review of current setup guidance and prior work before proposing.
- #54451 type mapping and per-schema generation: no linked PR in issue timeline; issue combines several type-generator API design requests and references a separate SDK repository; defer until scope and ownership are established. No code changes.
- #54597 migration overlap documentation: do not rely on unverified internal references supplied by issue text; independently verify public source before considering. No external access or issue/PR interaction.
- Optics cache PR #3 corrected head 840e06c23df435c5a914f56acb31d5e3ee91bb09 CI 47307963043 snapshot 7 passed, 2 pending, 1 skipped. Work performed interactively, not notification automation.

## 2026-12-04 — cycles 72–73: rotation
- Duplicate PRs identified: #53652→#53653, #53103→#53104, #53140→#53141, #52995→#52996/#53051, #49776→#49777/#49791/#50037, #53548→#53549, #52604→#54468/#52605/#52701, #51879→#51883/#51896. PR states not all verified. Storage fix #54468 explicitly depends on SDK release. Avoid duplicate implementations; no source changes or upstream PR.
- Secondary search rate limit interrupted cycle 72; subsequent interactive search recovered in cycle 73.

## 2026-12-04 — cycle 84
- Cycle 84: #54591 has open #54592 with rollover tests; also confirmed open #54210, #53793, #53125, #53176, #53108, #54152, #54402. Excluded duplicate work. No source changes.

## 2026-12-04 — cycle 96
- #37848 excluded: merged #49650 (2026-08-31) addresses legacy default Authorization, manual header override and publishable apikey; earlier #47159 closed unmerged. Current EdgeFunctionTesterSheet.tsx uses buildEdgeFunctionTestHeaders with clientApiKey and custom headers; routes/api/edge-functions/test.ts forwards supplied headers without generated auth. Existing helper Vitest coverage includes six cases. Independently copied current helper into /tmp/oss-cycle96.BsS8fh/headers.ts, compiled with tsc --strict --target ES2022 --module commonjs, ran node --test: 6 passed, 0 failed; publishable apikey only, no default authorization even with synthetic legacy key, explicit authorization retained, case-insensitive override via Headers, missing key omitted, incomplete rows ignored. Isolated helper only, not Studio/browser/hosted gateway or JWT verification end-to-end. pnpm not on PATH. #50108 has open #50109; #36255 related #36493; #37841 likely PostgREST server ownership, no exact PR found; #34139 no exact PR found, ownership unverified. No production changes or upstream PR. Automation unchanged.

## 2026-12-05 — interactive duplicate and merged-fix verification
- #54647 has open #54648/#54649; #53341 has open #53347/#53678/#53394; #54009 has open #54016; #53813 has open #53818; #52682 has open #52684. Exclude duplicate contributions. #52722: #52776 closed as duplicate of #52725; #52725 closed after #53229, independently confirmed merged. Current apps/studio/lib/api/self-hosted/functions/fileSystemStore.ts copied locally and git hash-object exactly matched 71f93b51e99b22d8a748c1e48a131303ddaaf78b. Executed actual source transpiled using TypeScript transpileModule and Node v22.16.0 with real temporary filesystem fixtures: 12/12 passed (missing/unset folder, ENOTDIR propagation, valid function listing/metadata, recursive files, main exclusion, out-of-root path, missing slug ENOENT). Type-only import elided; no full Studio Vitest or typecheck, no hosted runtime. No source changes or new PR. GitHub direct clone DNS failure remains.

## 2026-12-05 — additional interactive duplicate screening
- Search results confirmed open competing PRs for #54641→#54642, #54614→#54615, #54585→#54529, #54582→#54587, #54547→#54548, #54504→#54505, #54455→#54456. Exclude duplicate work; no code or test run in this repository this cycle.

## 2026-12-05 — #54670 KB federated troubleshooting extension
- Verified direct parent supabase/supabase, upstream master 9140cc71a49e5d90fd83ce740655bb5c661ec2ff, issue open/unassigned, exact PR search empty; timeline references merged #52713; #53951 touches unrelated redirect section of AGENTS.md. Source confirms fetcher writes .mdx, Astro MDX pipeline renders callouts, content collection accepts md/mdx, shared sync reader filters .mdx. Reviewed CONTRIBUTING and docs skills. Single inaccurate bullet replaced with current behavior; no code changes. Clean candidate 980e14141a422fc0e1944bb2833caa62fcba2893 branch validation/54670-kb-mdx; one ahead zero behind pinned master, one file one added/one removed line.
- Fork-only diagnostic #1 https://github.com/dumm5141-ui/supabase/pull/1 head d50227a324583d7a99079e4302b2e7ad23b28c5f on validation/54670-kb-mdx-ci, base candidate. Copies upstream KB tests workflow with GitHub-hosted runner replacing Blacksmith, pinned SHA checkout, changed-file oxfmt check, existing KB test command. No extra secrets or product workflow changes. Never merge diagnostic PR. CI status at inspection: {"workflow_runs":[{"id":47494534491,"name":"Run Braintrust evals","status":"in_progress","conclusion":null,"run_number":1,"jobs_url":"https://api.github.com/repos/dumm5141-ui/supabase/actions/runs/47494534491/jobs","logs_url":"https://api.github.com/repos/dumm5141-ui/supabase/actions/runs/47494534491/logs","workflow_id":440602534},{"id":47494534474,"name":"reviewdog","status":"queued","conclusion":null,"run_number":1,"jobs_url":"https://api.github.com/repos/dumm5141-ui/supabase/actions/runs/47494534474/jobs","logs_url":"https://api.github.com/repos/dumm5141-ui/supabase/actions/runs/47494534474/logs","workflow_id":440602530},{"id":47494534467,"name":"Selfhosted Studio E2E Tests","status":"queued","conclusion":null,"run_number":1,"jobs_url":"https://api.github.com/repos/dumm5141-ui/supabase/actions/runs/47494534467/jobs","logs_url":"https://api.github.com/repos/dumm5141-ui/supabase/actions/runs/47494534467/logs","workflow_id":441784053},{"id":47494534570,"name":"KB documentation validation (fork only)","status":"in_progress","conclusion":null,"run_number":1,"jobs_url":"https://api.github.com/repos/dumm5141-ui/supabase/actions/runs/47494534570/jobs","logs_url":"https://api.github.com/repos/dumm5141-ui/supabase/actions/runs/47494534570/logs","workflow_id":441784059},{"id":47494534479,"name":"Verify production API types","status":"completed","conclusion":"success","run_number":1,"jobs_url":"https://api.github.com/repos/dumm5141-ui/supabase/actions/runs/47494534479/jobs","logs_url":"https://api.github.com/repos/dumm5141-ui/supabase/actions/runs/47494534479/logs","workflow_id":441784054},{"id":47494534533,"name":"Validate pull request","status":"completed","conclusion":"success","run_number":1,"jobs_url":"https://api.github.com/repos/dumm5141-ui/supabase/actions/runs/47494534533/jobs","logs_url":"https://api.github.com/repos/dumm5141-ui/supabase/actions/runs/47494534533/logs","workflow_id":441784057}]}. Full root npm run build and full pnpm format:check not performed; federated content needs private upstream credentials. No claim of successful CI yet. No upstream PR or scheduled engineering. Next: inspect actual run and job results; verify current upstream and competitor search before submission; disclose preflight limits.
