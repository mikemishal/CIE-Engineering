<p align="center">
  <img src="images/handson-lab-banner.png" alt="Automate Your Weekly Program Health Check — Engineering/Product + IT/Operations, 25-Minute Hands-On Lab" width="100%">
</p>

<p align="center">
  <img alt="Duration" src="https://img.shields.io/badge/%E2%8F%B1%EF%B8%8F%20Duration-25%20minutes-blue">
  <img alt="Track" src="https://img.shields.io/badge/%F0%9F%8E%AF%20Track-Engineering%2FIT%2FOps-8A3FFC">
  <img alt="Level" src="https://img.shields.io/badge/%F0%9F%93%88%20Level-Intermediate-E0479E">
  <img alt="Tools" src="https://img.shields.io/badge/%F0%9F%9B%A0%EF%B8%8F%20Tools-Copilot%20Chat%20%7C%20Excel%20%7C%20Agent%20Builder-success">
</p>

# 🛠️ Hands-On Lab: Automate Your Weekly Program Health Check

**Session:** Engineering/Product + IT/Operations
**Theme:** Automate repetitive and end-to-end workflows, including Excel/Power
BI tasks, validation, reporting, documentation, and content creation.

> [!TIP]
> This lab builds on the demo you just watched: **one-off check → reusable
> Skill → knowledge-grounded Agent**. Now it's your turn to climb that same
> ladder yourself, on a brand-new scenario.

## 📑 Contents

- [🎬 Scenario](#-scenario)
- [📂 Required files](#-required-files)
- [🧰 Required applications](#-required-applications)
- [🔍 Task 1 — Validate and flag what needs attention](#-task-1--validate-and-flag-what-needs-attention-5-min)
- [🧩 Task 2 — Choose your path: Skill or Agent](#-task-2--choose-your-path-build-a-reusable-skill-or-a-knowledge-grounded-agent-12-min)
- [📝 Task 3 — Report it and draft the update](#-task-3--turn-the-finding-into-a-report-and-a-draft-update-8-min)
- [🚀 Stretch goal: Try it in Power BI](#-stretch-goal-try-it-in-power-bi-optional-after-the-25-minute-lab)
- [✅ Completion checklist](#-completion-checklist)
- [🤔 Reflection](#-reflection)

---

## 🎬 Scenario

You're a program lead at **Fabrikam Engineering**. Every Monday, your team's
work management tool exports a task tracker across your active projects — and
every week, you manually scan it for what's overdue, blocked, or quietly
stalled before the program sync. Today you'll automate that weekly scan into
something reusable.

```mermaid
flowchart LR
    A["🔍 Task 1<br/>Validate &amp; Flag"] --> B{"🧩 Task 2<br/>Choose Your Path"}
    B -->|Path A| C["⚡ Build a<br/>Reusable Skill"]
    B -->|Path B| D["🤖 Build an<br/>Agent"]
    C --> E["📝 Task 3<br/>Report &amp; Draft Update"]
    D --> E
    E -. optional .-> F["🚀 Stretch Goal<br/>Try it in Power BI"]

    style A fill:#2575FC,color:#fff,stroke:#1b1033
    style B fill:#6A42C2,color:#fff,stroke:#1b1033
    style C fill:#8A3FFC,color:#fff,stroke:#1b1033
    style D fill:#8A3FFC,color:#fff,stroke:#1b1033
    style E fill:#C0449E,color:#fff,stroke:#1b1033
    style F fill:#E0479E,color:#fff,stroke:#1b1033,stroke-dasharray: 4 3
```

This is **one connected workflow, not three separate exercises**: what you find
in Task 1 becomes the thing your Skill or Agent is built to catch, and what it
finds feeds directly into the report and update you draft in Task 3.

## 📂 Required files

Download these files, then upload them to your own OneDrive:

| 📄 File | Used for |
| --- | --- |
| [📊 Fabrikam_Program_Task_Tracker.xlsx](https://raw.githubusercontent.com/mikemishal/CIE-Engineering/main/Fabrikam_Program_Task_Tracker.xlsx) | Task 1, and the file your Skill/Agent works from |
| [📘 Fabrikam_Program_Norms_Weekly_Health_Check_Guide.docx](https://raw.githubusercontent.com/mikemishal/CIE-Engineering/main/Fabrikam_Program_Norms_Weekly_Health_Check_Guide.docx) | Task 2, Path B only (Agent) |

> [!IMPORTANT]
> Files downloaded from GitHub may open in Microsoft Office **Protected View**
> because they came from the internet. Select **Enable Editing**, then save
> the file to your OneDrive or another trusted location before using Copilot.
> If Windows still blocks the file, right-click the downloaded file, select
> **Properties**, check **Unblock**, and then select **Apply**.

## 🧰 Required applications

- 💬 Microsoft 365 Copilot Chat
- 📊 Excel (web or desktop)
- 🤖 Agent Builder (for Path B)
- 📈 *(Optional stretch goal)* Power BI Desktop or the Power BI service, using
  your own subscription

> [!NOTE]
> Keep this generalized if you adapt it to your own team's tracker — don't
> bring your organization's real project names, assignees, or data into the room.

---

## 🔍 Task 1 — Validate and flag what needs attention (~5 min)

Using Copilot Chat or Copilot in Excel, cross-reference the **Tasks** sheet
against the **Review Rules** sheet in `Fabrikam_Program_Task_Tracker.xlsx`.

**💬 Sample prompt:**

```text
Using the "Tasks" sheet and the "Review Rules" sheet in this workbook, identify
every task that is Overdue, Blocked, or Stale per the definitions in Review
Rules. For Blocked tasks, include the Blocked Reason. Flag which items should be
escalated per the Escalate rule. Group your findings by project. Mark the output
"DRAFT - REQUIRES PROGRAM LEAD REVIEW."
```

✅ Save this output — you'll reuse it in Task 3. **This is also exactly the
instruction you'll turn into a Skill or Agent in Task 2**, so pay attention to
what you had to tell Copilot to get a good answer.

> [!TIP]
> If the first answer feels generic, ask Copilot to cite which rule it used to
> flag each item — a good automated check should show its work.

---

## 🧩 Task 2 — Choose your path: build a reusable Skill or a knowledge-grounded Agent (~12 min)

Pick **one** path. Both turn Task 1's one-off check into something reusable —
that's the point of the exercise, not which one you pick.

### ⚡ Path A — Build a Skill (lighter-weight, faster)

Best if you want a fast, repeatable check you can re-run on next week's export.

1. In Copilot Chat, describe the repeatable workflow — not just the one-off
   prompt — including the outcome, the rules to apply, and the output format:

   ```text
   I want to turn this into a reusable skill: analyze a weekly task tracker
   workbook with a "Tasks" sheet and a "Review Rules" sheet, identify every
   task that is Overdue, Blocked, or Stale per the Review Rules definitions,
   include the Blocked Reason for blocked tasks, flag items for escalation per
   the Escalate rule, group findings by project, and always mark the output
   "DRAFT - REQUIRES PROGRAM LEAD REVIEW." Create a skill from this.
   ```

2. Review the draft in the skill builder (Name, Description, Instructions,
   Workflow, Included files). Trim anything vague. Save it.
3. Test it: attach `Fabrikam_Program_Task_Tracker.xlsx` again and either select
   your skill explicitly, or just describe the need in plain language and see
   if Copilot picks it up automatically.

> [!WARNING]
> Skills require **Microsoft Copilot (Premium)**. If this isn't available on
> your license, choose Path B instead.

### 🤖 Path B — Build an Agent (more durable, grounded in your team's norms)

Best if you want something a teammate could also ask questions of, not just
run a fixed check.

1. Go to [m365.cloud.microsoft/chat](https://m365.cloud.microsoft/chat) →
   **New agent** → **Skip to configure**.
2. Describe the agent:

   ```text
   You're a weekly program health assistant for Fabrikam Engineering. You help
   program leads triage the weekly task tracker export using the definitions
   and escalation guidance in the Program Norms guide as your source of truth.
   If something is ambiguous, say so rather than guessing.
   ```

3. Name it (e.g. `Weekly Program Health Assistant`). Under **Knowledge**, add
   `Fabrikam_Program_Norms_Weekly_Health_Check_Guide.docx`.
4. In **Preview**, test it with a question like:
   `What should I do about a task that's been blocked for two weeks?`

🤔 **Either way — stop and reflect for a moment:** which path did you pick, and
why? That's the judgment call from the demo: picking the simplest tool that
solves your actual problem.

---

## 📝 Task 3 — Turn the finding into a report and a draft update (~8 min)

Using the output from Task 1 (or a fresh run of your Skill/Agent from Task 2):

1. **📊 Reporting + documentation:** ask Copilot to turn the findings into a
   short "Weekly Program Health Report" — one short paragraph per project,
   grouped by Overdue / Blocked / Stale / On Track, per the Program Norms format.
2. **✍️ Content creation:** ask Copilot to draft a short Teams message or
   email to your program team summarizing the top 2–3 items that need
   attention this week, in a conversational tone.

   ```text
   Draft a short Teams message to my program team summarizing the top 2-3
   items from this week's health check that need attention. Keep it
   conversational, not a formal report. Do not send this — I will review and
   send it myself.
   ```

> [!CAUTION]
> **Do not send it.** This stays a draft for review — say that part out loud to
> your table/breakout if working with others.

---

## 🚀 Stretch goal: Try it in Power BI (optional, after the 25-minute lab)

If you have access to Power BI Desktop or your own Power BI subscription, try
pointing it at `Fabrikam_Program_Task_Tracker.xlsx` as a natural next step:

1. Open Power BI Desktop and select **Get Data** → **Excel workbook**, then
   choose the file (uploaded to your OneDrive, or a local copy).
2. Load the **Tasks** sheet and build a simple visual — for example, a bar
   chart of task count by Status, grouped by Project.
3. Ask Copilot in Power BI (if available on your license) to help you build or
   explain a visual, the same way you asked Copilot in Excel in Task 1.

> [!NOTE]
> This isn't part of the scored 25-minute lab — it's here so you can keep
> exploring the same scenario in a tool you may already use day to day.

## ✅ Completion checklist

You've completed the lab when you have:

- [ ] One validated findings list from Task 1 (Overdue/Blocked/Stale, grouped by project)
- [ ] One Skill **or** Agent built and tested on the tracker file
- [ ] One short health report
- [ ] One draft team update (not sent)

## 🤔 Reflection

1. 🧭 Did you pick a Skill or an Agent — and would you make the same choice for
   your own team's tracker?
2. 💬 Where did Copilot need more specific instructions before it gave you a
   useful answer?
3. 🔧 What would you change before using this on your real work tracker?
4. 🌱 Where else in your own role could this exact pattern — validate,
   automate, report, draft — apply?

---

<p align="center">🎉 <b>Nice work — you just automated your first weekly workflow.</b> 🎉</p>
