# AGENTS.md

Rules for AI coding agents working in the ktisigonos workspace: kosm, its packages, the looks and the kosmoi, one git repo each, side by side in one folder. This file holds what every repo shares, whatever its language. Paths here and in the files it points to start at the workspace folder (`agents/general.md`), except a repo's own files, which are at that repo's root.

Read and follow first, in full:

- @general.md - rules for every project (git, one step at a time, questions, dependencies, style, testing, workflow)

## Finding your way

- Agents start in the workspace folder and may work in any repo a task needs. Each repo is the folder of its name (`kosm/`, `kosm_kitty/`).
- **Open only the repos the task touches.** Never search, list or read across every repo: there are dozens, and most hold nothing the task needs. Search one repo at a time, and name the folder in every search.
- Before working in a repo, read its own `AGENTS.md` where it has one (`kosm/AGENTS.md` also covers every repo built on kosm), and `agents/languages/<language>.md` for each language you write in it (`zig.md`), with the notes file it names.
- A step's `TODO.md`, `DESIGN.md` and the like are the repo's own, or the ones its `AGENTS.md` names.
- Git commands run in the repo they are about (`git -C kosm_kitty log`). A change spanning repos is committed in each of them, separately.

## Every repo

- **Names** are bare identifiers, lowercase, with an underscore between words (`kosm_oh_my_posh`, `kosm_counter_strike_2`), the same for the folder, the remote and the package.
- **Remotes** are `https://git.nnstdios.com/ktisigonos/<repo>`, on branch `master`. The human creates a new repo's remote and pushes it first.
- **The dedication.** Every README ends with the dedication: the last section of kosm's README, from its cross heading to the end, copied byte for byte. A new repo gets it in its first README.
- **Shared rules live here**, a language's in `agents/languages/`. A repo's `AGENTS.md` holds only what is its own, and its `CLAUDE.md` is `@AGENTS.md`.
