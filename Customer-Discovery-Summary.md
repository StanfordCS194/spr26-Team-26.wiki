# Customer Discovery Summary
> CS194W — Team 26 (Team Nemoral) · Spring 2026
Authored: Matthew Torre 

---

## 1. Target Audience — Who Is the Desperate User?

Our target audience is **non-expert ML practitioners**: people who have a clear machine learning task in mind (e.g., "classify sentiment in customer reviews," "detect anomalies in sensor data") but lack the expertise, time, or infrastructure to execute the full training pipeline themselves. Within this broad group, we identified two primary desperate-user segments:

**Segment A: Domain Experts in Non-ML Fields (Primary)**
Researchers, engineers, and practitioners in fields like nursing, electrical engineering, biology, and finance who want to apply ML to domain-specific problems. They understand their data and their goal, but hit a wall the moment they need to choose a model architecture, set up GPU compute, tune hyperparameters, or interpret training curves. For them, the current process involves either months of self-study, hiring an ML consultant, or simply giving up.

**Segment B — Early-Stage Founders / Vertical SaaS Builders (Secondary)**
Founders building AI-powered products who want a working ML prototype fast to validate product-market fit. They need a trained model for a specific vertical use case but cannot afford a full ML engineering team at the prototype stage. They are desperate because speed-to-prototype directly determines their ability to fundraise and iterate.

**Why "desperate"?**
For Segment A, the status quo means their research is blocked by infrastructure they didn't sign up for. For Segment B, every week without a prototype is runway burned. Both segments experience the pain acutely and frequently — not occasionally.

---

## 2. How We Became Experts on This Audience

We pursued expertise through three parallel channels:

**A) Structured user interviews**
We conducted structured interviews using a consistent question set (see [Interview Template](https://docs.google.com/document/d/1qniUblNBqe3PyNw4AI-Ca4niaMs2Xl2Z9bKsYv2qzCU/edit)) that probed:
- What the current model-building workflow looks like for them
- Time costs and frustration points
- Complexity of models they need
- Skepticism points about automation
- Feature gaps and UI/UX reactions

We specifically targeted **non-ML students** (Nursing, EE) to stress-test our assumptions from the perspective of users with zero ML background.

**c) Prototype-driven learning**
We built and demoed a functional prototype (the ML Training Agent) so interviews could be grounded in a real artifact rather than abstract descriptions. This dramatically improved the quality and specificity of feedback we received.

---

## 3. Real-Time Interactions with Target Audience 

| Session | Profile | Format | Duration |
|---------|---------|--------|---------|
| 1 | Non-ML student — Nursing | Live demo + interview | ~20 min |
| 2 | Non-ML student — Electrical Engineering | Live demo + interview | ~20 min |
| 3 | CS student (ML background) | Live demo + interview | ~20 min |
| 4 | Early-stage founder (vertical SaaS interest) | Discussion + demo walkthrough | ~25 min |
| 5 | Computer Science Undergraduate Student (Information Track) | Live demo, interview, and discussion | ~20 min |
| 6 | Computer Science Undergraduate Student and Student Researcher (AI track) | Live demo, interview, and discussion | ~10 min |
| 7 | Biology PhD student working with data, comfortable with Python but not ML training pipelines | Live demo + interview | ~15 min |
| 8 | AI / optimization intern | Live demo + interview | ~10 min |
| 9 | CS (AI track) Master's student | Live demo + interview | ~20 min |

**Total real-time interactions: 8**

Given that our primary target (non-ML domain experts) requires deliberate recruitment outside CS circles, this represents our Week 1 baseline. We are actively scheduling additional sessions with nursing faculty, EE lab researchers, and startup contacts.

---

## 4. Prototypes Shown & Response Measurement

### Prototype Description

We demoed a dashboard artifact that demonstrates the tool in action and allows the user to interact with something tangible. 

1. **Manager Init** — Parses the task and initializes the orchestration pipeline
2. **Data Discovery** — Queries HuggingFace Hub, finds and scores candidate datasets (e.g., 42,000 samples for the sentiment task)
3. **Model Selection** — Runs fine-tune vs. pre-train analysis; selects base model (e.g., `distilbert-base-uncased`)
4. **Training** — Submits job to Tinker GPU API, runs epochs
5. **AutoResearch Loop** — Iteratively proposes hyperparameter changes, tests them, keeps improvements and reverts regressions
6. **Finalization** — Saves model weights, serializes research diary, reports final metrics

### How We Measured Response

- **Subjective observation** during live walkthrough (reactions, questions asked, confusion points)
- **Verbal feedback** captured in interview notes immediately after
- **Feature requests and skepticism points** documented per rubric questions
- **Qualitative sentiment** on specific UI panels (Training Curves, AutoResearch Iterations log, Activity Log, Budget tracker)

---

## 5. Data Collected

In addition to the subjective observations below, the interviews provided us with other valuable insights. For example, we were able to see where the interviewees needed extra guidance navigating the prototype and the kinds of tasks that they wanted to use it for, which will help inform our design decisions. We also collected information about the tools they currently use to help them build ML models and how much time the process takes.

### Interview Feedback Table

| Participant | Background | Current ML Workflow | Biggest Pain Point | Skepticism About AutoTrain | Feature Requests / Missing | Best Use Case Identified | UI/UX Feedback |
|-------------|------------|--------------------|--------------------|---------------------------|---------------------------|--------------------------|----------------|
| User 1 | Nursing (non-ML) | None — relies on collaborators or off-the-shelf tools | No visibility into what's happening under the hood | "How do I know it chose the right model?" | Tooltips on every dashboard metric; explanation of what each pipeline stage does | Early prototype for domain-specific NLP (e.g., clinical notes classification) | Add tooltips to each feature area; confusion about what "LoRA rank" means |
| User 2 | Electrical Engineering (non-ML) | MATLAB scripts, no deep learning experience | Setting up GPU environments and dependencies | Skeptical about AutoResearch producing meaningful hyperparameter changes vs. random search | Some visibility into how the code is changing (lower priority); data discovery explanation | Signal classification on sensor data | Wants to understand model selection rationale; "choose whatever you think is best" is fine but explain why |
| User 3 | CS / ML background | PyTorch training loops, manual HF fine-tuning | Hyperparameter tuning time and compute cost management | Less skeptical — interested in AutoResearch correctness and convergence guarantees | Agent vs. human optionality (ability to intervene mid-run) | LLM fine-tuning for custom domains | Likes the AutoResearch iteration log; wants diff view of config changes |
| User 4 | Early-stage founder | No ML pipeline — outsourcing or skipping | Speed to prototype; doesn't have ML engineers | Concerned about cost predictability and whether the model will be good enough to demo | Model selection options (allow some user guidance) | Anyone building a vertical SaaS MVP that needs an ML component | Clean, minimal — appreciates the budget usage bar and COMPLETE status |
| User 5 | Undergraduate Computer Science Student | Finding suitable data, formatting the data, then consulting AI tools to do the actual coding  | Finding accurate and relevant data, especially for projects where there is not much data available to begin with | A summary of, sources for, and access to the data that has been collected | Did not understand what some of the widgets on the dashboard meant | Customer Relationship Management (CRM) | Dashboard is responsive and engaging; Would like to see the suggested prompt changed to a different use case|
| User 6 | Undergraduate Computer Science Student | Data cleaning and proper processing according to task description  | Defining RL rewards clearly and properly in the case of Rl training | |Thought the majority of the interface was quite intuitive | Fast evals + finetuning experiments for research ablations. 
| User 7 | Biology PhD student working with data, comfortable with Python but not ML training pipelines | Uses Python and notebooks to work with research data, but usually relies on labmates, online examples, or simpler analysis methods when a project starts to require real ML training infrastructure | It is hard to tell whether a problem comes from the data, the model choice, or the training setup, so the process feels risky and time-consuming | "If it gives me a result, I still need to know whether the dataset it picked actually matches my research question." | Wants a plain-English dataset summary before training starts, including why the dataset was chosen, what labels it contains, and any important limitations | Rapid prototyping for biology research tasks involving structured data or scientific classification problems | Liked the pipeline stages and activity log because they made the system feel less like a black box, but wanted simpler explanations for metrics and a short interpretation of what the final result means |
| User 8 | AI / optimization intern | Usually starts from a Hugging Face model that is already pretrained and fine-tunes it with specified hyperparameters, relies heavily on AI tools for coding and keeps task specific models relatively simple when possible | Debugging training environments is time consuming because the setup is often very specific and failures are hard to diagnose | Skeptical that the benchmark may not reflect the user's real task, worried about reward hacking, unclear data provenance, hallucinations, and how the agent curates a dataset when the user does not specify one | Wants an experience-level toggle (beginner, intermediate, experienced, expert) so the system can vary how much detail, interaction, and loop visibility it provides | Personal and semi-professional use cases for organizations without ML knowledge, such as personal finance or sports teams and possibly useful for empirical math research with large datasets | Thought the words and labels generally made sense. Suggested adapting the amount of detail shown based on the user's ML experience level |
| User 9 | CS (AI track) Master's student | Typically takes a few days to get something workable running and up to a week to build and train a model, with additional time spent refining or tuning hyperparameters; uses AI tools heavily but generally knows what to look for when debugging and evaluating model fit | Finding the optimal hyperparameters takes the longest because tuning is mostly done by hand rather than through automated search | Feels the implementation is somewhat of a black box and is skeptical of validation accuracy and model cost metrics without understanding how those numbers are computed or seeing the model in action | Wants to see the model in action after it is built and compare outcomes across budgets, such as how a $100 model performs versus a $50 model | Lower-stakes or more trivial domains initially; potentially useful for industry-scale settings once trust in the system is established | Thought the labels and figures made sense, but wanted the AI to feel more humanized for average users and asked for a concrete way to observe the model's behavior rather than only seeing metrics and numbers |


## 5. Planned PRD Updates Based on Learnings

Based on our customer discovery, we are updating the PRD in the following ways:

### New / Updated Requirements

| # | Finding | PRD Change |
|---|---------|------------|
| 1 | Non-ML users are confused by ML jargon on the dashboard ("LoRA rank", "warmup steps", "val loss") | **Add tooltips** to every metric and feature panel — required, not optional |
| 2 | Users want to understand *why* the model was selected, not just *which* model | **Decision Engine must output a human-readable rationale** alongside the model selection |
| 3 | Power users (ML background) want to be able to intervene mid-run | **Add agent vs. human optionality** — allow users to pause AutoResearch and override a proposed hyperparameter change |
| 4 | Non-ML users are comfortable with full automation but want some breadcrumbs into how code is changing | **Low-priority**: Surface a simplified diff view (e.g., "learning rate changed from 3e-4 to 1.5e-4") without showing raw code |
| 5 | Data discovery is a key trust moment — users want to know what data the agent found and why it chose it | **DataGen must expose a brief dataset selection summary** (name, size, relevance score) before training begins |
| 6 | Best-fit use case is early vertical SaaS prototyping and domain-expert research | **Refocus marketing/positioning** in the PRD to lead with these two segments |
| 7 | Budget predictability is a major concern for founders | **Cost Manager should show estimated cost *before* job submission** with user confirmation gate |
| 8 | The suggested prompt, "Classify movie sentiment" was confusing and misleading | **Update the suggested prompt to a sample prompt that contains a more detailed and easily-understood use case |

### Unchanged / Validated
- Full automation as the default mode is correct — non-ML users explicitly said "choose whatever you think is best"
- Budget cap as a hard guardrail is well-received across all segments
- The AutoResearch loop concept (hypothesis → test → keep/revert) is compelling to all users once explained
- The activity log is valued — users like seeing the agent "thinking"

---

*Last updated: April 22, 2026 — Team Nemoral (CS194W Spring 2026, Team 26)*
