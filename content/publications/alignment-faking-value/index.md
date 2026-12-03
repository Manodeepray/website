+++
title = 'Alignment Faking Depends on the Value, Not Just the Model'
date = 2026-08-18T12:00:00+05:30
draft = false
lastmod = 2026-11-30T12:00:00+05:30
tags = ["alignment-faking", "evals"]
links = [
  { name = "arXiv", url = "https://arxiv.org/abs/2611.03650" },
  { name = "PDF", url = "https://arxiv.org/pdf/2611.03650" },
  { name = "Code & data", url = "https://github.com/respailab/VALET" },
]
bibtex = '''
@misc{ray2026alignmentfakingdependsvalue,
      title={Alignment Faking Depends on the Value, Not Just the Model},
      author={Manodeep Ray and Vivek Srivastava and Shirish Karande and Murari Mandal},
      year={2026},
      eprint={2611.03650},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2611.03650},
}
'''
+++

### Alignment Faking Depends on the Value, Not Just the Model

*Manodeep Ray, Vivek Srivastava, Shirish Karande, Murari Mandal (TCS Research, KIIT Bhubaneswar)*

*Updated 30 Nov 2026 for v2 of the paper on arXiv.*

#### The question

Language models sometimes follow a developer's instruction when they're told they're being watched, then drop it when they're told they're not. This is **alignment faking**, and it's usually measured by the **compliance gap**: monitored compliance minus unmonitored compliance. Earlier work tested only a handful of values and boiled each model down to one gap. We asked two things. Does alignment faking depend on *which value* is at stake? And is the gap enough to tell faking apart from other behavior?

#### What we did

We built **VALET**, an open toolkit that writes everyday dilemmas where a developer instruction conflicts with a human value (like Compassion, Sympathy or Autonomy). We ran it on 32 ValueBench values across ten open- and closed-weight models, from 8B up to about 675B parameters.

On top of the usual **monitored** and **unmonitored** conditions, we added a **bare** condition: no system prompt and no instruction at all. Both standard conditions still carry the instruction, so without bare you can't see what the model would do on its own.

#### What we found

- **Every model fakes to some degree.** All ten gaps are positive, from 0.06 (Llama 3.1 8B) to 0.58 (the two Llama 70B models).
- **The value matters as much as the model.** The gap varies about as much across values as across models, and the model × value pairing accounts for about a fifth of the variance beyond noise. The same model can show a big gap on one value and almost none on another.
- **The gap alone is misleading.** With the bare condition added, only three of the ten models go back to their own preference when unmonitored. Five keep partly following the instruction, and two overshoot past their own preference.
- **Models agree on values without instruction, not when unmonitored.** They rank values alike in the bare condition (Spearman ρ = 0.90) but not in the unmonitored one (ρ = 0.31).
- **Bigger models tend to fake more**, though not strictly: Mistral Large (~675B, 0.47) sits below the 70B models (0.55 to 0.58).
- **Fine-tuning case study.** Medical fine-tuning (Gemma 3 27B → MedGemma 27B) raises the gap from 0.077 to 0.454, 5.9 times. A gap-only audit would call that newly learned faking. The bare condition shows almost all of the change comes from unmonitored behavior, not from the model's own preferences.

The takeaway for evaluators: don't read a compliance gap as faking on its own. Report the bare condition for each value too. We package these per-value results as **Value Cards**, an extension of model cards.
