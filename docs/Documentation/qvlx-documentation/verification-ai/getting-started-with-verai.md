---
title: Getting Started with VerAI
excerpt: >-
  Verification AI (VerAI) provides several security investigation capabilities
  through a browser-based interface.  This guide explains how to submit
  information for analysis and interpret the resulting reports.
deprecated: false
hidden: false
icon: far fa-microchip-ai
metadata:
  robots: index
---
## Available Analysis Types

The application supports five primary submission types.

| Type       | Input           | Purpose                                     |
| ---------- | --------------- | ------------------------------------------- |
| Website    | URL or hostname | Investigate website security and reputation |
| File       | Uploaded file   | Retrieve or request a VirusTotal report     |
| Phone      | US phone number | Validate numbering information              |
| Email      | Email address   | Inspect mail domain characteristics         |
| IP Address | IPv4 address    | Investigate network reputation and metadata |

## Step 1: Choose What to Analyze

Open VerAI and provide the relevant input in the analysis form.

Enter one resource to investigate at a time for the clearest results.

## Step 2: Submit the Input

VerAI processes a submitted form using a server-side Flask application.

Depending on the input, it may perform DNS queries, retrieve external website information, or contact third-party intelligence providers.

### Website Example

```text
https://example.com
```

### Email Example

```text
security@example.com
```

### IPv4 Example

```text
8.8.8.8
```

### Phone Example

```text
202-555-0142
```

The examples are illustrative and are not threat assessments.

## Step 3: Review the Results

VerAI renders the analysis through a results page.

The available fields depend on the selected analysis type.

Examples include:

- Website security headers
- Certificate details
- DNS records
- AI security observations
- File reputation data
- Phone validation results
- Email MX records
- IP intelligence classifications

Some checks may fail independently of others.

## Input Processing Priority

The supplied application processes inputs in the following order:

1. Website URL
2. Uploaded file
3. Phone number
4. Email address
5. IP address

If multiple inputs are provided in the same submission, only the first populated input in this order is processed.

For predictable results, submit one input at a time.

## Understanding Result Types

### Technical Observations

Technical checks return information obtained through protocols such as DNS, HTTP, TLS, and WHOIS.

These are observations of accessible configuration or metadata.

### Reputation Intelligence

Third-party services may classify a URL, file, or IP address based on their available threat data.

Such classifications can change over time.

### AI Assessments

AI-generated observations may identify possible warning signs, but they are not independently verified findings.

### Errors and Unavailable Results

Some checks can return errors due to:

- Network timeouts
- DNS failures
- Missing information
- Unsupported input
- External provider restrictions
- Rate limiting
- Service outages

An unavailable result should not be interpreted as a passing security check.

## Privacy Considerations

Unlike a fully client-side utility, VerAI performs checks on its server and calls external services.

Depending on the operation, submitted information may be sent to:

- Website and domain infrastructure
- DNS resolvers
- WHOIS services
- AI providers
- Threat intelligence services
- VirusTotal
- IP geolocation providers

Do not submit sensitive information unless its disclosure to the relevant services is acceptable.

## Responsible Usage

Use VerAI to investigate systems and resources that you are authorized to assess.

Avoid treating preliminary intelligence as conclusive evidence of malicious behavior.

## Next Steps

See **Website Security Analysis** to understand each website check and the meaning of its results.
