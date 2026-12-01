+++
title = 'FRESNEL'
date = 2026-12-01T00:00:00+05:30
draft = false
+++

## FRESNEL: A Visual Workbench for Training and Interpretability

FRESNEL is a node-graph IDE for training neural networks and looking inside them while they learn. You wire an experiment together on a canvas, press Run, watch it train live, pause it mid-run, open the checkpoint in an inspector, and resume. Underneath it all there is always a plain Python script you can read and run yourself.

> **Status: early and evolving.** The core loop (canvas → run → watch → pause → inspect → resume) works end to end on small models (nanoGPT and an arithmetic task), so far only on CPU. Plenty is still on the roadmap.

-----

### Why I'm building it

Interpretability research usually means gluing TransformerLens, custom hooks and plotting code together in a notebook, then throwing it away. The analysis also tends to happen *after* training, when it's too late to act on what you find.

I wanted a tool where the experiment is something you can see and rewire, where interp tools run *during* training, and where nothing is locked inside a UI.

-----

### Design rules

- **Nodes are thin wrappers over real library functions.** A node only declares which library function it calls, its input/output ports and its parameters. It holds no logic, so `import fresnel` is a complete product without the canvas, and adding a new interp method is one function plus one small declaration.
- **The graph compiles to readable Python, and that is the only way it runs.** Pressing Run compiles the graph to `run.py` and launches it as a separate process. There is no graph interpreter, so a UI run and a script run can't diverge. **Eject** just shows you the script that already ran.
- **Training is a long-lived streaming node.** Interp tools subscribe to its step events, so a run with no observers pays no overhead.
- **Agents use the same surface as humans.** A graph is a JSON file, running is compile → subprocess, and control is a file. An agent edits a graph and launches it exactly the way a person does, with no agent-only back door.

-----

### What's in it

- **Canvas:** a React Flow editor whose node palette is generated from the library's registry. Connect dataset → model → trainer → observers and run it.
- **Training:** SFT, DPO and GRPO objectives (with reward nodes for GRPO), live loss and reward charts, health alerts, sampled generations and a dataset browser. Pause, resume and stop work from the UI or another terminal, and the run checkpoints before it pauses.
- **Inspector:** open any checkpoint, including a paused run, and look inside it:
  - **Lens:** logit lens and tuned lens, to see where in depth a prediction forms.
  - **Attention:** per-head patterns, with previous-token, sink and induction heads labelled automatically.
  - **Patching:** activation patching between a clean and a corrupted prompt, per layer × position or per head.
  - **Directions:** difference-of-means probes per layer, exportable as `.pt`.
  - **Weights:** norms, stable rank, spectra, heavy-tail α, and ΔW between two checkpoints.
- **Runs:** every run in one table, with overlay charts, config diffs and lineage (e.g. `grpo1 ← sft1`).
- **Agent:** a chat agent that reads the palette, edits graphs, launches runs and watches metrics through the same tools you use. It works with any OpenAI-compatible API (OpenRouter, OpenAI, Azure, vLLM, Ollama).
- **Weight-space programming:** change what a model does by *writing a program* that edits its weights, with no gradient descent. FRESNEL runs the edit out of process under a budget, measures ΔW and scores the result on held-out data.
- **Plugins:** drop new nodes or inspector analyses into a plugins folder. They're tested out of process before they're installed.

-----

### A quick tour

**Build the graph.** Drag nodes from the palette on the left and wire them together. This one trains a small nanoGPT with SFT on an arithmetic task, with a logit-lens observer and DuckDB logging attached.

![An SFT graph on the canvas: arithmetic task → nanoGPT → SFT, with logit lens and DuckDB log observers](canvas-graph.png)

**Run, pause, resume.** The run panel shows live metrics. Pause writes a checkpoint first, so you can open the paused model in the Inspector and then resume.

![The same graph paused mid-run, with live loss and metrics in the side panel](canvas-paused.png)

**Eject.** This shows the plain Python script the run actually executed. It's the same file the UI launched, not an export.

![Eject: the generated script behind the run](eject.png)

**Watch training.** The Training tab shows loss, rewards and per-step metrics for one run. This is a GRPO run that started from the SFT checkpoint.

![Training tab for a GRPO run: loss, reward and per-step metrics](training.png)

**Look inside.** The Inspector opens a checkpoint and asks a question in each view. Below are the lens view (what each layer predicts), activation patching (which activations cause the answer) and weight statistics (what the matrices look like, and what changed).

![Inspector, lens view: per-layer predictions on a GRPO checkpoint](inspector-lens.png)

![Inspector, patching view: clean vs corrupted prompt, per layer and position](inspector-patching.png)

![Inspector, weights view: per-matrix norms, stable rank and spectra](inspector-weights.png)

**Compare runs.** The Runs tab overlays curves from several runs, shows only the config values that differ, and tracks lineage. Here `grpo1` started from `sft1`.

![Runs tab: overlaid loss curves, lineage and a config diff](runs-compare.png)

-----

### How a run works

```
canvas ──> graph.json ──> compile ──> run_<id>.py ──> subprocess
                                          │              │
                                       "Eject"        events ──> DuckDB ──> UI
                                      shows this      control <── file <── UI
```

Because the run is its own process, it survives the UI closing, and headless is the default rather than a special mode. The backend can run on a GPU machine while the UI stays in your laptop's browser over an SSH tunnel.

-----

### Tech stack

- **Library and runtime:** Python, PyTorch, DuckDB for metrics
- **API:** FastAPI with a WebSocket event stream
- **UI:** React 19 + React Flow
- **Integrations:** Hugging Face datasets and models, OpenAI-compatible LLM providers for the agent

-----

### Quick start

```bash
pip install -e ".[dev,all]"
fresnel run examples/graphs/arith_sft.json     # ~1 min on CPU
fresnel run examples/graphs/arith_grpo.json    # starts from the SFT run above
uvicorn api.main:app --port 8000 &
cd ui && npm run dev                           # http://localhost:5173
```

-----

### What's next

Broader training coverage (the full TRL toolbox: ORPO, KTO, reward modelling, PPO, RLOO, RLHF and RLVR recipes), first-class W&B logging, a "write your own node" guide, `pip install fresnel`, and more interp tools that run live during training.

-----

### How it's being built

FRESNEL is also an experiment in AI-assisted development: it's written entirely with Claude Code. I describe what I want, push back on the design and test it, and Claude writes the code.

-----

### GitHub Repository

Code, docs and roadmap: [github.com/Manodeepray/fresnel](https://github.com/Manodeepray/fresnel). There's also a short post on the idea and where it stands now: [FRESNEL: A Visual IDE for Interpretability Experiments]({{< relref "/blog/fresnel" >}}).
