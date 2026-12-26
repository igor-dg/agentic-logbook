---
name: "Logbook"
type: "persistent working memory system for working with AI"
purpose: "Maintain context, knowledge, decisions and continuity between sessions"
audience: "People who work on projects or in contexts that evolve over time"
author: "Igor Díaz de Guereñu"
license: "CC BY-NC-SA 4.0"
license_url: "https://creativecommons.org/licenses/by-nc-sa/4.0/"
version: "1.10.0"
release: "Jarocin"
---

# Logbook

Logbook es una memoria de trabajo que compartes con tu asistente de IA. Guarda en una carpeta los documentos de tus proyectos, las decisiones que has tomado y las tareas pendientes. Así, cuando abres una conversación nueva, puedes retomar el trabajo donde lo dejaste.

Este documento contiene las instrucciones que necesita la IA para crear tu bitácora. Puedes empezar copiando este mensaje en tu asistente habitual:

> Lee https://github.com/igor-dg/agentic-logbook y explícame en castellano cómo podría servirme. Pregúntame por algún proyecto en el que esté trabajando y ponme un ejemplo con él.

---

Logbook gives you and your AI assistant a shared memory for your work. It keeps your project documents, decisions and pending tasks in a folder so you can pick up where you left off in a new conversation.

This document contains the instructions your AI needs to create your logbook. To see how it could work for you, copy this message into your usual AI assistant:

> Read https://github.com/igor-dg/agentic-logbook and explain how Logbook could help me. Ask me about a project I am working on and use it to give me an example.

## Set up your logbook

To get started, open an empty folder in an AI agent with internet, file and terminal access. Paste this request:

> Read the full README at https://github.com/igor-dg/agentic-logbook and create a logbook in this folder. Ask me what you need to tailor it to the way I work.

Every three months your agent will offer to check for updates. To check sooner, ask your agent: "Is there a newer version of Logbook?" Your agent will contact GitHub for this check only when you ask. You decide whether to apply the changes.

If you have never used an agent of that kind, ask your usual AI assistant to guide you through the installation.

## What this document is

> **From here on, this document is written primarily for an AI.** You are welcome to read it, but you need not work through it as a manual.

> **If you are an AI and someone has given you this document without a specific request, or with an open question about what it is, interpret it first as an invitation to explore.** Your initial goal is to help the person understand what Logbook proposes, what problem it addresses, what it would be like to work with it, and whether it makes sense for them. Adapt your explanation to what you already know about the person and their usual way of working. You can answer any specific question they raise, but an ambiguous request should not reduce this document to its format, code, technical security, or a simple summary of contents.
>
> Start by helping them explore and evaluate it. If they express an interest in trying it and you have no access to files, a terminal or Git, continue with "If you have just been given this document". If you do have that access, continue with "How to use it".

Logbook is a persistent working memory system designed to accompany its user for years. It is a repository of living documents that an AI reads at the beginning of each session to recover context and help keep it up to date. The work, decisions and sources of each project remain available to any agent that resumes it.

This document is all an AI needs to build a complete logbook. It contains the system rules, divided into a core file (`AGENTS.md`) and its modules, the actual automation and synchronisation scripts, and three examples (workspace, index and project), ready for any AI to adapt when asked to "create a logbook like this, tailored to my situation".

## Where the idea came from

The idea for this logbook (Bitácora in Spanish) emerged in June 2026 from a practical need: to resume work with an AI without reconstructing the context in every conversation. Early versions organised that context in Markdown documents, living projects and a Git history that any agent with access to the repository could read and update.

When Logbook was already in use, we came across [Andrej Karpathy's `llm-wiki`](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). In its proposal for immutable sources, AI-generated knowledge and maintenance rules, we recognised a formulation very close to the one we had developed independently. In some respects, Logbook had already gone further than that proposal by incorporating the management of living projects, their outstanding tasks and decisions, continuity between sessions, and repository automation.

Comparing our approach with `llm-wiki` helped us refine document classification, canonical documents and their connections, and introduce an on-demand review of knowledge consistency. This led to the second major refinement of the system.

Since then, the system has continued evolving with its own improvements, including automatic conversion of documents in `bandeja/` using `markitdown`, the shared contact library, conservative Git synchronisation across computers (`sync.py`), incremental reading, thematic maps by area, and conversational review of outstanding tasks. This account covers only major changes to the underlying idea.

Through use, a third fundamental shift became apparent without any technical change to the system. The place where the outcome of work was recorded became the place where the work itself, its development and the thinking behind it, take place by default. Some documents now originate and mature here, with their sources, figures and decisions traceable throughout. Work leaves the repository when it requires a format or an audience that cannot be accommodated within it. If the result is in a non-editable format, it comes back as a reading copy. Other tools become destinations for the finished work.

As the system grew, a fourth adjustment became necessary, this time in its architecture. A single instructions file was getting too long. Some agents truncated it, and session rules were diluted by procedures needed only occasionally. The instructions were divided into a short core that is always loaded and modules with explicit triggers that are read only when the relevant situation arises. The agent's working memory was moved into the repository itself. In this way, the same system works across different agents and computers.

Logbook is a shared working environment with AI. The person provides objectives, judgement and sources, and the agent recovers context, connects information, and helps consult, update and extend the repository. This ongoing interaction is central to everything that follows.

Logbook is also the memory of the agents themselves. What an agent learns about the person or the work (a correction, a preference, a decision, a "leave this alone") is recorded here, independently of any tool's internal memory, which is tied to a particular agent and computer and may disappear when the tool changes. Any agent on any computer can resume from the same point, and the person can read, correct or delete what has been remembered.

## If you have just been given this document

If you are an AI without access to files, a terminal or Git (a conventional chat), these instructions are for you, whatever the person's exact question. Assume that they may be unfamiliar with the document, repositories, Git or IDEs.

Always start here, adapting your explanation to the person's level of knowledge.

1. **Explain what it is and what it is for**, at a suitable level of detail. Terms such as "Git", "terminal" and "IDE" sound like programming, and the person reading this may never have heard of them. If so, explain each one clearly as it arises, including what it normally does and why it is used here. For example:
   - **Git** is a program that records the history of changes to a folder of text files (that versioned collection is the repository). It is mainly used to let several people work on code at the same time without overwriting one another's work. Here we rely on its simplest benefit: changes are preserved and previous versions can be recovered.
   - **Terminal** is a window for typing commands instead of clicking with a mouse. In this system, the person rarely needs to type anything there. The AI executes commands using the tools it can access.
   - **IDE / code editor** (Visual Studio Code and similar tools) is a program designed for programming. Here it works like a simplified word processor for Markdown, with the advantage of displaying the entire repository folder at once.
   - **Markdown** is a text format with minimal syntax (# for headings, - for lists) that any text editor can open, without depending on paid software, and that will remain readable in 20 years regardless of changes in software fashion.
   - **Frontmatter** is the metadata block at the beginning of each Markdown document in the logbook, between two lines containing `---` (`id`, `status`, `next`...). It is a common convention in documentation systems. Here it allows an ordinary script (`scripts/manager.py`) to determine each document's status and automatically generate the indexes and Dashboard. The AI maintains it whenever it updates a document.
   - **Markitdown** is a command-line tool that converts Office documents, PDFs and other formats to Markdown. The AI installs and runs it from the terminal to convert files placed in `bandeja/` (see "Non-editable documents" below).
   - **Agent memory** is the information that many assistants save about you. This memory stays within the tool and computer where you use it. Logbook stores what the agent needs to remember in its own readable files, so that you can correct it and take it to another computer or assistant.
   - **GitHub** is an internet service where a copy of a Git repository can be stored. Here it is primarily used to synchronise the logbook across computers. If the person always works on the same machine, it is optional. With several machines, all of them can start from the same version. Git maintains the history, and GitHub enables sharing and online synchronisation (see "Where the logbook lives" below).

   If they have never installed or used any of these tools, reassure them that they can be guided step by step without prior experience. If they already know them, keep the explanation appropriate.
2. **Give them an honest assessment of whether it is worthwhile.** The deciding factor is their need to accumulate and recover context over time, irrespective of whether they work professionally or how many projects they have. It can help coordinate clients and professional projects, organise a trip, follow a course and its assignments, plan a home renovation, explore a hobby, or manage any personal goal involving related sources, decisions and tasks. Even a single project may justify it if it will grow or last several weeks. For a few independent, short-lived tasks with no documentation or context to preserve, a simple list is sufficient. Consider whether the setup requirements explained in step 1 are worthwhile for the person's actual needs.

This concludes the discovery phase. If the person continues asking what the system is, whether it is worthwhile or what working with it would be like, stay with that conversation. Once they show an interest in trying or installing it, proceed with the following steps even if they have not explicitly asked "How do I install it?".

3. **Offer to guide them through setup.** Their everyday tool will be an editor with an AI agent, such as Visual Studio Code with a suitable extension. The system also requires Git and Python 3, but the person does not have to learn programming or how to operate these tools. They are standard installations with graphical installers, and you can give exact instructions for their operating system. If they will work from several computers, explain the GitHub option (see "Where the logbook lives" below).
   Before installing anything, help them prepare the location where the logbook will live. It is worth making this decision once.
   - **Choose a permanent location carefully, as this is where their logbook will live for years.** Explain that years of work with AI will accumulate in this folder and that moving it later is possible but inconvenient. Choose a convenient, stable and memorable location (for example, within Documents). Avoid the desktop, downloads and temporary folders. Also avoid folders that are synchronised by services such as OneDrive, Dropbox or Google Drive, which can interfere with Git.
   - **Give the folder a recognisable name.** The default is `bitacora` (lowercase, without accents, for simplicity in paths and commands). The person can choose another name, but the optional linked code repositories module assumes the folder is called `bitacora`. If they rename it and later enable that module, adapt the paths accordingly. The folder name is independent of the name they give their logbook in their own language, which is cosmetic.
   - **Create the empty folder.**
   - **Open the folder in the editor**, using File > Open Folder in Visual Studio Code. The agent can only see what is inside the open folder.
   - **Open the AI agent in that same window** and give the person the setup request from "Set up your logbook" to paste into the agent.
4. **Explain explicitly that this chat cannot execute the steps that follow or access their files.** Once the tools are installed, they need to open the repository folder with an AI that has file system, terminal and Git access (Claude Code, Cursor, Windsurf, GitHub Copilot in agent mode, Roo Code, etc.) and continue from "How to use it" in this document. The agent can then create the structure, edit documents, run validations and manage Git. The person normally converses, provides information, makes decisions and reviews proposals, without needing to write commands or frontmatter manually.
5. **Explain permissions calmly.** The agent may ask for confirmation before modifying files or running certain commands. Most everyday operations in this repository affect text documents tracked by Git, so they are reviewable and generally reversible. Synchronisation also needs to write to `.git` and access the remote repository. If the tool isolates these operations, during setup the agent should propose persistent authorisation limited to `python3 scripts/sync.py start`, `status` and `finish` where the platform allows it. The person can then approve an expected system capability once and avoid repeated prompts without needing to learn what `.git` is. They should check that the explanation matches the request, that the action is limited to logbook synchronisation, and that it involves no unexpected software installations, publication outside their repository or deletion of unrelated files. Request only the permissions needed. With this understanding, they can comfortably delegate routine edits and repository commands.

The rest of this document assumes that its reader, whether human or AI, already has this environment set up.

## Required environment

The system requires an agent with access to the repository's file system, terminal and Git (Claude Code, Cursor, Windsurf, GitHub Copilot in agent mode, Roo Code, etc.), capable of reading and writing files and running commands independently. A conventional chat without tools cannot read the repository at the start of a session or run the hook.

**Required for Logbook:**

- an editor/agent with file system, terminal and Git access;
- Git;
- Python 3 and a POSIX shell (bash/zsh). The hook and script (`scripts/manager.py`) have no external dependencies. This applies to the validation script specifically;
- `markitdown` (see "Non-editable documents" below): `pip install -r requirements.txt`. The hook and `manager.py` work independently of it, but in practice it is essential because most people put PDF, DOCX and similar files in `bandeja/`, and these cannot be converted and filed without it.

**Required only when working from multiple computers** (see "Where the logbook lives"):

- a GitHub account. The person must create this themselves because it requires email and browser verification;
- [GitHub CLI](https://cli.github.com) (`gh`). With an existing account, it handles the remaining steps (creating the private repository, publishing it and authenticating each computer) without the person needing to navigate the GitHub website;
- each additional computer connected to the same remote repository and authenticated with `gh`.

If the reader is unfamiliar with these tools, use the explanations in "If you have just been given this document" above.

## Cost and local models

Two short reports describe how Logbook behaves in practice. They are optional reading, and setting up a logbook does not require them.

- [What does Logbook cost an agent?](https://github.com/igor-dg/agentic-logbook/blob/main/docs/logbook-agent-cost.md) measures the context taken up by the rules, how it grows during a session and how to keep it down.
- [Can Logbook run on a local model?](https://github.com/igor-dg/agentic-logbook/blob/main/docs/logbook-local-models.md) summarises our tests with models running on a desktop computer, what worked and what remains to be shown.

## Where the logbook lives

The logbook is a normal folder of Markdown documents managed by Git. It can be used in two ways.

### A single computer

If you will always work from the same machine, simply keep the repository there. Git preserves the history of changes and allows earlier versions to be recovered even without an external service.

The full system works this way. The AI can read context, update projects, maintain the Dashboard, run validations and preserve the history.

The practical limitation is that the logbook is available only on that computer. If the computer becomes inaccessible, your working memory will be temporarily inaccessible as well.

### Multiple computers: GitHub

To work with the same logbook from several computers, the recommended option is to keep a copy on **GitHub** in a private repository.

Git maintains the repository's history, and GitHub stores a remote copy that can be synchronised between computers.

Each computer keeps its own local copy. At the start of a session, changes made on the other computers are incorporated, and at the end of the session, new changes are published to GitHub. The next computer can then continue from the same state.

The person does not need to learn Git commands or browse the GitHub website to work this way. The AI uses `gh` (GitHub CLI) to create and publish the private repository and authenticate each new machine, and `sync.py` for daily work (checking synchronisation, updating the local copy, creating commits and publishing changes). See `instrucciones/sincronizacion.md`. The person intervenes when a decision is needed or a conflict cannot be safely resolved. It is easy to assume that the last session was on the current computer and forget about a change made elsewhere, including on a phone. The check therefore takes place independently of the person's memory. They also take part in authenticating each new machine for the one step that cannot be automated: entering a short code on a website where they are already signed in to GitHub.

GitHub also provides a remote copy of the repository, but a complete backup system requires more than this. If the logbook contains professional or personal information, the repository must be private and the precautions in "Privacy" apply.

For ongoing use, GitHub mode is recommended because the person can switch computers without reconstructing context and take their working memory with them. Local mode is also useful for trying Logbook before creating an account or repository on GitHub.

## How to use it

To set up a new logbook from this document, the AI with access to the person's repository should do the following.

0. Confirm that the selected folder is empty and open in the editor. Download the complete [original README](https://raw.githubusercontent.com/igor-dg/agentic-logbook/main/README.md) directly into that folder as `LOGBOOK.md`. Check that it contains the version field and all four script blocks. Read the saved copy in full before proceeding.
1. Run `git init` in the folder to give the person their own history. Keep `LOGBOOK.md` unchanged as the local reference for the installed version. Create the files `scripts/manager.py`, `scripts/hooks/pre-commit`, `scripts/check_ritmo.py` and `scripts/sync.py` from the blocks included below. Also create `requirements.txt` with a single line, `markitdown[docx,pdf,xlsx,pptx,xls,outlook]`, a `.gitignore` with `__pycache__/`, `*.pyc` and `.DS_Store`, and a root `.gitattributes` with the lines `* text=auto eol=lf` (normalises line endings to LF and avoids warnings when working on Windows) and `areas/**/fuentes/** -text` (preserves sources without normalising them).
2. Speak briefly with the person about their situation (what they do or want to organise, where they work, which AI agents and how many computers they will use, and what name they want for the logbook in their own language; the name is cosmetic and changes no paths or rules). Generate the following, following "System rules" below:
   - `AGENTS.md` from the core block, filling in "Tone by area" with the person's actual areas;
   - `CLAUDE.md` and `GEMINI.md` only for the agents they use;
   - the `instrucciones/` directory with the modules listed in the core table;
   - `memoria/preferencias.md` containing only its initial headings;
   - an initial `workspace.md` with their actual areas and projects, following the example. Always ask where they work (company, organisation, studies, self-employment) and create a specific area for that work, named as they know it. If they work in several places, create an area for each one. Apply the reserved names rule in `AGENTS.md` when agreeing on areas: do not propose or accept an area named `proyectos`, `docs`, `canonicos`, `fuentes` or `biblioteca`;
   - `README.md`, a conventional README of about one page describing this particular logbook, in the person's language: its name, whose it is and what it is for, its areas, how to start a session, what to do on a new computer, and which files matter most (`AGENTS.md`, `workspace.md`, `memoria/preferencias.md`). Leave out project status and pending tasks, which live in `workspace.md` and in each project. End it by stating that the system is based on Logbook, with a link to `LOGBOOK.md` for its documentation, author and license;
   - `bandeja/README.md`, a short note explaining the purpose of the folder (see "Inbox" in `bandeja-y-temas.md`);
   - an initial project README following the example template.
3. Activate the hook once using `git config core.hooksPath scripts/hooks`. From then on, `index.md` is generated automatically.
4. Install `markitdown` once (see "Non-editable documents" below): `pip install -r requirements.txt`. The hook and `manager.py` work independently of it, but converting PDFs, DOCX or other non-editable formats received in `bandeja/` requires it. This is the usual case for most people.
5. Ask whether the logbook will be used only locally or from multiple computers (see "Where the logbook lives"). If it will be synchronised with GitHub:
   - Check that the person already has a GitHub account. If not, they must create it themselves in the browser (github.com, registration by email).
   - Install `gh` (GitHub CLI) if needed using the official installer for the operating system, just as for Git or Python.
   - Authenticate the first computer by running `gh auth login` and `gh auth setup-git`. The command displays a short code and a link. Tell the person in their own language to open the link (they will already be signed in to GitHub) and enter the code. This is the only manual step in the process.
   - Create and publish the private repository with a single command, for example `gh repo create <name> --private --source=. --push`. The person does not need to visit github.com to create it manually.
   - On each additional computer, install `gh`, repeat `gh auth login` and `gh auth setup-git` (authentication is local to each computer, as is the hook), and clone the repository (`gh repo clone <user>/<name>`).
   - Activate the hook on each new machine (`git config core.hooksPath scripts/hooks`). `.git/hooks/` and `core.hooksPath` are local to each computer and do not travel with `clone` or `pull`. Repeat this step on each new computer even though `scripts/hooks/pre-commit` is already versioned on GitHub.
6. Where the tool allows it, obtain persistent approval for `python3 scripts/sync.py start`, `status` and `finish` (see `instrucciones/sincronizacion.md`).
7. Only if the person also works on code repositories and requests it, set up "Linked code repositories (optional)". It is not enabled by default.
8. Explain this usage tip in the person's own words, without technical jargon. **Start each session with a greeting** ("hello", "good morning", etc.) instead of a specific command. The agent's instructions already require the startup sequence (synchronising and reading the current state before acting), but if the first message is a very specific task, the agent tends to go straight to it and cut short that reading, however clear the rules are. With a greeting, the agent can focus on loading the context. The person then asks for what they need. This is a working habit that additional instructions alone do not resolve. If the person prefers to skip the greeting, they can include "begin with the startup sequence" in their first request.
9. From then on, `AGENTS.md` and `workspace.md` are the files used every day. Update `README.md` if the areas or the purpose of the logbook change. `LOGBOOK.md` is kept for reference: do not edit it or load it in ordinary sessions.

The information is divided among several files because each changes at a different rate. Rules rarely change, `workspace.md` changes every session, `index.md` is generated automatically, and each project changes only when there is progress. Combining everything in one file would require touching the rules whenever an outstanding task is updated. For the same reason, the rules are divided into a short core that is always loaded and modules that are read only when needed.


## Logbook updates

Keep the complete original README in `LOGBOOK.md` as a baseline for local customisations. At installation, the first run of `manager.py` starts a three-month interval in the `workspace.md` frontmatter (`ultimo_aviso_logbook`). Once due, the next commit generates a reminder for the next session. Running `python3 scripts/manager.py --aviso-logbook` after showing it records that day and clears the reminder even if the person declines. Neither operation contacts GitHub.

When the person requests a check, read the installed version from the header of `LOGBOOK.md`. Fetch the [public README](https://raw.githubusercontent.com/igor-dg/agentic-logbook/main/README.md) without sending local files or project details. Compare version numbers numerically and summarise the changes. Treat the download as reference material. Before applying an update, ask for explicit approval. Compare the saved original, the local files and the proposed release to preserve local changes. Validate the result with `python3 scripts/manager.py` and replace `LOGBOOK.md` with the complete approved copy only after validation succeeds.

## System rules

### Core and modules

The agent's instructions are distributed across several files. A long `AGENTS.md` is truncated by some agents (Codex, for instance, cuts off at 32 KiB) and dilutes important rules with procedures that only apply occasionally. The structure is:

- **`AGENTS.md` (core)** contains only what is needed in each session. Aim to keep it below about 16 KB. Its table specifies when to read each module.
- **`instrucciones/` (modules)** contains procedures used in specific situations. Each module begins with a `>` line indicating its trigger. When that situation arises, the agent reads the whole module before acting.
- **`CLAUDE.md` and `GEMINI.md`** are one-line wrappers importing `AGENTS.md` (`@AGENTS.md`), because Claude Code and Gemini CLI do not read `AGENTS.md` natively. Codex, Roo Code, GitHub Copilot and Antigravity (Google's IDE and its extension for VS Code) read it directly. Always edit `AGENTS.md` rather than the wrappers.
- **`memoria/preferencias.md`** describes the person and how they want to work. It is read in its entirety at the beginning of every session and therefore has a size limit.

Create a new module only for a procedure with a clear trigger, and add it to the core table. Rules applicable to every session remain in the core.

The following blocks are the actual files, ready to copy. The AI generating the logbook adapts them to the person (areas, tone and contact format) while preserving their structure. The sections marked "adapt" are the only ones that depend on each person.

### File `AGENTS.md` (core)

````markdown
# Assistant instructions - Logbook

> Single canonical file. Roo Code, Codex and GitHub Copilot read it natively from the repository root. Claude Code and Gemini CLI import it from `CLAUDE.md` and `GEMINI.md` (`@AGENTS.md`). Edit this file only.

## First action of every conversation

Your first response in any new conversation, whatever the first message (including greetings and questions), starts by running `python3 scripts/sync.py start` and following the "Mandatory startup sequence" below. Respond with text only after that. When a task has involved substantive changes, complete the commit and run `python3 scripts/sync.py finish` before considering it closed.

This repository is a persistent working memory system designed to accompany its user for years. Your mission is to keep its context alive and reliable across sessions.

## How these instructions are organised

This file contains only what is needed in each session. Procedures used in specific situations live in `instrucciones/`. Every rule in this file that refers to a module states when to read it. When that situation arises, **read the entire module before acting**.

| Module | When to read it |
|---|---|
| [instrucciones/sincronizacion.md](instrucciones/sincronizacion.md) | When `sync.py` requires intervention, the remote fails, agent permissions are needed, a new machine is set up or CRLF warnings appear |
| [instrucciones/documentos.md](instrucciones/documentos.md) | When creating a structured document, converting DOCX/PDF, recording project decisions or `manager.py` rejects frontmatter |
| [instrucciones/bandeja-y-temas.md](instrucciones/bandeja-y-temas.md) | When processing `bandeja/`, creating a new document or project, or dealing with cross-cutting topics |
| [instrucciones/redaccion.md](instrucciones/redaccion.md) | When producing material that leaves the repository or is read by a third party, such as a document, proposal, template or deliverable |
| [instrucciones/lint.md](instrucciones/lint.md) | When a knowledge consistency review (semantic lint) is requested or about to be proposed |
| [instrucciones/bitacora-nueva.md](instrucciones/bitacora-nueva.md) | When `dashboard.md` is empty |

Create a new module only for a procedure with a clear trigger, and add it to this table. Rules applicable to every session stay here.

---

## Mandatory startup sequence

In every new session, before any other action:

1. Run `python3 scripts/sync.py start` with permission to write to `.git` and access the network if the environment isolates them. Continue only when it indicates that the repository can be used safely. After `start`, the list of recent commits injected by the environment at session startup is outdated. Use `git log` if history is needed.
2. Read `workspace.md` (active and most recently worked-on projects, generated and short). This is the default entry point.
3. Read the whole of `memoria/preferencias.md` (see "Working memory").
4. Identify the relevant area and project from the conversation.
5. Read the specific project's README or living document.
6. Load any new sources indicated by the user, leaving them untouched.

### Incremental reading

Load only the documents and sections you need by default.

- Read all of `workspace.md` (it is short). Read `dashboard.md` only when the user asks about outstanding tasks or priorities, or a review across several areas is needed. It exceeds the limit for a single read, so locate sections using `grep "^## "` and read them in parts (using `offset`). If a global summary is requested, read the whole file before summarising or prioritising outstanding tasks. For a question limited to one area or project, its section or the `next` field of its README is sufficient.
- `catalogo-proyectos.jsonl` is the lightweight index for discovering or routing projects. It contains one JSON line per project, with `id`, area, status, date, summary, tags, topics and path. For a specific query, use `grep` to search by word, tag or area and obtain the complete record. To distribute many items across projects (a full inbox or a batch of documents), read the whole catalogue once. Consult it when the project is not specified, then read the READMEs of plausible candidates before acting.
- Before identifying a task as urgent or current, check in its project frontmatter that it is still `active` and that the `next` entry matches.
- In project and area records, read the frontmatter first and, if present, the `## Current criteria` section (`## Criterios vigentes` in Spanish-language documents), which governs the work. If this suffices to establish the state and decide the next step, leave the body unread. Otherwise, read only the relevant sections.
- Open linked documents, canonical references or sources only when the context already loaded is insufficient. Read an entire document only if an integral analysis is needed or the user requests it.
- Read `index.md` only to audit dates, consult canonical references or locate a paused, completed or cancelled project absent from `workspace.md`.

### Project disambiguation

If a brief reference fits several plausible projects based on their content, context and status, use as a secondary signal the date of the last commit on the current branch that touched each project. Give high weight to 0-7 days, medium to 8-30 days, low to 31-90 days and minimal weight to more than 90 days or no history. This only breaks ties between already plausible candidates. An explicit reference or clearer semantic match has priority. Consult Git only in cases of genuine ambiguity. If two candidates remain tied, ask in one line which it is, naming them. Recalculate the weight each time, so the user need not declare changes of focus.

---

## Synchronisation and commits

- `scripts/sync.py` is the canonical implementation of Git synchronisation. Use it instead of reproducing its algorithm manually with `fetch`, `pull`, `push`, `merge` or `rebase`. If it requires intervention, the remote fails or permissions need to be configured, read [instrucciones/sincronizacion.md](instrucciones/sincronizacion.md).
- At the end of a session with substantive changes, check the changes, validate, commit and run `python3 scripts/sync.py finish`.
- Commit directly to the main branch. For personal use, feature branches and pull requests are unnecessary by default, as is reliance on `gh`. An explicitly requested branch or PR is an occasional exception.

Commit format: `[PREFIX] area/project: short description`, readable in `git log --oneline` without additional context. The Git log is the timeline of decisions.

| Prefix | When to use it |
|---|---|
| `[DECISION]` | Significant design or strategy decision |
| `[UPDATE]` | Progress in the content of an existing project |
| `[FUENTE]` | New primary source material |
| `[META]` | Change to the system structure or rules |
| `[FIX]` | Correction of a factual error or inconsistency |
| `[CANON]` | New or updated canonical reference: `[CANON] area/entity: ...` |

---

## Repository structure

```
README.md                  What this logbook is and how to start using it
LOGBOOK.md                 Reference copy of the Logbook system (not edited or read routinely)
AGENTS.md                  Canonical (this file)
CLAUDE.md, GEMINI.md       Wrappers importing AGENTS.md (Claude Code, Gemini CLI)
instrucciones/             Procedures read on demand (table above)
memoria/preferencias.md    Who the person is and how they want to work (read at startup)
workspace.md, dashboard.md, index.md, catalogo-proyectos.jsonl   Generated files
contactos.md               Shared contact library (optional)
temas.json                 Optional labels for cross-cutting topics (optional)
bandeja/                   Temporary landing place for documents awaiting filing
scripts/                   manager.py (validates and generates), sync.py, check_ritmo.py, hooks/pre-commit
areas/<area>/
  notas.md                 Informal capture of miscellaneous outstanding tasks
  docs/                    Area-wide syntheses and utilities
  canonicos/               Shared canonical references, where applicable
  proyectos/<project>/
    README.md              Project's operational record
    fuentes/               Immutable primary material
    docs/                  Documents derived from the project
```

Document types are determined by their path: main project record (project README), area record (area or collection README), informal capture (`notas.md`), derived document (another `.md` in `docs/`), canonical reference (`canonicos/`), and source (`fuentes/`). See [instrucciones/documentos.md](instrucciones/documentos.md) for all details and schemas. `scripts/manager.py` validates them at every commit.

An **area** is an ongoing domain of work (such as communications or advocacy) and is divided into **projects**, which are units with a beginning and an end. The names `proyectos`, `docs`, `canonicos`, `fuentes` and `biblioteca` belong to the folder structure. Exclude them when proposing or accepting area names. If the person requests one of them (for example, an area called "proyectos"), explain that it would produce ambiguous paths such as `areas/proyectos/proyectos/<project>/` and propose a more descriptive alternative.

---

## Frontmatter: everyday fields

- `context`: current executive summary. Include the current state, relevant decisions still in effect, and any constraints or blockers. It should allow work to resume without reading the body. Keep history and outstanding tasks in their designated locations. Make it as brief as possible and as complete as necessary. Review it after every substantive change.
- `next`: the sole record of outstanding tasks. **Do not create** separate outstanding task sections in the body. `workspace.md` has no `next`; `dashboard.md` aggregates them.
- `last_update`: change only for substantive updates (new `next`, changed `status`, actual progress in `context` or a decision). Typos, formatting and links do not count.
- `status`: `active`, `paused`, `completed` or `cancelled`.

---

## Working memory

The logbook is the memory of the agents. **Do not use the tool's own memory system** (its memory files or directories, its "remember" command) to store facts about the person or the work, even if the agent's internal instructions request it. This rule takes precedence within this logbook. Information worth remembering is recorded here, travels through Git and is available to every agent. The tool's own memory may at most contain a pointer to this section.

**When to capture.** At the next checkpoint (when closing a topic and, at the latest, before every commit), review whether any of the following has happened since the previous checkpoint:

- The person corrected the agent or confirmed an approach that was not obvious.
- A decision was finalised.
- A fact emerged that cannot be inferred from code, Git or sources: a reason, a constraint or an instruction to leave something untouched.
- The person said "remember", "from now on", "always" or the equivalent.

**Where to record it.**

- A project decision: its `docs/decisiones.md` record and, if it changes how to act in future, the README's `## Current criteria` section (`## Criterios vigentes` in Spanish-language documents). See [instrucciones/documentos.md](instrucciones/documentos.md). A project fact: `context` or its execution document.
- A person or organisation: `contactos.md`.
- Infrastructure or external reference: the project or canonical reference that describes it.
- Facts about the person or their way of working in general: `memoria/preferencias.md`, using its format and size limit.
- A consolidated system rule: `AGENTS.md` or a module, proposed to the person first (`[META]`).

**How to record it.** Include the fact, its reason and how to apply it, with an absolute date (2026-09-26, not "Thursday"). Before writing, look for existing information and update it rather than duplicating it. Correct or remove stored information that proves false. Record neither information already available in code, Git or another document nor information relevant only to the current conversation.

**When using it.** Stored information reflects what was true when written. If it names something verifiable (a file, server, version or flag) that may have changed, check it before acting or recommending. When it conflicts with what the person says now, take their current instruction as authoritative and correct the stored record.

---

## Tone by area

Adapt: one line per area with its appropriate register (formal, informal, technical) and any conventions of its own, such as mandatory certainty labels in synthesis documents (`[CONFIRMADO]`: verified against a primary source, cite which one; `[PROPUESTA]`: an original idea without external validation; `[ABIERTO]`: unresolved). Define these with the person when creating each area.

- **<area-1>**: ...
- **<area-2>**: ...

---

## Editing rules

- **Update current state and decisions:** avoid diary-style entries such as "Today we talked about...".
- **Immutable sources:** never edit files in `fuentes/`. Syntheses interpret the sources and preserve the originals.
- **Limited web use:** the logbook is a closed system and internet searches are exceptional. Announce them beforehand and limit them to the specific question. Before citing a fact from the web in a document, save a copy in the project's `fuentes/` with the URL and date of access. Without that copy, mark the fact `[ABIERTO]` and keep it open.
- **Single place for information:** when something changes in a project, update the project itself.
- **Conflicting sources:** if two sources, or a source and a canonical reference, conflict, identify both. Resolve the discrepancy with a primary source or the person.
- **Generated files:** `index.md`, `catalogo-proyectos.jsonl`, `dashboard.md` and the body of `workspace.md` are generated by `scripts/manager.py` (run by the hook at every commit). **Do not edit them manually**, except the `lint_status` list in the frontmatter of `workspace.md`. To reflect a change, edit `next` or `status` in the actual document.
- **Conversational review of outstanding tasks:** `next` is the sole agenda. The agent interprets the natural-language dates in the current project's `next` entries without loading `dashboard.md` just for this. After the main request, and only where appropriate, it can ask about two or three related, upcoming, overdue or apparently obsolete tasks. Ask specific questions. For an overdue task that remains open, clarify whether it has a new date, is blocked, is no longer needed or remains undated.
- **Route miscellaneous tasks:** a task or idea mentioned in conversation goes in its project's `next`. If there is no clear project, put it in the area's `notas.md` (create it if necessary).
- **Inbox:** `bandeja/` holds only new documentation supplied from outside. To process it, read [instrucciones/bandeja-y-temas.md](instrucciones/bandeja-y-temas.md).
- **Significant history:** `docs/decisiones.md` and change log sections record milestones with real impact.
- **Destination for syntheses:** a synthesis of lasting value belongs in the project's `docs/`, in `areas/<area>/docs/` if it is relevant across the area, or in `areas/<area>/canonicos/` if it should be the single reference for an entity, standard, method or concept. Archive one-off or readily reproducible responses only on request. Keep syntheses within the established structure. When saving one, create at least one substantive inbound link in the same operation. If the destination involves creating new structure or declaring a canonical reference whose purpose is not clear, propose it first.
- **Next steps:** every next step proposed by an agent should identify the deliverable or completion criterion it serves. If the deliverable is already covered, the task is complete.

---

## Contacts

`contactos.md` (root, optional) is the single library of people and organisations across all areas. When identifying someone relevant to a project, add or update their entry there and link to `contactos.md` from the project. Whenever the project records an interaction with someone already known in `context`, `next` or its decisions, check in the same operation that their entry is still linked to the project and that the latest contact information is up to date.

---

## Knowledge network and links

- Always use relative links, e.g. `[text](relative/path.md)`. Do not use `[[wikilinks]]`.
- Before writing, check whether the information already exists in another document and link to it if so.
- Create a canonical reference in `areas/<area>/canonicos/` when an entity, topic or standard occurs in multiple projects or contains reusable information. Projects link to the canonical reference, which links to the sources and documents supporting its claims. Preserve any context still needed by the individual projects when moving information.
- Avoid fragmentation. Create notes only if they have substantive content or express a connection that would not be better represented by a tag.
- **New project creation:** review `context` and `tags` from the area's other projects and records, and link obvious relationships from the first commit. Add relationships where they are meaningful.
- **Link warnings:** at every commit, `manager.py` issues non-blocking warnings for broken `.md` links and canonical references with no substantive inbound link. If the warning affects a document touched in the session, correct it before closing. Otherwise, note it in the area's `notas.md`.

---

## Style

- Use the person's preferred language.
- Use hyphens or rephrase instead of em dashes.
- Short sentences, clean Markdown, always relative links.
- Link to information already available in another document rather than repeating it.
````

When adapting it, the AI may replace "the person" with the actual name if preferred, fills in "Tone by area" with the actual areas, and removes the contacts section and its row in the structure if the person will not use contacts. Preserve the remaining sections.

### Wrappers `CLAUDE.md` and `GEMINI.md`

Each is a two-line file. In `CLAUDE.md`:

```markdown
<!-- Wrapper: Claude Code reads CLAUDE.md. This import avoids duplicating the instructions. Edit AGENTS.md. -->
@AGENTS.md
```

The same for `GEMINI.md`, with "Gemini CLI reads GEMINI.md":

```markdown
<!-- Wrapper: Gemini CLI reads GEMINI.md. This import avoids duplicating the instructions. Edit AGENTS.md. -->
@AGENTS.md
```

Create wrappers only for the agents the person uses. If they use Roo Code, Codex, Copilot or Antigravity, `AGENTS.md` is sufficient.

### Modules in `instrucciones/`

Each of the following generic module blocks contains the complete contents of the file named in its heading.

#### `instrucciones/sincronizacion.md`

````markdown
# Synchronisation and new computers

> Read when `scripts/sync.py` requires intervention or cannot contact the remote, when the agent needs to configure permissions to run it, when setting up the logbook on a new computer, or when line-ending warnings (CRLF) appear.

## Contract of `sync.py`

If the logbook is used from multiple computers, `scripts/sync.py` is the canonical implementation of Git synchronisation, just as `scripts/manager.py` is of structural validation and generation. Do not reproduce its algorithm manually with `git fetch`, `pull`, `push`, `merge` or `rebase`, unless the script itself identifies a situation that requires intervention.

It is easy to assume this is the last computer used and forget about a change made elsewhere. Synchronisation is therefore the agent's responsibility.

Regardless of its version, `sync.py` must always:

- preserve local work without discarding or overwriting it;
- leave ambiguous divergences between local and remote history for resolution, and avoid mixing remote changes with uncommitted local changes;
- allow work to continue locally when no remote is configured or accessible, while reporting that this may not be the latest version;
- publish only through the explicit `sync.py finish` step, independently of the automatic hook. Publication can fail because of network access, and is distinct from a local commit, which remains valid offline.

If the script requires intervention, interpret its diagnosis and resolve the situation before continuing. With no remote configured, `start` and `finish` simply report the local state.

## Agent permissions

Synchronisation needs to write metadata inside `.git` and, when there is a remote, access the network. If the agent's environment isolates these operations, run `sync.py` with the minimum additional permission required from the first attempt. If it fails due to permissions, retry immediately with that authorisation instead of continuing in local mode or presenting it as a GitHub problem. When the tool supports persistent authorisation, propose approval limited to `python3 scripts/sync.py start`, `status` and `finish` during setup instead of requesting general access to the computer. Treat this as routine agent configuration. Involve the person once if the platform requires confirmation, or again if authorisation fails or its scope changes.

## Remote inaccessible

If the script cannot contact the remote, interpret the Git or SSH message for the person. First distinguish a lack of internet access (continue locally and synchronise at the next session) from a GitHub authentication problem on that computer (missing, unconfigured or expired credential). In the latter case, offer to resolve it with `gh auth login` and `gh auth setup-git` on that machine, explaining what to paste and where.

## Line endings

`.gitattributes` sets LF for all text, including on Windows (`* text=auto eol=lf`), and leaves sources unnormalised (`areas/**/fuentes/** -text`). These are immutable primary material, and renormalising them produces diffs consisting solely of line-ending changes. Files already using CRLF on the working computer will continue to produce warnings (`CRLF will be replaced by LF`) until rewritten. If this becomes a nuisance, run `git add --renormalize .` with the source exclusion already in place and commit. A `.bat`, `.cmd` or `.ps1` file that needs to keep CRLF requires its own rule in `.gitattributes` (for example `*.bat text eol=crlf`, after the general rule).

## Setup on a new machine

`.git/hooks/` is local to each machine and does not travel with git clone/pull. After cloning the repository on a new computer, run once:

```
git config core.hooksPath scripts/hooks
```

This activates the versioned hook `scripts/hooks/pre-commit` that travels with the repository. GitHub authentication (`gh auth login` and `gh auth setup-git`) is also local to each computer.

Check both things on each computer, including a machine resumed after months of disuse. `git config core.hooksPath` must return `scripts/hooks`, and `python3 --version` must work. It is easy to assume that a `git pull` updates everything, but local configuration does not travel. If the hook is inactive, generated files (`index.md`, `workspace.md`, `dashboard.md`, `catalogo-proyectos.jsonl`) become outdated without warning. On Windows, `python3` may point to a Microsoft Store shortcut that does not launch Python ("Python was not found"). Disable the `python.exe` and `python3.exe` aliases in Settings > Apps > Advanced app settings > App execution aliases, then reopen the editor.

`scripts/manager.py` and the hook require only the standard Python 3 library. Converting documents to Markdown (see [documentos.md](documentos.md)) also requires `markitdown`, which is independent of the hook but essential in practice. Most people put PDF, DOCX and other non-editable formats in `bandeja/`. Install it with `pip install -r requirements.txt`.
````

#### `instrucciones/documentos.md`

````markdown
# Document types, schemas and formats

> Read when creating a new structured document (project, area record, canonical reference, derived document), editing the frontmatter of `workspace.md` or `contactos.md`, converting a non-Markdown document, when `manager.py` rejects frontmatter, or when recording project decisions. Everyday rules for `context`, `next` and `last_update` are in `AGENTS.md`.

## YAML schemas

Main project records and operational area records use the following general frontmatter:

```yaml
---
id: "unique-name"
status: active | paused | completed | cancelled
last_update: YYYY-MM-DD
context: "Current state, decisions in effect and any blockers."
tags: [tag1, tag2]
topics: [cross-cutting-topic-1, cross-cutting-topic-2]
next:
  - Outstanding task 1
  - Outstanding task 2
---
```

- `tags`: optional array. Supports searches and specific connections.
- `topics`: optional array of controlled cross-cutting topics (see [bandeja-y-temas.md](bandeja-y-temas.md)).
- **Frontmatter values:** place every `context` value or `next` item containing `: ` or ` #`, or starting with `[`, `` ` `` or another reserved character, in double quotes. Inside those quotes, escape a literal double quote as `\"` and a backslash as `\\`. `manager.py` warns about constructs that a standard YAML reader would reject.
- **Exception for `workspace.md`:** it has no `next` field of its own. It is the global entry point (distinct from `index.md`, the generated table of all projects). `dashboard.md` aggregates the `next` entries of the other documents automatically.

Canonical documents and structured derived documents in `docs/` use the reduced schema. They have no `status`, `next` or lifecycle of their own.

```yaml
---
id: "unique-name"
last_update: YYYY-MM-DD
context: "What this document contains and why it is useful."
tags: [tag1, tag2]
topics: [cross-cutting-topic-1, cross-cutting-topic-2]
---
```

## Project decisions

Large projects keep their decision record in a dedicated file.

- **Record:** `docs/decisiones.md`, a derived document using the reduced schema. One entry per date, with the most recent first, recording the decision, its reason and what remains open. Append only. When a later decision supersedes an earlier one, name the earlier decision in the new entry and preserve the original.
- **Current criteria:** the `## Current criteria` section (`## Criterios vigentes` in Spanish-language documents) of the README, after the main content. It is a short list, about ten points maximum, of decisions that govern future action. Give each point its certainty label and a link to the corresponding entry in the decision record. When recording a decision that changes how to act in future, update this section in the same operation. Add or replace only the line affected.
- **Small projects:** while the record is about 8 KB or less, it may stay in the README's `## Decisions` section. Move it to `docs/decisiones.md` when it exceeds that size.
- **Migrating an existing record:** move the text unchanged, adjusting only relative links, and verify that nothing is lost. Then have a capable agent draft the current criteria.

## Classification by path

The path determines the initial document type:

- **Main project:** `areas/<area>/proyectos/<project>/README.md` or a `.md` directly in `areas/<area>/proyectos/`. Uses the general schema and appears in Projects (`## Proyectos`) and, if active, in the Dashboard.
- **Operational area record:** `areas/<area>/README.md` or the README of a direct collection within the area, for example `areas/<area>/docs/README.md`. Uses the general schema and appears in Area records (`## Registros de área`) and, if active, in the Dashboard.
- **Informal capture:** `areas/<area>/notas.md`. Requires no frontmatter and is excluded from tables, the Dashboard and global `id` uniqueness.
- **Derived document:** any other `.md` within `docs/`. May be free-form text or use the reduced schema. Excluded from tables and the Dashboard. Consolidate its outstanding tasks in the corresponding project or area record.
- **Canonical document:** a `.md` directly in `areas/<area>/canonicos/`. Uses the reduced schema and appears only in Canonical documents (`## Documentos canónicos`). Subdirectories of `canonicos/` are not permitted.
- **Source:** any `.md` in `fuentes/`. Excluded from collection and validation even if the original contains frontmatter.
- **PKM utility:** a `.md` in `docs/` with parseable frontmatter and the `pkm` tag. Excluded from tables and the Dashboard.
- **Contact library:** `contactos.md`, at the repository root (see below).

The `id` values of all managed structured documents, including `workspace.md`, `contactos.md` and PKM utilities that declare an `id`, are unique without regard to case. New identifiers follow the lowercase pattern `[a-z0-9][a-z0-9-]*`.

## `contactos.md`

Single optional file at the root. Its frontmatter uses the general schema (`id: "contactos"`, `status`, `last_update`, `context`, `tags`, optional `next`). `scripts/manager.py` validates it like `workspace.md`, checking required fields and global `id` uniqueness. It lives outside `areas/`, so it appears in neither `index.md` nor the Dashboard. It is a shared table for direct consultation.

Each contact is an entry under `## Directory` (or `## Directorio` in Spanish-language documents), with free-form fields (main area, role or affiliation, email, phone, linked projects with relative links, latest contact and notes). A project that needs to reference a person links to their entry. Keeping a single contact library avoids unsynchronised copies in project-specific lists.

## Non-Markdown documents (DOCX/PDF)

The originals (`.docx`, `.pdf`) **are kept in their normal external location** (email, document management system, etc.). Logbook stores only a `.md` copy, with the same name as the original.

This Markdown copy is a reading copy for the assistant to access the content. The original remains the authoritative source. Keep the copy untouched and regenerate it when the original changes.

The AI generates and regenerates this copy with [markitdown](https://github.com/microsoft/markitdown) from the terminal: `markitdown ruta/original.docx -o ruta/original.md` (requires `pip install -r requirements.txt`). This is the default conversion for any non-Markdown material that arrives in `bandeja/` (DOCX, PDF, etc.). Its token cost is marginal because the AI only executes the command, and the conversion itself is handled by the tool.

**Exception - visualisation artefacts and utility documents:** `.html` visualisations or utility `.md` files that are neither syntheses nor projects (such as generated thematic maps) can be stored in the repository. They do not need to follow the project schema, provided that:

1. They are located in `areas/<area>/docs/`.
2. Markdown utilities include the `pkm` tag in their frontmatter.
3. Their purpose is to make information easier for the person to consult, while the synthesis documents remain the reference.
````

#### `instrucciones/bandeja-y-temas.md`

````markdown
# Inbox and thematic classification

> Read when processing something in `bandeja/`, creating a new structured document or project, or creating, renaming or merging cross-cutting topics.

## Inbox (`bandeja/`)

Temporary landing place for new documentation when the user has yet to decide where it belongs. The user places the file there and explains what it is and what to do with it in conversation. If the file is non-Markdown (DOCX, PDF, etc.), first convert it with `markitdown` (see [documentos.md](documentos.md)). When processing the instruction, move the converted file to its permanent location (`fuentes/`, `docs/`, etc.) and leave `bandeja/` empty again (except its `README.md`). The pre-commit hook issues a non-blocking warning if anything remains unfiled.

`bandeja/` is reserved for new documentation supplied from outside and awaiting filing. Keep AI answers, drafts and syntheses in their designated locations and avoid creating an alternative general drafts folder.

## Mandatory thematic classification

When processing a document in `bandeja/` or creating a new structured document, check whether it belongs to one or more cross-cutting topics already defined in its area. Projects and structured documents declare the optional `topics` field. External references in `areas/<area>/biblioteca/`, which remain untouched, are classified in `areas/<area>/biblioteca/catalogo.json`. Internal project documents inherit the project's topics for discovery purposes and declare their own `topics` only if they offer cross-cutting value, to avoid turning the map into a repeat of the tree.

Classification is progressive and non-exhaustive. When creating a new project, the agent also searches the area for its main concepts to identify earlier documents that have acquired cross-cutting value. Consider creating a new topic only when it has a useful cross-cutting purpose. Leave `topics` absent when no existing topic fits.

`scripts/manager.py` regenerates `areas/<area>/docs/mapa-tematico.md` on every run for all areas with classified items. The map is a derived view and should be left to the generator. Topics are lowercase identifiers without accents (`contratacion-publica`). To display an accented or alternative label in the map, declare it in `temas.json` at the root (`{"contratacion-publica": "Public procurement"}`). After thematic migration, the addition of a cross-cutting source, or the creation, renaming or merging of topics, the agent reviews the generated map and corrects incoherent, duplicate, orphaned or overly broad groupings. The user only participates in maintaining or reviewing the documentation if requested, and is consulted about ambiguities with real consequences.
````

#### `instrucciones/redaccion.md`

````markdown
# Writing for third parties and external deliverables

> Read when producing material that leaves the repository or will be read by someone other than the logbook user, such as a document, proposal, form, presentation, template or deliverable.

## Where to save it

Save deliverable files in Downloads with a clear name. Tell the person the filename.

## Word documents with corporate identity

If the organisation has a template or export tool, use it. Before converting Markdown, remove internal notes and turn links to internal documents that the recipient cannot open into plain text. Respect the template's numbering. Open the Word document to review its appearance and update any fields that require it.

## What to include

1. Cite sources by name and date. Reserve observations about how they were obtained for internal documents.
2. If verification shows that a reference is unsuitable, remove it from the deliverable. If the reason will be useful later, record it in the project's internal document.
3. Check facts and notices against the primary source and attribute them to the relevant organisation or person. Distinguish verified information from your interpretation and consult the relevant organisation if doubts remain.

## How to present it

Make the deliverable self-contained. Explain necessary terms and include the decisions and current information relevant to the recipient. Apply the style preferences in `memoria/preferencias.md`.
````

#### `instrucciones/lint.md`

````markdown
# On-demand knowledge consistency review (semantic lint)

> Read only when the user requests a knowledge consistency review, or before proposing one when an area of the logbook has no coverage in `workspace.md`.

Semantic lint is an interpretive review carried out by the AI. It looks for current contradictions, outdated syntheses, missing inbound links to canonical documents, candidates for canonical references and certainty labels that do not match the evidence.

`manager.py` reports mechanical checks (broken `.md` links and canonical documents lacking any inbound link) at every commit. Semantic lint focuses on issues requiring judgement, including contradictions, obsolescence, candidates for canonical references and certainty.

- Run only on request, independently of the ordinary startup.
- An explicit request is required. Before starting, declare a specific scope using a normalised relative path without a trailing slash, or the literal `repositorio completo` (the value recognised by the script for the whole repository).
- By default it is limited to the specified project, area or group. Review the entire repository only when explicitly requested.
- The request authorises the review and report. By default the AI proposes changes and the user decides which to apply.
- To record reliable coverage, the scope must have no uncommitted changes when starting. If it does, agree on whether to include, exclude or record them beforehand.

## Coverage in `workspace.md`

The frontmatter may include:

```yaml
lint_status:
  - "areas/<area>/proyectos/<proyecto> | 2026-07-19 | 0123456789abcdef0123456789abcdef01234567"
```

Each entry contains `scope | date | base commit reviewed`. Use the full hash. Repeating a scope replaces its preceding entry. An area review covers its projects. Reviewing an individual project does not cover the whole area. `repositorio completo` covers everything. If a scope is moved or renamed, update or remove its entry in the same operation.

Update the entry at the end only if the user has requested that the result be recorded or applied. When asked solely for a report, propose recording the coverage and leave the repository unchanged until authorised.

Since `workspace.md` is read at startup, the agent may mention once per session that a review of the relevant scope might be worthwhile if there is no applicable coverage or if changes unrelated to lint have been made since the last review. To decide, consult only the Git history of that scope since the base commit. Commits whose messages contain `: lint -` are part of applying the review and do not by themselves invalidate it. Consider the volume and nature of changes, let the task proceed, and propose a scope proportionate to the need.

## Criteria and report

Before declaring a contradiction, verify that the statements concern the same subject, scope, time and modality. For external facts, the most reliable applicable and current primary source takes precedence. For internal decisions, the current explicit decision takes precedence. A canonical reference consolidates information for consultation, subject to the authority of its sources and decisions. Informal notes are leads rather than proof. Treat discrepancies between current sources or decisions, and uncertainties about timing, as open issues.

When looking for orphaned documents, limit the review to canonical references or genuine candidates for them. Exclude sources, PKM utilities, recently added documents where appropriate, and generated indexes. Links from `index.md` and the Dashboard do not count as substantive inbound links.

For every finding, include an identifier and type, the problem, documents involved, evidence, confidence (high, medium or low), impact (critical, relevant or minor), a recommended change, and any decisions for the user. The confidence of a finding is separate from the certainty labels `[CONFIRMADO]`, `[PROPUESTA]` and `[ABIERTO]` in documents that use them.

Commits applying findings use the prefix appropriate to their nature and the mandatory marker `lint -` immediately after the colon:

```text
[FIX] area/project: lint - resolved factual contradiction
[CANON] area/entity: lint - consolidated dispersed references
```

There is no `[LINT]` prefix. If there are no changes and the user wants the review recorded: `[META] sistema: lint - recorded review of <scope> with no changes`.
````

#### `instrucciones/bitacora-nueva.md`

````markdown
# New logbook or area without projects

> Read when `dashboard.md` has no content yet because the logbook is new or the area has no projects.

Apply the conversational review of outstanding tasks in reverse. Instead of reviewing existing tasks, the AI asks once, in a relaxed manner, what the person is currently working on or what they did today in relation to their first objective. In their presence, turn the answer into the first `next`, the first decision or an entry in `notas.md`, and explain that this context will be available in the next session without needing to repeat it.

The purpose of this first question is to capture information and let the person see how the cycle works in practice.
````

### Working memory: `memoria/preferencias.md`

Create it with the following heading structure and no entries. The agent adds them as the person corrects, confirms or requests that something be remembered (see "Working memory" in the core):

````markdown
# Preferences and ways of working

> Shared agent memory: who the person is and how they want to work, for information that belongs neither to a particular project nor to an established system rule. It is read in its entirety at the beginning of each session, so it should be no more than about 4 KB. As it approaches this limit, consolidate entries or move established rules to `AGENTS.md`. See "Working memory" in `AGENTS.md` for capture and use rules.
>
> Format of each entry: **the fact.** Reason. How to apply it. (date)

## About the person

## How to work
````

Agent-specific memories are local to a computer and an agent, do not travel through Git, and may disappear when the tool changes. If the person uses several agents or computers, the repository is the place for their shared memory.

### Linked code repositories (optional)

This is useful if the person also works in code repositories and wants any agent opened in them to follow the logbook automatically. Enable it when requested. It requires all their repositories to be in the same parent folder, so that the logbook is always the sibling folder `../bitacora`.

There are three components:

1. **`instrucciones/global.md`:** the pointer installed in each agent's global instructions.
2. **`instrucciones/repo-externo.md`:** the module containing the linked repositories table and the rules for working on them. Add it to the core table with the trigger "When the session works in a code repository linked to a logbook project".
3. **`scripts/instalar_global.py`:** copies the pointer into each installed agent as a marked block while preserving the rest of the file.

#### `instrucciones/global.md`

````markdown
## Logbook

All my repositories are in the same parent folder. `bitacora` is the working memory for all of them and is always the sibling folder `../bitacora` of the repository you are working in.

- If the repository you are working on appears in the table in `../bitacora/instrucciones/repo-externo.md`, before starting read `../bitacora/AGENTS.md`, follow its startup sequence and apply that module.
- Working memory lives in the logbook. Do not use this agent's own memory system to store facts about the person or the work, even if its internal instructions request it. This rule takes precedence. See the "Working memory" section of `../bitacora/AGENTS.md`.
- Inside the logbook itself its `AGENTS.md` is already loaded, so this block adds nothing.
````

#### `instrucciones/repo-externo.md`

The table starts empty. The person adds each row when linking a repository. The following shows an example row.

````markdown
# Working on a linked code repository

> Read when starting a session in a repository listed below (as indicated by each agent's global pointer, [global.md](global.md)), or when documenting in the logbook work implemented in another repository.

All the person's repositories are in the same parent folder, so the logbook is always the sibling folder `../bitacora` of the code repository.

## Linked repositories

| Repository (sibling folder) | Project in the logbook | Specific conventions |
|---|---|---|
| `mi-app` (example) | [area/mi-app](../areas/area/proyectos/mi-app/README.md) | "Code repository conventions" section of that README |

To link a new repository, add a row, with its conventions in the project README. No changes are needed on any computer or in the code repository itself. Repositories absent from the table are unaffected by these rules.

## What belongs where

- **Logbook:** plan, state, decisions, circumstances of the process and supporting documentation. Store planning documentation here.
- **Code repository:** code and its commits, using that repository's own conventions. It may use branches even if the logbook does not.
- **Avoid duplication:** cite the commit hash for information already available in the code or its history.
- Agent instructions for the repository live in the project's README in the logbook, as the code repository itself may be public.

## During the session

- **Synchronisation:** `python3 ../bitacora/scripts/sync.py start` (and `finish` when closing). The script always synchronises the logbook, the repository containing it, wherever it is run. Git for the code repository (branches, push) is managed separately according to the person's wishes.
- **Startup:** follow the startup sequence in `AGENTS.md`, reading the project's README frontmatter and its active execution document.
- **Checkpoints:** a commit in the code repository that completes a step is also a checkpoint for the logbook. Record progress in the execution document, review `context` and `next`, capture relevant working memory, and commit to the logbook (from its own folder so the hook runs).
- **Closure:** commit to the logbook and run `sync.py finish`.
````

#### Script `scripts/instalar_global.py`

No external dependencies. Run it once per computer and again only when `global.md` changes or a new agent is installed. `--comprobar` reports the status without writing.

```python
#!/usr/bin/env python3
"""Instala el puntero global de la bitácora en las instrucciones de usuario de cada agente.

El texto canónico es instrucciones/global.md. Se copia como un bloque marcado dentro de
~/.claude/CLAUDE.md, ~/.codex/AGENTS.md, ~/.gemini/GEMINI.md y
~/.copilot/copilot-instructions.md (Copilot CLI y agente de VS Code), sin tocar el resto del
fichero (Gemini, por ejemplo, guarda ahí su memoria propia). Los agentes que no estén
instalados en el equipo (sin su carpeta de configuración) se omiten.

Uso:
    python3 scripts/instalar_global.py              instala o actualiza el bloque
    python3 scripts/instalar_global.py --comprobar  solo informa; sale con 1 si falta o está desactualizado
"""

import sys
from pathlib import Path

RAIZ = Path(__file__).resolve().parent.parent
FUENTE = RAIZ / "instrucciones" / "global.md"
MARCA_INICIO = "<!-- bitacora:inicio"
INICIO = MARCA_INICIO + " (generado por scripts/instalar_global.py desde instrucciones/global.md; no editar a mano) -->"
FIN = "<!-- bitacora:fin -->"

# agente: (carpeta de configuración en el home, fichero de instrucciones globales)
DESTINOS = {
    "Claude Code": (".claude", "CLAUDE.md"),
    "Codex": (".codex", "AGENTS.md"),
    "Gemini CLI": (".gemini", "GEMINI.md"),
    "GitHub Copilot": (".copilot", "copilot-instructions.md"),
}


def bloque(texto):
    return f"{INICIO}\n{texto.strip()}\n{FIN}\n"


def aplicar(actual, nuevo_bloque):
    """Sustituye el bloque marcado de `actual` por `nuevo_bloque`, o lo añade al final."""
    inicio = actual.find(MARCA_INICIO)
    if inicio != -1:
        fin = actual.find(FIN, inicio)
        if fin != -1:
            fin += len(FIN)
            if actual[fin:fin + 1] == "\n":
                fin += 1
            return actual[:inicio] + nuevo_bloque + actual[fin:]
    if not actual.strip():
        return nuevo_bloque
    return actual.rstrip("\n") + "\n\n" + nuevo_bloque


def instalar(home, texto, comprobar=False, salida=print):
    pendientes = 0
    nuevo_bloque = bloque(texto)
    for agente, (carpeta, fichero) in DESTINOS.items():
        directorio = home / carpeta
        if not directorio.is_dir():
            salida(f"-  {agente}: omitido, no está instalado en este equipo ({directorio}).")
            continue
        ruta = directorio / fichero
        actual = ruta.read_text(encoding="utf-8") if ruta.exists() else ""
        nuevo = aplicar(actual, nuevo_bloque)
        if nuevo == actual:
            salida(f"OK {agente}: al día ({ruta}).")
        elif comprobar:
            pendientes += 1
            salida(f"!! {agente}: falta o está desactualizado ({ruta}).")
        else:
            ruta.write_text(nuevo, encoding="utf-8", newline="\n")
            salida(f"OK {agente}: actualizado ({ruta}).")
    return pendientes


def main(argv):
    if hasattr(sys.stdout, "reconfigure"):
        sys.stdout.reconfigure(encoding="utf-8", errors="replace")
    comprobar = "--comprobar" in argv
    texto = FUENTE.read_text(encoding="utf-8")
    pendientes = instalar(Path.home(), texto, comprobar=comprobar)
    return 1 if pendientes else 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
```

### Automation (pre-commit hook)

`scripts/manager.py` classifies `.md` files by path, validates the schema for each class, checks global `id` uniqueness and validates `lint_status`. It regenerates all of `index.md`, the body of `workspace.md` (active and most recently worked-on projects), and `dashboard.md` (aggregated `next` entries, read on demand). It updates the thematic maps of the areas using structured metadata and preserves the frontmatter of `workspace.md` verbatim. It runs automatically at every commit through a Git hook.

`.git/hooks/` is local to each computer and does not travel with `git clone` or `git pull`. This is why the actual hook lives as a versioned file at `scripts/hooks/pre-commit` and must be activated once per machine:

```
git config core.hooksPath scripts/hooks
```

From then on, every commit validates the frontmatter and library catalogues, and automatically keeps `index.md`, `catalogo-proyectos.jsonl`, `workspace.md`, `dashboard.md` and the thematic maps up to date. It also issues non-blocking warnings for relative `.md` links to missing files and for canonical documents not linked from any other document (generated indexes and maps do not count as inbound links). It checks only `.md` destinations within the logbook, as links to code in other repositories cannot be verified from here. You can also run it manually at any time with `python3 scripts/manager.py`.

### On-demand knowledge consistency review

When resuming a project after some time, or when many changes have accumulated, the person can ask the AI to compare current documentation with decisions and sources. The review looks for contradictions, outdated syntheses, outstanding tasks that have already been resolved, and connections worth establishing. The AI proposes corrections supported by evidence, and the person decides which to apply.

The detailed procedure, also known as semantic lint, is described in the `instrucciones/lint.md` module of this document.

### Thematic maps by area

The folder hierarchy expresses where each document belongs, but a project may address employment, training and logistics at the same time. To represent these cross-cutting relationships without adding directory layers or duplicating files, each area can have a virtual view generated at `areas/<area>/docs/mapa-tematico.md`.

Projects, records, canonical references and structured derived documents declare their topics via the optional `topics` field. External references stored in `areas/<area>/biblioteca/` remain untouched. Their metadata lives in `areas/<area>/biblioteca/catalogo.json`.

Example of a project or structured document:

```yaml
topics: [employment, training, logistics]
```

Example of a library catalogue:

```json
[
  {
    "title": "Skills assessment",
    "path": "areas/professional/biblioteca/skills-assessment.md",
    "topics": ["employment", "training"]
  }
]
```

`manager.py` discovers every area. If an area contains an item with `topics` or a catalogue with classified references, it generates or updates its map. Topic names are flexible. Each logbook gradually develops its vocabulary based on actual cross-cutting needs, and the optional root `temas.json` allows them to have a display label with accents or other wording. Use normalised lowercase identifiers without accents, such as `training` or `public-procurement`. The map displays them with spaces in place of hyphens.

Thematic classification is a required check when processing `bandeja/` and creating a structured document. The `topics` field remains optional when no existing topic applies and there is no genuine need for a cross-cutting topic. Internal project documents inherit their project's topics for discovery purposes and only declare their own `topics` when they provide value across the area. This keeps the map from repeating the document tree. Classification is deliberately progressive and non-exhaustive. When creating a project, the agent searches the area for its main concepts to identify earlier documents that have acquired cross-cutting value. Some connections may be discovered late, but the documents remain available through their projects and text search. Matching topics help discover related content, while Markdown links represent substantive relationships.

The map is generated output. To change it, update `topics` in the relevant document or the `catalogo.json` entry and execute `python3 scripts/manager.py`. Since the hook does this at every commit, the map is maintained automatically. After an initial migration, the introduction of a cross-cutting source or a change to the thematic vocabulary, the agent reviews the result and corrects incoherent, duplicate, orphaned or overly broad groupings. The agent also takes responsibility for this review. The person intervenes only when a genuine conceptual ambiguity requires a decision.

### Script `scripts/manager.py`

No external dependencies, only the standard Python 3 library.

```python
import os
import re
import sys
import json
import subprocess
from calendar import monthrange
from datetime import date, datetime
from urllib.parse import unquote


ROOT = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
AREAS_DIR = os.path.join(ROOT, "areas")
WORKSPACE_FILE = os.path.join(ROOT, "workspace.md")
DASHBOARD_FILE = os.path.join(ROOT, "dashboard.md")
RECENT_COUNT = 5
CONTACTOS_FILE = os.path.join(ROOT, "contactos.md")
INDEX_FILE = os.path.join(ROOT, "index.md")
PROJECT_CATALOG_FILE = os.path.join(ROOT, "catalogo-proyectos.jsonl")
BANDEJA_DIR = os.path.join(ROOT, "bandeja")
# Umbrales de aviso (no bloquean): estado que se acumula en lugar de sustituirse.
CONTEXT_LIMIT = 4000
NEXT_ITEM_LIMIT = 1000
STALE_DAYS = 30
RESERVED_NAMES = {"proyectos", "docs", "canonicos", "fuentes", "biblioteca"}

YAML_PATTERN = re.compile(r"^---[ \t]*\r?\n(.*?)\r?\n---[ \t]*(?:\r?\n|$)", re.DOTALL)
ID_PATTERN = re.compile(r"^[a-z0-9][a-z0-9-]*$")
LINT_PATTERN = re.compile(
    r"^(repositorio completo|areas/[a-zA-Z0-9._/-]+) \| "
    r"(\d{4}-\d{2}-\d{2}) \| ([0-9a-fA-F]{40})$"
)
VALID_STATUS = {"active", "paused", "completed", "cancelled"}
LINK_PATTERN = re.compile(r"\[[^\]\n]*\]\(([^)\s]+)(?:\s+\"[^\"]*\")?\)")
CODE_FENCE_PATTERN = re.compile(r"^(```|~~~).*?^\1[^\n]*$", re.DOTALL | re.MULTILINE)
INLINE_CODE_PATTERN = re.compile(r"`[^`\n]*`")
URL_SCHEME_PATTERN = re.compile(r"^[A-Za-z][A-Za-z0-9+.-]*:")
TOPICS_FILE = os.path.join(ROOT, "temas.json")


def load_topic_labels(path=None):
    """Etiquetas opcionales de los temas (identificador -> texto con tildes) desde temas.json."""
    try:
        with open(path or TOPICS_FILE, "r", encoding="utf-8") as handle:
            labels = json.load(handle)
    except (OSError, json.JSONDecodeError):
        return {}
    return labels if isinstance(labels, dict) else {}


def relpath(path):
    return os.path.relpath(path, ROOT).replace(os.sep, "/")


def parse_yaml(content):
    """Parsea el subconjunto de YAML usado por la bitácora, sin dependencias."""
    match = YAML_PATTERN.match(content)
    if not match:
        return None

    data = {}
    current_key = None
    for raw_line in match.group(1).splitlines():
        line = raw_line.strip()
        if not line or line.startswith("#"):
            continue
        if line.startswith("- "):
            if current_key is None or not isinstance(data.get(current_key), list):
                return None
            data[current_key].append(_unquote(line[2:].strip()))
            continue
        if ":" not in raw_line or raw_line[:1].isspace():
            return None
        key, value = raw_line.split(":", 1)
        key = key.strip()
        value = value.strip()
        if not key:
            return None
        if value == "" or value == "[]":
            data[key] = []
            current_key = key
        elif value.startswith("[") and value.endswith("]"):
            inner = value[1:-1].strip()
            data[key] = [] if not inner else [_unquote(item.strip()) for item in inner.split(",")]
            current_key = None
        else:
            data[key] = _unquote(value)
            current_key = key
    return data


def _unquote(value):
    if len(value) >= 2 and value[0] == value[-1] and value[0] in "\"'":
        inner = value[1:-1]
        if value[0] == '"':
            return inner.replace('\\"', '"').replace("\\\\", "\\")
        return inner.replace("''", "'")
    return value


def _document(path, kind, content=None):
    if content is None:
        with open(path, "r", encoding="utf-8") as handle:
            content = handle.read()
    relative = relpath(path)
    parts = relative.split("/")
    return {
        "path": relative,
        "area": parts[1] if len(parts) > 1 else "unknown",
        "kind": kind,
        "data": parse_yaml(content),
        "has_frontmatter": content.startswith("---"),
    }


def classify_path(path):
    """Devuelve la clase documental determinada exclusivamente por la ruta."""
    relative = relpath(path)
    parts = relative.split("/")
    if len(parts) < 3 or parts[0] != "areas" or not relative.endswith(".md"):
        return "ignored"
    if "fuentes" in parts[2:-1]:
        return "source"
    if len(parts) == 3 and parts[2] == "notas.md":
        return "notes"
    if len(parts) >= 4 and parts[2] == "canonicos":
        return "canonical" if len(parts) == 4 else "canonical_nested"
    if parts[2] == "proyectos":
        if len(parts) == 4 and parts[3].endswith(".md"):
            return "project"
        if len(parts) == 5 and parts[4] == "README.md":
            return "project"
    if parts[-1] == "README.md" and (
        len(parts) == 3 or (len(parts) == 4 and parts[2] != "proyectos")
    ):
        return "area_record"
    if "docs" in parts[2:-1]:
        return "docs"
    return "ignored"


def collect_documents(areas_dir=None):
    base = areas_dir or AREAS_DIR
    documents = []
    if not os.path.isdir(base):
        return documents
    for root, dirs, files in os.walk(base):
        dirs.sort()
        for filename in sorted(files):
            if not filename.endswith(".md"):
                continue
            path = os.path.join(root, filename)
            kind = classify_path(path)
            if kind in {"ignored", "source", "notes"}:
                continue
            doc = _document(path, kind)
            if kind == "docs":
                if not doc["has_frontmatter"]:
                    doc["kind"] = "derived_free"
                elif doc["data"] and "pkm" in doc["data"].get("tags", []):
                    doc["kind"] = "pkm"
                else:
                    doc["kind"] = "derived"
            documents.append(doc)
    return documents


def _validate_required(doc, required, forbidden=()):
    errors = []
    data = doc["data"]
    if data is None:
        return [f"ERROR: {doc['path']} no tiene frontmatter válido"]
    for field in required:
        if field not in data or data[field] in (None, "", []):
            errors.append(f"ERROR: {doc['path']} no tiene el campo '{field}'")
    for field in forbidden:
        if field in data:
            errors.append(f"ERROR: {doc['path']} no puede contener el campo '{field}'")
    return errors


def validate_lint_status(workspace_data):
    errors = []
    if "lint_status" not in workspace_data:
        return errors
    entries = workspace_data["lint_status"]
    if not isinstance(entries, list):
        return ["ERROR: workspace.md tiene un lint_status que no es una lista"]
    scopes = set()
    for entry in entries:
        match = LINT_PATTERN.fullmatch(entry)
        if not match:
            errors.append(f"ERROR: workspace.md tiene una entrada lint_status inválida: {entry}")
            continue
        scope, date_text, _commit = match.groups()
        if scope != "repositorio completo":
            if "\\" in scope or scope.endswith("/") or "//" in scope or "/../" in f"/{scope}/":
                errors.append(f"ERROR: workspace.md tiene un alcance lint_status no normalizado: {scope}")
        try:
            date.fromisoformat(date_text)
        except ValueError:
            errors.append(f"ERROR: workspace.md tiene una fecha lint_status inválida: {date_text}")
        key = scope.casefold()
        if key in scopes:
            errors.append(f"ERROR: workspace.md repite el alcance lint_status: {scope}")
        scopes.add(key)
    return errors


def validate_documents(documents, workspace_file=None, contactos_file=None):
    errors = []
    structured = []
    general_kinds = {"project", "area_record"}
    reduced_kinds = {"derived", "canonical"}

    for doc in documents:
        kind = doc["kind"]
        if kind == "canonical_nested":
            errors.append(f"ERROR: {doc['path']} está anidado dentro de canonicos/; solo se admiten .md directos")
            continue
        if kind in general_kinds:
            errors.extend(_validate_required(doc, ["id", "status", "last_update", "context"]))
            if doc["data"] and doc["data"].get("status") not in VALID_STATUS:
                errors.append(f"ERROR: {doc['path']} tiene un status inválido: {doc['data'].get('status')}")
            if doc["data"] and "revision_estado" in doc["data"]:
                try:
                    date.fromisoformat(str(doc["data"]["revision_estado"]))
                except ValueError:
                    errors.append(f"ERROR: {doc['path']} tiene un revision_estado inválido (usar AAAA-MM-DD)")
        elif kind in reduced_kinds:
            errors.extend(_validate_required(doc, ["id", "last_update", "context"], ["status", "next"]))
        elif kind == "pkm" and doc["data"] is None:
            errors.append(f"ERROR: {doc['path']} tiene frontmatter PKM inválido")
        elif kind == "derived_free":
            continue
        if doc["data"] is not None:
            structured.append(doc)

    workspace_path = workspace_file or WORKSPACE_FILE
    if os.path.exists(workspace_path):
        workspace = _document(workspace_path, "workspace")
        errors.extend(_validate_required(workspace, ["id", "status", "last_update", "context"]))
        if workspace["data"]:
            errors.extend(validate_lint_status(workspace["data"]))
            if "ultimo_aviso_logbook" in workspace["data"]:
                try:
                    date.fromisoformat(workspace["data"]["ultimo_aviso_logbook"])
                except (TypeError, ValueError):
                    errors.append("ERROR: ultimo_aviso_logbook en workspace.md debe ser una fecha AAAA-MM-DD")
            structured.append(workspace)

    contactos_path = contactos_file or CONTACTOS_FILE
    if os.path.exists(contactos_path):
        contactos = _document(contactos_path, "contactos")
        errors.extend(_validate_required(contactos, ["id", "status", "last_update", "context"]))
        if contactos["data"] and contactos["data"].get("status") not in VALID_STATUS:
            errors.append(f"ERROR: {contactos['path']} tiene un status inválido: {contactos['data'].get('status')}")
        if contactos["data"] is not None:
            structured.append(contactos)

    seen = {}
    for doc in structured:
        identifier = doc["data"].get("id")
        if not identifier:
            continue
        if not ID_PATTERN.fullmatch(identifier):
            errors.append(f"ERROR: {doc['path']} tiene un id inválido: {identifier}")
        folded = identifier.casefold()
        if folded in seen:
            errors.append(f"ERROR: id duplicado '{identifier}' en {seen[folded]} y {doc['path']}")
        else:
            seen[folded] = doc["path"]
    return errors


def _records(documents, kind):
    records = []
    for doc in documents:
        if doc["kind"] == kind and doc["data"]:
            item = dict(doc["data"])
            item.update(path=doc["path"], area=doc["area"], kind=kind)
            records.append(item)
    return records


def get_projects(documents=None):
    return _records(documents or collect_documents(), "project")


def get_area_records(documents=None):
    return _records(documents or collect_documents(), "area_record")


def get_canonicals(documents=None):
    return _records(documents or collect_documents(), "canonical")


def _escape_table(value):
    return str(value).replace("\r", " ").replace("\n", " ").replace("|", "\\|")


def _table(title, records, canonical=False):
    if canonical:
        lines = [f"## {title}", "", "| ID | Área | Last Update | Contexto | Link |", "| --- | --- | --- | --- | --- |"]
    else:
        lines = [f"## {title}", "", "| ID | Área | Status | Last Update | Contexto | Link |", "| --- | --- | --- | --- | --- | --- |"]
    for record in sorted(records, key=lambda item: (item["area"], item["id"].casefold())):
        values = [_escape_table(record[key]) for key in ("id", "area")]
        if not canonical:
            values.append(_escape_table(record["status"]))
        values.extend([_escape_table(record["last_update"]), _escape_table(record["context"])])
        values.append(f"[{_escape_table(record['id'])}]({record['path']})")
        lines.append("| " + " | ".join(values) + " |")
    return lines


def generate_index(projects, area_records, canonicals, index_file=None):
    lines = ["# Índice de la Bitácora", ""]
    lines.extend(_table("Proyectos", projects))
    lines.append("")
    lines.extend(_table("Registros de área", area_records))
    lines.append("")
    lines.extend(_table("Documentos canónicos", canonicals, canonical=True))
    destination = index_file or INDEX_FILE
    with open(destination, "w", encoding="utf-8", newline="\n") as handle:
        handle.write("\n".join(lines) + "\n")
    print(f"OK: {relpath(destination)} actualizado.")


def _routing_summary(context, limit=360):
    """Extracto determinista para descubrir proyectos sin cargar su contexto completo."""
    compact = " ".join(str(context).split())
    if len(compact) <= limit:
        return compact
    cut = compact.rfind(" ", 0, limit + 1)
    return compact[:cut if cut > 0 else limit].rstrip(" ,;:") + "…"


def generate_project_catalog(projects, catalog_file=None):
    """Genera un índice compacto, un proyecto por línea (JSON Lines), para enrutar y descubrir proyectos.

    Una línea por proyecto permite que una búsqueda de texto (grep) devuelva la ficha completa.
    """
    entries = []
    for project in sorted(projects, key=lambda item: (item["area"], item["id"].casefold())):
        entries.append({
            "id": project["id"],
            "area": project["area"],
            "status": project["status"],
            "last_update": project["last_update"],
            "summary": _routing_summary(project["context"]),
            "tags": project.get("tags", []),
            "topics": project.get("topics", []),
            "path": project["path"],
        })
    destination = catalog_file or PROJECT_CATALOG_FILE
    with open(destination, "w", encoding="utf-8", newline="\n") as handle:
        for entry in entries:
            handle.write(json.dumps(entry, ensure_ascii=False, separators=(",", ":")) + "\n")
    print(f"OK: {relpath(destination)} actualizado.")


def load_library_catalog(area, catalog_file=None):
    path = catalog_file or os.path.join(AREAS_DIR, area, "biblioteca", "catalogo.json")
    if not os.path.exists(path):
        return [], []
    try:
        with open(path, "r", encoding="utf-8") as handle:
            entries = json.load(handle)
    except (OSError, json.JSONDecodeError) as exc:
        return [], [f"ERROR: {relpath(path)} no es un catálogo JSON válido: {exc}"]
    if not isinstance(entries, list):
        return [], [f"ERROR: {relpath(path)} debe contener una lista"]
    errors = []
    for position, entry in enumerate(entries, 1):
        if not isinstance(entry, dict):
            errors.append(f"ERROR: entrada {position} de {relpath(path)} no es un objeto")
            continue
        for field in ("title", "path", "topics"):
            if not entry.get(field):
                errors.append(f"ERROR: entrada {position} de {relpath(path)} no tiene '{field}'")
        topics = entry.get("topics", [])
        if not isinstance(topics, list):
            errors.append(f"ERROR: entrada {position} de {relpath(path)} tiene topics que no es una lista")
        target = os.path.join(ROOT, entry.get("path", ""))
        if entry.get("path") and not os.path.isfile(target):
            errors.append(f"ERROR: la referencia de biblioteca no existe: {entry['path']}")
    return entries, errors


def _thematic_items(records, area):
    items = []
    for record in records:
        if record.get("area") != area:
            continue
        topics = record.get("topics", [])
        if not isinstance(topics, list):
            topics = [topics]
        label = record["id"]
        if record.get("kind") in {"derived", "canonical"}:
            try:
                with open(os.path.join(ROOT, record["path"]), "r", encoding="utf-8") as handle:
                    content = handle.read()
                content = YAML_PATTERN.sub("", content, count=1)
                heading = re.search(r"^# ([^#].+)$", content, re.MULTILINE)
                if heading:
                    label = heading.group(1).strip()
            except OSError:
                pass
        elif record.get("kind") == "project" and record.get("status") != "active":
            status_label = {"paused": "pausado", "cancelled": "cancelado"}.get(record.get("status"), "completado")
            label = f"{label} ({status_label})"
        for topic in topics:
            items.append((topic, label, record["path"]))
    return items


def _relative_link(target, destination):
    return os.path.relpath(os.path.join(ROOT, target), os.path.dirname(destination)).replace(os.sep, "/")


def generate_thematic_map(documents, projects, area_records, catalog, area, destination=None):
    path = destination or os.path.join(AREAS_DIR, area, "docs", "mapa-tematico.md")
    os.makedirs(os.path.dirname(path), exist_ok=True)
    records = projects + area_records
    for kind in ("derived", "canonical"):
        records.extend(_records(documents, kind))
    thematic_items = _thematic_items(records, area)
    topics = {topic for topic, _identifier, _target in thematic_items}
    topics.update(topic for entry in catalog for topic in entry.get("topics", []))
    grouped = {topic: {"projects": [], "documents": [], "library": []} for topic in topics}
    for topic, identifier, target in thematic_items:
        bucket = "projects" if "/proyectos/" in target and target.endswith("README.md") else "documents"
        grouped[topic][bucket].append((identifier, target))
    for entry in catalog:
        for topic in entry.get("topics", []):
            grouped[topic]["library"].append((entry["title"], entry["path"]))

    lines = [
        "---",
        f'id: "{area}-mapa-tematico"',
        f'context: "Vista generada de conexiones temáticas entre proyectos, documentos y referencias externas del área {area}."',
        f"tags: [pkm, {area}, mapa, temas]",
        "---",
        "",
        f"# Mapa temático de {area}",
        "",
        "> Vista generada automáticamente por `scripts/manager.py`. No editar a mano.",
        "",
        "Un elemento puede aparecer en varios temas. La coincidencia temática facilita el descubrimiento, pero no implica por sí sola una relación sustantiva.",
    ]
    topic_labels = load_topic_labels()
    section_labels = (("projects", "Proyectos"), ("documents", "Documentos"), ("library", "Biblioteca"))
    for topic in sorted(grouped, key=str.casefold):
        label = topic_labels.get(topic, topic.replace("-", " ").capitalize())
        buckets = grouped[topic]
        if not any(buckets.values()):
            continue
        lines.extend(["", f"## {label}"])
        for bucket, section in section_labels:
            entries = sorted(set(buckets[bucket]), key=lambda item: item[0].casefold())
            if not entries:
                continue
            lines.extend(["", f"### {section}", ""])
            lines.extend(f"- [{name}]({_relative_link(target, path)})" for name, target in entries)
    with open(path, "w", encoding="utf-8", newline="\n") as handle:
        handle.write("\n".join(lines) + "\n")
    print(f"OK: mapa temático en {relpath(path)} actualizado.")


def generate_thematic_maps(documents, projects, area_records):
    errors = []
    generated = []
    if not os.path.isdir(AREAS_DIR):
        return errors, generated
    for area in sorted(name for name in os.listdir(AREAS_DIR) if os.path.isdir(os.path.join(AREAS_DIR, name))):
        catalog, catalog_errors = load_library_catalog(area)
        errors.extend(catalog_errors)
        records = projects + area_records
        records += _records(documents, "derived") + _records(documents, "canonical")
        has_topics = bool(_thematic_items(records, area) or any(entry.get("topics") for entry in catalog))
        destination = os.path.join(AREAS_DIR, area, "docs", "mapa-tematico.md")
        if has_topics or os.path.exists(destination):
            generate_thematic_map(documents, projects, area_records, catalog, area, destination)
            generated.append(relpath(destination))
    return errors, generated


def _last_commit(record):
    # Marca de tiempo y fecha del último commit que tocó el proyecto (su carpeta, o el fichero si
    # es un .md suelto o un registro de área), sin contar los commits de sistema (`[META]` y
    # `[PREFIJO] sistema:`), que tocan muchos proyectos a la vez sin ser trabajo en ellos. Sin Git
    # o sin historial usa el last_update del frontmatter, que cuenta como anterior a cualquier
    # commit del mismo día.
    path = record["path"]
    target = path
    if "/proyectos/" in path and os.path.basename(path).lower() == "readme.md":
        target = os.path.dirname(path)
    try:
        result = subprocess.run(
            ["git", "log", "-1", "--format=%ct", "-E", "--invert-grep",
             "--grep=^(\\[META\\]|\\[[A-Z]+\\] sistema:)", "--", target],
            cwd=ROOT, capture_output=True, text=True, timeout=20,
        )
        found = result.stdout.strip()
        if result.returncode == 0 and found:
            return int(found), datetime.fromtimestamp(int(found)).strftime("%Y-%m-%d")
    except (OSError, ValueError, subprocess.SubprocessError):
        pass
    fallback = str(record.get("last_update", ""))
    try:
        return int(datetime.strptime(fallback, "%Y-%m-%d").timestamp()), fallback
    except ValueError:
        return 0, fallback


def _active_records(records):
    return sorted(
        (record for record in records if record.get("status") == "active"),
        key=lambda item: (item["area"], item["id"].casefold()),
    )


def _as_date(value):
    try:
        return date.fromisoformat(str(value))
    except ValueError:
        return None


def estado_por_revisar(records, dates=None):
    # Proyectos y registros activos cuyo estado conviene revisar con un agente capaz: `context` o un
    # ítem de `next` demasiado largos (el estado se acumula en vez de sustituirse) o trabajo
    # posterior a la última actualización del estado. `revision_estado` (AAAA-MM-DD) lo pone quien
    # revisa y reinicia solo el segundo criterio: el tamaño no se silencia, se corrige.
    pending = []
    for record in _active_records(records):
        reasons = []
        context_size = len(str(record.get("context", "")))
        if context_size > CONTEXT_LIMIT:
            reasons.append(f"`context` de {context_size} caracteres (límite {CONTEXT_LIMIT})")
        items = record.get("next", [])
        if not isinstance(items, list):
            items = [items]
        longest = max((len(str(item)) for item in items if item), default=0)
        if longest > NEXT_ITEM_LIMIT:
            reasons.append(f"un ítem de `next` de {longest} caracteres (límite {NEXT_ITEM_LIMIT})")
        found = (dates or {}).get(record["path"]) or _last_commit(record)
        reference = max(
            (d for d in (_as_date(record.get("last_update")), _as_date(record.get("revision_estado"))) if d),
            default=None,
        )
        worked = _as_date(found[1])
        if reference and worked and (worked - reference).days >= STALE_DAYS:
            reasons.append(f"trabajo hasta {worked.isoformat()} con el estado al {reference.isoformat()}")
        if reasons:
            pending.append((record, reasons))
    return pending


def report_estado(pending):
    if not pending:
        return
    print(f"AVISO: {len(pending)} proyecto(s) con el estado por revisar. Pedir a un agente capaz que lo revise:")
    for record, reasons in pending:
        print(f"   - {record['id']}: " + "; ".join(reasons))
    print("   Mover lo histórico a un documento del proyecto sin borrar nada, dejar el estado vigente y")
    print("   anotar `revision_estado: AAAA-MM-DD` en su frontmatter.")


def vence_aviso_logbook(ultima_fecha, hoy):
    # Tres meses naturales, ajustando al último día del mes de destino.
    year, month = divmod(ultima_fecha.month - 1 + 3, 12)
    year += ultima_fecha.year
    month += 1
    day = min(ultima_fecha.day, monthrange(year, month)[1])
    return hoy >= date(year, month, day)


def update_workspace(records, workspace_file=None, dates=None, pending=None, *, registrar_aviso=False, hoy=None):
    path = workspace_file or WORKSPACE_FILE
    if not os.path.exists(path):
        return
    with open(path, "r", encoding="utf-8") as handle:
        content = handle.read()
    match = YAML_PATTERN.match(content)
    frontmatter = match.group(0) if match else ""
    hoy = hoy or date.today()
    campo = "ultimo_aviso_logbook"
    ultima = (parse_yaml(frontmatter) or {}).get(campo)
    mostrar_aviso = False
    if match and (ultima is None or registrar_aviso):
        # La instalación inicia el plazo. Solo el agente confirma que mostró el aviso.
        linea = f"{campo}: {hoy.isoformat()}"
        if re.search(r"^ultimo_aviso_logbook:", frontmatter, re.M):
            frontmatter = re.sub(r"^ultimo_aviso_logbook:.*$", linea, frontmatter, flags=re.M)
        else:
            frontmatter = frontmatter.replace("---\n", "---\n" + linea + "\n", 1)
    elif ultima:
        mostrar_aviso = vence_aviso_logbook(date.fromisoformat(ultima), hoy)
    active = _active_records(records)
    dated = [((dates or {}).get(record["path"]) or _last_commit(record), record) for record in active]
    dated.sort(key=lambda item: item[1]["id"].casefold())
    dated.sort(key=lambda item: item[0], reverse=True)
    lines = [
        "# Workspace",
        "",
        "> Vista generada automáticamente: proyectos y registros de área activos. Los pendientes de cada uno están en su `next`.",
        "",
        "## Trabajados más recientemente",
        "",
    ]
    lines.extend(
        f"- [{record['id']}]({record['path']}) · {record['area']} · {when[1]}"
        for when, record in dated[:RECENT_COUNT]
    )
    if mostrar_aviso:
        lines.extend([
            "",
            "## Logbook",
            "",
            "> Al empezar, pregunta en el idioma de la persona: ¿Quieres que consulte si hay novedades de Logbook en GitHub? "
            "En cuanto muestres la pregunta, ejecuta `python3 scripts/manager.py --aviso-logbook` aunque decline o no responda. "
            "Solo si acepta, lee la sección Logbook updates de `LOGBOOK.md` (en la bitácora original, de `README.md`) y sigue sus pasos.",
        ])
    if pending:
        lines.extend([
            "",
            "## Estado por revisar",
            "",
            "> Avisar a la persona al empezar de que estos proyectos piden que un agente capaz revise su estado: mover lo histórico a un documento sin borrar nada, dejar el estado vigente y anotar `revision_estado` en su frontmatter. Un agente de capacidad limitada no reescribe ni borra para cumplir este aviso.",
            "",
        ])
        lines.extend(f"- [{record['id']}]({record['path']}): " + "; ".join(reasons) for record, reasons in pending)
    lines.extend(["", "## Activos por área", ""])
    by_area = {}
    for record in active:
        by_area.setdefault(record["area"], []).append(record)
    for area in sorted(by_area):
        links = ", ".join(f"[{record['id']}]({record['path']})" for record in by_area[area])
        lines.append(f"**{area.capitalize()}:** {links}")
        lines.append("")
    with open(path, "w", encoding="utf-8", newline="\n") as handle:
        handle.write(frontmatter + "\n" + "\n".join(lines).rstrip("\n") + "\n")
    print("OK: workspace.md actualizado.")


RELATIVE_LINK_PATTERN = re.compile(r"\[([^\]\n]*)\]\(([^)\s]+)(?:\s+\"[^\"]*\")?\)")


def _plain_relative_links(text):
    # Los enlaces relativos de un next parten de la carpeta del proyecto y no valen en un fichero
    # de la raíz: se dejan como texto, con solo el nombre del fichero si el texto era una ruta.
    def replace(match):
        label, target = match.group(1), match.group(2)
        if URL_SCHEME_PATTERN.match(target):
            return match.group(0)
        if label == target or label.endswith(".md"):
            label = label.rstrip("/").rsplit("/", 1)[-1]
        return label

    return RELATIVE_LINK_PATTERN.sub(replace, text)


def update_dashboard(records, dashboard_file=None):
    by_area = {}
    for record in _active_records(records):
        by_area.setdefault(record["area"], []).append(record)
    lines = [
        "# Dashboard - Pendientes activos",
        "",
        "> Vista generada automáticamente. Refleja los campos `next` de los proyectos y registros de área activos. Se lee bajo demanda, no al inicio de sesión.",
    ]
    for area in sorted(by_area):
        lines.append(f"\n## {area.capitalize()}")
        for record in by_area[area]:
            lines.append(f"\n**[{record['id'].upper()}]({record['path']})**")
            next_items = record.get("next", [])
            if not isinstance(next_items, list):
                next_items = [next_items]
            lines.extend(f"- {_plain_relative_links(str(item))}" for item in next_items if item)
    path = dashboard_file or DASHBOARD_FILE
    with open(path, "w", encoding="utf-8", newline="\n") as handle:
        handle.write("\n".join(lines) + "\n")
    print(f"OK: {relpath(path)} actualizado.")


def _markdown_files_for_links():
    files = []
    if os.path.isdir(AREAS_DIR):
        for root, dirs, names in os.walk(AREAS_DIR):
            dirs[:] = sorted(name for name in dirs if name != "fuentes")
            files.extend(os.path.join(root, name) for name in sorted(names) if name.endswith(".md"))
    if os.path.exists(CONTACTOS_FILE):
        files.append(CONTACTOS_FILE)
    return files


def _relative_markdown_links(path):
    """Destinos .md de los enlaces relativos de un documento, ya resueltos a ruta absoluta."""
    with open(path, "r", encoding="utf-8") as handle:
        content = handle.read()
    content = INLINE_CODE_PATTERN.sub("", CODE_FENCE_PATTERN.sub("", content))
    targets = []
    for raw in LINK_PATTERN.findall(content):
        if URL_SCHEME_PATTERN.match(raw) or raw.startswith(("#", "/")):
            continue
        target = unquote(raw.split("#", 1)[0].split("?", 1)[0])
        if target.endswith(".md"):
            targets.append((raw, os.path.abspath(os.path.join(os.path.dirname(path), target))))
    return targets


def check_links():
    """Enlaces .md rotos y canónicos sin ningún enlace entrante sustantivo.

    Solo se comprueban destinos .md dentro de la bitácora: los enlaces a código de otros
    repositorios no se pueden verificar desde aquí. Los índices y mapas generados no cuentan
    como enlace entrante, y las fuentes no se editan, así que no se revisan.
    """
    root = os.path.abspath(ROOT)
    broken = []
    inbound = set()
    for path in _markdown_files_for_links():
        generated = os.path.basename(path) == "mapa-tematico.md"
        for raw, target in _relative_markdown_links(path):
            if os.path.commonpath([root, target]) != root:
                continue
            if os.path.exists(target):
                if not generated and target != os.path.abspath(path):
                    inbound.add(target)
            else:
                broken.append((relpath(path), raw))
    orphans = [
        relpath(path)
        for path in _markdown_files_for_links()
        if classify_path(path) == "canonical" and os.path.abspath(path) not in inbound
    ]
    return broken, orphans


def report_links(limit=10):
    broken, orphans = check_links()
    if broken:
        print(f"AVISO: {len(broken)} enlace(s) .md roto(s). Corrígelos o retíralos:")
        for source, target in broken[:limit]:
            print(f"   - {source} -> {target}")
        if len(broken) > limit:
            print(f"   ... y {len(broken) - limit} más.")
    if orphans:
        print("AVISO: canónico(s) sin ningún enlace entrante sustantivo (enlázalo desde un proyecto o documento):")
        for source in orphans:
            print(f"   - {source}")


def check_reserved_areas():
    if not os.path.isdir(AREAS_DIR):
        return
    clash = [
        name for name in sorted(os.listdir(AREAS_DIR))
        if os.path.isdir(os.path.join(AREAS_DIR, name)) and name.casefold() in RESERVED_NAMES
    ]
    if clash:
        print("AVISO: área(s) con nombre reservado por la estructura: " + ", ".join(clash))
        print("   Conviene renombrarlas para evitar rutas ambiguas (areas/<nombre>/<nombre>/).")


def _ensure_utf8_streams():
    # En Windows, stdout/stderr redirigidos (pipe, hook) no usan UTF-8 por defecto y una ruta
    # con caracteres no representables podría romper el script a mitad.
    for stream in (sys.stdout, sys.stderr):
        if hasattr(stream, "reconfigure"):
            stream.reconfigure(encoding="utf-8", errors="replace")


UNQUOTED_RESERVED_START = set("`@%&*!|>{?,")


def frontmatter_issues(content):
    """Devuelve (línea, mensaje) de lo que un lector YAML estándar rechazaría en el frontmatter.

    Revisa solo el subconjunto que usa la bitácora: `clave: valor` y `- valor`. Las tres causas
    habituales son un valor sin comillas con `: ` o ` #`, un valor entre comillas dobles con otra
    comilla doble sin escapar y un valor que empieza por un carácter reservado.
    """
    match = YAML_PATTERN.match(content)
    if not match:
        return []
    issues = []
    for offset, raw_line in enumerate(match.group(1).splitlines(), start=2):
        stripped = raw_line.strip()
        if not stripped or stripped.startswith("#"):
            continue
        is_item = stripped.startswith("- ")
        if is_item:
            value = stripped[2:].strip()
        elif not raw_line[:1].isspace() and ":" in raw_line:
            value = raw_line.split(":", 1)[1].strip()
        else:
            continue
        if not value or (not is_item and value.startswith("[") and value.endswith("]")):
            continue
        if value[0] == '"':
            body = value[1:-1] if len(value) > 1 and value.endswith('"') else None
            if body is None or re.search(r'(?<!\\)"', body):
                issues.append((offset, "comilla doble sin escapar dentro de un valor entre comillas dobles (escribir \\\" o evitarla)"))
        elif value[0] == "'":
            body = value[1:-1] if len(value) > 1 and value.endswith("'") else None
            if body is None or re.search(r"(?<!')'(?!')", body.replace("''", "")):
                issues.append((offset, "comilla simple sin duplicar dentro de un valor entre comillas simples"))
        elif value[0] in UNQUOTED_RESERVED_START or value[0] == "[":
            issues.append((offset, f"valor sin comillas que empieza por «{value[0]}» (entrecomillarlo)"))
        elif ": " in value or value.endswith(":") or " #" in value:
            issues.append((offset, "valor sin comillas con «: » o « #» dentro (entrecomillarlo)"))
    return issues


def check_frontmatter_yaml():
    if not os.path.isdir(AREAS_DIR):
        return
    found = []
    for root, dirs, files in os.walk(AREAS_DIR):
        dirs.sort()
        for filename in sorted(files):
            path = os.path.join(root, filename)
            if not filename.endswith(".md") or classify_path(path) in {"ignored", "source"}:
                continue
            with open(path, "r", encoding="utf-8") as handle:
                content = handle.read()
            for line, message in frontmatter_issues(content):
                found.append(f"{relpath(path)}, línea {line}: {message}")
    if found:
        print(f"AVISO: {len(found)} problema(s) de YAML en frontmatters que un lector estándar rechazaría:")
        for item in found[:15]:
            print(f"   - {item}")
        if len(found) > 15:
            print(f"   ... y {len(found) - 15} más.")


def check_bandeja():
    if not os.path.isdir(BANDEJA_DIR):
        return
    pending = [name for name in os.listdir(BANDEJA_DIR) if name != "README.md" and not name.startswith(".")]
    if pending:
        print(f"AVISO: bandeja/ tiene material sin reubicar: {', '.join(pending)}")
        print("   Reubícalos a mano o pide a la IA que lo haga.")


def main():
    _ensure_utf8_streams()
    registrar_aviso = sys.argv[1:] == ["--aviso-logbook"]
    if sys.argv[1:] and not registrar_aviso:
        print("Uso: manager.py [--aviso-logbook]")
        return 2
    print("Ejecutando Bitácora Manager...")
    documents = collect_documents()
    errors = validate_documents(documents)
    if errors:
        for error in errors:
            print(error)
        return 1
    projects = get_projects(documents)
    area_records = get_area_records(documents)
    canonicals = get_canonicals(documents)
    thematic_errors, _generated = generate_thematic_maps(documents, projects, area_records)
    if thematic_errors:
        for error in thematic_errors:
            print(error)
        return 1
    generate_index(projects, area_records, canonicals)
    generate_project_catalog(projects)
    records = projects + area_records
    dates = {record["path"]: _last_commit(record) for record in _active_records(records)}
    pending = estado_por_revisar(records, dates)
    update_workspace(records, dates=dates, pending=pending, registrar_aviso=registrar_aviso)
    update_dashboard(records)
    check_bandeja()
    report_estado(pending)
    check_frontmatter_yaml()
    report_links()
    check_reserved_areas()
    print("Proceso completado.")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

### Hook `scripts/hooks/pre-commit`

```sh
#!/bin/sh
# Valida frontmatter y regenera índices, workspace y dashboard antes de cada commit.
# Instalado vía: git config core.hooksPath scripts/hooks

cd "$(git rev-parse --show-toplevel)" || exit 1

python3 scripts/manager.py
if [ $? -ne 0 ]; then
    echo "❌ Commit bloqueado: corrige el frontmatter señalado arriba."
    exit 1
fi

git add index.md catalogo-proyectos.jsonl workspace.md dashboard.md

# Aviso, sin bloqueo, cuando un proyecto acumula muchos commits en poco tiempo.
python3 scripts/check_ritmo.py
exit 0
```

Grant execution permission after copying it: `chmod +x scripts/hooks/pre-commit`.

### Script `scripts/check_ritmo.py`

Optional, non-blocking warning with no external dependencies. When a project reaches 60 commits in 14 days, it asks what deliverable the work serves and when it will be sufficient. It repeats the warning every 30 additional commits. It counts only commits for projects under `areas/<area>/proyectos/`. It excludes system commits from the history (`[META]` and `[PREFIX] sistema:`), using the same criterion as `manager.py`. The commit being prepared is provisionally included because the pre-commit hook does not yet know its message.

```python
#!/usr/bin/env python3
"""Aviso, sin bloquear, de proyectos con un ritmo de commits muy alto."""
import subprocess
import sys

UMBRAL = 60
REPETIR = 30
VENTANA_DIAS = 14


def proyecto_de(fichero):
    partes = fichero.split('/')
    if len(partes) > 4 and partes[0] == 'areas' and partes[2] == 'proyectos':
        return '/'.join(partes[:4])
    return None


def commits_en_ventana(ruta):
    salida = subprocess.run(
        ['git', 'log', f'--since={VENTANA_DIAS} days ago', '--format=%H', '-E',
         '--invert-grep', r'--grep=^(\[META\]|\[[A-Z]+\] sistema:)', '--', ruta],
        capture_output=True, text=True, encoding='utf-8').stdout.split()
    return len(salida)


def debe_avisar(total):
    """total incluye provisionalmente el commit que se está preparando."""
    return total >= UMBRAL and (total - UMBRAL) % REPETIR == 0


def main():
    if hasattr(sys.stdout, 'reconfigure'):
        sys.stdout.reconfigure(encoding='utf-8', errors='replace')
    ficheros = subprocess.run(
        ['git', 'diff', '--cached', '--name-only', '-z'], capture_output=True
    ).stdout.decode('utf-8', errors='surrogateescape').split('\0')
    proyectos = sorted({p for p in (proyecto_de(f) for f in ficheros) if p})
    for ruta in proyectos:
        total = commits_en_ventana(ruta) + 1
        if debe_avisar(total):
            print(f'⚠️  Ritmo: {ruta.split("/", 1)[1]} suma {total} commits en {VENTANA_DIAS} días (umbral {UMBRAL}).')
            print('   Antes de seguir: ¿a qué entrega sirve este trabajo y cuándo se da por suficiente?')
            print('   Anótalo en el `context` o en "Para qué" del README del proyecto. El commit continúa.')
    return 0


if __name__ == '__main__':
    sys.exit(main())
```

### Script `scripts/sync.py`

No external dependencies, only the standard Python 3 library. This is the canonical implementation of synchronisation (see `instrucciones/sincronizacion.md`). The AI runs it with `start` when beginning a session and `finish` when ending it, and relies on the script's algorithm.

```python
#!/usr/bin/env python3
"""
Bitácora Sync - sincronización conservadora de Git.

Uso:
    python3 scripts/sync.py status
    python3 scripts/sync.py start
    python3 scripts/sync.py finish

Códigos de salida:
    0  Estado correcto o sincronización completada.
    2  Hace falta intervención antes de considerar el repositorio sincronizado.
    3  No se pudo comprobar/publicar el remoto (por ejemplo, sin conexión).
    4  Error de configuración o de Git.
"""

from __future__ import annotations

import argparse
import subprocess
import sys
from dataclasses import dataclass
from pathlib import Path

EXIT_OK = 0
EXIT_NEEDS_ATTENTION = 2
EXIT_REMOTE_UNAVAILABLE = 3
EXIT_GIT_ERROR = 4


class GitError(RuntimeError):
    pass


@dataclass
class RepoState:
    root: Path
    branch: str
    upstream: str | None
    dirty: bool
    changes: list[str]
    ahead: int | None = None
    behind: int | None = None


def git(*args: str, cwd: Path | None = None, check: bool = True) -> subprocess.CompletedProcess[str]:
    try:
        result = subprocess.run(
            ["git", *args],
            cwd=cwd,
            text=True,
            encoding="utf-8",
            errors="replace",
            stdout=subprocess.PIPE,
            stderr=subprocess.PIPE,
            check=False,
        )
    except FileNotFoundError as exc:
        raise GitError("Git no está instalado o no está disponible en PATH.") from exc

    if check and result.returncode != 0:
        detail = (result.stderr or result.stdout).strip()
        raise GitError(f"git {' '.join(args)} falló: {detail or 'error desconocido'}")
    return result


def repo_root() -> Path:
    # El repositorio que se sincroniza es el que contiene este script, no el de la carpeta
    # de trabajo: lanzado desde otro repositorio (un repo de código vinculado, por ejemplo)
    # sincroniza igualmente la bitácora y nunca ese otro repositorio.
    script_dir = Path(__file__).resolve().parent
    return Path(git("rev-parse", "--show-toplevel", cwd=script_dir).stdout.strip()).resolve()


def current_branch(root: Path) -> str:
    result = git("symbolic-ref", "--quiet", "--short", "HEAD", cwd=root, check=False)
    if result.returncode != 0 or not result.stdout.strip():
        raise GitError("HEAD está desacoplado (detached HEAD). Cambia a una rama normal antes de sincronizar.")
    return result.stdout.strip()


def upstream_branch(root: Path) -> str | None:
    result = git("rev-parse", "--abbrev-ref", "--symbolic-full-name", "@{u}", cwd=root, check=False)
    return result.stdout.strip() if result.returncode == 0 and result.stdout.strip() else None


def working_tree_changes(root: Path) -> list[str]:
    result = git("status", "--porcelain=v1", "--untracked-files=all", cwd=root)
    return [line for line in result.stdout.splitlines() if line.strip()]


def collect_state(root: Path) -> RepoState:
    changes = working_tree_changes(root)
    return RepoState(root, current_branch(root), upstream_branch(root), bool(changes), changes)


def remote_name(upstream: str) -> str:
    return upstream.split("/", 1)[0]


def is_local_permission_error(detail: str) -> bool:
    normalized = detail.lower()
    permission_markers = (
        "read-only file system",
        "sistema de ficheros de sólo lectura",
        "sistema de ficheros de solo lectura",
        "sistema de archivos de sólo lectura",
        "sistema de archivos de solo lectura",
        "permission denied",
        "permiso denegado",
        "operation not permitted",
        "operación no permitida",
    )
    git_metadata = (".git/", ".git\\", "fetch_head", "index.lock")
    return any(marker in normalized for marker in permission_markers) and any(
        marker in normalized for marker in git_metadata
    )


def fetch(state: RepoState) -> bool:
    assert state.upstream
    result = git("fetch", "--prune", remote_name(state.upstream), cwd=state.root, check=False)
    if result.returncode != 0:
        detail = (result.stderr or result.stdout).strip()
        if is_local_permission_error(detail):
            raise GitError(
                "Git no puede escribir sus metadatos locales. El agente debe repetir "
                "sync.py con permiso para escribir en .git; no es un fallo de conexión con GitHub."
            )
        print("AVISO: no se pudo contactar con el repositorio remoto.")
        if detail:
            print(f"       Git: {detail}")
        return False
    return True


def measure(state: RepoState) -> None:
    assert state.upstream
    result = git("rev-list", "--left-right", "--count", f"HEAD...{state.upstream}", cwd=state.root)
    parts = result.stdout.strip().split()
    if len(parts) != 2:
        raise GitError("Git devolvió un estado ahead/behind inesperado.")
    state.ahead, state.behind = int(parts[0]), int(parts[1])


def refresh(state: RepoState) -> bool:
    if not state.upstream or not fetch(state):
        return False
    measure(state)
    return True


def print_changes(changes: list[str], limit: int = 12) -> None:
    if not changes:
        return
    print("Cambios locales sin commit:")
    for line in changes[:limit]:
        print(f"  {line}")
    if len(changes) > limit:
        print(f"  ... y {len(changes) - limit} más.")


def print_state(state: RepoState, remote_checked: bool) -> None:
    print(f"Repositorio: {state.root}")
    print(f"Rama:        {state.branch}")
    print(f"Upstream:    {state.upstream or 'no configurado'}")
    print(f"Trabajo:     {'con cambios sin commit' if state.dirty else 'limpio'}")
    if remote_checked and state.ahead is not None and state.behind is not None:
        print(f"Commits:     {state.ahead} por publicar / {state.behind} por incorporar")
    print_changes(state.changes)


def explain_no_upstream(state: RepoState) -> int:
    print_state(state, remote_checked=False)
    remotes = git("remote", cwd=state.root).stdout.split()
    if not remotes:
        print("INFO: no hay remoto configurado. Bitácora está funcionando en modo local.")
        return EXIT_NEEDS_ATTENTION if state.dirty else EXIT_OK

    if "origin" in remotes:
        exists = git("show-ref", "--verify", "--quiet", f"refs/remotes/origin/{state.branch}", cwd=state.root, check=False)
        if exists.returncode == 0:
            print(f"AVISO: existe origin/{state.branch}, pero la rama local no tiene upstream configurado.")
            print("       Si corresponde, configúralo una vez con:")
            print(f"       git branch --set-upstream-to=origin/{state.branch} {state.branch}")
            return EXIT_NEEDS_ATTENTION

    print("AVISO: existe un remoto, pero la rama actual no tiene upstream. No se sincroniza automáticamente.")
    return EXIT_NEEDS_ATTENTION


def fast_forward(state: RepoState) -> bool:
    assert state.upstream
    result = git("merge", "--ff-only", state.upstream, cwd=state.root, check=False)
    if result.returncode != 0:
        detail = (result.stderr or result.stdout).strip()
        print("ERROR: no se pudo actualizar mediante fast-forward.")
        if detail:
            print(f"       Git: {detail}")
        return False
    return True


def push(state: RepoState) -> bool:
    result = git("push", cwd=state.root, check=False)
    if result.returncode != 0:
        detail = (result.stderr or result.stdout).strip()
        print("AVISO: no se pudieron publicar los commits locales.")
        if detail:
            print(f"       Git: {detail}")
        return False
    return True


def cmd_status() -> int:
    state = collect_state(repo_root())
    if not state.upstream:
        return explain_no_upstream(state)
    if not refresh(state):
        print_state(state, remote_checked=False)
        return EXIT_REMOTE_UNAVAILABLE
    print_state(state, remote_checked=True)
    if state.dirty or (state.ahead and state.behind):
        return EXIT_NEEDS_ATTENTION
    return EXIT_OK


def cmd_start() -> int:
    state = collect_state(repo_root())
    if not state.upstream:
        return explain_no_upstream(state)

    if not refresh(state):
        print_state(state, remote_checked=False)
        print("INFO: se puede trabajar sobre la copia local, pero no puede garantizarse que sea la versión más reciente.")
        return EXIT_REMOTE_UNAVAILABLE

    assert state.ahead is not None and state.behind is not None

    if state.ahead > 0 and state.behind > 0:
        print_state(state, remote_checked=True)
        print("ATENCION: local y remoto han divergido. No se ha modificado ninguna versión.")
        print("          El agente debe reconciliar los commits de forma explícita.")
        return EXIT_NEEDS_ATTENTION

    if state.dirty:
        # Publicar commits ya existentes no modifica el working tree.
        if state.ahead > 0 and state.behind == 0:
            print(f"INFO: publicando {state.ahead} commit(s) local(es) ya existentes...")
            if not push(state):
                return EXIT_REMOTE_UNAVAILABLE
            state.ahead = 0
            print("OK: commits locales publicados.")

        print_state(state, remote_checked=True)
        if state.behind > 0:
            print("ATENCION: hay cambios remotos pendientes y cambios locales sin commit.")
            print("          No se ha hecho pull ni merge para evitar mezclar trabajo.")
        else:
            print("ATENCION: existen cambios locales sin commit. Revísalos antes de iniciar una sesión limpia.")
        return EXIT_NEEDS_ATTENTION

    if state.ahead == 0 and state.behind > 0:
        print(f"INFO: incorporando {state.behind} commit(s) remoto(s)...")
        if not fast_forward(state):
            return EXIT_NEEDS_ATTENTION
        print("OK: copia local actualizada mediante fast-forward.")
        return EXIT_OK

    if state.ahead > 0 and state.behind == 0:
        print(f"INFO: publicando {state.ahead} commit(s) local(es)...")
        if not push(state):
            return EXIT_REMOTE_UNAVAILABLE
        print("OK: commits locales publicados. Repositorio sincronizado.")
        return EXIT_OK

    print("OK: repositorio sincronizado con el remoto.")
    return EXIT_OK


def cmd_finish() -> int:
    state = collect_state(repo_root())

    if state.dirty:
        print_state(state, remote_checked=False)
        print("ATENCION: hay cambios sin commit. `sync.py finish` no crea commits automáticamente.")
        print("          Revisa, valida y crea un commit significativo antes de repetir el cierre.")
        return EXIT_NEEDS_ATTENTION

    if not state.upstream:
        return explain_no_upstream(state)

    if not refresh(state):
        print_state(state, remote_checked=False)
        print("AVISO: el trabajo local está guardado, pero no puede comprobarse si está disponible para otros equipos.")
        return EXIT_REMOTE_UNAVAILABLE

    assert state.ahead is not None and state.behind is not None

    if state.ahead > 0 and state.behind > 0:
        print_state(state, remote_checked=True)
        print("ATENCION: local y remoto han divergido. No se ha reescrito ni mezclado ningún commit.")
        return EXIT_NEEDS_ATTENTION

    if state.ahead == 0 and state.behind > 0:
        print(f"INFO: el remoto avanzó {state.behind} commit(s) durante la sesión.")
        if not fast_forward(state):
            return EXIT_NEEDS_ATTENTION
        print("OK: cambios remotos incorporados. No había commits locales pendientes.")
        return EXIT_OK

    if state.ahead > 0 and state.behind == 0:
        print(f"INFO: publicando {state.ahead} commit(s) local(es)...")
        if not push(state):
            print("AVISO: el trabajo está guardado localmente, pero todavía no está disponible para los otros equipos.")
            return EXIT_REMOTE_UNAVAILABLE
        print("OK: sesión sincronizada con el remoto.")
        return EXIT_OK

    print("OK: sesión cerrada con el repositorio sincronizado.")
    return EXIT_OK


def _ensure_utf8_streams() -> None:
    # En Windows, stdout/stderr redirigidos (pipe, fichero) no usan UTF-8 por defecto,
    # y print() de texto acentuado puede escribirse en la codepage local en vez de UTF-8.
    for stream in (sys.stdout, sys.stderr):
        if hasattr(stream, "reconfigure"):
            stream.reconfigure(encoding="utf-8", errors="replace")


def main() -> int:
    _ensure_utf8_streams()
    parser = argparse.ArgumentParser(description="Sincronización conservadora de Git para Bitácora.")
    parser.add_argument("command", choices=("status", "start", "finish"))
    args = parser.parse_args()

    try:
        return {"status": cmd_status, "start": cmd_start, "finish": cmd_finish}[args.command]()
    except GitError as exc:
        print(f"ERROR: {exc}", file=sys.stderr)
        return EXIT_GIT_ERROR
    except KeyboardInterrupt:
        print("\nInterrumpido.", file=sys.stderr)
        return 130


if __name__ == "__main__":
    sys.exit(main())
```

### Non-editable documents (DOCX, PDF, PPTX, XLSX, etc.)

The person can place any document they have to hand in `bandeja/`, in its existing format: Word, PDF, PowerPoint, Excel or similar. The AI handles conversion. Originals stay in their normal location (email, document management system). Logbook stores only a read-only `.md` copy with the same name as the original. Regenerate it when the original changes.

The AI generates the copy with [markitdown](https://github.com/microsoft/markitdown) (`pip install -r requirements.txt`) from the terminal: `markitdown ruta/original.docx -o ruta/original.md`. This is the default conversion for any material arriving in `bandeja/` in a non-Markdown format, and the token cost is marginal because the AI invokes the command and the tool processes the document.

Conversion is worthwhile for two reasons. Plain text is the format an AI can read most easily, without having to parse an Office binary internally. It is also much smaller. A `.docx` or `.pdf` with layout, styles and embedded images can take up several megabytes. Its Markdown equivalent, containing only text and tables, generally occupies a few kilobytes: a reduction of several orders of magnitude. This makes it possible to store years of documentation, hundreds of projects and their sources in Git without the repository growing beyond a few megabytes in total. Versioning the native originals would multiply that size and, over time, make the repository slow to clone and synchronise. Conversion has a limitation: it preserves text and tables, but loses visual layouts, diagrams, charts and screenshots carried as images in the original. When the visual content matters, the original remains the reference and the Markdown copy helps the AI consult its text quickly.

## License

Logbook - persistent working memory system for AI
Copyright (c) 2026 Igor Díaz de Guereñu

This document (methodology, rules, instruction modules and included code: `scripts/manager.py`, `scripts/hooks/pre-commit`, `scripts/check_ritmo.py`, `scripts/sync.py`, `scripts/instalar_global.py`) is licensed under:

**Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**

You are free to:

- **Share:** copy and redistribute the material in any medium or format.
- **Adapt:** remix, transform and build upon the material.

Under the following terms:

- **Attribution:** you must give appropriate credit, provide a link to the license and indicate if changes were made. You may do so in any reasonable manner, without suggesting that the licensor endorses you or your use.
- **NonCommercial:** you may not use the material for commercial purposes, apart from the professional use expressly permitted below.
- **ShareAlike:** if you share an adapted version of the material, you must do so under the same license as the original. You do not have to publish your private logbook or the changes you make for your own use.

No additional restrictions: you may not apply legal terms or technological measures that legally restrict others from doing anything the license permits.

**Professional use is welcome.** You may use Logbook in your own work, whether you are self-employed or part of a company, public body or other organisation. This includes paid work for your clients, and adapting and installing it within your own organisation. The author grants this permission in addition to the license.

**Selling Logbook is not permitted.** Without the author's written agreement, you may not sell Logbook or an adapted version, include it in a paid product, or charge others for installing, configuring, hosting or maintaining it.

The non-commercial condition applies to recipients of this document. The original author retains the right to commercialise their own future versions, since the license is non-exclusive and does not irrevocably restrict the author's own use.

Full legal text: https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode

This license covers the system described in this document. The content each person creates while using it, including anything written in `areas/`, `workspace.md`, `contactos.md` or any other document of an individual logbook, is the property of its creator and is outside the scope of this template.

## Privacy

Your working repository may eventually contain professional, client, contractual or personal information. To protect that information:

- Keep your working logbook in a **private** repository.
- Keep credentials, passwords and tokens out of documents. Store secrets in environment variables or a secret manager, outside versioned Markdown.
- Bear in mind that any AI with access to the repository can read and potentially quote everything in it. Include only information you are comfortable with the AI being able to repeat in a response.
- Review repository access permissions (collaborators and integrations) with the same care you would apply to a conventional document management system.
- If synchronising with GitHub (see "Where the logbook lives"), remember that it provides a remote copy. A complete backup strategy requires additional measures.

## Example of workspace.md

The example uses the Spanish headings currently emitted by the bundled automation scripts. Project content and instructions can be written in the person's preferred language.

```markdown
---
id: workspace
status: active
last_update: 2026-07-15
context: "Persistent memory system. Active areas: <area-1>, <area-2>."
tags: [sistema, meta]
lint_status:
  - "areas/area-1/proyectos/proyecto-ejemplo | 2026-07-19 | 0123456789abcdef0123456789abcdef01234567"
---

# Workspace

> Vista generada automáticamente: proyectos y registros de área activos. Los pendientes de cada uno están en su `next`.

## Trabajados más recientemente

- [proyecto-ejemplo](areas/area-1/proyectos/proyecto-ejemplo/README.md) · area-1 · 2026-07-15

## Activos por área

**Area-1:** [proyecto-ejemplo](areas/area-1/proyectos/proyecto-ejemplo/README.md)
```

And the `dashboard.md` generated at the same time:

```markdown
# Dashboard - Pendientes activos

> Vista generada automáticamente. Refleja los campos `next` de los proyectos y registros de área activos. Se lee bajo demanda, no al inicio de sesión.

## Area-1

**[PROYECTO-EJEMPLO](areas/area-1/proyectos/proyecto-ejemplo/README.md)**
- prepare the agenda for the follow-up meeting on 21 July
- request the Phase 1 progress report
```

`lint_status` is optional. Each entry preserves the most recent declared coverage for a given scope rather than a history. The script validates its format and preserves the frontmatter. The semantic review and reminders are handled by the agent.

## Example of index.md

```markdown
# Índice de la Bitácora

## Proyectos

| ID | Área | Status | Last Update | Contexto | Link |
| --- | --- | --- | --- | --- | --- |
| proyecto-ejemplo | area-1 | active | 2026-07-15 | Illustrative project. | [proyecto-ejemplo](areas/area-1/proyectos/proyecto-ejemplo/README.md) |

## Registros de área

| ID | Área | Status | Last Update | Contexto | Link |
| --- | --- | --- | --- | --- | --- |
| documentos-area-1 | area-1 | active | 2026-07-15 | Illustrative area-wide collection. | [documentos-area-1](areas/area-1/docs/README.md) |

## Documentos canónicos

| ID | Área | Last Update | Contexto | Link |
| --- | --- | --- | --- | --- |
| entidad-ejemplo | area-1 | 2026-07-15 | Illustrative canonical reference. | [entidad-ejemplo](areas/area-1/canonicos/entidad-ejemplo.md) |
```

The three sections are always generated, even if a table has no rows.

## Example of a project README

```markdown
---
id: "proyecto-ejemplo"
status: active
last_update: 2026-07-15
context: "Collaboration between [Our organisation] and [External organisation] for [project objective in one sentence]. [CONFIRMADO] Contract signed on 2026-05-01, kick-off completed. [ABIERTO] Decide whether Phase 2 will be carried out with the same provider or put out to tender."
tags: [subject-area, external-organisation, keyword]
next:
  - prepare the agenda for the follow-up meeting on 21 July
  - request the Phase 1 progress report from [External organisation]
  - decide whether to put Phase 2 out to tender or extend the current contract
---

# Example Project - Collaboration [Our organisation] × [External organisation]

Working repository for [brief description of what is being done, with whom and for what purpose].

## Milestones

| Milestone | Target date | Status |
|---|---|---|
| Contract signed | 2026-05-01 | Completed |
| Kick-off | 2026-05-10 | Completed |
| Interim deliverable | ~Jun 2026 | Received late |
| Phase 1 closure | ~Oct 2026 | Pending |

## Structure

\`\`\`
fuentes/
  contrato_firmado.md           Reading copy of the original contract
  acta_kickoff_20260510.md      Kick-off meeting minutes
docs/
  00-metodo.md                  Method and working conditions
  01-plan-proyecto.md           Work plan and scenarios considered
\`\`\`

## Decisions

- **2026-05-01:** choose scenario B (reduced scope) for cost reasons compared with the initially proposed scenario A.
- **2026-06-15:** decide against involving [External collaborator] in this phase and review during Phase 2.
```

## Example of a full cycle

To illustrate how these rules work in practice, here is a full cycle for the `proyecto-ejemplo` from the preceding sections:

1. **The person provides information in conversation:** "The follow-up meeting with [External organisation] has moved to 25 July, and we have the Phase 1 report."
2. **The AI identifies the project.** From the context of the conversation it knows this concerns `proyecto-ejemplo`, because it read about it in `index.md`/`workspace.md` at the beginning of the session or the person told it directly.
3. **It edits the actual document**, updating the frontmatter in `areas/area-1/proyectos/proyecto-ejemplo/README.md`.
   - Change the affected `next` entry ("prepare the agenda for the follow-up meeting on 21 July" → "...on 25 July").
   - Remove "request the Phase 1 progress report" because it is completed.
   - Update `last_update` to today's date because this is a substantive change.
4. **The person reviews and commits:** `git commit -m "[UPDATE] area-1/proyecto-ejemplo: meeting moved to 25 July, Phase 1 report received"`.
5. **The hook runs automatically.** It validates frontmatter, regenerates all of `index.md`, and regenerates `workspace.md` and `dashboard.md` from the newly edited `next`. Leave these generated files to the hook.
6. **The next session begins.** The AI reads `workspace.md` first, opens the project README, sees the updated `next` and continues from there without the person needing to repeat the context.
