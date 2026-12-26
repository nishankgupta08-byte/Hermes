# Kuna case study

This document pins observations from Kuna whole-program export to illustrate
tradeoffs when selecting a reuse strategy or interpreting a benchmark.

## Background

Kuna exports a whole-program C/ASM export from Ghidra. Its cached `.c`/`.asm`
files are the unit of reuse. A cold first answer can come from a single-function
run; assembly waits for the full export. Reference caches expire on close;
a fresh CLI process repeats the native reference walk.

## Tradeoffs observed

- **Single-function vs full export**: A targeted query can return in seconds
  from a cached single-function `.c` file. A full export takes minutes but
  enables callers/callees and cross-reference queries.
- **Cache lifetime**: Reference caches are process-bound. A new MCP connection
  or CLI process repeats the export. For long investigations, keep the session
  open.
- **Typed references and CFG**: Unsupported. Raw-memory tools and annotations
  remain unsupported. This limits certain optimization strategies.
- **Indirect targets**: Remain unknown and can make relationship coverage partial.
  This is a known limitation of the cached export approach.

## Implications for optimization

When designing reuse strategies:

1. Prefer single-function cached results for targeted queries.
2. Keep MCP sessions alive for multi-query investigations.
3. Accept partial coverage for indirect targets; document the limitation.
4. Do not assume typed references or CFG availability.

These observations are pinned to the Kuna provider at the time of writing.
They are not current-provider guarantees or universal speedups.