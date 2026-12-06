# Senior DevOps Behavioral Interview Cheatsheet

This sheet helps you answer non-technical and senior-level questions in a DevOps interview. It gives frameworks, templates, likely questions with answer outlines, and useful English phrases. You fill in your own stories where you see `[your example: …]`. Terms are explained in the glossary at the end.

---

## Contents

1. [What the interviewer looks for](#1-what-the-interviewer-looks-for)
2. [The STAR method](#2-the-star-method)
3. [Your story bank](#3-your-story-bank)
4. [Technical decisions and trade-offs](#4-technical-decisions-and-trade-offs)
5. [Ownership](#5-ownership)
6. [Driving improvements](#6-driving-improvements)
7. [Multi-cloud strategy talking points](#7-multi-cloud-strategy-talking-points)
8. [Working with engineering teams](#8-working-with-engineering-teams)
9. [Communicating with external providers](#9-communicating-with-external-providers)
10. [Incident leadership and blameless culture](#10-incident-leadership-and-blameless-culture)
11. [Mentoring and leading initiatives](#11-mentoring-and-leading-initiatives)
12. [Toil vs projects: how to prioritize](#12-toil-vs-projects-how-to-prioritize)
13. [Saying no and pushing back](#13-saying-no-and-pushing-back)
14. [Behavioral questions with answer outlines](#14-behavioral-questions-with-answer-outlines)
15. [Questions to ask the interviewer](#15-questions-to-ask-the-interviewer)
16. [Useful English phrases for interviews](#16-useful-english-phrases-for-interviews)
17. [Glossary](#17-glossary)

---

## 1. What the Interviewer Looks For

A senior interview tests judgment, not only tools. The interviewer wants proof that you can own systems, make decisions, and work well with people.

| Signal | What it sounds like in your answer |
|---|---|
| **Ownership** | "I noticed…, I took it, I followed it to the end." |
| **Judgment** | "We had options A, B, C. I chose B because… The risk was…" |
| **Impact** | Numbers: cost down 30%, Mean Time To Recovery (MTTR) from 2h to 20 min, deploys from weekly to daily |
| **Influence** | "I wrote a proposal, got feedback, and the team agreed." |
| **Learning** | "This failed. Now I do X differently." |
| **Communication** | Clear, structured, short answers |

- Use "I" for your own actions. Use "we" only for the team result.
- Keep each story to about 2 minutes. The interviewer asks for more detail if they want it.
- Be honest. A real story with a mistake is better than a perfect story that sounds false.

---

## 2. The STAR Method

STAR (Situation, Task, Action, Result) is a structure for a story. It keeps the answer short and makes the result clear.

| Part | What to say | Time |
|---|---|---|
| **S**ituation | Context: company, system, scale, the problem | 15–20 s |
| **T**ask | Your role and the goal | 10–15 s |
| **A**ction | What **you** did, step by step; the decisions and why | 60–75 s |
| **R**esult | Measurable outcome + what you learned | 20–30 s |

Add **L**earning at the end (STAR-L). Senior interviewers often ask, "What do you do differently now?"

### Template
```text
Situation: At [company], we ran [system] on [AWS/GCP/K8s] with [scale].
           The problem was [problem + impact on users/business].
Task:      I was [role]. My goal was to [goal + deadline/constraint].
Action:    First, I [investigated / measured ...].
           Then I [proposed / compared options A and B ...].
           I chose [B] because [reason: cost/reliability/time].
           I [built / rolled out in steps / got buy-in from ...].
Result:    [metric before → after]. [business effect].
Learning:  Next time I [do X earlier / involve Y / measure Z first].
```

### Common mistakes
- Too much Situation and too little Action.
- No numbers in the Result. If you have no exact numbers, give an honest estimate: "about 40% less".
- A team story with no clear personal role.
- Blaming other people or teams.

---

## 3. Your Story Bank

Prepare 6–8 stories before the interview. One good story can answer several questions. Map each story to the themes below.

| Theme | Your story (fill in) | Metric |
|---|---|---|
| Big production incident you led | [your example: …] | [MTTR, users affected] |
| Cost reduction | [your example: …] | [$ or % per month] |
| Difficult technical decision / trade-off | [your example: …] | [result] |
| Improvement you drove across teams | [your example: …] | [adoption, time saved] |
| Conflict or disagreement | [your example: …] | [outcome] |
| Failure or mistake | [your example: …] | [what changed after] |
| Mentoring someone | [your example: …] | [their growth] |
| Migration or big project | [your example: …] | [scope, downtime] |

- Pick stories from the last 2–3 years. Pick ones that match the job description (for example: AWS, GCP, Kubernetes, Terraform, observability, cost, on-call).
- Write the numbers down. You forget them under stress.

---

## 4. Technical Decisions and Trade-offs

A senior engineer must explain why, not only what. Use the same short framework for every decision. It shows structured thinking.

### Decision framework
1. **Context**: what problem, what constraints (time, budget, team, compliance).
2. **Options**: 2–3 real options. "Do nothing" is often a valid option.
3. **Criteria**: what matters here, and in which order.
4. **Decision**: the option and the main reason.
5. **Risks**: what can go wrong and how you reduce the risk.
6. **How to revert**: the rollback path. A decision that is easy to revert can be made fast.

### Criteria to compare
| Criterion | Question to ask |
|---|---|
| **Reliability** | Does it decrease or increase the risk of outages? |
| **Cost** | Cloud cost now and at 10x scale? People cost to run it? |
| **Complexity** | How many new parts? Who can debug it at 3 a.m.? |
| **Time** | How long to deliver? What is the cost of delay? |
| **Team skills** | Does the team know it? How long to learn? |
| **Lock-in** | How hard is it to leave later? |
| **Security / compliance** | Does it meet our requirements? |

### Example in one paragraph
"We needed node autoscaling on Amazon Elastic Kubernetes Service (EKS). The options were Cluster Autoscaler and Karpenter. The criteria were scale-up speed, Spot support and team effort. I chose Karpenter because it started nodes faster and used Spot better. The risk was a new tool for the team. I reduced it with a pilot on one non-critical node pool. The way back was simple: the old node groups stayed in place for two weeks."

### ADR template
An Architecture Decision Record (ADR) is a short document that records one decision. Keep ADRs in the repository next to the code.

```markdown
# ADR-012: Use Karpenter for EKS node autoscaling

Status: Accepted (2025-03-10)
Owner: <name>

## Context
What problem do we solve? What constraints do we have?

## Options considered
1. Option A — pros / cons
2. Option B — pros / cons
3. Do nothing — pros / cons

## Decision
We choose B because ...

## Consequences
- Positive: ...
- Negative / risks: ... and how we reduce them
- How to revert: ...

## Follow-up
- Review date / success metric: ...
```

---

## 5. Ownership

Ownership means you care about the result, not only your task. You follow a problem to the end, even outside your area, and you tell people early when something is at risk.

What ownership looks like:
- You find a problem nobody asked about, and you fix it or raise it with a plan.
- You do not stop at "my part works". You check that the user problem is solved.
- After an incident, you make sure the action items are done.
- You say "I made a mistake" early, and you bring a fix.
- You document and hand over, so the system does not depend on you.

Answer outline:
- **S/T**: "Nobody owned [alerting / Terraform state / cost reports]. It caused [problem]."
- **A**: "I took it. I [measured, proposed, built, documented]."
- **R**: "[metric]. The team now owns it with a clear process."
- `[your example: …]`

---

## 6. Driving Improvements

Good ideas fail without support. A senior engineer proposes a change, gets agreement, delivers in small steps, and measures the result.

### Steps
1. **Find the pain with data**: incident count, deploy time, cost, tickets, on-call pages.
2. **Write a short proposal**: problem, options, recommendation, cost, risks, plan. One or two pages.
3. **Get buy-in**: talk 1:1 with key people first. Ask for feedback before the big meeting. Show what they gain.
4. **Start small**: a pilot with one team or one service. Pick a friendly early adopter.
5. **Measure**: compare before and after. Share the result.
6. **Scale**: roll out to more teams. Make the new way the default (templates, modules).
7. **Remove the old way**: set a date. Help the last teams migrate.

### Answer outline
- "Our [deploys / alerts / Terraform modules] were [problem with number]."
- "I wrote a proposal with [option]. I discussed it with [team leads / manager]."
- "We started with [one service]. After [time], [metric improved]."
- "Then we rolled it out to [N teams]. Result: [number]."
- `[your example: …]`

---

## 7. Multi-cloud Strategy Talking Points

Many companies use more than one provider, for example AWS and GCP, plus Cloudflare or Hetzner. Interviewers want a balanced view: multi-cloud has clear benefits and clear costs.

### When multi-cloud helps
- **Best service per job**: for example BigQuery and GCP AI services for data, AWS for the core application.
- **Business reasons**: acquisitions, customer requirements, data residency, credits or discounts.
- **Negotiation**: less dependence on one vendor.
- **Capacity**: GPUs can be easier to get in one cloud than in another.
- **Edge and cost**: Cloudflare for Content Delivery Network (CDN), Web Application Firewall (WAF) and R2 storage (no egress fees). Hetzner for cheap, steady compute.

### When multi-cloud hurts
- **Complexity**: two Identity and Access Management (IAM) models, two networks, two sets of tools, two on-call skill sets.
- **Egress cost**: moving data between clouds costs money. Keep compute near its data.
- **Lowest common denominator**: if you avoid every managed service to stay portable, you lose the main value of the cloud.
- **Security surface**: more accounts, more identities, more places to misconfigure.
- **Active-active across clouds** is very hard (data consistency, latency). It is seldom worth it.

### Good default position
- "Use each cloud for what it does best. Do not try to make every workload portable."
- "Standardize the layer above the cloud: Terraform modules, Kubernetes, GitOps, OpenTelemetry, one identity provider, one cost view."
- "Plan exit for critical services, but do not pay the full cost of portability for everything."
- "Keep data and compute together. Design cross-cloud traffic on purpose and measure its cost."

---

## 8. Working with Engineering Teams

DevOps exists to help product teams ship safely and fast. A senior DevOps engineer treats the platform as a product and the developers as customers.

### Platform as a product
- Know your users. Talk to developers. Measure their pain (survey, support tickets, onboarding time).
- Have a roadmap and priorities, like a product team.
- Give self-service: templates, Terraform modules, Continuous Integration / Continuous Delivery (CI/CD) pipelines, docs. Avoid tickets as the main interface.
- Measure success: DevOps Research and Assessment (DORA) metrics, time to first deploy for a new service, adoption rate.

### Paved road (golden path)
- The paved road is the recommended, supported way to build, deploy and run a service.
- It is the easiest path, not a forced path. Teams can leave it, but then they own the extra work.
- Example: a service template with Dockerfile, Helm chart, CI pipeline, dashboards, alerts and Service Level Objectives (SLOs) ready.

### Developer experience (DevEx)
- Fast feedback: CI under 10 minutes, preview environments.
- Clear errors and good docs.
- Safe defaults: security, logging, and resource limits come with the template.

### Answer outline: "How do you work with developers who resist a change?"
- Listen first. Find their real concern (time, risk, missing feature).
- Make the new way easier than the old way.
- Show data from a pilot team.
- Help them migrate. Do not only send a deadline.
- `[your example: …]`

---

## 9. Communicating with External Providers

You often open support cases with AWS, GCP, Cloudflare, Hetzner, or a Software as a Service (SaaS) vendor. A clear case gets a fast and correct answer. A vague case gets questions back and loses hours.

### Support case template
```text
Subject: [Severity] [Service] [Short problem] – [Region/Resource]
         Example: [High] EKS – API server timeouts – eu-west-1, cluster prod-eu

1. Impact
   - What is broken: Production API returns 5xx for about 20% of requests.
   - Who is affected: All customers in the EU region.
   - Business impact: Checkout is failing. Revenue loss.

2. Timeline (UTC)
   - 09:12 First alerts (5xx rate above 5%).
   - 09:20 We confirmed the problem starts at the load balancer.
   - 09:45 No change on our side since 08:00 (no deploys, no config changes).

3. Resource details
   - Account/Project ID: ...
   - Resource IDs / ARNs: ...
   - Region / zone: ...
   - Request IDs / error messages: ...

4. What we tried
   - Restarted the ingress pods: no change.
   - Checked security groups and NACLs: no change in 7 days.
   - Moved 10% of traffic to another region: errors stop there.

5. Request
   - Please check the health of [resource] on your side.
   - Please confirm if there is a known issue in [region].
   - We are available on a call now: [phone / chat].
```

### Tips
- Set the correct severity. Do not set "critical" for a non-production problem.
- Give exact IDs and UTC times. The provider cannot help without them.
- Ask one clear question. State what you need: an answer, a fix, a call, or a limit increase.
- Update the case when you learn something new.
- Escalate through your Technical Account Manager (TAM) if the response is too slow for the impact.

### Useful phrases
- "We see the following impact: …"
- "We have not changed anything on our side since …"
- "Could you please confirm whether …?"
- "Could you please escalate this case? It affects our production environment."
- "Please let us know the next update time."
- "Thank you for the quick response. The issue is resolved. We would like a root cause analysis (RCA)."

---

## 10. Incident Leadership and Blameless Culture

In an incident, the team needs one clear leader and calm communication. After the incident, the goal is to learn and fix the system, not to find a person to blame.

### During the incident (Incident Commander role)
1. **Declare** the incident and the severity. Open a channel.
2. **Assign roles**: Incident Commander (IC), operations lead, communications lead, scribe.
3. **Mitigate first, find the root cause later.** Roll back, fail over, scale up, or turn off a feature.
4. **Communicate on a schedule**: status updates every 15–30 minutes, even if there is no news.
5. **Make decisions** with the data you have. Say the decision and the reason aloud.
6. **Close** the incident when the impact stops. Hand over any follow-up work.

### Status update template
```text
[SEV-2] Checkout errors – Update #3 – 10:15 UTC
Impact: ~15% of checkout requests fail (EU only).
Status: Mitigating. We rolled back the 09:05 release. Errors are decreasing.
Next steps: Confirm recovery; check payment queue backlog.
Next update: 10:45 UTC or earlier.
```

### Blameless postmortem
- Ask "what made this possible?", not "who did this?".
- People act on the information they had at the time. Fix the system so the error is hard to make again.
- Content: summary, impact, timeline, root cause and contributing factors, what went well, what went badly, action items with owners and dates.
- Track action items to the end. A postmortem with no follow-up teaches nothing.

### Answer outline: "Tell me about an incident you led."
- **S**: "[service] went down at [time]. Impact: [users/revenue]."
- **T**: "I was on call (L2) and took the IC role."
- **A**: "I [assigned roles / found the recent change / rolled back / informed stakeholders every 20 min]."
- **R**: "Service back in [time]. Postmortem with [N] actions. [Change] prevents it now."
- `[your example: …]`

---

## 11. Mentoring and Leading Initiatives

Senior engineers grow other people. The team must work well when you are on holiday. Mentoring and leading initiatives without formal authority are key senior skills.

### Mentoring
- Pair on real tasks. Let the junior person drive; you guide.
- Ask questions instead of giving answers: "What do you check first?"
- Give them ownership of a small system or a runbook.
- Review their work with clear, kind feedback. Explain the "why".
- Bring them into incidents as scribe, then as operations lead, then as IC.

### Leading an initiative without authority
- Make the goal clear and measurable.
- Split work into small tasks with owners.
- Hold short regular check-ins. Remove blockers.
- Give credit to the team in public.

### Answer outline
- "I mentored [person/role] on [Kubernetes / on-call / Terraform]."
- "I [paired / gave ownership of X / reviewed / joined incidents]."
- "After [months], they [led an incident / own the module / got promoted]."
- `[your example: …]`

---

## 12. Toil vs Projects: How to Prioritize

Toil is manual, repetitive work that does not improve the system. Too much toil stops all improvement work. A senior engineer measures toil and removes it on purpose.

### How to prioritize
1. **Measure** toil: track interrupts, tickets, manual steps, pages per week.
2. **Rank** by cost × frequency. A 5-minute task done 50 times a week is a good target.
3. **Set a budget**: for example, toil under 50% of team time (a common Site Reliability Engineering (SRE) guideline). Protect project time.
4. **Automate the top items** first. Use self-service so requests do not come to the team.
5. **Rotate interrupt duty**: one person handles tickets this week; the others do project work.

### Simple priority matrix
| | Low effort | High effort |
|---|---|---|
| **High impact** | Do now | Plan as a project |
| **Low impact** | Do when free | Do not do |

### Answer outline: "How do you balance operational work and projects?"
- "I measure toil, rotate interrupt duty, and automate the most frequent tasks."
- "Example: [manual access requests / certificate renewals] took [hours/week]. I [automated with …]. Now it takes [less]."
- `[your example: …]`

---

## 13. Saying No and Pushing Back

A senior engineer protects reliability and focus. You must sometimes say no to a request, a deadline, or a risky design. Do it with reasons and an alternative.

### How to push back well
1. **Understand** the request and the real goal behind it. Ask questions.
2. **Explain the cost or risk** with facts: "This adds a single point of failure", "This takes 3 weeks, not 3 days".
3. **Offer alternatives**: a smaller scope, a later date, a safer option.
4. **Let the right person decide** when it is a business trade-off. Make the risk visible in writing.
5. **Disagree and commit**: when the decision is made, support it fully.

### Phrases
- "I understand the goal. My concern is …"
- "We can do it, but then [project X] moves by two weeks. Which is more important?"
- "What if we do a smaller version first, and then …?"
- "I am not comfortable with this in production without [tests / rollback]. Can we add it?"
- "I disagree, but I support the decision. Let us write down the risk and review it in a month."

---

## 14. Behavioral Questions with Answer Outlines

Use STAR for each answer. Fill each placeholder with your own story. Keep each answer to about 2 minutes.

### Q1. "Tell me about yourself."
- Present: role, main stack (AWS, GCP, Kubernetes, Terraform), scale of the systems.
- Past: 1–2 key achievements with numbers.
- Future: why this role. Connect it to what the job description emphasizes (for example: AI services, multi-cloud, ownership).
- `[your example: 60–90 second summary]`

### Q2. "Tell me about a difficult technical decision you made."
- Context and constraints. Options (2–3). Criteria. Decision and the main reason.
- Risks and how you reduced them. How to revert. Result.
- `[your example: …]`

### Q3. "Tell me about the biggest production incident you handled."
- Impact. Your role (IC or responder). How you found the cause. How you mitigated.
- Communication during the incident. Postmortem and lasting fix.
- `[your example: …]`

### Q4. "Tell me about a time you reduced cloud costs."
- Starting cost and how you found the waste (Cost Explorer, billing export to BigQuery, tags).
- Actions: right-sizing, Spot, Savings Plans/CUDs, storage lifecycle, deleting idle resources.
- Result in money per month. How you kept it low (budgets, alerts, ownership tags).
- `[your example: …]`

### Q5. "Tell me about an improvement you drove across teams."
- Pain with data. Proposal. Buy-in. Pilot. Measure. Rollout.
- `[your example: …]`

### Q6. "Tell me about a time you disagreed with a colleague or manager."
- The disagreement and both points of view. You listened and used data.
- How it ended: agreement, compromise, or disagree and commit.
- Keep a respectful tone. No blame.
- `[your example: …]`

### Q7. "Tell me about a mistake you made."
- A real mistake with real impact. Not a fake weakness.
- You owned it fast and fixed it. What you changed so it does not happen again (process, guardrail, test).
- `[your example: …]`

### Q8. "How do you work with development teams that do not follow platform standards?"
- Find out why: the standard is hard, slow, or missing a feature.
- Make the paved road easier. Add guardrails in CI (policy checks) for the hard rules.
- `[your example: …]`

### Q9. "How do you prioritize when everything is urgent?"
- Impact and urgency. Production and security first.
- Make trade-offs visible to the manager. Agree on the order. Communicate what is delayed.
- `[your example: …]`

### Q10. "Tell me about a time you had to learn a new technology quickly."
- Why it was needed. How you learned (docs, small lab, an expert, a pilot).
- How you reduced risk while learning. Result.
- `[your example: …]`

### Q11. "Tell me about a time you mentored someone."
- Who, what skill, how (pairing, ownership, reviews). Their result.
- `[your example: …]`

### Q12. "How did you reduce alert noise or improve on-call?"
- Measure pages per week and the share of actionable pages.
- Delete or downgrade non-actionable alerts. Alert on symptoms and SLOs. Add runbooks.
- Result: fewer pages, faster response, better on-call morale.
- `[your example: …]`

### Q13. "Tell me about a time you said no to a stakeholder."
- The request and the risk. The facts you gave. The alternative you offered. The result.
- `[your example: …]`

### Q14. "Tell me about a large migration you led."
- Scope (for example, to EKS, to Terraform, between clouds). Plan in phases.
- Risk control: pilots, rollback plan, parallel run. Communication. Result (downtime, time, cost).
- `[your example: …]`

### Q15. "What is your view on multi-cloud?"
- Use section 7. Benefits, costs, default position.
- Connect to this company: AWS for core, GCP for data and AI, Cloudflare at the edge, Hetzner for cheap compute.

---

## 15. Questions to Ask the Interviewer

Good questions show that you think like an owner. Ask 2–4 questions. Pick the ones that matter to you.

### About the team and role
- "What does success look like for this role after 6 months?"
- "What is the biggest infrastructure problem right now?"
- "How is the team split between AWS, GCP, and the edge (Cloudflare, Hetzner)?"
- "How large is the platform team, and how many engineers does it support?"

### About operations
- "How does on-call work? How many pages per week does a person get?"
- "How do you run postmortems? Do action items get done?"
- "Do you use SLOs? Who owns them?"

### About technology and decisions
- "How are architecture decisions made and recorded?"
- "What is the state of Terraform? Is all infrastructure in code?"
- "Why AWS and GCP? What runs where, and why?"
- "How do you run the AI workloads today? What are the main pain points with GPUs or cost?"

### About culture and growth
- "How do platform and product teams work together?"
- "How does the company support learning and growth for senior engineers?"
- "What is the next step in the hiring process?"

---

## 16. Useful English Phrases for Interviews

These phrases help you sound clear and polite. Spoken English is less strict than this sheet's written style, so some phrases use "could" and "would".

### Structuring your answer
- "Let me give you some context first."
- "There are three main points."
- "To summarize, …"
- "The short answer is …, and the longer answer is …"

### Explaining trade-offs
- "The main trade-off here is between cost and reliability."
- "Option A is cheaper, but it adds operational work."
- "It depends on [traffic / team size / budget]. If …, I choose A. If …, I choose B."
- "We accepted [risk] because [benefit] was more important at that time."
- "The downside is …. We reduced it by …"
- "This decision is easy to revert, so we moved fast."

### Disagreeing politely
- "I see your point. Another way to look at it is …"
- "I partly agree. My concern is …"
- "In my experience, … Have you seen the same?"
- "Could we test both options on a small scale and compare?"
- "That is a good point. I did not consider that."

### Asking clarifying questions
- "Before I answer, may I ask a few questions about the requirements?"
- "What is the expected traffic or scale?"
- "Is the priority cost, speed, or reliability?"
- "Do you mean [X] or [Y]?"
- "Can I assume that …?"

### When you do not know
- "I have not used that directly. Here is how I approach it: …"
- "I am not sure about the exact number. I can check it. The concept is …"
- "Let me think for a moment."

### Talking about results
- "As a result, we reduced [cost / MTTR / deploy time] by [X]."
- "The main thing I learned was …"
- "If I did it again, I would …"

---

## 17. Glossary

- **ADR (Architecture Decision Record)**: a short document that records one technical decision, its context and its consequences.
- **Blameless postmortem**: an incident review that looks for system causes, not for a person to blame.
- **Buy-in**: agreement and support from the people affected by a change.
- **Disagree and commit**: you state your disagreement, then fully support the final decision.
- **DORA metrics**: four delivery metrics from the DORA program. They are deployment frequency, lead time for changes, change failure rate, time to restore service.
- **Egress**: data that leaves a cloud or region. Providers usually charge for it.
- **IC (Incident Commander)**: the person who leads the incident response and makes decisions.
- **L2 on-call**: the second level of support. It handles issues that the first level cannot fix.
- **Lock-in**: the cost and effort to move away from a vendor or tool.
- **MTTR (Mean Time To Recovery)**: the average time to restore service after a failure.
- **Paved road / golden path**: the recommended, supported way to build and run a service.
- **Platform as a product**: running the internal platform like a product, with users, a roadmap and success metrics.
- **RCA (Root Cause Analysis)**: an analysis that finds why a problem occurred.
- **SLO (Service Level Objective)**: a target for service reliability, for example 99.9% of requests succeed.
- **STAR**: Situation, Task, Action, Result. A structure for behavioral answers.
- **TAM (Technical Account Manager)**: a named contact at the cloud provider for support escalations.
- **Toil**: manual, repetitive operational work that does not improve the system.
