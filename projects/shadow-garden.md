[← All projects](../README.md)

# Shadow Garden

**An adaptive cybersecurity training platform.** Learners solve realistic attack
and defence labs in isolated environments. A learning engine models what each
person knows and decides what they should practise next, and an AI mentor guides
them along the way.

**Stage:** in active development and running on its own server. Not yet sold,
and not yet tested with outside users.

| Label | Meaning |
|---|---|
| ✅ Working | Exercised end to end on the live platform |
| 🟦 Built | Implemented, not yet proven with real users |
| 🟡 Partial | Some of it works; integration is unfinished |
| ⚪ Planned | Not finished or not started |

## Hands-on labs

Each lab is a scenario with a brief, objectives, a target environment and a way
to prove the result. Topics include offensive security, SOC and detection
engineering, incident response, forensics, networking, system administration,
enterprise infrastructure, industrial systems and purple teaming.

| Feature | What it does | Status |
|---|---|---|
| Isolated environments | Starts containers for each learner, from one target to a multi-host network | ✅ Working |
| Browser access | Linux desktop or terminal in the browser, nothing to install | ✅ Working |
| Role-based workspaces | Different layouts for attackers, SOC analysts, forensics and sysadmins | ✅ Working |
| Automatic grading | Checks the learner's real result and scores objectives, time and hints used | ✅ Working |
| Evidence questions | Ask what the learner found, to separate understanding from luck | 🟡 Partial: being extended lab by lab |
| Written reports | Reports and playbooks scored by a rubric, rules and an LLM | 🟡 Partial: being extended lab by lab |
| Skill verification | Combines flags, answers, commands and reports to confirm a skill | 🟡 Partial: command evidence is not fully connected |
| Command-line client | Works with labs from Linux, macOS or Windows | 🟦 Built |
| AI lab generation | Drafts new labs from templates, with permission and safety checks | 🟦 Built |
| Windows / Active Directory labs | Need dedicated hardware | ⚪ Planned |

## The learning engine

Lab results feed a graph of thousands of small skills linked by prerequisites.

| Algorithm | What it does here | Status |
|---|---|---|
| **BKT**: Bayesian Knowledge Tracing | Estimates the probability that a learner has mastered each skill, updated after each attempt | ✅ Working |
| **KST**: Knowledge Space Theory | Uses prerequisites to find the skills a learner is ready for next | ✅ Working |
| **FSRS**: Free Spaced Repetition Scheduler | Sets a review date for each skill, based on predicted forgetting | ✅ Working (FSRS-4; FSRS-6 built, not the default) |
| **IRT**: Item Response Theory | Relates learner ability to question difficulty | 🟡 Partial: ability estimates run, calibration continues |
| **CAT**: Computerized Adaptive Testing | Placement test that picks each question from earlier answers | 🟡 Partial |
| **ZPD / ZPDES** | Aim for tasks that are neither too easy nor too hard | 🟡 Partial |
| **PFA, MIRT, AKT-lite** | Additional knowledge-tracing and ability models | 🟡 Partial: implemented, not driving the main path |

### How a learner progresses

1. **Starting point:** a placement test or first labs give an initial picture.
2. **Earlier stages:** the skill graph shows which prerequisites are missing.
3. **Practice:** the learner solves a lab, with hints when stuck.
4. **Assessment:** the lab is graded and its result is recorded against the
   skills it covers.
5. **Mastery:** a skill counts as mastered only above a high confidence bar. One
   correct answer is not enough.
6. **Next stages:** the engine points out gaps, teaching material, newly
   unlocked skills and suitable labs.
7. **Review:** skills come back when they are likely to be fading.

## AI mentor and knowledge base

| Feature | What it does | Status |
|---|---|---|
| Lab assistant | Explains concepts using the lab's teaching material, and is designed not to reveal graded answers | ✅ Working |
| Library retrieval (RAG) | Grounds explanations in books, RFCs and official documentation | ✅ Working in the lab assistant |
| Hints | Hints for each objective; using them lowers the score | 🟡 Partial |
| Standalone AI tutor | Answers with citations, using a self-hosted model | 🟡 Partial: needs a dedicated GPU |
| Security knowledge base | MITRE ATT&CK, OWASP, NIST, Sigma, YARA, Atomic Red Team and textbooks | ✅ Working |

## Arena and guilds

| Feature | What it does | Status |
|---|---|---|
| Team and 1v1 matches | Red vs Blue, Red vs Red and Blue vs Blue, role-based or free-form | 🟦 Built |
| Live scoring | Flags, service uptime, King of the Hill, defence events and first blood | 🟦 Built |
| Attack simulator | Generates attacks at several levels for Blue vs Blue matches | 🟦 Built |
| Matchmaking and ratings | Separate ELO ratings by format and role | 🟦 Built |
| Replay and spectating | Match replay with AI analysis, and spectator access for mentors | 🟦 Built |
| Guilds | Red, blue and purple teams with chat, meetings, rankings and match goals | 🟦 Built |

## Practice beyond labs

| Feature | What it does | Status |
|---|---|---|
| Red-team campaigns | Phased penetration tests with findings and reports | 🟦 Built |
| Blue-team incidents | Incident response, indicators of compromise and detection rules | 🟦 Built |
| Adversary emulation | Follows real threat-group attack chains, mapped to MITRE ATT&CK | 🟦 Built |
| Forensics challenges | Investigations of disk, memory, log and network evidence | 🟦 Built |
| Job simulation | A 30-day security internship with daily tasks | 🟦 Built |
| Career tracks and exams | Career paths, certification preparation and timed exams | 🟦 Built |
| Tool library | Tool reference and practice, partly simulated | 🟦 Built |

## Mentors, organisations and progress

| Feature | What it does | Status |
|---|---|---|
| XP and badges | Awarded when labs are completed | ✅ Working |
| Progress views | Skill map, gaps, due reviews, next steps and leaderboards | 🟦 Built |
| Human mentoring | Mentor certification and matching, sessions, student analytics and read-only lab co-view | 🟦 Built |
| Master classes | Live classes with chat and AI-written follow-up | 🟦 Built |
| Organisations | Team management and team analytics | 🟦 Built |
| Payments | Subscriptions and mentor wallet | 🟡 Partial: real payouts are not connected |

## Lab construction is ongoing

New labs are being built and existing ones refined with the same method:

1. Define the skills the lab teaches and their prerequisites.
2. Write the scenario, objectives and assessment.
3. Build the environment and its automatic checks.
4. Test that a correct solution passes and a wrong one fails.
5. Connect the results to the learning engine.

## Tech stack

FastAPI · async SQLAlchemy · PostgreSQL + pgvector · Redis · Next.js 14 ·
WebSockets · Docker · noVNC · RAG
