# Aysh Care — commit plan for the final submission (one shared laptop)

> **Status (5 Dec 2026): this was the plan, and it was executed differently.** The seven commits 51b9c8d … 7015bd1 on `feature/phase2-final-submission` were made by Claude on behalf of the team (git author "Claude"), not with the `--author` options below, and merged through PR #1 (merge commit ad60a59). The real history is in report Section 10.1.

Repository: https://github.com/judymeloukk/aysh-care
State checked on 5 Dec 2026: only `main`, one commit `7adb282` ("chore: import Aysh Care project base"), no pull request.
That commit still holds the older files, so the final files from `AyshCare-Project.zip` (v4) still have to be committed.

Replace every `<email>` with the address each person uses on GitHub; otherwise GitHub will not show the commit on their profile.
Thomas and Susanah must first be added under Settings → Collaborators.
Jira: all 99 non-epic, non-future issues now have an assignee (Thomas 35, Susanah 31, Judy 33).

## 0. Prepare (Judy, once)

```bash
git clone https://github.com/judymeloukk/aysh-care.git
cd aysh-care
git switch feature/phase2-final-submission      # already created by Judy from main
# copy the contents of AyshCare-Project.zip (v4) over the AyshCare-OMSW-Phase2/ folder, replacing files
git status        # check the list of changed files before the first commit
```

## 1. Thomas — repository URL

```bash
git add AyshCare-OMSW-Phase2/README.md AyshCare-OMSW-Phase2/Phase-2/poster/
git commit --author="Thomas Fekry Fayez <email>" -m "fix: replace repository URL placeholders with judymeloukk/aysh-care" -m "README clone commands and the poster footer now point to the team repository instead of <your-team> and the old base repository."
```

## 2. Susanah — responsive evidence

```bash
git add AyshCare-OMSW-Phase2/Phase-2/stage7-testing/
git commit --author="Susanah El Kess Dawoud <email>" -m "test: regenerate responsive screenshots and results for the Aysh Care brand" -m "60 page views at 360, 768 and 1280 px, 0 with horizontal overflow (headless Chrome)."
```

## 3. Thomas — stage documents

```bash
git add AyshCare-OMSW-Phase2/Phase-2/stage2-sequence/ AyshCare-OMSW-Phase2/Phase-2/stage3-communication/ AyshCare-OMSW-Phase2/Phase-2/stage4-class-diagrams/
git commit --author="Thomas Fekry Fayez <email>" -m "docs: update stage documents 2, 3 and 4"
```

(The text of these three .docx files is unchanged; only their embedded content differs. Skip this commit if `git status` does not list them.)

## 4. Judy — SRS

```bash
git add AyshCare-OMSW-Phase2/Phase-2/stage1-srs/AyshCare_SRS_v2.1_Phase2.docx
git commit --author="Judy Melouk <email>" -m "docs: add Jira epic, sprint and story points to the SRS v2.1 story table" -m "Values copied from Jira project OMSW on 5 Dec 2026. Also corrects the Jira key typo OSMW to OMSW."
```

## 5. Susanah — rubric matrix

```bash
git add AyshCare-OMSW-Phase2/Phase-2/RUBRIC_COMPLETION.md
git commit --author="Susanah El Kess Dawoud <email>" -m "docs: update rubric matrix with the verified Jira state"
```

## 6. Judy — Phase 2 report

```bash
git add AyshCare-OMSW-Phase2/Phase-2/AyshCare_Phase2_Architecture_Implementation_Testing.docx
git commit --author="Judy Melouk <email>" -m "docs: rewrite report Section 10 for the team repository and record the Jira state" -m "Section 10.1 uses placeholders for commit hashes, dates and the PR number; Section 10.2 describes the Jira project; test-table labels now say the code review happened in the earlier base repository."
```

## 7. Thomas — requirements checklist (run on the final code)

```bash
cd AyshCare-OMSW-Phase2/Website-Code
python3 .claude/skills/omsw-verify/scripts/verify.py      # add --skip-e2e only if no Chrome/Chromium; set OMSW_CHROME=/path/to/chrome if needed
cd ../..
git add AyshCare-OMSW-Phase2/Website-Code/docs/verification/REQUIREMENTS_CHECKLIST.md
git commit --author="Thomas Fekry Fayez <email>" -m "docs: regenerate REQUIREMENTS_CHECKLIST.md on the final code"
git push -u origin feature/phase2-final-submission
```

On Windows use `py` instead of `python3`. If the script exits with code 1, do not commit: a test failed or coverage is under 70 %.

## 8. Judy — open the pull request (GitHub web page)

Title:

```
docs: Phase 2 final submission (Jira, SRS v2.1, report, evidence)
```

Description:

```
## Summary
- SRS v2.1: Jira epic, sprint and story-point columns added to the user-story table (values from Jira project OMSW, 5 Dec 2026); Jira key typo OSMW corrected to OMSW.
- Phase 2 report: Section 10 rewritten for this repository (placeholders filled after merge); Section 10.2 describes the Jira project; rubric row for Jira updated.
- RUBRIC_COMPLETION.md updated with the verified Jira state.
- README and poster footer point to github.com/judymeloukk/aysh-care.
- Responsive screenshots and results regenerated for the Aysh Care brand.
- REQUIREMENTS_CHECKLIST.md regenerated on this branch.

## Still open (team actions)
- Manual run of TC-01 … TC-62 and the video (Jira OMSW-27, OMSW-28)
- Edge / Firefox / Safari check (OMSW-29)
- A2 poster print (OMSW-30)

Authors: Thomas Fekry Fayez, Susanah El Kess Dawoud, Judy Melouk
```

Ask Thomas or Susanah to review, then merge with "Create a merge commit".

## 9. Judy — fill report Section 10 after the merge

```bash
git switch main && git pull
git log --date=short --format="%h | %ad | %an | %s"
```

Copy the real hashes, dates, the branch name and the PR number into Section 10.1 of the report (replace every `<…>`), then:

```bash
git switch -c docs/fill-section-10
git add AyshCare-OMSW-Phase2/Phase-2/AyshCare_Phase2_Architecture_Implementation_Testing.docx
git commit --author="Judy Melouk <email>" -m "docs: record final commit hashes and PR number in report Section 10"
git push -u origin docs/fill-section-10      # open and merge a second small PR
```
