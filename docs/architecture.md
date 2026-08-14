# Architecture

Kizuna is built to be small. One repository, one build, two processes, one
database. Nothing else runs.

## Two processes, one codebase

    +-----------------------------+     +---------------------------+
    |         API service         |     |      Worker service       |
    |                             |     |                           |
    |  Telegram webhook           |     |  claims ingestion jobs    |
    |  command handling           |     |  crawls and extracts      |
    |  answering                  |     |  chunks and embeds        |
    |  REST endpoints             |     |                           |
    +-----------------------------+     +---------------------------+
                    |                               |
                    +---------------+---------------+
                                    |
                                    v
                    +-------------------------------+
                    |     Postgres with pgvector    |
                    |  projects, knowledge, chunks  |
                    |  conversations, job queue     |
                    +-------------------------------+

The split is by duration, not by domain. The API handles work measured in
seconds. The worker handles work measured in minutes. Crawling a two hundred
page documentation site cannot be allowed to block an incoming question.

Both run from the same source, with different entry points. There is no
service-to-service API, no shared library to publish, no duplicated
utilities.

## The queue is the database

Ingestion jobs live in a Postgres table. The worker claims one at a time using
row-level locking, so two workers can never pick up the same job.

No Redis. No message broker. At Kizuna's volume, a table is not a compromise -
it is the correct tool, and it is one less system that can fail at three in
the morning.

## Data model

    projects
      |
      +-- agents                 one agent per project
      |     |
      |     +-- telegram_chats   which group this agent serves
      |
      +-- knowledge_sources      what has been connected
      |     |
      |     +-- ingestion_jobs   the work queue
      |     +-- documents        one row per page read
      |           |
      |           +-- chunks     retrievable pieces, with embeddings
      |
      +-- conversations          who is asking, as a salted hash
            |
            +-- messages         questions and answers

Every knowledge row carries its project identifier directly, rather than being
reached through joins. Isolation then becomes a single condition on every
query, and removing a project is a single indexed sweep.

## One agent per project

The database enforces one agent per project through a uniqueness constraint.
Supporting several agents later means dropping that constraint - nothing else
in the model changes.

Knowledge belongs to the project rather than the agent, so a project running
more than one community would share one knowledge base instead of ingesting
the same pages twice.

## Answering runs where the question arrives

Telegram retries a webhook it considers slow, so Kizuna acknowledges the
request immediately and produces the answer in the background.

Answering therefore happens in the API process, not the worker. Routing it
through the queue would add polling delay to every reply, and a reply that
takes eight seconds instead of three is a worse experience than the failure it
would prevent.

## Deliberate limits

**No conversation memory.** Each question is answered independently. Follow-up
handling is a real feature with real cost, better added deliberately than half
built.

**No vector index yet.** Below roughly fifty thousand chunks, exact search is
both faster and more accurate than an approximate index with a project filter
applied. An index is a measurement away, not an assumption.

**Manual re-ingestion.** Sources are refreshed on request. The schema already
carries a scheduling column, so adding a periodic refresh later requires no
migration.