# Prompt Governance: Managing Prompts as Code

To scale AI-driven testing across a team, prompts must be managed with the same rigor as production code. This guide outlines the governance model for the Mobile QA Prompt Library.

## 1. The "Prompts as Code" (PaC) Model
- **Version Control**: Every change to a prompt should be tracked via Git.
- **Peer Review**: New prompts or refactors must undergo a PR review to ensure they follow the **COPILOT Framework**.
- **Linting**: Ensure prompts are free of ambiguity, use standardized placeholders (e.g., `[APP_NAME]`), and provide clear output formats.

## 2. Standardization with COPILOT
All prompts in this library *must* follow the COPILOT framework:
- **Context**: The background environment.
- **Objective**: The specific goal.
- **Persona**: The expert role.
- **Input**: The raw data required.
- **Logic**: The boundaries and rules.
- **Output**: The desired format.
- **Traceability**: Mapping back to business requirements.

## 3. Feedback Loops
- **Prompt Rating**: Team members should add a comment to the PR or a "Review" section in the prompt file about the success rate of the prompt.
- **Refactoring**: If a prompt consistently fails to provide high-quality output on a newer model (e.g., moving from GPT-4 to GPT-4o), it must be scheduled for a refactor.

## 4. Ownership
- **Lead Prompt Engineer**: Responsible for the template and core documentation.
- **Domain Experts**: Manual testers own the `manual-qa/` prompts, while SDETs own the `automation-qa/` prompts.

---

> [!IMPORTANT]
> A prompt that is not tested and reviewed is a risk. Always validate prompt outputs against known truths before trusting them for release sign-off.
