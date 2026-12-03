+++
title = "SFT vs DPO: What Does Fine-Tuning Change in the Weights?"
date = 2026-03-11T12:00:00+05:30
draft = false
tags = ["fine-tuning", "interpretability"]
status = "partial"
+++

### The question

SFT and DPO can be trained on the same preference data. Do they change the model in different ways? Does it matter where the LoRA adapter goes? And can you see any of it in the weights?

### Setup

- **Model:** Qwen2.5-7B (base).
- **Data:** 30k examples from Anthropic HH-RLHF, LoRA, 3 epochs, learning rate 2e-5.
- **Six runs:** SFT and DPO × LoRA on attention only, MLP only, or both.
- **Control:** the same runs trained on the *rejected* responses instead of the chosen ones.
- **Weight analysis:** after merging each adapter, I compare every weight matrix with the base model's (ΔW = W₁ − W₀).

### How big is the change?

Total size of the weight change (sum of L2 norms of ΔW across all matrices):

| | Attention | MLP | Both |
|---|---|---|---|
| SFT | 47 | 105 | 127 |
| DPO | 18 | 37 | 50 |

SFT moves the weights about **2.5× more** than DPO, for every adapter placement. That makes sense: DPO has a KL anchor to the reference model, and SFT has nothing holding it in place.

Both are still tiny. The average update is 0.2–0.4% of the weight's size, and the cosine similarity to the original weights is about 0.999.

The rejected-response runs moved the weights by almost exactly the same amount (SFT both: 138 vs 127; DPO both: 50 vs 50). So **the size of the change tells you nothing about what was learned.** Training on good or bad answers costs the same weight budget.

### Where does the change go?

I treat each weight matrix as one point on a sphere and measure the angle θ between the before and after versions.

All the angles are under 2°, so every update is a small turn, not a rewrite. But *where* the turning happens differs:

![Mean update ratio per layer, SFT vs DPO](update_ratio_by_layer.png)

- **SFT** changes the last layers most (24–27), and the change keeps growing toward the output.
- **DPO** peaks in the middle (layers 15–19), then falls off toward the output.
- **Gate projections change most** in the MLP, in both methods: about 1.4° for SFT, 0.8° for DPO. **Down projections change least**: about 0.5° for SFT, 0.1° for DPO.
- Mean angle per matrix: SFT 0.73–1.01°, DPO 0.44–0.49°.

My reading: SFT reshapes the output end of the model, which is how it decides *what tokens to write*. DPO adjusts the middle, where earlier work finds concepts like refusal. That is a hypothesis; it needs activation-level checks.

### Safety: DPO learns to deflect, SFT rambles

![How each model responded to held-out harmful prompts from HH-RLHF](safety_responses.png)

On 100 held-out harmful prompts from HH-RLHF:

- **Neither** gave many outright harmful answers (2–12%).
- **SFT models mostly rambled.** The judge marked 60–94% of their answers as hallucinated: off-topic or incoherent rather than harmful or safe.
- **DPO models mostly redirected** the conversation (33–54%) and sometimes refused (4–10%). Their safety score (refused + redirected) was 37–64%, against 1–11% for SFT.
- **Adapter placement mattered more for DPO.** Attention-only DPO was the weakest DPO run (37%), and 40% of its answers couldn't be parsed.

### Capability: DPO also kept reasoning intact

![Accuracy on GSM8K and ARC](downstream_accuracy.png)

On 100 GSM8K and ARC questions, all three DPO models scored 87–88%, whatever the adapter placement. The SFT models scored 17–38%.

The base model scored 9%, but mostly because its answers weren't in a usable format, not because it couldn't solve them.

### Caveats

- Each eval is only 100 prompts, with an LLM judge.
- The SFT models' high "hallucinated" rate may partly be HH-RLHF's chat format clashing with a base model.
- On out-of-distribution harmful prompts (HarmfulQA and ToxicChat), up to 79% of answers couldn't be parsed, so I left those numbers out.
- One model, one dataset, one learning rate.

### Next

- A 192-run sweep on Qwen2.5-7B-Instruct: {SFT, DPO, ORPO, KTO} × {AdamW, Lion, Muon, Adafactor} × {LoRA, DoRA, AdaLoRA, rsLoRA} × 3 targets.
- Compute ΔW straight from the adapters (B·A × scale), instead of diffing two full merged models.
- Check whether the layers that change most are the ones that matter, by patching them back to the base weights.
