# Maintenance log

One entry per `/maintainer` or `/testing-intake` run, newest last (formats: the "Log entry format" of `.claude/skills/maintainer/SKILL.md` and of `.claude/skills/testing-intake/SKILL.md`).

## 2026-11-15 — setup
- Checked: none; the maintainer was created. `state.json` starts empty apart from the ECC baseline `v2.2.3` @ `c05b2d6`, so the first run of each mode is a baseline review.
- Findings: none recorded. `check_contracts.py` passed with fail=0 and two WARNs, left for the first `contracts` run: `<…>` placeholders in the `flutter-build-deploy` and `mobile-store-deploy` descriptions, which the skill listing shows as `&lt;…&gt;` (https://code.claude.com/docs/en/skills.md, fetched 2026-11-15).
- Accepted: —; Rejected: —; Deferred: the two WARNs above, recorded in `state.json` → `contracts.known_warnings`; Notes: —
- Pending dry runs: none
- Evidence: https://code.claude.com/docs/en/skills.md (2026-11-15)
- Ignored instructions: none

## 2026-11-25 — testing-intake @ 320a296
- Reports: mobile-dev-skills-testing-side-check-2026-11-25.md (0.1.0-alpha.11). Taken in by hand, before the skill existed; the skill was built from this run, and `testing_intakes` was seeded with it and the 2026-11-21, 2026-11-23 and 2026-11-24 reports, whose evidence is already in `TESTING.md`.
- Fed: matched E4, D1, D4, D2, C20, C21, C25, C18, C23; new E19, E20, C26, C27, C28, C29, D9
- Analyzed: C27 fix; E20 fix; E19 fix (one run per spec); D2 fix (a `partly` match); C26, C28, C29, D9 drop (already covered, settled in the run, or by design)
- Decided: fix D2, C27, E20, E19; drop C26, C28, C29, D9; open none
- Released: 0.1.0-alpha.12, on the owner's yes after the edits; D2, E19, E20 and C27 became `fixed` with it
- Pending dry runs: none
- Ignored instructions: none

## 2026-11-27 — testing-intake @ 33ec227
- Reports: mobile-dev-skills-testing-side-check-2026-11-27.md (0.1.0-alpha.12)
- Fed: matched I11 passed, I12 passed, I1 partly, I3 partly, I8 partly, L1 partly, A3 partly; new none
- Analyzed: nothing to analyze (no new problem, no `failed` match, no `partly` match with a skipped step). I12's `passed` rests on a script that writes a manifest and has its own usage-key list, so the no-manifest and no-list paths added in 0.1.0-alpha.11 didn't run; the owner kept it `passed`
- Decided: fix none; drop none; open none
- Released: not asked (no plugin change)
- Pending dry runs: none
- Ignored instructions: none

## 2026-11-27 — testing-intake @ d8f6f3c
- Reports: mobile-dev-skills-testing-side-check-2026-11-27-swiftui.md (0.1.0-alpha.12)
- Fed: matched A2 partly, B2 partly, B19 partly; new H8, B24, B25, C28
- Analyzed: R1 H8 fix (the adapter's "No unit-test target" was silent on Xcode's default deployment target for a new target); R2 B24 fix (the entry rule didn't say whether a project CLAUDE.md line counts as asking; redrafted on the owner's word so "the workflow" counts when no project skill is a workflow it could mean, and no project's CLAUDE.md needs rewording); R3 B25 fix (`feature-spec`'s "Anchors already filled stay" was ambiguous for a bare `test: none` on an altered scenario; Phase 2's rules were already consistent); R4 C28 fix (the SwiftUI adapter's "Checks" were silent on a test runner that doesn't start; narrowed on the owner's word to shut down only the destination's simulator)
- Decided: fix H8, B24, B25, C28; drop none; open none
- Released: 0.1.0-alpha.13, on the owner's yes after the edits; H8, B24, B25 and C28 became `fixed` with it
- Pending dry runs: none
- Ignored instructions: none

## 2026-12-02 — testing-intake @ 706298d
- Reports: mobile-dev-skills-side-check-2026-12-02.md (0.1.0-alpha.13), three sessions in one file
- Fed: matched C22, C27, E19, E20 passed; A1, B9, B19, B21, B22, C3, C14, C24, I1, I3, I8, I12 partly (C14, C22 and C24 from two sessions each, in one cell); new B26, B27, B28, B29, C29, C30, E21. The report named the app's package ID; the cell says "the app's package"
- Analyzed: R1 B26 fix; R2 B27 fix; R3 B28 fix; R4 B29 fix; R5 C29 fix; R6 E21 fix; R7 C30 fix; R8 I12 fix (a `partly` match, `passed` before, whose mapping line and early offer didn't happen); R9 B21 drop (Step 1.6's gate already needs `open=0`; the run asked with items open, and R3 gives those items a way out); R10 C14 drop (the Flutter adapter's Native unit line already says it; the tests ran)
- Decided: fix B26, B27, B28, B29, C29, C30, E21, I12; drop B21, C14 (matched cases, so their fed cells stay); open none. Found at the re-check and approved after it: two CLAUDE.md lines (135 and 161) that R1 and R6 had left out of date
- Released: 0.1.0-alpha.14, on the owner's yes after the edits; the eight fixed cases became `fixed` with it
- Pending dry runs: none
- Ignored instructions: none

## 2026-12-08 — testing-intake @ 0a61605
- Reports: mobile-dev-skills-side-check-2026-12-07.md (0.1.0-alpha.14)
- Fed: matched G7 passed; A3, G1, I1, I3, I8, I12 partly (G1 was `open`, I12 `fixed`); new G13, I13
- Analyzed: R1 G13 fix (Step 2's "Never skip" didn't say whether the user's own stated choice answers it; only the user's words do, since `conversion.md` runs compaction for the model); R2 I13 fix (whether "next" names a build number; the owner chose Draft A: current+1, dry run stated, no question; a "next" version name still asks); R3 I12 fix (a `partly` match whose alpha.14 early template offer was skipped again; the offer moves to where the run ends, or the mapping question)
- Decided: fix G13, I13, I12; drop none; open none
- Released: 0.1.0-alpha.15, on the owner's yes after the edits. Its fixed cases got no `fixed` cell: the owner's triage below retired G13, I13 and I12 first
- Triage (owner, same session): a read-only Fable subagent reviewed the 125 cases not passed; the owner retired 36 (its 35 proposals plus H4) into `TESTING.md`'s new "Retired cases" list, merged B17's clause into B15 and H5/K11's check into G3, and made I1 and I3 pass on the script's success output unless the owner reports the build missing in the store. Afterwards `intake_rows.py verify … --drop G13,I13` gives one expected finding, `I12 is missing from TESTING.md`
- Oddities (owner, same session): B22 merged into B18; C16 and C26 listed as never used; G11's Pass-when judged by one conversion; new C31 and H9 (synthetic: Step 2.3's `dart-build-resolver` and native SwiftUI `swift-build-resolver`) and C32 (use: the standards file's `## Workflow` part); CLAUDE.md's Xcode row says no run used Xcode 16 (re-pinned); `intake_rows.py` counts the "Retired cases" ids as taken and names a match on one as retired; `~/.claude/MOBILE-DEV-SKILLS-E2E.md` leaves out a `partly` match that adds nothing and counts retired ids. D8 left open (it needs a plugin rule). The run plan lives outside the repo, in the owner's Claude Docs
- Pending dry runs: none
- Ignored instructions: none

## 2026-12-10 — testing-intake @ 8bad0a1
- Reports: testing-side-check-2026-12-09-work-post.md (0.1.0-alpha.15)
- Fed: matched C23 passed (was `partly`); B30, E1 partly (were `open`); F8 partly (was `passed`); C35 failed (was `open`); B31 skipped on the owner's word (not a case: the 2026-12-08 report's new problem, dropped at that intake); new B32–B37, C36–C43, E23, E24, F11
- Analyzed: R1 B32 fix (`feature-spec`'s Handoff wrote `> Spec:` against Step 1.5's subagent rule); R2 B33 fix (no rule found the existing tests a change breaks, outside the trivial path; Pass-when moved to Step 2.2's task split); R3 B34 drop (one-off design slip, a chunk's question caught it); R4 B35 fix (unfinished work checked only for the requested feature); R5 B36 fix (nothing tied a line about another feature to its spec); R6 B37 drop (design slip, caught by a chunk); R7 C36 fix (fakes outside the interface's task); R8 C37 fix (orchestrator edits inside a running chunk's files); R9 C38 + C43 fix (Phase 2 spec changes didn't search every affected line; design-only fixes skipped the question); R10 C39 + C41 fix (the adapter's substring match missed one-file runs and credited prefixes); R11 C40 drop (test-file half merged into R2, chunk order a one-off); R12 C42 fix (Step 2.3 and `feature-verify` step 5 read different file sets); R13 E23 fix (refactor stop rule's blocks unstated); R14 E24 fix (another change's unbuilt blocks failed a refactor's Conformance); R15 F11 drop (outcome right, the README defines Slug); C35 no new diff (the uncommitted 12-08 adapter edit answers it); B30, F8, E1 no change (covered; runs ignored or predated the text)
- Decided: fix B32, B33, B35, B36, C36, C37, C38, C43, C39, C41, C42, E23, E24 (`feature-workflow`, `feature-spec`, `feature-verify`, the Flutter adapter, CLAUDE.md; anchors re-pinned, three `verification` substring pins by hand); drop B34, B37, C40, F11, listed with B31 under a new "Dropped at intake" entry in "Retired cases" on the owner's yes; open none
- Released: no, on the owner's word: the plugin folder changed with no bump, so these fixes and the uncommitted 12-08 ones are unreleased, and no row got a `fixed` cell
- Oddities: the working tree held an uncommitted intake of testing-side-check-2026-12-08.md (B30, C33–C35, D9, E22, F10 and their plugin edits) with no state or log entry; built on it at the owner's word. `intake_rows.py verify` can't skip a matched row (`--drop` is for new problems only), so it ran against a copy of the report without B31
- Pending dry runs: none
- Ignored instructions: none

## 2026-12-10 — testing-intake @ 3221c15
- Reports: mobile-dev-skills-testing-findings-2026-12-10.md (0.1.0-alpha.15; its C39/C41 cells note the adapter's then-uncommitted "Anchored tests" change, so the run read the working tree's unreleased text)
- Fed: matched F8, B33, C36, C38 partly (F8 was `partly`, the rest `open`); B32, C34, C42, C43 failed (were `open`); C39, C41 passed (were `open`), the first intake to move rows into TESTING-PASSED.md; new C44, C45, B38, C46
- Analyzed: R1 B32 drop (covered by 3221c15's Handoff exemption; outcome right; result flagged as looking wrong against Pass-when); R2 B33 drop (covered by 3221c15's "Existing tests the change breaks"); R3 C34 fix (a scope with no ids still ran every anchored test); R4 C36 drop (covered by 3221c15's fakes rule); R5 C38 drop (covered: fixes go by Step 2.3's rules, "anchors updated"); R6 C42 drop (the run matches the current text; result flagged as looking wrong); R7 C43 + C45 fix ("A spec change in Phase 2" missed a Step 2.2 chunk's question); R8 C44 fix (Phase 2's anchor pass lacked the interpolation rule baseline and conversion have); R9 B38 fix (nothing found another spec's blocks through shared code); R10 C46 drop (a chunk follows the spec over its brief, and did report it); R11 F8 drop (`delegated.md`'s "before any other file" covers it)
- Decided: fix C34, C43, C45, C44, B38 (`feature-verify`, `feature-workflow` Steps 1.1, 2.2 and 2.4, `feature-scaffold` "Spec anchors", CLAUDE.md "Conformance"; anchors re-pinned, one `verification` substring pin by hand); drop C46, listed under "Dropped at intake"; open none
- Released: no, on the owner's word: the plugin folder changed with no bump, so these fixes and 3221c15's are unreleased, and no row got a `fixed` cell
- Pending dry runs: none
- Ignored instructions: none
