![The FDE Universe](images/the-fde-universe/banner.png)

# The FDE Universe

_An FDE engagement, week by week: the decisions and the trade-offs._

Everyone is talking about FDEs, Forward Deployed Engineers, for a while now. But what does one actually do all day?

Let's say you are the head of claims at a health insurance company. Last year you tried an AI pilot. The demo was great, and then it sat on a laptop. It gave answers, but never showed where they came from. And once, it matched a claim to the wrong patient, and nobody could tell you why. After that, your team checked every answer by hand, so it saved no time at all.

That pilot didn't fail because the AI couldn't answer. It failed because nobody could see the reason behind the answers. Fixing that is what an FDE is for.

First, what is an FDE? Imagine you work for a company that builds AI solutions, and it sends you to one customer to solve a problem they have. You find the workflow that hurts, build against their data, get it running in their systems, and carry what you learned back to your own product team.

So here is what I want to show. An FDE is not defined by one skill. The job is a whole universe of skills, and what holds it together is customer-facing work and trust. I'll use real data from job postings, and one illustrative engagement with the claims intake team of a health insurer. The counts and timings in that example are illustrative, to explain the ideas. The market numbers are real.

## Decisions at a glance

| Decision | Why | What it prevents |
|---|---|---|
| Shrink the scope to one exception type: the wrong member ID | Clean claims already flow on their own; the pain is finding everything for the exceptions | Building for the kickoff request ("process our claims faster") instead of the real pain |
| Write "done" on one page, with a never-list, signed by the head of claims | Both sides trust the same finish line | An agent that guesses a match, changes billing codes or amounts, or decides coverage or medical care |
| Prototype on sample claims, personal details removed, while security reviews access | The access review takes weeks | Weeks of waiting, and building something that isn't what the analysts meant |
| The AI investigates; fixed rules are the gate | Real claims rarely match perfectly, but the final decision has to be explainable | A wrong patient match that nobody can explain, like the old pilot |
| Evals on two hundred past cases as the ship gate in CI/CD | A demo is not proof; the right answers already exist | Shipping a change that fixes even one case wrong, or one that only works on the easy plans and states |
| Start read-only, with its own login and only the permissions it needs, inside the customer's cloud | Health data is protected by HIPAA, and every access has to be logged | Patient data leaving the customer, and access nobody can trace |
| Three lanes for autonomy, agreed before go-live | Trust is designed, not requested | The agent acting alone on an unclear match, medical care, or possible fraud |
| Shadow mode on live claims | Compare what the agent would have done with what the analyst did, every step traced | Going live without knowing where the agent and the analysts disagree |
| Staged rollout behind a feature flag, with every fix recorded so it can be undone | Switch it off for one plan in minutes, fix it, switch it back on | One bad plan type affecting every claim, and fixes that can't be rolled back |
| Handover with a runbook, plus feedback to the product team | Every insurance company has this problem | A customer that can't own the agent, and the same thing built again for every customer |

## 1. The market asks for people skills more than Python

A couple of months ago, I collected 276 FDE job postings from 151 companies and tagged the skills in each one.

The most requested skill is not Python, and it's not an AI skill. It's customer-facing engineering, in 78% of the postings. Seven of the top ten skills are about delivery and working with people.

But being asked for is not the same as being the work. Under "what you will do", a skill is the job. Under "requirements", it's more of an entry ticket. Python is asked for in 53% of the postings, but only 8% of those mentions describe it as the work itself. So Python gets you in the door, but nobody hires an FDE just to write Python.

Scoping, turning a vague requirement into something you can actually build, is asked for in 55%, and 74% of the time it's described as the job. Rapid prototyping, 75%. Feeding what you learned back to the product team, 91%, the highest of all the common skills.

The role is also senior. Of the postings that state a level, 76% ask for senior or staff, but of those that state years, 60% ask for only three to five. So senior here means ownership, not a long career. And 62% of the postings that mention travel expect you to travel often, because the work happens at the customer.

So if you prepare for this role like a coding interview, you are preparing for the entry ticket, not the job.

## 2. The job starts long before any code

In our example, the kickoff room is full: the head of claims, IT, security, compliance, and finance, because every change to claims touches money. So in week one, the FDE doesn't build anything. They listen, and they write down who owns what, and who has to say yes before anything changes.

![Stakeholder map: who owns what, and who has to say yes](images/the-fde-universe/s7-stakeholder-map.png)

Then they sit with the analysts and follow one claim. Let's say it has the wrong member ID, because the patient changed plans last month. The analyst searches the member system, checks coverage, checks the doctor, reads the rules, and sometimes calls the doctor's office. Eight steps, six or seven screens, one claim.

The request at kickoff was "help us process our claims faster". But the clean claims already flow on their own. One analyst put the real pain in two sentences:

> "Honestly? Deciding takes a minute. Finding everything takes the rest of the morning."

That's the gap between what a customer asks for and what is actually the issue. Finding it is the most important thing an FDE does.

Then the FDE makes the problem small: just one kind of exception, the wrong member ID. And they write one page on what "done" means.

What it will do:
- Find the right member.
- Check coverage on the date of the visit.
- Fix the claim, or hand it to an analyst with everything already on the screen.

What it will never do:
- Guess a match.
- Change billing codes or amounts.
- Decide anything about coverage or medical care.

How we'll know it works, three numbers:
- How long these claims wait.
- How many it fixes with no person touching them.
- How many fixes are wrong. The target is zero.

The head of claims signs it. Now both sides trust the same finish line.

![The one-page definition of done, signed by the head of claims](images/the-fde-universe/s11-done-page-signed.png)

## 3. Build in parallel, and show it early

Access to real patient data needs a security review, and that takes weeks. So the FDE doesn't wait. They build on sample claims, with every personal detail removed, while security does its review.

Within a few days there is a first version, and the analysts' first reaction is: "That's not quite what we meant." One analyst points out that the old member ID is still valid for visits before the plan change. Another wants the evidence in the order they check it, not a long summary.

That's normal, and it's why you build small and show it early. Every fix takes a day or two, not a month, and the analysts start to trust it because now it works the way they work.

## 4. Where the AI thinks, and where it must not decide

If the agent only searched and checked, a simple rule could do it, as long as everything matched perfectly. In real claims, it almost never does. So the AI has four jobs.

1. **Search the way a person would.** The claim says Jon Smith, with an old, closed member ID. The member system has a Jonathan Smith, same birth date, same address. A rule sees no match. An analyst sees a nickname.
2. **Read documents.** A fax has a photo of the new insurance card, and the agent reads the new ID off it. That's vision.
3. **Find the right rule.** It searches the plan rules by meaning, not keywords. That's semantic retrieval, plus reasoning.
4. **Spot conflicting evidence.** Let's say one system says the new plan started November 1st, and another says the old plan runs until November 15th. A rule would just pick one. The agent notices, explains it, and hands the claim to a person. That's contextual reasoning.

But the AI doesn't make the final decision. The coverage check, and the gate that says "exactly one clear match, and coverage passes", are fixed rules. The AI is the investigator, and the rules are the gate. That's exactly what was missing in the pilot that matched the wrong patient.

![The AI investigates, the rules decide](images/the-fde-universe/s13-investigator-gate.png)

## 5. Evals: proof beats demos

"It looks right in the demo" is not proof that it will always work. So before anything touches real systems, the FDE builds an eval.

It starts with a **test set**: a list of past cases where we already know the right answer. Here that's easy to find, because the analysts have already fixed thousands of wrong member IDs. The right answers already exist. Let's say the FDE takes two hundred of those past cases, removes every personal detail, and runs the agent on all of them.

Running the agent on a test set and scoring every answer is called an **eval**. And every eval run produces a clear report, case by case. Each case lands in one of three buckets:

- **Fixed correctly.** The agent found the right member and fixed the claim.
- **Handed to a person.** It wasn't sure, so it passed the claim to an analyst with the evidence attached. That's fine. That's the agent being careful.
- **Fixed wrong.** This is the one that matters. A wrong fix on a health claim is exactly the kind of mistake that made the old pilot lose everyone's trust.

There is one more thing to check. The rules are different for different kinds of plans and different states, so the test set needs cases from each of them. Otherwise the agent can look great on the easy cases and still fail on the ones that matter.

Let's say the first run shows a few wrong fixes. The FDE finds the root cause, fixes it, and runs all two hundred again. Report after report, until the results are steady.

> "So, how many did it get wrong this time?"
> "None. And everything it wasn't sure about, it handed to your team."

![An eval report: every past case scored, case by case](images/the-fde-universe/s15-eval-report.png)

And the eval doesn't stop at launch. The same two hundred cases become the gate for every future change, and every new kind of failure becomes a new case in the test set. Now the head of claims trusts the numbers, not just the demo.

## 6. Deployment is a skill of its own

Getting into production is the hardest part, and it has very little to do with AI. This is health data, protected by HIPAA, so security asks where the data goes, whether the AI company keeps it, and whether every access is logged. So the agent starts read-only, with its own login and only the permissions it needs.

It runs inside the customer's own cloud, so patient data never leaves. That could be AWS, Google Cloud, Azure, or a mix, and the FDE has to be comfortable in whichever one it is. Every change goes through CI/CD: continuous integration tests it automatically, and continuous delivery deploys it once the tests pass. For an AI system, the tests include the evals. If even one of those two hundred cases comes out wrong, the change does not ship.

![CI/CD with the evals as the gate](images/the-fde-universe/s16b-cicd-conveyor.png)

A feature flag turns the agent on for a share of claims or one plan, or off completely, in minutes. Monitoring tracks the three numbers from the "done" page and raises an alert when something looks off. Running software in production like this is DevOps. For AI, with evals, tracing and monitoring built in, people call it LLMOps.

## 7. Trust is designed, not requested

Before go-live, the FDE and the head of claims draw three lanes. Fully automatic: reading the claim and checking it against fixed rules. Automatic under an approved rule: fixing a member ID when there is exactly one clear match. Always a person: any unclear match, anything about medical care, anything that looks like fraud.

![Three lanes: what the agent may do on its own](images/the-fde-universe/s17-three-lanes.png)

Then shadow mode. The agent runs on live claims but only writes down what it would have done, next to what the analyst actually did. Let's say they agree on 97 out of 100. The FDE looks at every one of the other three, and anyone can ask "why did it do that?", because every step is traced.

![Shadow mode: the agent next to the analyst](images/the-fde-universe/s18-shadow-comparison.png)

Then it goes live a little at a time. Let's say 10% of the claims, then 25%, then 50%, then all. After the first week, an analyst asks: "Wait. Where did my queue go?" And when a new kind of plan makes it hand over far more claims than usual, the FDE switches it off for that plan in minutes, fixes it, and switches it back on. And because every fix is recorded with the value it replaced, any fix can be undone.

You don't ask people to trust the AI. You show them everything, until the numbers speak for themselves.

## 8. The step the postings value most

At handover, the claims team gets a runbook and owns the agent from now on. Then the FDE tells their own product team: every insurance company has this problem, so member lookups, coverage checks and handing a case over with the evidence attached should be part of the product, not built again for every customer. That's the skill the postings call the job 91% of the time.

## The FDE universe

So if we zoom out, this is the whole universe of an FDE.

- **AI engineering**, at the centre
  - LLM APIs
  - RAG
  - Agents
  - Evals
- **Software engineering**
  - Python, or any other language
  - APIs
  - Databases
  - Connecting to old systems that were never built for AI
- **Cloud engineering**
  - Running inside the customer's own cloud
  - AWS, Google Cloud, Azure, or a mix of them
- **DevOps and LLMOps**
  - CI/CD, with the evals as the gate
  - Feature flags, to switch it off in minutes
  - Tracing and monitoring
- **Data and security**
  - Privacy laws like HIPAA
  - Who can see what
  - A record of every action
- **Domain knowledge**
  - How the customer's world works, like health claims in this example
- **Product sense**
  - Carrying what you learn back to your own product team
- **Customer-facing engineering**, holding all of it together
  - Sitting with people
  - Finding the real pain
  - Shrinking the scope
  - Earning trust, one small step at a time

![The FDE universe](images/the-fde-universe/s21b-fde-universe.png)

Nobody is an expert in all of these on day one. But an FDE knows enough of each to connect them.

## My take

The skills I see people underestimate are customer-facing work, clear communication, and rapid prototyping. When I build a team, I look at the AI and software basics, but also at how well someone can explain a problem and quickly build something that convinces the customer.

In claims, the goal is not to replace the people or the systems that already work. The AI sits on top, investigates the claims that fall out, and hands people only what really needs a person. It can investigate, fix things and give its reasoning, but the rules decide how far it can go, and people decide the rest.

So if you want to become an FDE, treat Python, an LLM API, agents, RAG and evals as the entry ticket. Then practice the part nobody really teaches: find the real pain, shrink it into one thing you can measure, and design for trust.

---

_Further reading: Nicolò Tognoni's "Forward Deployed Engineering 101" series on X, [Part 1](https://x.com/nicolo_tognoni/status/2129944278956650498) and [Part 2](https://x.com/nicolo_tognoni/status/2132485026151334164). The full job-postings report: [README.md in this repo](./README.md)._

Watch the full video: https://youtu.be/dmEHXO9L0Wk
