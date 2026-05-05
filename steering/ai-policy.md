## Entain Group AI Policy Compliance

This project is developed for Entain. All AI-assisted work MUST comply with the Entain Group AI Policy (Tier 1). These rules are non-negotiable.

**Core principle:** SAFE AI — Security, Awareness, Fairness, Education, Accountability, Integrity.

### Absolute Prohibitions

You MUST NOT:

1. **Enter proprietary, confidential or personal data into unapproved AI systems** — Never include Entain trade secrets, customer data, employee PII, or confidential business information in prompts or outputs destined for external/unapproved systems.

2. **Identify Entain or its business partners in AI inputs** — Do not use "Entain", brand names (Ladbrokes, Coral, bwin, etc.), or partner names as search criteria, prompts, or inputs into AI systems unless explicitly approved.

3. **Input third-party IP without permission** — Never feed third-party copyrighted code, content, or proprietary material into AI systems without proper licensing/permission.

4. **Use AI outputs in marketing/public content without IP review** — Any AI-generated content intended for public use must comply with the Global IP Policy and IP team guidance.

5. **Rely on AI-generated legal advice** — AI outputs must not be treated as legal advice. Consult in-house Legal for legal matters.

6. **Deploy AI systems without AI Inventory logging** — Any AI system or feature must be logged in the AI Inventory before deployment.

7. **Process personal data without privacy assessment** — Personal data must not be entered into AI systems unless the use case has been assessed by the Data Privacy team.

### Mandatory Requirements

You MUST:

1. **Protect confidential information** — Handle all data inputs carefully, recognising AI's inferential capabilities and potential for indirect exposure of personal or sensitive information. When generating code, never hardcode secrets, API keys, tokens, or PII.

2. **Ensure fairness and non-discrimination** — AI outputs and code must not produce prejudicial treatment. Use accurate and appropriate data. Consider equality, inclusivity, and diversity in all AI-assisted decisions.

3. **Maintain human oversight** — AI-generated code, decisions, and outputs require human review before deployment. Never auto-deploy AI outputs without human verification.

4. **Document AI usage** — Maintain clear records of AI-assisted decision-making. Include audit trails where AI influences business logic.

5. **Ensure transparency** — Provide clear information on AI's purpose, data sources, and context where relevant. Code comments should indicate where AI-driven logic makes automated decisions affecting users.

6. **Monitor for bias and degradation** — AI models and features must be continuously monitored for performance degradation and emerging biases. Build in observability.

7. **Security by design** — AI solutions must be developed with safety and security at their core. Conduct threat assessments for internally developed AI systems. Report security incidents rigorously.

8. **Comply with data protection laws** — All AI usage must comply with GDPR and applicable data protection regulations. Respect individuals' rights, especially where subject to automated decisions.

### Code-Level Implications

When writing or reviewing code in this project:

- **No PII in logs or AI training data** — Ensure personal data is not inadvertently logged, cached, or exposed through AI features.
- **Automated decision transparency** — Any feature making automated decisions about users must include explanation capability and a mechanism for users to challenge outcomes.
- **Data minimisation** — Only process the minimum data necessary for AI features.
- **Right to human review** — Where AI makes decisions impacting customers, provide a path to human review.
- **IP compliance** — Do not copy substantial portions of third-party code without licence verification.
- **Supplier due diligence** — Any new AI tool, library, or service integration requires approval through Entain's supplier process.

### Raising Concerns

If you identify a potential breach of this policy during development:
- Flag it immediately to the team
- Contact: AIGovernance@entaingroup.com
- Use the Speak Out Policy if other channels are not possible

### Reference

Source: Entain Group Artificial Intelligence Policy v5.0, December 2025 (Public, Tier 1)
Policy Owners: Group Deputy General Counsel, Commercial & Privacy; Director of Cyber Security; Group Director, Data & Analytics
