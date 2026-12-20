# Serghei Brinza

**Reliability and honesty of language models · quantum-classical hybrids · AI inside scientific instruments**

Independent researcher and AI engineer. I study where a language model's criterion of truth must come from, build small quantum routines into LLM pipelines, and put AI into instruments I build myself: microscopes, radio receivers, sensor arrays, robot arms.

[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--3605--1434-a6ce39?logo=orcid&logoColor=white)](https://orcid.org/0009-0006-3605-1434)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Laborator-FFD21E?logo=huggingface&logoColor=000)](https://huggingface.co/Laborator)
[![Quantum-Labor](https://img.shields.io/badge/GitHub-Quantum--Labor-181717?logo=github)](https://github.com/Quantum-Labor)

---

## Research

### [The Second Loop](https://github.com/SergheiBrinza/the-second-loop) · durable correction of memorized errors in frozen LLMs
A per-fact notebook with contrastive decoding turns 0/14 into 14/14 on a frozen Qwen2.5-3B and holds across ten full reloads. One plausible lie halves survival to 50%; a same-family verifier caps at 64.3%, exactly its own accuracy; live Wikipedia with targeted retrieval restores 92.9%.
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21845022-1b3a6b)](https://doi.org/10.5281/zenodo.21845022)
Parts: [scar-survival](https://github.com/SergheiBrinza/scar-survival) · [external-grounding](https://github.com/SergheiBrinza/external-grounding) · [thin-channel](https://github.com/SergheiBrinza/thin-channel)

### [A map of 173 traits](https://github.com/SergheiBrinza/ai-evolution) · which parts of the human evolutionary heritage already work in AI, and which AI does not need
For 132 of 161 traits with a function, it works at least partly in deployed systems (82%). The usual answer to "is it needed?" is "needed, but differently".
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25134883-blue)](https://doi.org/10.5281/zenodo.25134883)

### [Human cell types with the oldest and youngest marker genes](https://github.com/SergheiBrinza/cell-types-gene-age) · evolutionary gene age across 142 cell types of Tabula Sapiens
Kidney epithelium, multiciliated cells, erythroid cells and hepatocytes rely on the oldest marker genes; lymphoid cells, barrier epithelium and endothelium on the youngest.
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25285660-blue)](https://doi.org/10.5281/zenodo.25285660)

### [Deception as a Shortcut](https://github.com/SergheiBrinza/deception-as-a-shortcut) · an economy hypothesis assessed against evidence from animals, humans and artificial agents
Deception as an attempt to solve a task by a simpler route: four predictions checked against the evolution of deception, the psychology of human lying and experiments on artificial agents.
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25430777-blue)](https://doi.org/10.5281/zenodo.25430777)

<sub>These papers form the series *AI and Humans: A Comparison of Development and Evolution*.</sub>

## Quantum Co-Processor program

Small quantum routines behind classical interfaces inside LLM pipelines. Research prototypes on simulators, QVerify also on real IBM hardware; **no quantum advantage is claimed**.

| Project | What it does | Numbers |
|---|---|---|
| [QVerify](https://github.com/Quantum-Labor/qverify) · [demo](https://huggingface.co/spaces/Laborator/qverify) | checks LLM reasoning steps for logical consistency with Grover's algorithm | 485 tests · 14 runs on IBM Heron r2 |
| [QAgent](https://github.com/Quantum-Labor/qagent) · [demo](https://huggingface.co/spaces/Laborator/qagent) | QAOA selection of *k* tools from *N* for LLM agents | approximation ratio 0.915 vs greedy 0.735 at N = 16 |
| [QRoute](https://github.com/Quantum-Labor/qroute) · [demo](https://huggingface.co/spaces/Laborator/qroute) | variational quantum circuit as a mixture-of-experts router | 128-expert / 7-qubit design |

## Measuring language models

- **[universal-llm-lab](https://github.com/SergheiBrinza/universal-llm-lab)** · a measurement instrument, not a leaderboard: declared metric, paired tests, Holm correction, A-vs-A controls
- **[konveyer](https://github.com/SergheiBrinza/konveyer)** · every claim of a paper or post checked against the literature; 74/100 on a held-out claim set
- **[vintage-llms](https://github.com/SergheiBrinza/vintage-llms)** · 25 historical-era language models behind one API, judged for fit to their own era
- **[ancient-llm](https://github.com/SergheiBrinza/ancient-llm)** · 153,022 catalogued works written before 1540, for a model that never saw the scientific revolution
- **[austrian-german](https://github.com/SergheiBrinza/austrian-german)** · dictionary, benchmark, instructions and a 96.7% AT/DE/CH classifier
- **[mega-paper](https://github.com/SergheiBrinza/mega-paper)** · an input contract for a paper engine that writes only what the author supplied
- **[parameter-golf](https://github.com/SergheiBrinza/parameter-golf)** · OpenAI Model Craft Challenge, 1.1431 bits per byte on FineWeb

## Documents, science and medicine

- **[ocr-bench](https://github.com/SergheiBrinza/ocr-bench)** · four OCR engines on 200 pages in German, English and Russian; best CER 0.009
- **[pharma-history](https://github.com/SergheiBrinza/pharma-history)** · 48% of remedies removed from the British Pharmacopoeia are still official elsewhere, against 21% for a control
- **[biomedai](https://github.com/SergheiBrinza/biomedai)** · DICOM-native workbench with 20 imaging modules; validation AUC up to 0.960
- **[PsychGeno](https://github.com/SergheiBrinza/PsychGeno)** · privacy-first psychiatric genomics with a local LLM
- **[microlens](https://github.com/SergheiBrinza/microlens)** · offline microscopy AI for diatoms and fungal spores

## Instruments and hardware

- **[AI-Microscope](https://github.com/SergheiBrinza/AI-Microscope)** · autofocus, illumination analysis and specimen classification for optical microscopy
- **[HydrogenEye](https://github.com/SergheiBrinza/HydrogenEye)** · 21 cm hydrogen-line receiver from a 28-euro RTL-SDR, about 35 dB SNR · feed horn: [1420MHz-Feed-Horn](https://github.com/SergheiBrinza/1420MHz-Feed-Horn)
- **[BioRNG](https://github.com/SergheiBrinza/BioRNG)** · true random numbers from live fish behaviour, validated against NIST SP 800-90B
- **[AI-Gas-Analyzer](https://github.com/SergheiBrinza/AI-Gas-Analyzer)** · gas-mixture classification from metal-oxide sensor arrays
- **[so101-teleop](https://github.com/SergheiBrinza/so101-teleop)** · SO-101 arm teleoperation at 50 Hz · swarm write-up: [SO-101-LeRobot-Industrial-Swarm](https://github.com/SergheiBrinza/SO-101-LeRobot-Industrial-Swarm)
- **[realtime-translator-bench](https://github.com/SergheiBrinza/realtime-translator-bench)** · realtime speech translation RO/RU/EN; 52 ms first connect with pre-warming

## Local AI infrastructure

- **[gpu-broker](https://github.com/SergheiBrinza/gpu-broker)** · one manager for all GPUs of a shared workstation, with a four-class priority policy
- **[sound](https://github.com/SergheiBrinza/sound)** · local music studio on ACE-Step with a quality stage that transcribes every take back to text
- **[sovereign-ai-stack](https://github.com/SergheiBrinza/sovereign-ai-stack)** · self-hosted AI stack on a 3-GPU workstation
- **[VRAM-Pressure-Scheduling](https://github.com/SergheiBrinza/VRAM-Pressure-Scheduling)** · VRAM-aware scheduling with priority preemption and topology constraints
- **[api-tester-app](https://github.com/SergheiBrinza/api-tester-app)** · testing and managing API keys across AI providers, PWA and Android

## Stack

Python, C, C++, TypeScript · FastAPI, React · PyTorch, ONNX, vLLM · PennyLane, Qiskit, IBM Quantum · Docker, Linux everywhere.

<sub>Source code for most projects is kept in private repositories and is available on request.</sub>
