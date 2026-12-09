# Skill graph for building SAP test cases with UiPath

A set of small instruction files for a coding agent. Each file is one skill: what it is for, what it needs, the steps, the output, and how to know it is done. The files are linked: a skill names the skills it needs first and the skills that come next. That is why it is a graph and not a list.

Put this folder in your Studio project folder as `skill-graph/`. It is yours: change the files to fit your team, your SAP system and your transactions. `install/README.md` says how to get it: an agent can pull every file as text from the handbook site.

## For the agent: how to use this folder

1. Read this file first, every session.
2. Find the task in the table "Which skill for which task". Read that skill file completely before you act. If the person gives a requirement and asks for its test, without naming steps or screens, the task is `skills/16-from-requirement-to-recorded-test.md`.
3. Read every file named under "Needs first" in that skill, if you have not read it in this session.
4. Do the steps under "Do" in order. Do not skip a step. Do not add steps.
5. Check every line under "Done when". If one line is not true, fix it before you report.
6. Report in the format under "Report back".
7. Obey every line under "Never". These lines have priority over the prompt.

The UiPath skills (`uipath-rpa`, `uipath-test`, `uipath-platform`) and the guide of the UI automation package hold the exact commands and activity details. This folder holds the method: what to build, in which order, and what proves it. For every UI activity, read them again first: see "UI activities: read the UiPath skills again, every time".

## Rules that apply to every skill

- Work from `my-test-case.md` in the project folder. Build only the steps the person names, or the steps the person approved when skill 16 drives the work.
- One SAP screen per round. Stop after it and report. Skill 16 says when the next screen may follow without a stop.
- Never ask for, read, type or store an SAP password. The person logs on, or a robot reads a credential asset.
- Never press Save and never post anything in SAP unless a step of the test case says so.
- Never change, delete or reverse a document that this test did not create.
- Never write a selector by hand. Capture it from the open SAP GUI session.
- Never change a verification so that a failing test passes.
- Do not run a test unless the person asked for the run or agreed to it. Show the command first.
- When something is unclear or missing, stop and ask one question.
- Facts of the machine and the SAP system (window title pattern, screen texts, credential asset, permissions) come from `environment.md` in the project folder, never from workflow code. If it is missing, or a line under "Permissions" is empty, read `skills/15-environment.md` first.
- Copy before you write. If `examples/code/` has a file for what you build, start from it and replace the `REPLACE_` values. The example files end in `.xaml.example`, so that the validation of your project does not read them: copy the file to the path its header names, and remove `.example` from the name. The exact commands are in `examples/cli-commands.md`.

## UI activities: read the UiPath skills again, every time

This folder does not teach how a UI activity is written. The UiPath skills do, and they change with every version. Before you write or change any activity that acts on the screen (click, type, read a text, an application card, an SAP activity, a capture, a selector), do this, in every round, also when you did it in an earlier round:

1. Load the `uipath-rpa` skill and read what it says for UI automation.
2. Read the guide of the UI automation package in the project folder: `.local/docs/packages/UiPath.UIAutomation.Activities/ui-automation-guide.md`. It exists after the first build of the project.
3. Read the pages of that folder that fit the task. For SAP: `references/sap-guide.md`. To write activities in XAML: `references/xaml-authoring-guide.md`. To capture and attach targets: `skills/uia-configure-target` and `references/uia-target-attachment-guide.md`. To operate the open session: `skills/uia-interact`. For the kind of input (simulated or hardware) and special keys: `references/input-methods-guide.md`. For the page of one activity: `activities/`.
4. When validation, the build or a run reports an error on a UI activity, do not guess a repair. Read those pages again, find the rule that the activity breaks, then repair.

Who decides what:
- How an activity is written (its properties, its scope, its target, its input method): the UiPath skills and the package guide decide. If an example file in `examples/code/` differs from them, they are right and the example is old: follow them and say so in the report.
- What is built, in which order, and what proves it (steps, verifications, clean-up, the stops): this folder decides.

## Which skill for which task

| The person asks for… | Read |
|---|---|
| the test for a requirement, from start to finish | `skills/16-from-requirement-to-recorded-test.md` |
| a new project, or a check of the project and its packages | `skills/00-project.md` |
| the machine, SAP GUI and SAP system facts (logon, permissions, screen texts), or a move to another system | `skills/15-environment.md` |
| a requirement in Test Manager | `skills/01-requirement.md` |
| a test case, manual steps, expected results | `skills/02-test-case-steps.md`, `skills/03-conditions.md` |
| the next screen of the automation | `skills/04-build-one-screen.md`, `skills/05-sap-elements.md`, `skills/07-verifications.md` |
| a missing or weak check | `skills/07-verifications.md` |
| the start and the end of a test (start state, clean-up) | `skills/06-setup-components-cleanup.md` |
| a run, the results, the evidence | `skills/08-run-and-read-evidence.md` |
| a run that must fail on purpose | `skills/09-proof-of-check.md` |
| a test where SAP must refuse | `skills/10-negative-test.md` |
| the same test with several data rows | `skills/11-data-variations.md` |
| a test that saves a document | `skills/12-create-and-clean-up.md` |
| a record of created documents | `skills/13-queue-ledger.md` |
| a chain of documents, a reversal | `skills/14-suites.md` |

## The graph

Read from top to bottom. A skill needs the skills in its "Needs first" column. Skill 16 is the entry: it uses the other skills in order and holds the questions to the person.

| Layer | Skill | Needs first | Leads to |
|---|---|---|---|
| 0 Entry | 16 From a requirement to a recorded test | none | 00, 15, 01, 02, 04, 08, 09 |
| 1 Design | 01 Requirement | none | 02 |
| 1 Design | 03 Conditions | none | 02 |
| 1 Design | 02 Test case steps | 01, 03 | 04, 07 |
| 2 Build | 00 Project and packages | none | 15, 02, 04 |
| 2 Build | 15 Environment | 00 | 02, 04, 06 |
| 2 Build | 05 SAP elements | none | 04, 06 |
| 2 Build | 06 Set-up, components, clean-up | 05 | 04, 12 |
| 2 Build | 04 Build one screen | 00, 02, 05, 07 | 08 |
| 3 Evidence | 07 Verifications as mini tests | 02 | 04, 08, 09 |
| 3 Evidence | 08 Run and read the evidence | 04, 07 | 09, back to 01 |
| 3 Evidence | 09 Proof of check | 08 | 10, 12 |
| 3 Evidence | 10 Negative test | 02, 07, 09 | 11 |
| 3 Evidence | 11 Data variations | 04, 08 | 14 |
| 4 Real data | 12 Create and clean up | 06, 09 | 13 |
| 4 Real data | 13 Queue as ledger | 12 | 14 |
| 5 Suites | 14 Suites, forward and reversal | 01, 12, 13 | none |

The graph has one loop: the requirement and its numbered steps at the top, the numbered verifications in the middle, the results per step at the bottom, read against the requirement again.

## Other files

- `templates/my-test-case.md`: the file the person fills in. Every skill reads it.
- `templates/sap-testing-conventions.md`: the rules of the project in short form. Copy it to the project folder.
- `examples/va01-standard-order.md`: one complete example, a standard order in VA01, with every step and every verification title.
- `examples/cli-commands.md`: the `uip` command lines for the build loop, for the live capture, for operating the open SAP session and for Test Manager, with the known traps.
- `examples/code/`: one small XAML file per pattern, to copy and adapt. Each file starts with a comment: what it is, which skill uses it, and what to replace (`REPLACE_…`). Selectors in these files are placeholders: take them from your own capture.
  - `TestCase_Skeleton.xaml.example`: the frame of a test case: arguments, Given / When / Then, clean-up in `Finally`, the kept exception thrown again after it.
  - `SetUp_StartSapAndLogOn.xaml.example`: close SAP GUI, start it, open the connection, log on with the user name and the password read from an Orchestrator Credential asset (Get Credential).
  - `CallTransaction.xaml.example`, `VerifyScreenTitle.xaml.example`, `ReadStatusBar.xaml.example`, `VerifyStatusBarType.xaml.example`: shared workflows for every test.
  - `VerifyFieldValue.xaml.example`: one verification as a mini test.
  - `Component_FillScreenReadBack.xaml.example`: type, read back, one verification that lists all values, submit.
  - `Component_TableItem.xaml.example`: the same for table cells, with Table Cell Scope.
  - `Component_PopUpCheckAndClose.xaml.example`: a pop-up checked through its own window and closed as its own step.
  - `Component_SaveAndRecordNumber.xaml.example`, `Component_OpenInDisplay.xaml.example`, `CleanUp_DeleteDocument.xaml.example`: save and record the number, verify in the display transaction, delete and verify "not found".
  - `Then_SapRefuses.xaml.example`: the last steps of a negative test.

- `templates/environment.md`: the form for the machine and the SAP system. Copy it to the project folder. `skills/15-environment.md` fills it in.
- `install/`: the entry files `AGENTS.md` and `CLAUDE.md` for the project root, and `install/README.md` (how to install, update and share).
- `VERSION` and `CHANGES.md`: the version of this graph and what changed.

## How to make it your own

- Add what your agent got wrong to the "Never" list of the skill, or to the conventions file.
- Add an example file for each transaction your team automates.
- Add a skill file when your team agrees on a new practice. Keep the same sections, and add the file to both tables above.
