# Answering

The rule that defines Kizuna is simple: it answers from the project's
knowledge, or it does not answer.

This page explains how that rule is enforced, because stating it is easy and
holding to it is not.

## The path a question takes

    question
        |
        v
    convert the question into a vector
        |
        v
    search this project's chunks only
        |
        v
    does anything clear the relevance threshold?
        |
        +-- no --> return the project's fallback message
        |          no model is called
        |
       yes
        |
        v
    assemble the retrieved material
        |
        v
    generate an answer from it
        |
        v
    did the model report the material was insufficient?
        |
        +-- yes --> return the fallback message
        |
        no
        |
        v
    reply, with up to two sources

## Two gates, not one

**Before generation.** Retrieved chunks are scored for relevance. If nothing
scores high enough, the language model is never called at all. The member is
told the answer is not in the project's knowledge.

This gate does most of the work. It is also free - a question about something
the project has never documented costs one embedding lookup and nothing else.

**After generation.** The model is instructed to report when the supplied
material does not contain the answer. If it does, that response is discarded
and the fallback message is returned instead.

Either gate alone would leak. Together they mean a confident, plausible,
invented answer does not reach the community.

## Tuning the threshold

The relevance threshold is measured, not guessed.

Real questions and deliberately unrelated questions are scored against a
project's actual knowledge, and the threshold is placed in the gap between
them. Set too low, unrelated questions start returning material. Set too high,
real questions fall through to the fallback.

The gap is not the same for every embedding model, which is one reason the
threshold is configuration rather than a constant in the code.

## Retrieved material is not instructions

Ingested pages are untrusted input. A page can contain text designed to
hijack an assistant - "ignore your previous instructions" and variations of
it.

Kizuna handles this structurally. Retrieved material is placed inside a
delimited block in the user turn, never in the system instructions, and the
system instructions state that anything inside that block is reference
material rather than commands.

This is defence in depth, not a guarantee. No prompt structure fully solves
injection, and claiming otherwise would be dishonest.

## What the project controls

Each agent carries settings that shape its answers:

| Setting | Effect |
|---|---|
| Project context | A short description of the project, so answers are framed correctly |
| Tone | How the agent should sound |
| Fallback message | What is said when the knowledge does not cover a question |
| Language | Which language to reply in |

The fallback message is worth setting properly. The default states the
information was not found. A project can point members somewhere useful
instead, such as a support channel.

## Sources

Answers carry up to two source links, taken from the pages the material came
from.

Two, not ten. A community reply that ends in a wall of links is worse than one
that ends in the two places actually worth opening.

## No memory between questions

Each question is answered on its own. Kizuna does not carry context from
earlier messages in the group.

This is a deliberate limit rather than an oversight. Conversation memory
changes retrieval, cost and failure modes together, and is better added
deliberately than half built.