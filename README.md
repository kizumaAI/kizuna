<div align="center">

<img src="assets/banner.png" alt="Kizuna" width="100%" />

# Kizuna

**An AI community manager for project communities, working inside Telegram.**

[Website](http://kizunai.pro/) - [Documentation](https://kizumaki.gitbook.io/kizuna-docs) - [Try the bot](https://t.me/KizunaAi_Test_bot) - [X](https://x.com/Kizuna_AI)

</div>

---

## The problem

A project information is spread across its website, GitBook, documentation and FAQs. Community members do not always know where the right answer lives, so they ask the team instead.

The team ends up answering the same questions over and over, and no team can be available around the clock.

## What Kizuna does

Kizuna takes a project own trusted sources and turns them into an answering layer inside the project Telegram community.

Members ask in the group. Kizuna finds the relevant material from that project knowledge and answers from it.

**Kizuna only answers from what a project connects.** When the knowledge does not cover a question, it says so rather than guessing. That single rule is what separates a project assistant from a general chatbot.

## How it works

    PROJECT KNOWLEDGE  ->  KIZUNA  ->  TELEGRAM COMMUNITY

**1. Create** - a project sets up its Kizuna agent and describes itself.

**2. Connect** - the project connects its trusted sources: website, GitBook, documentation.

**3. Deploy** - the agent is linked to the project Telegram group.

**4. Answer** - members ask, and Kizuna answers from that project knowledge.

## System overview

                        Telegram community
                                |
                                v
                  +-----------------------------+
                  |         API service         |
                  |  webhook, commands, answers |
                  +-----------------------------+
                                |
                  +-------------+-------------+
                  |                           |
                  v                           v
        +-------------------+      +---------------------+
        |  Worker service   |      |   Postgres + vector |
        |  crawl, chunk,    |<---->|   knowledge, chunks |
        |  embed            |      |   conversations     |
        +-------------------+      +---------------------+
                                              ^
                                              |
                                        AI layer
                            embeddings + answer generation

Two processes share one codebase. The API handles anything measured in seconds - webhooks, commands, answers. The worker handles anything measured in minutes - crawling a documentation site, chunking it, generating embeddings.

The job queue lives in Postgres itself, so there is no separate queue service to run or fail.

## Multi-project by design

    PLATFORM
      PROJECT A  ->  AGENT  ->  KNOWLEDGE  ->  TELEGRAM COMMUNITY
      PROJECT B  ->  AGENT  ->  KNOWLEDGE  ->  TELEGRAM COMMUNITY
      PROJECT C  ->  AGENT  ->  KNOWLEDGE  ->  TELEGRAM COMMUNITY

One Kizuna bot serves many communities. Every query is scoped to a single project at the database layer, so one project knowledge can never surface in another project community.

## Documentation

| Page | What it covers |
|---|---|
| [How it works](docs/how-it-works.md) | The four steps, and what happens at each one |
| [Architecture](docs/architecture.md) | Services, data model, why it is shaped this way |
| [Knowledge](docs/knowledge.md) | Crawling, extraction, chunking, embedding |
| [Answering](docs/answering.md) | Retrieval, grounding, and the fallback rule |
| [Security](docs/security.md) | Project isolation, credentials, untrusted input |

For the full project documentation, see the [Kizuna docs](https://kizumaki.gitbook.io/kizuna-docs).

## Status

Kizuna is in active development and currently free to use.

---

<div align="center">

[kizunai.pro](http://kizunai.pro/) - [Docs](https://kizumaki.gitbook.io/kizuna-docs) - [Telegram](https://t.me/KizunaAi_Test_bot) - [X](https://x.com/Kizuna_AI)

</div>