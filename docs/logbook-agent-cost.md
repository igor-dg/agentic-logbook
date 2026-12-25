# What does Logbook cost an agent?

Logbook asks an agent to read a set of rules and recover the state of your work before it starts. That reading takes up context, the text a model can hold and process at one time, measured in tokens.

In our measurements, the core rules took about 5,300 tokens. Following them through a complete startup brought the difference to about 11,700. A large cloud model absorbs this easily, while a local model with a small window may have little space left. In longer sessions, the conversation itself becomes the main cost.

## The cost of starting

We opened the same agent, OpenCode with a local model, in two copies of a repository. One contained the core rules file, `AGENTS.md`, and the other had it removed. We typed a greeting in each and read the token counts from the inference engine.

| | Without the rules | With the rules | Difference |
|---|---:|---:|---:|
| First main request | 11,140 | 16,408 | 5,268 |
| Context after startup | 12,645 | 24,394 | 11,749 |

The first row shows the weight of the file itself. More than two thirds of that first request came from the setup around it: the agent program with its own instructions and tools, a short personal instructions file and a small experimental tool server we were testing. All of these were present in both copies, so they leave the difference unaffected.

The second row includes what the rules set in motion: synchronising the repository, reading the current state of the projects and reporting back. This is the part that lets you continue yesterday's work without explaining it again, and it grows with the amount of material the agent reads. In this case, most of it was a 20 KB overview of the active projects.

We measured each case once, using a 20 KB rules file in Spanish. Your figures will depend on your language, your model and how far you have adapted the rules.

## What happens as the conversation grows

A model receives the conversation again each time it responds. One request from you may produce dozens of responses while the agent reads files and runs commands, and each of them carries the rules, the history and the results so far.

We looked at ordinary work in one Logbook, using the counters that Codex and Claude Code keep on the computer. The table follows the sessions that reached at least eleven turns. A turn is one request and all the work the agent does to answer it.

| Average input tokens per response | Codex, 34 sessions | Claude Code, 38 sessions |
|---|---:|---:|
| Turn 1 | 46,546 | 59,503 |
| Turn 2 | 64,856 | 86,227 |
| Turn 5 | 117,435 | 170,048 |
| Turn 11 | 171,916 | 207,178 |

By turn eleven, each response in Codex handled almost four times as much text as in the first turn. The rules stay the same size throughout, so their share shrinks. Set against the average Codex response in this Logbook, about 123,000 input tokens, 5,300 tokens of rules would represent around 4%.

The two columns come from different tasks, models and periods, and Claude Code includes work delegated to subagents. Read each one downwards, as the growth of a session.

## Most of that text is reused

Providers can keep the unchanged part of a conversation in a cache and charge less for reading it again. In our records, 98% of the input in Codex and 97% in Claude Code came from the cache. A response with 170,000 input tokens may therefore contain only one or two thousand new ones.

Cached text still occupies the context window, and it still counts towards usage at the rate your provider applies.

## Does the choice of model matter?

It changes the price much more than the size of the startup. Within each program, sessions began with a similar amount of text whichever model was in use. Context then grew with all of them.

| Model | Sessions opened | First response, median | Turn 1, average | Turn 11 onwards, average |
|---|---:|---:|---:|---:|
| **Codex** | | | | |
| Luna 6 | 34 | 21,824 | 67,800 | - |
| Terra 6.1 | 194 | 23,300 | 39,924 | 204,753 |
| Sol 5.6 | 33 | 22,497 | 56,839 | 134,880 |
| Sol 6.1 | 15 | 22,580 | 88,871 | 220,393 |
| Sol 6.2 | 7 | 21,007 | 38,031 | 326,098 |
| **Claude Code** | | | | |
| Sonnet 5.5 | 57 | 51,798 | 66,621 | 295,745 |
| Sonnet 5.6 | 8 | 52,652 | 94,157 | - |
| Opus 5.5 | 2 | 51,828 | 57,355 | - |

*Input tokens per response, in the main conversation. A dash means that fewer than five sessions went that far.*

The first response is the fairest column to compare, because every session starts with much the same material. The later columns reflect the work each model was given. Sol 6.2, for example, handled a few long and demanding sessions, which helps to explain its high figure.

Haiku 5.5 is absent from the table because Claude Code used it almost entirely for delegated work. It ran 139 subagents, which opened with about 39,000 tokens and wrote around 7,000 per response, compared with 1,100 for Sonnet 5.5 in the main conversation. A subagent works in a context of its own, so the reading it does stays out of the main session. It also has a startup cost of its own, which makes delegation more worthwhile for substantial tasks.

Price is where the models separate. Providers publish it per million tokens, so you can work out your own case by multiplying the tokens by the price and dividing by a million. As an example, this is what 5,000 tokens of rules would cost at the list prices of December 2026:

| Model | Reading them once | Reusing them in 100 responses |
|---|---:|---:|
| Luna 6, Haiku 5.5 | $0.0005 | $0.005 |
| Terra 6.1 | $0.005 | $0.025 |
| Sol 6.1, Sol 6.2, Sonnet 5.5 | $0.01 | $0.05 |
| Opus 5.5 | $0.02 | $0.10 |

*Standard API prices from [OpenAI](https://developers.openai.com/api/docs/pricing) and [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing), consulted on 25 December 2026. Reuse assumes that every later reading comes from the cache. Saving text to the cache can cost extra, and some models charge more for long contexts. Subscriptions measure usage in their own way.*

Prices and model names will change. The pattern is likely to be more useful: text reused from the cache costs a small fraction of new text, and the gap between the cheapest and the most expensive model is far wider than any difference in how much they read. Even with Opus, the rules would cost about twelve cents over a hundred responses. The larger saving comes from matching the model to the task and keeping the conversation short.

## How to keep the cost down

- **Start a new session when you change subject.** The projects keep their state in the repository, so the agent can recover what it needs without carrying the previous conversation.
- **Keep the core rules short.** They travel with every response. Procedures used only occasionally belong in modules that the agent opens when needed.
- **Let the agent read in steps.** A short project summary often settles the question. Whole documents and broad searches can add more tokens than all the rules together.
- **Keep project summaries up to date.** An accurate summary saves the agent from reconstructing the situation from several files.
- **Check your agent's own overhead.** Connected tools and extensions also take up space from the first message.

## What these figures cover

The startup test is a direct comparison with and without the rules. The session figures describe how one person's Logbook was used on a single computer, from September to December 2026 in Codex and from late November to December in Claude Code. They count each model response once and leave out automatic reviews. They show how context grew during that work, whose causes include the tasks, the files consulted and the agents themselves. The models handled different tasks at different reasoning levels, so the figures by model describe how each was used and leave their quality and efficiency untested.

We have yet to compare complete tasks with and without Logbook. That test would show how much of the startup cost is recovered by avoiding repeated explanations.

If you are considering a model on your own computer, where the window is much tighter, see [Can Logbook run on a local model?](logbook-local-models.md)
