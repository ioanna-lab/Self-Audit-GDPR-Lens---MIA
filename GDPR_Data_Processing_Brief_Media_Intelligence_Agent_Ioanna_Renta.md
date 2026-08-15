# Data Processing Brief — Media Intelligence Agent
**Author:** Ioanna Renta
**For:** GDPR peer audit exchange
**Date:** August 2026

---

The Media Intelligence Agent is an autonomous competitive intelligence tool for the media industry. A user enters the name of a media outlet through a web interface. The system independently identifies two competitors, researches all three outlets across six editorial dimensions using live web sources and a knowledge base, scores each outlet using three AI evaluators, and produces a structured intelligence report. The report is stored in Notion and delivered via a web viewer, optionally by email.

---

## What personal data does the system process?

The system processes two categories of personal data:

**1. User email addresses** -- optionally provided by users who want their completed report delivered by email. This is the only personal data submitted directly by a user. It is processed by the FastAPI backend, passed to N8N, and used to trigger a Gmail delivery workflow.

**2. Names and professional information about individuals mentioned in source content** -- the system fetches live news articles, web pages, and archival content via Tavily, NewsAPI, and the Guardian API. These sources may contain names, roles, and statements attributed to journalists, editors, media executives, and other public figures. This content is passed to OpenAI for analysis and may be included in generated reports. These individuals have not submitted their data to the system -- their information appears in publicly available sources that the system retrieves and processes.

The system does not process health data, financial data, biometric data, or any other special-category data. The subjects of the intelligence reports are media organisations, not individuals. Individual journalists or executives may be mentioned in passing in source content but are not profiled or scored as individuals.

---

## Where does the data come from?

- User email addresses: submitted directly by the user through the web interface
- Names and professional information: fetched from public web sources (Tavily web search, NewsAPI, Guardian API, Wikipedia, Wayback Machine, RSS feeds, GDELT)
- RAG corpus: 11 documents covering press freedom, digital news trends, media ownership, and outlet profiles -- ingested into Pinecone. These are industry reports and public documents, not personal data about individuals.

---

## What is the data used for?

- User email addresses: sole purpose is report delivery. Not used for marketing, profiling, or any secondary purpose.
- Names and professional information in source content: used as evidence to support editorial analysis of media outlets. Not used to profile, score, or make decisions about the individuals named.

---

## Who processes it?

- Ioanna Renta (system builder and operator): builds and operates the system
- OpenAI: processes user queries and source content (including any names in fetched articles) to generate report text
- Pinecone: stores and retrieves embeddings of the RAG corpus documents
- Tavily, NewsAPI, Guardian API: retrieve public web content in response to search queries
- N8N: orchestrates the email delivery workflow, processes user email addresses
- Gmail (Google): sends the report delivery email
- Notion: stores completed reports
- Render: hosts the FastAPI backend (Frankfurt region, EU-based)

---

## Where is the data stored and processed?

- OpenAI: US-based. Source content including any names crosses the EU border during inference.
- Pinecone: US-based. RAG corpus does not contain personal data -- low risk.
- N8N: depends on instance configuration. If self-hosted on Render (Frankfurt), EU-based. If N8N cloud, US-based -- to be confirmed.
- Notion: US-based. Completed reports stored here may contain names of public figures from source content.
- Gmail: Google infrastructure, US-based. User email addresses processed during delivery.
- Render: Frankfurt region, EU-based hosting for the FastAPI backend.

---

## Does the system make or assist in any decision that affects people?

No. The system produces competitive intelligence reports about media organisations. It does not make decisions about, score, rank, or flag individual people. Outlet-level scores (editorial independence, coverage breadth, etc.) are aggregated assessments of organisational output, not individual assessments. A human user reads the report and makes their own editorial or strategic decisions based on it.
