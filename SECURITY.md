# Security Policy

## Zero-Retention Architecture
Xhield Core is designed for regulated financial, KYC, and HR documents:
- **100% In-RAM Processing:** Uploaded PDFs and images are analyzed strictly in volatile memory and discarded immediately after returning a verdict.
- **Zero Disk Storage:** No submitted files, borrower PII, or payment screenshots are ever written to disk, logged, or used to train models.
- **Strict Access Isolation:** API keys, quota enforcement, and administrative endpoints are validated server-side with anti-replay protection.

## Supported Versions
| Version | Status |
| :--- | :--- |
| `v1.x` (Production API & MCP) | Actively supported |

## Reporting a Vulnerability or False Negative
If you discover a security vulnerability, API bypass, or a forged document that evades detection, please **do not** open a public GitHub Issue.

Report it privately via email:
- **Email:** nirav.baitule70@gamil.com
- **Subject:** `[SECURITY] Xhield Core Report`

Please include steps to reproduce (or an anonymized sample file). We acknowledge all security reports within **24–48 hours**.
