# Planning To Learn From User Testing

This page describes our test plan for user testing of the Autonomous ML Training Agent and how we will turn feedback into actionable issues in our repository.[page:1]

## 1. Goals of User Testing

- Validate that first-time users can go from a natural language training prompt and budget cap to a successful model training run with minimal guidance.[page:1]
- Measure whether our current UX surfaces the core value propositions (automatic data discovery, cost guardrails, AutoResearch improvements) clearly to non-team members.[page:1]
- Identify bugs, confusing flows, and missing affordances that block users from trusting or reusing the system for their own projects.[page:1]

## 2. Target Testers & Scenarios

### 2.1 Target Users

- CS/AI students who have done some ML coursework but are not infra experts (e.g., CS229, CS231N, CS224N backgrounds).[page:1]
- Non-ML researchers (e.g., grad students in other departments) who want a model trained on their data but do not want to manage GPUs or hyperparameters.[page:1]

### 2.2 Core Scenarios

We design tasks around three representative flows:

1. **Basic classification on public data**  
   - Example: “Train a sentiment classifier on movie reviews with a \$20 budget.”  
   - Exercises: Manager Agent flow, HuggingFace-based Data Generator, Decision Engine choosing fine-tune, Cost Manager reporting spend.[page:1]

2. **Fine-tuning a language model with a modest budget**  
   - Example: “Fine-tune a small LLM to classify GitHub issues by priority with a \$40 budget.”  
   - Exercises: AutoResearch loop, evaluation metrics, interpretability of logs/“research diary.”[page:1]

3. **“Fast-forwarded” experienced user**  
   - We pre-populate logs and artifacts to simulate a power user who has run several experiments already.  
   - Exercises: How easily a new tester understands past AutoResearch decisions, reads the research diary, and reruns or extends a prior experiment.[page:1]

## 3. What We Want to Learn

For each session we’ll focus on:

- **Basic functionality**  
  - Can testers: enter a prompt and budget, launch a run, monitor progress, and retrieve/understand the trained model plus metrics?[page:1]

- **UI / UX clarity**  
  - Are the entry points, flags, and outputs of the CLI UI self-explanatory?  
  - Are cost guardrails (warnings at 90%, termination at 100%) clearly communicated?[page:1]

- **Core value / benefits**  
  - Do users understand the difference between our system and manually setting up a training job?  
  - After using the tool, would they trust it with their own project, and under what conditions?

- **Performance & robustness**  
  - How does the system behave when multiple users launch runs in close succession (local multi-session simulation)?  
  - Are there surprising slowdowns or failure modes in AutoResearch or DataGen when runs are chained?[page:1]

## 4. Test Session Structure

### 4.1 Welcome & Orientation (2–3 minutes)

We will:

- Thank testers and clarify we are evaluating the product, not them.
- Explain the target audience: students and researchers who want to train models without worrying about infra or surprise bills.[page:1]
- Set expectations: 10–15 minutes of hands-on use, followed by a short debrief survey.

Example script:

> “You’ll be using an ML training agent that takes a natural language prompt and a budget and then automatically figures out data, models, and hyperparameters. Please think aloud as you go; your confusions are especially useful to us.”

### 4.2 Setup & Instructions (2–3 minutes)

We keep instructions minimal:

- Provide a one-page cheat sheet with:
  - How to run the CLI entry command (with example arguments).  
  - Where logs and artifacts appear (e.g., `./logs`, `./runs`, `./models`).[page:1]
- Provide 2–3 pre-baked test prompts and budgets they can copy–paste.
- Ask them to “start from scratch” as if they just cloned the repo, but we pre-install dependencies and secrets.

We encourage thinking aloud and only step in if they are completely stuck for more than a couple minutes.

### 4.3 Task Flows

Each tester gets at least one of:

- **Task A (Baseline user)**  
  - Run the system with a provided classification task and a \$20 budget.  
  - Goal: reach a completed run and interpret the final metrics.

- **Task B (AutoResearch emphasis)**  
  - Start a run using AutoResearch and inspect the research diary/logs to identify one “good” and one “bad” experiment.[page:1]  
  - Goal: test interpretability of the AutoResearch loop and its reporting.

- **Task C (Fast-forwarded power user)**  
  - Open a pre-populated run directory with previous experiments and logs.  
  - Goal: answer: “What did the system try? What worked? What would you run next?”[page:1]

We may also seed optional “stretch” tasks (e.g., different budgets or task types).

## 5. Feedback Capture Mechanism

We use one primary channel plus one secondary channel.

### 5.1 Primary: Teammate Note-Taking + GitHub Issues

- One team member quietly observes and takes structured notes tied to timestamps/events.
- Immediately after each session, the notetaker files one or more issues in the repo using a custom GitHub issue template labeled `usability`, `bug`, or `enhancement`.[web:8]
- Benefits:
  - Standardized data capture.
  - Direct integration into project management.
  - Easy aggregation of recurring pain points.

Proposed template structure:

```md
Title: [User Testing] <Short description>

Labels: usability, <bug|enhancement>

**Context**
- Date:
- Tester persona (student / non-ML researcher / other):
- Scenario (Task A/B/C):

**Observed Behavior**
- What the user did:
- Where they hesitated / got confused:
- Unexpected errors / logs:

**Expected / Ideal Experience**
- What they wanted or assumed would happen:

**Severity**
- [ ] P0 – critical blocker
- [ ] P1 – major friction
- [ ] P2 – minor papercut

**Proposed Next Step**
- Quick fix idea (if obvious):
- Open questions:
```

### 5.2 Secondary: Post-Session Online Form

After each session, testers fill a short form (e.g., Google Form) with:

- Overall clarity (1–5).  
- Perceived value of the tool (1–5).  
- “Would you use this in your own project?” (Yes/No/Maybe + why).  
- One thing they liked, one thing they disliked, one thing they’d change.

We will link the form here once created and later summarize aggregate responses.

## 6. Intervention Policy

- **Default:** Let users struggle just enough to expose UX issues, but avoid long unproductive stalls.
- If a user is stuck for >2 minutes:
  - The observer may ask: “What are you looking for right now?”  
  - Offer one hint (e.g., point to a documented flag) and then step back.

Each intervention is noted in session notes so we can distinguish organic successes from rescued ones.

## 7. Performance & “Long-Term Use” Testing

Beyond single-user sessions, we will run:

- **Multi-run stress tests**  
  - Multiple back-to-back runs from different terminals on the same machine or simulated users, to surface performance bottlenecks and logging issues around AutoResearch and Cost Manager.[page:1]

- **Fast-forwarded data scenarios**  
  - Pre-populate the system with:
    - A large research diary with many iterations.
    - Multiple stored model checkpoints and cost breakdowns.  
  - Ask testers to interpret this state and decide what to run next, focusing on:
    - Whether logs and cost breakdowns are understandable.
    - Whether users can quickly find “the best” model or run.[page:1]

## 8. Turning Feedback Into Action

### 8.1 Groomed Issue List

- All session-derived issues will be:
  - Labeled `user-testing`.
  - Linked back to this page or a specific session date.
- Once per week we:
  - Triage issues into milestones (e.g., “Midpoint Polish”, “Demo-readiness”).  
  - Convert high-impact findings into concrete tasks (e.g., “Add `--dry-run` flag”, “Improve CLI help text for `--budget`”).

### 8.2 Wiki References

After the first round of tests, we will add:

- A **Findings** subsection summarizing themes (e.g., confusion around budget, desire for a web UI).  
- Links to representative GitHub issues created from testing, demonstrating quantity and quality of captured feedback.