<div align="center">

# XHIELD CORE
### Zero-Retention Document Forensics Engine (Web • REST API • MCP)

**OCR reads what a document says. Xhield Core verifies whether it is real.**

[![Live Sandbox](https://img.shields.io/badge/Live_Sandbox-Try_3_Free_Scans-00E676?style=for-the-badge)](https://xhield-core.onrender.com/)
[![MCP Ready](https://img.shields.io/badge/MCP_Server-Ready-blueviolet?style=for-the-badge)](#-connect-to-ai-agents-mcp)
[![Zero Retention](https://img.shields.io/badge/Privacy-100%25_In--RAM_Zero_Retention-111111?style=for-the-badge)](#-zero-retention-architecture)

</div>

---

## The Threat: Why Document Fraud Is Breaking Modern Fintech

Generative AI and $10 browser-based PDF editors have turned financial forgery into a 60-second, zero-skill attack. Anyone can inflate a salary, rewrite a bank balance, or fabricate a UPI payment receipt—leaving zero visual clues for human reviewers.

* **5x Surge in AI Forgeries:** Detected AI-generated document fraud jumped nearly fivefold in late 2025 and continues to accelerate across lending and KYC pipelines (Inscribe 2026 Document Fraud Report).
* **1 in 16 Documents Flagged:** Roughly 6% of submitted financial documents show signs of manipulation, with **91.2%** containing altered financial figures.
* **Bank Statements Are Target #1:** **85.6%** of risk leaders rank bank statements as the single most vulnerable document type, followed by pay stubs and tax filings.
* **Massive Exposure:** With India's digital lending ecosystem alone disbursing over ₹1.5 lakh crore annually, a single undetected batch of doctored PDFs translates directly into non-performing assets (NPAs) and compliance penalties.

### Why Your Current Stack Misses It
Standard OCR and document-parsing pipelines extract **text**, not **truth**. If a borrower edits a `₹42,000` closing balance to `₹4,20,000` inside a PDF, your OCR happily parses `420000` as 100% clean data—and your underwriting model approves the loan.

---

## The Solution: Xhield Core

**Xhield Core** is a lightweight, two-layer forensic firewall designed to sit directly in front of underwriting workflows, HR background checks (BGV), and autonomous AI agents. In **under 3 seconds**, it inspects the hidden binary structure and visual integrity of any uploaded file before your business trusts it.

``text
  Incoming File (PDF / PNG / JPG)
                 │
                 ▼
  ┌──────────────────────────────────────────────────────────┐
  │  LAYER 1: Deterministic Forensic X-Ray (Milliseconds)    │
  │  • PDF metadata, producer & edit-history anomalies       │
  │  • Error Level Analysis (ELA) pixel tampering detection  │
  │  • C2PA cryptographic provenance & synthetic markers     │
  └───────────────────────────┬──────────────────────────────┘
                              │
                              ▼
  ┌──────────────────────────────────────────────────────────┐
  │  LAYER 2: Explainable AI Forensic Adjudication (<3s)     │
  │  • Correlates structural anomalies with visual evidence  │
  │  • Outputs auditable 0–100 Risk Score & exact findings   │
  │  • Returns decisive AUTHENTIC / FORGED verdict           │
  └───────────────────────────┬──────────────────────────────┘
                              │
                              ▼
             RAM Buffer Immediately Purged``
What Xhield Core CatchesTampered PDF Bank Statements (altered balances, injected transactions, mismatched PDF creation tools)Fake UPI / Wire Payment Screenshots (pixel-level splicing, font inconsistencies, synthetic overlays)Forged Salary Slips, Offer Letters & KYC Documents (template-edited PDFs and AI-generated media)Zero-Retention ArchitectureFinancial documents are regulated, sensitive data. Xhield Core is engineered from first principles for strict privacy:100% In-RAM Processing: Uploaded files are analyzed strictly in volatile memory and discarded immediately after the verdict is returned.Zero Disk Storage: No PDFs, screenshots, or borrower identities are ever written to disk, logged, or used to train models.Try It Live (3 Free Scans — No Signup Required)Test Xhield Core right now with any real or edited bank statement, salary slip, or payment screenshot:👉 Live Forensic Sandbox: https://xhield-core.onrender.com/Connect to AI Agents (MCP)Give Claude Desktop, Cursor, Windsurf, or Antigravity native forensic verification capabilities by adding Xhield Core as a remote MCP server:
JSON{
  "mcpServers": {
    "xhield-core": {
      "url": "[https://xhield-core.onrender.com/mcp](https://xhield-core.onrender.com/mcp)",
      "headers": {
        "X-API-Key": "YOUR_PILOT_OR_PRO_KEY"
      }
    }
  }
}
REST API QuickstartIntegrate directly into any lending, KYC, or HR backend with a single HTTP call:Bashcurl -X POST "[https://xhield-core.onrender.com/v1/verify](https://xhield-core.onrender.com/v1/verify)" \
  -H "X-API-Key: YOUR_API_KEY" \

  -F "file=@bank_statement.pdf"
PricingSimple, transparent, pay-as-you-scale access. Unlock keys directly inside the Web Sandbox via UPI / UPI International (0% fee) or contact us for global invoicing.PlanPrice (India / UPI)Price (Global)QuotaAccessGuest₹0$03 scans / 24hWeb SandboxStarter₹499$950 scans (30 days)Web + REST API + MCPPro₹1,999$29300 scans (30 days)Web + REST API + MCPEnterprise₹14,999 / moCustom2,500+ scans / moDedicated server + custom Layer 1 tuningContact & Enterprise PilotsNeed a dedicated production instance, custom bank-template tuning, or bulk verification?Live App: https://xhield-core.onrender.com/Email: [your-email@example.com]
PricingSimple, transparent, pay-as-you-scale access. Unlock keys directly inside the Web Sandbox via UPI / UPI International (0% fee) or contact us for global invoicing.PlanPrice (India / UPI)Price (Global)QuotaAccessGuest₹0$03 scans / 24hWeb SandboxStarter₹499$950 scans (30 days)Web + REST API + MCPPro₹1,999$29300 scans (30 days)Web + REST API + MCPEnterprise₹14,999 / moCustom2,500+ scans / moDedicated server + custom Layer 1 tuningContact & Enterprise PilotsNeed a dedicated production instance, custom bank-template tuning, or bulk verification?Live App: https://xhield-core.onrender.com/Email: [your-email@example.com]Built by Xhield AI — Defending financial truth in the age of synthetic media.
