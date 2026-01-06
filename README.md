# Email Header & Authentication Analysis (SPF, DKIM, DMARC)

## Objective
Analyze email headers to validate sender authenticity and identify potential spoofing or misconfiguration risks.

## Scenario
Suspicious emails were reviewed to determine whether authentication controls (SPF, DKIM, DMARC) were correctly implemented and enforced.

## Analysis Performed
- Reviewed message headers to trace email delivery paths
- Validated SPF alignment
- Checked DKIM signature presence and results
- Evaluated DMARC policy enforcement

## Findings
- Identified authentication failures and misconfigurations that could allow spoofing
- Highlighted risks associated with weak DMARC policies

## Why This Matters
Email authentication failures are a common identity-based attack vector and are routinely investigated by SOC teams as part of phishing and incident triage workflows.
