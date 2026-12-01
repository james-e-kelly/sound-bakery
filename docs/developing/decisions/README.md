# Architecture Decisions {#Decisions}

Architecture Decision Records (ADRs): short, permanent records of significant
decisions and the reasoning behind them. Accepted ADRs bind new code; a change
that departs from one needs a new ADR that supersedes it.

## When an ADR is required

Write one when a decision is either:

- **hard to reverse**, or
- **establishes a pattern** that later code should follow.

A commit message, PR description or TDD does not stand in for it.

ADRs are retrospective: write them alongside or after the code that makes the
decision concrete. Debate before implementation belongs in a TDD under
[`../design/`](../design/README.md).

## Conventions

- Name files `NNNN-short-title.md`, numbered in creation order. Never reuse a
  number.
- Start from `TEMPLATE.md`.
- An ADR starts as `Accepted`. After that, only **Status** and **Date** change.
- To change a decision, write a new ADR that links back to the old one, and set
  the old one's status to `Superseded by NNNN`.

## Index

| #   | Title | Status |
| --- | ----- | ------ |
