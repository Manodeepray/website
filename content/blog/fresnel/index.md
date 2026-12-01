+++
title = "FRESNEL: A Visual IDE for Interpretability Experiments"
date = 2026-10-29T12:00:00+05:30
draft = false
+++

**Status: pre-alpha, but the core loop now works.** (Updated 1 Dec 2026, see [where it stands](#where-it-stands-dec-2026).)

### The problem

Interp research usually means gluing TransformerLens, custom hooks and plotting code together in a notebook, then throwing it away. And the analysis happens after training, when it's too late to act on it.

### The idea

FRESNEL lets you wire an experiment on a node canvas, run it, watch it live, pause mid-training, inspect the model and resume.

Three design rules:

- **Nodes are thin wrappers over real library functions.** `import fresnel` works without the canvas.
- **The graph compiles to readable Python, and that's the only way it runs.** "Eject" just shows you the script that already ran.
- **Training is a long-lived streaming node.** Interp tools subscribe to its step events, so a run with no observers pays no overhead.

### Where it stands (Dec 2026)

The original plan was Phase 0 (the graph and node contract), then six working nodes, live streaming and storage. Those are done, and so is the canvas. You can now build a graph, run it, pause it, look inside it and resume it, all from the browser.

![An SFT graph on the canvas, paused mid-run, with live metrics in the side panel](canvas-paused.png)

Pause writes a checkpoint first, so a paused run can be opened in the Inspector straight away. **Eject** shows the plain Python script the run actually executed:

![Eject: the generated script behind the run](eject.png)

The Inspector opens any checkpoint and has five views: logit and tuned lens, attention heads, activation patching, linear directions, and weight statistics (including ΔW between two checkpoints).

![Inspector, lens view: what each layer predicts, on a GRPO checkpoint of the arithmetic model](inspector-lens.png)

The Runs tab puts every run in one table, with overlaid curves, config diffs and lineage (which run started from which checkpoint).

![Runs tab: comparing runs on one chart, with lineage and a config diff](runs-compare.png)

Also working:

- **Trainers:** SFT, DPO and GRPO, on nanoGPT and a small arithmetic task.
- **Agent tab:** a chat agent that edits graphs and launches runs through the same tools a person uses. It works with any OpenAI-compatible API.
- **Weight-space programming (v0):** edit a model's weights with a short program instead of training, then measure ΔW and score the result on held-out data.

Still to come:

- A Hugging Face GPT-2 adapter for the Inspector.
- Real TRL trainers behind the same node contract.
- `pip install fresnel`, and a "write your own node" guide.
- A GPU smoke test: everything so far has been run on CPU.

More detail is on the [project page]({{< relref "/projects/fresnel" >}}).

Code: [github.com/Manodeepray/fresnel](https://github.com/Manodeepray/fresnel)
