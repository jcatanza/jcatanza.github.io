---
title: "Small Language Models and NFL Fourth-Down Decisions"
date: 2026-12-08
categories:
  - generative-ai
  - research
tags: [LLMs, small-language-models, prompt-augmentation, energy-efficiency]
excerpt: "Can added information in the prompt let a small language model decide as well as a large commercial one, for less money and energy? Ten small-model configurations and two large models decided 449 fourth-down plays from the 2026 NFL season."
---

On fourth down, a National Football League (NFL) coach chooses whether to try for a first down, attempt a field goal or punt. We asked whether a small language model can make that call as well as a large commercial one, given the right information in its prompt.

Ten small-model configurations and two large commercial models, GPT-5.6 Sol and Claude Opus 5.5, decided 449 plays from the 2026 season. The small models saw each play under five prompt conditions. The first gave the game state alone; the others added action-success probabilities, expected points, six heuristic rules, or the probabilities and rules together. The large models saw the first two conditions. We scored each decision by the win probability it gave up against the best action of nfl4th, a published fourth-down model.

One small model, Gemma 4 26B A4B, matched both large models when all three received the same success probabilities. A match meant giving up less than a quarter of a percentage point of win probability per play more than each large model. Across the small models, the added information improved decisions in 30 of 40 comparisons and made two worse.

Gemma 4 cost about 4% as much as Claude Opus 5.5 and 10% as much as GPT-5.6 Sol. It also used less energy by our estimates, but it answered more slowly.

The repository holds the plays, the prompts, every saved model reply and the programs behind every number. Every result rebuilds from the saved replies, with no new model calls.

The team consists of Joseph Catanzarite, Lu Zhu, Louis Pierre and Ian McCulloh (Johns Hopkins University Whiting School of Engineering) with Claude as research partner.

## Links

- [GitHub repository](https://github.com/jcatanza/energy-efficient-ai-nfl-fourth-down-decisions)
