# Demo: Engineering/Product + IT/Operations

**Theme:** Use Copilot, agents, and reusable skills for engineering decisions,
technical knowledge capture, searchable knowledge, and specialized workflows.

**Scenario:** You're part of the Fabrikam Engineering bench test team. Every week you
test incoming M10 brake caliper mounting bolts from several component suppliers and
log the results. Right now, every engineer re-writes the same analysis prompt from
scratch, and tribal troubleshooting knowledge lives only in a few senior engineers'
heads. This demo fixes both problems — and connects the two fixes into one workflow.

This is **one continuous demo**, not three disconnected ones: the output of each step
becomes the input or the justification for the next.

## Demo setup

Files needed (all fictional data):

| File | Used in |
| --- | --- |
| [Supplier_Component_Test_Results.xlsx](https://raw.githubusercontent.com/mikemishal/CIE-Engineering/main/Supplier_Component_Test_Results.xlsx) | Step 1, and to build the Skill in Step 2 |
| [Supplier_Component_Test_Results_Week13.xlsx](https://raw.githubusercontent.com/mikemishal/CIE-Engineering/main/Supplier_Component_Test_Results_Week13.xlsx) | Step 2 — a fresh, single-week follow-up file to prove the Skill works on new data, not just the file it was built from |
| [Fabrikam_Bench_Test_SOP_Brake_Caliper_Mounting_Bolt_Torque_Test.docx](https://raw.githubusercontent.com/mikemishal/CIE-Engineering/main/Fabrikam_Bench_Test_SOP_Brake_Caliper_Mounting_Bolt_Torque_Test.docx) | Step 3 |
| [Fabrikam_Troubleshooting_Guide_Common_Torque_Retention_Failures.docx](https://raw.githubusercontent.com/mikemishal/CIE-Engineering/main/Fabrikam_Troubleshooting_Guide_Common_Torque_Retention_Failures.docx) | Step 3 |

> **IMPORTANT:** Files downloaded from GitHub may open in Microsoft Office
> **Protected View** because they came from the internet. Select **Enable
> Editing**, then save the file to your OneDrive or another trusted location
> before using Copilot. If Windows still blocks the file, right-click the
> downloaded file, select **Properties**, check **Unblock**, and then select
> **Apply**.

> **NOTE:** Upload all four files to your OneDrive at least 10 minutes before
> using them so they're indexed and available to Copilot and Agent Builder.

## Required applications

- Microsoft 365 Copilot Chat
- Analyst (for a more rigorous pass in Step 1)
- Microsoft Copilot **Skills** — requires Microsoft Copilot (Premium). If this
  isn't on your license, you can still follow along with Step 1 and Step 3.
- Agent Builder

---

## Step 1 — Copilot/Analyst: one-off benchmark & anomaly check (~10 min)

**Goal:** Prove the value of Copilot cross-referencing data against a spec — and
show that a one-off prompt, while useful, has to be rewritten every time.

1. Open Microsoft 365 Copilot Chat (or **Analyst** for a more rigorous pass).
2. Attach or reference `Supplier_Component_Test_Results.xlsx`.
3. Enter this prompt:

   ```text
   Using the "Test Results" sheet and the "Spec Reference" sheet in this workbook,
   identify any batch where Installed Torque or Torque Retention % falls outside
   the spec range. Also flag any supplier showing a declining trend in Torque
   Retention % across three or more consecutive batches, even if no single batch
   fails. Group findings by supplier and summarize. Mark the output
   "DRAFT - REQUIRES ENGINEERING REVIEW."
   ```

4. Expected finding: **Litware Precision Components** has 52 weekly batches of
   history, and shows a gradual torque retention decline across its most
   recent 12 batches (97.0% → 82.8%) — the first 6 of those stay technically
   in spec (above the 90% minimum) even as the trend is clearly visible, and
   it only crosses below spec starting at the 7th of those final 12 batches.
   This is the "catch a trend before it becomes a failure" moment — a good
   benchmark check should flag the decline well before it crosses the
   threshold. **Contoso Fasteners** batch `CF-1023` also shows installed
   torque (82.4 Nm) below the 85 Nm minimum — a one-off anomaly, isolated to
   a single batch among its 52, for contrast. With 520 rows across 10
   suppliers, this is exactly the kind of dataset where manually scrolling to
   spot a 12-batch trend or a single anomalous batch becomes impractical —
   and where Copilot's value is obvious.
5. This is a draft finding, not an automatic supplier rejection — an engineer
   decides what gets escalated.

> **TIP:** If Copilot doesn't catch the trend on the first prompt, ask a
> follow-up: *"Does any supplier show a declining pattern over time, even if
> every individual batch is technically in spec?"* Refining a prompt is normal,
> not a failure.

---

## Step 2 — Build a reusable Skill, not just a saved prompt (~8–10 min)

**Goal:** Demonstrate Microsoft Copilot **Skills** — a distinct, documented capability
for turning a repeatable task into a reusable workflow. This is *not* the same as
saving a prompt: a Skill has a name, description, structured instructions, a defined
workflow, and can include supporting files. Copilot can invoke it automatically when
relevant, or you can select it explicitly. (Reference: Microsoft Support,
"Create and edit skills with Copilot.")

1. In Copilot Chat, describe the repeatable workflow you want turned into a Skill —
   not just a one-off prompt. Include the outcome, the required steps, any
   constraints/guardrails, the expected output format, and the source files it
   should use:

   ```text
   I want to turn this into a reusable skill: analyze a weekly bench test results
   workbook with a "Test Results" sheet and a "Spec Reference" sheet, flag any
   batch where Installed Torque or Torque Retention % falls outside spec, flag
   any supplier with a declining Torque Retention % trend across 3+ consecutive
   batches even if no single batch fails, group findings by supplier, and always
   mark the output "DRAFT - REQUIRES ENGINEERING REVIEW." Create a skill from this.
   ```

2. Copilot drafts the skill. Open the **skill builder** and review each part:
   - **Name** — e.g. `Weekly Bench Test Benchmark Check`
   - **Description** — what it does and when to use it
   - **Instructions** — the structured version of what you described
   - **Workflow** — the steps it will follow
   - **Included files** — any reference files it should draw on
3. Trim anything vague or broader than this one job — a Skill stays predictable
   because it's scoped narrowly. **Save** the skill.
4. **Explicit invocation — you choose the skill by name:**
   1. Start a new Copilot Chat conversation.
   2. Attach `Supplier_Component_Test_Results_Week13.xlsx` — this week's fresh
      follow-up file, not the file the skill was built from.
   3. Open **Agents & Skills** (or the skills picker in the chat box) and select
      your saved skill by name, e.g. `Weekly Bench Test Benchmark Check`.
   4. **What you'll see:** Copilot usually won't run the full check immediately —
      it typically acknowledges the file and the skill first, then offers a short
      menu of suggested next actions (e.g. "Run the weekly bench-test review,"
      "Validate the findings," "Summarize exceptions and trends"). **This is
      normal, not an error** — it's confirming exactly what you want before it acts.
   5. Select the suggested action that matches the skill's main job (e.g. "Run the
      weekly bench-test review") to actually execute it.
   6. Review the output the same way as Step 1 — still a draft, still reviewed by
      an engineer before anything is escalated.
   7. **Expected finding:** Litware Precision Components' new batch (`LW-599`)
      now shows torque retention at 81.0% — clearly below the 90% minimum,
      continuing the decline flagged in Step 1. All 9 other suppliers are
      clean this week. This proves the skill genuinely works on new,
      unseen data, not just the file it was built from.
5. **Automatic invocation — you don't name the skill at all:**
   1. Start a new conversation (or continue one) and attach the same file.
   2. Instead of picking the skill, just describe the outcome in plain language,
      e.g.: *"Check this week's bench test results against spec and flag anything
      that needs engineering review."*
   3. If **"Let Copilot use this skill automatically"** is turned on for that
      skill, Copilot recognizes the match and applies the skill's instructions
      on its own — often with a small citation/indicator showing which skill it used.
   4. **If it doesn't pick the skill up automatically, that's a good learning
      moment, not a failure:** automatic matching depends on how closely your
      wording lines up with the skill's saved description — you can always fall
      back to explicit selection (step 4 above).
   5. To check or change this behavior, open **Agents & Skills**, select the
      skill, and toggle **"Let Copilot use this skill automatically."**

**Key takeaway:** This is still a lighter-weight building block than a full
agent — no persistent knowledge grounding, just a reusable, structured
workflow. Notice the ladder: a one-off prompt, a reusable Skill, and — next —
a knowledge-grounded agent.

---

## Step 3 — Agent Builder: a persistent, knowledge-grounded agent (~15 min)

**Goal:** Go one rung higher — build something that doesn't just run a fixed
check, but can answer open-ended questions by drawing on real engineering
knowledge. This directly answers "technical knowledge capture" and "searchable
knowledge."

1. Go to [m365.cloud.microsoft/chat](https://m365.cloud.microsoft/chat) and
   select **New agent** → **Skip to configure**.
2. Describe the agent:

   ```text
   You're a bench test knowledge assistant for Fabrikam Engineering. You help
   engineers quickly triage torque retention and installed torque findings from
   weekly bench tests, using the Bench Test SOP and the Troubleshooting Guide as
   your source of truth. If you don't know the answer, say so and recommend the
   engineer escalate to the supplier quality engineer.
   ```

3. Name it: `Bench Test Knowledge Assistant`
4. Tone: "Clear, concise, and practical — avoid long answers."
5. Under **Knowledge**, add both files:
   - `Fabrikam_Bench_Test_SOP_Brake_Caliper_Mounting_Bolt_Torque_Test.docx`
   - `Fabrikam_Troubleshooting_Guide_Common_Torque_Retention_Failures.docx`
6. Select **Preview** and test it live with:
   - `What's the minimum torque retention we accept, and is there an upper limit?`
   - `We're seeing torque retention decline gradually across several batches from
     one supplier, but no single batch has failed yet. What should we do?`
   - `One batch has installed torque below spec but the rest of that supplier's
     batches look fine. What's the likely cause and what should I check first?`
7. **Connect it back to Step 1:** the declining-trend finding from Step 1 is
   *exactly* the scenario the Troubleshooting Guide's "Failure Mode 1" covers —
   the agent should recommend requesting the supplier's coating/lubricant lot
   records, not waiting for an outright failure.
8. Select **Create**, then **Change share settings** → **Anyone in your
   organization**, and share the link in Teams.

---

## Close

Notice the ladder we just climbed: a one-off prompt, a reusable Skill, and a
knowledge-grounded agent. Pick the simplest tool that solves your problem — and
notice that Step 1's finding became an input to Step 3's agent. That's the
pattern to take home: analyze, validate, capture, reuse. It applies whether
your specialized workflow is bench-test data, Jira, or your own CAD/EDS
tooling — this demo doesn't hand you a finished system, but it shows the
approach to build your own.

## Key takeaways

1. Connected workflow, not isolated features — output chains forward.
2. Reusable Skills are a distinct, lighter-weight building block than a full agent —
   structured, named, and reusable without persistent knowledge grounding.
3. No-code agent building is genuinely accessible for persistent, knowledge-grounded needs.
4. Review-before-trust is non-negotiable — every draft is reviewed by a qualified engineer.
5. Transferable pattern: analyze → validate → capture → let others self-serve.

## Guardrails

- No ServiceNow/SAP/Jira live integration — this demo uses an exported file, which
  is the recommended approach if you want to connect a live system of your own.
- The agent is not fully autonomous — every output above is marked DRAFT and
  requires human review before any supplier is contacted.
- If you adapt this to your own workflow, keep examples generalized — discuss
  the shape of your process, not real company or supplier names.
