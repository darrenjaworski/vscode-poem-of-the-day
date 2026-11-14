# Change Log

All notable changes to the "poem-of-the-day" extension will be documented in this file.

Check [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

## [1.0.9] - 2026-11-14

- chore: update dependencies (TypeScript 6, ESLint 10, typescript-eslint 8.72, esbuild 0.28, @vscode/test-electron 3)
- ci: add CI workflow (checks, integration tests, `.vsix` packaging) and tag-triggered GitHub Release workflow

## [1.0.8]

- chore: minor/patch dependency updates
- chore: add vsce package script

## [1.0.7]

- fix: typo on footer

## [1.0.6]

- chore: update readme

## [1.0.5]

- fix: random author each day

## [1.0.4]

- fix: remove caching

## [1.0.3]

- fix: fetch new poem every day

## [1.0.2]

- fix: crop icon

## [1.0.1]

- chore: updated icon
- chore: updated readme

## [1.0.0]

- feat: a random poem fetched daily and cached locally from poetrydb.org
- feat: poetry displayed in webview
- feat: toolbar icon to show poem and shows title and author preview
- feat: command to show poem of the day
- feat: setting to automatically show poem of the day on startup (defaults to false)
