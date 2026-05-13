# User Testing Plan: Nemoral

## 1. Goals

- Verify that first-time users can go from one of the pre-selected prompts and budget constraint
  to understanding a completed training run without help from the team.
- Determine whether the three skill-level views (Beginner / Intermediate / Expert)
  are self-explanatory and surfaced to the right users.
- Find out whether the two approval gates (dataset preview, model plan) build
  trust or create friction.
- Identify where users lose confidence in the agent's decisions.

---

## 2. Target Testers

- **Primary:** CS/AI students with ML coursework but no distributed training
  experience (CS229, CS231N, CS224N backgrounds). These are users who know
  what a loss curve is but have never written a training loop from scratch.
- **Secondary:** Grad students in adjacent fields (bio, econ, social science)
  who have data and a modeling goal but no ML infra experience.

---

## 3. Welcome & Orientation (2–3 min)

Thank testers and clarify: **we are testing the product, not you.**

Script:
> "This is a tool that takes a plain-English description of what you want to
> train and a dollar budget, then figures out data, model selection, and
> hyperparameters automatically. Think aloud as you go; confusion is the most
> useful signal you can give us."


Let them know they'll spend about 10–15 minutes using the app and then answer a
few questions.

---

## 4. Setup (2–3 min)

We keep instructions minimal. No walkthroughs.

Provide testers with one printed card:

| What to do | Detail |
|---|---|
| Open | The URL or local port we give you |
| Pick a skill level | Whatever feels right for you |
| Use one of the prompts below | Or write your own |
| Approve or reject as you see fit | There are no wrong answers |

**Pre-baked prompts (pick one):**

_Text Classification_
1. "Classify whether a movie review is positive or negative."
2. "Detect if a Tweet is hate speech or not"
3. "Classify news articles into categories like sports, politics, and tech"
4. "Classify customer support tickets by department"
5. "Classify whether two sentences are a paraphrase of each other."

_Question Answering_
1. "Answer questions about passages of text"
2. "Build a Q&A model that reads a paragraph and answers factual questions" 

_Natural Language Inference_
1. "Determine if a hypothesis is entailed, contradicted, or neutral given a premise"

_Summarization_
1. "Summarize long news articles into a few sentences" 
2. "Condense scientific papers into abstracts" 

_Conversational / Instruction Following_
1. "Fine-tune a model to follow human instructions and be helpful"
2. "Train a chatbot on human feedback conversations"

_Token Classification (NER)_
1. "Extract named entities like people, places, and organizations from text"
2. "Tag parts of speech in English sentences" 

_Translation_
1. "Translate English sentences to French"
2  "Translate English to German"

We pre-load dependencies and configure the app. Testers start from the
InputForm, as a fresh user would.

---

## 5. Task Flows

Each tester completes **one primary task** based on their background, then an
optional stretch task.

### Task A — New user, full flow (all testers)

1. Open the app. Select whichever skill level feels right.
2. Enter a prompt and budget from the card and hit Start.
3. When the dataset preview appears, review it and approve or reject.
4. When the model plan appears, review it and approve or reject.
5. Watch the training run. Identify one thing that surprised you.
6. At completion, answer: "Would you trust this model for your use case?"

*What we're learning:* whether users can navigate the form → two approval gates
→ dashboard flow without prompting; whether the DataPreview and ApprovalCheckpoint
communicate enough to feel safe clicking Approve.

### Task B — Research diary interpretation (ML-background testers)

We pre-load a completed run state with 12–15 iterations already in the diary
(a mix of KEPT and REVERTED experiments, with diffs and reasoning visible).

1. Open the app to this pre-loaded state.
2. Answer: "What did the agent try? What worked?"
3. Answer: "What would you tell it to try next?"
4. Open any iteration's diff and explain what changed.

*What we're learning:* whether the IterationsList, DiffViewer, and reasoning
panel in the dashboard are interpretable to someone who didn't run the experiment.
This is the "fast-forwarded power user" scenario without requiring a live run.

### Task C — A/B skill level comparison

Split testers roughly evenly:

- **Group 1:** Start at Beginner. Complete Task A. At the end, switch to Expert
  and note what changed.
- **Group 2:** Start at Expert. Complete Task A.

*What we're learning:* whether Beginner view hides the right things (logs filtered
by `minLevel`, no SearchSpaceViz, no diff viewer), and whether Expert users find
the additional panels useful or overwhelming. This tests the core design decision
in Hayley's feature directly.

---

## 6. Feedback Capture — Primary: Observer Notes → GitHub Issues

One team member observes silently and takes timestamped notes in a shared
doc during each session. Immediately after, they file issues using this template:

Title: [User Testing] <short description>
Labels: user-testing + one of: bug | usability | enhancement

Context

Date / tester #:
Skill level selected:
Task (A / B / C):
Observed behavior

What the user did:
Where they paused, re-read, or asked a question:
Any error states hit:
Expected / assumed behavior

What the user thought would happen:
Severity

 P0 — blocked, could not continue
 P1 — significant confusion or hesitation
 P2 — minor friction
Proposed next step

Quick fix (if obvious):
Open question for the team:


We file at least one issue per session. All issues get the `user-testing` label
and are linked from this page after testing.

---

## 7. Intervention Policy

Default: **let users struggle.** A user spending 90 seconds figuring out the
skill-level selector is more informative than us explaining it.

Intervene only if a user is completely blocked for more than 2 minutes on the
same step. When intervening: ask "what are you looking for right now?" — do not
point to the answer. Note every intervention in session notes.

---

## 8. What We Are Not Testing

The backend training pipeline (Tinker job submission, live GPU runs) is not
available for user testing. All runs use simulated state in the frontend. Do
not tell testers this explicitly — observe whether they notice or ask.

---

## 9. Turning Feedback Into Action

After all sessions:

1. Triage all `user-testing` issues into two buckets:
   - **Before demo:** P0 blockers and P1 usability fixes.
   - **Post-demo backlog:** P2 papercuts and feature requests.
2. Identify any finding that appears in ≥2 sessions; that's a pattern, not
   an outlier, and gets a milestone tag.
3. Add a **Findings** subsection below this section with: top 3 themes,
   links to representative issues, and one sentence on what we changed as
   a result.

### Findings
*(To be filled in after testing sessions.)*