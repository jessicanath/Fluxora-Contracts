# Factory Policy Philosophy

The Fluxora factory contract (`contracts/factory/src/lib.rs`) serves as a treasury-policy layer on top of the main stream contract. It provides administrative controls for operators deploying payment streams.

## Factory vs. Direct-Contract Usage
- **Direct-Contract**: Users interact directly with `contracts/stream/src/lib.rs`. There are no caps or allowlists enforced at the contract level other than standard validations.
- **Factory**: Used by protocol treasuries or integrators to enforce limits on stream creation. Streams created via the factory must pass policy checks (cap, duration, allowlist).

## Configuration Parameters

### `set_cap(max_deposit)`
Defines the maximum `deposit_amount` allowed for any single stream created through the factory. If a stream exceeds this cap, creation reverts.

### `set_min_duration(duration)`
Ensures that streams created via the factory run for at least `duration` seconds. This prevents creating overly short streams to bypass treasury rules.

### `set_allowlist(address, bool)`
When enabled, only allowlisted addresses can act as senders or recipients. If disabled, anyone can create streams as long as other policies are met.

## Error Codes
- `PolicyExceededCap`: The `deposit_amount` exceeds the factory's `max_deposit`.
- `PolicyDurationTooShort`: The stream duration is less than `min_duration`.
- `PolicyNotAllowlisted`: The sender or recipient is not on the factory allowlist.

## Multi-Factory Deployment Patterns
Operators can deploy multiple factories pointing to the same core stream contract. For example:
- **Employee Treasury Factory**: Strict allowlist, high caps, minimum duration of 1 year.
- **Grants Factory**: Relaxed allowlist, lower caps, minimum duration of 3 months.

## Example: Soroban CLI
```bash
# Set factory max deposit cap to 10,000 USDC
soroban contract invoke --id $FACTORY_ID --source admin -- set_cap --max_deposit 100000000000

# Set minimum duration to 30 days
soroban contract invoke --id $FACTORY_ID --source admin -- set_min_duration --duration 2592000
```
