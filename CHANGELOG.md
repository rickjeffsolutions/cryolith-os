# CHANGELOG

All notable changes to CryolithOS are documented here. I try to keep this up to date but no promises.

---

## [2.4.1] - 2026-05-14

- Hotfix for the concession boundary renderer that was clipping polygon vertices on salt flats above 3,800m elevation — turned out to be a floating point issue that only showed up in the Atacama dataset (#1337)
- Fixed indigenous consultation timeline export dropping the final signoff date when exporting to PDF. Several users hit this and I'm sorry it took this long
- Minor fixes

---

## [2.4.0] - 2026-04-02

- Water allocation quota dashboard now supports multi-aquifer layering, so you can actually see drawdown conflicts between overlapping extraction zones instead of finding out at the regulatory review (#892)
- Rewrote the environmental monitoring obligation scheduler — the old one had a hardcoded assumption that reporting cycles were always quarterly, which is embarrassing in retrospect
- Added bulk import for concession boundary shapefiles with basic validation so it doesn't just silently accept garbage geometry anymore
- Performance improvements

---

## [2.3.0] - 2026-01-18

- Compliance status rollup now correctly aggregates across jurisdictions when a single operation spans the Argentine-Chilean border; the previous logic was just picking whichever jurisdiction loaded first (#441)
- Consultation timeline view finally has filtering by stakeholder group and status — this was the most requested thing since launch and I kept deprioritizing it, sorry
- Internal refactor of how we store monitoring obligation cadences, no user-facing changes but the old schema was becoming a problem

---

## [2.2.3] - 2025-08-30

- Emergency patch for quota recalculation bug introduced in 2.2.2 that was applying the wrong baseline year to annual water drawdown limits. If you're on 2.2.2 please update immediately
- Improved error messaging when a concession record fails validation on save instead of just returning a 500 and making you guess
- Minor fixes