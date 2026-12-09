# Install the skill graph

The skill graph is a folder of text files for a coding agent. It goes into your Studio project as `skill-graph/`. Every person on the team has their own copy in their own project.

Nothing is executed during the install: no script, no installer. The files are text, and they are copied.

## What ends up in your project

```
<project folder>/
  project.json
  AGENTS.md                       agent entry file (only if it was absent)
  CLAUDE.md                       agent entry file (only if it was absent)
  my-test-case.md                 yours: the test case you fill in
  sap-testing-conventions.md      yours: the rules of your project
  environment.md                  yours: the facts of your machine and SAP system
  skill-graph/                    the graph: skills, templates, examples, install
```

The three files in the project root start as copies of `skill-graph/templates/`. They are yours. An update never overwrites them.

## Two ways to get the files

### 1. The agent pulls the text from the handbook

The handbook publishes every file of the graph as plain text, in the folder `skill-graph-text/` of the site:

- `skill-graph-text/manifest.txt` lists the files, one path per line.
- Each file is at `skill-graph-text/<path>.txt`. For example, `skills/05-sap-elements.md` is at `skill-graph-text/skills/05-sap-elements.md.txt`.

If there is no Studio project yet, create it first (`skills/00-project.md` says how), and pull the graph into the folder that holds `project.json`.

Open the project in your coding agent and write (the Agenda page of the handbook shows this prompt with the address filled in):

> Pull the skill graph into this project as text. Download `<address of the handbook>/skill-graph-text/manifest.txt`. For each line in it, download `<address of the handbook>/skill-graph-text/<line>.txt` and save it unchanged as `skill-graph/<line>` in the project folder. Use a plain download that keeps the text exactly, not a tool that summarises pages. Do not overwrite a file of mine without asking. Then read `skill-graph/install/README.md` and do the steps under "After the files are in place".

Example with a concrete address and the same line with placeholders:

```
https://example.github.io/sap-testing/skill-graph-text/skills/05-sap-elements.md.txt   ->   skill-graph/skills/05-sap-elements.md
<address of the handbook>/skill-graph-text/<path>.txt                                  ->   skill-graph/<path>
```

If the agent cannot reach the site, open a file address in your browser, copy the text, and paste it to the agent with the path it belongs to.

### 2. Copy by hand

If downloads are allowed on your machine, download the zip from the handbook and unpack it so that the project folder holds `skill-graph/README.md`.

## After the files are in place

A person or the agent does these steps. They only copy files.

1. Check that every line of the manifest has its file in `skill-graph/`, that `skill-graph/VERSION` exists, and that `skill-graph/` sits beside `project.json`.
2. Copy `my-test-case.md`, `sap-testing-conventions.md` and `environment.md` from `skill-graph/templates/` to the project root. Do not overwrite a file that is already there.
3. Copy `skill-graph/install/AGENTS.md` and `skill-graph/install/CLAUDE.md` to the project root. If the project already has such a file, add the lines of `install/AGENTS.md` to that file instead.
4. Report what was copied and what was skipped.

## First steps after the install

1. Open the project in your coding agent. It finds the graph through `AGENTS.md` or `CLAUDE.md`.
2. Ask it to set up the environment. It follows `skills/00-project.md` and `skills/15-environment.md`: it reads what it can on its own (operating system, UiPath versions, the project and its packages), adds a package the SAP tests need if it is missing, asks you for the rest, and writes `environment.md`.
3. Fill in `my-test-case.md` and start with the first screen.

## Other agents

An agent finds the graph if it reads a project instruction file. If your agent reads another instruction file than `AGENTS.md` or `CLAUDE.md`, paste the lines of `install/AGENTS.md` into it. If your agent reads none, start the session with: "Read `skill-graph/README.md` first, then `environment.md`."

## Update to a newer version

The graph has a `VERSION` file. `CHANGES.md` lists what changed.

What your team owns, and an update never touches:
- `environment.md`, `my-test-case.md` and `sap-testing-conventions.md` in the project root.
- Every file you added to `skill-graph/`. Give your own skills numbers from 20 up (`skills/20-...md`), and put your own examples in `examples/`. Numbers 00 to 19 belong to the graph.

How to update:

1. Compare `skill-graph/VERSION` with `skill-graph-text/VERSION.txt` on the handbook. If they are the same, stop.
2. Ask the agent: "Pull the new version of the skill graph into a new folder `skill-graph-new/`, with the manifest as before. Compare it with `skill-graph/`. Show me the list: new files, changed files, and files I changed myself. Change nothing yet."
3. Decide with the list. For a file you did not change, take the new one. For a file you changed, let the agent carry your change over into the new file, and read the result.
4. When `skill-graph/` is complete, remove `skill-graph-new/`.

The new templates are not copied over your project root files. If `CHANGES.md` says a template changed, compare `skill-graph/templates/` with your file and add what is new.

To avoid merge work: put your own rules in `sap-testing-conventions.md`, or in a new skill file, and not in the graph files.

## Share your team's copy

The copy in your project is yours. To pass it on, commit it to your own repository: `skill-graph/`, and the three files of the project root (`my-test-case.md`, `sap-testing-conventions.md`, `environment.md`). They hold no password. A colleague gets it with the repository, as text.

Write your own changes in a new file, `skill-graph/TEAM-CHANGES.md`: date, file, what you changed and why. The next person sees it, and an update does not remove it.

Keep the `VERSION` file as it is: it tells which version of the graph your copy is based on.
