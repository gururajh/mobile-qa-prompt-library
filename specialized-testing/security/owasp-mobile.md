# OWASP Mobile Top 10 Security Validation

## Description
Ensure your app is secure by validating it against the industry-standard OWASP Mobile Top 10 risks. This prompt generates a security-focused audit checklist.

## Difficulty: Hard
## Tags: #security #owasp #mobile #audit

---

## The Prompt

> **Role**: Mobile Security Auditor
>
> **Task**: Generate a security audit checklist based on the OWASP Mobile Top 10.
>
> **Context**:
> - **App Name**: [APP_NAME]
> - **Platform**: [Android / iOS]
> - **Sensitivity**: [High - Financial / Low - Informational]
>
> **Instructions**:
> For each of the OWASP Mobile Top 10 categories, provide:
> 1. **Risk Summary**: A brief explanation of the risk.
> 2. **Mobile Specific Scenarios**: How this risk manifests on the chosen platform (e.g., Insecure Data Storage in Keychain/Keystore).
> 3. **Manual Verification Steps**: How a QA can manually verify the vulnerability.
> 4. **Automated Check Suggestions**: Tools or scripts that can help detect this risk.
>
> **Output Format**: Structured report template.

---

## Tips for Success
- Use this during the "Security Sprint" or before a major release.
- Mention if the app handles **PII (Personally Identifiable Information)** or financial data.
