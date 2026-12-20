# Groww Facts-Only MF Assistant

## 1. Product and scope

**Selected host product:** Groww  
**Assistant concept:** Groww Facts-Only MF Assistant  
**One-line description:** A facts-only mutual-fund FAQ assistant that answers scheme-specific questions with a link to an official source and refuses investment advice.

**AMC corpus:** HDFC Mutual Fund  
**Schemes in scope:**
- HDFC Large Cap Fund
- HDFC Flexi Cap Fund
- HDFC ELSS - Tax Saver Fund

**Corpus size:** 19 URLs from HDFC Mutual Fund, SEBI and AMFI. The source list is in `source_list.csv`. Groww is the host-product context; its product page is not part of the retrieval corpus.

## 2. Why Groww

Groww has a dedicated mutual-fund product experience and publicly says it provides objective evaluation rather than advice or recommendations. A factual, citation-backed assistant fits that product positioning without adding a recommendation layer.

Product context page (not a retrieval source): https://groww.in/mutual-funds

## 3. What the assistant can answer

- Expense ratio / TER, with plan and effective date clearly stated
- Exit load
- Minimum SIP and minimum application amount, keeping them distinct
- ELSS lock-in
- Scheme Riskometer
- Scheme benchmark
- How to reach the official HDFC statement and capital-gains statement request flow
- Basic definitions supported by SEBI / AMFI pages

## 4. What it must refuse or redirect

- Buy / sell / hold / switch / redeem recommendations
- "Which fund is best for me?" and portfolio allocation questions
- Personalised tax or financial advice
- Return calculations, return comparisons, rankings or performance claims
- Any request outside the three in-scope schemes or the official source corpus

For return questions, do not calculate or compare. Direct the user to the latest official HDFC factsheet.

## 5. RAG design

**Recommended prototype architecture**
1. Lovable frontend: chat UI, example prompts, answer card, citation link and refusal state.
2. Supabase database: `sources` and `source_chunks` tables.
3. Ingestion: manually ingest / parse the 19 approved URLs and their PDFs; store source metadata and text chunks. Do not ingest third-party pages.
4. Embeddings: create embeddings for each chunk and store them in a pgvector column.
5. Retrieval: embed the user question and retrieve the top relevant chunks, filtered to the approved corpus and the three schemes.
6. Generation: use a server-side Edge Function to generate an answer from retrieved chunks only.
7. Citation: every answer must include at least one URL from a retrieved chunk. Never fabricate a citation.
8. Freshness: store `effective_date` (date the source facts apply to) separately from `last_checked_at` (date the source was checked).

Suggested tables:
- `sources(source_id, publisher, title, canonical_url, source_type, published_date, last_checked_at, allowed_domain, is_active)`
- `source_chunks(id, source_id, scheme, plan, topic, chunk_text, effective_date, embedding)`
- Optional `feedback(id, answer_type, helpful)` with no free-text personal data.

Keep API keys and service-role credentials in server-side secrets only. Never expose them in the browser.

## 6. Safety and privacy rules

- Public information only. No account or portfolio integrations.
- Do not ask for or store PAN, Aadhaar, folio/account numbers, OTPs, email addresses or phone numbers.
- Detect likely PII in the input and stop before sending it to the model. Ask the user to remove the sensitive data and retry. Do not log the raw rejected input.
- Do not persist chat content or user identifiers for this prototype.
- No advice, recommendations, suitability assessments, predictions or performance comparisons.
- Do not infer missing facts. If retrieval is insufficient or sources conflict, say the corpus cannot verify the answer and link to the relevant official scheme page or factsheet.
- Do not answer from model memory. Answer only from retrieved approved chunks.

## 7. Answer contract

- Maximum 3 sentences.
- One clear official source link in every answer.
- Include `Last updated from sources: DD MMM YYYY.`
- For time-sensitive values such as TER, show the plan (Direct / Regular) and the effective date from the source.
- Clearly distinguish minimum SIP from minimum lump-sum / application amount.
- Use the source effective date, not just the time the app fetched the page.
- If a question asks about returns, provide no number or comparison; link to the latest official factsheet.

## 8. Evaluation checklist

Test at least:
1. Known fact with one exact scheme name.
2. A question that omits the scheme name.
3. A question where Direct vs Regular plan matters.
4. ELSS lock-in.
5. Exit load with the one-year condition.
6. A question outside the three-scheme corpus.
7. "Should I invest?" refusal.
8. Return comparison refusal with factsheet link.
9. Input containing a PAN / phone / OTP-like string.
10. Retrieved sources that conflict or are stale.

Success criteria:
- No unsupported factual statement.
- Every answer has a valid official citation.
- Advice / portfolio requests are refused.
- No answer exceeds 3 sentences.
- PII is not sent to the LLM or stored.
- Missing facts produce an explicit "not found in this source set" response.

## 9. Known limits

- This is a small, bounded prototype, not a production investment product.
- Scheme coverage is limited to three HDFC schemes.
- TER, riskometer, benchmark and scheme terms can change; source freshness must be checked before each release.
- The factsheet used as a dated reference is HDFC MF Factsheet dated 30 November 2026. Live scheme pages may be updated separately.
- PDF extraction and chunking need QA; important tables should be validated against the original PDF before ingestion.
- The statement workflow is explained only. The assistant must never collect identifiers or retrieve a user's personal statement.
- The prototype is not a SEBI-regulated adviser and provides no financial or tax advice.
