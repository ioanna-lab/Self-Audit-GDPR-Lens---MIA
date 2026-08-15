# GDPR Self-Audit: Media Intelligence Agent
**Author:** Ioanna Renta
**System:** Media Intelligence Agent (Ironhack Module 3 Capstone)
**Date:** August 2026
**Status:** First-pass GDPR compliance assessment

---

## Data Processing Brief

**To:** Data Protection Officer (or legal counsel)
**From:** Ioanna Renta, system builder
**Re:** Personal data flows in the Media Intelligence Agent

The Media Intelligence Agent is an autonomous competitive intelligence tool for the media industry. A user enters the name of a media outlet through a web interface. The system independently identifies two competitors, researches all three outlets across six editorial dimensions using live web sources and a knowledge base, scores each outlet using three AI evaluators, and produces a structured intelligence report. The report is stored in Notion and delivered via a web viewer, optionally by email.

**What personal data does the system process?**

The system processes two categories of personal data:

1. **User email addresses** -- optionally provided by users who want their completed report delivered by email. This is the only personal data submitted directly by a user. It is processed by the FastAPI backend, passed to N8N, and used to trigger a Gmail delivery workflow.

2. **Names and professional information about individuals mentioned in source content** -- the system fetches live news articles, web pages, and archival content via Tavily, NewsAPI, and the Guardian API. These sources may contain names, roles, and statements attributed to journalists, editors, media executives, and other public figures. This content is passed to OpenAI for analysis and may be included in generated reports. These individuals have not submitted their data to the system -- their information appears in publicly available sources that the system retrieves and processes.

The system does not process health data, financial data, biometric data, or any other special-category data. The subjects of the intelligence reports are media organisations, not individuals. Individual journalists or executives may be mentioned in passing in source content but are not profiled or scored as individuals.

**Where does the data come from?**

- User email addresses: submitted directly by the user through the web interface
- Names and professional information: fetched from public web sources (Tavily web search, NewsAPI, Guardian API, Wikipedia, Wayback Machine, RSS feeds, GDELT)
- RAG corpus: 11 documents covering press freedom, digital news trends, media ownership, and outlet profiles -- ingested into Pinecone. These are industry reports and public documents, not personal data about individuals.

**What is the data used for?**

- User email addresses: sole purpose is report delivery. Not used for marketing, profiling, or any secondary purpose.
- Names and professional information in source content: used as evidence to support editorial analysis of media outlets. Not used to profile, score, or make decisions about the individuals named.

**Who processes it?**

- Ioanna Renta (system builder and operator): builds and operates the system
- OpenAI: processes user queries and source content (including any names in fetched articles) to generate report text
- Pinecone: stores and retrieves embeddings of the RAG corpus documents
- Tavily, NewsAPI, Guardian API: retrieve public web content in response to search queries
- N8N: orchestrates the email delivery workflow, processes user email addresses
- Gmail (Google): sends the report delivery email
- Notion: stores completed reports
- Render: hosts the FastAPI backend

**Where is data stored and processed?**

- OpenAI: US-based. Personal data (including any names in source content passed for analysis) crosses the EU border during inference.
- Pinecone: US-based. The RAG corpus does not contain personal data -- this transfer is low-risk.
- N8N: depends on instance configuration. If self-hosted on Render (Frankfurt region), EU-based. If using N8N cloud, US-based -- to be confirmed.
- Notion: US-based. Completed reports stored in Notion may contain names of public figures mentioned in source content.
- Gmail: Google infrastructure, US-based. User email addresses processed during delivery.
- Render: Frankfurt region (EU-based hosting for the FastAPI backend).

**Does the system make or assist in any decision affecting people?**

No. The system produces competitive intelligence reports about media organisations. It does not make decisions about, score, rank, or flag individual people. Outlet-level scores (editorial independence, coverage breadth, etc.) are aggregated assessments of organisational output, not individual assessments. A human user reads the report and makes their own editorial or strategic decisions based on it.

---

## Phase 1 — Personal Data Inventory

| Data category | Source | Purpose | Retention period | Crosses EU border? |
|---|---|---|---|---|
| User email addresses | Submitted directly by user (optional) | Report delivery via Gmail | Not documented -- deleted after delivery is the intent, but not enforced technically | Yes -- Gmail (Google, US) |
| Names and professional information of public figures in fetched source content | Public web sources (Tavily, NewsAPI, Guardian API, Wikipedia, Wayback Machine, RSS, GDELT) | Evidence base for editorial analysis of media outlets | Duration of inference call only -- not stored separately; may appear in generated report stored in Notion | Yes -- OpenAI (US) for inference; Notion (US) for storage |
| User query text (outlet name entered) | Submitted directly by user | Triggering the research pipeline | Duration of pipeline run; may be retained in N8N execution logs and server/application logs | Potentially -- if N8N cloud instance used; OpenAI processes the query |

**Purpose limitation flag:**
The names and professional information of individuals appearing in fetched source content were originally published for journalistic purposes. The system uses them as evidence to support outlet-level analysis -- a different purpose from the original publication. This is a standard secondary use of publicly available information and is common in media monitoring and research tools. However it should be noted and assessed under the legitimate interests basis.

---

## Phase 2 — Role Map

| Entity | Role | Processing activity | DPA in place? |
|---|---|---|---|
| Ioanna Renta (system builder/operator) | Controller | Determines purpose and means of all processing; operates the system | N/A (self) |
| OpenAI | Processor | Processes user queries, fetched source content, and RAG retrievals to generate report text; may process names of public figures in source content | No -- OpenAI API terms include data processing provisions but a formal DPA under GDPR Article 28 has not been separately executed |
| Pinecone | Processor | Stores and retrieves vector embeddings of RAG corpus | No -- same as above; RAG corpus does not contain personal data so risk is low |
| Tavily | Processor | Retrieves public web content in response to search queries | No -- queries do not directly contain personal data; retrieved content may include names |
| NewsAPI | Processor | Retrieves news article metadata and content | No -- same position as Tavily |
| Guardian API | Processor | Retrieves Guardian articles | No -- Guardian API terms apply; no GDPR-specific DPA |
| N8N | Processor | Orchestrates email delivery workflow; processes user email addresses | No -- depends on whether self-hosted or cloud instance |
| Google (Gmail) | Processor | Sends report delivery emails; processes user email address and report content | Google Workspace terms include data processing addendum -- applicable if using a Google Workspace account; to be confirmed |
| Notion | Processor | Stores completed intelligence reports | No formal DPA -- Notion's terms include data processing provisions; to be confirmed |
| Render | Processor | Hosts FastAPI backend; may process request data in server logs | Render's terms include data processing provisions; Frankfurt region (EU) reduces transfer risk |

**International transfers:**

| Transfer | Destination | Mechanism | Risk level |
|---|---|---|---|
| Source content and queries to OpenAI | US | OpenAI API terms reference SCCs; Transfer Impact Assessment not conducted | Medium -- names of public figures processed; not special category |
| User email to Gmail | US | Google's standard contractual clauses apply if using Workspace | Low -- email address only, single purpose |
| Reports to Notion | US | Notion's terms reference SCCs; not independently verified | Low -- reports contain publicly available information |
| Embeddings to Pinecone | US | Pinecone terms reference SCCs | Low -- RAG corpus contains no personal data |

---

## Phase 3 — Lawful Basis Assessment

| Purpose | Proposed lawful basis | One-line justification | Flag for legal review? |
|---|---|---|---|
| Processing user email address for report delivery | Article 6(1)(b) -- contract (or pre-contractual steps) | The user requests a service (report delivery by email) and provides their email address specifically for that purpose; processing is necessary to perform that service | No -- straightforward |
| Processing names and professional information of public figures in fetched source content for outlet-level editorial analysis | Article 6(1)(f) -- legitimate interests | See LIA below | Yes -- secondary use of third-party published data; LIA should be reviewed by legal counsel |
| Processing user query text (outlet name) to trigger the research pipeline | Article 6(1)(b) -- contract | The user submits a query to receive a report; processing the query is necessary to deliver the service | No |
| Retention of reports in Notion containing names of public figures | Article 6(1)(f) -- legitimate interests | Retention is necessary for the system's core function (storing and retrieving reports); publicly available information about public figures in a professional capacity | Yes -- retention period undefined; needs a documented policy |

**Legitimate Interests Assessment (LIA) -- processing names of public figures in source content:**

1. **Is the interest legitimate?** Yes. The system provides media professionals with competitive intelligence about news organisations. Analysing editorial output of media outlets -- which necessarily involves referencing named journalists, editors, and executives in their professional capacity -- is a legitimate research and analytical activity. Media monitoring is a recognised industry with established legal standing.

2. **Is the processing necessary?** Yes. The system cannot assess editorial stance, coverage quality, or competitive positioning without referencing the content that outlets produce, which includes bylines and attributed statements. It would not be possible to achieve the same analytical output without processing this information.

3. **Does the individual's interest override?** For public figures acting in their professional capacity (journalists, editors, media executives), the balance favours the legitimate interest. These individuals have voluntarily entered public life in a professional role; their professional output is the subject of legitimate analysis. The system does not profile them as individuals, does not combine professional data with personal data, and does not use their information for any purpose unrelated to outlet-level analysis. The privacy impact is low.

**Conclusion:** LIA supports the legitimate interests basis for this processing activity. Legal review recommended before commercial deployment.

---

## Phase 4 — Risk and Rights Analysis

**Special category data (Article 9):**
No special-category data is deliberately processed by the system. The RAG corpus documents and fetched source content do not contain health, biometric, political opinion, religious, or sexual orientation data as their subject matter. However, news articles retrieved by the system may incidentally contain references to individuals' political affiliations, union memberships, or other sensitive attributes -- for example, an article about a journalist's coverage of a political party. These references are not the target of analysis and are not extracted or stored as structured data. The risk of special-category data appearing in fetched content is low but not zero. The system does not apply any filter to exclude such references from the evidence passed to OpenAI. This is a residual risk worth noting.

**Automated decision-making (Article 22):**
The system does not make decisions with legal or similarly significant effects on individuals. Outlet-level scores (editorial independence, coverage breadth, etc.) are assessments of organisational output, not of individual people. No individual is scored, ranked, flagged, or subject to any automated decision. The human user reads the report and makes their own decisions. Article 22 does not apply.

**DPIA trigger:**
Applying the EDPB's nine criteria:

1. Evaluation or scoring of people -- No. Outlets are scored, not individuals.
2. Automated decision-making with significant effects -- No.
3. Systematic monitoring -- No. The system responds to individual queries; it does not continuously monitor individuals.
4. Special-category data -- No deliberate processing; low incidental risk (see above).
5. Large-scale data processing -- No. The system processes one query at a time for individual professional users.
6. Matching or combining datasets -- Partially. The system combines fetched source content with RAG corpus knowledge. Neither dataset contains personal data as its primary content.
7. Data concerning vulnerable people -- No.
8. Innovative technology -- Yes. The system uses large language models and RAG in a novel analytical pipeline.
9. Cross-border transfer preventing rights exercise -- Potentially. OpenAI and Notion are US-based; data subject rights requests would need to be routed through these vendors.

**DPIA conclusion:** Two criteria are met (innovative technology; cross-border transfer). The EDPB guidance suggests a DPIA is generally required when two or more criteria apply. However, given the low volume of personal data processed, the absence of special-category data, and the non-consequential nature of the system's outputs, the DPIA threshold is borderline. Legal counsel should advise on whether a full DPIA is required or whether a lighter-touch privacy impact assessment is sufficient for the current deployment scale.

**Data subject rights friction:**

- **Right of access (Article 15):** A user could request access to their email address and any data held about them. Given the minimal personal data processed, this is straightforward to fulfil. The main friction point is that N8N execution logs and server logs may retain query data without a clear retrieval mechanism. This needs to be audited.
- **Right to erasure (Article 17):** A user can request deletion of their email address. If email addresses are not retained after delivery (the intended policy), erasure is automatic. The gap is that this policy is not technically enforced -- manual verification required. For names of public figures in generated reports stored in Notion, erasure is not a realistic data subject right (these are public figures in their professional capacity; Article 17 exemptions for journalistic and research purposes likely apply).
- **Right to object to profiling (Article 21):** Not applicable -- the system does not profile individuals.

---

## Phase 5 — Law Stacking Check

**AI Act cross-check:**
The Media Intelligence Agent is classified as limited risk / transparency under the EU AI Act (revised after peer audit debrief with David Gill, August 2026). The AI Act adds Article 50(4) obligations -- AI-generated content must carry a clear label -- which GDPR does not require. These have been implemented: a visible banner in `generator.py`, a methodology notice in `template.py`, and machine-readable meta tags in `index.html`. The AI Act does not add any data governance obligations beyond what GDPR already requires for this system.

**ePrivacy check:**
The web interface at `src/web/index.html` does not appear to use analytics cookies, tracking pixels, or advertising technologies. Session management is handled server-side by FastAPI. If any cookies are set by the Render hosting environment or by embedded third-party scripts (Google Fonts is loaded from an external CDN), ePrivacy obligations may apply. Google Fonts loaded via CDN transfers the user's IP address to Google -- this is a minor ePrivacy consideration. A cookie audit of the live deployment is recommended. No consent banner is currently implemented; if any non-essential cookies or tracking are present, one is required.

**Data Act check:**
Not applicable. The system does not involve connected IoT products, connected product data, or cloud switching in the Data Act sense.

---

## Phase 6 — Compliance Memo

**To:** Data Protection Officer / Legal Counsel
**From:** Ioanna Renta, system builder
**Re:** GDPR Compliance Assessment — Media Intelligence Agent
**Date:** August 2026
**Classification:** Confidential — advisory only, not a legal opinion

---

**Bottom line: Proceed with conditions.**

The Media Intelligence Agent processes minimal personal data, makes no consequential decisions about individuals, and has a clear and limited processing purpose. There is a viable path to GDPR compliance. However, three gaps must be addressed before the system is made available to users beyond the current course context.

**Top three actions, in sequence:**

**1. Document and technically enforce the email address retention policy (immediate).**
User email addresses are collected to deliver reports and should be deleted immediately after delivery. This is the intent but it is not technically enforced -- email addresses may persist in N8N execution logs, Gmail sent items, and server logs. Audit each layer, implement automated deletion where possible, and document the retention policy formally. This is the highest-priority action because it is the clearest personal data processing activity in the system and the easiest to close.

**2. Execute Data Processing Agreements with key vendors before any external user deployment.**
OpenAI, Notion, N8N (if cloud-hosted), and Gmail all process personal data on behalf of the system operator. A DPA under GDPR Article 28 is legally required for each processor relationship. OpenAI and Google publish data processing addenda -- review and formally accept them. Confirm whether N8N is self-hosted (lower risk) or cloud-hosted (DPA required). This must be completed before the system is made available to users outside the course.

**3. Conduct a cookie and tracking audit of the live deployment.**
The web interface loads Google Fonts from an external CDN, which transfers the user's IP address to Google. If any additional cookies or tracking technologies are present in the Render hosting environment, ePrivacy obligations apply. Audit the live deployment, remove non-essential tracking, and implement a cookie notice if required. This is a minor but non-trivial point -- an unnoticed analytics script from the hosting environment is a common compliance gap.

**Residual risks (even if all conditions are met):**

First, the OpenAI inference risk. Every research pipeline run passes fetched source content -- which may incidentally contain names and professional information of individuals -- to OpenAI for analysis. OpenAI's data processing addendum covers this, but a Transfer Impact Assessment for the US transfer has not been conducted. If the TIA reveals an unacceptable risk, the transfer cannot proceed without additional safeguards. This risk cannot be eliminated by contract alone.

Second, the N8N execution log risk. N8N retains historical workflow executions which may include user query text and email addresses. The retention period depends on the N8N instance configuration and has not been audited. Until this is confirmed and a retention limit set, there is an unquantified personal data retention risk.

Third, the incidental special-category data risk. News articles fetched by the system may incidentally contain references to individuals' political affiliations, health, or other sensitive attributes. These references are passed to OpenAI and may appear in generated reports. No filter currently removes such references from the evidence pipeline. The risk is low given the subject matter (media outlet analysis) but cannot be eliminated entirely.

**What this memo is not:** This is a first-pass GDPR compliance assessment for planning purposes. It is not a legal opinion, a formal DPIA, or a certification. Before the system is deployed commercially or made available to external users, the organisation should seek independent legal advice on the points flagged above, particularly the lawful basis for processing public figures' professional information, the TIA for OpenAI data transfers, and the DPIA threshold question.

---

## Reinforce — Accountability Principle

A regulator conducting an audit could ask for the following documentation. Current status against each:

| Document | Required for | Currently exists? |
|---|---|---|
| Records of processing activities (Article 30) | All controllers processing personal data | No -- not formally documented. This audit is a starting point but does not constitute an Article 30 record. |
| Data Processing Agreements (Article 28) | Every controller/processor relationship | No -- DPAs with OpenAI, Notion, N8N, Gmail not formally executed beyond vendor standard terms |
| Legitimate Interests Assessment | Legitimate interests basis for processing public figures' professional information | No -- articulated in this audit but not formally documented as a standalone LIA |
| Privacy notice / information to data subjects (Article 13) | Users submitting email addresses | No -- only a one-line notice added to the email input field during self-audit remediation; no full Article 13 notice |
| Retention schedule | All personal data categories | No -- intent documented (email deleted after delivery) but not enforced or formally recorded |
| DPIA or privacy impact assessment | Borderline DPIA threshold (2 EDPB criteria met) | No |
| Cookie audit and consent mechanism documentation | ePrivacy compliance | No |
| Transfer Impact Assessment | OpenAI and other US transfers | No |

**Accountability gap summary:** Of eight documents a regulator could request, zero currently exist in formal form. The system has good design intent but no compliance documentation. This is the most significant gap for any production deployment.

**TBD flag -- legal review preparation:**
The most uncertain legal question is the lawful basis for processing names and professional information of public figures in fetched source content. To make a legal review efficient, the following information should be prepared in advance:

- A list of the data sources the system queries (Tavily, NewsAPI, Guardian API, Wikipedia, Wayback Machine, RSS, GDELT)
- A description of what types of personal information typically appear in fetched content (bylines, attributed quotes, named executives)
- Confirmation that the system does not store this information as structured personal data -- it appears in free-text report content only
- The LIA above as a starting position for counsel to review
- Confirmation of the intended user base (media professionals, researchers -- not general public)

---

## Stretch — Data Protection by Design Checklist

**Highest-risk processing activity:** Passing fetched source content (including names of public figures) to OpenAI for analysis -- a cross-border transfer to a US processor involving publicly available personal data.

| Design principle | Current state | Pass / Fail / Unknown |
|---|---|---|
| **Data minimisation:** only the minimum necessary data is collected | The system fetches full article content including bylines and attributed quotes. It does not filter out personal names before passing content to OpenAI. A minimisation approach would strip or pseudonymise names not relevant to outlet-level analysis. | Fail -- names are passed to OpenAI without minimisation |
| **Purpose binding:** data is technically restricted to the stated purpose | OpenAI API terms prohibit use of API inputs for model training by default. However, there is no technical control preventing OpenAI from accessing the content for other purposes -- reliance is entirely on contractual terms. | Fail -- purpose binding is contractual only, not technical |
| **Access controls:** access limited to those who need it | The FastAPI backend requires no authentication for report generation in the current course deployment. Any user who finds the URL can submit a query. For production, access controls (API key, user authentication) would be required. | Fail -- no access controls in current deployment |
| **Retention enforcement:** automated deletion or anonymisation in place | Email addresses: intended to be deleted after delivery but not technically enforced. N8N execution logs: retained per instance settings, not audited. Generated reports in Notion: retained indefinitely with no deletion policy. | Fail -- no automated retention enforcement for any data category |
| **Subject rights workflow:** system can support access or erasure request within 30 days | For user email addresses: possible manually if logs are audited. For names in generated reports: Notion search would be required; no workflow defined. No formal process exists. | Fail -- no subject rights workflow defined or tested |
| **Incident response:** breach detection and 72-hour notification process documented | No incident response plan exists. No breach detection mechanism is in place. | Fail -- not implemented |

**What would need to change:**

Data minimisation: implement a post-fetch processing step that strips or replaces personal names in source content before passing to OpenAI, where those names are not necessary for outlet-level analysis. This is technically feasible with a named entity recognition step but would require testing to confirm it does not degrade report quality.

Access controls: add API key authentication to the FastAPI `/report` endpoint before any production deployment. User authentication (login) would be required for a multi-user deployment.

Retention enforcement: implement a post-delivery deletion script for email addresses; set N8N execution log retention to 7 days; implement a Notion report archival and deletion policy (e.g., reports deleted after 90 days unless user explicitly saves them).

Subject rights workflow and incident response: draft a one-page procedure for each before production deployment. Neither requires significant engineering -- they are operational procedures, not technical changes.
