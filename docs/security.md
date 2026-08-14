# Security

Projects hand Kizuna their information and connect it to their community.
This page describes what protects that.

## Project isolation

One Kizuna bot serves many communities, so isolation is the property that
matters most.

Every knowledge query is scoped to a single project inside the database
function that performs it. The project filter is not an argument a caller can
forget - it is part of the query itself. There is no code path that searches
across projects.

Requests for a project that does not belong to the caller return a not-found
response rather than a forbidden one. Distinguishing the two would confirm
that another project exists, which is information nobody outside it should
have.

## Untrusted URLs

Kizuna fetches addresses that users supply, which is a well-known way to reach
things that should not be reachable.

Before any request is made, a hostname is resolved and checked. Private
ranges, loopback addresses and link-local addresses - including the address
cloud providers use for instance metadata - are rejected. The check runs again
after every redirect, because a public URL can redirect somewhere private.

Requests carry timeouts and size limits, and only http and https are allowed.

## Untrusted content

Text pulled from a documentation page is untrusted input, not instructions.

Retrieved material is delimited inside the user turn rather than placed in the
system instructions, and the system instructions state that its contents are
reference material only. This is covered in more detail in
[Answering](answering.md).

## Credentials

Telegram bot tokens are encrypted at rest with authenticated encryption, using
a key held outside the database. A database dump on its own does not yield a
working credential.

Tokens are never returned by any endpoint, in any form, and never appear in
logs. Nor do authorisation headers, service keys or webhook secrets.

## Webhook authenticity

The Telegram webhook is a public endpoint, so it is authenticated by a shared
secret that Telegram sends with every request. The comparison is constant
time, which prevents the secret from being recovered by measuring how long a
rejection takes.

Duplicate deliveries are detected and dropped, so a retry never produces a
second answer.

## Command permissions

Setup commands are restricted to group administrators, verified with Telegram
at the time the command is used rather than assumed from earlier state.

Asking questions is open to everyone in the group. Changing what the agent
knows is not.

## Data at rest

Row level security is enabled on every table with no permissive policies. The
backend uses a service credential that bypasses it. A leaked public key
therefore exposes nothing at all, rather than exposing whatever the policies
happened to allow.

The frontend never talks to the database directly.

## Community privacy

Telegram user identifiers are stored as a salted hash rather than as
themselves. Usage figures such as active users still work, because the same
person produces the same hash, but the stored value cannot be turned back into
a Telegram account.

Deleting a project removes its knowledge, its conversations and its
configuration together.

## What is not claimed

Kizuna is in active development. Nothing on this page describes a feature that
is planned rather than built.

Prompt injection defences are structural mitigation, not a solved problem.
Rate limits, audit history and formal security review are areas of ongoing
work, and are not described here as though they were finished.