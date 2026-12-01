# NNNN: Title

- **Status:** Draft
- **Author:**
- **Created:** YYYY-MM-DD
- **Related:** ADRs, issues, other TDDs

## Summary

One paragraph: what is being built and why now.

## Goals

-

## Non-goals

-

## Background

Current behaviour and the code involved. Link the relevant files.

## Design

The approach. Cover the areas that apply:

- **Runtime / audio thread:** what runs on the audio thread; allocations, locks,
  blocking calls.
- **Object lifetime:** creation, destruction, and what happens when an object is
  destroyed mid-playback.
- **Threading:** which thread owns which data and how it crosses threads.
- **API:** changes to the C API and higher-level wrappers.
- **Editor:** what the sound designer sees and does.
- **Serialization:** project and soundbank format changes; compatibility.
- **Performance:** memory and CPU budget.

## Alternatives considered

What else was considered and why it was rejected.

## Test cases

Derived from the goals and design, written before implementation.

- [ ]

## Docs

Which docs this feature needs. Delete lines that do not apply.

- **ADR:** hard-to-reverse decisions or new patterns, written with the code.
- **Code-Standard:** new rules future code must follow.
- **Internals:** new or changed formats or structures (soundbank, project files).
- **API reference:** new or changed public API, documented in the headers.
- **Explanation:** concepts users need before they can use the feature.

## Open questions

-
