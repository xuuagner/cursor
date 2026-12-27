# cursor

Public default Cursor workspace and catch-all hub for `xuuagner`. Use this repository for new ideas, scratch scripts, research, and work that does not yet have its own dedicated repository or project folder.

This repository is public. Do not commit private notes, personal names, local machine paths, or secrets into `notes/` or `sandbox/`.

Established projects stay in their own repositories. See [`PROJECTS.md`](PROJECTS.md) for the index. Do not copy those projects into this workspace.

## Folder map

| Path | Purpose |
| --- | --- |
| [`STANDARD_OPS.md`](STANDARD_OPS.md) | Plain-English operating procedures for this hub |
| [`PROJECTS.md`](PROJECTS.md) | Index of active repositories and holding projects |
| [`.cursor/rules/`](.cursor/rules/) | Always-on Cursor rules for agents working in this workspace |
| [`sandbox/`](sandbox/) | Experiments, prototypes, and scratch scripts |
| [`notes/`](notes/) | Quick planning and research notes |

## Open and pull on a laptop

Clone once, then open the folder in Cursor:

```bash
git clone https://github.com/xuuagner/cursor.git
cd cursor
```

Before each later session, update `main` cleanly:

```bash
git checkout main
git pull origin main
```

Create a branch for changes, then open a pull request into `main`. Operating rules, graduation steps, and the secrets baseline are in [`STANDARD_OPS.md`](STANDARD_OPS.md).
