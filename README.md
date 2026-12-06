# A small team of AI agents on Grok

I'm a Senior Product Designer with 11+ years in design, mostly on B2B products. I run a team of 12 specialized AI agents on Grok for my own work. The diagram below shows the ones behind my design career work.

## The problem

A lot of that work is research, drafting and coordination. It benefits from more than one kind of help, and from a clear owner. If one general-purpose chat does everything, roles blur and mistakes are hard to catch. If I have to approve every step, the agents save almost no time.

## How the work is split

Each agent has one role. They hand work to each other, and I stay out of the path between them. Results land in files, and I get a short notice when something is ready to review.

```mermaid
flowchart TB
  subgraph Team["Agents: one role each, shared state in files"]
    S[Job sourcing] -->|"screened items + CV drafts"| R[Recruiter review]
    L[LinkedIn presence] -->|"post and message drafts"| R
    X[Research and AI radar] -->|"notes"| C
    R -->|"verdict: pass, adjust or block"| C[Coordinator]
    C -->|"briefs"| S
    C -->|"briefs"| L
    C -->|"needs my time"| E[Executive assistant]
    C -->|"tasks on my Mac"| M[Mac automation]
  end
  C -->|"one-line notice, result in a file"| G{{"My approval"}}
  G -->|"approved"| W["Send, post, apply, publish"]
  G -->|"changes requested"| C
```

## The design decision: where approval sits

The hardest design decision was where I approve.

If every step asks me first, the agents save almost no time. If they only ask at the end, a mistake travels through every agent before I see it.

So I put the approval right before anything goes out to another person. The work between agents runs without me. Nothing is sent in my name, or to someone else, without that approval: either per item, or inside a narrow standing rule I wrote down for one agent.

## A worked example: one job posting

This is a real run from one day, anonymized.

1. **Sourced.** Scripts collect postings from job boards and company career pages, filter and de-duplicate them. The sourcing agent only screens what is left. It does not do the repetitive part.
2. **Screened against written rules.** Seniority, remote or not, who can apply from where, contract type, salary floor. Each posting gets a verdict and a one-line reason. That day, 2 new postings passed and 14 were rejected, for reasons like "US only", "on-site or hybrid", "wrong seniority" and "below the salary floor". One more was a duplicate of an item already in the queue.
3. **CV tailored, facts unchanged.** For a posting that passed, the agent adapts the summary, the order of bullets and the emphasis. Companies, titles, dates and metrics stay identical to the master version. An automated lint checks this: the summary matches its source, 14 of 14 bullets match, no forbidden terms, two pages.
4. **Reviewed by the recruiter-review agent.** It reads the CV the way a hiring manager would and returns pass, adjust or block. It returned "adjust" on this one. The sourcing agent applied the changes and the CV went back for a second look.
5. **Stops at my approval.** Nothing was sent. The run ended with a short list of what needs a decision from me, with the files linked.

## How it runs

- Built on Grok Bot: each agent is a Grok Bot agent with its own instructions, skills and connectors, and the team coordinates with messages between agents.
- Files are the shared state. Each agent writes its result to a file, so any other agent, or I, can open exactly what was produced.
- Routines run at most once an hour, and a routine with nothing open stays silent.
- Anything repetitive and deterministic (collect, de-duplicate, count, check a link, lint a CV) is a script. The agent only interprets the result.
- Anything that needs me in person goes to the executive assistant, who puts it on my calendar with a day and time.

## Rules every agent follows

- One job per agent.
- Minimal access: only the connectors and folders the job needs.
- Proof of done: every delivery says what was done, where it is, what is pending and what needs me.
- Nothing is sent, posted, applied for or published in my name without my approval, except inside a narrow standing rule I wrote down for one agent.
- No invented facts. If a source can't be opened and checked, the answer is "I don't know".

## What it changed

I get the speed of agents working together, and I still own anything that leaves the team. The habit is the same one I use in product design: know who owns each rule, and what breaks downstream when it changes.















































