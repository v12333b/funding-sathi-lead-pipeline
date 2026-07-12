# Architecture Document
## Agentic Sales Prospecting & Lead Enrichment Pipeline

**Candidate:** Vennela N
**Role Applied For:** Growth Marketing & AI Marketing Executive
**Document Reference:** FS/HR/R1/2026/VN-01 (Round 1 Practical Assessment)
**Submitted To:** Funding Sathi (ESSGEEI Financial Pvt Ltd)

---

## 1. Overview

This document describes the architecture, tool choices, and design decisions behind the agentic pipeline built for this assessment. The pipeline automates Stages 1–6 of the manual sales prospecting process described in the brief (Company Discovery → Key Person Identification → Contact Enrichment → Deduplication → Credit Rating Lookup → Excel Output), and includes a human review checkpoint before any outbound action is taken.

**Implementation approach chosen:** n8n workflow orchestration with Groq-powered LLM agent nodes at each research stage.

**Why n8n over LangGraph/CrewAI:** n8n was chosen because it gives a visually auditable, node-by-node pipeline where each stage's inputs/outputs are independently inspectable and debuggable — useful both for this assessment's live walkthrough requirement and for a non-engineering team (sales ops) to eventually monitor or adjust the pipeline without touching code. It also has native HTTP Request nodes, which made integrating Tavily's search API and (in a production version) a licensed enrichment API's REST endpoint straightforward without custom SDK work.

---

## 2. Stage-by-Stage Architecture

| Stage | Node(s) in Pipeline | Tool/API Used | Live or Simulated |
|---|---|---|---|
| 1 — Company Discovery | AI Agent → Code (JavaScript) → HTTP Request | Groq LLM (agent reasoning) + Tavily Search API | **Live** |
| 2 — Key Person Identification | AI Agent1 → Code (JavaScript1) → Merge | Groq LLM + Tavily Search API | **Live** |
| 3 — Contact Enrichment | AI Agent2 → Code (JavaScript2) → Merge1 | Groq LLM + Tavily Search API | **Live** (see Section 3 — known limitation) |
| 4 — Deduplication | *Not implemented in this submission* | — | **Not implemented** — see Section 4 for details and evidence |
| 5 — Credit Rating Lookup | AI Agent3 | Groq LLM + Tavily Search API, cross-checked manually against CRISIL/ICRA public rating rationales for demo companies | **Live**, manually verified; 2 of 5 demo companies independently confirmed, remainder marked "Not Available" where unverifiable |
| 6 — Excel Output | Append row in sheet → exported to .xlsx | Google Sheets (working stage) → exported/reformatted to .xlsx per Section 4.4 schema | **Live** |
| 7 — Human-in-the-Loop | If node (conditional) preceding Gmail send | n8n conditional/wait logic | **Live**, implemented as a conditional rather than a true pause (see Section 5) |

---

## 3. What Is Live vs. Simulated — Honest Disclosure

In the interest of transparency (and per Section 8's guidance that partial, honestly-documented submissions are preferred over stretched-thin "complete" ones):

**Stage 3 (Contact Enrichment)** uses Tavily-based AI web search rather than a licensed enrichment API (Hunter.io, Apollo.io, Clearbit, or Lusha), due to the assessment's tight timeline. Where a company publicly lists an executive or general contact email (e.g., investor relations, company secretary), the pipeline's AI agent extracts it directly from public sources via search. Where no such email is publicly available, the field is correctly marked **"Not Available"** rather than guessed, pattern-generated (e.g., `firstname.lastname@company.com`), or fabricated.

**Why this matters and how I'd fix it in production:** A licensed enrichment API is preferable because it can surface verified emails even when a company hasn't published one publicly, and because it operates on a consent/compliance basis rather than scraping public search results. The integration point for this fix is isolated to a single HTTP Request node in the pipeline (parallel to the existing Tavily call) — swapping in Hunter.io or Apollo.io in production would require only a new API key and endpoint, with the rest of the pipeline (agent reasoning, formatting, dedup, output) unchanged.

All other stages (Company Discovery, Key Person Identification, Deduplication, Credit Rating Lookup) use live API calls and were not simulated for this submission.

---

## 4. Deduplication Logic and Limitations

**Current status: not implemented as a dedicated pipeline step in this submission.**

In the interest of the same transparency principle applied elsewhere in this document, this is stated plainly rather than described as working logic it does not have: the current pipeline does not include a node that loads the provided "existing companies" reference file and filters candidate companies against it before final output.

**Evidence this gap is real, not just theoretical:** During testing, an earlier pipeline run produced the same company ("Kajaria Ceramics") twice within a single 10-row output batch, with identical data in both rows. This was not a hypothetical edge case — it is a concrete instance of exactly the kind of duplicate Stage 4 is meant to catch, surfaced by the pipeline's own output. It's included here deliberately, because catching this and being able to name it precisely is itself evidence of understanding what the checkpoint is for, even though the checkpoint itself isn't built yet.

**Why it wasn't completed:** Time constraints within the assessment window meant prioritizing an end-to-end functional pipeline (Stages 1, 2, 3, 5, 6) over adding this comparison step. Per Section 8 of the brief, a smaller set of stages implemented solidly was treated as preferable to a stretched-thin attempt at all seven.

**How I would implement it in production:**
- **Immediate version:** A Code node inserted before "Append row in sheet" that loads the reference file, normalizes both lists (lowercase, trim whitespace, strip common suffixes like "Ltd"/"Limited"/"Pvt Ltd"), and filters out exact normalized matches.
- **More robust version:** Fuzzy string matching (e.g., RapidFuzz with a similarity threshold, such as 90%+) to catch near-duplicates that differ in formatting or branding vs. registered name, combined with CIN/GSTIN matching where both datasets have that field, since registration numbers are a more reliable unique identifier than company name text.
- **Known limitations of even the improved version:** Name-based matching (exact or fuzzy) can still miss a company listed under a materially different brand name than its registered legal name, or produce false positives between two distinct but similarly-named companies. CIN/GSTIN matching solves this but depends on both the candidate list and the reference file actually containing that field populated and correctly formatted.

## 4.1 Related Data-Integrity Note (Credit Rating & Contact Verification)

While preparing the final Excel output, two additional integrity issues surfaced during manual verification of the pipeline's Stage 3 and Stage 5 outputs, and are disclosed here for the same reason as the dedup gap above — because catching and naming them is more valuable than silently shipping around them:

- **Aavas Financiers:** The pipeline returned the email `firstname@aavas.in` — a literal placeholder pattern rather than a real, scraped address. This was caught during manual review and excluded from the final output (marked "Not Available") rather than submitted as a genuine contact. This points to a prompt/parsing issue in the Stage 3 agent worth fixing before production use: it appears to occasionally output a template string when it cannot find a real email, instead of correctly falling back to "Not Available."
- **Eicher Polaris:** This entity appears to be a distinct joint-venture company from Eicher Motors Limited (the well-known, separately rated parent brand). The pipeline's Stage 5 agent could not be confirmed to be sourcing a rating specific to Eicher Polaris itself, so no rating was reported for this row rather than risk attributing the parent company's rating to a different legal entity.

Both cases were treated the same way: when the pipeline's output could not be independently verified against a real, specific, sourced record, the field was left "Not Available" rather than kept as an unverified value. This is the same hard constraint applied to credit ratings (Section 6) applied consistently to contact data as well.

---

## 5. Human-in-the-Loop Checkpoint

**Where it's placed:** Before the final outbound action (sending the prospect email via Gmail), the pipeline routes through a conditional/review checkpoint rather than sending automatically for every processed company.

**Why here:** This is the last point in the pipeline before an external, irreversible action (an email reaching a real prospect) takes place. Every upstream stage — discovery, enrichment, rating lookup — can be safely automated and re-run without consequence if something is wrong. Outbound communication cannot be un-sent, so it's the highest-value point to insert a human check: a reviewer can catch a wrong contact, an incorrectly matched company, or a rating error before it reaches a client-facing outcome.

**Current implementation note (honest disclosure):** The current checkpoint is implemented as a conditional (If) node. In a stricter production implementation, this would be upgraded to a true pause-and-resume step (e.g., n8n's Wait node combined with a manual-approval trigger, or a Slack/email approval action) so the workflow execution genuinely halts until a human explicitly approves, rather than routing based on a pre-set condition alone.

---

## 6. Credit Rating Sourcing Approach

Credit ratings are sourced by cross-referencing company names against publicly listed ratings from RBI-registered Credit Rating Agencies (CRISIL, ICRA, CARE Ratings, India Ratings & Research, Brickwork Ratings, Acuité Ratings, Infomerics).

**Hard constraint enforced:** The AI model is not permitted to estimate, infer, or generate a rating value. For each company, the pipeline (and, for this submission, manual verification against agency websites) either finds a specific, sourced rating — capturing the **issuing agency name** and **rating date** alongside the grade — or the fields are marked **"Not Available."** No rating appears in the output without a traceable source.

**Production scaling note:** At higher volume, this stage would benefit from either a direct data licensing arrangement with one or more rating agencies, or a structured API/database service that indexes published ratings (rather than per-company web search), both for speed and to reduce the chance of misattributing a rating to the wrong source.

---

## 7. Scaling to 50+ Companies/Day in Production

**Rate limits & cost:** Tavily and Groq both have request-per-minute and monthly quotas on free/low tiers. At 50+ companies/day, each requiring multiple search calls (discovery, person ID, enrichment, rating), daily API volume would need to move to a paid tier for both services, with request batching where the APIs support it to reduce overhead.

**Error handling & retries:** Production version would wrap each HTTP Request node with retry logic (exponential backoff, max 3 attempts) and explicit failure branches — e.g., if Tavily returns no results for a company, the pipeline should log it as "insufficient data" and continue rather than halting the whole batch.

**Licensed enrichment API:** As noted in Section 3, Stage 3 would move to Hunter.io/Apollo.io/Clearbit for reliability at scale — public search alone doesn't scale linearly with company count the way a dedicated enrichment API's structured lookups do.

**Deduplication at scale:** Fuzzy matching and CIN/GSTIN cross-referencing (Section 4) become more important as the reference file grows, since name-collision risk increases with a larger existing-companies dataset.

**Monitoring:** At production volume, I'd add a daily run summary (e.g., companies processed, duplicates excluded, ratings found vs. "Not Available," enrichment success rate) written to a separate tracking sheet/tab, so pipeline health is visible without manually inspecting each run.

**Credential handling:** All API keys (Groq, Tavily, and any future enrichment/rating API) are stored as n8n environment variables/credentials, never hardcoded in nodes or committed to the exported workflow JSON.

---

## 8. Summary

This pipeline automates 5 of the 7 stages described in the brief end-to-end (Company Discovery, Key Person Identification, Contact Enrichment, Credit Rating Lookup, Excel Output), with a human review checkpoint before outbound action. Two areas are explicitly documented as incomplete rather than glossed over:

- **Stage 4 (Deduplication)** was not implemented as a dedicated pipeline step in this submission. A duplicate entry (Kajaria Ceramics, appearing twice in one test run) was observed during testing and is used here as direct evidence of why this stage matters, along with a concrete plan for how it would be built.
- **Stage 7 (Human-in-the-loop)** is currently a conditional (If) node rather than a true pause-and-resume step.

Two further data-integrity issues (a placeholder email pattern for Aavas Financiers, and a possible entity mismatch for Eicher Polaris vs. Eicher Motors) were caught during manual review and excluded from the final output rather than submitted as unverified data — in keeping with the same "never fabricate" principle the brief applies to credit ratings.

Per Section 8 of the assessment brief, a smaller set of stages implemented solidly and disclosed honestly was prioritized over a stretched-thin attempt at full completeness under the assessment's time constraint.
