# Changelog

## 2.4.2 - 2026-12-17

### Added

- Right after a successful `gg do push`, follow what the
`pm-repo-guide.md` of the ticket's project management repo says to do
once a ticket is pushed, and commit and push again if that changed
files: a new section `@pushed` in the development guide for AIs and in
`/gg-push`

## 2.4.1 - 2026-12-15

### Added

- After the publish, follow what the `pm-repo-guide.md` of the ticket's
project management repo says about finishing a ticket: a new section
`@finish` in the development guide for AIs and in `/gg-publish`

## 2.4.0 - 2026-12-10

## 2.3.0 - 2026-12-10

## 2.2.0 - 2026-12-07

## 2.1.0 - 2026-12-02

### Added

- The skill `/gg-maintain`: runs `gg do maintain` for the ocean, names the
repos whose pull requests need a manual merge, watches the run and merges
each green pull request once the user allowed it, else prints its link

## 2.0.0 - 2026-11-26

## 1.9.2 - 2026-11-26

## 1.9.1 - 2026-11-26

## 1.9.0 - 2026-11-25

## 1.8.0 - 2026-11-23

## 1.7.0 - 2026-11-19

## 1.6.2 - 2026-11-15

## 1.6.1 - 2026-11-15

## 1.6.0 - 2026-11-06

### Changed

- Tell the user to run `gg do publish -i <ticket>` from the workspace root,
because Windows cannot move a ticket folder a terminal sits in

## 1.5.1 - 2026-11-06

## 1.5.0 - 2026-11-06

## 1.4.1 - 2026-11-06

## 1.4.0 - 2026-11-03

## 1.3.0 - 2026-11-02

- Decide where new code goes before each change when the repo has the
architecture guide

## 1.2.0 - 2026-10-31

- Print the pull request URLs after `gg do review` and open each one
without auto-merge in the browser

## 1.1.1 - 2026-10-30

## 1.1.0 - 2026-10-26

- Open VS Code only when the user asks for it, not on every new ticket

## 1.0.0 - 2026-10-23

## 0.14.0 - 2026-10-23

## 0.13.1 - 2026-10-21

## 0.13.0 - 2026-10-21

## 0.12.0 - 2026-10-19

- The ticket plan names the requirements the ticket fulfils
- Engineer the requirements before planning a ticket when the project
management repo has none that cover it

## 0.11.1 - 2026-10-19

## 0.11.0 - 2026-10-19

## 0.10.0 - 2026-10-18

## 0.9.0 - 2026-10-15

## 0.8.1 - 2026-10-14

## 0.8.0 - 2026-10-13

## 0.7.1 - 2026-10-06

## 0.7.0 - 2026-10-04

## 0.6.0 - 2026-10-01

## 0.5.1 - 2026-09-22

## 0.5.0 - 2026-09-21

## 0.4.1 - 2026-09-15

## 0.4.0 - 2026-09-10

### Changed

- `ai-dev-guide` and `/ticket`: read the PM repo's `doc/guides/pm-repo-guide.md`
when it exists (shipped by `dna_plan`) — it says how the PM repo is
structured and how a ticket is planned there.

## 0.3.0 - 2026-09-09

### Added

- `dna/CLAUDE.md` — points the agent to the ai-dev-guide and the skills;
helix 1.6 writes it into the managed block of the consumer's `CLAUDE.md`.

### Changed

- `ai-dev-guide` and `/ticket`: choose the project management repo right
after creating the ticket and add it first, plan the ticket in the PM repo
optionally, and make the implementation optional — a ticket may end with
the PM repo alone.
- `install-gg-workspace-guide`: `gg do init workspace` instantiates
`dna_gg` in the workspace folder.

## 0.2.0 - 2026-09-07

## 0.1.2 - 2026-08-20

### Fixed

- The quick check pipeline ran `npx @tssuite/gg-js`, which npm reports as
deprecated ("Package no longer supported"). It now runs
`npx @tssuite/ggwsm`, the package that replaced it.

## 0.1.1 - 2026-08-19

### Changed

- Inherit scripts from `dna_scripts` instead of shipping its own copies.
Same files, same content — deduplicated across the family.
