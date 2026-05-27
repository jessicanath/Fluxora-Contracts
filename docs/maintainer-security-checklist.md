# Maintainer Security Checklist

This checklist is for protocol maintainers handling emergency scenarios.

## Incident Response
1. Identify the scope of the incident.
2. Determine the appropriate pause level.
3. Apply the pause. See [Pause-State Semantics](./pause-semantics.md) for details on `GlobalEmergencyPaused` vs `CreationPaused`.
4. Investigate and patch the vulnerability.
5. Deploy a fix and/or lift the pause.
