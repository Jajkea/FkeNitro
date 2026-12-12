# Contributing to FkeNitro

Thanks for your interest in improving FkeNitro! This project is maintained casually, so please keep expectations in line with that — but reports and suggestions are genuinely welcome.

## Reporting a bug

Please use the [bug report template](.github/ISSUE_TEMPLATE/bug_report.md) when opening an issue, and include:

- Your Windows version
- Your Discord and BetterDiscord versions
- Exact steps to reproduce the problem
- What you expected vs. what happened

## Suggesting a feature

Use the [feature request template](.github/ISSUE_TEMPLATE/feature_request.md). Explain the problem you're trying to solve, not just the feature itself — it helps evaluate whether there's a simpler fix.

## Submitting changes

1. Fork the repository.
2. Create a branch for your change (`git checkout -b fix/short-description`).
3. Make your change. Keep it focused — small, single-purpose pull requests are much easier to review than large ones.
4. Test it yourself: install the plugin via BetterDiscord's "load unpacked" / dev mode (or by placing the file in your BetterDiscord `plugins` folder) and confirm Discord still loads correctly and the settings panel works.
5. Open a pull request describing what changed and why.

## Code style

- Match the existing formatting and naming conventions in the file you're editing rather than introducing a new style.
- Avoid unrelated reformatting in the same PR as a functional change — it makes the diff hard to review.

## Website changes

The landing page (`index.html`) is a single self-contained HTML file published via GitHub Pages. If you're changing it, please test it locally in a browser before opening a PR — there's no build step.
