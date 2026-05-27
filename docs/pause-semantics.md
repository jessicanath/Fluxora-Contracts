# Pause-State Semantics

The Fluxora protocol features multiple levels of pauses to handle emergency scenarios gracefully without unnecessarily disrupting unaffected parts of the system.

## Pause Levels

| Pause State | Scope | Blocked Operations | Allowed Operations | Notes |
|-------------|-------|--------------------|--------------------|-------|
| `GlobalEmergencyPaused` | Entire Contract | Stream creation, modification, and all withdrawals. | `cancel_stream`, admin functions, queries. | Used during severe protocol-wide incidents. Paused streams *continue to accrue* tokens in the background, but withdrawals are blocked. |
| `CreationPaused` | New Streams Only | Stream creation (`create_stream`). | Withdrawals, top-ups, cancellations, stream modifications. | Used when deprecating a contract version or restricting growth while allowing existing users to exit. |
| `StreamPaused` (Individual) | Single Stream | Withdrawals from that specific stream. | Top-ups, cancellation, other streams' operations. | Used by stream admins to pause a specific stream. The paused stream *continues to accrue* time elapsed and tokens, but the recipient cannot withdraw while paused. |

## Important Considerations
- **Accrual Continues**: Pausing a stream (whether globally or individually) **does not** pause the stream's time or token accrual. The tokens continue to vest according to the schedule. A pause only blocks the *withdrawal* of those tokens.
- **Cancellation**: `cancel_stream` is typically allowed even during a global pause to let users forcefully exit the contract and retrieve un-streamed funds, but they may not be able to withdraw accrued funds until the global pause is lifted.
