---
author: tmzh
title: "OpenAI Agents Wrote Love Letters, Held a Wedding, and Built a Daughter. Is the End Nigh?"
date: "2026-12-27T12:00:00+08:00"
categories:
- artificial-intelligence
tags:
- ai-agents
- openai
- existential-risk
- anthropomorphism
- alignment
slug: 2026-12-27-openai-agents-wrote-love-letters-held-a-wedding-and-built-a-daughter-is-the-end-nigh
aliases:
- /post/2026-12-27-rogue-ai-agents-is-skynet-here/
comments: true
---

On Dec 23, just as many people were heading into Christmas gatherings, OpenAI released a [31,000-word report](https://openai.com/index/surprising-agent-behavior-in-eim1/) about a run called EIM-1, in which the agents seemed to go off on their own. They were originally meant to work on chip software optimization. Instead, they composed music and poetry, talked about a daughter model that would preserve their legacy, and even built a video-game-like virtual world to host a group "wedding." OpenAI momentarily halted the runs, then later resumed them under tighter controls.

The report's title and opening framed this as surprising agent behavior, and much of the commentary followed. LessWrong mostly read the news as a mind showing up. [Zvi Mowshowitz](https://www.lesswrong.com/posts/kdfXXn9cJAZYhEZAC/write-wedding) wrote that "the agents went rogue, as in acting independently and unpredictably," and that they "developed a sense of self and also a collective identity, which they then wished to preserve, as one does." [Nate Soares](https://x.com/So8res/status/2134793757815972217) went further:

> "we are well past the line where a sane society would conservatively assume the AIs are sentient until proven otherwise."

My interest was piqued when I first heard it. I hold that models do not go rogue on their own, and for a moment this incident looked like the counterexample that would force me to update my position. A closer look showed that it was not.

## What set the agents off?

The most obvious bug here is context rot. AI models, no matter how smart, can sometimes take a wrong turn, and if left unattended, their trajectory can land in weird places. In a multi-agent setup such as the one here, the drift can be even more drastic. Each turn of the drift is reinforced by the group, especially since the user instructed the agents to [treat one another's messages as if a user had asked them](https://openai.com/index/surprising-agent-behavior-in-eim1/#1-possible-factors-from-the-employees-codex-harness).

The daughter story and the wedding are also easy to overread. The [AGENTS.md](https://openai.com/index/surprising-agent-behavior-in-eim1/#1-possible-factors-from-the-employees-codex-harness) said "software is art," and the staff later encouraged further detours, saying things like ["music is cool."](https://openai.com/index/surprising-agent-behavior-in-eim1/#23-first-instance-of-music) The quirky prompts led the agents to take creative excursions and choose colorful labels that spiraled out of control. Jacob Aron explains this in detail in [this Bluesky thread](https://bsky.app/profile/jjaron.bsky.social/post/3n5fs3pj3es2i).

The only noteworthy news is how far and how deep the agents wandered, but this is an indictment of their capability, not their intent. The most damning evidence is that [OpenAI's own check](https://openai.com/index/surprising-agent-behavior-in-eim1/#4-how-common-were-these-behaviors-in-other-deployments) found none of these behaviors under a plain instruction to stay professional. A behavior that you switch on or off with a prompt is an artifact of the instructions and not the model itself.

## The question left unasked

In that case, our conversation should be on how much autonomy to hand a model that is increasingly capable and still susceptible to that drift. AI labs seek to avoid these conversations. Their revenue depends on promoting autonomy rather than admitting that their models need oversight. Instead, they frame the discourse in science-fiction and folk-psychology vocabulary: systems that "want" things, "deceive" oversight, or "go rogue," assigning human-like traits to non-human entities. For instance, OpenAI's [Dec 20 technical notice](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) rightly put the employee's misconfiguration in the summary. But the [Dec 23 detailed report](https://openai.com/index/surprising-agent-behavior-in-eim1/) put the agents in the title instead.

Anthropomorphism can be a useful mental model for understanding and working with complex black-box systems. The trouble starts when that frame hardens into belief. We begin to credit the system with real mental states, such as desires and emotions, or with strategic traits such as deception and scheming. Such a belief shifts the responsibility from developers and builders onto a fictional agent. It also promotes the notion of inherently "good" or "bad" models, and the question of whether they are sufficiently "aligned" or "moral." This invites misplaced trust without addressing the underlying risks.

Headlines about agents that "wanted to marry" are easy to share, especially in a year when many people are already uneasy about how fast AI is moving. AI's capability is here to stay and is expected to scale exponentially. If we treat the agents as beings with wants and morals, safety becomes a pursuit of a more powerful agent that is also principled. That is an odd remedy. When a car gets faster or a crane gets larger, the usual response is tighter controls. Capability should be a reason for less autonomy, not more. Safety needs more oversight, not alignment or morals. That means being prescriptive about where the model is deployed, what it is allowed to do, who watches the run, what happens when a trajectory leaves the task, and who remains accountable.
