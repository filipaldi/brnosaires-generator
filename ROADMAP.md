# ROADMAP.md — release lines and themes

The release plan for the Brnos Aires Generator. Every minor and major release is one theme. The opening sentence of its `CHANGELOG.md` section declares the theme. An issue outside the theme of a line goes to the next line. The product manager owns this file. Changes go through a pull request, and the owner merges.

Plan confirmed by Filip: 2026-12-18

## Lines

| Line | Theme | Status |
|---|---|---|
| `release/0.1` | Schedule Poster: the Schedule Poster template replaces the Programme plagát template (PR [#28](https://github.com/filipaldi/brnosaires-generator/pull/28)) | open — ready for the 0.1.0 release |

## Planned lines (not opened yet)

The plan holds no next line. The next line gets a theme when new work arrives.

## Release lines by version

### 0.1.0 — Schedule Poster

The generator makes the event schedule poster from the Schedule Poster template. The template replaces the Programme plagát template.

## Release process

1. This repository is a public dev repository. It has no separate public release repository.
2. A push to `main` runs the `Pages` workflow. The workflow runs `npm test` and deploys the site to https://generator.brnosaires.com. A red test stops the deploy.
3. A release line merges to `main` only when its theme is whole. The owner merges it.
4. The publisher prepares the release: the version in `package.json`, the `CHANGELOG.md` section, and the workflow that tags `vX.Y.Z` on the merge. Nobody tags by hand.

## Rules

1. A pull request never targets `main`. It targets the release line that carries its theme.
2. Lines merge to `main` in order.
3. A theme is one whole. An issue outside the theme of the line waits for the next line.
