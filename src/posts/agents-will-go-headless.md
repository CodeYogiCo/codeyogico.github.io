---
date: 2026-12-17
tag: agents
title: Agents will go headless
read: 5 min
deck: Chat is how we learned to trust them. It is not how we will run them.
---

I talk to agents all day. I type a request, I read the reply, I correct the parts that went wrong. Some days it works well. Some days I spend more time steering than I saved.

I think this phase ends. Agents will go headless.

Many already are. Coding agents run in CI. Support agents work behind tickets. Research agents run on a schedule. The background checks I run for deliveries wake up, look, and usually say nothing.

The shift is about the default. Today the main way people meet an agent is still a chat window, and the human starts each run. Headless becomes the norm when events start the run, mandates replace repeated prompts, and chat is reserved for approvals and judgement.

By headless I mean something specific. The agent runs without a window open. An event wakes it. It does the work, writes down what it did, and asks me a question only when the next step needs my judgement.

## why chat came first

Chat made sense at the start. I did not know what these systems could do, so I watched them do it. Reading each reply taught me where to trust the output and where to check twice.

Servers went through the same phase. Early machines had a monitor and a keyboard attached, and someone sat in front of them. Once the work became routine, the monitor went away and the logs took its place. Browsers did it too. The headless browser kept the engine and dropped the window, because tests and scrapers needed the engine and nothing else.

Agents are heading there for a practical reason. Chat makes me the scheduler. Nothing moves until I send the next message. A system that can work for an hour still waits for me to press enter. That wastes the one thing the agent was supposed to give back, which is my attention.

## what replaces the prompt

A headless agent gets a mandate instead of a prompt.

A mandate says what the agent may touch, what it may spend, and when it must stop and ask. I write it once. The agent follows it every time it wakes. Compare that with a prompt, which I rewrite from memory each morning and which drifts a little every time I rewrite it.

The triggers are ordinary events. A pull request opens and the agent reviews it against the rules the team agreed on. A bill arrives and the agent checks it against last month before it pays. A delivery slips past its date and the agent writes to the seller with the order number attached. None of these need a conversation. They need context, permission and a record.

I already run small versions of this. A scheduled check looks at two deliveries each morning and messages me only when one is out for delivery or looks delayed. Most mornings it says nothing. That silence is the feature. The day it speaks, I read it.

## the problems that move

Removing the window does not remove the risk. It moves the risk to places I have to design for.

Identity comes first. If an agent acted while I was asleep, I need to know which agent it was and whose authority it used. I wrote about this in [[every-agent-needs-an-id]] and I think headless work makes it a requirement rather than a preference.

Records come next. I want a receipt for each action. What changed. What it cost. How I undo it. A chat transcript is a poor receipt because the decision hides inside paragraphs of reasoning. A receipt is short and it is written for the person who has to clean up.

Retries are the third problem, and the least glamorous. Events fire twice. Networks drop answers. An agent that pays a bill, loses the confirmation and pays again has done real damage with good intentions. Headless systems need idempotency the way payment systems do, for the same reason.

Then there is the stopping rule. Ask too often and the agent becomes a chat window with extra steps. Ask too rarely and it becomes a liability I discover a week later. Where that line sits depends on the task. Moving money needs a lower threshold than drafting a reply. Getting the threshold right is most of the design work.

## where I still want the conversation

Some work improves when I argue with it. Writing is the clearest case for me. In [[always-be-building]] I said building is how I find out what I think, and the same holds for drafting. I want the back and forth there because my opinion forms during it.

So chat does not vanish. It shrinks to the places where judgement is the product. Approvals. Diffs I need to read. A draft I need to push against. Everything else can run in the background, provided the mandate is clear and the receipts are honest.

We learned to trust agents by talking to them. I expect we will run them the way we run every other piece of infrastructure. Give them a trigger, a mandate and a log. Then get out of the way and read the exceptions.

Agents are already headless at the edges. They will become headless at the centre.
