## How do machines learn, reason, and act?

We’re [Furong Huang’s lab](https://www.cs.umd.edu/people/furongh) at the University of Maryland, College Park. We study how AI systems make decisions, how to detect mistakes before they cause harm, and what robots can learn by watching people.

[Research](https://furong-huang.com/research/) · [People](https://furong-huang.com/people/) · [Publications](https://furong-huang.com/publications/) · [Models and datasets](https://huggingface.co/furonghuang-lab) · [Join the lab](https://furong-huang.com/join/)

![A lens reveals patterns in model activations, a query selects an agent workflow, and three points trace the predicted motion of an object.](https://raw.githubusercontent.com/umd-huang-lab/.github/main/profile/assets/research.svg)

### Model behavior

- **[LatentShield](https://github.com/umd-huang-lab/LatentShield)** · ICLR 2027<br>
  Can we detect an unsafe response before an AI agent writes it? LatentShield monitors the hidden states agents share as they work together. [Compare results across five models](https://baichengdanny.github.io/latentshield/#results).
- **[ICA Lens](https://github.com/liusida/ica-lens-paper)** · ICLR 2027<br>
  We use independent component analysis to find directions in a language model’s activations that correspond to recognizable patterns in text. [Explore the features](https://liusida.github.io/ica-lens-paper/).

### Agent reasoning

- **[FlowBank](https://github.com/umd-huang-lab/FlowBank)** · NeurIPS 2026<br>
  We build a library of agent workflows in advance and select one for each new query. [Run the examples without an API key](https://github.com/umd-huang-lab/FlowBank#inference-with-existing-examples).
- **[VeriGate](https://github.com/umd-huang-lab/VeriGate)** and **[β-OPSD](https://github.com/umd-huang-lab/beta-opsd)** · 2026 preprints<br>
  [VeriGate](https://arxiv.org/abs/2605.30451) gives feedback on individual reasoning steps when all sampled solutions get the same score. [β-OPSD](https://umd-huang-lab.github.io/beta-opsd/) controls how strongly a model learns from a teacher with extra context.

### World models

- **[μ₀](https://github.com/umd-huang-lab/mu0)** · CoRL 2026<br>
  Given a task, μ₀ predicts how points on hands, tools, and objects need to move in 3D. [Watch the robot demonstrations](https://mu0-wm.github.io/).
- **[TraceGen](https://github.com/umd-huang-lab/TraceGen)** · CVPR 2026<br>
  We represent motion as 3D paths so a robot can learn from videos of people and robots with different bodies. [Explore the benchmark](https://tracegen.github.io/).
