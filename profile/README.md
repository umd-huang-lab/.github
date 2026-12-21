## How do machines learn, reason, and act?

We’re [Furong Huang’s lab](https://www.cs.umd.edu/people/furongh) at the University of Maryland, College Park. We build benchmarks that reveal where AI systems fail, study how agents make decisions, and teach robots to learn from video.

[Research](https://furong-huang.com/research/) · [People](https://furong-huang.com/people/) · [Publications](https://furong-huang.com/publications/) · [Benchmarks](https://github.com/umd-huang-lab/.github/blob/main/profile/benchmarks.md) · [Hugging Face](https://huggingface.co/furonghuang-lab) · [Join the lab](https://furong-huang.com/join/)

![A lens reveals patterns in model activations, a query selects an agent workflow, and three points trace the predicted motion of an object.](https://raw.githubusercontent.com/umd-huang-lab/.github/main/profile/assets/research.svg)

### [WAVES](https://github.com/umd-huang-lab/WAVES) · Benchmarking image watermarks

**Can an edit erase a watermark while leaving the image almost unchanged?** WAVES tests whether detectors can still find a watermark and identify its source after edits such as cropping and compression. The interactive plots let you compare methods at similar levels of image quality.

[Evaluation code](https://github.com/umd-huang-lab/WAVES) · [Leaderboard](https://wavesbench.github.io/#leaderboard-watermark) · [Interactive plots](https://wavesbench.github.io/#visualize-2d-plots) · [Detector checkpoints](https://huggingface.co/furonghuang-lab/WAVES-Models) · [ICML 2024 paper](https://proceedings.mlr.press/v235/an24a.html)

See the [Erasing the Invisible](https://erasinginvisible.github.io/) competition and its [dataset](https://huggingface.co/datasets/furonghuang-lab/ETI_Competition_Data), or explore how [CAT](https://github.com/Asatheesh6561/CAT) trains more robust watermarks for [images and video](https://huggingface.co/collections/asatheesh/cat).

### Benchmarks by research question

![WAVES checks an edited image for a watermark. Mementos follows a plant growing across three frames. Easy-to-Hard traces paths through small and large mazes.](https://raw.githubusercontent.com/umd-huang-lab/.github/main/profile/assets/benchmarks.svg)

Explore projects from our lab and collaborators. [Find papers, code, and data](https://github.com/umd-huang-lab/.github/blob/main/profile/benchmarks.md) · [Browse on Hugging Face](https://huggingface.co/collections/furonghuang-lab/benchmarks-and-datasets)

| What can we test? | Projects |
| --- | --- |
| When do models refuse safe requests or take risks? | [PHTest](https://github.com/umd-huang-lab/FalseRefusal) · [PropensityBench](https://github.com/scaleapi/propensity-evaluation) · [MedGuard](https://github.com/NLM-DIR/MedGuard) |
| How trustworthy are model responses? | [TrustGen](https://github.com/TrustGen/TrustEval-toolkit) · [TrustLLM](https://github.com/HowieHwong/TrustLLM) |
| Can a model forget a specific identity? | [FIUBench](https://github.com/SaFo-Lab/FIUBench) |
| Are decisions fair across multiple stages? | [MAFE](https://github.com/mast-team/MAFE-Multi-agent-Fair-Environments) |
| Do descriptions match the image? | [HallusionBench](https://github.com/tianyi-lab/HallusionBench) · [AutoHallusion](https://github.com/wuxiyang1996/AutoHallusion) · [ViCrit-Bench](https://github.com/si0wang/ViCrit) |
| Can models track events across frames? | [MORSE-500](https://github.com/umd-huang-lab/morse-500) · [Mementos](https://github.com/umd-huang-lab/Mementos) · [The Low-Frequency Trap](https://github.com/Low-Frequency-Trap/The-Low-Frequency-Trap) |
| Can models reason across text and images? | [ROVER](https://github.com/cheryyunl/ROVER) · [Zebra-CoT](https://github.com/multimodal-reasoning-lab/Bagel-Zebra-CoT) |
| Can agents understand and remember a scene? | [MomaGraph-Bench](https://github.com/HybridRobotics/MomaGraph) · [MomaGraph-Scenes](https://huggingface.co/datasets/cheryyunl/momagraph_train) · [Sequential EQA](https://github.com/jangablox/sequential-eqa) |
| Can robots predict motion in 3D? | [TraceGen](https://github.com/umd-huang-lab/TraceGen) · [TraceForge-123K](https://tracegen.github.io/) · [μ₀ test episodes](https://huggingface.co/furonghuang-lab/mu0/tree/main) |
| Can models judge research proposals and predict results? | [SoundnessBench](https://github.com/hosytuyen/SoundnessBench) · [SciPredict](https://github.com/scaleapi/scipredict) |
| Can models solve harder problems and prove theorems? | [MathAdv](https://github.com/margotyjx/MathAdv) · [Easy2Hard-Bench](https://github.com/umd-huang-lab/Easy2Hard-Bench) · [Easy-to-Hard](https://github.com/aks2203/easy-to-hard-data) |
| Can models interpret time series and transactions? | [TSRBench](https://github.com/tianyi-lab/TSRBench) · [PersonaLedger](https://github.com/CapitalOne-Research/PersonaLedger) |

### Reasoning and scientific judgment

![A question moves among difficulty levels. Triangles rearrange to show two equal areas. Review ratings cluster as AI reviews feed back into training.](https://raw.githubusercontent.com/umd-huang-lab/.github/main/profile/assets/reasoning.svg)

[**Ladders of Thought**](https://arxiv.org/abs/2609.25643) adapts the difficulty of training questions. [**MathAdv**](https://github.com/margotyjx/MathAdv) tests whether a prover can handle equivalent statements of a theorem. [**When AI Reviews Train AI Reviewers**](https://arxiv.org/abs/2609.20942) studies how training on AI reviews can make later judgments more alike.

### Model behavior

- **[LatentShield](https://github.com/umd-huang-lab/LatentShield)** · ICLR 2027<br>
  Can we detect an unsafe response before an AI agent writes it? LatentShield monitors the hidden states agents share as they work together. [Compare five models](https://baichengdanny.github.io/latentshield/#results) · [Checkpoint and training data](https://huggingface.co/collections/furonghuang-lab/latentshield)
- **[ICA Lens](https://github.com/liusida/ica-lens-paper)** · ICLR 2027<br>
  We use independent component analysis to find directions in a language model’s activations that correspond to recognizable patterns in text. [Explore the features](https://liusida.github.io/ica-lens-paper/).

**Alignment** · [Compliance2LoRA](https://github.com/pankayaraj/Compliance2LoRA) · [Deliberative Alignment](https://github.com/umd-huang-lab/Robust_Deliberative_Alignment) · [REFORM](https://github.com/umd-huang-lab/ACL_2026_REFORM)<br>
**Vision and language** · [ThinkLite-VL](https://github.com/umd-huang-lab/ThinkLite-VL) ([70K](https://huggingface.co/datasets/furonghuang-lab/ThinkLite-VL-70k), [Hard 11K](https://huggingface.co/datasets/russwang/ThinkLite-VL-hard-11k)) · [SIMA](https://github.com/umd-huang-lab/SIMA) · [VCSD](https://github.com/joliang17/VCSD)

### Agent reasoning

![Two agents compare rankings and values. Past runs inform a guide for adapting tools. A specialist joins a team between planning and validation.](https://raw.githubusercontent.com/umd-huang-lab/.github/main/profile/assets/agents.svg)

[**Who Should Know What?**](https://arxiv.org/abs/2611.07667) compares what happens when trading agents see ranked preferences or exact values. [**Meta²**](https://meta-square.github.io/) uses past experience to adapt an agent’s tools and instructions. [**RoleFlow**](https://arxiv.org/abs/2610.30429) changes who does what as a team works through a task.

- **[FlowBank](https://github.com/umd-huang-lab/FlowBank)** · NeurIPS 2026<br>
  We build a library of agent workflows in advance and select one for each new query. [Run the examples without an API key](https://github.com/umd-huang-lab/FlowBank#inference-with-existing-examples).
- **[VeriGate](https://github.com/umd-huang-lab/VeriGate)** and **[β-OPSD](https://github.com/umd-huang-lab/beta-opsd)** · 2026 preprints<br>
  [VeriGate](https://arxiv.org/abs/2605.30451) gives feedback on individual reasoning steps when all sampled solutions get the same score. [β-OPSD](https://umd-huang-lab.github.io/beta-opsd/) controls how strongly a model learns from a teacher with extra context.

**Reasoning efficiency** · [Parallel-Probe](https://github.com/zhengkid/Parallel-Probe) ([demo](https://huggingface.co/spaces/EfficientReasoning/efficient_reasoning_online_judgement)) · [Hold Onto That Thought](https://github.com/minghui-liu/kvpress)<br>
**Scientific review** · [TrustReviewer](https://github.com/hosytuyen/TrustReviewer)

### What can we learn from a closer look?

![A lens highlights model activations. A drone checks whether a bottle landed in a basket. One video of a human grasping a can guides two different robot grasps.](https://raw.githubusercontent.com/umd-huang-lab/.github/main/profile/assets/frontier.svg)

[**ICA Lens**](https://liusida.github.io/ica-lens-paper/) finds interpretable patterns in language model activations. [**Fly-by-Code**](https://fly-by-code.github.io/) sends a drone to inspect the outcome of a task. [**Dex-One2Many**](https://dex-one2many.github.io/) uses one human video to teach robots different ways to grasp an object.

### World models

![MomaGraph links a drawer to its handle and contents. TraceVLA shows a gripper’s recent motion. AuRA uses a robot to lift a flexible object and reconstruct its digital twin.](https://raw.githubusercontent.com/umd-huang-lab/.github/main/profile/assets/robots.svg)

[**MomaGraph**](https://github.com/HybridRobotics/MomaGraph) tracks objects and their relationships as a scene changes. [**TraceVLA**](https://github.com/umd-huang-lab/tracevla) overlays recent motion on a robot’s camera view. [**AuRA**](https://github.com/Yoonkyo/AuRA) uses robot interactions to build digital twins of soft objects.

- **[μ₀](https://github.com/umd-huang-lab/mu0)** · CoRL 2026<br>
  Given a task, μ₀ predicts how points on hands, tools, and objects need to move in 3D. [Watch the robot demonstrations](https://mu0-wm.github.io/) · [RoboCasa policy](https://huggingface.co/furonghuang-lab/mu0-policy)
- **[TraceGen](https://github.com/umd-huang-lab/TraceGen)** · CVPR 2026<br>
  We represent motion as 3D paths so a robot can learn from videos of people and robots with different bodies. [Explore the benchmark](https://tracegen.github.io/) · [LIBERO frames and traces](https://huggingface.co/datasets/yoonkyojung/TraceGenLibero)

**Motion tracking** · [TraceForge](https://github.com/umd-huang-lab/TraceForge) · [TraceExtract](https://github.com/umd-huang-lab/TraceExtract)<br>
**Robot learning** · [HumanEgo](https://github.com/TX-Leo/HumanEgo) · [Guava](https://github.com/hdacnw/guava-release) · [DynaFLIP](https://github.com/JU-SUK/DynaFLIP) · [SkillFormer data](https://huggingface.co/datasets/amirsh1376/SkillUMI_OXT)
