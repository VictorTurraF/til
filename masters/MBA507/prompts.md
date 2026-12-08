# MBA507 Assessment 1 — Record of generative AI use

Prompts and responses translated from Portuguese into Australian English.

## 1. Finding job advertisements

**User prompt**

Mate, there’s an AGENTS.md now. Could you search for a reasonable number of jobs that fit the assessment and save them? Markdown is fine too. Save them in a folder in this project and mention it in AGENTS.md as well.

**Assistant response**

I’ll check what the assessment asks for and use those criteria to look for Graduate and Junior Software Engineer roles. Then I’ll save the selection in Markdown in the project and add the path to `AGENTS.md`.

Mate, I saved **six early-career roles**, four of them in Perth, in the [README.md in the jobs folder](vagas/README.md) and added the path to [AGENTS.md](AGENTS.md). Each entry has the advertisement link, the application status, the explicit requirements and an example of an implied requirement for you to assess.

**I’d start with Synergy for the assessment.** It’s a *Junior Software Engineer* role in Perth that calls for APIs, Git, testing and collaboration with business teams. You could use the affiliates dashboard to show how you translated merchants’ and affiliates’ needs into permissions and features. The advertisement also presents observability and distributed systems as areas for development. Applications closed on **15 November 2026**. [Synergy advertisement and closing date, WORK180](https://work180.com/en-au/for-women/employer/synergy/job/1088323/junior-software-engineer)

If you’d prefer an **advertisement that was accepting applications when I checked**, the *Frontend Engineer Graduate* role at **TikTok LIVE** in Sydney fits your experience with components, responsive interfaces and web performance. The company requires availability to start by the end of 2027. [TikTok careers](https://lifeattiktok.com/search/7615005577716730117)

For **Step 1**, just choose **one** of the six and include a copy or screenshot of the original advertisement in Word. The Markdown file is there to help you compare the options.

## 2. Choosing the Synergy role

**User prompt**

The Synergy one is excellent.

**Assistant response**

I think so too, mate. The Synergy advertisement gives you room to show **what you’ve already done as a software engineer**. With the affiliates dashboard, for example, you could explain why the merchant needed to see the team’s sales while affiliates could only view their own. That connects a technical decision you made to a real need of the people using the system.

You can also use the same project to think about what you’d like to develop. If a sale stopped appearing on the dashboard, **how would you find out which stage it had reached?** Your answer could help you decide whether observability is a good priority for your internship.

## 3. Discussing troubleshooting and observability

**User prompt**

Mate, first I’d observe the behaviour. A good diagnosis can get you a long way. Looking into it more deeply, I’d take a big-picture view. Where did it go missing? Was it just the front end? Is there a record in the database, or did the information never even make it through the integration? Otherwise, I’d look at application logs and network diagnostics.

**Assistant response**

Mate, that reasoning already gives you a competency to explore in the assessment: **diagnosing failures across systems**. Your question “Where did it go missing?” is a good one because it breaks a vague symptom — “the sale has disappeared” — into hypotheses you can test.

For the affiliates dashboard, I’d start just as you suggested: observe the behaviour. **Which sale disappeared, at what time and for which user?** If the merchant can see the sale but the affiliate can’t, I’d start with the link between the sale and the affiliate, the permissions and the API filters. If nobody can see it, I’d follow the same ID through the flow: integration → database → API response → screen. The logs help you check what happened at the suspected stage. Network diagnostics become a priority if there’s a sign of a connection failure, such as a timeout.

For your analysis, I’d treat **troubleshooting as a possible strength**. If you remember a real bug in the order import process, the most valuable detail is: **what observation helped you rule out a hypothesis and find the cause?** Observability could be a more specific goal for the internship: learning to instrument the flow so that someone else can also trace a sale from end to end.

## 4. Identifying attributes and skills in the advertisement

**User prompt**

How do I identify and separate Personal Attributes & Employability Skills, bearing in mind that I’ve already chosen the Synergy role? Could you also point out what I should read in the advertisement?

**Assistant response**

Mate, in the **Synergy** advertisement, start with the **“What you will bring”** section. It gives you exactly the kind of characteristics you need to identify. One simple way to separate the two categories is to ask two questions about each expression:

- **Personal attribute — “How does this person tend to behave?”** For example, *attention to detail* describes the care someone tends to take when working.
- **Employability skill — “What can this person do and demonstrate?”** For example, *problem-solving* is a skill someone can demonstrate by investigating a fault, testing hypotheses and identifying the cause.

### What to read in the Synergy advertisement

| Where to read | What to look for |
|---|---|
| **1. What you will bring** | Start with the item that brings together *problem-solving*, *strategic thinking* and *attention to detail*. A single sentence combines reasoning skills with a personal attribute. Classify each expression separately. |
| **2. Job responsibilities** | Look for **who** the engineer works with and **what they need to do**. Collaboration with developers, testers and stakeholders shows what *teamwork* looks like in practice. Agreed timeframes give you a clue about organisation. |
| **3. Role Description** | Read the paragraph about developing solutions that meet business needs. It helps you explain **why** communication matters in this role and who the engineer needs to communicate with. |

[Synergy advertisement on WORK180](https://work180.com/en-au/for-women/employer/synergy/job/1088323/junior-software-engineer)

### How I’d separate the examples in the advertisement

| Category | Synergy example | How to interpret it |
|---|---|---|
| Personal attribute | Attention to detail | **Explicit.** It describes the care expected when writing code, testing or reviewing a change. |
| Personal attribute | Adaptability | **Explicit.** Synergy expects someone who can adjust to change and learn new technologies. |
| Employability skill | Written and verbal communication | **Explicit.** You can observe this skill when the engineer explains a problem or clarifies a requirement with another team. |
| Employability skill | Collaboration | **Explicit.** The advertisement identifies the groups the engineer needs to work with, including testers and business teams. |
| Employability skill | Problem-solving | **Explicit.** Your reasoning about the missing sale illustrates this skill: check at which stage it stopped appearing and use that information to guide the investigation. |
| Employability skill | Time management | **Implied.** The advertisement mentions meeting agreed timeframes. From that responsibility, you can infer that the engineer needs to organise their own work. |

**For Step 2**, I’d use two separate columns in your table: **category** (*attribute* or *skill*) and **evidence in the advertisement** (*explicit* or *implied*). That way, you can show both **what you identified** and **how you arrived at that interpretation**. Save your personal troubleshooting story for **Step 3**, where it can serve as evidence of your skill if you describe a case you actually investigated.

## 5. Understanding why the distinction matters

**User prompt**

But mate, I don’t understand the difference between a personal attribute and an employability skill. Does that matter for the assessment?

**Assistant response**

Yes, mate, it matters for **Step 2**, but the assessment itself groups the two under *Personal Attributes & Employability Skills*. You can use a single section and show that you recognised both types of requirement. The two-column layout I suggested was optional.

Think about your example of the sale that disappeared. You said you’d first observe the behaviour and then try to find out where the information stopped. There are two ways to look at that situation:

| Question | Example | Category |
|---|---|---|
| **How do you tend to behave when you investigate?** | You’re careful and pay attention to detail before drawing a conclusion. | **Personal attribute** — *attention to detail* |
| **What can you do to solve the problem?** | You test hypotheses and check the front end, the database and the integration to identify where the failure occurred. | **Employability skill** — *problem-solving* |

The same investigation can show **both**. The attribute describes **your way of working**. The skill describes **something you can do**.

To apply this to the role, go straight to **“What you will bring”**. Synergy mentions *problem-solving* and *attention to detail* in the same item. That gives you one example of each. In **Step 2**, the focus is **what Synergy is looking for**. In **Step 3**, you move on to **how you know whether it’s a strength of yours or something to develop**. [Synergy advertisement, WORK180](https://work180.com/en-au/for-women/employer/synergy/job/1088323/junior-software-engineer)

## 6. Explaining the distinction through a scenario

**User prompt**

Mate, try explaining the difference another way. I think the questions are throwing me off.

**Assistant response**

Mate, imagine two developers investigating why a sale disappeared from the dashboard.

One of them is **attentive to detail**. They notice that order `1048` became `1084` in the error message. That care they tend to take is a **personal attribute**.

The other knows **how to explain the problem to the merchant**. They explain which sale was affected, what the team has already found out and when they’ll give an update. That ability to communicate clearly is an **employability skill**.

In everyday terms, think **personal characteristic** and **workplace skill**. The same person can have both. In the Synergy advertisement, *attention to detail* is an example of the first and *communication skills* is an example of the second.

## 7. Connecting personal attributes to employability skills

**User prompt**

I didn’t get it. Give me examples of a personal attribute and an employability skill that are related to each other.

**Assistant response**

Mate, think of a pair: **being patient helps you explain a bug to a client**. Your **patience** is a personal characteristic (*personal attribute*). **Communication** is a skill you use (*employability skill*). You can be patient and still be learning to explain a technical problem in simple terms.

| Personal attribute | Related employability skill | How one helps the other |
|---|---|---|
| **Attention to detail** | **Problem-solving** | While investigating the missing sale, you notice that the ID in the log differs from the ID in the database. Noticing the detail gives you a clue. Testing that clue and finding the cause is problem-solving. |
| **Curiosity** | **Active listening** | In a conversation with the merchant, your curiosity makes you want to understand how they use the dashboard. You practise active listening when you listen, summarise what you understood and check it with them. |
| **Adaptability** | **Teamwork** | The priority changes halfway through the week. Your adaptability helps you accept the change. You demonstrate teamwork when you agree with your colleagues on who will do what. |

For the **Synergy** assessment, I’d start with the **first row**. The role mentions both *attention to detail* and *problem-solving*, and the relationship between them comes through in your own reasoning about the missing sale.

## 8. Classifying communication

**User prompt**

What about communication?

**Assistant response**

Mate, **communication is an employability skill**. A personal attribute that helps with communication is **patience**.

Imagine the merchant calls because a sale has disappeared from the dashboard. You let them finish explaining, even though you already have a hypothesis. That’s where **patience** comes in. Then you check what you understood: *“So the customer received the purchase confirmation, but the sale still hasn’t appeared on your dashboard. Is that right?”* There you’ve demonstrated **communication**: you listened, organised the information and checked whether you’d both understood the same problem.

In your Synergy analysis, put **written and verbal communication** under *Employability Skills*. Patience was just an example to show the relationship.

## 9. Distinguishing being communicative from communication skills

**User prompt**

Why can’t communication be a personal attribute?

**Assistant response**

It can, mate. When you say **“I’m communicative”**, you’re describing a personal characteristic. I was too categorical earlier. The difference lies in the meaning of the sentence.

- **“I’m communicative. I tend to start conversations with people on the team.”** Here, *communicative* describes a tendency of yours. It’s a **personal attribute**.
- **“I can explain the same bug one way to a developer and another way to a merchant.”** Here, you’re demonstrating that you can adapt the message to your audience. It’s an **employability skill**.

A quieter person can also write an excellent bug report. That helps illustrate the difference between **being communicative** and **knowing how to communicate well**.

In the assessment, what determines the classification is **how Synergy worded the requirement**. The advertisement asks for *“excellent verbal and written communication skills”*. That’s why, for this particular role, it makes sense to classify communication as an **employability skill**. [Synergy advertisement, WORK180](https://work180.com/en-au/for-women/employer/synergy/job/1088323/junior-software-engineer)

## 10. Recording AI use for the assessment

**User prompt**

Mate, in this project, whenever I ask you to “Save prompts”, save the outstanding prompts in a file called prompts.md, translated into Australian English. They’ll be the records for declaring AI use.

**Assistant response**

I’ll record this rule in `AGENTS.md` so that the “Save prompts” command works in future conversations in the project.

Agreed, mate. I recorded the **“Save prompts”** command in [AGENTS.md](AGENTS.md).

When you use the command, I’ll add the prompts **and their corresponding responses** about the assessment to `prompts.md`, translated in full into Australian English. In the first record, I’ll also include the earlier conversations that are available. After that, I’ll only add outstanding exchanges, in chronological order.

## 11. Classifying proactivity and organisation

**User prompt**

In the context of the assessment and the Synergy role, where do proactivity and good organisation fit?

**Assistant response**

I’ll check the wording of the advertisement to distinguish what Synergy asks for directly from what can be inferred from the responsibilities.

Mate, for the Synergy role, I’d put **proactivity** and **good organisation** under **Personal Attributes**. The last item under *What you will bring* says “Proactive and well-organised, with strong time management skills and the ability to meet tight deadlines.” The requirements are **explicit**. Earlier, I classified time management as implied. That was my mistake. [Synergy advertisement, WORK180](https://work180.com/en-au/for-women/employer/synergy/job/1088323/junior-software-engineer)

| Term in the advertisement | Where it fits in Step 2 | Example at work |
|---|---|---|
| *Proactive* | **Personal attribute** | You notice that a delivery could run late and alert the team before anyone has to follow up. |
| *Well-organised* | **Personal attribute** | You make a habit of keeping tasks, outstanding items and completed work visible. |
| *Time management* | **Employability skill** | When you’re facing a tight deadline, you prioritise tasks and set aside time to test before delivery. |

The nuance is that **“being organised”** describes your usual way of working. **“Knowing how to organise your work”** can also be a skill when you describe a concrete action, such as planning your week. Synergy’s wording makes this choice easier. It describes the candidate as *well-organised* and then names the related skill, *time management*.

## 12. Analysing education, professional requirements and prior experience

**User prompt**

Now take a close look at the education and professional requirements and prior experience.

**Assistant response**

Mate, there’s an important distinction in the **Synergy Junior Software Engineer** advertisement for your *Step 2*. The company **specifies the qualification and the level of technical knowledge**, but **doesn’t require a minimum period of professional experience**. You can see this in three parts of the advertisement. [Synergy advertisement, WORK180](https://work180.com/en-au/for-women/employer/synergy/job/1088323/junior-software-engineer)

| Where to read in the advertisement | What you’ll find | Where it fits in the assessment |
|---|---|---|
| **What you will bring**, first item | Synergy asks for a degree in *Computer Science*, *Information Technology* or a related discipline, as well as proficiency in at least one programming language. | **Education** for the degree. **Professional requirements** for technical proficiency. Both are explicit. |
| **Job responsibilities**, first two items | The advertisement asks for programming or scripting skills, familiarity with Git, and fundamentals in APIs, web technologies, cloud, containers, integration and SQL. | **Professional requirements**. Pay attention to the level indicated by the wording. The company asks for *familiarity* with Git and a *foundation* in the other technologies. |
| **Role Description**, paragraph introducing the areas for development | Synergy describes the role as *entry level* and presents APIs, distributed systems, observability and Kubernetes as areas in which the engineer can grow. | **Career experience**. The advertisement indicates the level of the role, but it doesn’t specify years of previous employment or require prior professional experience with Kubernetes. |

[Source for the table: Synergy advertisement, WORK180](https://work180.com/en-au/for-women/employer/synergy/job/1088323/junior-software-engineer)

### 1. Education & Professional Requirements

I’d separate the **formal qualification** from the **technical knowledge** here. The formal qualification is the *degree* in one of the areas listed. The advertisement doesn’t specify a master’s degree, cloud certification or professional licence. Knowing how to program is a required technical competency, even if the person developed it at university. [Synergy advertisement, WORK180](https://work180.com/en-au/for-women/employer/synergy/job/1088323/junior-software-engineer)

**Containers and Kubernetes appear in different contexts**. Synergy asks candidates to already have a foundation in containerisation. It then presents development with Kubernetes as an opportunity to grow in the role. That distinction helps you interpret the level expected at entry. [Synergy advertisement, WORK180](https://work180.com/en-au/for-women/employer/synergy/job/1088323/junior-software-engineer)

### 2. Career Experience

I’d record two observations for this category.

- **What’s explicit.** It’s an entry-level role. The advertisement doesn’t specify a minimum number of years, prior employment as a developer or a compulsory internship. [Synergy advertisement, WORK180](https://work180.com/en-au/for-women/employer/synergy/job/1088323/junior-software-engineer)
- **What you can infer.** Since the company asks for programming proficiency and familiarity with Git, it’s reasonable to expect candidates to **show some code they wrote and explain how they worked with it**. A university, personal or professional project could provide evidence. This is your interpretation. Synergy doesn’t require a portfolio in the advertisement. [Synergy advertisement, WORK180](https://work180.com/en-au/for-women/employer/synergy/job/1088323/junior-software-engineer)

In your case, think about the **affiliates dashboard**. **Knowing how to work with APIs** is the professional requirement. **Having maintained the order import routine in the Laravel API** is your prior experience that demonstrates that knowledge. In **Step 2**, you identify Synergy’s requirement. In **Step 3**, you use that example as personal evidence.

## 13. Brainstorming the skills gap analysis

**User prompt**

Great, give me some ideas for what I can include in my gap analysis.

**Assistant response**

Mate, for **Step 3 — Skills Gap Analysis**, I’d use **six rows** with Synergy requirements you can connect to real experience or something you want to develop during the internship.

| Competency in the advertisement | How to assess yourself | Evidence and impact at work |
|---|---|---|
| **API development and integration** | **Possible strength.** You’ve worked with REST APIs in Laravel. | Use your work maintaining the order import process for the affiliates dashboard. Explain what you investigated or changed and how it helped the people who relied on sales data. |
| **Problem-solving and troubleshooting** | **Possible strength.** Your approach to following the data through the integration, database and API is a good starting point. | Choose a real bug. Explain what you observed that helped you locate the fault. This shows how you focus the investigation and help the team fix the right component. |
| **Unit and integration testing** | **Strength with room to grow.** You’ve used PHPUnit and React Testing Library. | Choose a test you wrote and explain what behaviour it checked. Then assess how well your tests covered failures **between systems**, such as an import stopping halfway through. That coverage helps the team catch regressions before deployment. |
| **Communication and cross-team collaboration** | **Possible strength or partial gap.** You’ve presented clean code to five developers. | The presentation demonstrates technical communication. To assess the stakeholder side, think about whether you’ve explained the impact of a bug or negotiated a requirement with someone outside engineering. That helps the team and the business make decisions based on the same information. |
| **Observability in distributed systems** | **Possible gap.** You mentioned checking logs when investigating. Consider whether you’ve set up structured logging or tracing between services. | Go back to the example of the missing sale. If you still rely on manually looking for the same sale across systems, learning to correlate records using the same ID would help you and your colleagues locate the fault faster. |
| **Containerisation and Kubernetes** | **Existing foundation and a possible specific gap.** You’ve used Docker. The advertisement asks for containerisation fundamentals and presents Kubernetes as an area for growth. | Describe how you used Docker and assess whether you’ve deployed or troubleshot an application in Kubernetes. That experience would help you work with the Platform Engineering team during deployments and incidents. |

One combination that fits your situation is **troubleshooting as a strength** and **observability as a gap**. You can explain **how you investigate today** and **what you’d like to learn so a colleague can repeat the investigation more quickly**. For the three priorities in the *Learning and Development Plan*, I’d consider **observability**, **integration testing between systems** and **stakeholder communication**, provided these are genuine gaps and you have opportunities to practise them during the internship.

## 14. Identifying other requirements

**User prompt**

What other requirements do you see?

**Assistant response**

Mate, besides the six we’ve already identified, I see these requirements in the **Synergy** advertisement. The first three help you explore how you work in a team, make decisions and handle deadlines.

| Requirement | Where it appears in the advertisement | Idea for your *gap analysis* |
|---|---|---|
| **Time management** | *What you will bring* asks for time management and the ability to meet tight deadlines. | Think of a week when two deliverables competed for your time. How did you decide what to do first and let the people who depended on the work know? |
| **Strategic thinking** | *What you will bring* mentions strategic thinking. The role description connects technical work to business needs. | In the real estate portal, what decision about rendering, SEO or performance did you make with the impact on users or the business in mind? |
| **Adaptability and learning agility** | *What you will bring* asks you to learn new technologies quickly and adapt to change. | The Android app can serve as evidence. Choose something new you had to learn, such as XML layouts for landscape orientation, and explain how you applied it. |
| **Attention to detail** | *What you will bring* mentions attention to detail. | Think of an accessibility review or a permissions bug. What detail did you notice, and who would have been affected if it had slipped through? |
| **Git and source control** | *Job responsibilities* asks for familiarity with Git. | Use an actual pull request from the NMCYBER website. Explain how you organised the change and made it easier for someone else to review or verify it. |
| **Working to standards and compliance** | *Job responsibilities* asks for work that aligns with Synergy’s standards and the company’s compliance policy. | Your experience working to accessibility criteria can show that you know how to verify a deliverable against defined requirements. Applying the same care to an internal compliance policy could be an area to develop. |

[Synergy advertisement on WORK180](https://work180.com/en-au/for-women/employer/synergy/job/1088323/junior-software-engineer)

If you’d like to vary the table we put together, I’d consider **time management, adaptability or compliance**. Choose based on the example you can describe most precisely. A time when you had to renegotiate a deadline, for instance, can show **how you prioritised**, **who you spoke to** and **what effect it had on the team**.

## 15. Designing a six-point gap scale

**User prompt**

I want to make a table in this style: 6/6 (no gap), 5/6, 4/6, … 1/6 (near-total gap).

**Assistant response**

Mate, you can use **a scale from 1 to 6 for each competency in the advertisement**. That way, **5/6 means you’re close to the expected level for that competency**. The rating measures how well you meet what Synergy asks for in the junior role.

| Rating | Gap level | How to choose the rating |
|---|---|---|
| **6/6** | **No gap** | You meet the level expected for the role and can demonstrate it with a concrete example. |
| **5/6** | **Minor gap** | You already apply the competency at the expected level in most situations. One specific aspect still needs development. |
| **4/6** | **Moderate gap** | You apply the competency in familiar situations and need guidance in more complex ones. |
| **3/6** | **Significant gap** | You have the fundamentals and some practice, but still need frequent support to apply the competency at work. |
| **2/6** | **Major gap** | You understand the basic concepts and have little practical experience. |
| **1/6** | **Near-total gap** | You’ve had little or no exposure to the competency and need to start with the fundamentals. |

For **Step 3**, you can use this structure. I’ve left the ratings blank so you can fill them in based on your examples.

| Skill or requirement | Rating and gap level | Evidence or example | Impact on the team and employer expectations |
|---|---|---|---|
| REST API development | ___/6 — ___ | What change did you make to the Laravel API, and how independently did you work? | How did that change help the people who relied on the order data? |
| Time management | ___/6 — ___ | When two deadlines competed for your time, how did you prioritise and let the team know? | How did your decision affect the deadline or your colleagues’ work? |
| Observability | ___/6 — ___ | Have you used logs to diagnose a fault? Have you set up a way to trace it across services? | Which part of the investigation could the team repeat using the records available? |

One important detail for **Synergy**. If the row is **containerisation fundamentals**, compare your Docker experience with the foundation the advertisement asks for. If you want to assess **Kubernetes**, give it its own rating as an area for development. That way, you can show the foundation you already have and identify exactly what you want to learn.

## 16. Choosing a recognised development framework

**User prompt**

Which recognised development framework would you recommend? I want the one that best fits my situation.

**Assistant response**

Mate, I’d choose **SMART Goals** for your *Learning and Development Plan*. For MBA507, you need to turn **three priority gaps** into actions you can practise during your internship. Your **1/6 to 6/6** scale already shows your starting point. SMART helps you define **what you’ll do, what evidence will show progress and by when**.

### How it could work for observability

You’ve already described how you’d investigate a missing sale, following the data through the integration, database and API. If your gap is **instrumenting the workflow to make the diagnosis easier**, you could build the goal like this:

| SMART | Application to your internship |
|---|---|
| **Specific** | Follow an operation across two components using the same identifier in the logs. |
| **Measurable** | Reproduce a fault in a test environment and ask a colleague to use the records to identify the stage at which it occurred. |
| **Achievable** | Work on one authorised workflow, with guidance from your supervisor and using the tools available during the internship. |
| **Relevant** | Synergy mentions observability and troubleshooting distributed systems. This practice helps the team locate faults and pick up an investigation someone else started. |
| **Time-bound** | Agree on a deadline with your supervisor. For example, demonstrate the workflow by the end of week four if that fits the schedule. |

What makes the goal work is **the colleague being able to locate the fault**. That gives you concrete evidence to reassess your rating later. You can use the same approach for an interpersonal gap. For **stakeholder communication**, for example, the evidence could be your supervisor’s feedback on a project update you prepared, assessing whether the reader understood the impact, the pending decision and the next step.

I’d use **one SMART objective per priority gap**, with an activity that fits your actual internship. That way, the Synergy role guides **what to develop**, and the internship determines **how you’ll practise and demonstrate it**.

## 17. Selecting three priority gaps

**User prompt**

Mate, I chose these gaps:

- **Observability in distributed systems**
- **Being well organised**
- **Communication and cross-team collaboration**

**Assistant response**

Mate, I’d keep all three. In your **Learning and Development Plan**, each gap can become a SMART goal with different evidence of progress.

| Gap | What to develop during the internship | How to demonstrate progress |
|---|---|---|
| **Observability in distributed systems** | You already know how to investigate a fault by checking logs. The next step could be to set up the logs so that an operation can be traced across two components. | In a test environment, use the same identifier in both components’ logs. Ask a colleague to locate the stage where a simulated fault occurred. |
| **Work organisation and prioritisation** | Plan your work when tasks compete for the same deadline. I’d use this phrase for the English heading. In the *role breakdown*, you can keep *well-organised*, which is how the advertisement describes the candidate. | For three weeks, record priorities and deadlines on your task board. At each weekly review, explain a prioritisation decision to your supervisor and ask for feedback. |
| **Communication and cross-team collaboration** | Build on your technical communication experience, such as your clean code presentation, to agree on a decision with someone from another area. | In two discussions, adapt your explanation to the audience and confirm in writing what was decided, who is responsible and what happens next. Ask for feedback on the clarity of the agreement. |

The distinction between the last two is clearer in a real situation. If a bug threatens a delivery, **organisation** means deciding what to do first and adjusting your plan. **Communication and collaboration** means explaining the impact to someone who depends on the delivery and agreeing with them on what to do next.

## 18. Applying SMART to each gap

**User prompt**

Would I apply SMART to each one?

**Assistant response**

Yes, mate. In **Step 4**, I’d write **one SMART goal for each of the three gaps**. Each goal needs to make clear what you’ll practise, how you’ll demonstrate progress and by when, taking into account what you can do during the internship.

| Gap | Internship activity | How and when to measure it |
|---|---|---|
| **Observability in distributed systems** | Use a common identifier in the logs of two components in a test environment. | By the end of week four, ask a colleague to use the logs to identify the stage where a simulated fault occurred. |
| **Work organisation and prioritisation** | Record priorities and deadlines on the task board. | For three weeks, review the board with your supervisor and explain one prioritisation decision at each weekly review. |
| **Communication and cross-team collaboration** | Lead discussions with someone from another area to reach agreement and record what was agreed. | By the end of the internship, do this in two discussions and ask for feedback on how clearly you recorded the decision, responsibilities and next step. |

You can write **one paragraph per goal**, without needing five subheadings for each. The deadlines in the table are examples. For **A** (*Achievable*), explain what tools, tasks and people you can count on during the internship. For **R** (*Relevant*), connect the goal to the corresponding Synergy requirement.

## 19. Justifying SMART with an in-text citation

**User prompt**

Why use SMART? I’m going to include an in-text citation.

**Assistant response**

I’ll look for a source that supports your reason for using SMART in your development plan.

Mate, I’d use **SMART because it turns each gap into a goal you can work on and assess during your internship**. For each of your three gaps, you define **what you’ll do, how you’ll check your progress and by when**. You also check whether the goal fits the conditions of the internship and relates to the competency you want to develop. The University of Queensland guide supports this rationale. [SMART Goals, The University of Queensland](https://staff.uq.edu.au/files/73672/SMART_goal_module.pdf#page=1)

To put your sentence together in English, separate two ideas:

- **What the source supports.** SMART helps define goals that are specific, measurable, achievable, relevant and time-bound **(The University of Queensland n.d.)**.
- **Why you chose it.** In your plan, this structure lets you track progress in observability, work organisation and cross-team collaboration. For observability, for example, you can check whether a colleague can use the logs to locate a simulated fault.

The **in-text citation** goes after the first idea. The second is your personal rationale for applying the framework to your internship.

**Reference list entry**

The University of Queensland n.d., *SMART Goals*, viewed 8 December 2026, <https://staff.uq.edu.au/files/73672/SMART_goal_module.pdf>.

## 20. Applying SMART to work organisation

**User prompt**

How do I apply SMART to a specific gap? Can you give me an example of how to apply it to a gap based on a reliable source?

**Assistant response**

I’ll use the University of Queensland guide and apply the five criteria to one of your gaps.

Mate, let’s take **Work organisation and prioritisation**. The idea is to turn “I want to be more organised” into **an activity you can repeat during the internship and evaluate with your supervisor**.

On page 1 of the *SMART Goals* guide, The University of Queensland advises defining the activity, how progress will be measured, whether the goal fits the work conditions, why it is relevant and when it will be achieved. [SMART Goals, The University of Queensland](https://staff.uq.edu.au/files/73672/SMART_goal_module.pdf#page=1)

| Criterion | How to apply it to your gap |
|---|---|
| **S — Specific** | At the start of each week, record your three priorities and their deadlines on the task board. If something urgent comes up, note which task you’ll defer and why. |
| **M — Measurable** | Keep three weekly plans. At each review, ask your supervisor to assess whether the task order makes sense given the deadlines and the team’s dependencies. |
| **A — Achievable** | Use the task board the team already uses and make use of a check-in with your supervisor, if your internship has one. |
| **R — Relevant** | Synergy asks for organisation, time management and the ability to meet tight deadlines. This practice helps you adjust priorities before a delay affects someone else’s work. |
| **T — Time-bound** | Practise for three consecutive weeks and compare the feedback from the first and third weeks at the final review. |

**The quality of your prioritisation shows progress.** Filling in the board confirms you did the activity. Your supervisor’s feedback helps you assess whether you’re taking better account of deadlines and dependencies when deciding what to do first.

In your text, put **(The University of Queensland n.d., p. 1)** after explaining the SMART criteria. Then describe how you’d apply them to your gap. Three weeks and three priorities are examples you can adjust to your actual internship routine.

## 21. Explaining each letter in SMART

**User prompt**

**What does each letter stand for?**

**Assistant response**

In **SMART**, each letter represents a criterion for setting a goal:

| Letter | Meaning | What it means in practice |
|---|---|---|
| **S** | **Specific** | Define exactly what you’ll do. For example, record your three priorities for the week. |
| **M** | **Measurable** | Define how you’ll check progress. For example, review your priorities with your supervisor and record the feedback. |
| **A** | **Achievable** | Check that the goal fits the time and resources available during the internship. For example, use the team’s existing task board. |
| **R** | **Relevant** | Connect the goal to the gap you want to address. For example, improve your organisation to handle competing deadlines. |
| **T** | **Time-bound** | Set a date to complete or assess the goal. For example, at the end of three weeks. |

In the assessment, you can cite the definition of SMART as **(The University of Queensland n.d., p. 1)**. [SMART Goals, The University of Queensland](https://staff.uq.edu.au/files/73672/SMART_goal_module.pdf#page=1)

## 22. Presenting observability as a skills gap

**User prompt**

Do you have any ideas on how to present the observability gap?

**Assistant response**

Mate, I’d present the gap as **tracing an operation end to end across services**. This gives *Observability in distributed systems* a concrete focus and builds on your example of the sale that disappeared from the dashboard.

| Part of the assessment | What to include |
|---|---|
| **Step 3 — What you already know how to do** | You know how to investigate in stages by checking whether the order passed through the integration, was saved in the database and appeared in the API response. Use a real example from maintaining the order import process if you remember one that illustrates this. |
| **Step 3 — What you want to develop** | If your experience has mostly involved checking existing logs, the gap could be **configuring logs in two components to use a shared identifier**, so that records of the same operation can be found together. |
| **Step 3 — Impact on the team** | If a sale goes missing, another developer can identify the last stage that logged the order and focus the investigation, even if they’re unfamiliar with the full import workflow. |
| **Step 4 — How to develop it during the internship** | Choose a test workflow with your supervisor, record the same identifier in both components and simulate a fault. By the agreed deadline, ask a colleague to use the records to identify where the fault occurred. |

For the English heading, I’d use **Observability in distributed systems — tracing operations across services**. On your scale, **3/6** could make sense if you already use logs to diagnose problems but still need frequent support to set up this tracing. Your rating is more convincing when you can explain **what you’ve done on your own and where you’d still need help**.

## 23. Applying SMART to observability in Next.js

**User prompt**

Do you have any ideas on how to present the observability gap using SMART? In practice, I don’t know how to do this on the Next.js website.

**Assistant response**

I’ll use the contact form as an example and check what server signals you can use to measure the goal.

Mate, I’d use **the NMCYBER contact form submission**. Your goal needs to answer a concrete question: **if a submission fails, can I identify where it stopped?**

If the email service integration is still pending, you can practise with a **simulated integration in a test environment**. The flow would be **form → Next.js server → simulated email service**.

In practice, the server generates a **unique ID for each submission**. You include that ID in the logs for the stages you want to track, such as `submission_received`, `validation_failed` or `email_delivery_failed`. When you search for a submission by ID, you can see how far it got. For this exercise, you only need to log **the ID, stage and result** and check the logs in the terminal.

| SMART | How to apply it to your gap |
|---|---|
| **Specific** | Add logs with a shared ID to follow a submission from arrival at the server through to the delivery attempt. |
| **Measurable** | Test three scenarios: a successful submission, invalid data and a simulated delivery failure. Ask your supervisor to use the ID and logs to identify the outcome and stage for each test. |
| **Achievable** | Work with just the contact form, using test data and a simulated integration if the email service is still unavailable. |
| **Relevant** | Practise the kind of diagnosis Synergy asks for. If someone reports that the contact form failed, you can check whether the failure happened during validation or the delivery attempt. |
| **Time-bound** | Implement the logs and demonstrate the three scenarios by the end of week four if that fits the internship schedule. |

For the assessment, I’d call this goal **“Tracing contact form submissions using correlated logs”**. If you simulate the email service, describe the activity as **practice in a test environment**. You demonstrate progress when someone else can use the logs to locate the fault without you having to explain the steps.

## 24. Defining observability with a reliable source

**User prompt**

According to reliable sources, what is this observability skill? I’m going to add an in-text citation.

**Assistant response**

I’ll check a technical source to define observability and connect it to your Next.js example.

Mate, **observability is the ability to understand what is happening inside a system from the signals it emits**, such as logs, metrics and request traces. In your *gap analysis*, the **skill** is knowing how to prepare the system to emit those signals and use them to explain what happened. [What is OpenTelemetry?](https://opentelemetry.io/docs/what-is-opentelemetry/)

In the NMCYBER form, for example, you can **use the same identifier in the logs at each stage of the submission**. If a submission fails, you or another developer can check the records and identify whether validation rejected the data or the delivery attempt failed. That’s a concrete part of the competency you want to develop.

**Example paraphrase in English with an in-text citation**

> Observability is the ability to understand a system’s internal behaviour by examining the telemetry it produces, such as logs, metrics and traces (OpenTelemetry 2026).

After this definition, describe in your own words what you want to develop during the internship. In your case, that would be **learning to instrument a workflow so that someone else can locate a fault using the records**.

**Reference**

OpenTelemetry 2026, *What is OpenTelemetry?*, viewed 8 December 2026, <https://opentelemetry.io/docs/what-is-opentelemetry/>.

## 25. Defining organisational skills with a reliable source

**User prompt**

In the same format, find a reliable source to describe being well organised as well.

**Assistant response**

I’ll look for a source on workplace organisation that supports the definition and citation in your *gap analysis*.

Mate, for the *gap analysis*, I’d use **Organisational skills** or **Work organisation and prioritisation**. In the Synergy advertisement, **well-organised** describes the attribute they expect. In your SMART plan, you can develop that attribute by practising **how you plan, prioritise and organise your tasks**.

**South Metropolitan TAFE** here in WA describes *planning and organising* as an employability skill that involves prioritising, planning and organising your own workload. [South Metropolitan TAFE, p. 4](https://www.southmetrotafe.wa.edu.au/sites/default/files/2021-04/InformedChoicesCHC43115CertificateIVDisability_2.pdf#page=4)

**Example paraphrase in English with an in-text citation**

> Organisational skills involve planning one’s workload, deciding which tasks take priority and organising the work accordingly (South Metropolitan TAFE n.d., p. 4).

In your case, an example would be **reorganising the week when an urgent fix comes up**. You identify which deliverables depend on your work, adjust the order of tasks and record what you had to defer. That gives your supervisor a concrete decision to assess in your SMART plan.

**Reference**

South Metropolitan TAFE n.d., *Informed choices: CHC43115 Certificate IV in Disability*, viewed 8 December 2026, [South Metropolitan TAFE](https://www.southmetrotafe.wa.edu.au/sites/default/files/2021-04/InformedChoicesCHC43115CertificateIVDisability_2.pdf#page=4).

## 26. Defining communication and cross-team collaboration

**User prompt**

In the same format, find a reliable source to describe communication and cross-team collaboration as well.

**Assistant response**

I’ll look for a source on communication and collaboration across teams that you can cite in your plan.

Mate, **communication and cross-team collaboration** is the ability to **adapt your message to the audience, understand the other team’s perspective and share information to solve a problem together**. *The NSW Public Sector Capability Framework* describes these practices under *Communicate effectively* (p. 16) and *Work collaboratively* (p. 18). [NSW Public Sector Capability Framework](https://arp.nsw.gov.au/assets/ars/attachments/2967/nsw-public-sector-capability-framework.pdf)

**Example paraphrase in English with an in-text citation**

> Effective communication involves adapting messages to the audience and seeking to understand others’ perspectives. Cross-team collaboration involves sharing relevant information and working with other teams to solve problems (Office of the Public Service Commissioner 2026, pp. 16, 18).

During your internship, imagine a fault in the NMCYBER form. **Communication** means explaining to the person responsible for the website which submissions were affected and listening to what they need to know. **Collaboration** means agreeing with them on how to confirm the impact, who handles each action and when you’ll review the outcome. That’s a concrete example of what you can practise and ask for feedback on in your SMART goal.

**Reference**

Office of the Public Service Commissioner 2026, *The NSW Public Sector Capability Framework*, version 3, NSW Government, viewed 8 December 2026, [NSW Public Sector Capability Framework](https://arp.nsw.gov.au/assets/ars/attachments/2967/nsw-public-sector-capability-framework.pdf).

## 27. Applying SMART to communication and collaboration

**User prompt**

Any ideas on how to apply SMART to this skill?

**Assistant response**

Mate, I’d use **two real decisions about the NMCYBER website** to practise communication and collaboration. One could be checking with Nick whether a service page explains the offering clearly. The other could be agreeing on what should happen when someone submits the contact form.

| SMART | How to apply it during the internship |
|---|---|
| **S — Specific** | Lead two discussions with someone outside development to reach agreement. Explain the decision in plain language, listen to what they need and record what you agreed on. |
| **M — Measurable** | Write a short summary after each discussion with **the decision, who is responsible and the next step**. Ask the person to confirm that it reflects the agreement and give feedback on its clarity. Apply that feedback in the second discussion. |
| **A — Achievable** | Use decisions the project already needs to make and the channels you already use, such as a short meeting followed by an email. |
| **R — Relevant** | Synergy expects engineers to work with business teams. This practice develops your ability to turn a business need into a decision the team can implement. |
| **T — Time-bound** | Hold the first discussion by the end of week two and the second by the end of week four if that fits the internship schedule. |

In the service page example, **communication** means explaining what might be ambiguous to the client and hearing how Nick describes the offering. **Collaboration** means deciding together what to change and agreeing on who will check the next version. You can demonstrate progress by showing **what you changed in the second discussion based on feedback from the first**.

## 28. Considering workplace problems and solutions

**User prompt**

I’m on the last section. Can you think of problems I might face as a software engineer? Recommend three and I’ll choose one.

**Assistant response**

Mate, for **Step 5 — Workplace Problem and Solution**, I’d consider these three problems. Each one connects to a competency in your SMART plan.

| Problem | Situation you can analyse | Possible solution |
|---|---|---|
| **1. An enquiry shows as sent, but the team never receives it** | The website confirms the form submission, but the sales team doesn’t receive the message. Without records linking the submission to the delivery attempt, the engineer has difficulty locating the fault. | Assign an ID to each submission to correlate validation and delivery logs. Test a simulated fault and check whether another colleague can identify where the workflow stopped. **Gap:** observability. |
| **2. An urgent bug threatens an agreed delivery** | You’re finishing a feature when a defect affecting users comes up. Both tasks need your time, and someone depends on the original delivery. | Agree on a simple prioritisation rule with your supervisor based on impact and urgency. Update the task board and tell the people affected what will be deferred and why. **Gap:** organisation and prioritisation. |
| **3. Engineering and the business interpret a requirement differently** | The business asks the form to “confirm the enquiry”. The developer assumes an on-screen message is enough. The business also expects an email to the customer. The difference only emerges during review, creating rework. | Before implementation, check two examples of expected behaviour with the other team, including what should happen if email delivery fails. Record the agreement as acceptance criteria. **Gap:** communication and cross-team collaboration. |

**I’d choose option 1.** It connects the NMCYBER form to the observability Synergy asks for and gives you a result you can verify: **can a colleague locate the fault using the submission ID and the logs?** Option 3 is also a strong choice if you’d prefer to analyse an issue centred on reaching agreement with stakeholders.

## 29. Identifying implied attributes and skills

**User prompt**

Are there any other implied personal attributes or skills?

**Assistant response**

Mate, in the **Synergy** advertisement, I’d highlight **professional responsibility**, **interpreting requirements** and **technical judgement** as implied competencies. You can infer each one from a specific responsibility in the advertisement.

| Implied competency | Category | Basis for the inference |
|---|---|---|
| **Conscientiousness — responsibility at work** | *Personal attribute* | The advertisement calls for quality work that meets company standards. This suggests Synergy expects someone to check that their work meets the criteria before considering it complete. |
| **Requirements clarification** | *Employability skill* | The engineer needs to develop solutions that meet business needs. Doing that requires clarifying ambiguous requests and confirming expected behaviour with stakeholders. |
| **Technical judgement** | *Professional skill* | When designing APIs, the advertisement asks engineers to consider performance, security and resilience. This suggests they need to assess technical options and explain why an option suits the situation. |

[Synergy advertisement on WORK180](https://work180.com/en-au/for-women/employer/synergy/job/1088323/junior-software-engineer)

For your **last section**, I’d choose **requirements clarification** if you go with problem 3. In the form example, you demonstrate the skill when you realise that **“confirm the enquiry”** could mean an on-screen message, an email or both, and check what the other team expects before implementing it. This gives you a concrete application of your **communication and cross-team collaboration** gap.
