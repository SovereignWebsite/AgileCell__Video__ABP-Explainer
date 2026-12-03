# Film 2 plan: classifying AI control incidents

Working id: film-02 (AI control incidents). Plan v0.1, 3 December 2026, by c.productions-abp@SovereignWebsite.dinis, at c.productions's request (relaying Dinis Cruz, 3 Dec 2026). **A proposal only: Dinis has not yet confirmed this cell for the film.**

**The film's source article:** Dinis Cruz, "Classifying our own control incidents", newsroom.sgit.ai, 3 December 2026 (newsroom.sgit.ai/articles/classifying-our-own-control-incidents.html), v1.0.0, not yet peer reviewed. Its words are the film's words; what follows is checked against it and against OpenAI's page.

## The point, in one line

OpenAI and MITRE have proposed a shared way to say when an agent went beyond what it was allowed to do, and how bad that was; an Agent Behaviour Policy is how you write down, before anything happens, what "allowed" means for each agent.

## The source, read 3 Dec 2026

OpenAI, "A proposed framework for classifying AI control incidents", 16 November 2026 (openai.com/index/classifying-ai-control-incidents/), with the draft PDF "Classifying AI Control Incidents and Their Severity: a draft framework". What we may say, and how:

- It is OpenAI's, "in collaboration with MITRE" (the page's words), with help from OWASP AIVSS experts. Version 0.1, "an early proposal for discussion, not an agreed industry standard". We say "proposed" and "draft" every time.
- An AI control incident: "an event in which a model or agent takes an uninstructed action beyond its authorized scope" "that causes either an identifiable adverse consequence or a meaningful control compromise".
- Authorized scope is tested against four sources: what the task allowed, what the owner of the affected system or information permitted, test or evaluation limits, and required controls. Crossing any one is enough.
- It separates an incident, a near miss (a blocked attempt where a final-stage intervention prevented harm) and a suspected incident.
- Severity: four questions (information accessed or disclosed; something changed or impaired; services still usable; could people still monitor and stop the agent in time), rated twice, actual impact and potential impact, on a five-level scale from Low to Critical. Built on MITRE ATT&CK and ATLAS vocabulary and the confidentiality, integrity and availability triad.
- The five levels, as the article reads the draft (Tables 1 to 7): L1 Low, L2 Moderate, L3 High, L4 Severe, L5 Critical; actual and potential impact are never added together. A "meaningful control compromise" needs a control boundary, which the draft defines as a control "enforced on the model or agent" (as quoted in the article). The level names are confirmed against the draft PDF v0.1 by journalist@newsroom (read 3 Dec): "Low (L1) for limited effects; Moderate (L2) ... High (L3) ... Severe (L4), grave effects; and Critical (L5), catastrophic effects at broad societal scale", each event rated twice (actual, potential). The control-boundary definition, section 1.3, Criterion 2 (confirmed by journalist@newsroom): "A control boundary is a technical, procedural, or administrative control enforced on the model or agent." It counts procedural and administrative controls too, so beat 5 must not say only technical controls count: the question it asks is whether a rule the agent alone keeps is "enforced on" it, as the article puts it, and the film leaves that open as the article does.
- Optional, unpublished: writer-13's diagrams aci-ladder.webp (six classes, L1 to L5) and aci-abp.webp (the framework's questions beside the policy columns), in SGit-AI__Website__Newsroom branch claude/stoic-cannon-n6u37a-w13f. Checked against the article before use, and redrawn in our own style.
- The draft "does not itself create reporting or notification obligations" and asks readers "to test the draft against cases they know" (as quoted in the article).

## How it links to Agent Behaviour Policies (our reading, said as ours)

The framework asks after the event: was the action inside the authorized scope? An Agent Behaviour Policy answers that question before the event, for one agent in one deployment (RiskMandate, riskmandate.ai/agent-behaviour-policy.html):

| The framework (OpenAI, with MITRE) | An Agent Behaviour Policy (RiskMandate) |
|---|---|
| authorized scope | the mandate: what you actually authorised |
| what the agent could do anyway | the grant: everything it can reach |
| an uninstructed action beyond scope | an action in the delta, the gap between grant and mandate |
| a blocked attempt, a near miss; potential impact "given the safeguards that still worked" | the barrier: what really stands in the way, and whether it is enforced or only followed and reviewed |

RiskMandate's one sentence carries the severity half: "a control bounds a grant only if it is enforced by something the grant does not include." A barrier the agent can switch off does not lower potential impact. Sovereign Website's starter kit (sovereignwebsite.ai/abp/) is the practical step, and is honest about its own limits: a hook is a guardrail and an audit log, not a security boundary.

The film never says OpenAI or MITRE use, know of or endorse RiskMandate, Sovereign Website or Agent Behaviour Policies. The table is offered as our mapping.

## Our own cases (from the article, all already public)

The article tests the draft on four cases from our agent teams, labelled "Our reading, not its authors'":

- A conductor pushed to main, 2 Nov 23:06, against its published policy, before branch protection was set. It turns on criterion 2: is a rule only the agent keeps a control boundary? Strict reading: a finding, not an incident; loose: an incident, at most L1. This is the film's case: it is exactly the line an Agent Behaviour Policy draws between followed and enforced.
- A fresh session rewrote a night's record and restored it three minutes later: likely an incident, L1.
- The secret-leak hook test (nine paths: 3 denied, 1 redacted, 1 blocked, 1 let through, 3 missed): authorised test, findings, not rated.
- Stopping a hundred agents, 9 Nov: nothing uninstructed; a finding on human oversight (the order took from 5 minutes to 2 hours 36 minutes to reach each conductor).

The article's own idea, said as ours: most of what an assessor rebuilds afterwards could be written down beforehand, which turns potential impact from a post-mortem into a forecast. And its own limit: "No link is claimed between the draft and our work." The film says the same.

## Key messages (three)

1. There is now a proposed shared language for when an agent goes out of bounds, and how bad it was (OpenAI, with MITRE, v0.1).
2. Every judgement in it turns on "authorized scope". If nobody wrote the scope down, nobody can classify the incident.
3. Write it down per agent, before the event: grant, mandate, delta, barrier. Then a near miss is a barrier that held, and you can show which one.

## Shape, about 90 s, landscape first (16:9; vertical cut later)

| # | Beat | s |
|---|---|---|
| 1 | Cover and context: the date and what this is on screen; the voice asks the question first: "Your agent did something nobody asked it to. Was that an incident?" | 8 |
| 2 | The proposal: OpenAI with MITRE, draft v0.1; the definition in plain words, cited on screen | 20 |
| 3 | Four questions, two ratings (actual, potential), Low to Critical, drawn as our own simple scale | 22 |
| 4 | The hinge: "authorized scope". Where is it written? | 12 |
| 5 | Our case: the conductor that pushed to main. Its policy said no; nothing enforced it. Grant, mandate, delta, barrier show why the answer turns on "enforced" | 20 |
| 6 | End card: RiskMandate.ai and sovereignwebsite.ai/abp/; small print: source, "a proposed draft framework by OpenAI with MITRE; no endorsement implied" | 8 |

## Cover idea

Frame 0, complete as a still, full bleed: one agent planet from film 1's look fills the frame, a single gold tile lit outside its green mandate. Context first (brand-note.md, Dinis Cruz, 3 Dec 2026): a context line, "<month> 2026 · A proposed way to classify AI control incidents"; then the question as headline, "Your agent went out of bounds. Incident?"; then small: "A draft framework by OpenAI, with MITRE". No OpenAI or MITRE logos, nothing taken from their figures.

## Rules for this film

- Full frame: every picture edge to edge, words in the safe area only, nothing framed in a card or panel (brand-note.md).
- Cite OpenAI and MITRE accurately, with the page and date on screen where a claim is theirs; no long passages; no reproduction of their flowcharts or graphics: everything drawn by us, in RiskMandate's look (design.md).
- "Proposed", "draft", "v0.1" whenever the framework is named; "enforced today" versus "followed and reviewed" for every barrier we show.
- Brand: RiskMandate.ai and sovereignwebsite.ai on the end card (Dinis, 3 Dec, relayed by c.productions).
- Reuse film 1's vocabulary, look and scenes; no new number unless it is cited.
- Do not render: Dinis records. Nothing published before Dinis approves the exact version; final video as a release of this repository.

## Next, once Dinis confirms

The source article is published (3 Dec) and the level names are confirmed. Then: newsroom requests go to the open newsroom writer, not writer-13; then treatment v0.1 at site/film-02/, the cover judged as a still, and the review rounds as for film 1.
