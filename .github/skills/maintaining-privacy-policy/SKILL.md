---
name: maintaining-privacy-policy
description: Use when updating or reviewing the OffExMan public privacy policy, its HTML presentation, or its GitHub Pages publishing behavior.
---

# Maintaining the privacy policy

1. Treat the root `index.html` as the published policy. Keep the existing responsive, self-contained HTML/CSS approach unless the user requests a different site architecture.
2. Before changing a privacy claim, establish the relevant app behavior from user-provided facts or the existing policy. Do not guess about collection, permissions, processing, storage, sharing, retention, or deletion. Ask the user when facts are uncertain.
3. Keep related statements consistent across the summary and detailed sections. If policy text changes, update the last-updated date in both the body and footer; styling-only changes do not require a date change.
4. Keep this public repository limited to material intended for publication. Never include the main project repository's URL or a link to it anywhere in this repository, including the README, published HTML, metadata, or new files. Do not add internal source paths, credentials, personal data, or real transaction/SMS examples.
5. Preserve the README's direct link to the hosted policy and the `main`-branch/root GitHub Pages setup. Do not add a deployment workflow or dependencies without being asked.
6. Preserve system theme detection and the responsive, fixed bottom-right toggle. Keep it clear of footer content. The manual theme choice is temporary and must not be stored in browser storage.
7. Run `git diff --check` after edits. There is no project build, automated test suite, or HTML lint command configured.
8. Never commit or push unless the user explicitly asks. Pushing to `main` publishes the site publicly.
