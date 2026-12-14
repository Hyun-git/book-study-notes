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

## 완료한 공부 기록에 실무 연결과 코드 검토 추가

- 사용자가 공부를 마쳤다고 알려 문서를 만들거나 보완할 때, 사용자가 완료한 날의 기록에 한해 관련 경력과 후속 개선 아이디어를 조사해 문서 맨 아래에 덧붙인다. 사용자가 요청하지 않은 미래 날짜 기록은 만들거나 수정하지 않는다.
- 이력서 작업공간은 `~/Desktop/resume2026`이다. 우선 `resumes/resume_base.md`와 필요한 지원 이력서·참고 자료에서 본인 역할을 확인하고, 관련 Notion 업무 기록은 `docs/notion_docs_전체/`에서 필요한 문서만 찾아 대조한다. 기술 동작은 `repos/` 코드 사본을 직접 열어 확인한다. 인프라·배포 상태는 코드만으로 추정하지 말고, 관련 인프라 자료에서 확인되는 경우에만 적는다.
- 이력서·업무 기록은 본인의 역할을 확인하는 근거로, 코드 사본은 구현 동작을 확인하는 근거로 구분한다. 코드가 있다는 사실만으로 사용자의 단독 기여나 실제 배포를 주장하지 않는다. 서로 다른 시점의 자료가 다르면 날짜와 확인 범위를 밝혀 현재 상태처럼 섞어 쓰지 않는다.
- 공부 내용과 직접 연결되는 사항만 `## 내 실무와 연결`에 요약하고, 근거가 된 이력서·업무 기록 경로를 적는다. 확인한 자료에 직접 경험 근거가 없는 개념은 억지로 연결하지 않고 그렇게 표시한다.
- 코드 검토 후 실행 가능한 제안만 `## 코드로 본 후속 고도화 후보`에 적는다. 저장소 상대 경로와 줄 번호를 붙이고, 확인된 현상과 제안을 구분한다. 잠재 위험은 실제 장애로 단정하지 않는다.
- 공개 저장소에 기록하므로 내부 계정·사용자 식별자·비공개 호스트·토큰·개인 연락처와 원문 코드 조각은 옮기지 않는다. 필요한 수치는 비식별 집계만 사용한다.
