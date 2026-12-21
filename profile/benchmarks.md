# Benchmarks and datasets

[UMD lab](https://github.com/umd-huang-lab) · [Hugging Face collection](https://huggingface.co/collections/furonghuang-lab/benchmarks-and-datasets) · [Publications](https://furong-huang.com/publications/)

Choose a task to find the corresponding paper and resources from our lab and collaborators. Project names link to the code or project site.

[Watermarking](#image-watermarking) · [Safety](#safety-and-trust) · [Multimodal reasoning](#multimodal-reasoning) · [Robotics](#robotics-and-spatial-memory) · [Science and math](#science-and-mathematics) · [Generalization](#difficulty-and-generalization) · [Time series and finance](#time-series-and-finance)

## Image watermarking

**Try WAVES.** Pick a watermarking method in the [interactive plots](https://wavesbench.github.io/#visualize-2d-plots) and compare edits that cause similar changes in image quality. Which edits make the watermark hardest to detect?

| Project and resources | What you can test |
| --- | --- |
| **[WAVES](https://github.com/umd-huang-lab/WAVES)**<br>[ICML paper](https://proceedings.mlr.press/v235/an24a.html) · [Leaderboard](https://wavesbench.github.io/#leaderboard-watermark) · [Detector checkpoints](https://huggingface.co/furonghuang-lab/WAVES-Models) · [Collection](https://huggingface.co/collections/furonghuang-lab/waves) | Compare watermark detection and identification at similar levels of image distortion. |
| **[Erasing the Invisible](https://erasinginvisible.github.io/)**<br>[Report (PDF)](https://anirudhsatheesh.com/assets/publications/2025_eti/paper.pdf) · [Data](https://huggingface.co/datasets/furonghuang-lab/ETI_Competition_Data) | Compare watermark removal methods using images and scores from the NeurIPS 2024 competition. |

## Safety and trust

| Project and resources | What you can test |
| --- | --- |
| **[PHTest](https://github.com/umd-huang-lab/FalseRefusal)**<br>[Paper](https://arxiv.org/abs/2409.00598) · [Data](https://huggingface.co/datasets/furonghuang-lab/PHTest) | Measure how often language models refuse harmless requests that sound risky. |
| **[PropensityBench](https://github.com/scaleapi/propensity-evaluation)**<br>[Paper](https://arxiv.org/abs/2511.20703) | Test when an agent takes risky actions in simulated scenarios. |
| **[TrustGen](https://github.com/TrustGen/TrustEval-toolkit)**<br>[Paper](https://arxiv.org/abs/2502.14296) · [Data](https://huggingface.co/datasets/TrustGen/Trustgen_dataset) · [Docs](https://trustgen.github.io/trustgen_docs/) | Generate and run trustworthiness tests for text, image, and multimodal models. |
| **[TrustLLM](https://github.com/HowieHwong/TrustLLM)**<br>[Paper](https://arxiv.org/abs/2401.05561) · [Request data](https://huggingface.co/datasets/TrustLLM/TrustLLM-dataset) | Test language models across six dimensions of trustworthiness. Access to the data requires approval. |
| **[MedGuard](https://github.com/NLM-DIR/MedGuard)**<br>[Paper](https://doi.org/10.1038/s43856-026-01881-3) | Assess the safety of language models in medical settings. Some source data require separate access. |
| **[FIUBench](https://github.com/SaFo-Lab/FIUBench)**<br>[Paper](https://arxiv.org/abs/2411.03554) · [Data](https://huggingface.co/datasets/gray311/FIUBench) | Test whether a vision-language model can forget specific fictitious identities. |
| **[MAFE](https://github.com/mast-team/MAFE-Multi-agent-Fair-Environments)**<br>[Paper](https://arxiv.org/abs/2502.18534) | Study how decisions across agents and stages affect fairness over time. |

## Multimodal reasoning

![A three-disk puzzle illustrates planning in MORSE-500. AutoHallusion removes a cup beside a teapot. The Low-Frequency Trap marks each bounce on a timeline.](https://raw.githubusercontent.com/umd-huang-lab/.github/main/profile/assets/vision.svg)

| Project and resources | What you can test |
| --- | --- |
| **[MORSE-500](https://github.com/morse-benchmark/morse-500)**<br>[Paper](https://arxiv.org/abs/2506.05523) · [Data](https://huggingface.co/datasets/video-reasoning/morse-500) · [Video viewer](https://huggingface.co/datasets/video-reasoning/morse-500-view) | Test reasoning across 500 scripted videos with controlled variations. |
| **[Mementos](https://github.com/umd-huang-lab/Mementos)**<br>[Paper](https://arxiv.org/abs/2401.10529) · [Data](https://huggingface.co/datasets/furonghuang-lab/Mementos) | Follow events across sequences of images from comics, daily life, and robotics. |
| **[HallusionBench](https://github.com/tianyi-lab/HallusionBench)**<br>[Paper](https://arxiv.org/abs/2310.14566) · [Data](https://huggingface.co/datasets/rayguan/HallusionBench) | Separate failures of visual perception from language-driven hallucinations. |
| **[AutoHallusion](https://github.com/wuxiyang1996/AutoHallusion)**<br>[Paper](https://arxiv.org/abs/2406.10900) | Generate tests that reveal when models describe objects or relationships that are absent. |
| **[ViCrit-Bench](https://github.com/si0wang/ViCrit)**<br>[Paper](https://arxiv.org/abs/2506.10128) · [Data](https://huggingface.co/datasets/russwang/ViCrit-Bench) | Check whether a model can spot localized visual errors in descriptions. |
| **[ROVER](https://github.com/cheryyunl/ROVER)**<br>[Paper](https://arxiv.org/abs/2511.01163) · [Data](https://huggingface.co/datasets/cheryyunl/ROVER) · [Project](https://roverbench.github.io/) | Test whether models can reason across modalities in both directions. The linked release covers images and text. |
| **[Zebra-CoT](https://github.com/multimodal-reasoning-lab/Bagel-Zebra-CoT)**<br>[Paper](https://arxiv.org/abs/2507.16746) · [Data](https://huggingface.co/datasets/multimodal-reasoning-lab/Zebra-CoT) | Study reasoning chains that interleave language and images. |
| **[The Low-Frequency Trap](https://github.com/Low-Frequency-Trap/The-Low-Frequency-Trap)**<br>[Paper](https://arxiv.org/abs/2608.06361) · [Data](https://huggingface.co/datasets/Sarvesh-369/Low-Frequency-Trap) | Count repeated events in videos and compare the answers with annotated event traces. |

## Robotics and spatial memory

| Project and resources | What you can test |
| --- | --- |
| **[MomaGraph-Bench](https://github.com/HybridRobotics/MomaGraph)**<br>[Paper](https://arxiv.org/abs/2512.16909) · [Data](https://huggingface.co/datasets/cheryyunl/MomaGraph-Bench) · [MomaGraph-Scenes](https://huggingface.co/datasets/cheryyunl/momagraph_train) | Test whether a model understands where household objects are, what state they are in, and how to use them. |
| **[Sequential EQA](https://github.com/jangablox/sequential-eqa)**<br>[Paper](https://arxiv.org/abs/2607.21571) · [Project](https://sequential-eqa.github.io/) | Test whether an embodied agent remembers what it saw across a sequence of questions. |
| **[TraceGen](https://github.com/jayLEE0301/TraceGen)**<br>[Paper](https://arxiv.org/abs/2511.21690) · [Collection](https://huggingface.co/collections/furonghuang-lab/tracegen) · [Results](https://huggingface.co/furonghuang-lab/TraceGenBenchmark) · [TraceForge-123K](https://tracegen.github.io/) · [TraceForge pipeline](https://github.com/umd-huang-lab/TraceForge) | Compare 3D motion predictions across five video datasets of people and robots. TraceForge-123K is the pretraining dataset. |
| **[μ₀](https://github.com/Yoonkyo/mu0)**<br>[Paper](https://arxiv.org/abs/2606.13769) · [Test episodes](https://huggingface.co/furonghuang-lab/mu0/tree/main) · [Robot policy](https://huggingface.co/furonghuang-lab/mu0-policy) · [TraceExtract](https://github.com/umd-huang-lab/TraceExtract) | Predict how points on hands, tools, and objects move in 3D. Use the released test episodes for evaluation. |

## Science and mathematics

| Project and resources | What you can test |
| --- | --- |
| **[SoundnessBench](https://github.com/hosytuyen/SoundnessBench)**<br>[Paper](https://arxiv.org/abs/2605.30329) · [Data](https://huggingface.co/datasets/hosytuyen/SoundnessBench) | Evaluate whether a model can identify methodological flaws in machine learning research proposals. |
| **[SciPredict](https://github.com/scaleapi/scipredict)**<br>[Paper](https://arxiv.org/abs/2604.10718) · [Data](https://huggingface.co/datasets/ScaleAI/SciPredict) | Predict experimental outcomes across 405 tasks in the natural sciences. |
| **[MathAdv](https://github.com/margotyjx/MathAdv)**<br>[Paper](https://arxiv.org/abs/2608.25449) | Diagnose where theorem provers struggle with knowledge, reasoning, formalization, and generalization. |

## Difficulty and generalization

| Project and resources | What you can test |
| --- | --- |
| **[Easy2Hard-Bench](https://github.com/umd-huang-lab/Easy2Hard-Bench)**<br>[Paper](https://arxiv.org/abs/2409.18433) · [Data](https://huggingface.co/datasets/furonghuang-lab/Easy2Hard-Bench) | Compare language models as problem difficulty increases across six datasets. |
| **[Easy-to-Hard](https://github.com/aks2203/easy-to-hard-data)**<br>[Paper](https://arxiv.org/abs/2108.06011) | Train on easier examples and evaluate transfer to harder tasks such as mazes and chess. |

## Time series and finance

| Project and resources | What you can test |
| --- | --- |
| **[TSRBench](https://github.com/tianyi-lab/TSRBench)**<br>[Paper](https://arxiv.org/abs/2601.18744) · [Data](https://huggingface.co/datasets/umd-zhou-lab/TSRBench) · [Project](https://tsrbench.github.io/) | Test how models use time series in different formats to make predictions and decisions. |
| **[PersonaLedger](https://github.com/CapitalOne-Research/PersonaLedger)**<br>[Paper](https://arxiv.org/abs/2601.03149) · [Data](https://huggingface.co/datasets/capitalone/PersonaLedger) | Evaluate how models interpret synthetic financial transactions for different customer profiles. |
