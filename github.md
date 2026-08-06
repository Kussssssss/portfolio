repo: Kussssssss/portfolio
branch: main

## Last sync
date: 2026-08-06T00:00:00Z

### Updated in this project
- Reorganised assets: `uploads/` replaced by `assets/hero/`, `assets/work/<slug>/`, `assets/cv/`; unreferenced `pasted-*` uploads removed.
- `portfolio-site/` is now a complete static export (index.html + support.js + image-slot.js + assets/).

### Updated in this project
- Real figures replace every image placeholder: publications cards and project detail galleries now load diagrams from `assets/work/`.
- Added the ViSceT5 graduation thesis (9.2/10, SOTA on ViTextVQA) as project 06, with timeline and signal entries.
- Section 03 is a scroll-scrubbed canvas film (ingest → structure → train → serve → track); nav retracts on scroll for a full-screen run.
- Street-art pass: shared wall texture, marker sweeps behind headings, paint drips under rules, spray mist across the closing sections.

## Screen map
| Project screen | Repo files |
| --- | --- |
| Portfolio.dc.html — index view (hero, publications, work, pipeline film, how I work, about, skills, timeline, contact) | index.html, support.js, image-slot.js, assets/hero/, assets/work/ |
| Portfolio.dc.html — project detail view (6 slugs incl. visce-t5) | index.html |

## Sync history
- 2026-08-03T04:13:09Z — imported the full site as `Portfolio.dc.html` plus `support.js`, `image-slot.js`, `uploads/`.
