<div align="center">

# XHIELD CORE
### Zero-Retention Forensic Firewall for Financial Documents & AI Agents

**OCR reads what a document says. Xhield Core verifies whether it is real.**

[![Try Live Sandbox](https://img.shields.io/badge/LIVE_SANDBOX-3_FREE_SCANS-00E676?style=for-the-badge&logo=vercel&logoColor=black)](https://xhield-core.onrender.com/)
[![MCP Server](https://img.shields.io/badge/MCP_SERVER-READY-7C3AED?style=for-the-badge)](https://xhield-core.onrender.com/mcp)
[![Zero Retention](https://img.shields.io/badge/PRIVACY-100%25_IN--RAM-111827?style=for-the-badge)](#zero-retention-architecture)

</div>

---

> [!WARNING]
> **Why Traditional OCR Pipelines Are Failing:** Anyone can edit a PDF bank statement or fabricate a UPI payment screenshot in 60 seconds using browser tools. Standard OCR extracts the altered text (`₹4,20,000`) as 100% clean data—approving fraudulent loans and fake background checks automatically.

---

## How Xhield Core Stops Forgery in `< 3s`

```mermaid
flowchart LR
    A[Incoming File<br/>PDF / PNG / JPG] --> B[Layer 1: Forensic X-Ray<br/>PDF Metadata • ELA Pixels • C2PA]
    B --> C[Layer 2: Explainable AI<br/>Risk Score 0-100 • Evidence]
    C --> D{Verdict}
    D -->|Clean| E[AUTHENTIC]
    D -->|Tampered| F[FORGED]
    E & F --> G[RAM Buffer Purged<br/>Zero Disk Storage]
```

### What It Catches
| Attack Vector | Forensic Signal Detected |
| :--- | :--- |
| **Doctored Bank Statements** | Mismatched PDF producer tools, incremental edit history, altered balance regions |
| **Fake UPI / Wire Receipts** | Localized Error Level Analysis (ELA) pixel splicing, font & compression anomalies |
| **AI-Generated KYC & Slips** | Missing C2PA provenance, synthetic texture artifacts, template manipulation |

---

## Example API Verdict (`POST /v1/verify`)

```json
{
  "verdict": "FORGED",
  "risk_score": 94,
  "processing_time_ms": 1840,
  "layer_1_xray": {
    "pdf_producer_mismatch": true,
    "ela_tampering_detected": true,
    "c2pa_provenance": "missing"
  },
  "evidence_summary": "Closing balance region shows localized ELA compression anomalies and incremental PDF edit history from a non-bank editor."
}
```

---

## Quickstart

### 1. Test Live in Browser (No Signup Required)
Drop any real or edited bank statement, salary slip, or payment screenshot into the live sandbox:
👉 **[https://xhield-core.onrender.com/](https://xhield-core.onrender.com/)** *(3 free guest scans / 24h)*

### 2. Connect to AI Agents (MCP)
Drop this into **Claude Desktop, Cursor, Windsurf, or Antigravity**:

```json
{
  "mcpServers": {
    "xhield-core": {
      "url": "[https://xhield-core.onrender.com/mcp](https://xhield-core.onrender.com/mcp)",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

### 3. Direct REST API

```bash
curl -X POST "[https://xhield-core.onrender.com/v1/verify](https://xhield-core.onrender.com/v1/verify)" \
  -H "X-API-Key: YOUR_API_KEY" \
  -F "file=@bank_statement.pdf"
```

---

## Zero-Retention Architecture

> [!IMPORTANT]
> **100% In-RAM Processing:** Uploaded financial documents are inspected strictly in volatile memory and immediately purged after the verdict is returned. Zero files, PII, or metadata are ever written to disk or used for model training.

---

## Pricing

Unlock keys directly inside the **[Live Web Sandbox](https://xhield-core.onrender.com/)** via **UPI / UPI International (0% fee)** or email for global invoicing.

| Plan | India (UPI) | Global | Quota | Included |
| :--- | :--- | :--- | :--- | :--- |
| **Guest** | ₹0 | $0 | 3 scans / 24h | Web Sandbox |
| **Starter** | ₹499 | $9 | 50 scans (30 days) | Web + REST API + MCP |
| **Pro** | ₹1,999 | $29 | 300 scans (30 days) | Web + REST API + MCP |
| **Enterprise** | ₹14,999/mo | Custom | 2,500+ scans/mo | Dedicated server + custom tuning |

---

## Contact & Enterprise Pilots
* **Live App:** [https://xhield-core.onrender.com/](https://xhield-core.onrender.com/)
* **Email:** niravsunilbaitule70@gmail.com           
