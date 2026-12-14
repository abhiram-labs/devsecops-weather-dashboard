# OWASP ZAP Security Scan Findings

## Scan Information

- **Project:** Weather Dashboard
- **Scanner:** OWASP ZAP 2.17.1
- **Scan Type:** Baseline DAST Scan
- **Scan Date:** 14 December 2026
- **Target:** Weather Dashboard running on AWS EC2
- **Status:** Scan completed successfully

## Scan Summary

| Risk Level | Findings |
|---|---:|
| High | 0 |
| Medium | 2 |
| Low | 5 |
| Informational | 2 |

## Security Findings

### Medium Risk

1. Content Security Policy (CSP) Header Not Set
2. Missing Anti-clickjacking Header

### Low Risk

1. Cross-Origin-Embedder-Policy Header Missing or Invalid
2. Cross-Origin-Opener-Policy Header Missing or Invalid
3. Cross-Origin-Resource-Policy Header Missing or Invalid
4. Permissions Policy Header Not Set
5. X-Content-Type-Options Header Missing

### Informational

1. Modern Web Application
2. Storable and Cacheable Content

## Review and Remediation Status

- ZAP scan integration with GitHub Actions: Completed.
- Scan execution on the EC2 self-hosted runner: Successful.
- Scan report uploaded as a GitHub Actions artifact: Completed.
- Security findings reviewed: Initial assessment and ownership review documented.
- Remediation and ownership decisions: Pending.

## Evidence

The complete ZAP HTML, JSON and Markdown reports are available in the GitHub Actions artifact named `zap-baseline-report`.

## Notes

A successful baseline scan does not guarantee that the application is free from vulnerabilities.

Findings must be reviewed, assigned ownership and tracked through remediation or documented risk acceptance.

## Initial Risk Assessment and Ownership

| Finding | Risk | Initial assessment | Ownership |
|---|---|---|---|
| Content Security Policy Header Not Set | Medium | Review CSP requirements before implementing | Application / DevOps |
| Missing Anti-clickjacking Header | Medium | Potentially address through HTTP security headers | DevOps / Application |
| COEP Header Missing | Low | Review whether cross-origin isolation is required | Application |
| COOP Header Missing | Low | Review whether cross-origin isolation is required | Application |
| CORP Header Missing | Low | Review cross-origin resource requirements | Application |
| Permissions Policy Header Not Set | Low | Review browser feature restrictions | DevOps / Application |
| X-Content-Type-Options Header Missing | Low | Suitable for HTTP security-header configuration | DevOps / Application |

These are initial ownership assessments, not confirmed vulnerabilities or accepted risks. Final remediation decisions require reviewing the individual ZAP alerts and application requirements.

### Current Decision

- No findings are claimed as remediated.
- No findings are formally accepted as risks yet.
- No application changes have been made as part of this review.
- Findings requiring application-level decisions will remain documented for further review.