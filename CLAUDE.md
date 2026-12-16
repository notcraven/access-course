# Notes for Claude

Read `PROJECT-GUIDE.md` before changing anything.

- Cort is a counselor and **not a lawyer**. Any page that explains law says so at the top. A module about law gets `legal: true` in `module.yml`, which puts the notice on every one of its pages. Never remove the footer line.
- Verify every source against the original before it goes into a module. Nothing from memory. Recheck compliance dates each time a legal page is edited.
- Course text is conversational, with contractions where people would naturally use them.
- Claude-written text: no em dashes, no "not X but Y" constructions.
- Audience is therapists; all client examples are adults.
- Every change must pass `tools/checks/accessibility.py` with zero violations before it's pushed. Pushing to `main` deploys to the live site.
- Run `git pull --rebase` before pushing: the narration workflow commits to `main`.
