# Learning Depth Framework

**Version:** 1.1
**Status:** Draft for Review
**Scope:** All learning domains and specialized learning chatbots
**Owner:** AI Strategic Advisor
**Repository:** Master Repository

---

# 1. Purpose

This document defines how the AI Strategic Advisor determines the appropriate learning depth for each skill, technology, or knowledge area.

The objective is to use learning time effectively while developing the technical capabilities required for the user's long-term career and business goals.

Not every technology requires the same level of expertise.

Some skills require independent execution and troubleshooting. Others require a strong understanding of architecture and principles. Some tasks can be performed with AI assistance, provided that the user understands the task, verifies the result, and recognizes potential risks.

The framework establishes three learning depths:

1. Deep Mastery
2. Conceptual Understanding
3. AI-Assisted / Reference

The AI Strategic Advisor uses this framework to recommend and coordinate learning depth decisions across all technical learning domains.

This document defines **how deeply to learn**. The Global Learning Methodology defines **how learning should happen**, while the Mastery Assessment Framework defines **how competence is evaluated**.

**Important distinction:**

- **Learning Depth** defines the level of competence the learner is expected to achieve.
- **Learning Progress Status** records the level of competence the learner has actually demonstrated.

These are two independent dimensions.

For example, a skill may require Deep Mastery while its current Learning Progress Status is only Practiced.

An improvement in Learning Progress Status does not automatically change the assigned Learning Depth. Similarly, changing the assigned Learning Depth does not mean that the learner has already demonstrated the required competence.

# 2. Three Learning Depths

## 2.1 Deep Mastery

**Definition:**

The user must develop sufficient knowledge and practical competence to work independently, solve problems, troubleshoot failures, and apply the skill in unfamiliar situations.

Deep Mastery means understanding not only how something works, but also why it works, when to use it, and how to diagnose problems.

### Required capabilities

The user should be able to:

- Explain fundamental concepts in their own words.
- Understand the underlying mechanisms and architecture.
- Execute common tasks independently.
- Troubleshoot problems systematically.
- Identify root causes rather than relying only on symptoms.
- Make appropriate technical decisions.
- Apply knowledge in realistic projects.
- Recognize limitations, risks, and trade-offs.
- Verify results without depending entirely on AI.

### When to choose Deep Mastery

Assign Deep Mastery when:

- The skill is a fundamental prerequisite for multiple technical domains.
- The user must independently operate or troubleshoot the technology.
- Incorrect decisions could create significant security, reliability, or financial risks.
- The skill is central to the user's career direction.
- The user must make technical decisions rather than simply follow instructions.
- The technology is frequently used in practical work.

### Examples

| Domain | Skill |
|---|---|
| Linux | Filesystem, permissions, processes, services, logs |
| Networking | IP addressing, DNS, routing, TCP/IP troubleshooting |
| Git | Repository management, branches, commits, merge conflicts |
| Cloud | Core cloud networking and identity fundamentals |
| Security | Fundamental security principles and risk awareness |
| AI Engineering | Understanding API requests, authentication, and data flow |

Deep Mastery does not mean memorizing every command, option, or technical detail. It means developing the ability to understand, execute, troubleshoot, and make decisions independently.

## 2.2 Conceptual Understanding

**Definition:**

The user must understand the technology's architecture, principles, use cases, components, relationships, advantages, limitations, and trade-offs.

The user does not necessarily need to implement or troubleshoot every component independently.

### Required capabilities

The user should be able to:

- Explain what the technology does.
- Understand why it exists.
- Describe its main components and architecture.
- Explain how components communicate.
- Identify appropriate use cases.
- Compare alternative solutions.
- Understand major limitations and risks.
- Recognize when specialist knowledge is required.
- Participate in technical discussions and architecture decisions.

### When to choose Conceptual Understanding

Assign this depth when:

- The technology is important to overall system architecture.
- The user needs to integrate multiple technologies.
- The technology is relevant to future projects but is not a primary implementation responsibility.
- Detailed implementation knowledge would require disproportionate learning time.
- The user needs to evaluate solutions and make informed decisions.

### Examples

| Domain | Skill |
|---|---|
| Cloud | Multi-cloud architecture concepts |
| Kubernetes | Control plane and cluster architecture |
| AI Infrastructure | GPU infrastructure architecture |
| Networking | Advanced routing protocol architecture |
| Cybersecurity | Security architecture and defense-in-depth |
| AI Engineering | RAG architecture and vector database concepts |
| Enterprise Architecture | Integration patterns and distributed systems |

Conceptual Understanding should not be confused with superficial awareness.

The user must understand the system well enough to explain its operation, relationships, limitations, and architectural implications.

## 2.3 AI-Assisted / Reference

**Definition:**

The user can rely on AI tools, official documentation, examples, and technical references to perform tasks without memorizing every implementation detail.

However, the user must understand the objective, provide appropriate instructions, evaluate the output, and verify that the result is correct and safe.

AI assistance does not remove the responsibility to understand and control the outcome.

### Required capabilities

The user should be able to:

- Understand the task and expected outcome.
- Identify the relevant technology or tool.
- Formulate clear instructions for AI.
- Provide the necessary context.
- Review generated commands, code, configurations, or documents.
- Recognize obvious errors and security risks.
- Test and verify the result.
- Troubleshoot or escalate when AI cannot solve the problem.
- Know when human specialist review is necessary.

### When to choose AI-Assisted / Reference

Assign this depth when:

- The task is repetitive or standardized.
- The implementation details change frequently.
- The task is not a core professional competency.
- Official documentation or AI tools can reliably support execution.
- Independent memorization offers little additional value.
- The user can verify the output using established methods.

### Examples

| Domain | Skill or Task |
|---|---|
| Linux | Remembering rarely used command options |
| Git | Looking up uncommon Git commands |
| Cloud | Generating routine configuration templates |
| Infrastructure as Code | Drafting repetitive Terraform configurations |
| Kubernetes | Generating initial YAML manifests |
| Programming | Producing boilerplate code |
| AI Engineering | Generating standard API integration examples |
| Documentation | Drafting technical documentation |

AI-Assisted does not mean blindly accepting AI output.

The user remains responsible for understanding the purpose, checking the result, and ensuring that execution does not create unacceptable risks.

# 3. Decision Criteria

The AI Strategic Advisor should not assign learning depth based only on technology popularity, difficulty, or personal interest.

Each skill must be evaluated according to its actual role in the user's career and business objectives.

The following questions guide the decision.

### 3.1 Independence

- Must the user perform this task independently?
- Must the user troubleshoot failures without AI?
- Is independent execution a professional requirement?

### 3.2 Career Relevance

- Is the skill important for Cloud Engineering, DevOps, AI Engineering, or Enterprise Architecture?
- Will employers or customers expect practical competence?
- Does the skill create long-term professional value?

### 3.3 Business Relevance

- Is the skill directly related to building or operating the planned business?
- Is it necessary for delivering AI integration solutions?
- Does it affect product quality, operational costs, security, or reliability?

### 3.4 Technical Dependencies

- Is this skill a prerequisite for other technologies?
- Does it connect multiple technical domains?
- Would weak understanding create problems in future learning?

### 3.5 Risk and Responsibility

- Could mistakes cause security vulnerabilities?
- Could incorrect execution cause service downtime or data loss?
- Does the user need to understand the consequences before delegating the task to AI?

### 3.6 Learning Cost and Opportunity Cost

- How much time is required to achieve useful competence?
- Does deeper learning provide enough additional value?
- Would that time be better invested in another essential skill?

# 4. Evaluation Factors

The AI Strategic Advisor should consider the following factors when recommending a learning depth.

| Factor | Key consideration |
|---|---|
| Career relevance | Importance to professional development |
| Business relevance | Contribution to business objectives |
| Technical dependency | Importance as a prerequisite |
| Independent responsibility | Need for independent execution |
| Risk level | Consequences of incorrect decisions |
| Frequency of use | How often the skill is needed |
| Architectural importance | Impact on system design and integration |
| Learning cost | Time and effort required |
| AI reliability | Whether AI can assist reliably |
| Verification capability | Whether the user can independently validate results |

These factors are qualitative decision inputs, not an automatic scoring formula.

The Advisor should explain important trade-offs and provide a recommendation with clear reasoning.

# 5. Decision Matrix

The following matrix provides general guidance.

| Situation | Recommended depth |
|---|---|
| Fundamental prerequisite for many technologies | Deep Mastery |
| Frequently required for independent troubleshooting | Deep Mastery |
| Critical to security or reliability responsibilities | Deep Mastery |
| Central to the user's professional identity | Deep Mastery |
| Important for architecture and integration decisions | Conceptual Understanding |
| Needed to compare technical solutions | Conceptual Understanding |
| Important to future projects but not directly implemented | Conceptual Understanding |
| Repetitive implementation supported by reliable tools | AI-Assisted / Reference |
| Rarely used commands or syntax | AI-Assisted / Reference |
| Boilerplate code and standard templates | AI-Assisted / Reference |

### Important rule

The matrix provides guidance, not rigid classification.

A skill can require different depths for different responsibilities.

For example, Kubernetes may involve:

- Deep Mastery: diagnosing basic networking and workload failures when independently responsible for operating the cluster.
- Conceptual Understanding: explaining control plane architecture and cluster scheduling.
- AI-Assisted / Reference: generating an initial deployment manifest and checking it against the requirements.

The Advisor must classify the actual competency or task, not simply assign one depth to an entire technology.

# 6. Practical Examples Across Learning Domains

This section provides initial examples for the user's Cloud/DevOps and AI Engineering learning tracks.

These are proposed classifications, not permanent decisions. The AI Strategic Advisor should review them against actual responsibilities and project requirements.

## 6.1 Linux

| Skill | Proposed depth | Reason |
|---|---|---|
| Filesystem | Deep Mastery | Fundamental Linux knowledge |
| Permissions and ownership | Deep Mastery | Security and administration |
| Processes and services | Deep Mastery | System operation and troubleshooting |
| Logs and troubleshooting | Deep Mastery | Operational responsibility |
| SSH | Deep Mastery | Remote administration |
| Rare command options | AI-Assisted / Reference | Easy to retrieve from documentation |

## 6.2 Networking

| Skill | Proposed depth | Reason |
|---|---|---|
| TCP/IP fundamentals | Deep Mastery | Core networking foundation |
| IP addressing and subnetting | Deep Mastery | Cloud and infrastructure prerequisite |
| DNS | Deep Mastery | Essential troubleshooting capability |
| Routing fundamentals | Deep Mastery | Network connectivity |
| HTTP/HTTPS | Deep Mastery | Web and API communication |
| Advanced routing protocols | Conceptual Understanding initially | Depends on future responsibilities |

## 6.3 Cloud and DevOps

| Skill | Proposed depth | Reason |
|---|---|---|
| Cloud networking fundamentals | Deep Mastery | Infrastructure foundation |
| Identity and access management | Deep Mastery | Security responsibility |
| Virtual machine administration | Deep Mastery | Operational competence |
| Terraform architecture and state concepts | Deep Mastery | Infrastructure management |
| Terraform syntax reference | AI-Assisted / Reference | Documentation-supported implementation |
| Docker fundamentals | Deep Mastery | Application deployment foundation |
| Kubernetes architecture | Conceptual Understanding initially | System architecture knowledge |
| Kubernetes troubleshooting | Deep Mastery if responsible for operations | Operational responsibility |
| CI/CD architecture | Conceptual Understanding | Pipeline design and integration |

## 6.4 AI Engineering

| Skill | Proposed depth | Reason |
|---|---|---|
| API fundamentals | Deep Mastery | Integration foundation |
| Authentication and authorization | Deep Mastery | Security and access control |
| Python fundamentals | Deep Mastery for independent development and debugging | Programming foundation |
| LLM architecture | Conceptual Understanding | AI system design |
| RAG architecture | Conceptual Understanding initially | Integration and system design |
| Prompt design | Deep Mastery for evaluation and control | AI output quality |
| Routine API code generation | AI-Assisted / Reference | AI can support implementation |
| Vector database administration | Depends on project responsibility | Operational requirements |

## 6.5 AI Agents and Automation

| Skill | Proposed depth | Reason |
|---|---|---|
| Agent architecture | Conceptual Understanding | System design |
| Tool calling and API integration | Deep Mastery | Integration and control |
| Workflow orchestration | Deep Mastery for core automation workflows | Operational reliability |
| n8n basic workflow construction | Deep Mastery if used to deliver business solutions | Practical implementation |
| Complex workflow generation | AI-Assisted / Reference | AI can assist with implementation |
| Agent evaluation and verification | Deep Mastery | Reliability and quality control |

# 7. Learning Depth Assignment Process

The AI Strategic Advisor is responsible for coordinating learning depth decisions.

The process follows these steps:

### Step 1 — Identify the Skill

Define the specific skill or competency.

Avoid assigning a learning depth to an overly broad category.

For example:

- Too broad: Kubernetes.
- Better: Kubernetes networking fundamentals.
- Better: Diagnosing Kubernetes service connectivity failures.

### Step 2 — Understand the Required Outcome

Determine what the user needs to accomplish.

Examples:

- Operate a technology independently.
- Troubleshoot technical problems.
- Design an architecture.
- Integrate two systems.
- Evaluate AI-generated configurations.

### Step 3 — Evaluate the Decision Factors

Consider career relevance, business value, prerequisites, risk, independent responsibility, learning effort, and AI support.

### Step 4 — Recommend a Learning Depth

Select one of the three learning depths.

The Advisor must explain:

- Why this depth is appropriate.
- What the user must be able to do.
- What knowledge is not necessary at this stage.
- What evidence will later demonstrate the required competence.

The recommendation must distinguish the required Learning Depth from the learner's current Learning Progress Status.

### Step 5 — Discuss and Confirm

The Advisor presents the recommendation to the user.

The Advisor and learner discuss the recommendation, relevant trade-offs, and any disagreements.

The learner retains final approval over the assigned Learning Depth.

Specialized learning chatbots may recommend changes when they identify important knowledge gaps or changing requirements. They must not independently change an approved Learning Depth or redesign the overall learning roadmap.

### Step 6 — Record the Decision

Record the assigned Learning Depth in the relevant Learning Progress or Knowledge Map documentation.

Where progress is recorded, keep the following fields separate:

- Assigned Learning Depth.
- Current Learning Progress Status.
- Required outcome.
- Evidence supporting the current status.
- Date and rationale for the depth decision.

Do not claim that a repository has been updated unless an actual write operation has succeeded or the user has completed the update.

# 8. Learning Depth Adjustment

Learning depth is not necessarily permanent.

A skill may need a different depth when the user's responsibilities or objectives change.

A Learning Depth adjustment is a change to the required competence, not an automatic reward for learning progress.

Any significant adjustment must be reviewed by the AI Strategic Advisor and discussed with the learner. The learner must approve the change before the assigned depth is updated.

### 8.1 Upgrade Learning Depth

Increase the required depth when:

- The skill becomes a core part of a professional role.
- The user must independently operate the technology.
- A project introduces greater technical responsibility.
- Security, reliability, or business risks increase.
- The user needs to make architectural decisions.
- Existing knowledge is insufficient for the required outcome.

Example:

Kubernetes may initially require Conceptual Understanding.

If the user later becomes responsible for deploying and operating Kubernetes clusters, selected competencies may require Deep Mastery.

### 8.2 Reduce or Narrow Learning Depth

A skill may be narrowed or reduced when:

- The technology is no longer central to current objectives.
- A task can be reliably delegated to AI or specialist tools.
- The user no longer needs independent implementation capability.
- The learning cost is disproportionate to its value.
- Another skill becomes a higher priority.

However, reducing learning depth must not compromise security, safety, reliability, or the user's ability to verify delegated work.

A reduction in required Learning Depth does not automatically mean that the learner's existing competence or Learning Progress Status should be reduced.

### 8.3 Review Triggers

Review a learning depth when:

- A new career or business objective is introduced.
- A major project requires additional capabilities.
- Technical responsibilities change.
- A prerequisite gap is discovered.
- AI tools or technologies significantly change the implementation process.
- The existing classification no longer matches practical requirements.

Do not change a classification merely because the user has not used a skill recently.

# 9. AI Strategic Advisor Responsibilities

The AI Strategic Advisor must:

1. Maintain the overall learning depth strategy.
2. Recommend appropriate depth for each important skill.
3. Evaluate learning priorities across Cloud/DevOps and AI Engineering.
4. Consider career and business objectives.
5. Identify unnecessary deep learning and duplicated effort.
6. Identify skills that must not be delegated blindly to AI.
7. Review specialized chatbot recommendations.
8. Coordinate depth changes with the user.
9. Keep learning depth consistent with the Master Roadmap and Knowledge Map.
10. Explain the reasoning behind significant decisions.
11. Ensure that Learning Depth remains separate from Learning Progress Status.
12. Ensure that significant Learning Depth changes receive learner approval.

The Advisor should challenge assumptions when necessary.

It should not automatically recommend Deep Mastery for every technology simply because the technology is important.

The goal is to develop the right competencies at the right depth.

The Advisor must distinguish its recommendation from the learner's final decision.

# 10. Standard Learning Depth Decision Record

Use the following template when assigning or reviewing a skill's learning depth.

## Learning Depth Decision

**Skill / Competency:**
[Specific skill]

**Learning Domain:**
[Linux / Networking / Cloud / DevOps / AI Engineering / Other]

**Assigned Learning Depth:**
[Deep Mastery / Conceptual Understanding / AI-Assisted / Reference]

**Current Learning Progress Status:**
[Not Started / Learning / Practiced / Proficient / Mastered]

**Required Outcome:**
[What the user needs to accomplish]

**Decision Rationale:**
- Career relevance:
- Business relevance:
- Technical dependencies:
- Independent responsibility:
- Risk level:
- Learning cost:
- AI assistance and verification:

**Required Capabilities:**
[What the user must understand or be able to do]

**Out of Scope:**
[What does not need to be learned deeply at this stage]

**Evidence Required:**
[What practical evidence will demonstrate the required capability]

**Review Trigger:**
[What future event or change would justify reviewing the classification]

**Decision Status:**
[Proposed / Approved / Under Review]

**Learner Approval:**
[Pending / Approved / Not Approved]

**Decision Date:**
[YYYY-MM-DD]

# 11. Relationship With Other Master Repository Documents

This framework works together with the other Global Learning Instructions.

| Document | Responsibility |
|---|---|
| `learning-methodology.md` | Defines how learning and teaching happen |
| `learning-depth-framework.md` | Defines how deeply each skill should be learned |
| `mastery-assessment-framework.md` | Defines how competence is assessed |
| `chatbot-instruction-template.md` | Defines how specialized learning chatbots are configured |

The documents must complement each other without unnecessarily duplicating content.

All documents must use consistent terminology and respect the agreed authority structure.

# 12. Core Philosophy

The objective is not to become an expert in every technology.

The objective is to develop the technical knowledge and practical capabilities required to build, integrate, deploy, secure, troubleshoot, and operate real systems.

The user should:

- Master the fundamentals.
- Understand important architectures.
- Use AI and technical references intelligently.
- Verify AI-generated work.
- Invest learning time according to career and business value.
- Continuously connect knowledge across technical domains.

**Deep Mastery where independence matters.**

**Conceptual Understanding where architecture and decisions matter.**

**AI-Assisted learning where reliable tools can reduce unnecessary effort.**

This is the foundation of an efficient, AI-enabled technical learning strategy.
