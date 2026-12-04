# Repository guidance

## Site and publishing

- `index.html` is the published privacy policy and the site's entry point. The page is self-contained HTML with inline CSS.
- GitHub Pages serves the repository root from the `main` branch. Changes pushed there become public; there is no build workflow.
- `README.md` is the repository landing page and links to the hosted policy. Never include the main project repository's URL or a link to it anywhere in this public repository, including the README, published HTML, metadata, or new files.

## Build, test, and lint

- This repository has no configured build, test, or lint commands, dependency manifests, or single-test runner.
- The site is served directly by GitHub Pages. Use `git diff --check` to catch whitespace errors in a change.

## Policy and presentation conventions

- Keep the page semantic and self-contained. Preserve the existing heading/section structure, inline CSS variables, and responsive layout.
- Follow `prefers-color-scheme` by default. The responsive, fixed bottom-right theme toggle is a temporary override for the current page view; do not persist the choice or add browser storage. Keep footer content clear of the floating control.
- The policy covers locally stored financial records, optional SMS capture, optional foreground clipboard checks, backups/exports, retention, and user choices. Keep claims consistent across these topics and do not invent data practices or legal details.
- If an edit depends on app behavior that is not established by the policy or user-provided facts, ask for confirmation before stating it as fact.
- The last-updated date appears in both the policy body and footer. Keep them synchronized, and change them only when policy content changes.
- Keep the published repository free of private data, real transaction/SMS examples, credentials, and unrequested links to other repositories.

## Agent interaction and change controls

- Answer questions and stop when the user asks whether something is possible; a question alone is not approval to edit or publish.
- Do not assume unstated wording, scope, or behavior. Ask one concise clarifying question when a choice materially affects the result.
- Before a non-trivial edit, summarize the intended changes. Do not proceed on an ambiguous request without confirmation.
- Do not commit or push changes unless the user explicitly asks. A push to `main` publishes the site publicly.
- Do not use em dashes (U+2014) in responses or repository content.

For privacy-policy edits, follow `.github/skills/maintaining-privacy-policy/SKILL.md`.
