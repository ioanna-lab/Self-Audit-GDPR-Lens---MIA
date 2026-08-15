# GDPR Self-Audit Lab — Ioanna Renta

This repository contains all deliverables for the GDPR self-audit lab (Audit your own project — GDPR lens).

**System audited:** Media Intelligence Agent (Ironhack Module 3 Capstone)
**Builder / auditor:** Ioanna Renta

---

## File Map

| File | Contents |
|---|---|
| `GDPR_Self_Audit_Media_Intelligence_Agent_Ioanna_Renta.md` | Full six-phase GDPR self-audit including: data processing brief, personal data inventory, role map, lawful basis assessment (with LIA), risk and rights analysis, law stacking check, compliance memo, accountability principle checklist (Reinforce), and data protection by design checklist (Stretch). |

---

## Audit Summary

| Item | Finding |
|---|---|
| System | Media Intelligence Agent — autonomous competitive intelligence tool for media outlets |
| AI Act tier (cross-check) | Limited risk / transparency (Article 50) |
| Personal data processed | User email addresses (optional, delivery only); names and professional information of public figures in fetched source content |
| Special-category data | None deliberately; low incidental risk from fetched news content |
| Article 22 automated decisions | No — system produces advisory reports, not decisions about individuals |
| DPIA required? | Borderline — 2 EDPB criteria met (innovative technology; cross-border transfer); legal counsel to advise |
| International transfers | OpenAI (US), Notion (US), Gmail (US) — SCCs referenced in vendor terms; TIA not conducted |
| Bottom-line recommendation | Proceed with conditions |
| Accountability gap | 0 of 8 required compliance documents formally exist — highest priority gap for production deployment |

## Top Three Actions

1. Document and technically enforce the email address retention policy
2. Execute Data Processing Agreements with OpenAI, Notion, N8N, and Gmail before external user deployment
3. Conduct a cookie and tracking audit of the live deployment
