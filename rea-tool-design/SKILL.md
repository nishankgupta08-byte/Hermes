---
name: rea-tool-design
description: Design and implement REA tools for real user outcomes.
---

# REA tool design

Design tools that let an agent answer real questions about an artifact under
investigation, without making the tool the answer. Follow the checkout's
`AGENTS.md` and the [tool design guide](../../../docs/development/tool-design.md).

## Start from a user outcome

Describe the analyst's question and the facts and relationships needed to
answer it. Choose a representative real artifact as the acceptance case. A
tool exists to answer a question an analyst has; a query that cannot be
expressed does not become a capability just because it is representable.

## Choose the smallest honest boundary

Prefer existing facts and providers over inventing a mechanism. A read that
only duplicates what an existing tool already answers, or a fact reconstructed
by the caller instead of produced by the provider, is a candidate to merge
rather than a new tool. Do not add a setting that only selects an existing
behavior.

## State facts, not interpretations

Every fact the tool returns must be owned by the producer and verifiable
against the artifact. A value computed by a consumer, or a fact reconstructed
from partial data, is not a producer fact. Report the limitation as an
interpretation or unavailable, never as the fact itself.

## Keep responses bounded and complete

A response carries facts about a requested scope. Use a list or a bounded
collection with a continuation; do not return an unbounded stream. A
continuation is part of the response: an omitted record is a missing answer,
not an optimization. Do not silently drop facts a consumer needs.

## Make the failure explicit

A refusal or an unavailable result is a response, not an exception. When a
fact cannot be produced, the response names the reason and the affected scope.
An empty result proves absence only within the actually examined scope.

## Keep the contract honest

The advertised schema is what clients receive. A tool whose advertised schema
differs from its implementation is broken before it runs. Document the
contract with the same detail as the implementation.

## Respect the host

The tool must be safe for the host that runs it: bounded memory and time,
explicit cancellation, and no hidden side effects. Use the host's limits,
not an unbounded one you invent. A guard-stopped task is incomplete.

Report the question, the boundary chosen, the facts produced, the acceptance
case, and the remaining limits.