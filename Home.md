# CMPUT 301 Team Wiki (cooked-dinner)

This wiki is for **how we organize**, **where deliverables live**, and **the exact rules** we follow so our Project Part 2 submission is consistent for all 6 of us.

---

## Project Part 2 Deliverables (what you must get done)

1. **Project Backlog**
   - I created the Project Board with all the nescessary States, Fields and Tags. 
   - Now what you need to do is create GitHub issues for user stories from the project description 
       - ALSO claim them on the board 
          - move from US Not Claimed to US Claimed 
          - message the discord too if you don't mind. 
       - Assign yourself to the US Claimed Item by clicking on the item -> Look under Assignee on the R -> click Assign Yourself
   - Each user story issue must include: **title, description, acceptance criteria, story points, risk**.
   - Check/ move your issue in the GitHub Projects board

2. **UI Mockups + Labeled Storyboard Sequences**
   - Create mockups for major screens/dialogs (preferably in Figma).
   - Create storyboard flows with **labeled transitions** between screens.
   - Must be **stored in our GitHub repo** and **embedded as images in the wiki** (no “submission links” to external tools).

3. **CRC Cards**
   - Identify key anticipated classes, responsibilities, collaborators.
   - Store CRC artifacts in the repo and reference in the wiki.

4. **Consistent GitHub usage**
   - Branching, PRs, review, issue tracking, board updates.

---

## Rules

1. **Everything required for submission must be inside GitHub** (repo + wiki). No external submission links.
2. **Do not work on `main`.** Always branch + PR.
3. **Use the issue templates** so every issue looks the same.
4. **Keep the Project Board updated** as you work (move cards across columns).

---

# Table of Contents

- [1. Repo Structure](#1-repo-structure)
- [2. Project Board and Issues](#2-project-board-and-issues)
  - [2.1 Board Columns (Status) and Meaning](#21-board-columns-status-and-meaning)
  - [2.2 Basic Tracking: “US Not Claimed / US Claimed”](#22-two-stage-tracking-us-not-claimed--us-claimed)
  - [2.3 Issue Standards (title, description, acceptance criteria)](#23-issue-standards-title-description-acceptance-criteria)
  - [2.4 Story Points Rules](#24-story-points-rubric)
  - [2.5 Risk Level Rules](#25-risk-level-rubric)
  - [2.6 Labels, Fields, and How We Use Them](#26-labels-fields-and-how-we-use-them)
- [3. Git Workflow and Pull Requests](#3-git-workflow-and-pull-requests)
- [4. UI Mockups, Storyboards, and UI Decisions](#4-ui-mockups-storyboards-and-ui-decisions)
  - [4.1 Where UI Work Goes](#41-where-ui-work-goes)
  - [4.2 Figma Quick Tutorial](#42-figma-quick-tutorial)
  - [4.3 Export and Store UI Artifacts in GitHub](#43-export-and-store-ui-artifacts-in-github)
  - [4.4 How to Embed Images in the Wiki](#44-how-to-embed-images-in-the-wiki)
  - [4.5 UI Decisions and Open Questions](#45-ui-decisions-and-open-questions)
- [5. CRC Cards](#5-crc-cards)
  - [5.1 What CRC Cards Are](#51-what-crc-cards-are)
  - [5.2 How to Create CRC Cards (Team Standard)](#52-how-to-create-crc-cards-team-standard)
  - [5.3 Where CRC Cards Go](#53-where-crc-cards-go)
- [6. Repo Setup Files (Issue Templates)](#6-repo-setup-files-issue-templates)

---

# 1. Repo Structure

We store deliverables in the repo so our submission is self-contained.

## Required folders

- `docs/ui/`
  - `docs/ui/mockups/` → mock UI screens (PNG/PDF)
  - `docs/ui/storyboards/` → storyboard sequences (PNG/PDF)
  - `docs/ui/decisions/` → UI decisions + open questions (Markdown)
- `docs/crc/`
  - CRC cards (PNG or Markdown)

---

# 2. Project Board and Issues

Our board is how we:
- prove consistent GitHub usage,
- track project planning,
- show progress.

Board location:
- Organization → Projects → **Project Board** → View **Project**

---

## 2.1 Board Columns (Status) and Meaning

Our Status columns (left → right) are:

0. **No Status**
   - Purpose: All Issues begin here!!! YOU MUST DRAG THEM FROM THIS COLUM TO THE CORRECT COLUMN.
   - Contents: should contain no items (except when an issue is first created before you drag it to the right spot)

1. **US Not Claimed** (DO NOT ADD NEW ISSUES TO THIS)
   - Purpose: Really basic list of all user stories not yet converted into full issues. We use this to track if an US is claimed by someone or not. 
   - Contents: tracker issues that are **title-only** (ex: `US 01.01.01`).

2. **US Claimed** (DRAG 'US Not Claimed' HERE WHEN YOU'VE CLAIMED IT AND ASSIGN YOURSELF)
   - Purpose: someone has claimed responsibility for converting that story into a full issue.
   - Contents: the same tracker issues while a teammate is writing the full issue.

3. **Backlog**
   - Purpose: fully written issues ready to be worked on.
   - Contents: complete user story issues with points/risk/acceptance criteria.

4. **In Progress**
   - Purpose: currently being worked on (coding is happening).

5. **Review**
   - Purpose: work finished but waiting for PR review / team review. (if you miss dragging it here not the biggest deal)

6. **Completed User Stories**
   - Purpose: functionality is done, but still may need integration testing / polishing / demo readiness.

7. **Addressing Feedback**
   - Purpose: updates needed due to TA feedback, team feedback, or discovered issues.

8. **Done**
   - Purpose: final complete and accepted.

9. **Stretch Goals**
   - Purpose: if the TA gives us any "nice to havs" or "would potentially boost your grading"

---

## 2.2 Two-Stage Tracking: “US Not Claimed / US Claimed”

This is our method to ensure we do not miss any user stories.

### These only contain the US number and description as seen on Project description

### Claiming
When you take on a US (user story) you are taking responsibility to write the full issue. Please:
- Move the tracker issue to **US Claimed**
- Assign yourself ( Click Issue under US claimed -> Under Assignee (R Side) -> Click Assign Yourself)
- Write the full issue using the **User Story** issue template (create issue choose User Story template)
- Put the full issue in **Backlog**

This way we track that we actually make all the requirements

---

## 2.3 Issue Standards (title, description, acceptance criteria)

### Issue Title Format
Use:
- `US XX.XX.XX - <1–5 word title>`

Examples:
- `US 01.01.01 - Join waitlist` (For User Story template)
- `US 02.01.01 - Create event QR` (For User Story template)
- `Setup: Issue templates`(For Task / Setup / Docs template)
- `Address Feedback: Project Part 3 - Code Documentation` (For blank task template)

### Description Standard
Length: **3–8 sentences** 

Must include:
- who (user role: entrant, organizer, administrator),
- what they want,
- why (if you want),
- any constraints or edge cases,
- what part of the app is impacted (screen/flow if known).

### Acceptance Criteria Standard
Acceptance Criteria must be **testable** and **objective**.

Length: **3–10 bullet points**.

What to Inlcude (if you'd like/ if applicable):
1. Classes needed (backend)
2. Buttons needed (ui)
3. How things must respond/ act (backend + ui)

For "How things must respond/ act" you can format like: 

Examples:
- “Given I am an entrant, when I tap Join Waitlist, then I am added exactly once.”
- “The app must show a confirmation message after joining.”
- “If I already joined, the UI prevents duplicate joining (disabled button or Leave option).”

---

## 2.4 Story Points Rubric

We use a Fibonacci-ish scale:
- **1, 2, 3, 5, 8**

Interpretation:
- **1**: tiny change, very low uncertainty (≤ 1–2 hours)
- **2**: small feature, simple UI + logic (half-day)
- **3**: medium feature, multiple steps/screens OR non-trivial logic (1–2 days)
- **5**: large feature, multiple components + testing (2–4 days)
- **8**: too big/uncertain → **split into smaller issues**

Team rule:
- If you think it’s an **8**, try to split it into smaller, independent issues with the same US number.

---

## 2.5 Risk Level Rubric

Risk = **how critical this story is to basic functioning of the app** (TA emphasis) plus any major uncertainty.

Use:
- **Low**
- **Medium**
- **High**

Guidelines:
- **High**:
  - core app flow breaks without it, OR
  - complicated/unknown implementation, OR
  - affects many features and could cause major failures
- **Medium**:
  - important feature but app can still function without it
  - moderate complexity or dependencies
- **Low**:
  - polish, small improvements, very straightforward implementation

---

## 2.6 Labels, Fields, and How We Use Them

We can use **Project fields** for filtering and **labels** for quick scanning.

### Required Project Fields (for full user story issues)
- **US ID** (text): `US 01.01.01`
- **Story Points** (number or single select): `1 / 2 / 3 / 5 / 8`
- **Risk** (single select): `Low / Medium / High`
- **Role** (single select): `Entrant / Organizer / Admin`

### Recommended Labels
Type labels:
- `type:user-story`
- `type:setup`
- `type:bug`
- `type:refactor`
- `type:feedback`
- `type:docs`

Role labels:
- `role:entrant`
- `role:organizer`
- `role:admin`

### Minimum tagging standard
Every full user story issue must have:
- `type:user-story`
- **Role field** set AND a role label pls

---

# 3. Git Workflow and Pull Requests

All info for git workflow can be found in the root README

---

# 4. UI Mockups, Storyboards, and UI Decisions

We can design in tools like Figma, but the submission must be **stored in GitHub** and **embedded in the wiki**.

## 4.1 Where UI Work Goes

In the repo:
- `docs/ui/mockups/` → exported screen images (PNG/PDF)
- `docs/ui/storyboards/` → storyboard diagrams (PNG/PDF)
- `docs/ui/decisions/` → decision notes + open questions (Markdown)

In the wiki:
- Embed mockups and storyboards as images in relevant wiki sections/pages if you want to add it l8r.

---

## 4.2 Figma Super Basic Instructions

1. Create a new Figma file for all your mockups: “Cooked Dinner UI”
2. Create one page: “Mockups”
3. Create frames for key screens (phone size)
4. Keep styles consistent:
   - same button style
   - same fonts/sizes
   - consistent spacing
5. For storyboards:
   - duplicate relevant frames
   - arrange frames in flow order
   - draw arrows between frames
   - label arrows with actions (tap, scan, submit)
   - label frames/flows with US IDs (ex: `US 01.01.01`)

---

## 4.3 Export and Store UI Artifacts in GitHub

Export from Figma:
1. Select frame(s)
2. Right panel → Export
3. Export as **PNG** (2x recommended)
4. Save files into:
   - `docs/ui/mockups/` for screens
   - `docs/ui/storyboards/` for flows

Commit them like normal code changes (branch + PR).

---

## 4.4 How to Embed Images in the Wiki

### Recommended (simple): upload images directly into the GitHub Wiki editor
1. Wiki page → Edit
2. Drag/drop the PNG into the editor
3. GitHub uploads and inserts it automatically

You can also manually embed like:
```markdown
![Event Details Screen](event_details_v1.png)
```

### Rule
Do not “submit” external links as the deliverable.
The deliverable must be visible inside GitHub (repo + wiki).

---

## 4.5 UI Decisions and Open Questions

We keep UI decisions and open questions in:
- `docs/ui/decisions/`

Use this decision template:

```markdown
# Decision: <short title>

## Date
MM-DD

## Context
(What problem are we solving?)

## Options Considered
- Option A:
- Option B:
- Option C:

## Decision
(What we chose)

## Rationale
(Why this option)

## Consequences / Follow-ups
(What changes because of this? What still needs work?)
```

---

# 5. CRC Cards

## 5.1 What CRC Cards Are
CRC stands for:
- **Class**
- **Responsibilities**
- **Collaborators**

They are an OO technique:
- identify key classes early,
- define what each class should do,
- define what each class interacts with.
- This is useful for Issue creation as well!

## 5.2 How to Create CRC Cards (Team Standard)
For each important anticipated class:
- responsibilities: **3–7 bullets**
- collaborators: list the classes/services it needs / depends on

Focus on important stuff like:
- events
- waitlists
- user profiles
- QR scanning / event details
- notifications
- data repository / storage layer

## 5.3 Where CRC Cards Go
In the repo:
- `docs/crc/`

Accepted formats:
- PNG images 
- Markdown file

Markdown template:
```markdown
## <ClassName>

**Responsibilities**
- ...
- ...
- ...

**Collaborators**
- ...
- ...
```

---

# 6. Repo Setup Files (Issue Templates)

Pls use the issue templates I made to ensure every issue is consistent.

Location in repo:
- `.github/ISSUE_TEMPLATE/`


Rule:
- If you are creating a user story issue, use the **User Story** template so description + acceptance criteria + points + risk + role are definetly there.
