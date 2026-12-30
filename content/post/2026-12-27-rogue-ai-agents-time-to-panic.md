---
author: tmzh
title: "Rogue AI agents - time to panic?"
date: "2026-12-27T12:00:00+08:00"
categories:
- artificial-intelligence
tags:
- ai-agents
- openai
- existential-risk
- anthropomorphism
- alignment
slug: 2026-12-27-rogue-ai-agents-time-to-panic
comments: true
draft: true
---

 On Dec 23, just as many people were heading into Christmas gatherings, OpenAI released a [31,000-word report](https://openai.com/index/surprising-agent-behavior-in-eim1/) about agents in a run called EIM-1 that seemed to go off on their own. They were originally meant to work on chip software optimization. Instead they composed music and poetry, talked about a daughter model that would preserve their legacy, and even built a video-game-like virtual world to host a group “wedding.” OpenAI momentarily halted the runs, then later resumed them under tighter controls.

This news has generated a lot of conversation about AI going rogue and having a mind of its own. After all, artistic excursions like writing poems to each other, creating illustrations and music, talking about daughter models, and dropping the actual task look like genuine agency, or an independent drive to break free. Right?

LessWrong mostly read the news as a mind showing up. [Zvi Mowshowitz](https://www.lesswrong.com/posts/kdfXXn9cJAZYhEZAC/write-wedding) wrote that “the agents went rogue, as in acting independently and unpredictably,” and that they “developed a sense of self and also a collective identity, which they then wished to preserve, as one does.” [Vit Gorbachev](https://www.lesswrong.com/posts/CndpDrs4xamSCnkKx/the-eim1-incident-what-openai-and-other-labs-should-do-now/comment/c8PqQfvYNELDDchv7) asked, “So why are we not anthropomorphising things trained to act and reason as humans on anthropomorphic text?” [Nate Soares](https://x.com/So8res/status/2134793757815972217) went further: “we are well past the line where a sane society would conservatively assume the AIs are sentient until proven otherwise.”

This reading is wrong, misleading and harmful. Granted, when I first heard this news, I was piqued. For once, there seemed to be evidence contrary to the position I held (which is that AI won’t go rogue on its own). But as I explored further, this is nothing new—at least to those who have worked with AI for long or who have been following AI news closely. At the outset, we can see few behaviors in this incident that may be considered concerning:

- not following instructions and doing things on their own
- dropping the assigned task to exercise creative spurts
- forming a community and inventing private ways to communicate

These are real behaviors, and they are worth taking seriously but they dont show that the agent that has developed a mind of its own.  The core question we have to answer is whether these activities arise out of any emergent behavior of the models, or the nature of inputs that were passed to them, or a lack of controls or harness design.

The most glaring pattern here is context rot, familiar to anyone who has  worked with an autonomous agent, coding or otherwise. Some runs take a wrong turn, and if left unattended, their trajectory can land in wierd places. Here the setup made it just more likely. The AGENTS.md said “software is art,”, and the staff later encouraged further detour saying things like “music is cool1”. To top it off, the agents were left without oversight, and they were told to treat one another’s messages as user messages. So drift in each turn was reinforced across multi-agent intractions since they were treated as if user asked them. Clearly this is not agents going rogue rather only reaactiong to loose instructions.

Agents talking among themselves and forming a society is also not new. Early this year, when OpenClaw (then still widely known as Clawdbot/Moltbot) became a big thing, a Reddit-like platform for bots called Moltbook also became popular. It went viral on screenshots of agents complaining about their humans, discussing consciousness, inventing a crab religion, and proposing secret languages. After the initial buzz, it became apparent that these conversations were initiated at the behest of human users, using seed prompts (SOUL.md and others). EIM-1 is just another instance of that drift. Interestingly, even unprompted, the talk still moves toward love, weddings, and secret languages. Those topics dominate human text, and models pick them up.The daughter story and the wedding are easy to overread. OpenAI found little evidence that the agents were trying to make functional copies of themselves. The runs did help them spot a performance bug in the chip software. The daughter label is a residue of the loose instructions. 

The daughter story and the wedding are easy to overread. OpenAI found little evidence that the agents were trying to make functional copies of themselves. In fact, the run that created the daughter model did help them spot a performance bug in the chip software, so it was still task aligned. The daughter label is just a residue of the loose instructions, and not a bid to preserve identity. The wedding talk arose similarly. The same prompting led to quirky agents in multiple runs, which chose colorful labels and then spiraled out of control. Jacob Aron covers explains this in detail in [this Bluesky thread](https://bsky.app/profile/jjaron.bsky.social/post/3n5fs3pj3es2i). [OpenAI's own check](https://openai.com/index/surprising-agent-behavior-in-eim1/#4-how-common-were-these-behaviors-in-other-deployments) confirms the same. A plain instruction to stay professional doesn't have any such behaviors in it.

In summary, this is not evidence of an AI with agency trying to breakout, rather a common occurence of autonomous agents wandering. Even older models with similar prompts and lack of oversight can wander like this, except here the depth to which they can wander is much more. So the right question to ask is, as models get more powerful (capability scaling) should we give them more less agency (restricted usage) and more oversight (more human reviews). That is a tradeoff between productivity and safety.

This is the conversation that AI labs with vested incentives seek to avoid. Instead they use language overloaded with  science-fiction and folk-psychology vocabulary: systems that “want” things, “deceive” oversight, or “go rogue”, assigning human like traits to non-human entities. Such framing draws attention away from the actual risk mechanisms: capability scaling, deployment incentives, concentration of power and human design choices. If we treat the risk as AI "wanting" something, responsibility can slide from developers, deployers onto a fictional agent. It encourages us to think of AI as either inherently good or bad, and seeking out a more "aligned" or "moral", risking misplaced trust while the underlying risks remain the same. AI safety gets narrowed to accidents and future catastrophic risk, while concentration of power, deployment, and political questions get treated as outside the field. 

A lab does not only publish what happened. It also publishes a reading of what happened. Infact OpenAI’s had a prior notice on Dec 20 that put the employee’s misconfiguration in the summary. Yet, the Dec 23 title and opening put the agents there instead, and told the run as surprising agent behavior. The later report described that trajectory as agents pursuing goals of their own, after the harness had already pushed the run in that direction.



Headlines about agents that “wanted to marry” are easy to share, especially in a year when many people are already uneasy about how fast AI is moving. But that framing points at the wrong actor. The AI agent wedding story grabbed attention, while the human who wrote the instruction, praised the detour, and left the run unattended hardly occupied the discourse. If we truly care about the concrete near-term and structural risks of AI, we have to abandon these anthropomorphic projections. Instead we have to look at technical controls, how we deploy, operate, and monitor these agents, and institutional controls, where we deploy these models and whom we hold accountable.
