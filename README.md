# SCM Assistant — Supply Chain Chatbot

**Public Chatbot URL:** https://cloud.flowiseai.com/chatbot/f6739e75-cdf4-4e32-af64-76a4fc4e9c60

**LLM Used:** DeepSeek V4 Flash via OpenRouter (`deepseek/deepseek-v4-flash`, temperature 0.2)

**Embeddings Used:** HuggingFace Inference Embedding (`sentence-transformers/distilbert-base-nli-mean-tokens`)

**Vector Store:** Qdrant Cloud (free tier, AWS eu-central-1)

## Chunk Configurations Tried

### Config A — PDF (Governance Policy)

- Chunk Size: 500
- Chunk Overlap: 50
- Chunks: 35
- Characters: 13,758

### Config B — CSV (Supplier Performance Data)

- Chunk Size: 1000
- Chunk Overlap: 100
- Chunks: 2,000
- Characters: 1,256,961

**Observation:** Config A with smaller chunks works better for the policy PDF where precise clause retrieval matters. Config B with larger chunks suits the CSV where each row needs full context to be meaningful. Total upserted to Qdrant: 2,035 documents.

## Sample Q&A (Verbatim from Chatbot)

**Q1: Which Tier-3 suppliers have an active disruption flag, and what response level applies per policy?**

Based on the provided data, the following Tier-3 suppliers have an active disruption flag:

| Supplier ID | Supplier Name           | Active Disruptions                                                                                                                                   |
| ----------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| SUP-010     | Bohai Electronics       | Port congestion risk; Regulatory audit pending; Tariff adjustment pending; Typhoon season disruption                                                 |
| SUP-011     | Dravex Components India | Audit overdue – compliance review; Regulatory enforcement pending; Political instability flag; Typhoon season disruption; Seasonal flood risk        |
| SUP-014     | Deccan Polymer Mfg      | Tariff adjustment pending; Political instability flag; Currency volatility flag; Port congestion risk; Labour strike risk; Geopolitical tension flag |
| SUP-017     | Sahyadri Alloy Tech     | Typhoon season disruption; Port congestion risk; Political instability flag                                                                          |
| SUP-018     | Deltaforge Vietnam      | Labour strike risk                                                                                                                                   |
| SUP-020     | MeKong Pack Co          | Typhoon season disruption; Regulatory enforcement pending                                                                                            |
| SUP-041     | Archipelago PCB Corp    | Audit overdue – compliance review; Export license risk                                                                                               |
| SUP-045     | Sibertek Molding        | Port closure risk                                                                                                                                    |
| SUP-075     | Vistula Pack Sp         | Export license risk; Tariff adjustment pending; Port closure risk; Geopolitical tension flag; Regulatory audit pending; Labour strike risk           |
| SUP-079     | Helios Pack Greece      | Audit overdue – compliance review; Export license risk; Regulatory enforcement pending; Port congestion risk; Regulatory audit pending               |
| SUP-080     | Maghreb Castworks       | Regulatory enforcement pending; Currency volatility flag; Tariff adjustment pending                                                                  |
| SUP-090     | Plataforma Metales SA   | Port closure risk                                                                                                                                    |

Per Section 5 (Risk Assessment & Escalation Protocol), any active disruption flag triggers a CPO strategic review with three outcomes: (a) Supplier Remediation Plan, (b) Parallel Sourcing Activation per Section 10, (c) Supplier Exit Programme with 90-day wind-down.

---

**Q2: Which suppliers qualify for the annual Volume Rebate Program and how many are there?**

Based on Policy Section 4.2, Tier-1 suppliers must meet all three criteria: OTD >= 93.0%, Defect Rate < 0.5%, Sustainability Score >= 85 for a full calendar year.

Tier-1 suppliers evaluated:

- SUP-064 (Ostwind Composites AG) — defect rates above 0.5% in multiple quarters. Not qualified.
- SUP-107 (Cascade Pack Corp) — defect rates > 1.0% and sustainability scores < 85. Not qualified.
- SUP-051 (Toreval Electronics) — defect rates > 0.79% and sustainability scores < 75. Not qualified.
- SUP-001 (Orrentek Precision Mfg) — defect rate 0.74%, sustainability 73. Not qualified.

Conclusion: No suppliers qualify for the Volume Rebate Program based on retrieved data. 0 suppliers qualify.

---

**Q3: Which region has the highest total PO value, and does it breach the concentration limit?**

Based on retrieved data, EMEA has the highest total PO value at approximately $7,500,000. Total spend across all regions is approximately $17,209,604. EMEA share is approximately 43.6%. Per Section 5.3, the concentration limit is 45% per region. Since 43.6% is below 45%, EMEA does not breach the concentration limit based on retrieved data.

---

**Q4: Which suppliers are on Supplier Watch List (SWL) status and what does it restrict?**

Per Section 3.4, any supplier with a Compliance Score below 60 is placed on SWL status. Suppliers identified:

1. SUP-075 — Vistula Pack Sp (Compliance Score 53)
2. SUP-011 — Dravex Components India (Compliance Score 58)
3. SUP-080 — Maghreb Castworks (Compliance Scores 52-59 across multiple POs)

SWL status limits new PO issuance to 20% of prior quarter volume (Section 3.4). SWL suppliers are also disqualified from alternate supplier activation (Section 10(d)).

---

**Q5: Which product category has the highest average defect rate and does it exceed the Tier-2 limit?**

Packaging Materials has the highest average defect rate at 1.89%. Per Section 3.2, the Tier-2 maximum defect rate is 2.5%. Since 1.89% is below 2.5%, it does not exceed the Tier-2 limit.

## What I Would Improve

- Switch to a stronger embedding model (e.g. OpenAI text-embedding-3-small) — HuggingFace distilbert has weak semantic matching for structured tabular data, causing incomplete retrieval on aggregate queries
- Use a SQL agent instead of RAG for CSV data — questions requiring full-dataset aggregation are fundamentally better suited to SQL queries than vector similarity search
- Add metadata filtering to separate CSV rows from PDF policy chunks during retrieval to improve precision
- Pre-aggregate supplier metrics into one summary document per supplier to improve retrieval accuracy
- Add a re-ranker to improve retrieval precision on complex multi-condition queries
- Implement a feedback loop to flag incorrect answers and retrain the model or adjust chunking/embedding strategy accordingly