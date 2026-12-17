---
layout: post
title: "Compiling fault-tolerant quantum circuits with AI agents: six weeks in Google's VQCC competition"
date: 2026-12-17
description: "What we are trying in the Google Quantum AI Verifiable Quantum Circuit Compilation challenge on Kaggle: the three circuits, the agent setup, what moved the score, the big bets that failed, and where we stand."
---

Since early November I have been taking part in Google Quantum AI's [Verifiable Quantum Circuit Compilation](https://www.kaggle.com/competitions/google-verifiable-quantum-circuit-compilation) competition on Kaggle ([announcement](https://opensource.googleblog.com/2026/10/announcing-verifiable-quantum-circuit-compilation-competition-on-kaggle.html), [paper](https://arxiv.org/abs/2610.23832)). The task is to build cheaper fault-tolerant quantum circuits for three fixed problems. Every circuit is checked by an official verifier: it either computes the right answer on every input, or it scores nothing. About 5,000 teams have entered, and it runs until January 20.

As in the [kernel challenge](/2026/11/05/moe-decoder-layer-2x-faster-than-sglang.html), I am not doing this as a quantum-compilation expert. I am running it as an experiment in how far one person gets by steering AI agents, and this post is a mid-competition report: the setup, what moved the score, what didn't, and where we stand.

**Where we are (Dec 17):** public score **33.677**, **#162 of 5,012** teams. The leader, Entangled Team, is at 36.40; 44 teams are above 34. Our score has gone from 24.9 to 33.68 in six weeks: much of that is public progress we verified and combined, plus our own improvements on top.

## The three circuits

The score is the geometric mean, over three tasks, of a reference cost divided by your cost, so 1 % cheaper on one task is worth about +0.11 points. The cost is always some product of qubits, Toffoli gates and an error term, so a single qubit can matter more than hundreds of gates.

- **invsqrt:** apply a phase proportional to 1/√x for every x from 1 to 3,133,452, and give every input back exactly. Cost = qubits × Toffoli-equivalents (rotations included). Ours: 36 qubits × 1,668.8 = 60,076.
- **DQI:** the decoder inside Decoded Quantum Interferometry: a Reed–Solomon-style decoder over GF(2¹²) with 840 input qubits, about 316,000 Toffolis per shot and a penalty for every shot that fails. Cost = R × Q² × T, so each qubit costs about as much as 700 Toffolis.
- **Chemistry:** a block encoding of the FeMoCo Hamiltonian from a factorized table of 7-bit integer "words", loaded by small loader circuits. Cost = λ × T × Q. The table must stay under an error limit, and λ is already within 0.17 % of a lower bound we proved.

## The setup

![Public score over the competition](/assets/img/vqcc/score_history.png)

- **One long Claude session coordinates** (Claude Opus 5.5 in Cowork, running in the cloud). It keeps the protocol, decides what to test, assembles and submits packages, and writes everything down.
- **Sub-agents do the deep work.** Mostly Fable and Opus agents, one per track: decode a new public circuit, port an idea onto our member, run an invention round, or run an exact kill test. Many ran in parallel.
- **A job bridge to my PC** (WSL + Docker) runs the official verifiers, the exact all-input simulators and the long searches. The verifier is the only judge: every number in this post was checked with it, and every invsqrt change was simulated on all 3.1 million inputs.
- **A daily loop** picks up new public notebooks, re-verifies them, and ports anything that is really new onto our circuits, with credit to the authors.
- **Another agent of mine** (Antigravity) writes ideas into a folder. The loop reads it every day and gives every claim an exact test. Most of them failed.
- **A knowledge graph** holds everything we learned, about 1,800 nodes. Every experiment links to what it tested and what killed it, with numbers. Before any new idea is tried, an agent checks it against the graph.
- **Pre-registered stop rules.** Every big bet gets its kill line before it starts, and the bet stops when it is crossed.

## What moved the number

**Best public parts, checked (Nov 6–21: 24.9 → 32.9).** The first weeks were assembling the cheapest verified public circuit for each task and re-checking them, while the public frontier itself moved fast.

**invsqrt (Nov 24 onwards).** Our circuit carries a small edit of our own, and otherwise follows the public line. Each new public idea was decoded exactly and spliced onto our circuit when it did not overlap ours:
- Vladislav Lavrentev's mask reuse,
- Kaliden Aiarys's seven-control inverse shift,
- varianceofx's quadratic exponent filter.

**Chemistry, the biggest jump (Dec 2–8: 33.28 → 33.54).** Aaron Flouro published a much better chemistry table, and we built our own chemistry work on top of it. Our chemistry cost is now below every public file. I'll describe how after the competition ends.

**DQI.** Our circuit is built on tonylica's public generator kit, with a small edit of our own. It has not changed since November 23: every newer public DQI file we tested was either more expensive or an approximation: cheaper on paper, but with more failed shots on average.

**The public draw.** The DQI verifier samples 102,400 random inputs, seeded by the file's bytes, and every failed shot costs about 0.05 points. Two files with identical circuits scored 33.536 and 33.670. The private leaderboard redraws, so our expected private score is about 33.64, not 33.68.

## What didn't work

From December 14 the loop switched to big bets. Each had a pre-registered stop line, and all of them have hit it so far:

- **invsqrt on 35 qubits** (worth +0.3 points). An exact count over all inputs shows all 36 wires in use in 425 places, spread across every stage. The cheapest way to free one costs more Toffolis than the qubit saves.
- **DQI with one qubit fewer.** 4,025 of the 4,725 widest points are the same 11-Toffoli zero test in the root search. Borrowing or re-making a wire there costs about 2,000 Toffolis per shot, against a break-even of 700.
- **A cheaper chemistry table shape.** The shapes that would be 10–20 % cheaper fail the error limit before any rounding. Rounding at the existing shape is the other half: Flouro's table turned out to be an extremely deep optimum.
  - Our trainers, from scratch: staged freezing ended near 3,300 mHa² and a global ADMM trainer near 1,500, against a limit of 400.
  - Local search around his table (exact coordinate descent, pair search, a relax-and-round search) moved it by less than 0.1 %.
- **New DQI decoders and invsqrt redesigns.** Invention rounds priced about 30 mechanisms in all. The best ones were exact but cost more than they saved, for example a decoder living inside the input register.
- **An ideation campaign.** Eight agents produced about 50 new ideas. We tested the top six; none passed.

## The knowledge graph

[![The research knowledge graph: the dead ends](/assets/img/vqcc/knowledge_graph.png)](/assets/vqcc/knowledge-graph.html)

The [interactive graph](/assets/vqcc/knowledge-graph.html) shows the dead ends: 453 nodes of tested ideas and experiments that did not work, each with the numbers that killed it. Untested ideas are left out, and so are our wins and our methods until the competition ends; I'll publish the full graph after January 20. Click a node to see its numbers and what it connects to; double-click to focus on its neighbourhood.

## What I've learned so far

- **Exact verification changes how agents work.** When the verifier is the only judge, the most useful thing an agent does is a fast, exact kill test. Many of our best days were the ones that closed a direction cleanly.
- **Stop rules keep the agents honest.** Writing the kill line before a bet starts made it easy to stop, and every closure in the graph says what was held fixed, so it can be reopened if something changes.
- **The frontier is a deep local optimum.** Every route near the public circuits has been worked over by hundreds of teams. The leading teams made several large single-task jumps that no public circuit explains; my guess is that they rebuilt parts from scratch.
- **Read your score as a sample.** For DQI, one failed shot moves the score more than a week of small edits.

## What's next

Five weeks remain, and I'll write up our own improvements after January 20. The loop keeps absorbing public progress and runs one new-design round a day from a queue of ideas, and in the last days we will pick the final submissions so their private draws are independent. The gold line is moving up by about 0.1 a day, so small exact gains now matter too.

Credit for the public circuits we build on goes to their authors, among them:
- invsqrt: Syed Asad Ali, ThemBones / Danish Ali, Rithvik Redrouthu, maoxin123, Elias T.-H. Shieh, Aaron Flouro, Vladislav Lavrentev, Kaliden Aiarys and varianceofx;
- DQI: tonylica / Entangled Team;
- chemistry: Aaron Flouro and goodpjw2008, among others.
