# Funding Sathi — AI Sales Prospecting & Lead Enrichment Pipeline

**Candidate:** Vennela N
**Assessment:** Round 1 Practical Assignment — Growth Marketing & AI Marketing Executive
**Reference:** FS/HR/R1/2026/VN-01

An n8n workflow that automates sales prospecting for the fintech/B2B use case described in the assignment brief: discovering candidate companies, identifying key decision-makers, enriching contact details, checking published credit ratings, and compiling a call-ready Excel output — with a human review checkpoint before any outbound email is sent.

See `Architecture_Document_Vennela_N.md` in this repo for full design rationale, known limitations, and production-scaling notes.

---

## What this pipeline does

| Stage | Status |
|---|---|
| 1. Company Discovery | ✅ Live (AI agent + Tavily search) |
| 2. Key Person Identification | ✅ Live (AI agent + Tavily search) |
| 3. Contact Enrichment | ✅ Live (Tavily search — not a licensed enrichment API; see Architecture Doc §3) |
| 4. Deduplication | ⚠️ Not implemented in this submission (see Architecture Doc §4) |
| 5. Credit Rating Lookup | ✅ Live, manually verified for demo companies (see Architecture Doc §6) |
| 6. Excel Output | ✅ Live |
| 7. Human-in-the-Loop Checkpoint | ✅ Implemented as a conditional (If) node before outbound email (see Architecture Doc §5) |

## Workflow structure (n8n nodes)

```
Manual Trigger
  → AI Agent (Groq) → Code (JS) → HTTP Request (Tavily search)      [Stage 1: Company Discovery]
  → AI Agent1 (Groq) → Code (JS) → Merge                            [Stage 2: Key Person ID]
  → AI Agent2 (Groq) → Code (JS) → Merge1                            [Stage 3: Contact Enrichment]
  → Append row in sheet (Google Sheets)                              [Stage 6: Output]
  → AI Agent3 (Groq) → If                                            [Stage 5: Credit Rating + checkpoint]
  → Send a message (Gmail)                                           [Stage 7: Outbound, gated by If]
```

Each AI Agent node uses its own Groq Chat Model connection (Groq Chat Model, Groq Chat Model1/2/3) for isolated context per stage.

---

## Setup

### Requirements
- An n8n instance (cloud or self-hosted) — [n8n.io](https://n8n.io)
- A [Groq](https://console.groq.com) account and API key (used for all AI Agent nodes)
- A [Tavily](https://tavily.com) account and API key (used for search/discovery/enrichment)
- A Google account with Sheets and Gmail access (for output + email send)

### 1. Import the workflow
1. In n8n, go to **Workflows → Import from File**
2. Select `FundingSathi_-_AI_Sales_Prospecting_Pipeline_SANITIZED.json` from this repo
3. **Do not use any version of this file with a hardcoded API key** — this repo only contains the sanitized version, which reads Tavily's key from an environment variable

### 2. Set required environment variables
In your n8n instance's environment configuration (Settings → Environment Variables if on n8n Cloud, or your `.env` file if self-hosted), set:

| Variable | Description |
|---|---|
| `TAVILY_API_KEY` | Your Tavily Search API key. Used by the HTTP Request node for company discovery and enrichment searches. |

### 3. Configure credentials (via n8n's credential manager — do not hardcode)
The following nodes require credentials to be set up through n8n's built-in credential store (Settings → Credentials), **not** pasted directly into node fields:

| Node(s) | Credential type | What to provide |
|---|---|---|
| Groq Chat Model, Groq Chat Model1, Groq Chat Model2, Groq Chat Model3 | Groq API | Your Groq API key |
| Append row in sheet | Google Sheets OAuth2 | Google account with access to your target spreadsheet |
| Send a message | Gmail OAuth2 | Google account authorized to send email |

### 4. Point the Google Sheets node at your own sheet
Open the **"Append row in sheet"** node and update the spreadsheet ID / sheet name to a spreadsheet you own, matching the column schema:

```
Company Name | Industry | Turnover (₹ Cr) | Contact Person Name | Designation |
Contact Info | Company Location | Credit Rating Agency | Rating Date | Current Rating | Priority Score
```

---

## How to run it

1. Open the imported workflow in n8n
2. Click **Execute workflow** (bottom of the canvas)
3. The pipeline runs through Stages 1–6 automatically
4. At the **If** node (human-in-the-loop checkpoint before Stage 7), review the output before it proceeds to the Gmail send step
5. Check your connected Google Sheet for the appended rows, and your Gmail "Sent" folder for any outbound messages that passed the checkpoint

### Sample output
See `FundingSathi_Leads_Corrected.xlsx` in this repo for a sample run's output on 5 demo companies, formatted per the assignment's required column schema (bold + frozen header row, no merged cells).

The `existing_companies_reference.xlsx` file (also in this repo) is the reference dataset used for deduplication testing discussion in the Architecture Document.

---

## Known limitations

See the full Architecture Document for details, but in brief:
- **Stage 3 (Contact Enrichment)** uses AI-agent-driven public search (Tavily) rather than a licensed enrichment API (Hunter.io/Apollo.io/Clearbit). Documented as a deliberate, disclosed trade-off under the assessment's timeline.
- **Stage 4 (Deduplication)** is not implemented in this submission. A duplicate row was observed in one test run (used as evidence in the Architecture Document of why this stage is needed), and a concrete implementation plan is documented.
- **Stage 7 (Human-in-the-loop)** currently uses a conditional (If) node rather than a true pause-and-resume step; a production version would use n8n's Wait node or an explicit manual-approval action.

---

## Security note

API credentials for Groq, Google Sheets, and Gmail are managed exclusively through n8n's built-in credential system and are never stored in this repository. The Tavily API key is read from the `TAVILY_API_KEY` environment variable at runtime rather than being embedded in the workflow JSON.
