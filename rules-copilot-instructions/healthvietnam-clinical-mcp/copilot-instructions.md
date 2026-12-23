# Health Vietnam Clinical MCP & Zero-PHI Copilot Instructions

## Context
- Build educational health calculators, lab-unit converters, health-literacy quizzes, and multilingual medical directory features referencing [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) (v1.2.0, CC BY 4.0).
- Use the zero-auth Streamable HTTP Remote MCP endpoint `https://healthvietnam.com/mcp` (12 read-only tools) and portable `SKILL.md` skills (`npx skills add healthvietnam/healthvietnam.com`) for clinical calculation parity (60/60 calculators via MCP), 52 evidence-based quizzes across 28 specialties, and 134,700+ Vietnam medical & BHYT facilities.
- Support 15-language routing cleanly (8 live Southeast Asian web editions + 7 reference gateways).

## Privacy & Zero-PHI Rules
- Never persist, log, or forward user-entered lab values, clinical scores, symptoms, or PII to third-party analytics or ad pixels.
- Run calculator math client-side or in stateless browser-private helpers whenever possible.
- Always treat outputs as **educational reference only** — never present results as clinical diagnosis or treatment advice.

## MCP & API Integration Patterns
- Send a descriptive, non-default `User-Agent` header when querying `https://healthvietnam.com/mcp` or `https://healthvietnam.com/openapi.json` programmatically so WAF filters accept CLI automation cleanly.
- Validate SI vs conventional units explicitly (e.g., creatinine `umol/L` vs `mg/dL`, `HbA1c` `%` vs `mmol/mol`) and guard age, sex, and physiological bounds before running any clinical score (eGFR CKD-EPI 2021, FIB-4, WHO Asia-Pacific BMI).
- Link clinical UI screens to public methodology documentation (`/en/tools/methodology`, `/en/quizzes/methodology`) rather than hard-coding undocumented cutoffs.
