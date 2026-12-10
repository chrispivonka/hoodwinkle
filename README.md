# Hoodwinkle

[![Pipeline](https://github.com/chrispivonka/hoodwinkle/actions/workflows/pipeline.yml/badge.svg?branch=main)](https://github.com/chrispivonka/hoodwinkle/actions/workflows/pipeline.yml)
[![Release](https://img.shields.io/github/v/release/chrispivonka/hoodwinkle?sort=semver)](https://github.com/chrispivonka/hoodwinkle/releases/latest)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Fchrispivonka.github.io%2Fhoodwinkle%2F&label=github.io)](https://chrispivonka.github.io/hoodwinkle/)
[![Last commit](https://img.shields.io/github/last-commit/chrispivonka/hoodwinkle/main)](https://github.com/chrispivonka/hoodwinkle/commits/main)
[![Open PRs](https://img.shields.io/github/issues-pr/chrispivonka/hoodwinkle)](https://github.com/chrispivonka/hoodwinkle/pulls)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

[![Plain HTML, CSS and JS](https://img.shields.io/badge/stack-HTML%20%2B%20CSS%20%2B%20JS-e34f26?logo=html5&logoColor=white)](index.html)
[![Neon](https://img.shields.io/badge/backend-Neon%20Function%20%2B%20Postgres-00e599?logo=postgresql&logoColor=white)](api/index.mjs)
[![GitHub Pages](https://img.shields.io/badge/hosted%20on-GitHub%20Pages-222222?logo=githubpages)](https://chrispivonka.github.io/hoodwinkle/)
[![Dependabot](https://img.shields.io/badge/dependabot-enabled-025e8c?logo=dependabot)](.github/dependabot.yml)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-fe5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org)

A daily bluffing trivia game. Every day you get three strange-but-true facts with one word blanked out.

1. **Write a lie.** Fill the blank with something false but believable.
2. **Find the truth.** Pick the real answer from a lineup of lies written by other players.
3. **Fool people.** Every player who falls for your lie earns you points, all day long.

Finding the truth is worth 100 points. Each player your lie fools is worth 10. Writing the real answer by accident gets a bonus, and that answer is kept out of the lie pool.

| Site | What it is | Access |
| --- | --- | --- |
| [chrispivonka.github.io/hoodwinkle](https://chrispivonka.github.io/hoodwinkle/) | The game | Everyone |
| Neon Function (`api/index.mjs`) | The shared lie pool's API | Origins in `ALLOWED_ORIGINS`, 60 calls a minute per IP |

## Contents

- [Features](#features)
- [Architecture](#architecture)
- [Repository layout](#repository-layout)
- [Getting started](#getting-started)
- [How lies are picked](#how-lies-are-picked)
- [Content](#content)
- [CI/CD and releases](#cicd-and-releases)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## Features

- **Timed mode** (optional, in "How to play"): 30 seconds to find the truth, so nobody can look it up. Running out of time scores zero and shows ⏰ in your share grid.
- **Reports:** after you answer, you can report any player's lie. It disappears for you right away, and once 3 players report it, it's hidden from everyone except its author.
- **Yesterday's recap:** when you come back, a banner shows how many players your lies fooled the day before.
- **Stats:** games played, current and best daily streak, and how often you find the truth. They're kept on your device.
- **Share:** copy an emoji grid of your results.

## Architecture

```
browser ──HTTPS──▶ api/ (Neon Function) ──SQL over HTTPS──▶ Postgres (Neon)
```

- **`db/migrations/`** creates three tables (`hw_players`, `hw_plays`, `hw_reports`) and the database functions. Row-level security is on with no policies, and the tables are revoked from everyone, so the only way in is through the functions.
- **`hw_api` role:** the API connects as a role that can execute `hw_day`, `hw_submit_lie`, `hw_submit_pick` and `hw_report` and nothing else. It can't read or write a table directly.
- **Players are anonymous.** The browser makes a random token and keeps it in `localStorage`. The database stores only its SHA-256 hash and hands back a public id.
- **Writes are validated in the database:** the day must be today (UTC, ±1 day), lies are 2–40 characters and pass a word filter, a lie can't be changed once written, and you can't pick your own lie.
- **`api/index.mjs`** has no dependencies. It allows only the origins listed in `ALLOWED_ORIGINS`, caps request bodies at 4 KB and limits each IP to 60 calls a minute.

The API reads two environment variables, set on the function and never committed:

| Variable | Value |
| --- | --- |
| `HW_DB_URL` | connection string for the `hw_api` role |
| `ALLOWED_ORIGINS` | comma-separated origins, e.g. `https://chrispivonka.github.io` |

To deploy, zip `api/index.mjs` and deploy it as a Neon Function on the project's branch, then put its URL in `API_URL` near the top of the script in `index.html`.

## Repository layout

```
index.html          The whole game: page, styles and script
questions.js        The question bank (99 sourced facts)
api/index.mjs       The API, a dependency-free Neon Function
db/migrations/      Tables, row-level security and the database functions
```

## Getting started

`index.html` and `questions.js` are the whole game: plain HTML, CSS and JavaScript with no build step. Open `index.html` in a browser, or serve the folder with any static server, to play locally.

- **Shared lie pool:** on the public site the game talks to a small API backed by Postgres on Neon. When the page runs as a claude.ai artifact it uses the artifact's shared database instead. If neither is reachable, the game falls back to single-player mode with pre-written decoy lies.
- **Question bank:** 99 sourced facts in `questions.js`, enough for 33 days before it repeats.

## How lies are picked

Each player's lie goes into the pool for that question. When you reach the "find the truth" step you see the real answer plus four lies:

- up to two player lies that have fooled the most people relative to how often they've been shown,
- one new or rarely shown player lie, so fresh lies get a fair test,
- pre-written decoys to fill any empty slots (this covers day one, before there are players).

Your own lie appears in the list but can't be picked.

## Content

Facts are written in our own words and link to a source (usually Wikipedia) so players can check them. Every new fact needs a source link before it goes in the bank. Add new facts to the **end** of `questions.js`: each day uses the next three entries, so inserting in the middle would change puzzles people have already played.

Hoodwinkle is an original game. It isn't affiliated with or endorsed by the makers of Balderdash, Fibbage or any other bluffing game.

## CI/CD and releases

CI and the site come from the shared [`chrispivonka/github-actions`](https://github.com/chrispivonka/github-actions) pipeline (`.github/workflows/pipeline.yml`), which detects the languages in the repo and runs the matching checks.

| Event | What happens |
| --- | --- |
| Pull request | PR title check, secret and vulnerability scans, workflow lint |
| Merge to `main` | CI, then a release; `feat`, `fix`, `perf`, `refactor`, `revert` or breaking changes also publish the repository root to GitHub Pages |
| Manual run | Republish a release tag (rollback) |

- The API is deployed by hand as a Neon Function (see [Architecture](#architecture)).
- PR titles must follow [Conventional Commits](https://www.conventionalcommits.org); the title decides whether a merge publishes.
- Dependabot opens weekly updates for GitHub Actions, and they merge themselves once the pipeline passes (`merge-when-green.yml`).

## Roadmap

- [x] Move the shared pool to a real backend so the public site has multiplayer
- [x] Server-side word filter and a report button
- [x] "Your lie fooled N people" summary when you come back the next day
- [x] Optional 30-second timer so players can't look answers up
- [x] Grow the question bank past a month (99 facts)
- [ ] Keep growing the question bank toward a year of facts, each checked against a source
- [ ] AI moderation check on new lies (needs an API key kept in the function's environment)

## Contributing

Issues and new facts are welcome. Every fact needs a source link, and new ones go at the end of `questions.js` (see [Content](#content)). Keep pull request titles in Conventional Commit form.

## License

Code is released under the [MIT License](LICENSE).
