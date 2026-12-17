---
title: "A major open problem, solved by AI"
date: 2026-10-15
topic: research
writing_credit: "Written by Magnús M. Halldórsson."
description: >-
  Proved by AI, written by humans for humans: a new result on the distributed
  Lovász Local Lemma.
---

I’m happy to announce a new result on a key question in distributed computing: the round complexity of the Lovász local lemma under polynomial criteria. We give a randomized LOCAL algorithm that runs in poly(log log n) rounds. This closes the exponential gap between the previous Õ(log n) upper bound and the Ω(log log n) lower bound. The paper, [https://arxiv.org/abs/2610.17133](https://arxiv.org/abs/2610.17133), is joint work with Maxime Flin, Mohsen Ghaffari, Yannic Maus, and Alexandre Nolin.

This is the first time I have taken part in publishing results obtained by AI. The proof was found by GPT-6 Astra, GPT-6.1 Sol and Opus 5.5 with essentially no human advice. We rewrote the manuscript ourselves, for human readers. Two of us independently asked the newest models the same question, almost on the same day. We were originally aiming much lower (only subexponential criteria) but ended up with the full result. Incidentally, the first run took about 25 hours (GPT-6.1 Sol), a second independent run (GPT Astra) took about 2 hours, and a third (Astra) took about 20 minutes.

These are heady times. Major conjectures and open problems are being resolved by the day. The field of theoretical computer science is being rewritten. There are plenty of unresolved issues: the impact on reviewing, the meaning of scientific credit, the purpose of selective conferences and journals. There are reasons to be concerned, particularly on behalf of our junior colleagues, but I am optimistic that we will see valuable AI-human coproductions in the coming years, with the AI handling more of the problem solving and the human more of the problem selection and theory building.
