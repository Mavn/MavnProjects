# AGENTS.md

Guidance for AI agents and developers working in **MavnProjects**.

## Repository status

This repository is a **skeleton** (initial commit from 2012). It currently contains only:

- `README.md` — project title
- `.gitignore` — paths typical of a **Yii Framework 1.x** PHP application (`protected/`, `assets/`, `themes/classic/views/`)

There is **no application source code**, dependency manifest (`composer.json`, `package.json`), tests, Docker config, or CI. Nothing can be linted, built, or run as an application until code is added.

## Intended stack (inferred from `.gitignore`)

| Layer | Likely technology |
|-------|-------------------|
| Language | PHP |
| Framework | Yii 1.x |
| Package manager | Composer (when `composer.json` exists) |
| Database | MySQL or PostgreSQL (typical for Yii) |
| Web server | Apache/nginx, or PHP built-in server for local dev |

## Standard commands (when application code exists)

Until `composer.json` and Yii entrypoints exist, these do not apply. After a Yii app is added, expect something like:

| Task | Command |
|------|---------|
| Install PHP deps | `composer install` |
| Dev web server | `php -S localhost:8080 -t .` (adjust document root per Yii layout) |
| Run tests | Project-specific (often `phpunit` via Composer scripts) |

## Cursor Cloud specific instructions

- **No services to start** in the current repo state. There is no `docker-compose`, no backend, and no frontend.
- **VM tooling**: PHP 8.3 CLI, Composer, and Git are available for when Yii/PHP code is committed.
- **Update script**: No dependency refresh is required until lockfiles (`composer.lock`, etc.) exist. The startup update script is a no-op (`true`).
- **Lint / test / build**: Not applicable until source and config files are added. Do not invent commands; add them to this file when the project structure is known.
- **If you add a Yii app**: Document the real `composer install` command, web document root (often project root or `public/`), database env vars, and any migration steps here.
