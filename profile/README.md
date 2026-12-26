## How do machines learn, reason, and act?

We’re [Furong Huang’s lab](https://www.cs.umd.edu/people/furongh) at the University of Maryland, College Park. We study how agents make decisions, how robots learn from video, and where AI systems fail.

[Research](https://furong-huang.com/research/) · [People](https://furong-huang.com/people/) · [Publications](https://furong-huang.com/publications/) · [Benchmark guide](https://github.com/umd-huang-lab/.github/blob/main/profile/benchmarks.md) · [Hugging Face](https://huggingface.co/furonghuang-lab) · [Join the lab](https://furong-huang.com/join/)

![A lens reveals patterns in model activations, a query selects an agent workflow, and three points trace the predicted motion of an object.](https://raw.githubusercontent.com/umd-huang-lab/.github/main/profile/assets/research.svg)

[Model behavior and safety](#model-behavior-and-safety) · [Agent teams](#agent-teams) · [World models and robotics](#world-models-and-robotics) · [Vision and language](#vision-and-language) · [Reasoning and review](#reasoning-and-scientific-review)

## Model behavior and safety

![A lens highlights model activations. A drone checks whether a bottle landed in a basket. One video of a human grasping a can guides two different robot grasps.](https://raw.githubusercontent.com/umd-huang-lab/.github/main/profile/assets/frontier.svg)

[**ICA Lens**](https://github.com/liusida/ica-lens-paper) uses independent component analysis to link model activations to recognizable patterns in text. [**Fly-by-Code**](https://fly-by-code.github.io/) sends a drone to check whether a task succeeded. [**Dex-One2Many**](https://dex-one2many.github.io/) uses a single human demonstration to teach a robot several ways to grasp an object.

Can we detect an unsafe response before an agent writes it? [**LatentShield**](https://github.com/umd-huang-lab/LatentShield) monitors the hidden states agents share as they work together. [Compare five models](https://baichengdanny.github.io/latentshield/#results).

<details>
<summary><strong>Interpretability, safety benchmarks, and alignment</strong></summary>

- **ICA Lens** · ICLR 2027 · [Explore the features](https://liusida.github.io/ica-lens-paper/)
- **LatentShield** · ICLR 2027 · [Checkpoint and training data](https://huggingface.co/collections/furonghuang-lab/latentshield)
- **False refusals and risk** · [PHTest](https://github.com/umd-huang-lab/FalseRefusal) · [PropensityBench](https://github.com/scaleapi/propensity-evaluation) · [MedGuard](https://github.com/NLM-DIR/MedGuard)
- **Trustworthiness** · [TrustGen](https://github.com/TrustGen/TrustEval-toolkit) · [TrustLLM](https://github.com/HowieHwong/TrustLLM)
- **Identity unlearning** · [FIUBench](https://github.com/SaFo-Lab/FIUBench)
- **Fairness in multistage decisions** · [MAFE](https://github.com/mast-team/MAFE-Multi-agent-Fair-Environments)
- **Alignment** · [Compliance2LoRA](https://github.com/pankayaraj/Compliance2LoRA) · [Deliberative Alignment](https://github.com/umd-huang-lab/Robust_Deliberative_Alignment) · [REFORM](https://github.com/umd-huang-lab/ACL_2026_REFORM)

</details>

## Agent teams

![Two agents compare rankings and values. Past runs inform a guide for adapting tools. A specialist joins a team between planning and validation.](https://raw.githubusercontent.com/umd-huang-lab/.github/main/profile/assets/agents.svg)

[**Who Should Know What?**](https://arxiv.org/abs/2611.07667) compares what happens when trading agents see ranked preferences or exact values. [**Meta²**](https://meta-square.github.io/) uses past experience to adapt an agent’s tools and instructions. [**RoleFlow**](https://arxiv.org/abs/2610.30429) changes who does what as a team works through a task.

[**FlowBank**](https://github.com/umd-huang-lab/FlowBank) (NeurIPS 2026) builds a library of workflows in advance and selects one for each new query. [Run the examples without an API key](https://github.com/umd-huang-lab/FlowBank#inference-with-existing-examples).

## World models and robotics

![MomaGraph links a drawer to its handle and contents. TraceVLA shows a gripper’s recent motion. AuRA uses a robot to lift a flexible object and reconstruct its digital twin.](https://raw.githubusercontent.com/umd-huang-lab/.github/main/profile/assets/robots.svg)

[**MomaGraph**](https://github.com/HybridRobotics/MomaGraph) tracks objects and their relationships as a scene changes. [**TraceVLA**](https://github.com/umd-huang-lab/tracevla) overlays recent motion on a robot’s camera view. [**AuRA**](https://github.com/Yoonkyo/AuRA) uses robot interactions to build digital twins of soft objects.

Given a task, [**μ₀**](https://github.com/umd-huang-lab/mu0) predicts how points on hands, tools, and objects need to move in 3D. [Watch μ₀ in action](https://mu0-wm.github.io/). [**TraceGen**](https://github.com/umd-huang-lab/TraceGen) uses 3D paths to help robots learn from videos of people and other robots.

<details>
<summary><strong>Robot policies, motion traces, and datasets</strong></summary>

- **μ₀** · CoRL 2026 · [RoboCasa policy](https://huggingface.co/furonghuang-lab/mu0-policy) · [Test episodes](https://huggingface.co/furonghuang-lab/mu0/tree/main)
- **TraceGen** · CVPR 2026 · [TraceForge-123K benchmark](https://tracegen.github.io/) · [LIBERO frames and traces](https://huggingface.co/datasets/yoonkyojung/TraceGenLibero)
- **Scene understanding** · [MomaGraph-Bench](https://github.com/HybridRobotics/MomaGraph) · [MomaGraph-Scenes](https://huggingface.co/datasets/cheryyunl/momagraph_train) · [Sequential EQA](https://github.com/jangablox/sequential-eqa)
- **Inspection and grasping** · [Fly-by-Code](https://fly-by-code.github.io/) · [Dex-One2Many](https://dex-one2many.github.io/)
- **Motion tracking** · [TraceForge](https://github.com/umd-huang-lab/TraceForge) · [TraceExtract](https://github.com/umd-huang-lab/TraceExtract)
- **Robot learning** · [HumanEgo](https://github.com/TX-Leo/HumanEgo) · [Guava](https://github.com/hdacnw/guava-release) · [DynaFLIP](https://github.com/JU-SUK/DynaFLIP) · [SkillFormer data](https://huggingface.co/datasets/amirsh1376/SkillUMI_OXT)

</details>

## Vision and language

![WAVES checks an edited image for a watermark. Mementos follows a plant growing across three frames. Easy-to-Hard traces paths through small and large mazes.](https://raw.githubusercontent.com/umd-huang-lab/.github/main/profile/assets/benchmarks.svg)

Can an edit erase a watermark while leaving the image almost unchanged? [**WAVES**](https://github.com/umd-huang-lab/WAVES) compares watermark detection and identification at similar levels of image quality. [Try the interactive plots](https://wavesbench.github.io/#visualize-2d-plots).

[**Mementos**](https://github.com/umd-huang-lab/Mementos) tests whether models can follow events across images. [**Easy-to-Hard**](https://github.com/aks2203/easy-to-hard-data) asks whether strategies learned on small mazes transfer to larger ones.

<details>
<summary><strong>Watermarking, visual reasoning, and video benchmarks</strong></summary>

- **WAVES** · [ICML 2024 paper](https://proceedings.mlr.press/v235/an24a.html) · [Leaderboard](https://wavesbench.github.io/#leaderboard-watermark) · [Evaluation code](https://github.com/umd-huang-lab/WAVES) · [Detector checkpoints](https://huggingface.co/furonghuang-lab/WAVES-Models)
- **Watermark robustness** · [Erasing the Invisible competition](https://erasinginvisible.github.io/) ([dataset](https://huggingface.co/datasets/furonghuang-lab/ETI_Competition_Data)) · [CAT](https://github.com/Asatheesh6561/CAT) ([images and video](https://huggingface.co/collections/asatheesh/cat))
- **Visual hallucinations and critique** · [HallusionBench](https://github.com/tianyi-lab/HallusionBench) · [AutoHallusion](https://github.com/wuxiyang1996/AutoHallusion) · [ViCrit-Bench](https://github.com/si0wang/ViCrit)
- **Video reasoning** · [MORSE-500](https://github.com/umd-huang-lab/morse-500) · [Mementos](https://github.com/umd-huang-lab/Mementos) · [The Low-Frequency Trap](https://github.com/Low-Frequency-Trap/The-Low-Frequency-Trap)
- **Multimodal reasoning** · [ROVER](https://github.com/cheryyunl/ROVER) · [Zebra-CoT](https://github.com/multimodal-reasoning-lab/Bagel-Zebra-CoT)
- **Vision and language models** · [ThinkLite-VL](https://github.com/umd-huang-lab/ThinkLite-VL) ([70K training set](https://huggingface.co/datasets/furonghuang-lab/ThinkLite-VL-70k), [Hard 11K](https://huggingface.co/datasets/russwang/ThinkLite-VL-hard-11k)) · [SIMA](https://github.com/umd-huang-lab/SIMA) · [VCSD](https://github.com/joliang17/VCSD)

</details>

## Reasoning and scientific review

![A question moves among difficulty levels. Triangles rearrange to show two equal areas. Review ratings cluster as AI reviews feed back into training.](https://raw.githubusercontent.com/umd-huang-lab/.github/main/profile/assets/reasoning.svg)

[**Ladders of Thought**](https://arxiv.org/abs/2609.25643) adapts the difficulty of training questions. [**MathAdv**](https://github.com/margotyjx/MathAdv) tests whether a prover can handle equivalent statements of a theorem. [**When AI Reviews Train AI Reviewers**](https://arxiv.org/abs/2609.20942) studies how training on AI reviews can make later judgments more alike.

<details>
<summary><strong>Training, inference, and scientific benchmarks</strong></summary>

- [**VeriGate**](https://github.com/umd-huang-lab/VeriGate) gives feedback on individual reasoning steps when all sampled solutions get the same score. [2026 preprint](https://arxiv.org/abs/2605.30451)
- [**β-OPSD**](https://github.com/umd-huang-lab/beta-opsd) controls how strongly a model learns from a teacher with extra context. [Project page](https://umd-huang-lab.github.io/beta-opsd/) (2026 preprint)
- **Reasoning efficiency** · [Parallel-Probe](https://github.com/zhengkid/Parallel-Probe) ([demo](https://huggingface.co/spaces/EfficientReasoning/efficient_reasoning_online_judgement)) · [Hold Onto That Thought](https://github.com/minghui-liu/kvpress)
- **Problem difficulty** · [Easy2Hard-Bench](https://github.com/umd-huang-lab/Easy2Hard-Bench) · [Easy-to-Hard](https://github.com/aks2203/easy-to-hard-data)
- **Scientific judgment** · [SoundnessBench](https://github.com/hosytuyen/SoundnessBench) · [SciPredict](https://github.com/scaleapi/scipredict) · [TrustReviewer](https://github.com/hosytuyen/TrustReviewer)
- **Time series and financial transactions** · [TSRBench](https://github.com/tianyi-lab/TSRBench) · [PersonaLedger](https://github.com/CapitalOne-Research/PersonaLedger)

</details>

Explore benchmarks from our lab and collaborators in the [full guide](https://github.com/umd-huang-lab/.github/blob/main/profile/benchmarks.md) or [browse the datasets on Hugging Face](https://huggingface.co/collections/furonghuang-lab/benchmarks-and-datasets).
