# dl-course-intro

Generated repository for the course "Intro to Deep Learning for Economists" (Uni Bonn),
shared with students: the Read the Docs source (https://dl-intro.readthedocs.io) and the
uv project students install.

**Do not edit this repo by hand.** Its sources live in the sibling repository
`../dl-course-project`; `uv run pytask` there writes into this repo, which is then
committed and pushed. See `../dl-course-project/CLAUDE.md` for the workflow.

- pytask only copies into this repo, it never deletes: files removed or renamed in
  `dl-course-project` must be removed here with `git rm`.
- Use a feature branch with the same name as in `dl-course-project` (e.g. `lecture-12`)
  and a PR.
