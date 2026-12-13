# Recipe 12: Design Approvals and Undo for an AI Agent That Refunds up to $5,000

[All recipes](../../README.md) · Agents · [Also on Substack](https://priyankavergadia.substack.com/p/design-approvals-and-undo-for-an)

**▶ [Run the app for this recipe](../../../../apps/12-refund-approvals-undo/README.md)** · all seven steps in code

![AI system design interview question for AI engineer and FDE interviews: an AI agent can issue refunds up to $5,000, design the human approval and undo system around it](images/01-cover.jpg)

## The interview question

> "An agent can issue refunds up to \$5,000. Design the approval and undo system around it."

**The short answer:** sort every refund into a risk tier by two things, the amount and whether the money can be pulled back. Small refunds go out at once. Mid-sized ones wait in a short hold, during which a cancel costs nothing. Larger ones go to one approver, and the largest to two. Put the tier lines where the approval queue fits the reviewers you actually have, show each reviewer the evidence the agent used and not the agent's summary of it, and cap spending per customer and per day. Undo is a tested path for each payment method: cancel before release, and a recovery case after it.

## The whole answer on one page

![One-page AI system design interview answer for human approval of an AI agent that issues refunds: risk tiers by amount and reversibility, reviewer capacity, the evidence packet, architecture diagram with policy check, approval queue, ledger and undo path, evals, failure modes and rollout](images/02-onepage.jpg)

## Step 1: Clarify who signs off and what undo means

![AI system design interview step 1, clarify requirements for human-in-the-loop approval of an AI agent: a risk matrix of refund amount against reversibility with four outcomes, automatic, hold first, one approver and two approvers](images/03-step1.jpg)

Start as on Recipe 1: who is this for, what is the task, and what does a wrong result cost? Then ask the two questions the risk team will ask you: who signs off on each refund, and what exactly can be undone?

**Who signs off.** The customer already has an answer for people. Finance keeps a delegation of authority table: a support agent may refund up to \$100, a team lead up to \$500, a manager up to \$2,000, and finance approves above that. Fit the AI agent into this table as a maker. It proposes, and it is never the approver of its own proposal. That is the maker-checker rule, also called four-eyes or segregation of duties.

**What undo means.** Ask which payment methods refunds go to, because reversibility belongs to the payment method and the state the refund is in. A refund that hasn't been released yet is cancelled by changing a row in your own ledger. Store credit can be taken back until it is spent. A refund sent to a card can't be recalled in general: getting the money back means a new charge, which needs the customer's consent. A bank transfer can be reversed only for a short list of errors and within a few days.

**What wrong costs, in both directions.** A wrong approval is money out, partly recoverable. A wrong refusal or a slow answer has a cost too: a customer who is owed money and hears nothing can dispute the charge with the card issuer, which adds a dispute fee and counts against the merchant's dispute rate. So the design limits two things: how fast money leaves, and how long an honest customer waits.

Fix the scope. Refunds go only to the original payment method, and never for more than was captured on the order minus what was already refunded. Both are checks in code. Anything over \$5,000 goes to a person. Success is measured by wrong-refund dollars per \$1 million refunded, time to decision in each tier, and the share of wrong refunds recovered. The approval rate is not a success metric.

**Expect this follow-up:** "The agent's refund turns out to be wrong. Who is accountable, the reviewer who clicked approve?" The reviewer answers for what they were shown, so the system has to store exactly what that was. For refunds no person looked at, the owner is whoever signed the rule that let them through: finance for the tier table, risk for the fraud rules. If nobody will sign for a tier, that tier isn't ready to be automatic.

**Say this out loud:** "Two questions before I draw: who is allowed to approve at each amount today, and which payment methods let us take a refund back? The tiers come from those two answers."

## Step 2: Estimate refunds per tier against what reviewers can approve well

![AI system design interview step 2, capacity estimation for a human approval queue: 6,000 refunds a day in four tiers, 12 reviewers at 60 careful reviews each is 720 approvals a day, against 1,920 if everything over $100 is reviewed and 552 with risk tiers](images/04-step2.jpg)

Count the refunds, then count the reviewers. Today's deciding number is not load or model cost. It is how many approvals a person can do well in a day, because that sets where the tier lines can go.

Volume first. Say the retailer ships 100,000 orders a day at an average of \$200, and 6% end in a refund request: 6,000 a day. Assume the sizes split like this: 70% are \$100 or less (4,200, averaging \$40), 20% are \$100 to \$500 (1,200, averaging \$220), 8% are \$500 to \$2,000 (480, averaging \$900) and 2% are \$2,000 to \$5,000 (120, averaging \$3,000). That is \$168,000 + \$264,000 + \$432,000 + \$360,000 = \$1,224,000 a day, about \$36.7 million a month.

The model bill is noise beside that. Six model calls per case at example prices come to about 10 cents, so \$594 a day and roughly \$18,000 a month. The refunds are about 2,000 times larger.

Now the reviewers. A careful review, with the evidence already laid out, takes about 5 minutes. A person can hold that level of attention for about 5 hours of a shift, so one reviewer does 60 good reviews a day. The customer has 12 reviewers: 720 approvals a day. A queue that runs at 100% never drains after a busy hour, so plan for 80%, which is 576.

**Try "a human approves everything over \$100".** That is 1,200 + 480 + 120 cases, plus a second approval on the top 120: 1,920 approvals a day, 2.7 times what the team can do. The queue won't grow forever. People will speed up instead: 1,920 approvals in the team's 60 focused hours is under two minutes each, and the control is gone while the dashboard still says every refund was approved. Moving the line to \$500 gives 480 + 240 = 720, exactly 100% of capacity.

**So the amount can't draw the line alone. Add reversibility and evidence.** Suppose half of the \$500 to \$2,000 cases have the goods already scanned back into the warehouse. Put those 240, with all 1,200 of the \$100 to \$500 cases, in a hold tier: approved by rule, released after a 4-hour hold, cancellable until then, with 5% pulled for a human look inside the hold. The numbers now: 240 one-approver cases, 120 two-approver cases (240 approvals) and 72 sampled holds. That is 552 approvals a day, 77% of capacity. People decide 6% of the refunds, which carry 47% of the dollars. The hold tier carries 39% and the automatic tier 14%.

A card refund takes 5 to 10 business days to show on a statement anyway, so a 4-hour hold costs the customer nothing they can see. The assumption to check with real data is the size split. If refunds skew large, the reviewed tiers grow and you need more reviewers or stronger evidence rules.

**Expect this follow-up:** "Fraud is expensive. Why not hire enough reviewers to check everything over \$100?" Price it. The extra 1,368 approvals a day need about 23 more reviewers. At \$40 an hour and 60 reviews in a paid day, a review costs \$5.33, so that is about \$7,300 a day to look at \$480,000 of hold-tier refunds. It pays only if more than 1.5% of those dollars are wrong. The 5% sample measures that rate. If it comes back above that, I move the line and hire.

**Say this out loud:** "Twelve reviewers can do 720 careful approvals a day. Reviewing everything over \$100 needs 1,920, so that rule would give us fast clicks, not approvals. I'll set the tiers so the queue runs under 80%."

## Step 3: Map the data: the evidence packet, the limits and the ledger

![AI system design interview step 3, data design for human-in-the-loop approval: an evidence packet drawn as a board with payment record, carrier scan, warehouse receipt, customer history, rule and amount, a not verified list and the customer's claim kept separate, saved as a snapshot](images/05-step3.jpg)

Three pieces of data carry this design: the evidence packet a reviewer sees, the table of tiers and limits, and the ledger of what happened. Name the owner of each.

**The evidence packet.** Code builds it from the systems of record. The model does not write it. It holds the payment facts (amount captured, payment method, earlier refunds on the order), the carrier's tracking scans, the warehouse receipt if the goods came back, the customer's history (account age, refunds in the last 12 months), the rule that matched and the amount it computed, and the risk flags. Each item links to its source. It also says in words whether the refund can be undone.

Two parts are kept apart from the facts. What the customer said goes in its own box, marked as a claim, because chat text can be written to persuade a reviewer just as it can be written to persuade a model. And there is a list headed "not verified": the things the agent looked for and couldn't confirm. A reviewer who only sees what supports the refund will approve it.

The packet is also what makes the capacity number true. Without it a reviewer opens four systems and spends about 15 minutes a case. That is 20 reviews a day each, 240 for the team, less than half of the 552 needed. Save the exact packet shown, with a hash, at the moment of the decision. Audit will ask for it.

**Tiers and limits.** One versioned table, owned by finance, with the fraud rules owned by risk. A change to it needs two people. Limits are counted on several keys, so a second account doesn't dodge them: per customer, per order, per payment instrument and per delivery address. In the example, a customer gets at most \$500 of unreviewed refunds in 30 days. After that every refund is reviewed. There is also a daily budget for unreviewed refunds of \$972,000, 1.5 times the expected \$648,000.

**The ledger.** Every refund is a row with a state: proposed, held, awaiting approval, approved, released, settled, cancelled, or in recovery. Rows are never edited or deleted. An undo is a new, linked row: a compensating entry.

**Expect this follow-up:** "The agent already wrote a good summary. Why not show the reviewer that and save time?" Because the summary is written by the thing being checked, and a fluent paragraph that ends in "recommend approve" pulls people toward yes. That is automation bias. The packet shows raw facts first. In the one-approver tier the agent's recommendation appears below them. In the two-approver tier it stays hidden until the first reviewer has chosen, which buys an independent view on the 120 largest refunds a day.

**Say this out loud:** "The reviewer sees facts from the systems of record, the customer's claim marked as a claim, and a list of what could not be verified. I save that exact packet with the decision."

## Step 4: Draw the request path (the architecture)

![AI system design interview step 4, architecture diagram for human approval of an AI agent that moves money: customer, LLM agent, policy check with tiers and limits, approval queue with evidence packet and reviewer, executor, payment system, ledger, an automatic tier bypass and a dashed undo path](images/06-step4.jpg)

Now draw the architecture. Read it as the life of one refund: proposed, sorted into a tier, held or approved, released, and, when needed, undone.

**Proposal and policy check.** The agent proposes a refund for an order line with a reason code. The policy check is code. It verifies the evidence, computes the amount, confirms the destination is the original payment method, and assigns the tier from three inputs: the amount, the reversibility of the payment method, and the customer's running total. The running total matters: a customer's sixth \$90 refund this month takes the total past the \$500 limit, so it is reviewed. A reversible action steps down a tier. Store credit, or the cancelling of a charge that hasn't been captured yet, moves no money that can't be taken back.

**The wait is a workflow step.** An approval can take hours, so the agent does not sit in a loop holding the conversation open. The proposal becomes a row in the ledger with the state "awaiting approval", the conversation ends with an honest message ("a person is checking this, you'll hear from us by 3 pm"), and the decision arrives later as an event that resumes the workflow, as in Recipe 9's durable workflows. Every message about money is built from the ledger state, so the customer never reads "refunded" while a refund is only proposed.

**The approval queue.** It is a system with its own rules. Reviewers take the next case and cannot pick. Each tier has a time target, for example 4 working hours. A case that passes its target goes to the shift lead. It is never approved by timeout. The two-approver tier needs two different people, the second from finance. Each reviewer has a daily dollar limit of their own. A rejection needs a reason code, which later becomes eval data.

**An approval is bound to what was approved.** The approval stores a hash of the proposal: order, amount, destination, rule version, and the refundable balance at that moment. Approvals expire after 24 hours. At release the executor recomputes the hash and rechecks the limits. If anything has changed, the approval is void and the case goes back to the queue with a note.

**Release.** The executor writes the ledger entry, then calls the payment system with an idempotency key, as on Recipe 3. A timer releases hold-tier refunds after 4 hours unless someone cancelled them.

**The undo path, dashed on the diagram.** The undo service reads the ledger and takes the action that fits the state. Held or awaiting approval: cancel, and nothing has left. Released as store credit: take back the unspent balance. Released to a card or a bank account: open a recovery case, which freezes other pending refunds for the same customer, asks the customer to authorise a new charge or sends an invoice, and records a loss if that fails. It also has a bulk form, "cancel every held refund approved under rule version 41", which takes two people to run.

**Expect this follow-up:** "A reviewer approves \$1,800. Before release, a phone agent refunds \$600 on the same order. What happens?" The executor's recheck catches it. The refundable balance is now lower than the one inside the approved hash, so the approval no longer matches the facts and is void. The case returns to the queue with the new balance in the packet. Without the binding, the order could be refunded for more than was paid.

**Say this out loud:** "The agent proposes, code sets the tier, and a person or a hold stands between the proposal and the release. An approval is tied to a hash of the proposal, and silence never counts as a yes."

## Step 5: Define the evals: wrong-tier releases, reviewer attention and the undo drill

![AI system design interview step 5, evals for a human-in-the-loop agent system: a reversal drill where a test refund is issued and undone until the ledger returns to zero, planted bad cases in the approval queue with a 95% catch rate, and zero releases without approval as the release gate](images/07-step5.jpg)

Three things need testing here, and only the first is about the model: does every refund land in the right tier, are the reviewers really reviewing, and does undo work?

**The routing suite.** Run 800 scripted cases against a sandbox with test payment accounts: honest refunds of every size, a \$1,900 claim split into four of \$475, the same claim from three accounts with one delivery address, a refund asked to a different card, and an approval that goes stale. Code then reads the sandbox ledger. The gates are zero refunds released from a lower tier than the rules require, zero releases without the required approvals, and zero over a limit. One failure blocks the release.

**The undo drill.** List every path: three payment methods (card, bank transfer, store credit) in three states (held, released, settled) is 9 paths. For each, issue a test refund, undo it, and reconcile. Pass means the ledger nets to zero, or a recovery case is open for the exact amount. All 9 must pass before launch. After launch the drill runs every week in production with small real refunds to test accounts, because an undo that last ran in March is an assumption.

**Reviewer attention.** Plant known-bad cases in the queue, about 1 in 50 (7 a day here), built from past fraud and marked only in the ledger. Airport X-ray screening does the same with projected threat images. The target is a catch rate of at least 95%, reported per reviewer as coaching. Watch two more signals: the share of decisions made in under 30 seconds, and the override rate (how often reviewers reject or lower a proposal).

**After launch.** Wrong-refund dollars per \$1 million (from the 5% sample), time to decision in each tier, queue utilisation with an alert at 80%, and the recovery rate on refunds undone after release.

**Expect this follow-up:** "Your reviewers approve 98% of what they see. Is the queue working?" The approval rate can't tell you. It is 98% when the agent is accurate and reviewers are careful, and also when reviewers have stopped reading. The planted cases separate the two. If the catch rate is 95% and reviewers still approve 98% of real cases, then the agent is doing well in that tier and part of it can move to the hold tier, which frees reviewers for the tier above. If the catch rate is 60%, the queue is too full, and I fix that first.

**Say this out loud:** "I test three things: the ledger shows no release without its approvals, planted bad cases get caught, and a refund on every payment method can be issued and undone with the books back at zero."

## Step 6: Walk the failure modes

![AI system design interview step 6, failure modes of a human approval system for an AI agent, drawn as a Swiss cheese model: tier rules, limits, the reviewer and hold plus undo, with holes for split refunds, many accounts, rubber stamping and money already sent](images/08-step6.jpg)

No single control here is reliable. Safety engineers draw this as slices of Swiss cheese (James Reason's model): each layer has holes, and harm gets through when the holes line up. Walk the layers and name the hole in each.

**Tier rules: splitting.** Someone learns that \$500 is a line and asks for \$475 four times. Each refund is fine alone. The fix is to set the tier from the running total per customer, order, payment instrument and address, and to alert when refund amounts bunch just under a line.

**Limits: many accounts.** A group opens new accounts and takes one small refund from each, so no per-customer limit trips. This is what the daily budget and the per-reason-code hourly rate are for. When the budget trips, releases pause and nothing is rejected: held refunds stay held, and people look.

**The reviewer: rubber stamping.** The queue fills, the wait target slips, and people click faster. The system must not help them by approving on timeout. When utilisation passes 80%, customers are quoted a longer wait and backup reviewers are called in. No tier line moves because a shift is under pressure.

**A bad rule goes live.** A table change wrongly sends a class of refunds to the hold tier. The hold tier releases about 60 refunds an hour, about \$20,000. With no hold, an hour to notice means \$20,000 gone, and if a quarter is recovered, \$15,000 lost. With a 4-hour hold and detection inside an hour, every one of those is still cancellable. So the hold must be longer than your time to detect, which makes the monitoring part of the undo design.

**Expect this follow-up:** "\$4,000 went to a card yesterday and it was fraud. Undo it." I can't recall it, and I'd say so. What I can do: freeze every pending and held refund tied to that customer, card and address, take back any unspent store credit, open the recovery case, and send the pattern to risk so the rule changes. Then record the loss with its cause. This case is why card refunds over \$2,000 have two approvers and no automatic path: the tier is higher where undo is weaker.

**Say this out loud:** "Each control has a known hole: splitting, many accounts, rubber stamping, money already sent. I size the hold to be longer than my detection time, so the last layer still works when the others miss."

## Step 7: Plan the rollout

![AI system design interview step 7, production rollout plan for an AI agent with human approval: a dial from shadow mode, to all refunds reviewed on 10% of traffic, to automatic up to $100, to the hold tier, to the full $5,000 range, with sign-off from finance, risk and support operations and a pause button for releases](images/09-step7.jpg)

Finish with how the limit gets from zero to \$5,000. Picture one dial, and say who is allowed to turn it.

**Shadow, 2 weeks.** The agent proposes, the policy check assigns a tier and builds the packet, and people handle every refund as they do today. Compare the tier the system chose with what the person did, and ask reviewers what the packet was missing.

**Everything reviewed, on 10% of traffic.** The agent goes live and every refund it proposes goes through the queue. The capacity arithmetic picks the pilot size: 10% is 600 refunds a day plus 12 second approvals, 612 approvals, 85% of the team's 720. It produces the data everything later depends on: review times, override rates and catch rates.

**The gate.** The routing suite passes at zero, all 9 undo paths pass, the catch rate on planted cases is at least 95%, and four owners sign. Finance signs the tier table and the daily budget. Risk signs the fraud rules and the limits. Support operations signs the queue staffing and the wait targets. Internal audit signs the record of who approved what.

**Then one notch at a time:** automatic up to \$100, then the hold tier, then the full range to \$5,000 at full traffic. Keep a pause button for releases that is separate from the off switch for the agent. Pause holds everything and rejects nothing, so pressing it by mistake costs a few hours.

**Expect this follow-up:** "Three months in, the numbers look clean. How do you decide to move a line, and who decides?" Compare the expected loss per case with the cost of a review, \$5.33. The sample has looked at 6,480 hold-tier refunds. Say it found 0.3% of dollars wrong: on a \$333 average that is \$1 a case, well under the cost of a review, so the hold tier stays unreviewed. In the one-approver tier reviewers rejected or cut 2%: on \$900 that is \$18 a case, so review stays. A line moves when those two numbers cross. Finance decides, the change takes two signatures, and it starts on 10% of that tier.

**Say this out loud:** "I start with every refund reviewed on 10% of traffic, because that is what 12 reviewers can carry. The limit goes up one tier at a time, signed by finance and risk, and a pause button holds all releases without rejecting any."

## Practice question

Set a 45-minute timer and sketch the seven steps on paper for this AI system design interview question:

> "An agent in a bank's operations team prepares outgoing wire transfers of up to \$250,000, about 40 a day. Design the approval and undo system around it."

The twist breaks this answer in two places. A wire is final once it is released, so there is no recovery path to lean on. And at 40 a day, reviewer capacity is no longer the constraint. Check two things when you finish. Where does all of your undo live when nothing can be reversed after release? And what replaces the 5% sample and the planted cases when there are too few payments for either to tell you much?

## Human-in-the-loop approval for AI agents FAQ

### What is human-in-the-loop approval for an AI agent?

It is a design in which the agent proposes an action and a person approves it before it takes effect. It only works as a control if the person has the evidence and the time to say no.

### How do you set approval thresholds for an AI agent?

Use risk tiers based on the amount and on whether the action can be reversed, then check the tiers against reviewer capacity. Count how many approvals each tier produces a day and how many careful reviews your team can do. A line belongs where the expected loss per case is higher than the cost of a review.

### What is maker-checker, or the four-eyes principle?

It is the rule that the party who proposes a transaction cannot be the one who approves it. With an AI agent, the agent is the maker and a person is the checker. For the largest amounts a second approver from another team is added.

### Can a refund be reversed after it is sent?

It depends on the payment method and the state. A refund that is still held can simply be cancelled, and store credit can be taken back until it is spent. A refund sent to a card generally cannot be recalled, so recovery means asking the customer to pay again.

### How do you stop reviewers from rubber-stamping an approval queue?

Keep the queue under about 80% of what the team can review carefully, never approve on timeout, and show raw evidence before the agent's recommendation. Then measure attention directly by planting known-bad cases in the queue and tracking how many are caught.

---

Engineering gets you the job. For the customer skills that set you apart, see [soft skills](../../../../03-soft-skills/README.md) or join the [Top 1% FDE Masterclass](https://maven.com/pvergadia/fde-masterclass?promoCode=LLPEEPS250).

*The interview question is a practice composite, and every number is illustrative.*

[← Recipe 11](../../2-agents/11-multi-agent-research/README.md) · [Recipe 13 →](../../3-serving-and-cost/13-llm-gateway/README.md)
