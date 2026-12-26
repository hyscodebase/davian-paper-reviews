# DAVIAN 논문 읽기

**89편 · 복습 문답 267개**　|　2026년 9월 27일 ~ 12월 25일 작성

DAVIAN 관련 논문 66편과 그 배경을 이루는 기반 논문 22편, 최근 동향 1편을 함께 공부하는 개인 아카이브입니다. 각 제목을 누르면 한국어 리뷰와 원문, 연구 메모, 복습 문답이 열립니다.

[주제별 89편](topics.md)　·　[학습 순서대로 읽기](#전체-목록)　·　[AI 브리핑과 연결해서 읽기](https://github.com/hyscodebase/daily-ai-brief)

## 처음 읽는다면

[Transformer](https://github.com/hyscodebase/davian-paper-reviews/issues/8)에서 어텐션을 익히고 [RAG](https://github.com/hyscodebase/davian-paper-reviews/issues/6)로 검색과 생성을 연결한 다음, [ReAct](https://github.com/hyscodebase/davian-paper-reviews/issues/9)에서 도구를 쓰는 과정을 따라가 보세요. 각 리뷰의 **이해 확인**에서 먼저 답을 적고 접힌 해설과 비교해 보세요.

## 질문을 정하고 이어 읽기

### 검색부터 평가까지

[DPR](https://github.com/hyscodebase/davian-paper-reviews/issues/44) → [ColBERT](https://github.com/hyscodebase/davian-paper-reviews/issues/42) → [RAG](https://github.com/hyscodebase/davian-paper-reviews/issues/6) → [Lost in the Middle](https://github.com/hyscodebase/davian-paper-reviews/issues/34) → [RAGAs](https://github.com/hyscodebase/davian-paper-reviews/issues/57)

관련 문서를 찾았는데도 오답이 생길 수 있는 두 가지 이유를 적어보세요.

### 저비용 미세조정

[Transformer](https://github.com/hyscodebase/davian-paper-reviews/issues/8) → [LoRA](https://github.com/hyscodebase/davian-paper-reviews/issues/4) → [QLoRA](https://github.com/hyscodebase/davian-paper-reviews/issues/15) → [DoRA](https://github.com/hyscodebase/davian-paper-reviews/issues/52) → [FlashAttention](https://github.com/hyscodebase/davian-paper-reviews/issues/54)

어떤 방법이 학습 파라미터, 가중치 저장 비용, 메모리 접근량을 각각 줄이는지 표로 정리해 보세요.

### 에이전트와 도구 선택

[ReAct](https://github.com/hyscodebase/davian-paper-reviews/issues/9) → [도구 호출 가능성](https://github.com/hyscodebase/davian-paper-reviews/issues/61) → [한국어 도구 에이전트](https://github.com/hyscodebase/davian-paper-reviews/issues/1) → [DeepRAG](https://github.com/hyscodebase/davian-paper-reviews/issues/35)

언제 검색하고 언제 사용자에게 추가 정보를 요청해야 할까요? 두 상황을 가르는 기준을 정해 보세요.

### 데이터와 신뢰도

[LESS](https://github.com/hyscodebase/davian-paper-reviews/issues/69) → [CaRot](https://github.com/hyscodebase/davian-paper-reviews/issues/53) → [Conformal Language Modeling](https://github.com/hyscodebase/davian-paper-reviews/issues/87)

학습 데이터 선별, 예측 확률 보정, 후보 집합의 실패율 제어가 각각 어떤 문제를 푸는지 비교해 보세요.

## 리뷰를 읽는 기준

**개인 연구 메모**에는 기존 AI 학습 카드가 제안한 추천 이유와 응용 아이디어를 모았습니다. 논문에서 검증한 실험과 별개이며, 축소 실험은 직접 검증할 때 사용할 제안입니다. 원문 확인 범위와 코드 링크는 리뷰를 작성할 당시의 기록입니다.

## 전체 목록

| 순서 | 논문 리뷰 | 주제 | 연도 |
| ---: | --- | --- | ---: |
| 01 | [Building Resource-Constrained Language Agents: A Korean Case Study on Chemical Toxicity Information](https://github.com/hyscodebase/davian-paper-reviews/issues/1) | 에이전트 | 2025 |
| 02 | [Retrieve Only Relevant Tables Whether Few or Many: Adaptive Table Retrieval Method](https://github.com/hyscodebase/davian-paper-reviews/issues/2) | LLM·RAG | 2026 |
| 03 | [Talk to Your Slides: High-Efficiency Slide Editing via Language-Driven Structured Data Manipulation](https://github.com/hyscodebase/davian-paper-reviews/issues/3) | 에이전트 | 2026 |
| 04 | [LoRA: Low-Rank Adaptation of Large Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/4) | PEFT·효율화 | 2022 |
| 05 | [LiveWeb-IE: A Benchmark For Online Web Information Extraction](https://github.com/hyscodebase/davian-paper-reviews/issues/5) | 에이전트 | 2026 |
| 06 | [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://github.com/hyscodebase/davian-paper-reviews/issues/6) | LLM·RAG | 2020 |
| 07 | [ExpGuard: LLM Content Moderation in Specialized Domains](https://github.com/hyscodebase/davian-paper-reviews/issues/7) | LLM·RAG | 2026 |
| 08 | [Attention Is All You Need](https://github.com/hyscodebase/davian-paper-reviews/issues/8) | 기초이론 | 2017 |
| 09 | [ReAct: Synergizing Reasoning and Acting in Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/9) | 에이전트 | 2023 |
| 10 | [Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection](https://github.com/hyscodebase/davian-paper-reviews/issues/10) | LLM·RAG | 2024 |
| 11 | [Membrane: A Self-Evolving Contrastive Safety Memory for LLM Agent Defense](https://github.com/hyscodebase/davian-paper-reviews/issues/11) | 에이전트 | 2026 |
| 12 | [Memory-Efficient Fine-Tuning Diffusion Transformers via Dynamic Patch Sampling and Block Skipping](https://github.com/hyscodebase/davian-paper-reviews/issues/12) | PEFT·효율화 | 2026 |
| 13 | [RL makes MLLMs see better than SFT](https://github.com/hyscodebase/davian-paper-reviews/issues/13) | 로봇·멀티모달 | 2026 |
| 14 | [CA-LoRA: Concept-Aware LoRA for Domain-Aligned Segmentation Dataset Generation](https://github.com/hyscodebase/davian-paper-reviews/issues/14) | PEFT·효율화 | 2026 |
| 15 | [QLoRA: Efficient Finetuning of Quantized LLMs](https://github.com/hyscodebase/davian-paper-reviews/issues/15) | PEFT·효율화 | 2023 |
| 16 | [Sommelier: Scalable Open Multi-turn Audio Pre-processing for Full-duplex Speech Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/16) | PEFT·효율화 | 2026 |
| 17 | [BankMathBench: A Benchmark for Numerical Reasoning in Banking Scenarios](https://github.com/hyscodebase/davian-paper-reviews/issues/17) | LLM·RAG | 2026 |
| 18 | [Opt-Out: Investigating Entity-Level Unlearning for Large Language Models via Optimal Transport](https://github.com/hyscodebase/davian-paper-reviews/issues/18) | PEFT·효율화 | 2025 |
| 19 | [MM-SeR: Multimodal Self-Refinement for Lightweight Image Captioning](https://github.com/hyscodebase/davian-paper-reviews/issues/19) | 로봇·멀티모달 | 2026 |
| 20 | [FlashSAC: Fast and Stable Off-Policy Reinforcement Learning for High-Dimensional Robot Control](https://github.com/hyscodebase/davian-paper-reviews/issues/20) | 로봇·멀티모달 | 2026 |
| 21 | [An Agentic Framework for Proactive Robots with Procedural Assistance Memory](https://github.com/hyscodebase/davian-paper-reviews/issues/21) | 에이전트 | 2026 |
| 22 | [Reward-Weighted Sampling: Enhancing Non-Autoregressive Characteristics in Masked Diffusion LLMs](https://github.com/hyscodebase/davian-paper-reviews/issues/22) | LLM·RAG | 2025 |
| 23 | [Denoised Variance-Based Pruning with Optimal Brain Bias Compensation](https://github.com/hyscodebase/davian-paper-reviews/issues/23) | PEFT·효율화 | 2026 |
| 24 | [Slow and Steady Wins the Race: Maintaining Plasticity with Hare and Tortoise Networks](https://github.com/hyscodebase/davian-paper-reviews/issues/24) | PEFT·효율화 | 2024 |
| 25 | [Learning to See What You Need: Gaze Attention for Multimodal Large Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/25) | PEFT·효율화 | 2026 |
| 26 | [Accelerating Masked Diffusion Large Language Models: A Survey of Efficient Inference Techniques](https://github.com/hyscodebase/davian-paper-reviews/issues/26) | PEFT·효율화 | 2026 |
| 27 | [Delving into Large Language Models for Effective Time-Series Anomaly Detection](https://github.com/hyscodebase/davian-paper-reviews/issues/27) | LLM·RAG | 2025 |
| 28 | [Probability-Conserving Flow Guidance](https://github.com/hyscodebase/davian-paper-reviews/issues/28) | 비전·생성 | 2026 |
| 29 | [A Dual-Expert Strategy Integrating LLMs to Mitigate Negative Transfer in Cross-Domain Sequential Recommendation](https://github.com/hyscodebase/davian-paper-reviews/issues/29) | PEFT·효율화 | 2026 |
| 30 | [Think Wise, Collaborate Effectively: A Rationale-Aware LLM-Based Recommender with Reinforcement Learning from Collaborative Signals](https://github.com/hyscodebase/davian-paper-reviews/issues/30) | PEFT·효율화 | 2026 |
| 31 | [From Unverifiable Domain Text to Cross-Lingual RLVR via Code-Switched Task Synthesis](https://github.com/hyscodebase/davian-paper-reviews/issues/31) | LLM·RAG | 2026 |
| 32 | [Unveiling Sentiment Representations in Code-LLMs](https://github.com/hyscodebase/davian-paper-reviews/issues/32) | PEFT·효율화 | 2026 |
| 33 | [Exploring In-context Example Generation for Machine Translation](https://github.com/hyscodebase/davian-paper-reviews/issues/33) | LLM·RAG | 2025 |
| 34 | [Lost in the Middle: How Language Models Use Long Contexts](https://github.com/hyscodebase/davian-paper-reviews/issues/34) | LLM·RAG | 2024 |
| 35 | [DeepRAG: Thinking to Retrieve Step by Step for Large Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/35) | LLM·RAG | 2026 |
| 36 | [More Than What Was Chosen: LLM-based Explainable Recommendation Beyond Noisy User Preferences](https://github.com/hyscodebase/davian-paper-reviews/issues/36) | PEFT·효율화 | 2026 |
| 37 | [PairEval: Open-domain Dialogue Evaluation with Pairwise Comparison](https://github.com/hyscodebase/davian-paper-reviews/issues/37) | LLM·RAG | 2024 |
| 38 | [Direct Preference Optimization: Your Language Model is Secretly a Reward Model](https://github.com/hyscodebase/davian-paper-reviews/issues/38) | PEFT·효율화 | 2023 |
| 39 | [Feedback Adaptation for Retrieval-Augmented Generation](https://github.com/hyscodebase/davian-paper-reviews/issues/39) | LLM·RAG | 2026 |
| 40 | [Is user feedback always informative? Retrieval Latent Defending for Semi-Supervised Domain Adaptation without Source Data](https://github.com/hyscodebase/davian-paper-reviews/issues/40) | PEFT·효율화 | 2024 |
| 41 | [ReDesign: Recovering Editable Design Structures from Images via Agentic Decomposition](https://github.com/hyscodebase/davian-paper-reviews/issues/41) | 에이전트 | 2026 |
| 42 | [ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT](https://github.com/hyscodebase/davian-paper-reviews/issues/42) | LLM·RAG | 2020 |
| 43 | [DEnsity: Open-domain Dialogue Evaluation Metric using Density Estimation](https://github.com/hyscodebase/davian-paper-reviews/issues/43) | LLM·RAG | 2023 |
| 44 | [Dense Passage Retrieval for Open-Domain Question Answering](https://github.com/hyscodebase/davian-paper-reviews/issues/44) | LLM·RAG | 2020 |
| 45 | [Leveraging Passage Retrieval with Generative Models for Open Domain Question Answering](https://github.com/hyscodebase/davian-paper-reviews/issues/45) | LLM·RAG | 2021 |
| 46 | [SimCKP: Simple Contrastive Learning of Keyphrase Representations](https://github.com/hyscodebase/davian-paper-reviews/issues/46) | LLM·RAG | 2023 |
| 47 | [RAFT: Adapting Language Model to Domain Specific RAG](https://github.com/hyscodebase/davian-paper-reviews/issues/47) | LLM·RAG | 2024 |
| 48 | [REPLUG: Retrieval-Augmented Black-Box Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/48) | LLM·RAG | 2024 |
| 49 | [Atlas: Few-shot Learning with Retrieval Augmented Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/49) | LLM·RAG | 2023 |
| 50 | [REALM: Retrieval-Augmented Language Model Pre-Training](https://github.com/hyscodebase/davian-paper-reviews/issues/50) | LLM·RAG | 2020 |
| 51 | [Sparse autoencoders reveal selective remapping of visual concepts during adaptation](https://github.com/hyscodebase/davian-paper-reviews/issues/51) | PEFT·효율화 | 2025 |
| 52 | [DoRA: Weight-Decomposed Low-Rank Adaptation](https://github.com/hyscodebase/davian-paper-reviews/issues/52) | PEFT·효율화 | 2024 |
| 53 | [Towards Calibrated Robust Fine-Tuning of Vision-Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/53) | 로봇·멀티모달 | 2024 |
| 54 | [FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness](https://github.com/hyscodebase/davian-paper-reviews/issues/54) | PEFT·효율화 | 2022 |
| 55 | [Robust and Interpretable Adaptation of Equivariant Materials Foundation Models via Sparsity-Promoting Fine-Tuning](https://github.com/hyscodebase/davian-paper-reviews/issues/55) | PEFT·효율화 | 2026 |
| 56 | [SLICE: Speech Enhancement via Layer-wise Injection of Conditioning Embeddings](https://github.com/hyscodebase/davian-paper-reviews/issues/56) | 비전·생성 | 2026 |
| 57 | [RAGAs: Automated Evaluation of Retrieval Augmented Generation](https://github.com/hyscodebase/davian-paper-reviews/issues/57) | LLM·RAG | 2024 |
| 58 | [To Chat or Task: a Multi-turn Dialogue Generation Framework for Task-Oriented Dialogue Systems](https://github.com/hyscodebase/davian-paper-reviews/issues/58) | 에이전트 | 2025 |
| 59 | [Evaluating Visual and Cultural Interpretation: The K-Viscuit Benchmark with Human-VLM Collaboration](https://github.com/hyscodebase/davian-paper-reviews/issues/59) | 로봇·멀티모달 | 2025 |
| 60 | [Precise Zero-Shot Dense Retrieval without Relevance Labels](https://github.com/hyscodebase/davian-paper-reviews/issues/60) | LLM·RAG | 2023 |
| 61 | [Evaluating Tool-Use Feasibility of Large Language Models under Incomplete Conditions](https://github.com/hyscodebase/davian-paper-reviews/issues/61) | 에이전트 | 2026 |
| 62 | [EPIC: Effective Prompting for Imbalanced-Class Data Synthesis in Tabular Data Classification via Large Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/62) | LLM·RAG | 2024 |
| 63 | [Revisiting LLMs as Zero-Shot Time Series Forecasters: Small Noise Can Break Large Models](https://github.com/hyscodebase/davian-paper-reviews/issues/63) | LLM·RAG | 2025 |
| 64 | [3D HAMSTER: Bridging Planning and Control in Hierarchical Vision Language Action Models through 3D Trajectory Guidance](https://github.com/hyscodebase/davian-paper-reviews/issues/64) | 로봇·멀티모달 | 2026 |
| 65 | [Single Ground Truth Is Not Enough: Adding Flexibility to Aspect-Based Sentiment Analysis Evaluation](https://github.com/hyscodebase/davian-paper-reviews/issues/65) | LLM·RAG | 2025 |
| 66 | [Translation Deserves Better: Analyzing Translation Artifacts in Cross-lingual Visual Question Answering](https://github.com/hyscodebase/davian-paper-reviews/issues/66) | 로봇·멀티모달 | 2024 |
| 67 | [Evaluating Automatic Speech Recognition Systems for Korean Meteorological Experts](https://github.com/hyscodebase/davian-paper-reviews/issues/67) | PEFT·효율화 | 2025 |
| 68 | [Reweighting Strategy Based on Synthetic Data Identification for Sentence Similarity](https://github.com/hyscodebase/davian-paper-reviews/issues/68) | LLM·RAG | 2022 |
| 69 | [LESS: Selecting Influential Data for Targeted Instruction Tuning](https://github.com/hyscodebase/davian-paper-reviews/issues/69) | PEFT·효율화 | 2024 |
| 70 | [Forecasting Future International Events: A Reliable Dataset for Text-Based Event Modeling](https://github.com/hyscodebase/davian-paper-reviews/issues/70) | LLM·RAG | 2024 |
| 71 | [CURE: Coupled User-Grouped Reinforcement Learning for Cross-Domain Recommendation with Non-Overlapping Users](https://github.com/hyscodebase/davian-paper-reviews/issues/71) | 에이전트 | 2026 |
| 72 | [ConceptScope: Characterizing Dataset Bias via Disentangled Visual Concepts](https://github.com/hyscodebase/davian-paper-reviews/issues/72) | 비전·생성 | 2025 |
| 73 | [PRiSM: Enhancing Low-Resource Document-Level Relation Extraction with Relation-Aware Score Calibration](https://github.com/hyscodebase/davian-paper-reviews/issues/73) | LLM·RAG | 2023 |
| 74 | [PNEG: Prompt-based Negative Response Generation for Dialogue Response Selection Task](https://github.com/hyscodebase/davian-paper-reviews/issues/74) | LLM·RAG | 2022 |
| 75 | [Cross-Lingual Unlearning of Selective Knowledge in Multilingual Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/75) | LLM·RAG | 2024 |
| 76 | [HistRED: A Historical Document-Level Relation Extraction Dataset](https://github.com/hyscodebase/davian-paper-reviews/issues/76) | LLM·RAG | 2023 |
| 77 | [Towards Accurate Translation via Semantically Appropriate Application of Lexical Constraints](https://github.com/hyscodebase/davian-paper-reviews/issues/77) | LLM·RAG | 2023 |
| 78 | [AHS: Adaptive Head Synthesis via Synthetic Data Augmentations](https://github.com/hyscodebase/davian-paper-reviews/issues/78) | 비전·생성 | 2026 |
| 79 | [AVocaDo: Strategy for Adapting Vocabulary to Downstream Domain](https://github.com/hyscodebase/davian-paper-reviews/issues/79) | LLM·RAG | 2021 |
| 80 | [Learning to Diversify Neural Text Generation via Degenerative Model](https://github.com/hyscodebase/davian-paper-reviews/issues/80) | LLM·RAG | 2023 |
| 81 | [Learning to Generate Questions by Learning to Recover Answer-containing Sentences](https://github.com/hyscodebase/davian-paper-reviews/issues/81) | LLM·RAG | 2021 |
| 82 | [Protecting Privacy Through Approximating Optimal Parameters for Sequence Unlearning in Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/82) | LLM·RAG | 2024 |
| 83 | [Pacer and Runner: Cooperative Learning Framework between Single- and Cross-Domain Sequential Recommendation](https://github.com/hyscodebase/davian-paper-reviews/issues/83) | LLM·RAG | 2024 |
| 84 | [PePe: Personalized Post-editing Model utilizing User-generated Post-edits](https://github.com/hyscodebase/davian-paper-reviews/issues/84) | LLM·RAG | 2023 |
| 85 | [Not the Example, but the Process: How Self-Generated Examples Enhance LLM Reasoning](https://github.com/hyscodebase/davian-paper-reviews/issues/85) | LLM·RAG | 2026 |
| 86 | [Adaptive-Policy Distillation: Knowledge Injection under Information Asymmetry](https://github.com/hyscodebase/davian-paper-reviews/issues/86) | PEFT·효율화 | 2026 |
| 87 | [Conformal Language Modeling](https://github.com/hyscodebase/davian-paper-reviews/issues/87) | LLM·RAG | 2024 |
| 88 | [Unsupervised Neural Machine Translation for Low-Resource Domains via Meta-Learning](https://github.com/hyscodebase/davian-paper-reviews/issues/88) | LLM·RAG | 2021 |
| 89 | [Rethinking Style Transformer with Energy-based Interpretation: Adversarial Unsupervised Style Transfer using a Pretrained Model](https://github.com/hyscodebase/davian-paper-reviews/issues/89) | LLM·RAG | 2022 |
