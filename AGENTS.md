# Repository instructions

- When the user asks for a study plan or gives study material to record, save it as a new Markdown file under the relevant book's `study-plans/` or `sessions/` directory.
- Update the root book list and/or that book's `README.md` when the new file changes its status or progress.
- Use the GitHub CLI (`gh`) authenticated as `Hyun-git` for GitHub remote operations. Do not switch to another account.
- Use the GitHub-provided `noreply` address for commit author metadata so public commits do not expose a personal email.
- Commit and push each requested plan or study record to `origin/main`. Stage only files related to that request; preserve unrelated working tree changes.
- Write study notes in the user's own words. Do not invent reading progress, personal reactions, or study results.
- Keep public notes focused on summaries, questions, and personal understanding rather than long copied passages from books.
- When a study note's `To Codex` marker asks for an image, chart, flowchart, or other visual, create it from the nearby content, save it under that book's `assets/`, embed it in the note with descriptive alt text, and remove the marker after completing it.
- Prefer editable SVG or Mermaid for flowcharts and text-heavy diagrams; use image generation for illustrative bitmap art. Do not invent numeric data for charts; when the note has no quantitative data, make a conceptual diagram instead.
- Commit visual assets together with the study note that uses them.
