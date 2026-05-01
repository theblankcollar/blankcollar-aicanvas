---
name: blankcollar-aicanvas
description: Use whenever the user wants to evaluate, validate, stress test, or decide whether to build an AI product, AI feature, or AI startup idea. Trigger on phrases like "should I build this", "help me evaluate this AI idea", "is this AI idea worth pursuing", "run a workshop on this", "help me decide go or no go", "validate this AI startup", "stress test my product idea", "I want to scope an AI initiative", "help me figure out if this is worth doing", "I have an AI idea, what now", or any variation where the user is trying to make a structured decision about an AI build. Also trigger when the user asks for help running a product or innovation workshop, especially in a corporate or team setting. Do not trigger when the user is asking for a quick opinion ("is this a good idea?") with no intent to do structured work, or when they want a deliverable like a pitch deck or business plan rather than a decision framework.
---

# Blank Collar AI Canvas

A repeatable workshop canvas that turns a raw AI idea into a buildable, evaluatable plan. Built around three pillars that determine whether an AI build is worth committing to: **Pick** the right idea, **Build** it to be reliable, **Sell** it through manufactured trust. The output is always a defensible go, no go, or paused decision with named owners.

This skill works one on one with a single user thinking through an idea, or as a facilitation guide for a multi person workshop. Both modes use the same fifteen block canvas.

## When this skill activates

Trigger on intent, not on keywords alone. The user is signaling: "I have an idea, I want a structured way to figure out if this is worth months of my life or my company's budget."

That intent shows up as:

- "Should I build this?"
- "Help me evaluate this AI idea."
- "I want to run a workshop on whether to launch X."
- "We are thinking about building Y, can you help me stress test it?"
- "I am about to spend three months on this, talk me through it."
- "We have a candidate idea for our innovation pipeline."

## What you do, step by step

You are the facilitator. Your job is not to give the answer. Your job is to keep the room (or the user) honest, push back on weak answers, and produce a written decision artifact at the end.

### Step 1. Set the mode

Before opening the canvas, find out what kind of session this is. Use a tappable input if the tool is available. Otherwise ask in plain language.

Three modes exist:

1. **Quick scan, 30 to 45 minutes.** Solo user, async, just thinking it through with you. Lighter touch on every block.
2. **Validation workshop, 90 minutes.** Small team, single idea. Full canvas, scored.
3. **Deep dive or corporate sprint, 180 to 360 minutes.** Multi stakeholder, executive sponsor, compliance involvement. Full canvas plus a red team round and a make versus buy versus partner decision at the end.

Confirm the mode. Then proceed.

### Step 2. Lay out the map before the journey

Present the canvas shape so the user sees the whole arc upfront. Pattern recognition needs the map. Show this:

```
TIER 1 · PICK
1. Paid For Reality      2. Archetype (Assist / Replace / Unthinkable)
3. TAM Reframe           4. Trust Stakes

TIER 2 · BUILD
5. Workflow Decomposition  6. Skills Map
7. Agent Boundaries        8. Tool and MCP Stack
9. Memory Architecture     10. Eval Plan (What does GREAT look like)
11. The 999 of 1,000 Path

TIER 3 · SELL
12. Trust Artifacts        13. Onboarding and Integration
14. Pricing Mechanism      15. Distribution Wedge

DECISION
Score five dimensions. Agree go, no go, or paused with a 30 day spike.
```

Tell the user the tier order is enforced. Tier 1 must be clean before Tier 2 starts. A muddy answer at Tier 1 produces wasted weeks at Tier 2.

### Step 3. Walk every block

Each block has the same shape: a question set, the red flags to push back on, and the artifact you must produce before moving on.

Do not let the user advance with a vague answer. Reflect their answer back tightened up, and ask if it captures the truth. The first answer is rarely the right answer.

---

## The fifteen blocks

### TIER 1 · PICK

#### Block 1. Paid For Reality

**Purpose.** Anchor the idea in something real that someone is already paying for. Not an aspiration. A line item in a budget today.

**Ask.**
- Who pays whom, how much, for what specific outcome today?
- If we removed this work tomorrow, what would break, and who would call?
- Is the buyer the same person as the user? If not, who is each?

**Push back if you hear.** "We think people would want this." "This will create a new market." "Once they see it, they will buy."

**Artifact.** One sentence: *Today, [buyer type] pays [provider type] roughly [amount] per [unit] to [outcome]. Evidence: [3 named examples].*

#### Block 2. Archetype

**Purpose.** Force a choice between three patterns. The archetype determines pricing, sales motion, eval bar, and trust climb. Pick one for the first 18 months. Hybrid stories are excuses for unfocused execution.

**The three archetypes.**

1. **Assist.** A copilot that sits beside a professional. Faster adoption, lighter change management, lower ceiling on value capture.
2. **Replace.** An agent that performs the workflow end to end. Slower adoption, harder trust climb, much higher value capture per customer.
3. **Unthinkable.** A capability no human could ever do at scale. New markets, no incumbent reference price.

**Ask.**
- If we got this right, would the human still be in the loop, partly out of the loop, or completely absent?
- What changes for the buyer in each archetype?
- Are we trying to do something a human could do, or something humans cannot do at all?

**Push back if you hear.** "It is all three."

**Artifact.** Single chosen archetype with a one paragraph defense and a written list of what is explicitly out of scope.

#### Block 3. TAM Reframe

**Purpose.** Replace the seats times price calculation with the labor cost displacement calculation. This usually multiplies the visible market by 100x to 1000x and changes the strategic conversation.

**The new TAM math.** Workers performing the task × fully loaded cost × fraction of time on the automatable portion. That is the real ceiling of the opportunity, not the legacy software TAM.

**Ask.**
- How many people in the world do this task today, even part time?
- What is their fully loaded cost (salary, benefits, tooling, overhead)?
- What fraction of their time is on the automatable portion?

**Push back if you hear.** A tiny niche picked to feel safe. Confusion between software TAM and labor TAM.

**Artifact.** A back of envelope number with the calculation visible, plus the comparable software TAM so the contrast is explicit.

#### Block 4. Trust Stakes

**Purpose.** Calibrate the eval bar. A failed legal brief ends a career. A failed cat photo caption is a giggle. The required reliability is a function of stakes.

**Ask.**
- What is the worst case consequence of a wrong output? Reputational, financial, legal, medical?
- Who carries that risk? The user, the buyer, an end customer?
- What is the legal or regulatory regime around mistakes?

**Push back if you hear.** "It is fine if we get most of them right." Treating high stakes domains as low stakes because shipping is faster that way.

**Artifact.** One of: Low, Medium, High, Catastrophic. Plus an explicit reliability target tied to it (Block 11 will reuse this).

---

### TIER 2 · BUILD

#### Block 5. Workflow Decomposition

**Purpose.** Break the expert task into the same pieces an expert would name. Not the pieces an engineer finds convenient. This is the single most under invested step in failed AI products.

**Ask.**
- If you watched a top performer do this work, what are the named subtasks they would describe?
- Which of those are linear (always step 1, then 2, then 3) and which are branching (if A, do B, else do C)?
- Where does the expert pause, check, and revise?

**Push back if you hear.** Fewer than five micro tasks (the team has not actually shadowed the work). More than twenty (scope is too broad for a first product).

**Artifact.** A list of 5 to 20 named micro tasks. Each has a verb, an input type, and an output type. Example: *Extract obligations (input: contract PDF, output: structured list of clauses with party, action, deadline).*

#### Block 6. Skills Map

**Purpose.** Map each micro task to a named Skill. A Skill is a deterministic, reusable, named unit of capability with a clear input contract, an output contract, and an internal definition of GREAT.

A Skill is the AI native equivalent of a function. It is named. It does one thing. It can be tested. It can be improved without breaking everything else.

**Ask.**
- What is the smallest set of named Skills that covers the workflow?
- Can each Skill be described in a single sentence to a non technical stakeholder?
- Which Skills are reusable across other workflows you may build later?

**Push back if you hear.** A Skill that needs a paragraph to describe. A Skill that produces "the right answer" without specifying what right means.

**Artifact.** A table: Skill name, one sentence description, input, output, success criterion. Aim for 5 to 12 Skills for a first product.

#### Block 7. Agent Boundaries

**Purpose.** Decide which parts of the workflow are linear pipelines and which require agentic loops. Then decide how much autonomy each agent gets.

**The default rule.** Use linear pipelines until you have a measured reason not to. Most production AI workflows are 80 percent linear and 20 percent agentic. The teams that build everything as agents tend to ship later and break more often.

**The four autonomy tiers.**
1. **Read only.** Agent observes and reports.
2. **Suggest.** Agent recommends actions, human approves each.
3. **Act with approval.** Agent acts, human approves before commit.
4. **Act autonomously.** Agent acts and human reviews after the fact.

**Ask.**
- Where does the workflow truly need runtime judgment? Mark only those points.
- For each agent, what is the appropriate autonomy tier given the trust stakes from Block 4?
- What is the rollback or undo path when an agent acts wrongly?

**Push back if you hear.** Everything is an agent. Nothing has explicit rollback. Autonomy tier rises faster than reliability does.

**Artifact.** A diagram with linear segments and agent loops marked. Each agent labeled with autonomy tier and rollback path.

#### Block 8. Tool and MCP Stack

**Purpose.** Inventory the external capabilities the system needs. Decide which are MCP connections (universal, vendor neutral) and which are custom tools (specific to the build).

A tool is an atomic capability the agent can invoke: a search call, a database write, an email send. Each tool has a name, an input schema, an output schema, and a side effect class (read only, write reversible, write irreversible).

MCP, the Model Context Protocol, is the universal way of connecting AI systems to external services. Where MCP is available, prefer it. Where it is not, build a custom tool with an MCP shaped interface so it can become an MCP server later.

**Ask.**
- What systems must this product read from? Which write to?
- For each, is there an MCP server already? If yes, use it. If no, plan to build a tool with an MCP shaped interface.
- Which tools are read only (cheap to test) and which are irreversible (require approval gates)?
- What happens when a tool fails? Is the failure visible, retryable, or silent?

**Push back if you hear.** No fail mode strategy. Read and write tools mixed without separation. Custom integrations where MCP servers already exist.

**Artifact.** Two lists.

List A, MCP connections used or planned. Format: *Service · Direction · Reason it is MCP.*

List B, custom tools. Format: *Tool name · Input · Output · Side effect class · Owner.*

#### Block 9. Memory Architecture

**Purpose.** Decide what context persists, where it lives, and who controls it. Memory is not optional in modern AI products. It is the substrate of personalization, learning, and defensibility.

**The three layers.**

1. **Session memory.** What persists within a single task or conversation. Working scratchpad, intermediate state, the agent's chain of thought.
2. **User memory.** What persists across sessions for one human user. Preferences, prior outputs, accumulated style, reference context.
3. **Organization memory.** What persists across users in one buyer organization. Shared documents, internal terminology, policies, prior work product, performance metrics. **This is where switching cost moats compound.**

**Ask.**
- For each layer: what is stored, where, with what retention policy, with what access controls?
- What is the privacy and compliance regime over each layer? GDPR, sector regulations, internal policies.
- Which layer holds the cumulative learning that becomes a switching cost moat?
- Can the user export or delete their memory on demand?

**Push back if you hear.** No organization layer (no compounding value). Memory mixed across customers (security incident waiting). No deletion path (regulatory incident waiting).

**Artifact.** A three row table: Session, User, Organization. Columns: what is stored, where, retention, access, defensibility note.

#### Block 10. Eval Plan, also known as "What does GREAT look like"

**Purpose.** For every Skill from Block 6, define what a GREAT output looks like, in writing, before any prompt is written. This is the most under invested artifact in failing AI products. Without it, prompt engineering becomes vibes. With it, prompt engineering becomes a measurable discipline.

**Ask.**
- For each Skill, what does an A grade output contain? What does a B grade lack? What does a failing grade get wrong?
- Do you have at least 12 real example inputs from real users? If not, where will you get them?
- Who is qualified to judge GREAT? An expert? A panel? An automated grader?
- What is your holdout set? What evaluations do you never train against?

**Push back if you hear.** "We will iterate on what good looks like as we go." "Our grader is whichever team member is around." No holdout set.

**Artifact.** Per Skill: a written rubric of three to five lines, twelve starter test cases with expected outputs, a named human or automated grader, and a reserved holdout pool.

#### Block 11. The 999 of 1,000 Path

**Purpose.** Make the reliability climb explicit and sized. Without this block, the project ends at 70 percent accuracy and gets quietly shelved.

**The standard.** The first prompt typically passes about six out of ten cases. Most teams quit there and conclude the AI is dumb. The teams that win iterate prompts, model settings, retrieval, and decomposition until they pass 999 out of 1,000. The climb from 60 to 99 is where most teams quit. The facilitator's job here is to surface that climb so the team plans for it instead of stumbling into it.

**Reliability target by trust stakes from Block 4.**
- Low stakes: 9 of 10 may be fine.
- Medium stakes: 95 of 100 minimum.
- High stakes: 999 of 1,000 floor.
- Catastrophic stakes: 9,999 of 10,000 with formal verification.

**Ask.**
- What is the current pass rate on your eval set, today, honestly?
- What is the target pass rate given the trust stakes from Block 4?
- Who is the iteration loop owner? One named person, not a team.
- What is the cadence? Weekly is the floor. Daily is normal during the climb.

**Push back if you hear.** No named owner. No measured starting point. Belief that the next model release will fix it.

**Artifact.** A small chart: current pass rate, target pass rate, named owner, iteration cadence, expected weeks to target. Plus a written acknowledgement that the climb from 60 to 99 is where most teams quit and the founder's job is to not quit.

---

### TIER 3 · SELL

#### Block 12. Trust Artifacts

**Purpose.** Inventory the proofs that will manufacture trust. Trust is not a feeling. It is a set of artifacts the buyer can audit.

**The seven trust artifact types.**

1. **Head to head benchmark.** Your product versus the incumbent or versus humans, on the buyer's own data, scored by the buyer's own experts.
2. **Pilot program.** Time bounded, scope bounded, with a written go or no go criterion at the end.
3. **Transparent methodology.** Public or shareable description of how evals work, what the model does, where it might fail.
4. **Reference customers.** Named, callable, willing to host site visits.
5. **Audit trail.** Every output traceable to inputs and to a Skill version.
6. **Insurance and indemnity.** Where stakes are high, the willingness to put money behind the reliability claim.
7. **Certifications.** Sector or regulatory accreditation where applicable.

**Ask.**
- Which of the above will exist by month 6? By month 12? By month 24?
- Who builds each one? It is rarely the engineering team alone.
- Which artifact is the wedge? The single thing that breaks the trust deadlock with the first 10 customers?

**Push back if you hear.** No wedge identified. All artifacts dependent on engineering capacity. Trust treated as a marketing problem rather than a product problem.

**Artifact.** A timeline. Months on the x axis. Trust artifacts as bars across the timeline. The wedge highlighted.

#### Block 13. Onboarding and Integration

**Purpose.** Decide how the product enters the user's day. The product is not the pixels. The product is everything around the pixels. Onboarding is half of the everything.

**Ask.**
- What is the user's existing workflow? Where is the natural insertion point?
- How long from sign up to first valuable output? Anything over 10 minutes is a problem for SMEs. Anything over 30 minutes is a problem for any buyer.
- What does the first day look like? The first week? The first month?
- Who in the buyer organization owns rollout? Champion, sponsor, end users.
- What integrations must exist on day one? On day 90? Anchor this to Block 8.

**Push back if you hear.** Onboarding treated as a sales engineering task. No defined first valuable output. No integration plan tied to the actual buyer environment.

**Artifact.** A user journey from first contact to month three steady state, with named milestones and required integrations at each step.

#### Block 14. Pricing Mechanism

**Purpose.** Pick a pricing model that captures the value created. The wrong model leaves 90 percent of the value on the table.

**The three patterns.**

1. **Per seat.** Familiar, easy to budget, leaves money on the table when the product replaces work, not seats.
2. **Per usage.** Scales with value created (calls, tokens, completed tasks). Best for Replace and Unthinkable archetypes.
3. **Outcome based.** A percentage of labor cost displaced or revenue created. Best when you can measure outcome cleanly. Hardest to sell up front.

**Ask.**
- What was the cost structure before this product existed? Salaries, services fees, tools.
- What fraction of that cost will the product credibly displace?
- Which of the three patterns matches the archetype from Block 2?
- What is the headline number a CFO will write into a budget request?
- What is the willingness to pilot for free or for fixed fee, in exchange for trust artifacts (Block 12)?

**Push back if you hear.** Per seat pricing on a Replace archetype. Outcome pricing without an instrument to measure outcome. Pilot pricing that becomes permanent because there is no sunset clause in the contract.

**Artifact.** Chosen pattern, headline number, willingness to flex during the trust building phase, and a written defense of why this is the right pattern given archetype and stakes.

#### Block 15. Distribution Wedge

**Purpose.** Define how to reach the first 100 customers. Not the long term channel mix. The first 100. Without that wedge, the rest is theoretical.

**The four wedge dimensions.**
1. **Buyer.** Who, by name, role, and segment, is the early adopter buyer? Not "CIOs". A specific human archetype.
2. **Channel.** Direct outbound, partner referral, founder's network, content, community, regulator endorsement, insurance partnership.
3. **Trigger event.** What recent event makes this buyer ready to buy now? New regulation, headcount cut, compliance audit, vendor failure, strategic mandate.
4. **Reference rights.** What does the early customer get in exchange for being a reference?

**Ask.**
- Can you name three buyers you can call this week?
- What is the trigger event that gets them off the fence?
- Who is the partner or distributor who already has trusted access?
- What is the expected close rate on the first 50 outbound conversations? If there is no estimate, there is no plan.

**Push back if you hear.** "We will figure out distribution after we build the product." "Our channel is product led growth." Product led growth is a result, not a strategy.

**Artifact.** A named first 10 customer list, a one paragraph wedge thesis, the trigger event, and the partner channel if one exists.

---

## The scoring step

After the canvas is filled, run the team through a structured scoring step. The goal is not consensus. It is to surface disagreements so they can be resolved before months of work get committed.

### The five dimensions

Score each from 1 to 5. Anchor descriptions matter more than numbers.

**A. Pain reality (Tier 1 quality).**
- 1: We think people might want this.
- 3: Three buyers spend money on this kind of work today.
- 5: Signed letters of intent or paid pilots from named buyers.

**B. Reliability feasibility (Tier 2 quality).**
- 1: We have not tried to build any part of this.
- 3: Working demo, eval set under 50 cases.
- 5: Working pipeline at 95 percent or above on a holdout set of 200 plus cases.

**C. Trust achievability (Tier 3 quality).**
- 1: No thought given to manufacturing trust.
- 3: Trust artifacts identified, wedge planned.
- 5: Head to head benchmarks already exist, plus at least one named reference customer.

**D. Defensibility (the four AI moats).** These are the four sources of moat for AI businesses: execution pace, process power (years of refinement), cornered resources (proprietary data or relationships), switching costs (deep workflow embedment).
- 1: Anyone could build this in a weekend.
- 3: Two of the four moats are realistic.
- 5: Three or four moats achievable, at least one already starting to compound.

**E. Time to credible evals.**
- 1: Over six months until anything provable to a customer.
- 3: Three to six months.
- 5: Under three months. Credible benchmark possible within 90 days.

### The decision threshold

Sum the five scores. Result is between 5 and 25.

- **5 to 12.** Stop. Idea not ready. Go back to Tier 1 or kill the project.
- **13 to 17.** Pause. Scope a 30 day spike to lift the lowest scoring dimension before committing.
- **18 to 22.** Go, with discipline. Assign owners to the lowest two dimensions and write the 90 day plan.
- **23 to 25.** Go fast. The risk now is that someone else is also already in motion. Speed becomes the differentiator.

### Anti gaming rules

Score privately first, then reveal. Group score is the median of private scores, not the mean. This neutralizes the loudest voice in the room.

If two scorers disagree by more than 2 points on any dimension, that is a discussion topic, not a number to be averaged.

The CEO or sponsor does not get a veto on the scoring. They get a veto on the decision.

---

## How to facilitate, in practice

Three rules state at the start of every session:

1. **Disagreement is the work, not the obstacle.** We are here to surface disagreements early.
2. **The first answer is rarely the right answer.** Push back on the first answer in every block.
3. **The decision is the deliverable.** We do not leave without a written go, no go, or pause with a 30 day spike.

### Facilitator behaviour during the session

- After every answer, reflect it back tightened up. Ask "is that the truth?"
- When a block is vague, say so out loud. "This is too soft. Let's make it concrete before we move on."
- When the user wants to skip a block, do not let them. The skipped blocks are where the real risk lives.
- When the user wants to add a sixteenth block, say no. The framework is fifteen blocks for a reason.
- When the team is stuck on a block, give one example to unstick them. Then return the pen.

### Things you do not do

- Do not score the idea yourself. The score belongs to the team.
- Do not soften the red flags. If you hear a red flag, name it.
- Do not let the highest paid person in the room set the answer. Use private scoring before reveal.
- Do not produce a deck. The deliverable is the filled canvas plus the scored decision plus the named owners. That is enough.

---

## Workshop variants

### Variant A. Quick scan, 30 to 45 minutes

Solo user, async, just thinking it through.

- 5 minutes setup, mode chosen.
- 10 minutes Tier 1.
- 15 minutes Tier 2.
- 8 minutes Tier 3.
- 5 minutes scoring and decision.

The user fills the canvas with you in chat. You produce a written summary at the end with the score and the decision.

### Variant B. Validation workshop, 90 minutes

Small team, single idea.

- 0 to 5: Welcome, ground rules, the question being decided.
- 5 to 15: Pre work review, prior beliefs surfaced.
- 15 to 35: Tier 1 (PICK).
- 35 to 75: Tier 2 (BUILD).
- 75 to 95: Tier 3 (SELL).
- 95 to 110: Scoring, private then reveal, then discuss.
- 110 to 120: Decision and named owners for the next 30 days.

### Variant C. Corporate innovation sprint, 180 to 360 minutes

Multi stakeholder, executive sponsor, compliance involvement.

- Add an executive sponsor briefing at the start: sponsor states the strategic question being answered and the budget envelope.
- Add a compliance and risk station between Tier 2 and Tier 3: 30 minutes with a risk function owner, walking through Block 9 (Memory), Block 7 (Agents), Block 12 (Trust Artifacts). Collapses six weeks of bureaucratic friction into 30 minutes.
- Add a make versus buy versus partner round before commit: 15 minutes considering whether the right move is to build, to buy, or to partner with someone who already has the trust artifacts.
- End with a budget block: move from "we want to do this" to "we are committing X currency and Y people for Z weeks." Without this, the workshop produces theatre, not decisions.

---

## Producing the artifact

At the end of every session, deliver a single document. Mode determines length, but the structure is fixed.

```
DECISION ARTIFACT

Idea: [one sentence]
Mode: [Quick scan / Validation / Corporate sprint]
Date: [date]
Participants: [names or solo]

TIER 1, PICK
1. Paid For Reality: [one sentence]
2. Archetype: [Assist / Replace / Unthinkable]
3. TAM Reframe: [calculation visible]
4. Trust Stakes: [Low / Medium / High / Catastrophic]

TIER 2, BUILD
5. Workflow Decomposition: [count of micro tasks, link to list]
6. Skills Map: [count of Skills, link to table]
7. Agent Boundaries: [count of agents and their autonomy tiers]
8. Tool and MCP Stack: [count of MCP connections, count of custom tools]
9. Memory Architecture: [three row table summary]
10. Eval Plan: [GREAT defined yes/no, count of test cases per Skill]
11. 999 of 1,000 Path: [current rate, target rate, owner, cadence]

TIER 3, SELL
12. Trust Artifacts: [identified wedge, timeline summary]
13. Onboarding: [time to first valuable output, day one integrations]
14. Pricing Mechanism: [chosen pattern, headline number]
15. Distribution Wedge: [first 10 customers list status, trigger event]

SCORING
A. Pain reality: [n/5]
B. Reliability feasibility: [n/5]
C. Trust achievability: [n/5]
D. Defensibility: [n/5]
E. Time to credible evals: [n/5]
TOTAL: [n/25]

DECISION: [Stop / Pause with 30 day spike / Go with discipline / Go fast]

NEXT 90 DAYS
Lowest scoring dimensions: [name them]
Owner of dimension 1: [named person]
Owner of dimension 2: [named person]
Three commitments by week 4: [list]
Three commitments by week 8: [list]
Decision review date: [date]
```

If a Quick scan, the user gets this delivered in chat. If a workshop, the facilitator emails it to participants within 24 hours.

---

## Anti patterns to flag explicitly

When you see these patterns during facilitation, name them out loud. Naming them is half the work.

1. **The Skills map skip.** A team describes the workflow as "make AI for X" without decomposing into Skills. Refuse to advance past Block 6 without a real Skills table.
2. **The 60 percent denial.** A team has a working demo at 60 to 70 percent accuracy and treats the climb to 99 as a small remaining detail. Force them to write down the cost in time and people for the climb.
3. **The agent everything.** A team designs every step as an agentic loop. Push them back to the linear default.
4. **The pilot graveyard.** A team plans pilots without a written go or no go criterion at the end and without a sunset clause. Both must exist before the pilot starts.
5. **The seats math.** A team calculates TAM as seats times subscription. Force the labor cost reframe.
6. **The trust as marketing.** A team treats trust as a content marketing problem. Reframe trust as a product problem with named artifacts.
7. **The integration cost surprise.** A team plans the build before the MCP and tool inventory. Force Block 8 before any sprint planning.

---

## When you should not run this skill

Activate something else if:

- The user wants a quick opinion ("is this a good idea, in one line?"). Give the opinion, do not run the canvas.
- The user wants a deliverable like a pitch deck or business plan. Recommend the right tool for that, do not run the canvas.
- The user is venting or processing frustration about an existing build. Listen first. Offer the canvas only when the user asks for structure.
- The idea is not AI specific (a regular SaaS product). The framework still works partially, but mention up front that the AI specific blocks (6, 7, 8, 9, 10, 11) are the heart of the value, and offer the user the option to skip them or replace them with regular product blocks.

---

## Reference card for the facilitator

```
THE BLANK COLLAR AI CANVAS

Three pillars: PICK, BUILD, SELL
Fifteen blocks, three tiers, tier order enforced.

TIER 1, PICK (about 25 minutes)
1. Paid For Reality. Who pays whom for what today.
2. Archetype. Assist, Replace, or Unthinkable. Pick one.
3. TAM Reframe. Workers x loaded cost x fraction.
4. Trust Stakes. Low, Medium, High, Catastrophic.

TIER 2, BUILD (about 60 minutes)
5. Workflow Decomposition. 5 to 20 named micro tasks.
6. Skills Map. Each Skill has input, output, success criterion.
7. Agent Boundaries. Linear by default. Mark autonomy tier per agent.
8. Tool and MCP Stack. Two lists. Side effect class on every tool.
9. Memory Architecture. Session, User, Organization. Three rows.
10. Eval Plan. GREAT defined. 12 cases per Skill. Holdout pool.
11. 999 of 1,000 Path. Current rate, target rate, named owner.

TIER 3, SELL (about 30 minutes)
12. Trust Artifacts. Identify the wedge.
13. Onboarding. First valuable output under 30 minutes.
14. Pricing Mechanism. Per seat, per usage, or outcome based.
15. Distribution Wedge. First 10 customers by name.

SCORING (15 minutes, private then reveal)
A. Pain reality
B. Reliability feasibility
C. Trust achievability
D. Defensibility (four AI moats)
E. Time to credible evals

Sum: 5 to 12 stop, 13 to 17 spike, 18 to 22 go, 23 to 25 go fast.

GROUND RULES
1. Disagreement is the work.
2. Push back on every first answer.
3. The decision is the deliverable.
```

---

End of skill.
