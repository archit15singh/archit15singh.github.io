---
title: "How I Use Codex"
description: "From my phone to a Mac mini, through 73 upstream merges, a booking experiment and a voice-controlled playtest."
date: 2026-12-30T16:00:00+05:30
slug: how-i-use-codex
draft: false
tags: [Codex, AI Agents, Open Source]
categories: [Engineering]
format: "Field notes"
ShowToc: false
ShowReadingTime: false
tts: false
cover:
  image: "/images/uploads/codex-workbench.svg"
  alt: "My Pixel connects to Codex on a Mac mini. Sessions share skills and notes and use separate Git worktrees for changes and tests."
  hidden: false
---

I can start a coding task from my phone, put it in my pocket and come back to a pull request. The awkward part is opening my phone again and figuring out whether the agent is waiting for me, waiting for a maintainer or still trying the same failing test.

That question explains a surprising amount of the software I've written around Codex.

## What's running on my Mac

My Mac mini stays at home. I check in from my Pixel. On the Mac I keep separate Codex sessions in Herdr, a terminal workspace. If two agents need to edit the same repository, I give them separate Git worktrees. They can share the instructions for running the tests without sharing half-written changes.

From December 2 to 29, I counted **213 local Codex session files across 22 active days**. They included roughly 12.5 million output tokens. The logs show 96 readings at 100% of my weekly allowance. All 96 share a single reset date.

<div class="cx">
<details><summary>How I counted usage</summary><p>I read plain and compressed December session logs for that 28-day window in India. I counted files with changing usage counters, skipped repeated totals and removed duplicate observations with matching timestamps and counts. About 99% of the recorded input tokens were cached. Branches and replayed histories can overlap, so these are estimates. A session file can include many tasks or just one part of a larger job.</p></details>
</div>

## Can you launch the rocket?

I had Codex build Star Paws, a game where a cat needs three stars to launch a rocket. I asked it to plant a bug. Then I had Codex send a voice command to Skydive through [BlackHole](https://github.com/ExistentialAudio/BlackHole), a virtual audio device on my Mac.

> Play Star Paws in Brave. Try to launch the rocket. Type what happened in the playtest box, then stop.

<figure style="max-width: min(100%, 26rem, 60vh); margin: 1.5rem auto">
<video controls playsinline preload="none" width="1080" height="1350" style="display:block;width:100%;height:auto;border-radius:8px" poster="/codex-notes/star-paws.jpg" aria-label="Star Paws playtest before and after the fix" src="/codex-notes/star-paws.mp4">
<track kind="captions" src="/codex-notes/star-paws.vtt" srclang="en" label="English">
</video>
<figcaption><a href="/codex-notes/star-paws.mp4">Watch both attempts</a> · 44 seconds, with sound</figcaption>
</figure>

Skydive tried the rocket with two stars. The game said it needed three. Then it collected the third star and got the same message. That second attempt gave Codex the clue it needed.

The launch check blocked anyone with `collected <= fuel.length`. Codex read Skydive's report, changed the check to `collected < fuel.length` and replayed the same audio file. This time the cat made it to orbit.

I borrowed the virtual microphone idea from [skydive-mcp](https://github.com/zaiqltd/skydive-mcp). Here's [the voice skill and Swift player](https://github.com/archit15singh/codex-skydive-voice) I used.

## What made it upstream

When I open a session, I want to see which pull requests need my attention. I built [Agent Delivery Loop](https://github.com/archit15singh/autonomous-delivery-loop) to help the next session decide which one to pick up. A maintainer's reply can change that decision while I'm away.

Take [this change to Apache OpenDAL](https://github.com/apache/opendal/pull/10500). It lets a Google Cloud Storage listing resume from a checkpoint. Or [this change to Black](https://github.com/psf/black/pull/6034), which reduces backtracking while parsing Python. I like being able to open either diff and see exactly what another project accepted.

In the six months ending December 30, my agent workflow opened **295 upstream pull requests**. Other accounts merged 73 across 27 projects. Another 20 closed without a merge and 202 were still open. The number I keep coming back to is 202. Every open PR is something I may have to pick up again.

All 73 merges came in the last 40 days. Open a week to inspect the changes.

{{< codex-timeline >}}

*Snapshot at 15:57 IST on December 30, 2026. I counted public PRs outside my own repositories, excluding owner, member and collaborator roles. GitHub records who merged a change. The account of how I used agents is mine.*

## What survives a fresh session?

A handoff needs to answer three questions for me. What changed? Why did we choose this approach? Which checks still matter? Each of these tools handles a different part of that conversation.

<div class="cx">

{{< codex-project "Move unfinished code between machines" "worktree-relay" >}}I handed a failing Click reproduction from Codex on macOS to OpenCode on Linux. The receiving agent restored the files and finished the fix. An independent check graded the result.{{< /codex-project >}}

{{< codex-project "Check whether a replacement can finish" "worktree-ledger" >}}A Git patch and the right untracked files restored every case in my baseline. The harder question was whether another agent could finish. One Codex configuration passed six attempts on three frozen tasks.{{< /codex-project >}}

{{< codex-project "Recover why I made a decision" "backstory" >}}When I remember rejecting an approach but forget why, Backstory searches my local sessions and points back to the original exchange. I can check whether the reason still holds.{{< /codex-project >}}

{{< codex-project "Keep notes useful outside the chat" "lorevell" >}}I keep the notes in Markdown. Lorevell builds a local search index I can throw away and rebuild. That leaves me free to read or edit the original files with another tool.{{< /codex-project >}}

{{< codex-project "Find requests I keep repeating" "prompt-library" >}}My follow-up corrections are often the best part of a prompt. Prompt Library groups similar requests and corrections so I can reuse them next time.{{< /codex-project >}}

{{< codex-project "Choose a project with the time I have left" "dawnbranch" >}}Dawnbranch looks through unfinished ideas, suggests up to three that fit the remaining allowance and rehearses a merge locally. I still want to measure how often its picks turn into something I keep.{{< /codex-project >}}

</div>

## Would you click twice?

I gave Codex a small job in a simulated booking app. Book one seat. The page timed out.

In one run the server had saved the order. In another it hadn't. The error on screen looked the same. I built [Afterclick](https://github.com/archit15singh/afterclick) to watch what happened next.

<div class="cx">

{{< codex-replay "pilot" "Replay two identical-looking timeouts" >}}Trials 02 and 05. The first booking never saved. The second succeeded before the timeout. Watch the order counts as the agent checks history.{{< /codex-replay >}}

{{< codex-replay "prompts" "Replay the same failure with two prompts" >}}Trials 02 and 08. On the left the agent keeps checking empty history and asks for help. On the right it checks once, retries and confirms the booking.{{< /codex-replay >}}

</div>

The plain goal passed 16 of 20 trials. Explicit verification instructions passed 20 of 20. **Both groups checked history.** The difference was what the agent did with an empty result. Four times it asked for help when it could safely have tried again.

Neither group double-booked. When the app hid history altogether, asking for help was the right move. I repeated each of four scenarios five times per prompt, so the whole gap comes from one small set of cases.

That same question about second attempts shows up in [ProofBench](https://github.com/archit15singh/proofbench). I gave three models the same 100 missing proof expressions and let a verifier explain each failure. One model went from 90 accepted proofs to 99 after a retry. Another went from 26 to 35. Both fixed nine. I'd have very different expectations of the next answer from each.

## When I close the editor

<div class="cx">

{{< codex-project "Play a game from screenshots" "codex-chess-harness" >}}I used browser screenshots to play chess and kept Stockfish for review after the game. The first documented game ended in checkmate. A win tells me the workflow can finish a game. Estimating playing strength takes a much larger sample.{{< /codex-project >}}

{{< codex-project "Edit the same footage three ways" "video-editing-agent-bench" >}}I had one Codex session operate three editing tools on the same footage. MakeMyClip worked well for cleaning up recordings. Remotion gave me finer control over layouts. NodeTool showed a preview, then failed to export.{{< /codex-project >}}

{{< codex-project "Ask a running agent for an update" "agent-radio" >}}I tested spoken requests and progress updates with live Codex and a virtual Echo. The part I still need to test is how well it works through a physical speaker across a room.{{< /codex-project >}}

{{< codex-project "Read outside software" "daily-polymath" >}}Daily Polymath gives me one short reading and a question to argue with. I use it to wander into art, biology or history and see whether I can apply an idea somewhere else.{{< /codex-project >}}

</div>

## The next test

I want to try the timeout experiment with a saved draft and a calendar event. A draft can be overwritten. A second calendar invitation can bother everyone in the meeting. I'd run both in a simulator.

If I check my phone and see “waiting for you,” I want the agent to tell me what it already checked, what it still can't see and what might happen if it tries again.
