# How it works

Kizuna turns a project's own material into an answering layer inside its
Telegram community. Four steps, and each one is a single command in Telegram.

## 1. Create

A group admin runs one command inside their project's Telegram group:

    /setup Aurora Protocol

This creates the project and its Kizuna agent, and links them to that group.
No website, no dashboard, no bot token to configure.

Only group admins can run setup commands. Everyone else can ask questions.

## 2. Connect

The admin points Kizuna at the project's trusted sources:

    /addsource https://docs.aurora.xyz

Three source types are supported:

| Type | What happens |
|---|---|
| Single page | One URL is read |
| Website | The site's sitemap is followed, or links are crawled from the root |
| GitBook | The published space is read through its sitemap |

Sources can be added one at a time. Each one is queued and processed in the
background, so the group is never blocked while a large documentation site is
being read.

## 3. Deploy

There is no separate deploy step. The agent is live in the group from the
moment setup completes, and starts answering as soon as the first source has
finished processing.

Progress is visible at any time:

    /status

    ready - https://docs.aurora.xyz
       47 pages, 312 chunks

## 4. Answer

Anyone in the group can ask. Kizuna replies to three things:

- a direct mention: `@KizunaBot what is the roadmap?`
- a reply to one of its own messages
- the `/ask` command

Everything else in the group is ignored. A community assistant that responds
to every message becomes noise, so Kizuna stays quiet unless it is addressed.

## What happens behind a question

    question
       |
       v
    find the relevant material in that project's knowledge
       |
       v
    is anything relevant enough?
       |
       +-- no  --> say so, and stop
       |
       +-- yes --> generate an answer from that material
                      |
                      v
                   reply in the group, with sources

The check before generation matters. If nothing in the project's knowledge is
close enough to the question, no answer is generated at all. The member is
told the information is not available rather than being given something
plausible and wrong.