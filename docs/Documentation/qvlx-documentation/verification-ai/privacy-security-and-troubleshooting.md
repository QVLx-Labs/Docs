---
title: Privacy, Security, and Troubleshooting
excerpt: >-
  Verification AI (VerAI) is a server-side cybersecurity analysis application. 
  Unlike entirely client-side tools, VerAI sends submitted information to its
  application server and may contact external intelligence providers.  This page
  explains the supported behavior, limitations, and troubleshooting
  considerations.
deprecated: false
hidden: false
icon: far fa-microchip-ai
metadata:
  robots: index
---
## How VerAI Processes Information

VerAI uses a Flask backend to receive submitted data and execute the selected analysis.

### Processing Overview

| Input      | Processing                                              |
| ---------- | ------------------------------------------------------- |
| Website    | Server-side network checks and external AI services     |
| File       | SHA-256 calculation and VirusTotal lookup or submission |
| Phone      | Phone number validation and geographic metadata         |
| Email      | DNS MX lookup and WHOIS domain age                      |
| IP Address | DNSBL, reverse DNS, geolocation, and GreyNoise requests |

Results are returned through a server-rendered results page.

## Data Shared with External Services

Depending on the analysis, data may be sent to:

| Service Category       | Information Potentially Shared                    |
| ---------------------- | ------------------------------------------------- |
| AI providers           | Submitted website identifier                      |
| VirusTotal             | File hash and potentially file contents           |
| Google Safe Browsing   | Submitted website URL                             |
| GreyNoise              | Submitted IP address                              |
| IP geolocation         | IP address                                        |
| DNS and WHOIS services | Queried domain or IP information                  |
| Target infrastructure  | Network requests associated with website analysis |

### File Privacy

The File Analysis feature may submit uploaded files to VirusTotal.

Do not upload confidential files unless external disclosure is permitted.

### URL Privacy

Avoid submitting URLs containing private tokens, credentials, or sensitive query parameters.

Website URLs may be transmitted to external AI and reputation services.

## Security Controls

The supplied Flask application configures selected security features.

### Secure Session Cookies

The configuration includes:

| Setting                 | Value |
| ----------------------- | ----- |
| SESSION_COOKIE_SECURE   | True  |
| SESSION_COOKIE_HTTPONLY | True  |
| SESSION_COOKIE_SAMESITE | Lax   |

These settings apply to Flask session cookies where used.

### Flask-Talisman

The application initializes Flask-Talisman.

Its configuration explicitly disables Talisman's Content Security Policy setting, so a CSP should not be assumed to be enforced through that configuration.

### Rate Limiting

The source includes Flask-Limiter and declares a limit of:

```text
10 requests per minute
```

The actual enforcement should be verified in the deployed application, including its proxy and client-IP configuration.

### Bot Filtering

The application includes a user-agent-based blocklist for selected web crawlers.

User-agent strings can be changed or spoofed, so this mechanism is not a reliable substitute for authentication or robust abuse prevention.

## Troubleshooting Website Analysis

### Website Cannot Be Resolved

Possible causes:

- Incorrect hostname
- DNS configuration problems
- Unavailable domain
- Temporary DNS failures

Check the spelling and accessibility of the submitted website.

### TLS Information Is Unavailable

The server may not accept TLS connections on port 443, or the certificate validation or connection may fail.

A failure does not necessarily establish that the website is malicious.

### Security Headers Are Missing

The website may not set the requested headers.

Some headers may be intentionally omitted depending on application requirements.

Review findings in context.

### WHOIS Lookup Fails

WHOIS availability varies by registry and registrar.

Registration information may be redacted or restricted.

### Safe Browsing Returns an Error

The external API may be unavailable, its credentials may be invalid, or the request may be rejected.

An error is not equivalent to a Safe result.

### SSH Inspection Fails

The website may not provide SSH on port 22, or a firewall may block the connection.

SSH inspection is not an exhaustive service scan.

## Troubleshooting AI Assessments

### AI Response Is Unavailable

Possible causes include:

- API authentication errors
- Unsupported model identifiers
- Provider outages
- Network timeouts
- Usage quotas
- API compatibility problems

The AI integrations depend on external provider availability.

### AI Assessment Contradicts Technical Results

AI output may contain unsupported inferences.

Compare observations with concrete technical evidence before drawing conclusions.

## Troubleshooting File Analysis

### No Existing VirusTotal Report

The file may not have an existing record, or the API request may have failed.

The application may attempt a new scan.

### File Analysis Takes Too Long

Processing may depend on file size, external service responsiveness, and VirusTotal scanning time.

### VirusTotal Returns an Error

Possible causes include credentials, permissions, rate limits, or service problems.

An error does not establish that the file is safe.

## Troubleshooting Phone Verification

### Phone Number Is Rejected

The submitted implementation expects a US number with 10 digits or 11 digits beginning with 1, after formatting characters are removed.

The number must also pass the numbering library's validity checks.

### Carrier Information Is Missing

Carrier lookup is not implemented in the active response.

## Troubleshooting Email Verification

### MX Records Are Missing

The domain may not publish accessible MX records, or the lookup may have failed.

### Domain Age Is Unavailable

WHOIS information may be incomplete, redacted, or returned in an unexpected format.

### Email Address Is Not Confirmed

The application does not perform mailbox ownership verification.

## Troubleshooting IP Intelligence

### DNSBL Results Are Incomplete

Some providers may time out, reject queries, or no longer support the configured DNSBL endpoint.

### GreyNoise Returns an Error

Verify the service's availability and whether valid credentials are configured.

### Reverse DNS Is Missing

Not all IP addresses have configured PTR records.

### Geolocation Is Unexpected

IP geolocation is approximate and may identify hosting or network infrastructure rather than an end user's location.

## Known Limitations

| Area               | Limitation                                                               |
| ------------------ | ------------------------------------------------------------------------ |
| Website Analysis   | Point-in-time checks, not a full security audit                          |
| TLS                | Single negotiated connection rather than full configuration enumeration  |
| Website AI         | URL-focused prompts rather than direct analysis of all technical results |
| AI Providers       | Depend on external services and compatible APIs                          |
| File Reputation    | Depends on VirusTotal                                                    |
| Phone Verification | US numbering validation, not subscriber identity                         |
| Email Verification | MX and domain age, not mailbox existence                                 |
| IP Analysis        | Primarily IPv4                                                           |
| DNSBL              | Limited configured providers and recognized response codes               |
| Geolocation        | Approximate country information                                          |
| Rate Limiting      | Deployment behavior must be verified                                     |

## Responsible Usage

Use VerAI for authorized investigations and preliminary security assessment.

Do not treat an AI observation, reputation-list entry, or missing configuration header as conclusive proof of malicious intent.

For high-stakes decisions, corroborate findings using independent technical evidence and qualified security review.

## Reporting Issues

When reporting a VerAI problem, include:

- Analysis type
- Browser and operating system
- Relevant nonsensitive input
- Error message
- Approximate time of the request
- Steps needed to reproduce the issue

Do not include passwords, confidential files, API credentials, or private access tokens.

## Final Reminder

VerAI combines multiple sources of technical and reputation intelligence to support cybersecurity investigations.

**Verification is a process, not a single score.**

Use its results to guide further investigation, not as an unconditional guarantee of safety.
