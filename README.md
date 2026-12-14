
![Logo](./public/FFFFFF-1.png)
# Slooze take home challenge-!!
**ROLE: Software Engineer AI**

# Agentic AI Challenge: Customer Lifecycle Intelligence & Engagement

## 1. Challenge Overview

**Mission:** Build an Agentic AI system that autonomously manages customer engagement throughout the customer lifecycle — from initial onboarding and compliance completion to quarterly performance reviews and relationship management.

### Context

We have an existing CRM containing:
- New customers who require initial engagement and onboarding.
- Existing customers who require periodic engagement and quarterly performance reviews.
- Customer contacts, engagement history, documents, activities, and account information.

### Objective

Move beyond a traditional CRM that stores customer information to an intelligent system that understands customer context, takes action, follows up, and drives customer outcomes.

The system should be capable of planning, executing, monitoring, and adapting multi-step workflows with minimal human intervention.

---

# 2. Core Challenges

## Challenge A: Customer Onboarding

**Journey: Engage → Onboard → Comply**

**Objective:** Convert a newly acquired customer into a fully onboarded, compliance-ready customer.

### Agentic Workflow

#### 1. Customer Intelligence Agent
- Reads CRM data and understands the customer profile.
- Identifies key stakeholders and decision-makers.
- Retrieves relevant engagement history.
- Identifies missing customer information.
- Builds a contextual customer profile.

#### 2. Engagement Agent
- Prepares personalized introduction emails.
- Initiates customer communication.
- Shares onboarding material and relevant documentation.
- Coordinates introductory meetings.
- Tracks customer responses and engagement.

#### 3. Compliance Agent
- Identifies mandatory compliance requirements.
- Prepares and shares compliance checklists.
- Collects required documents.
- Validates document completeness and validity.
- Identifies missing, expired, or inconsistent information.
- Requests corrections or additional documentation.

#### 4. Follow-up Agent
- Tracks pending customer actions.
- Sends contextual reminders.
- Responds to routine customer queries using approved knowledge sources.
- Monitors delays and identifies bottlenecks.
- Escalates unresponsive customers or exceptions.

#### 5. Onboarding Coordinator Agent
- Monitors onboarding milestones.
- Coordinates activities across stakeholders.
- Updates CRM records and onboarding status.
- Generates an onboarding completion report.
- Identifies outstanding actions before onboarding closure.

### Expected Outcome

A customer progresses from:

`NEW_CUSTOMER → ENGAGEMENT_INITIATED → ONBOARDING_IN_PROGRESS → COMPLIANCE_PENDING → ONBOARDING_COMPLETED`

The CRM should maintain the latest engagement history, compliance status, pending actions, and onboarding milestones.

---

## Challenge B: Quarterly Customer Performance Review

**Journey: Measure → Understand → Improve**

**Objective:** Conduct quarterly performance surveys, understand customer satisfaction, identify risks, and generate actionable improvement plans.

### Agentic Workflow

#### 1. Customer Context Agent
- Retrieves customer history and account information.
- Reviews previous quarterly assessments.
- Retrieves product usage and adoption metrics.
- Identifies open support tickets and unresolved issues.
- Reviews previous commitments and improvement plans.

#### 2. Survey Intelligence Agent
- Generates personalized quarterly surveys.
- Uses customer profile and historical feedback to tailor questions.
- Identifies relevant performance indicators.
- Avoids asking repetitive or irrelevant questions.
- Prepares survey communication.

#### 3. Engagement Agent
- Distributes quarterly surveys.
- Tracks survey responses.
- Follows up with non-respondents.
- Coordinates quarterly review meetings.
- Captures additional customer feedback.

#### 4. Performance Analyst Agent
- Analyses survey responses.
- Compares current performance against previous quarters.
- Identifies satisfaction trends.
- Detects recurring problems and unresolved issues.
- Identifies improvement opportunities.
- Highlights potential customer churn risks.

#### 5. Customer Success Agent
- Creates actionable improvement plans.
- Recommends corrective actions.
- Assigns responsible owners.
- Establishes timelines and milestones.
- Tracks progress against previous commitments.

#### 6. Executive Reporting Agent
- Generates quarterly customer health reports.
- Summarizes customer satisfaction and performance.
- Highlights risks and improvement opportunities.
- Updates CRM customer health scores.
- Recommends next-best actions.

### Expected Outcome

Every existing customer should have:

- A completed quarterly performance survey.
- A customer health assessment.
- A comparison against previous quarters.
- Identified risks and improvement opportunities.
- An actionable improvement plan.
- A scheduled follow-up where necessary.

---

# 3. Agentic AI Architecture

The challenge is not to build independent chatbots. It is to build an orchestrated system where agents can reason, collaborate, use tools, and complete tasks.

## Architecture Components

### A. CRM — Customer Intelligence Layer

The CRM acts as the primary source of customer information.

Data includes:
- Customer profiles.
- Contacts and stakeholders.
- Account information.
- Engagement history.
- Email conversations.
- Documents and compliance records.
- Activities and commitments.
- Product usage and performance metrics.
- Previous surveys and assessments.

### B. Orchestrator Agent

The orchestrator is responsible for managing the overall workflow.

Responsibilities:
- Understand the assigned objective.
- Identify the appropriate customer journey.
- Retrieve relevant customer context.
- Break objectives into actionable tasks.
- Delegate tasks to specialized agents.
- Monitor execution.
- Handle exceptions and retries.
- Determine the next best action.
- Escalate decisions requiring human intervention.

### C. Specialized Agents

**Onboarding Agents**
- Customer Intelligence Agent
- Engagement Agent
- Compliance Agent
- Follow-up Agent
- Onboarding Coordinator Agent

**Customer Success Agents**
- Customer Context Agent
- Survey Intelligence Agent
- Engagement Agent
- Performance Analyst Agent
- Customer Success Agent
- Executive Reporting Agent

### D. Tools and Integrations

Agents should be able to interact with external systems through controlled tools.

Potential integrations:
- CRM APIs.
- Email.
- Calendar and meeting scheduling.
- Document storage.
- Document processing and validation.
- Survey platforms.
- Customer support systems.
- Product analytics.
- Notification services.
- Reporting and dashboards.

### E. Human-in-the-Loop

Human intervention should be available for:
- Sensitive customer communications.
- Compliance exceptions.
- External commitments.
- Negative customer feedback.
- High-risk customer accounts.
- Decisions outside the agent's authority.

---

# 4. End-to-End Workflow Examples

## Workflow A: New Customer Onboarding

**Trigger:** A new customer is created in the CRM.

1. Orchestrator detects the new customer.
2. Customer Intelligence Agent retrieves customer context.
3. Engagement Agent prepares an introductory email.
4. Human approves the initial communication, if required.
5. Engagement Agent sends the email.
6. Follow-up Agent monitors customer responses.
7. Compliance Agent identifies required documents.
8. Compliance Agent shares the checklist.
9. Customer submits documents.
10. Compliance Agent validates submissions.
11. Missing or invalid documents trigger targeted follow-ups.
12. Onboarding Coordinator tracks completion.
13. CRM is updated with milestones and status.
14. Onboarding completion report is generated.

## Workflow B: Quarterly Customer Review

**Trigger:** A customer's quarterly review becomes due.

1. Orchestrator identifies customers due for review.
2. Customer Context Agent retrieves account history.
3. Performance Analyst reviews available customer metrics.
4. Survey Intelligence Agent generates a personalized survey.
5. Engagement Agent distributes the survey.
6. Follow-up Agent tracks responses and sends reminders.
7. Performance Analyst evaluates responses.
8. Customer Success Agent identifies improvement opportunities.
9. Customer Success Agent generates an action plan.
10. Human reviews critical findings and approves interventions.
11. Executive Reporting Agent generates the quarterly report.
12. CRM is updated with customer health and review status.
13. Follow-up actions are scheduled for the next quarter.

---

# 5. Test Scenarios

The following scenarios should be used to evaluate the agent's ability to handle real-world uncertainty.

| Scenario | Expected Agent Behaviour |
|---|---|
| Customer doesn't respond | Schedule contextual follow-ups |
| Customer submits incomplete documents | Identify missing items and request them |
| Document is expired | Flag it and request a valid replacement |
| Customer asks a compliance question | Retrieve relevant policy and respond |
| Customer gives negative feedback | Identify the issue and escalate |
| Customer reports an unresolved issue | Link it to the existing issue and track resolution |
| Survey response is incomplete | Ask targeted follow-up questions |
| Customer health declines | Flag account risk and recommend intervention |
| Customer disputes a performance assessment | Retrieve supporting data and escalate for review |
| Customer completes all pending activities | Update CRM and advance the workflow |
| Customer responds with a new requirement | Reassess the plan and create the required task |

---

# 6. Implementation Timeline

Suggested implementation duration: **2 weeks**

| Timeline | Deliverable |
|---|---|
| Days 1–2 | CRM integration and customer context retrieval |
| Days 3–4 | Agent orchestration and task planning |
| Days 5–6 | Initial engagement and email workflows |
| Days 7–8 | Compliance collection and validation |
| Days 9–10 | Quarterly survey generation and distribution |
| Days 11–12 | Performance analysis and customer health assessment |
| Days 13–14 | End-to-end autonomous execution and evaluation |

---

# 7. Evaluation Framework

The challenge should be evaluated based on actual execution, not just the quality of AI-generated responses.

| Evaluation Parameter | Weight | What to Evaluate |
|---|---:|---|
| Autonomy | 25% | Can the system independently plan and execute tasks? |
| Context Intelligence | 20% | Does it understand customer history and context? |
| Workflow Execution | 20% | Can it complete multi-step workflows? |
| Decision-Making | 15% | Can it handle exceptions and determine next actions? |
| CRM Integration | 10% | Does it maintain accurate CRM records? |
| Human Oversight | 10% | Does it know when to seek approval or escalate? |
| **Total** | **100%** | |

---

# 8. Non-Negotiable Agentic AI Capabilities

The implementation must demonstrate the following capabilities:

### 1. Goal-Oriented
Given an objective such as "Complete onboarding for Customer A", the agent should independently determine the necessary steps.

### 2. State-Aware
The agent must understand the current state of each customer journey, including completed tasks, pending actions, previous interactions, and outstanding commitments.

### 3. Tool-Using
The agent must execute real actions:
- Send emails.
- Read and process documents.
- Schedule meetings.
- Collect survey responses.
- Update CRM records.
- Generate reports.

### 4. Adaptive
The agent must adapt its plan based on:
- Customer responses.
- Missing information.
- Unexpected requirements.
- Delays.
- Negative feedback.
- Changes in customer priorities.

### 5. Accountable
The system must maintain an audit trail of:
- Decisions made.
- Actions executed.
- Information retrieved.
- Tasks completed.
- Approvals received.
- Exceptions encountered.
- Final outcomes.

---

# 9. Final Challenge: Autonomous Customer Lifecycle Management

## Mission

Build one intelligent Customer Lifecycle Agent with two distinct workflows:

### Journey 1: Acquire & Onboard

`New Customer → Engagement → Onboarding → Compliance → Completion`

Objective: Move new customers from initial engagement to compliance-ready onboarding.

### Journey 2: Retain & Grow

`Existing Customer → Quarterly Review → Performance Assessment → Improvement Plan → Follow-up`

Objective: Continuously monitor customer satisfaction, performance, and relationship health.

### Shared Intelligence Layer

Both journeys must use a common customer intelligence layer containing:

- Customer memory.
- Interaction history.
- Stakeholder information.
- Commitments and pending actions.
- Documents and compliance records.
- Performance metrics.
- Customer health.
- Next-best-action recommendations.

## Ultimate Test

Give the agent 100 CRM customer records containing a mixture of new and existing customers.

Ask it to:
1. Identify the appropriate lifecycle journey for each customer.
2. Determine the next best action.
3. Create and execute the required workflows.
4. Engage customers through appropriate communication channels.
5. Track responses and pending activities.
6. Adapt workflows based on customer interactions.
7. Update CRM records.
8. Generate reports and identify exceptions.

Run the system over a simulated quarter.

### Measure

- How many customer journeys were successfully advanced?
- How many tasks were completed without manual intervention?
- How many follow-ups were executed correctly?
- How accurately were compliance documents validated?
- How effectively were customer risks identified?
- How accurately was the CRM updated?
- How many exceptions were correctly escalated?

**The ultimate objective is to build an AI system that doesn't just tell us what needs to be done — it actually gets the work done.**


---


## 📤 Submission
Provide a public or private GitHub repository containing your solution.
Your repository should include:
- README.md
  - Setup instructions
  - How to run the project
  - Dependencies used
  - Architecture overview
  - Design decisions and trade-offs
- agent/
- requirements.txt or package.json
**The repository should include clear instructions to run the project locally.**

> 💡 **Tip:** Creativity in your data analysis approach and depth in your insights will be rewarded. Think of this as a mini day-to-day job at Slooze.

## Connect with Us:

Reach out to **[interview@slooze.xyz](mailto:interview@slooze.xyz)** to submit your solutions or if you may have any questions related to the challenege

## © Copyright Notice

**© Slooze. All Rights Reserved.**

Please do not share or distribute this material outside the intended evaluation process.  
For queries, contact us !!
