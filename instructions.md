# Brilliant model, blocked procurement

> **How you'll submit this lab**
>
> This repo is your lab. Fork it, do the work described below in your fork, then open a pull
> request back into this repository. An AI reviewer will check your PR against `rubric.md` and
> leave feedback directly on the PR. See `README.md` for the full workflow.

## Learning Goal

You will build one Implementation Strategies workflow path and prove data moves from input to output correctly.

## Working Context

This lab turns a manual handoff into a small automated workflow.
You define one input, one transformation, and one output a reviewer can inspect.
Avoid broad automation. Prove the critical path first.

## Proof of Learning

Submit one `lab_proof.md` with the workflow export or configuration, one execution trace, one input payload, and one output record.

## Pseudocode

```text
INPUT: source event, message, ticket, or payload
DECIDE: required fields, routing rule, and destination
BUILD: trigger -> transform -> action
VERIFY: inspect one successful run and output artifact
EXPLAIN: justify the mapping and operational risk
```

## Prompt Discipline

Use AI for review, debugging, or critique. Do not ask it to produce the final artifact or final answer.

```text
Role: Workflow reviewer
Task: Challenge my event-flow plan before I build or submit.
Inputs: trigger, sample payload, destination schema, and proof plan.
Constraints: Do not build the workflow for me. Find brittle mappings and missing checks.
Output format: three workflow risks, two trace checks, and one simplification.
Verification: Name the execution evidence that proves the workflow ran.
```

## Build

## Step-by-Step Instructions

### Step 1: Research Case Studies

Do: Find 3-5 documented case studies of successful AI agent implementations.

Do:
1. **Search for case studies** in these areas:
   - Company blogs (OpenAI, Anthropic, LangChain, etc.)
   - Tech publications (articles about AI implementations)
   - Industry reports (AI adoption studies)
   - Conference talks (recordings or transcripts)
   - GitHub repositories with case studies

2. **Look for case studies that include:**
   - What problem they solved
   - What technology they used
   - How they implemented it (phases, timeline)
   - What challenges they faced
   - What results they achieved
   - Lessons learned

3. **Document each case study:**
   - **Company/Organization:** Name of the organization
   - **Use Case:** What problem did they solve?
   - **Technology:** What tools/frameworks did they use?
   - **Implementation Approach:** How did they roll it out?
   - **Challenges:** What problems did they encounter?
   - **Results:** What outcomes did they achieve?
   - **Key Learnings:** What can we learn from this?

**Example case study template:**
```markdown
## Case Study 1: [Company Name]

**Use Case:** [Brief description]
**Technology:** [RAG, LangChain, etc.]
**Implementation:**
- Phase 1: [What they did first]
- Phase 2: [Next steps]
- Timeline: [How long it took]

**Challenges:**
- [Challenge 1 and how they solved it]
- [Challenge 2 and how they solved it]

**Results:**
- [Measurable outcome 1]
- [Measurable outcome 2]

**Key Learnings:**
- [Insight 1]
- [Insight 2]
```

---

### Step 2: Analyze Patterns

Do: Identify common patterns across the case studies.

Do:
1. **Compare the case studies** and look for:
   - **Common implementation phases:** Did they all start with a pilot? Proof of concept?
   - **Similar challenges:** What problems appeared in multiple cases?
   - **Success factors:** What did successful implementations have in common?
   - **Technology choices:** What patterns in tool selection?
   - **Timeline patterns:** How long did implementations take?

2. **Categorize findings:**
   - **Implementation Phases:** What stages did successful projects go through?
   - **Stakeholder Engagement:** How did they get buy-in?
   - **Technical Approach:** What architectural patterns worked?
   - **Change Management:** How did they handle adoption?
   - **Risk Mitigation:** How did they handle failures?

3. **Identify anti-patterns:**
   - What approaches didn't work?
   - What mistakes were repeated?
   - What should be avoided?

---

### Step 3: Extract Best Practices

Do: Synthesize best practices from your research.

Do:
1. **Create a best practices list** organized by category:

**Planning & Scoping:**
- [Best practice 1 from research]
- [Best practice 2 from research]

**Technology Selection:**
- [Best practice 1]
- [Best practice 2]

**Implementation Phases:**
- [Best practice 1]
- [Best practice 2]

**Stakeholder Management:**
- [Best practice 1]
- [Best practice 2]

**Change Management:**
- [Best practice 1]
- [Best practice 2]

**Risk Mitigation:**
- [Best practice 1]
- [Best practice 2]

2. **For each best practice, note:**
   - Which case studies demonstrated it
   - Why it was effective
   - When to apply it

---

### Step 4: Design Implementation Strategy Framework

Do: Create a reusable framework based on your research.

Do:
1. **Design a framework** that others can use to plan implementations:

**Framework Structure:**
- **Phase 1: Proof of Concept** (Actions to take, why, how long)
- **Phase 2: Pilot Program** (Actions to take, why, how long)
- **Phase 3: Limited Rollout** (Actions to take, why, how long)
- **Phase 4: Full Deployment** (Actions to take, why, how long)

**For each phase, include:**
- Objectives
- Activities
- Verification criteria
- Risks and mitigation
- Stakeholder engagement
- Timeline estimates

2. **Create a checklist** of critical success factors:
   - [ ] Factor 1 (from research)
   - [ ] Factor 2 (from research)
   - [ ] Factor 3 (from research)

3. **Document common pitfalls** to avoid:
   - Pitfall 1: [Description and how to avoid]
   - Pitfall 2: [Description and how to avoid]

---

### Step 5: Document Your Findings

Do: Create a comprehensive document summarizing your research and framework.

Do:
1. **Create a research summary document** with:

**Section 1: Case Studies Summary**
- Brief overview of each case study
- Key details from each

**Section 2: Pattern Analysis**
- Common implementation phases
- Recurring challenges
- Success factors
- Technology patterns

**Section 3: Best Practices**
- Organized by category
- Evidence from case studies
- When to apply each practice

**Section 4: Implementation Framework**
- Phased approach
- Activities for each phase
- Verification criteria
- Timeline estimates

**Section 5: Key Insights**
- Most important learnings
- Surprising findings
- Recommendations

**Section 6: Anti-Patterns**
- What to avoid
- Common mistakes
- Red flags

2. **Use this template:**

```markdown
# AI Agent Implementation Strategies - Research Summary

## 1. Case Studies Reviewed
[Summary of each case study]

## 2. Common Patterns Identified
[Patterns across case studies]

## 3. Best Practices
[Organized best practices]

## 4. Implementation Framework
[Your designed framework]

## 5. Key Insights
[Most important learnings]

## 6. Anti-Patterns to Avoid
[What not to do]
```

---

## Submission Guidelines


## Extension Activities (Optional)

1. **Compare success vs failure:**
   - Research failed implementations
   - Compare with successful ones
   - Identify what made the difference

2. **Industry-specific analysis:**
   - Focus on case studies from one industry
   - Identify industry-specific patterns
   - Create industry-specific framework

3. **Technology-specific patterns:**
   - Compare RAG implementations vs agent implementations
   - Identify when each approach succeeds
   - Create technology selection guide

4. **Timeline analysis:**
   - Analyze how long implementations took
   - Identify factors that affected timeline
   - Create timeline estimation framework

5. **Cost-benefit analysis:**
   - Research ROI from case studies
   - Identify cost factors
   - Create cost estimation framework

---

## Resources

**Case Study Sources:**
- [OpenAI Customer Stories](https://openai.com/customer-stories)
- [Anthropic Case Studies](https://www.anthropic.com/case-studies)
- [LangChain Production Examples](https://docs.langchain.com/use_cases/)
- [n8n Customer Stories](https://n8n.io/customers/)
- [Google Cloud AI Case Studies](https://cloud.google.com/ai)
- [AWS AI/ML Customer Stories](https://aws.amazon.com/machine-learning/customer-stories/)

**Research Tools:**
- Google Scholar for academic case studies
- Industry publications (TechCrunch, VentureBeat)
- Conference proceedings (NeurIPS, ICML, industry conferences)
- Company engineering blogs

**Framework References:**
- [Change Management Models](https://www.prosci.com/methodology/adkar-model)
- [Agile Implementation](https://www.atlassian.com/agile)
- [Phased Rollout Strategies](https://www.productplan.com/glossary/phased-rollout/)

---

## Troubleshooting

**Issue:** Can't find enough case studies
- **Solution:** Look beyond official company pages - check tech blogs, conference talks, GitHub repos, LinkedIn posts, industry reports, academic papers

**Issue:** Case studies lack implementation details
- **Solution:** Focus on what information is available, make reasonable inferences, note what's missing, supplement with multiple sources

**Issue:** Patterns not clear across case studies
- **Solution:** That's okay - not all implementations follow the same pattern, focus on what's common, note variations, document both common and unique approaches

**Issue:** Framework feels too generic
- **Solution:** Add specific examples from case studies, include industry-specific variations, create multiple framework versions for different contexts

**Issue:** Hard to distinguish best practices from marketing
- **Solution:** Look for measurable results, check for independent validation, compare multiple sources, focus on implementation details rather than outcomes claims

## Verify

The reviewer can inspect one run trace and see the observable output in the destination.

## Explain

What is the first failure mode you would monitor if this workflow ran daily?

## Submission Sanity Check

Before you submit:
- Keep only files for this lab.
- Name files clearly.
- Remove secrets, API keys, tokens, and unrelated data.
- Make `lab_proof.md` the entry point for the reviewer.

## Optional Stretch

- Add one operational control: retry handling, error notification, duplicate detection, audit logging, or a second route.
- Create a small UI with vibecoding only if it safely submits or previews the workflow input. Deploy only if no credentials are exposed.
