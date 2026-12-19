# Rehlko QA/QC checklists – L1, L2 and L3 (customisable per project)

A copy of the LHR21.2 QA/QC phone form, changed so the checks come from the Rehlko
commissioning checklist library (P01, 277 checks) and a project setup, not from the code.
The LHR21.2 form in `../site` is not touched by anything in this folder.

* `site/` – the form. Phones open the Netlify link; it works offline after the first visit.
* `netlify/functions/qaqc.mjs` – the shared copy (Netlify Blobs store `rehlko-qaqc`). Every request needs the project code.
* `netlify.toml` – publish `site/`, run the function, nothing to build.

## What can be set per project (More › Project setup)
* Level the phone is filling in: L1 installation checks, L2 pre-energisation and start-up, L3 SAT.
  The level can also be switched from the L1/L2/L3 box at the top. Each level keeps its own answers,
  photographs, snags and sign-off.
* Project name and number, client, main contractor (signs to accept), fourth witness, equipment description,
  a document number for each level.
* Generator sets or streams (any names, one per line).
* Delivery model A (canopy-only), B (full build) or C (ePOD). This switches the systems on or off by default.
* Optional checks on or off.
* Each system on or off, and each single check in or out.
* Extra project-specific checks, with acceptance criteria, evidence, reference and hold or witness point.
* Setup file download and load, to start a new project from an old one.

When the shared copy is on, the setup is kept in the shared copy too, so every phone uses the same list.
Answers are never deleted by a setup change: a check taken out keeps its answer and shows it again if put back.

## Setting up the Netlify site (once)
1. Netlify › Add new project › Import an existing project › GitHub › `lhr21-2-qaqc`.
2. Base directory: `rehlko-qaqc`. Leave the build command and publish directory as they are (read from `rehlko-qaqc/netlify.toml`).
3. Project configuration › Environment variables › add `QAQC_CODE` with a project code. Then Deploys › Trigger deploy.

## Updating the checklist library
The checks are embedded in `site/index.html` as `LIBRARY`. They are generated from
`REH-Commissioning-Checklist-Library-L1-L3.json`; a new revision of that file replaces the `LIBRARY` line.
Check ids (e.g. `L1-DOC-001`) must never be reused for a different check, because answers are stored against them.
