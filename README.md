# 🛠️ Software Engineering Roadmap — 26 Weeks to Job-Ready

A week-by-week plan to pass **SWE internship, junior SDE and new-grad-style** interviews, built
around four projects: **FlowGrid**, **LedgerX**, **ForgeCI** and **FlagForge**.

> **Why this exists.** My résumé already shows years of real work across junior → mid →
> contract software engineering, followed by a period away from SWE. Passing a beginner
> coding screen isn't enough: I need to discuss Java, Spring Boot, PostgreSQL, REST, React,
> TypeScript, Docker, AWS, Redis, testing and Git **naturally and in depth**, and back every
> answer with serious software I've built recently.
> **Nothing in this repo fabricates experience, projects or metrics.** It builds competence and evidence.

## 📍 Start here

| | |
|---|---|
| **Current week** | **[Week 1 — Write Python and Java from a blank file; version it](./weeks/week-01/)** ← *update this link every Monday* |
| **Next checkpoint** | [Checkpoint 4](./checkpoints/checkpoint-04.md) |
| **Start date** | `YYYY-MM-DD` |

**Every day:** open the current week → find today in its *Daily plan* → do the blocks → update [`trackers/dsa-tracker.md`](./trackers/dsa-tracker.md).
**Every Sunday:** end-of-week test → [`trackers/weekly-progress.md`](./trackers/weekly-progress.md) → move the "Current week" link.

The week page tells you which topic guides to read and when, so you don't need to read the rest of
the repo first. Plan for 40–50 hours a week; if you have less, read
[Rules for falling behind](./ROADMAP.md#13-rules-for-falling-behind).

**Two languages, two jobs:** 🐍 **Python** for coding interviews and LeetCode, ☕ **Java** for the
projects and résumé questions.

---

## 🗺️ The plan

| Phase | Weeks | Project | Checkpoints | Done |
|---|---|---|---|---|
| **0 · Foundation: Python, Java, Git, SQL, Spring intro** | [1](./weeks/week-01/) · [2](./weeks/week-02/) · [3](./weeks/week-03/) | Exercises | — | ⬜⬜⬜ |
| **1 · FlowGrid** | [4](./weeks/week-04/) · [5](./weeks/week-05/) · [6](./weeks/week-06/) · [7](./weeks/week-07/) · [8](./weeks/week-08/) | [Fulfillment and inventory platform](./18-projects/flowgrid/) | [CP-4](./checkpoints/checkpoint-04.md) ⬜ · [CP-8](./checkpoints/checkpoint-08.md) ⬜ | ⬜⬜⬜⬜⬜ |
| **2 · LedgerX** | [9](./weeks/week-09/) · [10](./weeks/week-10/) · [11](./weeks/week-11/) · [12](./weeks/week-12/) · [13](./weeks/week-13/) | [Wallet and double-entry ledger](./18-projects/ledgerx/) | [CP-12](./checkpoints/checkpoint-12.md) ⬜ | ⬜⬜⬜⬜⬜ |
| **3 · ForgeCI** | [14](./weeks/week-14/) · [15](./weeks/week-15/) · [16](./weeks/week-16/) · [17](./weeks/week-17/) · [18](./weeks/week-18/) · [19](./weeks/week-19/) | [CI/CD execution platform](./18-projects/forgeci/) | [CP-16](./checkpoints/checkpoint-16.md) ⬜ | ⬜⬜⬜⬜⬜⬜ |
| **4 · FlagForge** | [20](./weeks/week-20/) · [21](./weeks/week-21/) · [22](./weeks/week-22/) · [23](./weeks/week-23/) | [Feature flags and SDK](./18-projects/flagforge/) | [CP-20](./checkpoints/checkpoint-20.md) ⬜ | ⬜⬜⬜⬜ |
| **5 · Polish and interviews** | [24](./weeks/week-24/) · [25](./weeks/week-25/) · [26](./weeks/week-26/) | All four | [CP-24](./checkpoints/checkpoint-24.md) ⬜ | ⬜⬜⬜ |

<sub>Replace ⬜ with ✅ as weeks and checkpoints are completed. Failing a checkpoint doesn't stop the calendar; each has a plan for catching up.</sub>

LeetCode practice runs through all 26 weeks ([order of patterns](./ROADMAP.md#7-dsa-progression)).
Don't wait until Week 26 to apply for jobs: [`JOB_READINESS.md`](./JOB_READINESS.md) says when to
start and for what. The full week-by-week detail is in [`ROADMAP.md`](./ROADMAP.md).

---

## 🎯 The 6-month goal

By Week 24 I can:

- [ ] Solve LeetCode Easies fluently and common Mediums in ≤ 25–30 min **in Python**, explaining approach and Big-O out loud
- [ ] Pass a 70–120 minute OA (Python algorithm problems + debugging/existing-codebase tasks)
- [ ] Write production-style **Java** and build, secure, test and containerize Spring Boot services on PostgreSQL
- [ ] Solve real concurrency problems (inventory reservations, double spending, job leasing) and prove it with tests
- [ ] Use Redis meaningfully (caching, queues, pub/sub, rate limiting) and explain when not to
- [ ] Write SQL — joins, CTEs, window functions — without searching syntax, and read an `EXPLAIN` plan
- [ ] Build typed React clients that talk to my APIs with auth
- [ ] Use Git, Linux, Docker, GitHub Actions and core AWS (IAM, EC2, S3, RDS, CloudWatch) professionally
- [ ] Give a 10–15 minute deep technical explanation of each flagship project without notes
- [ ] Answer résumé-driven technical questions on every technology I list
- [ ] Pass an internship/junior-level interview loop ([Checkpoint 24](./checkpoints/checkpoint-24.md))

---

## 📚 Repository map

<details>
<summary><b>Plan & tracking</b></summary>

| File | Use it for |
|---|---|
| [`ROADMAP.md`](./ROADMAP.md) | The master plan: phases, week table, just-in-time learning map, weighting, structure audit |
| [`weeks/`](./weeks/) | 26 weekly plans with daily schedules, assignments, tests, checklists |
| [`checkpoints/`](./checkpoints/) | Pass/fail gates every 4 weeks, with remediation |
| [`trackers/`](./trackers/) | [DSA](./trackers/dsa-tracker.md) · [Technology](./trackers/technology-tracker.md) · [Projects](./trackers/project-tracker.md) · [Interviews](./trackers/interview-tracker.md) · [Weekly progress](./trackers/weekly-progress.md) |
| [`RESOURCES.md`](./RESOURCES.md) | Curated books, docs, courses, practice sites |

</details>

<details>
<summary><b>Topic guides</b></summary>

| # | Folder | # | Folder |
|---|---|---|---|
| 01 | [Java](./01-java/) | 12 | [AWS](./12-aws/) |
| 02 | [Git](./02-git/) | 13 | [CI/CD](./13-cicd/) |
| 03 | [DSA (Python)](./03-dsa/) | 14 | [CS fundamentals](./14-cs-fundamentals/) |
| 04 | [SQL & databases (incl. Redis)](./04-sql-databases/) | 15 | [System design](./15-system-design/) |
| 05 | [Spring Boot](./05-spring-boot/) | 16 | [Interview prep](./16-interview-prep/) |
| 06 | [REST APIs](./06-rest-apis/) | 17 | [Résumé tech defense](./17-resume-tech-defense/) |
| 07 | [JavaScript & TypeScript](./07-javascript-typescript/) | 18 | [Projects](./18-projects/) |
| 08 | [React](./08-react/) | 19 | [Python](./19-python/) |
| 09 | [Testing](./09-testing/) | 20 | [C++ basics](./20-cpp-basics/) |
| 10 | [Linux](./10-linux/) | 21 | [Debugging & code reading](./21-debugging-code-reading/) |
| 11 | [Docker](./11-docker/) | | |

</details>

<details>
<summary><b>Interview & career</b></summary>

| File | Use it for |
|---|---|
| [`PYTHON_INTERVIEW_CHEATSHEET.md`](./PYTHON_INTERVIEW_CHEATSHEET.md) | Track A: Python syntax, stdlib, Big-O and pattern templates for coding interviews |
| [`RESUME_TECH_DEFENSE.md`](./RESUME_TECH_DEFENSE.md) | Track B: method + readiness matrix for defending every résumé technology |
| [`RESUME_INTERVIEW_QUESTIONS.md`](./RESUME_INTERVIEW_QUESTIONS.md) | 120+ résumé-probing questions with answer outlines |
| [`INTERVIEW_CHECKLIST.md`](./INTERVIEW_CHECKLIST.md) | Before / during / after every interview |
| [`OA_PREP.md`](./OA_PREP.md) | Online-assessment strategy + 8 timed simulation sets |
| [`JOB_READINESS.md`](./JOB_READINESS.md) | When to apply, to what, and how many |
| [`PROJECTS.md`](./PROJECTS.md) · [`PROJECT_SELECTION.md`](./PROJECT_SELECTION.md) | The four projects, scope tiers, and which to feature per role |

</details>

---

## ✅ Rules I follow

1. **Python for coding interviews, Java for engineering.** One Java rep per week; never everything twice.
2. **The repo teaches; I build.** Every milestone: know first → requirements → guidance → acceptance → implement → verify → debug → explain.
3. **One project at a time.** Finish the milestone before starting the next; never start a fifth project.
4. **Every problem gets a status and a review date.** No untracked LeetCode.
5. **Every feature gets a test; every milestone gets a PR; every claim gets a measurement.**
6. **Explain it out loud** before calling it learned.
7. **Honesty:** truthful past work, current skill proven by current code, no invented metrics.
8. **Sustainable pace:** one lighter day and one review day every week. Missing a day is fine; missing reviews is not.
