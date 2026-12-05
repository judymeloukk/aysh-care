# Rubric completion matrix — Aysh Care Phase 2

Official Phase 2 grading items. "Complete (verified)" = deliverable exists and its evidence was checked; "Team action" = needs people or accounts outside the development tooling.

Authors: Thomas Fekry Fayez, Susanah El Kess Dawoud, Judy Melouk (Group F1, Egyptian Chinese University).

| Rubric item (marks) | Deliverable | File path | Status | Evidence |
|---|---|---|---|---|
| SRS — Jira management (required) | User-story table with Jira key, Jira epic, sprint and story-point columns in SRS v2.1; Jira project Aysh Care (key OMSW, board 2) | `Phase-2/stage1-srs/AyshCare_SRS_v2.1_Phase2.docx`; Jira project OMSW | Complete (verified in Jira on 5 Dec 2026) | 111 issues, all To Do. 18 stories OMSW-9 … OMSW-26 under epics OMSW-1 … OMSW-4, each with acceptance criteria, FR/SRS reference and story points (68 in total). 4 sprints, not started, no dates: S1 26, S2 26, S3 16 story points; S4 holds the 6 NFR stories (27 points) and tasks OMSW-27 … OMSW-30. 22 "Blocks" dependency links. TC-01 … TC-62 exist (OMSW-49 … OMSW-64, OMSW-70 … OMSW-115) under OMSW-48, each with a "Relates" link to its story (71 links). Assigned: Judy 33 issues, Susanah 31, Thomas 35 (every non-epic, non-future issue has an owner) |
| SRS — functional requirements | FR-001 … FR-082 | `Phase-2/stage1-srs/AyshCare_SRS_v2.1_Phase2.docx` | Complete (verified) | 102 of 115 requirements verified by passing tests; REQUIREMENTS_CHECKLIST.md |
| SRS — non-functional requirements | NFR-001 … NFR-033 | `Phase-2/stage1-srs/AyshCare_SRS_v2.1_Phase2.docx` | Complete (verified) | Same checklist; partial/deployment items listed in Section 9 |
| SRS — use-case diagram with descriptions | UCD-01 + UC-01 … UC-20 descriptions | `Phase-2/stage1-srs/UCD-01-UseCaseDiagram.drawio` | Complete (verified) | Rendered, 0 layout issues; descriptions in SRS Section 4 |
| SRS — activity diagrams | AD-01, AD-02, AD-03 (+ SM-01) | `Phase-2/stage1-srs/AD-0*.drawio` | Complete (verified) | Rendered, 0 layout issues |
| SRS — database specification | ERD-01 + table specifications; schema.sql | `Phase-2/stage1-srs/ERD-01-EntityRelationshipDiagram.drawio; Website-Code/omsw/schema.sql` | Complete (verified) | ERD matches schema.sql (v2.1 columns); tests/test_schema.py passed |
| SRS — updated class diagram | ClassDiagram-V1 (domain), V2 (design) | `Phase-2/stage1-srs/ClassDiagram-V1.drawio; Phase-2/stage4-class-diagrams/ClassDiagram-V2.drawio` | Complete (verified) | Rendered, 0 layout issues |
| Sequence diagrams incl. SSDs (1) | SD-01 … SD-12, SSD-01 … SSD-12 | `Phase-2/stage2-sequence/` | Complete (verified) | 24 files rendered and inspected; remaining flags are UML notation (inventory) |
| System architecture with applied architectural pattern(s) (1) | ARCH-01 (layers + deployment), PKG-01; report Section 2 | `Phase-2/stage5-architecture/` | Complete (verified) | Generated from the code; 0 layout issues; patterns enforced by test_architecture.py |
| Implementation class diagram with MVC (2) | IMPL-01 (3 pages) + MVC role table | `Phase-2/stage5-architecture/IMPL-01-ImplementationClassDiagram-MVC.drawio` | Complete (verified) | Generated from source with ast (code_model.json); 0 layout issues |
| Front end, HTML/Bootstrap (−1 if missing) | 44 Jinja2/Bootstrap 5.3 template files for all functions | `Website-Code/omsw/templates/; Website-Code/omsw/static/` | Complete (verified) | 16 browser tests passed; 20 pages captured |
| Implementation: module names, ≥ 5 modules working and tested (3) | MOD-01 … MOD-09 (report Section 3; SRS 2.8) | `Website-Code/omsw/; Website-Code/tests/` | Complete (verified) | 204 test cases passed; coverage 93.0 % of business logic (checklist of 29 Nov 2026; to be re-measured when the checklist is regenerated) |
| Test cases table with template | Template + TC-01 … TC-62 with automated results + Appendix A | `Phase-2/AyshCare_Phase2_Architecture_Implementation_Testing.docx` | Complete (verified) | Actual results from the recorded automated run; all 62 test cases also exist in Jira |
| Manual execution of test cases with video (part of 2 marks) | Manual procedure and result column; Jira tasks OMSW-27 (manual run) and OMSW-28 (video) | `Phase-2/AyshCare_Phase2_Architecture_Implementation_Testing.docx Section 8.4` | Team action | Not executed yet; Manual result, Tester, Date and Video columns are empty |
| Discussion (3) | Oral discussion | `—` | Team action | Delivered by the team in the discussion session |
| Bonus: design patterns (2) | Observer, Adapter, Repository implemented; PAT-01 … PAT-03; V3 pages 2–4; report Section 6 | `Phase-2/stage6-design-patterns/; Phase-2/stage4-class-diagrams/ClassDiagram-V3.drawio` | Complete (verified) | Pattern code and tests named per pattern; 0 layout issues |
| Bonus: documentation + Object and Communication diagrams (1) | OBJ-01 (from a real run), COM-01 … COM-05, stage documents | `Phase-2/stage5-architecture/OBJ-01-ObjectDiagram.drawio; Phase-2/stage3-communication/` | Complete (verified) | Rendered, 0 layout issues; snapshot script reproducible |
| Bonus: GitHub usage (1) | Repository, feature branch, pull request, task commits | `github.com/judymeloukk/aysh-care` | Pending: team pushes the feature branch and opens and merges the PR | Checked on 5 Dec 2026: only `main` exists with one commit (7adb282, "chore: import Aysh Care project base"); no other branch and no pull request. That commit still contains the old files (OSMW typo, `<your-team>` placeholder). Report Section 10 lists the planned commits with placeholders |
| Bonus: responsive design (1) | Bootstrap grid + responsive CSS; measured at 360/768/1280 px | `Phase-2/stage7-testing/responsive_results.json; screenshots/` | Complete (verified) — Chrome only | 60 page views, 0 overflow; Edge/Firefox/Safari not checked |
| Bonus: professional poster, printed (1) | A2 poster with real screenshots and architecture | `Phase-2/poster/AyshCare_Poster_A2.pdf` | Produced; printing is a team action | PDF rendered and inspected; footer shows github.com/judymeloukk/aysh-care; printing not possible here |

## Team actions

| Action | Why not done here | Where |
|---|---|---|
| Push the final files on a feature branch, open and merge the pull request | Needs the team's GitHub accounts | https://github.com/judymeloukk/aysh-care |
| Fill the placeholders in report Section 10 (commit hashes, dates, branch, PR number) | Values exist only after the push and merge | Report Section 10.1 |
| Regenerate REQUIREMENTS_CHECKLIST.md on the final commit | Must run on the final code | `python3 .claude/skills/omsw-verify/scripts/verify.py` in Website-Code |
| Set sprint dates if the course schedule requires them | Needs the real course schedule | Jira board 2 |
| Manual execution of TC-01 … TC-62 and the video | Needs human testers and screen recording | Report Section 8.4; Jira OMSW-27, OMSW-28 |
| Check Edge, Firefox and Safari | Only Chrome is available in the build environment; Safari needs Apple hardware (if none is available, the report must say Safari was not tested) | NFR-032; Jira OMSW-29 |
| Print the poster | Needs a printer / print shop | Phase-2/poster/AyshCare_Poster_A2.pdf; Jira OMSW-30 |
| Install the Claude Code plugins on each team machine | Must run on the user's machine (decision recorded earlier) | scripts/setup-claude-plugins.sh |
| Discussion | Oral session with the examiners | — |

## Submission checklist

- [x] SRS v2.1 (.docx) with Jira keys, Jira epics, sprints and story points filled in
- [x] Jira project OMSW complete (stories, acceptance criteria, sprints, links, TC-01 … TC-62)
- [ ] All .drawio diagrams (stage1 … stage6) and DIAGRAM_INVENTORY.md pushed to the team repository
- [ ] Stage documents 2, 3, 4 and the Phase 2 report (.docx) pushed to the team repository
- [ ] Website-Code/ (omsw/, tests/), README with setup instructions pushed to the team repository
- [ ] REQUIREMENTS_CHECKLIST.md regenerated on the submitted commit
- [ ] Manual test results filled in and video link added
- [ ] Edge, Firefox and Safari checked (or "not tested" stated)
- [ ] Poster printed (A2) and PDF submitted
- [ ] Pull request merged (or branch link submitted) and report Section 10 placeholders filled
