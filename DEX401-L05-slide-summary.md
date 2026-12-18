# DEX401 L05 — Handling errors: slide deck summary

Source: `slides/DEX401-EN-L05.pptx` (61 slides, with speaker notes). This is a condensed study summary, not a copy of the deck. Slide numbers are given so you can jump to the original.

Hands-on steps are in [module5/](module5/README.md) (Exercise Guide, Module 5).

## Deck at a glance

| Slides | Section | Walkthrough |
|---|---|---|
| 1–3 | Module intro and goals | – |
| 4–11 | Default handling of messaging errors | 5-1 Explore default error handling |
| 12–21 | Creating error handlers, Continue vs Propagate, scenarios 1–6 | – |
| 22–24 | Application-level (global) default handler | 5-2 Handle errors at the application level |
| 25–29 | Handling specific error types | 5-3 Handle specific types of errors |
| 30–38 | Flow-level handlers, which scope wins, scenarios 1–5 | 5-4 Handle errors at the flow level |
| 39–45 | Processor level (Try scope), scenarios 1–3 | 5-5 Handle errors at the processor level |
| 46–49 | Mapping to custom error types | 5-6 Map an error to a custom error type |
| 50–53 | APIkit error handling | 5-7 Review and integrate with APIkit error handlers |
| 54–57 | System errors and reconnection strategies | 5-8 Set a reconnection strategy |
| 58–61 | Summary | – |

## Learning goals (slide 3)

1. Handle messaging errors at the application, flow and processor level.
2. Handle different error types, including custom ones.
3. Choose between handling the error and continuing, or propagating it to the parent flow.
4. Set success and error response settings on an HTTP Listener.
5. Set reconnection strategies for system errors.

## 1. Default behavior (slides 4–11)

- **Messaging error:** thrown while a Mule event is moving through a flow. Normal execution stops, and the event goes to the first processor in an error handler.
- **Mule default error handler:** it is used whenever nothing else applies.
  - It is implicit and global.
  - It logs the error and stops the flow.
  - It rethrows the error, so it behaves like an On Error Propagate scope.
  - It cannot be configured, edited or deleted.
- **The `error` object** is added to the event. Two properties matter most:
  - `error.description` is a string.
  - `error.errorType` is an object with a **namespace** and an **identifier**, for example `HTTP:UNAUTHORIZED` or `VALIDATION:INVALID_BOOLEAN`.
- **Error types form a hierarchy** (slides 8–9):
  - Each type has a parent. `HTTP:UNAUTHORIZED` goes to `MULE:CLIENT_SECURITY`, then `MULE:SECURITY`.
  - `ANY` is the most general parent. `UNKNOWN` sits under it for failures with no clear cause.
  - **General** errors can be handled. **Critical** errors cannot.
  - Every connector adds its own types, plus `CONNECTIVITY` and `RETRY_EXHAUSTED`.
- **HTTP Listener defaults:** a success response returns the payload with status 200. An error response returns `error.description` with status 500. Both can be overridden.

## 2. Creating handlers (slides 12–21)

- Handlers can be attached at three levels:
  - **Application:** outside any flow.
  - **Flow**.
  - **Processor(s):** inside a Try scope.
- Each error handler holds one or more **scopes**:

| | On Error Propagate | On Error Continue |
|---|---|---|
| Processors in the scope | all run | all run |
| Rest of the failed flow | not run | not run |
| What the caller sees | the **error is rethrown** upward | event passed up **as if it succeeded** (no error object) |
| HTTP Listener | error response | success response |

### Scenarios 1–6 (slides 16–21)

| # | Setup | Result |
|---|---|---|
| 1 | Source flow, no handler | default handler logs and rethrows, so the client gets an error response |
| 2 | Source flow with Propagate | scope runs, error rethrown, error response |
| 3 | Source flow with Continue | scope runs, error cleared, success response |
| 4 | Child flow (via Flow Reference) Propagate, then source flow Propagate | both scopes run in turn, error response |
| 5 | Child Propagate, then source Continue | child scope runs, error rethrown, source scope clears it, success response |
| 6 | Child Continue | the source flow carries on with its remaining processors. The response depends on what happens next and on the source flow's scope |

## 3. Application-level default handler (slides 22–24)

- Build an **Error Handler** element outside any flow, typically in the global config file.
- Add one or more scopes to it.
- Then add a **configuration element** that names it as the application's default error handler.
- It runs only when a flow or processor has **no** error handling of its own.

## 4. Choosing which scope handles the error (slides 25–29)

- A handler can hold any mix of Continue and Propagate scopes. With more than one scope, each needs a condition.
- **The first scope whose condition is true handles the error.**
- Two ways to set a condition:
  - **Type:** one or more error types. The default is `ANY`, which should only be used on the **last** scope.
  - **When:** a Boolean DataWeave expression. Examples from the deck:
    - `error.errorType.namespace == 'HTTP'`
    - `error.errorType.identifier == 'UNAUTHORIZED'`
    - `error.cause.message contains '...'`
    - `error.cause.class contains '...'`

## 5. Flow level (slides 30–38)

- All flows have an error handling section. **Subflows do not.** An error in a subflow is thrown by the calling Flow Reference and handled by the calling flow.
- **Resolution order (slide 32):**
  - The flow has a handler, and a scope matches. That scope handles the error.
  - The flow has a handler, but no scope matches. The **Mule default handler** takes it. This is **not** the application default handler.
  - The flow has no handler. The first matching scope in the application default handler takes it. Failing that, the Mule default handler does.
- Scenarios 1–5 on slides 33–37 repeat this with application-level handlers. Slide 37 makes the key point: when a local handler exists but nothing in it matches, the application-level handler is **not** consulted.

## 6. Processor level: Try scope (slides 39–45)

- Wrap the risky processors in a **Try scope**. It has its own error handling section.
- It can optionally run its contents as a **transaction**.
- Behavior (slides 41–44):
  - **Propagate in the Try:** the rest of the Try is skipped, a transaction is **rolled back**, and the error is rethrown to the parent flow.
  - **Continue in the Try:** the rest of the Try is skipped, a transaction is **committed**, and the parent flow carries on.
- Walkthrough 5-5 uses this to wrap each Flow Reference in a Scatter-Gather. A Continue scope replaces a failed branch with an empty array, so only the successful results come back.

## 7. Custom error types (slides 46–49)

- **Problem:** two HTTP Request operations on different services both throw `HTTP:CONNECTIVITY`, so the log can't say which one failed.
- **Fix:** use each operation's *Error Mapping* tab to map its error types to a custom type. Then handle the custom type in a scope.
- **Naming rules:**
  - Use your own namespace tied to the application or context, for example `CUSTOMER` or `ORDER`.
  - Don't reuse existing module namespaces.
  - Use only capital letters and underscores.

## 8. APIkit (slides 50–53)

- A generated interface's main router flow has six **On Error Propagate** scopes. They set `httpStatus` and the payload:

| APIkit error | Status |
|---|---|
| `BAD_REQUEST` | 400 |
| `NOT_FOUND` | 404 |
| `METHOD_NOT_ALLOWED` | 405 |
| `NOT_ACCEPTABLE` | 406 |
| `UNSUPPORTED_MEDIA_TYPE` | 415 |
| `NOT_IMPLEMENTED` | 501 |

- The Listener's response settings return the payload as the body and `httpStatus` as the status code.
- **Integration rule:**
  - **Continue** in the implementation: the event is **not** passed back to the router flow.
  - **Propagate** in the implementation: the error, payload and variables go back to the main router flow.

## 9. System errors (slides 54–57)

| | Messaging errors | System errors |
|---|---|---|
| When | inside a flow, with a Mule event | no event: application start-up, or a failed connection to an external system |
| Handling | your error scopes | a non-configurable system strategy: logs the error and, for connection failures, runs the **reconnection strategy** |

- Set a reconnection strategy on the connector's global element or on a specific operation.

## Study checklist

- [ ] Name the two error properties, and how an error type is built.
- [ ] Explain Propagate vs. Continue in terms of what the HTTP Listener returns.
- [ ] Say who handles an error when a flow handler exists but doesn't match.
- [ ] Say where `ANY` may go in a multi-scope handler.
- [ ] Say why subflows can't have handlers.
- [ ] Say what a Try scope does to a transaction under Propagate and under Continue.
- [ ] Give the rules for custom namespaces and identifiers.
- [ ] Say which APIkit errors map to which status codes.
- [ ] Say how messaging errors differ from system errors, and which one a reconnection strategy covers.

## Notes on the deck itself

- Slide 35's speaker notes say the Continue scenario "returns an error response". The slide diagram says success, so that note looks like a typo.
- Slide 51 spells `UNSUPPORTED_MEDIA_TYPE` as "TPYE" on the slide.
- The speaker notes on slide 7 say `error.type`. The slide itself says `error.errorType`.

## Link to the lecture transcript

`MuleErrorHandling-markup.txt` tells the same story from the instructor's side. It covers the same default-handler behavior, the "local handler without a match skips the global handler" trap (slides 32 and 37), the `any`-last remedy, and the Continue / Propagate walkthrough with the American Airlines flow.
