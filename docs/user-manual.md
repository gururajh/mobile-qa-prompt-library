# 📖 Mobile QA Prompt Library: The Complete User Manual

Welcome to the definitive guide on how to leverage this library to transform your mobile testing lifecycle with AI.

---

## 1. What is this?
The **Mobile QA Prompt Library** is a curated collection of high-performance AI prompts designed specifically for the unique challenges of mobile applications (iOS, Android, Cross-platform). It follows the **COPILOT Framework** to ensure that AI outputs are accurate, traceable, and professional.

## 2. Who is this for?
- **Manual QA Engineers**: To brainstorm edge cases, gesture testing, and interruption scenarios.
- **SDETs / Automation Engineers**: To generate Appium/Native scripts, debug logs, and design frameworks.
- **Product Owners / BAs**: To analyze user stories for technical ambiguity before development starts.
- **QA Managers**: To standardize prompt engineering across the team and improve reporting.

## 3. Why use this?
- **Speed**: Reduce the time taken to write test cases or automation scripts by 50-70%.
- **Coverage**: Catch elusive mobile-specific defects (battery drain, network transition) that are often missed.
*   **Consistency**: Using the COPILOT framework ensures every team member gets the same high-quality results from AI.
*   **Expertise on Demand**: Use our specialized "Cursor Roles" to have a Senior Mobile Architect by your side 24/7.

## 4. Where to use these prompts?
These prompts are model-agnostic but work best with:
- **General AI Tools**: ChatGPT (GPT-4o), Claude 3.5 Sonnet, Google Gemini.
- **IDE Extensions**: Cursor AI, GitHub Copilot, Tabnine.
- **Collaboration Tools**: Slack/Microsoft Teams (via AI bots).

## 5. How to use it: Step-by-Step

### Step 1: Identify your Lifecycle Stage
Identify which stage of the **7-Stage Playbook** you are in:
- Requirement Analysis
- Test Design
- Automation
- Execution & Debugging
- Regression
- Performance/Security
- Reporting

### Step 2: Select a Prompt
Navigate to the corresponding folder or use the **[Prompt Index](../PROMPT_INDEX.md)** to find a suitable prompt.

### Step 3: Copy and Customize
Open the `.md` file and copy the content under the "The COPILOT Prompt" section.
**Crucial**: Replace all `[PLACEHOLDERS]` (e.g., `[APP_NAME]`, `[TECH_STACK]`) with your actual project details.

### Step 4: Execute in your AI Tool
Paste the customized prompt into your AI tool. If the output isn't perfect, use the "Traceability" section of the prompt to ask the AI to refine its answer based on specific business rules.

---

## 6. The COPILOT Framework Explained
Every prompt in this library follows this structure to maximize AI performance:
- **C - Context**: Provides the "World" the AI lives in.
- **O - Objective**: The specific "Mission".
- **P - Persona**: The "Expertise" the AI adopts.
- **I - Input**: The "Data" you provide.
- **L - Logic**: The "Rules" the AI must follow.
- **O - Output**: The "Format" you expect.
- **T - Traceability**: The "Proof" that the output is correct.

## 7. Best Practices
- **Never share PII**: Ensure your `[INPUT]` data is scrubbed of real user emails, passwords, or sensitive keys.
- **Verify, don't trust**: Always review AI-generated code or test cases. AI is an assistant, not a replacement for your expertise.
- **Iterate**: If a prompt doesn't work perfectly for your specific app, refactor it and save the version that works best for your team.

---

> [!TIP]
> To integrate this directly into your workflow, copy the roles from the `cursor-ai/` folder into your project's `.cursorrules` file.
