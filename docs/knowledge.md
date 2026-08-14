# Knowledge

Everything Kizuna says comes from what a project connects. This page covers
how that material gets from a URL into something answerable.

## The pipeline

    source added
        |
        v
    discover which pages to read
        |
        v
    fetch each page
        |
        v
    extract readable text
        |
        v
    has this page changed?  --- no ---> skip
        |
       yes
        |
        v
    split into chunks
        |
        v
    generate embeddings
        |
        v
    store, scoped to the project

Adding a source queues a job and returns immediately. The worker picks it up
within seconds and reports progress back to the group.

## Discovery

| Source type | How pages are found |
|---|---|
| Single page | Only that URL |
| Website | The sitemap if one exists, otherwise links are followed from the root |
| GitBook | The published space's sitemap |

Crawls stay on the same origin and are capped at two hundred pages and three
levels deep. A knowledge source is meant to be a project's documentation, not
the entire internet reachable from it.

## Extraction

Navigation, footers, sidebars and scripts are removed before anything is
stored. What remains is the page's actual content and its title.

The title and URL are kept alongside the text, which is what lets an answer
point back at where it came from.

## Change detection

Every page's extracted text is hashed. On a later run, a page whose hash has
not changed is skipped entirely - no embedding call, no cost, no write.

For a documentation site where two pages changed out of fifty, a refresh
processes two pages. This is what makes keeping knowledge current practical
rather than expensive.

## Chunking

Long pages are split into pieces of roughly eight hundred tokens, with about a
hundred tokens of overlap between neighbours.

Splits happen at paragraph boundaries where possible, and only fall back to
sentence boundaries when a single paragraph is too large. A paragraph carries
a complete thought; cutting through the middle of one produces a chunk that
answers nothing well.

The overlap exists because an answer sometimes sits across a boundary. Without
it, both neighbouring chunks would hold half the answer and neither would be
retrievable.

## Embeddings

Each chunk is converted into a 1536-dimension vector and stored alongside its
text in Postgres, using the pgvector extension.

Embeddings are generated in sequence rather than in parallel bursts, which
keeps ingestion well inside provider rate limits even when several projects
are processing at once.

## Partial results are real results

A run where forty-eight pages succeeded and two failed is not a failure. It is
recorded as partial, the forty-eight pages are usable immediately, and the two
failures are reported with their reasons.

Sources report their state honestly:

| State | Meaning |
|---|---|
| pending | Queued, not started |
| ingesting | Currently being read |
| ready | Completed with no failures |
| partial | Some pages failed, the rest are usable |
| failed | Nothing could be read |

## Removing a source

Deleting a source removes its documents and chunks in the same operation. The
material stops being retrievable immediately, not at the next refresh.