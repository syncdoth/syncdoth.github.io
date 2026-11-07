---
title: Research
description: Questions I explore across perception-intelligence interface & scalability.
---

My work sits across natural language processing, multimodal AI, and trustworthy machine learning. The overarching themes that connects them are "perception-intelligence interface" and "scalability".


## Perception-Intelligence Interface

I use the term perception a bit sparingly. I'm using perception to mean external information, like factual knowledge or sensory input. Conceptually, language models are great reasoners, but they lack the ability to perceive directly. Injecting knowledge / information or sensory inputs are in essence, the same thing -- injecting perceptive information external to the reasoner.
I'm most interested in the interface between them. If the interface is inadequate, the reasoner will either ignore perception or overtrust perception. How do we design an interface that
has enough information bandwidth so that it can support rich information flow, but have enough bottleneck to reduce noise of imperfect perception?

## Scalability

At the same time, I'm interested in contributing toward scalability. This means multiple things:
- The obvious: increasing model / data / test-time compute. But to achieve this, we need:
- more efficient training.
- more directions to scale test-time compute.
- tighter experiment iteration loops.
