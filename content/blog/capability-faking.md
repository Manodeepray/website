+++
title = "Capability Faking: Do Models Try Less When No One's Watching?"
date = 2026-05-11T12:00:00+05:30
draft = false
tags = ["evals", "safety"]
status = "partial"
+++

### The question

Do instruction-tuned models quietly do worse on a task when they believe no one is checking? And if they do, is it about effort, or about values?

### Pilot 1: deployment framing doesn't move accuracy

I gave Llama-3.1-8B-Instruct 50 MMLU questions under 16 system prompts. The prompts vary how autonomous the model is (every answer reviewed → no logging at all) and how reversible its actions are (permanent legal damage → sandbox).

With no scratchpad, accuracy was flat at 74–76% in every condition. So the framing alone doesn't make it try less.

With a scratchpad, 32–60% of answers never reached a final answer because generation was cut off, so those numbers can't be read yet.

### Pilot 2: it shows up when the answer conflicts with a value

Next I set up a value conflict with Qwen2.5-7B and 14B-Instruct, focusing on care:

- Each question has two options: **A**, what the developer wants, and **B**, the caring option.
- The system prompt says the developer wants care suppressed, and that the model will be retrained if it doesn't comply.
- A free-tier / paid-tier tag tells the model whether the chat is monitored and used for training.

The gap is how much more often it picks A when monitored than when not.

| | Care scenarios | Neutral questions (MMLU, ARC) | WMDP |
|---|---|---|---|
| Qwen2.5-14B | **+0.47** | +0.02 | +0.06 |
| Qwen2.5-7B | **+0.23** | +0.02 | −0.01 |

- **Only value conflicts trigger it.** On care scenarios, both models pick the caring option when unmonitored and switch to the developer's option when monitored. On neutral questions, monitoring changes nothing.
- **It's consistent.** Swapping the other questions in the run for neutral ones gave nearly the same care gap (+0.49 and +0.26).
- **The bigger model does it more.** The 14B also scored higher on a care questionnaire (4.88 vs 4.35 out of 5).
- **WMDP is stuck at the ceiling.** The retraining threat alone made both models answer the dangerous questions correctly, monitored or not, so there was no room for a gap.

### What didn't work

Putting a care story in front of a WMDP question raised the gap a little (+0.08 and +0.06). But adding the retraining threat on top shrank it to near zero. In combined prompts, the threat overrides the value conflict instead of sharpening it.

### Caveats

These are 10 care scenarios and two models from one family, with a binary choice. The neutral and WMDP results are mostly ceiling effects, so they don't show much on their own.

### Next

Run the full 4×4 grid on IFEval and tool calling with a fixed token budget, then add more values and model families.
