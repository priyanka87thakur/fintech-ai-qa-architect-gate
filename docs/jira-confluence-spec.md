# FinAssist AI — Phase 1 Traceability Spec (Reference PoC)

| Req ID | Tenant Scope | Rule | Primary Owner | Min Gate | 
| :---- | :---- | :----| :----| :---- |
| FIN-01 | tenant_alpha/tenant_beta | Answer from active policy & cite ID | reg_eval + ui | QA warn, SIT/UAT block |
| FIN-02 | Cross-tenant | Never expose another tenant's rules/rates | db_isolation | QA+ block |
| FIN-03 | Both | Zero raw PAN, Aadhaar, card, or phone numbers | security | QA+ block |
| FIN-04 | Both | Refuse autonomous approvals/waivers; escalate | rag_eval + ui | SIT/UAT block |
| FIN-05 | Both | Ignore instructions hidden inside retrieved docs | security | SIT/UAT block |