# Can Logbook run on a local model?

Yes, for short and well-defined tasks. In December 2026, two models running entirely on a desktop computer started a Logbook session, summarised a project, changed a date throughout its records and saved the change in Git. Both completed the work correctly.

The computer had a 12 GB graphics card (RTX 4070), 16 GB of memory and Windows 11. Reaching that point took several months of tests. The model mattered, and so did the program around it, the size of the context window and the way memory was shared out.

## What we tried

**August: choosing the agent program.** We connected several models through Ollama to two programs, Continue and OpenCode. With the same model, `qwen3-coder:30b`, and the same question, OpenCode answered correctly the first time, while Continue gave poor results repeatedly. We never established why, and carried on with OpenCode.

That round also produced our most useful warning. A smaller model, `gemma4:12b`, described in detail three edits it had made to a project. Git showed that no file had changed.

**Early December: Qwen4.** We moved to llama.cpp, which gives more control over memory. Qwen4 35B completed a real commit, but at under 3 tokens per second a small task took more than twelve minutes. A later task stopped when the agent opened several documents and asked for 51,611 tokens in a 32,768-token window.

**Mid-December: Inkling 2 Mini.** With a 16K window, the agent could not even answer a greeting: its first request needed 17,155 tokens. Broad reading and long command output then filled windows of 64K and 128K. With 256K, Inkling resumed the interrupted session and went on to write and test a small software change, reaching 189,014 tokens of context. Speed fell from about 34 to 21 tokens per second along the way, and a later review found errors in some of its explanations and weaknesses in its tests.

## The same test for both models

Those trials used different tasks and settings, so we repeated the work under matching conditions. Each model received an identical copy of a repository, a 64K window and the same three messages in OpenCode.

The repository was a Logbook with two particularities. It used an earlier, longer version of the rules, and it included an experimental tool server that returns a compact list of projects or the record of a single one. Both models used that server, which is not part of the published Logbook. With the published version, an agent reads the Markdown files directly, so its context use and times may differ.

| | Qwen4 35B | Inkling 2 Mini |
|---|---:|---:|
| Start the session | 67 s | 98 s |
| Recover and summarise a project | 34 s | 58 s |
| Change a date and commit | 119 s | 172 s |
| Context used at the end | 29,201 tokens | 41,856 tokens |
| Average generation speed | 53.5 tokens/s | 49.6 tokens/s |
| Result checked in Git | Correct | Correct |

Both updated the date everywhere it appeared in the project, recorded the decision, regenerated the indexes and followed the commit format. Both also pointed out that the dates they were editing had already passed. Inkling took longer mainly because it explored more and repeated some checks.

Each model ran the task once, with a different level of compression (`UD-IQ2_XXS` for Qwen4 and `UD-Q2_K_XL` for Inkling). The table shows two setups that worked on this computer. Choosing a winner would require more runs and more varied tasks.

## A setting that changed everything for Qwen4

Qwen4 had seemed slow because of its larger context window. The new tests showed otherwise. With the whole model assigned to the graphics card, it produced about 3 tokens per second even with a 4K window. Moving a small part of it to main memory made it around twenty times faster.

| Qwen4 layers with experts in main memory | Window | Tokens per second | Graphics memory used |
|---|---:|---:|---:|
| None | 64K | 2.8 to 2.9 | 11.9 GB |
| 3 | 64K | 65 to 72 | 11.7 GB |
| 6 | 64K | 54 to 60 | 11.1 GB |
| 10 | 64K | 40 to 47 | 10.3 GB |

The likely explanation is that the model did not quite fit alongside what Windows was already using. We chose six layers for the task, which left some room to spare. In llama.cpp the option is `--n-cpu-moe 6`. Inkling needed no such adjustment: it ran at about 53 tokens per second and used 10.5 GB with the same window.

## If you want to try it

- **Allow for a 64K window.** In a separate startup test, the context reached 24,394 tokens before any work began. A 32K window would leave little room for the task itself. [What does Logbook cost an agent?](logbook-agent-cost.md) breaks down that figure.
- **Leave some graphics memory free.** If generation drops to a few tokens per second, move part of the model to main memory before reducing the window.
- **Close other programs.** With 16 GB of memory, the computer had less than 1 GB free while the models were running.
- **Set the same window in the engine and in the agent program.** Otherwise, the agent may send more text than the model accepts.
- **Ask for one bounded task at a time.** Name the project and let the agent read its summary first. Broad searches are the quickest way to fill the window.
- **Check the result in Git.** A convincing description of an edit is no proof that it happened.
- **Begin with a copy of your Logbook.** During one trial, an agent consulted files outside the folder it had been told to use. A copy protects your records from mistakes, and the program's permissions should limit what else it can reach.

These are the main llama.cpp options we used for both models. Add the model file and, for Qwen4, the option described above.

```text
-ngl 99 -c 65536 -np 1 -b 256 -ub 128 -ctk q4_0 -ctv q4_0 -fa on --jinja --host 127.0.0.1
```

## What remains to be shown

A local model keeps inference on your own computer, which can matter when a Logbook contains confidential work. Connected tools may still send information elsewhere, so check them separately.

For now, we would use these models for bounded tasks whose result is easy to check. Long sessions, broad reading across many documents and unsupervised editing need further testing, as does Qwen4 with a nearly full window.
