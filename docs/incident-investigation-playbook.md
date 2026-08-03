# Microsoft Sentinel Incident Investigation Playbook

## 1. Review the Alert

Record:

- Alert name
- Severity
- Time generated
- Detection source
- Affected user
- Affected host
- Source IP address
- Related entities

## 2. Validate the Activity

Classify the activity as:

- Expected
- Suspicious
- Malicious
- Unknown

## 3. Review Supporting Evidence

Check:

- Related sign-in activity
- Device activity
- Process execution
- Authentication patterns
- Recent account changes
- Other alerts involving the same entity

## 4. Identify False Positives

Consider:

- Approved administrative activity
- User password mistakes
- Scheduled scripts
- Known security testing
- Application or service-account behavior

## 5. Assess Risk

Evaluate:

- Account privilege
- Asset importance
- External exposure
- Number of affected systems
- Signs of persistence
- Signs of lateral movement

## 6. Recommend Response

Possible actions:

- Continue monitoring
- Contact the user
- Reset credentials
- Revoke active sessions
- Disable the account
- Isolate the device
- Block the source
- Escalate to incident response

## 7. Document Closure

Record:

- Final classification
- Supporting evidence
- Actions taken
- Lessons learned
- Detection-tuning recommendations
