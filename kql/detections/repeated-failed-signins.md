# Repeated Failed Sign-ins

## Purpose

Identify accounts generating repeated failed authentication attempts in Microsoft Entra sign-in logs.

## Data Source

- Microsoft Entra ID
- `SigninLogs`

## Detection Logic

The query filters failed sign-in events, groups them by user account, counts the failures, records the first and last event times, and lists associated source IP addresses.

## Threshold

The initial threshold is five or more failed sign-ins.

This value should be tuned based on normal activity in the environment.

## Possible Causes

- Incorrect password entered by a legitimate user
- Cached credentials
- Old credentials stored on a mobile device
- Misconfigured application
- Password spraying
- Brute-force authentication attempt

## Investigation Steps

1. Review the affected account.
2. Examine the source IP addresses.
3. Look for successful sign-ins around the same period.
4. Check whether the user recently changed their password.
5. Review device, location, and application details.
6. Determine whether multiple accounts were targeted.
7. Escalate if the activity appears unauthorized.

## False Positives

- Normal password mistakes
- Cached or outdated credentials
- Authentication issues after a password reset
- Automated services using old credentials

## MITRE ATT&CK

- T1110 — Brute Force
- T1110.003 — Password Spraying

## Recommended Response

- Validate the activity with the user
- Review related account events
- Reset credentials if compromise is suspected
- Revoke active sessions when appropriate
- Verify MFA status
- Block suspicious sources where justified
