# Accessible Practice: project guide

Last updated: December 16, 2026.

## What this is

A self-paced web course for therapists on accessible practice. It expands Cort Craven's 2025 video course of the same name (four modules on websites) to the whole practice. It runs on the same site engine as Co-op Mode (`notcraven/games-course`). Audience: therapists. Client examples: adults only.

## Where everything lives

| What | Where |
| --- | --- |
| Planned site | https://access.creativemodecounseling.com/ (DNS: CNAME `access` to `notcraven.github.io`, then set the custom domain in Settings > Pages) |
| Source material | Google Drive, "Access is Ethical" folders Module 1 to Module 4: four handout docs and four videos. Transcripts and handouts are source text; the videos aren't used. |
| Corrections to the 2025 material | `CORRECTIONS.md` |

## Building a module

1. Research and verify every source against the original (Crossref, PubMed, publisher pages). A source that can't be verified doesn't go in.
2. Write `lesson-K.md` files (one `##` per screen, `###` for a new screen inside a lesson, a `!!! keypoints "Key points"` block under every screen heading, one bolded key sentence per screen), `module.yml` (six objectives, opening case, lessons with a quick check each, five practice scenarios, ten-question quiz, case_return, six takeaways, closing, reflection), and `references.md`.
3. Quote any YAML value containing a comma inside `{text: ...}`, or any value containing ": ". build.py stops with an error when an answer is cut at a comma.
4. Set `live: true` in `content/curriculum.yml`. Add glossary terms.
5. `python build.py`, run axe in dark, light, and focus modes (zero violations), look at the pages.
6. Generate the Google Doc: `python tools/module_to_doc.py content/modules/NN out.html`, upload with Drive `create_file` as `text/html`.
7. Cort reviews before anything is published.

## Decisions (December 16, 2026)

- Whole practice, 20 modules in five parts. Added at Cort's request on December 16, 2026: Module 9 (social media, directories, and marketing; old 9 to 19 became 10 to 20, and site.js moves saved progress once, flagged by `aie-layout` = 2) and Module 17 (disabled therapists). Modules 1 and 2 first.
- Course name: Accessible Practice (renamed from Access Is Ethical on December 17, 2026, at Cort's request; repo, web address, `aie-` storage prefix, and the `access-is-ethical` progress file ID were kept so saved progress and files still work). Module 1 is "Who Gets In" so it doesn't share the course's name.
- Not-a-lawyer notice: site footer, Start Here, the Which Laws Apply page, and every page of any module with `legal: true`.
- Browser storage keys start with `aie-`. The progress file ID is `access-is-ethical`.
- `HIDE_FROM_SEARCH = True` in `build.py`, as on Co-op Mode. Change it when the course is ready to be found.
- Cases: Taylor (from the 2025 case study) and Renee, a therapist whose website shut Taylor out.
- Ethics: the ACA code is the running example. The 2027 code takes effect February 15, 2027; update Module 1, lesson 4 and its quiz after that date.

## Recheck on a schedule

- Instagram and Facebook alt text and caption menus (Module 9): Stanford's guides were checked December 16, 2026. Platforms move these often.

- HHS compliance dates and rule text (Module 2, Which Laws Apply): HHS has said more changes may come.
- WebAIM Million figures (Module 1, lesson 5): updated yearly, around March.
- Disabled access credit and barrier removal deduction amounts (Module 12, lesson 2).
- Jotform's BAA terms and PAC's current version (Module 10).
- Payer rules for audio-only and shorter sessions (Modules 14 and 16 point learners to their payers).
