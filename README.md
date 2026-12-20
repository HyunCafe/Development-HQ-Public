# ![Development HQ — Workspace maintenance for Windows](media/development-hq.webp)

I built **Development HQ** to keep track of what needs updating across my projects. From one window I can trace a changed file, update the copies that depend on it and see what still needs my attention.

[![Branch Map with six branches and 25 sample checks. Skills Library is selected. The right panel lists three eligible targets and two destinations that need attention.](media/branch-map.webp)](media/branch-map.webp)

*Branch Map and the Change Desk. The purple branch is my selection. The panel on the right shows what the Update button would run.*

**Visual case study** · [One edit, six files](#one-edit-six-files) · [Selective retry](#when-one-check-fails) · [Watch the GIF](media/selective-retry.gif) · [Inside HQ](#inside-hq)

The app and source are private. These captures show HQ’s actual interface running in Chromium with a simulated desktop connection and fictional workspace data. The retry example runs HQ’s built-in sample projects. Select a screenshot to enlarge it.

## One edit, six files

I keep a library of instructions for AI coding tools. I package each guide separately and also include it in a shared reference collection called **Project Sources**. I used to spend longer checking scripts and folders for stale copies than I spent editing the guide.

Here I’ve edited one guide called `release-notes`. **Only one of the twelve skill packages needs rebuilding.**

[![Control Grid filtered to six Skills Library checks. The source changed, the package and Project Sources are held, and the cloud copy is unverified.](media/control-grid.webp)](media/control-grid.webp)

In **Control Grid**, two rows say both *Held* and *Update ready*. The files are waiting on an input, and HQ has a plan to rebuild them in order. Filtering the grid keeps my selection intact.

### Trace the dependencies

[![Project Sources depends on the edited source, the package and the library tools. Drive and the Hyper-V guest each require separate permission.](media/dependencies.webp)](media/dependencies.webp)

**Dependencies** shows that the shared export needs the new ZIP. If I exclude that ZIP, HQ holds the export and the delivery that depends on it. Seeing a destination here doesn’t give HQ permission to write to it.

### Review the files and the destinations

[![The local preview lists one ZIP, three Markdown files, an export archive and a manifest. The destination panel has Obsidian selected, Drive off and the virtual machine unpaired.](media/review-and-access.webp)](media/review-and-access.webp)

*Three views from the same simulated plan, arranged together. The numbered headings are annotations.*

The project’s own tools prepare the files in a temporary folder. The **local preview** lists six changes and 34 unchanged files. I can cancel here or update just the local files. HQ checks each replacement and writes the manifest last, so an incomplete set can’t pass as finished.

The broader **Skills Library** action also includes my Obsidian copy. Drive is off and the virtual machine is unpaired. I can allow Drive for this branch alone or include it in **Update All**. Even then, checking a mounted folder can’t confirm the file reached the cloud.

## When one check fails

Atlas and Drift share a catalog. Atlas produces a guide and an index. Drift produces a report. In HQ’s built-in trial, the report deliberately fails its first verification.

[![First run with three Skip labels and Retry beside Drift’s report. After retry, all four rows say Skip and zero tasks are due.](media/before-and-after.webp)](media/before-and-after.webp)

*Two captures of the execution panel from a run in temporary storage. The headings are annotations.*

On retry, **only Drift’s report ran again**. The catalog, guide and index kept their original contents and modification times. Their verification records did too.

[Watch the 9-second walkthrough](media/selective-retry.gif) · Captured trial states with added captions and click indicators.

## Comparing and undoing changes

I also use HQ to compare project data and saved focus sessions with Notion. Another part of HQ imports Word documents into Obsidian. Those actions need different safeguards.

[![Notion comparison finds one project difference and makes no writes. The Word restore dialog warns that later edits prevent recovery.](media/compare-and-restore.webp)](media/compare-and-restore.webp)

*Two separate R3 dialogs with simulated data and added labels. Neither action changed any files or accounts.*

**Compare saved history** checks what reached the cloud. It can’t see timer entries still waiting in a browser. A Notion write has no local Undo, so an uncertain result needs a separate check before another attempt.

For a **Word import**, I can restore the last batch. If I’ve edited an imported note since then, HQ stops to preserve that work.

## Inside HQ

HQ started as a set of read-only checks. A tree made my projects easy to find, but I still had to remember which files depended on each other. I added a dependency view and kept the selection consistent as I moved between the map and the grid.

[![Local Skills workflow. The Windows host sends a request over a private pipe. The Python worker checks the plan, project tools stage files, and HQ checks the outputs before reporting the result.](media/architecture.webp)](media/architecture.webp)

*Simplified architecture of a local Skills update.*

The desktop shell uses **C# and WebView2**. The interface requests a specific action. A **Python worker** checks the saved selection, exclusions, current inputs and permissions again. Each project keeps its own build tools. Registering a new project doesn’t give its scripts permission to run.

### Safeguards and trade-offs

- **An empty selection stays empty.** Clearing the last marked row leaves nothing selected. Switching views can’t silently expand that to the whole workspace.
- **An interrupted build needs a checkpoint.** I can resume a local Skills update or restore the previous outputs if they still match the recovery record.
- **Fewer requests for unchanged projects.** In a matched test with all projects current, batching cut Notion requests from 20 to 9. For an edit, HQ still reads the individual project immediately before writing and checks it again afterward.

## My role and testing

I chose the workflows, shaped the layout and decided which actions I was comfortable grouping together. I used AI extensively to write and revise code, develop tests, work through failures and prepare these captures. I ran the Windows builds on my own setup and used those results to guide the next changes.

After the latest upgrade, I verified startup, saved permissions and recovery records on Windows. The read-only check matched my saved project and focus data. The Notion example above uses a fictional difference to show the review step.
