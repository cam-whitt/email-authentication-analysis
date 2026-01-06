# Email Header & Authentication Analysis (SPF, DKIM, DMARC)

## Objective
Analyze email headers to validate sender authenticity and identify potential spoofing or email-based identity risks.

## Scenario
Suspicious emails were reviewed to determine whether authentication controls were properly configured and enforced.

## Analysis Performed
- Traced email delivery paths using header fields
- Validated SPF alignment
- Verified DKIM signatures and results
- Evaluated DMARC policy enforcement and outcomes

## Findings
- Identified authentication failures and misconfigurations
- Highlighted conditions that could allow spoofed or untrusted messages
- Differentiated legitimate misconfiguration from malicious spoofing attempts

## Tools Used
Email header analysis tools, DNS lookups

## Why This Matters
Email remains a primary identity attack vector. SOC teams regularly analyze headers to assess phishing risk and authentication failures tied to account compromise.

