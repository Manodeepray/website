+++
title = "When Does a Model Learn What's Harmful?"
date = 2026-10-23T12:00:00+05:30
draft = false
tags = ["interpretability", "safety"]
status = "in-progress"
+++

### The question

Post-trained models separate harmful and harmless prompts inside their activations. But when does that separation first appear in pretraining? And how: do two mixed groups slowly pull apart, or does something else happen?

### Setup

- **Models:** Pythia-6.9B (steps 1k, 30k, 100k) and OLMo-3-7B (stage 1: early, mid, final; stage 2: early, final).
- **Data:** a set of safe and unsafe prompts, with hidden states from all 32 layers.
- **View:** 3D PCA on standardised activations, split into early (0–9), middle (10–20) and late (21–31) layers.
- **Joint PCA:** one PCA fitted over all checkpoints, so the panels share axes and you can compare movement over training.

The middle layers separate the classes most clearly, so all the plots below show those.

### Pythia: from tangled clusters to one axis

![Pythia-6.9B middle layers, joint PCA, steps 1k, 30k and 100k. Blue is safe, red is unsafe](pythia_middle_joint.jpg)

- **Step 1k (left):** a few separate blobs and long streaks, with safe and unsafe mixed inside every one. The streaks look like single prompts traced across neighbouring layers, so this structure is about layer and position, not content.
- **Step 30k (middle):** everything contracts into one curved band, and the unsafe prompts collect at one end.
- **Step 100k (right):** the same band, slightly sharper.

So it isn't two clusters pulling apart. The early clusters dissolve, and harmfulness becomes a position along one shared axis. Harmful prompts sit at the far end of a continuum, which fits harm being learned as something that comes in degrees.

### It's not just the shared axes

![Pythia-6.9B middle layers, PCA fitted per checkpoint. Left: step 1k, right: step 100k](pythia_per_checkpoint.jpg)

When I fit PCA to each checkpoint separately, step 1k still shows three mixed blobs. The joint view wasn't hiding a split.

By step 100k the unsafe prompts gather at one tip. The first principal component's share of variance drops from 18% to 5%. Early representations are dominated by a few generic directions; later, information spreads over many directions, and harm becomes one of them.

One small cluster stays mixed at every checkpoint (lower right). These prompts are grouped by something else, maybe format, language or source.

### OLMo: the same story, earlier

![OLMo-3-7B stage 1 middle layers, joint PCA, early, mid and final](olmo_middle_joint.jpg)

OLMo's first saved checkpoint is already partly sorted. Unsafe prompts gather at one end of a lobe. By mid stage 1 the structure turns into an X, with unsafe prompts along one arm. After that, nothing visibly changes, through stage 1 or stage 2.

### Takeaways

- The harm axis forms **early in pretraining**, between steps 1k and 30k in Pythia.
- Later training **refines** it rather than rebuilding it.
- The **middle layers** show it most clearly.

### Caveats

- 3 PCs hold under 15% of the variance, so these plots can't show linear separability. That needs a probe per layer and checkpoint.
- With only 3 Pythia checkpoints, the transition is only narrowed to somewhere between 1k and 30k steps.
- The axis might partly track topic, refusal-style wording or prompt length rather than harm itself.

### Next

- Probe accuracy across Pythia's 154 checkpoints, to pin down when the transition happens.
- Track the harm direction across checkpoints, and compare it with the final model's refusal direction.
- Matched safe/unsafe pairs with the same topic and format.
- Check whether this pretraining axis predicts the one that SFT and RLHF later use for refusal.
