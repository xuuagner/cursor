# Standard Operating Procedures

This file is the plain-English operating guide for the public `xuuagner/cursor` workspace. Cursor agents also follow [`.cursor/rules/standard-ops.mdc`](.cursor/rules/standard-ops.mdc). Active work that already has its own repository is indexed in [`PROJECTS.md`](PROJECTS.md).

This hub is public. Do not commit private notes, personal names, local machine paths, or secrets into `notes/` or `sandbox/`.

## Default workspace across devices

Use this repository as the default Cursor workspace on the Predator 16S laptop, Z Fold 7, and S23 Ultra.

1. Clone `xuuagner/cursor` once on the laptop and open that folder in Cursor.
2. Pull `main` before starting a session so every device sees the same hub files.
3. Work on a branch, then open a pull request into `main`.
4. Keep project code in the dedicated repository listed in [`PROJECTS.md`](PROJECTS.md). Open that repository separately when the work already has a home.

This Git workspace stays separate from the existing single-vault Obsidian setup:

- Keep the Obsidian vault in its own folder. Do not nest this repository inside the vault, and do not nest the vault inside this repository.
- Use Obsidian for long-form personal notes in that vault. Use `notes/` here only for short planning and research tied to Cursor work.
- If a thought belongs in both places, copy it on purpose. Do not point both apps at the same files.
- `.gitignore` already excludes Obsidian workspace cache files (`.obsidian/workspace.json` and `.obsidian/workspace-mobile.json`) so a later reference cannot create sync conflicts.

## Catch-all folder rules

| Folder | Use it for | Leave it when |
| --- | --- | --- |
| [`sandbox/`](sandbox/) | Experiments, prototypes, scratch scripts, and one-off spikes | The idea becomes a deployable product or a multi-session project |
| [`notes/`](notes/) | Quick planning notes, research scraps, and session outlines | The note is really vault material, or the project graduates to its own repository |

Rules:

- Put each experiment in `sandbox/<topic>/`.
- Put each short note in `notes/`.
- Do not commit private notes, personal names, local machine paths, or secrets into `notes/` or `sandbox/`.
- Do not create folders here that duplicate `Pinochle-Web`, `dragonbrowser`, `foldcomic`, `chuurch`, or `Hundred-Aces`.
- After graduation, add the new repository to [`PROJECTS.md`](PROJECTS.md) and remove the leftover sandbox copy.

## New repository launch checklist

Use this list when work graduates out of this hub.

1. **Visibility:** choose Public or Private before the first push.
2. **Default branch:** keep `main`. Use SHA-1 as the default object format unless there is a specific reason to change it.
3. **`.gitignore`:** add it before the first commit. Confirm secrets, build output, and local IDE files are ignored.
4. **`LICENSE`:** choose MIT for open reuse, or All Rights Reserved when the work should stay closed.
5. **`README.md`:** describe the project, how to run it, and the live link if it is deployed.
6. **`main` branch ruleset:** require pull requests, block force pushes, and protect `main` from direct commits.
7. **GitHub email privacy:** keep the account email private and use the GitHub `noreply` address on commits.
8. **Index:** add the repository to [`PROJECTS.md`](PROJECTS.md). Do not keep a second copy of the code in this workspace.

## Security and secrets baseline

- Never commit `.env*` files, API keys, tokens, private keys, or keystores.
- Keep `service_role` keys and other privileged credentials server-only. Browser and mobile clients may use public anon keys only.
- Verify `.gitignore` before the first commit. The baseline in this repository already ignores `.env`, `.env.*` (except `.env.example`), `*.pem`, `*.key`, `*.jks`, `*.keystore`, and `key.properties`.
- Keep personal names and local machine paths out of this public repository, including branding, code, READMEs, `notes/`, and `sandbox/`.
- If a secret is committed by mistake, rotate it immediately and remove it from Git history before sharing the repository.
