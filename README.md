# Giving Effective Feedback: The SBI Model (SCORM 1.2 demo)

A short interactive e-learning course I built as a portfolio sample. It teaches leaders to give specific, respectful feedback using the **Situation – Behavior – Impact** model.

**[▶ Try it live](https://victoriaandradetalent-max.github.io/scorm-demo-course/)** (runs in demo mode, no LMS needed)

## Design decisions
- **Audience:** team leaders and supervisors. **Duration:** about 5 minutes.
- **Learning objectives:** describe the three parts of SBI; tell observable behavior from judgment; open a feedback conversation in a realistic scenario.
- **Approach:** short concept screens with click-to-reveal, a contrast example (weak vs. strong feedback), a decision-based scenario with immediate feedback, and a 3-question knowledge check.
- **Assessment:** pass mark 80%.

## Technical notes
- Single-file HTML/CSS/JS, no external libraries.
- **SCORM 1.2:** reports `lesson_status` (incomplete / passed / failed), `score.raw/min/max`, `lesson_location` and `suspend_data`. Mastery score set to 80 in the manifest.
- If no LMS is detected the course runs in demo mode, so it also works as a normal web page.

## Use it
- **In an LMS:** download `scorm-demo-course.zip` from Releases (or zip `index.html` + `imsmanifest.xml` at the root) and upload it as a SCORM 1.2 package.
- **On the web:** enable GitHub Pages (Settings → Pages → Deploy from branch → `main` / root).

## Files
- `index.html`: course content, player and SCORM wrapper
- `imsmanifest.xml`: SCORM 1.2 manifest

All content is original and generic, created for this portfolio.
