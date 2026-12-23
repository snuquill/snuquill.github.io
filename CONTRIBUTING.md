# Contributing

Everything on the `main` branch is public within minutes. Choose the path that matches your change.

## Content changes

Articles, staff, editions, and homepage picks follow the [publishing guide](docs/publishing.md). Experienced editors can commit these directly to `main`. If this is your first time, use a pull request so that a Website Administrator can check it.

## Design and code changes

Changes to `_layouts`, `_includes`, `assets/css`, `_config.yml`, or `index.html` affect many pages at once. Always use a pull request:

1. Create a branch named `your-name/topic`, for example `minji/fix-footer`. The name shows whose work it is and what it does.
2. Preview the change by following the [development guide](docs/development.md).
3. Complete the [checks before you merge](docs/development.md#checks-before-you-merge).
4. Open a pull request. Say what changed, why, and how you checked it.
5. Ask another person to review it.

## Commit messages

Write what the commit does, for example `Add article 241` or `Fix the empty last page in Opinion`. Avoid `Update 241.md`, because it does not tell the next person what changed.

## Keep the documentation true

If a change makes a page in `docs/` wrong, fix that page in the same pull request. Delete instructions that no longer apply.

## Never commit

- Passwords, access keys, or recovery codes. This repository is public, and its history keeps deleted files.
- Personal phone numbers or private contact details.
- Photos straight from a camera, or magazine PDFs. Store them in S3.
