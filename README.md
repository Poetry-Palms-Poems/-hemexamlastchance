# Chemistry Classroom Simulator — Version 2

A static, browser-based Chemistry Exam 3 teaching simulation. No frameworks, build tools, server, or API keys are required.

## What's new in Version 2
- 20 fictional students with progressive questions across both exam units.
- Two-stage teaching loop for every student:
  - Initial explanation: up to 10 points.
  - Student follow-up challenge: up to 15 points.
- 500 points total: 20 × (10 + 15).
- Follow-up question unlocks after the initial explanation is scored; its framing changes according to the self-assessed score (extension, clarification, or step-by-step support).
- Transparent self-assessment checklists for both stages.
- Browser progress saving with `localStorage`.
- End-of-class report showing the five lowest-scoring topic rounds.
- Exportable JSON report containing scores and your written explanations.
- Reset progress control.

## Run locally
Open `index.html` in a modern browser. No dependencies are required.

## Publish or update on GitHub Pages
If you already created the Version 1 repository:
1. Open your repository on GitHub.
2. Open `index.html`.
3. Select the pencil icon (**Edit this file**) or use **Add file → Upload files**.
4. Replace the old `index.html` with this Version 2 `index.html`.
5. Commit the change to the `main` branch.
6. Open **Settings → Pages** and confirm deployment is still set to `main` and `/ (root)`.
7. Wait for GitHub Pages to finish deploying, then refresh your site.

If this is your first time publishing:
1. Create a repository named `chemistry-classroom-simulator`.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for the Pages URL to appear on the Pages settings screen.

## Scoring
- Initial explanation: 10 / 7 / 4 / 0 points.
- Follow-up challenge: 15 / 10 / 5 / 0 points.
- Maximum: 500 points.
- The app does not use an AI grader. You compare your explanation with the provided teaching checklist and choose the score that honestly matches your answer. Follow-up framing adapts to that self-assessment, but it does not read or diagnose the written answer.

## Saving and privacy
Progress and written answers are stored in the browser's local storage on the device/browser where you use the simulator. They are not sent to GitHub or a server. Export the JSON report at the end to keep a separate copy. Clearing browser site data may erase saved progress.

## Future improvements
- More varied follow-up question banks.
- Optional teacher-controlled difficulty settings.
- An optional secure AI grading service (never put API keys in client-side GitHub Pages code).
