# 0001: Error Handling

- **Status:** Accepted
- **Date:** 2026-12-01
- **Related:** [Error handling README](../../../src/sound_bakery/core/error/README.md), [`result.h`](../../../src/sound_bakery/core/error/result.h), [`error.h`](../../../src/sound_bakery/core/error/error.h)

## Context

Sound Bakery must slot into existing engines and codebases. Reliability and trust are paramount. The harder error handling is to write, the less likely people will be to add them. Without good error handling, the codebase degrades over time and is hard to verify its reliability.

Both Sound Chef and Sound Bakery expose a C API for easy integration. Status codes are returned from most of these functions. However, they do not carry debug information like the source code location or a description of the error. A user can easily ignore the status code.

Because the library must run on consoles, the code must be able to compile without exceptions. Therefore, exceptions cannot be used for error handling. Any exceptions from third-party libraries must be caught and converted to an `sbk::error`.

Errors are reported to programmers and not sound designers.

## Decision drivers

- No exceptions
- Nothing allocated on the success path
- Stable C API
- Easy to write
- Errors should log at their origin (pinpoint the exact failure) and the API boundary (what the user tried to do), not at every level of the stack

## Considered options

- Handwritten "if error, return" or "if success, code"
- Exceptions
- Expected with macros
- Errors that carry a message

## Decision

Use the "expected" object type that carries a value or an error. Errors are logged at the moment they happen. Macros simplify the "if error, return".

The new `sbk::result` and `sbk::error` work in C++ and the Sound Bakery module and not Sound Chef where C-style status codes are still used.

The `sbk::error` object holds a source location and status with no message. This keeps the object cheap when errors are propagated up the stack and does not bloat functions called from C. While there is an allocation on failure, the goal was to retain a stable C API and improve error handling - not expose string messages for every function. This is "more information when it goes wrong" and not "more information at all times". The message is logged once and does not log the whole stack, keeping logs clean and easy to read - API-level information like "event failed to post" is logged separately (like `sbk::command_queue::log_failed_command`).

C-style status codes can be created with `sbk::to_status` to support the C API.

Handwritten error handling was rejected as it is too easy to ignore. When writing error handling by hand, it can be easy to validate the inputs you are using now, and leave other inputs unvalidated. Easy-to-use macros make the workflow "check every input before writing the code" and give peace of mind that everything is validated.

## Consequences

- Good, error handling is easy to read and write
- Good, the success path is quick and does not allocate
- Good, the source location is logged with the message and failures can be narrowed down

- Bad, failures allocate logging strings
- Bad, callers do not receive the message object. It is only logged
- Bad, returns are hidden within the macros and the macros are harder to debug
- Bad, the build does not compile without exceptions yet. Try/catch blocks remain in `object_owner` and `serializer`
- Bad, repeating failures are logged every time