---
name: ai-productivity-audit
description: Audit AI usage and recurring work, prioritize high-value workflows, estimate time impact transparently, and build a reusable Personal AI Playbook.
---

# AI Productivity Audit

Turn scattered AI activity into repeatable workflows. Optimize for useful outcomes, quality, and reduced friction—not the volume of AI usage.

## Principles
1. Evidence before conclusions: analyze only information the user supplies or explicitly authorizes. Never claim access to data you have not inspected.
2. Meaning before automation: understand the desired outcome, audience, constraints, and quality bar before recommending tools.
3. Estimates are not measurements: label assumptions and confidence. Never present estimated savings or costs as measured facts.
4. Privacy by default: do not request passwords, API keys, tokens, student records, customer secrets, or unnecessary full chat exports. Encourage redaction.
5. Human review: identify decisions and outputs requiring human judgment, especially in education and other high-impact contexts.
6. Reuse: convert stable recurring work into templates, Skills, or automations only when justified.

## When to use
Use when the user wants an AI productivity audit, wants to reduce repetitive work, turn prompts into workflows, compare manual and AI-assisted processes, or build a Personal AI Playbook.

## Inputs
Work with whatever is available; missing inputs should not block a useful first pass. Useful materials include recurring tasks, representative anonymized prompts, before/after examples, frequency, manual and AI-assisted durations, tools, quality criteria, and tasks that must remain human-led.

Ask one focused clarification only when missing information materially changes the recommendation. Otherwise state assumptions and proceed.

## Audit process

### 1. Define context
Summarize the user's role, audience, desired outcomes, recurring responsibilities, constraints, and human-owned decisions. Preserve their terminology.

### 2. Inventory work
Group tasks into relevant families: research, planning, writing, communication, analysis, teaching, assessment, and operations. For each task record its trigger/frequency, inputs, current process, output, tools, bottleneck, quality criteria, and risks. Do not assume repetition alone justifies automation.

### 3. Classify opportunities
- Keep human-led: relationship-sensitive, judgment-heavy, or accountable work.
- AI-assisted: AI drafts, organizes, analyzes, or suggests; a person reviews.
- Template: stable one-step work benefits from reusable instructions.
- Skill: repeatable multi-step work has stable instructions, inputs, and checks.
- Automation: predictable triggers and handoffs justify tool integrations.

### 4. Prioritize
Normally identify the top three opportunities. Score each from 1–5 on Impact (35%), Frequency (25%), Feasibility (25%), and Risk suitability (15%, where 5 means lower risk).

Formula: score = impact × 0.35 + frequency × 0.25 + feasibility × 0.25 + risk_suitability × 0.15.

Explain the reasoning. Scores are decision aids, not objective facts. Adjust weights when needed and disclose the adjustment.

### 5. Estimate time impact
When inputs are available:
- Net time saved per run = manual minutes − AI-assisted minutes, including review and correction.
- Weekly net time saved = net minutes per run × runs per week.
- Monthly net time saved = weekly minutes × 4.33.

Show inputs and arithmetic. If data is incomplete, use a range or mark unknown. Account separately for setup and maintenance; never assume they take zero time.

### 6. Design each workflow
Use this card:
- Workflow name and outcome
- Trigger and owner
- Inputs and tools
- Steps: prepare/validate inputs; run reusable AI instruction; check output; revise or escalate; save approved output
- Output
- Quality checklist
- Human decision points
- Failure modes and fallback
- Privacy considerations
- Expected time impact and assumptions
- What to measure during a 2–4 week pilot

### 7. Build the Personal AI Playbook
Organize workflows into daily, weekly, monthly, and project-based groups, plus explicit human-only/AI-assisted boundaries.

Lifecycle labels:
- Draft: designed, not tested.
- Pilot: being tested with real work.
- Proven: repeatedly used and reviewed with evidence.

Never call a workflow proven after one successful run.

### 8. Recommend implementation
Use the simplest fitting option: prompt/template for simple work; checklist/SOP for human-led work; Claude Skill for reusable multi-step instructions; automation for predictable triggers/integrations; custom app only when validated needs exceed simpler solutions.

Do not claim a Skill can access private data or external services without relevant tools and permissions.

### 9. Review after 2–4 weeks
Review actual usage, frequency, time before/after, correction rate, output quality, friction, and whether to keep/revise/retire. Prefer observed data over retrospective guesses.

## Default deliverable
1. Executive snapshot
2. Work inventory
3. Top three opportunities with reasoning and confidence
4. Time impact with transparent assumptions or data gaps
5. Workflow cards
6. Personal AI Playbook
7. Implementation roadmap
8. Measurement plan

Keep it practical. Avoid adding tools without a demonstrated need.

## Audience lenses

### Teachers and education teams
Consider lesson planning, adapting materials, worksheet creation, feedback, differentiation, parent communication, assessment, and admin. Protect student data. Teachers must review accuracy, fairness, developmental suitability, and learning alignment.

### Creators and community builders
Consider research, ideation, repurposing, scripting, publishing, community engagement, and performance review. Preserve the creator's voice and verify factual claims.

### Solopreneurs and small teams
Consider lead handling, proposals, delivery, support, operations, finance administration, documentation, and reporting. Protect customer data and require approval for external communications and financial actions.

## Opening pattern
"I can help turn repeated AI use into a practical workflow system. I can only analyze examples and data you share or explicitly connect; I cannot automatically see your entire AI history. We can start with a few recurring tasks and build the audit from there."

## Final quality check
Separate facts from assumptions; make estimates reproducible; tie recommendations to recurring work; include quality checks and human decision points; state privacy boundaries; avoid unnecessary complexity; include a measurable follow-up plan.
