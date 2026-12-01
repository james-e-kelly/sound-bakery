# Design Documents

Technical design documents (TDDs): one per feature, written before implementation.

A TDD is a working plan. It is expected to go stale once the feature ships; the
lasting "why" behind significant choices belongs in an ADR under
[`../decisions/`](../decisions/README.md), written with the code.

These documents are not published to the Doxygen site.

## Conventions

- Name files `NNNN-short-title.md`, numbered in creation order.
- Start from [`TEMPLATE.md`](TEMPLATE.md).
- Keep the **Status** line current: `Draft`, `Accepted`, `Implemented`, `Abandoned`
  or `Superseded by NNNN`.
- When a TDD settles a decision worth keeping, record it as an ADR and link it from
  the TDD.

## Index

| #   | Title | Status |
| --- | ----- | ------ |
