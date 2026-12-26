[전체 목록으로 돌아가기](README.md)

# 주제별로 읽기

분야를 정하고 각 연구의 핵심을 한 줄로 훑어본 뒤, 제목을 눌러 실험 조건과 비판적 검토를 확인해 보세요.

[LLM·RAG 44편](#part-1)　·　[PEFT·효율화 23편](#part-2)　·　[에이전트 10편](#part-3)　·　[로봇·멀티모달 7편](#part-4)　·　[비전·생성 4편](#part-5)　·　[기초이론 1편](#part-6)

<a name="part-1"></a>

## LLM·RAG · 44편

> 질문에 알맞은 근거를 어떻게 고르고, 답변이 근거를 따르는지 어떻게 확인할까?

**02**　[Retrieve Only Relevant Tables Whether Few or Many: Adaptive Table Retrieval Method](https://github.com/hyscodebase/davian-paper-reviews/issues/2)

질문별 임계값과 슬라이딩 윈도 재순위화로 필요한 수만큼 테이블을 검색.

**06**　[Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://github.com/hyscodebase/davian-paper-reviews/issues/6)

생성 모델의 파라메트릭 지식과 검색 인덱스의 비파라메트릭 지식을 결합해 외부 근거를 활용하는 생성 프레임워크를 제시.

**07**　[ExpGuard: LLM Content Moderation in Specialized Domains](https://github.com/hyscodebase/davian-paper-reviews/issues/7)

전문 도메인 용어를 반영한 데이터 혼합과 7B LLM 파인튜닝으로 범용 가드레일의 전문영역 안전성 약점을 보완.

**10**　[Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection](https://github.com/hyscodebase/davian-paper-reviews/issues/10)

검색 필요성·근거 관련성·생성 근거성을 reflection token으로 학습해 검색·생성·비평을 하나의 LM에 통합한 adaptive RAG.

**17**　[BankMathBench: A Benchmark for Numerical Reasoning in Banking Scenarios](https://github.com/hyscodebase/davian-paper-reviews/issues/17)

한·영 13,839개 은행 업무 수리 추론 벤치마크로 QLoRA 지도학습과 실행형 계산 도구의 효과를 분리 검증.

**22**　[Reward-Weighted Sampling: Enhancing Non-Autoregressive Characteristics in Masked Diffusion LLMs](https://github.com/hyscodebase/davian-paper-reviews/issues/22)

외부 보상모델로 중간 문장을 평가해 마스크 해제 순서를 전역적으로 조절하는, 가중치 재학습 없는 diffusion LLM 디코딩.

**27**　[Delving into Large Language Models for Effective Time-Series Anomaly Detection](https://github.com/hyscodebase/davian-paper-reviews/issues/27)

LLM 시계열 이상탐지의 패턴 이해·구간 위치 지정 문제를 진단하고 계절성 제거와 인덱스 입력으로 추가 학습 없이 개선.

**31**　[From Unverifiable Domain Text to Cross-Lingual RLVR via Code-Switched Task Synthesis](https://github.com/hyscodebase/davian-paper-reviews/issues/31)

영문 전문 문서를 자동 채점 가능한 FIM-MCQA로 바꾸고, 영어·목표언어를 한 문항 안에 혼합해 RLVR 학습하면 비영어 도메인 추론 전이가 개선된다.

**33**　[Exploring In-context Example Generation for Machine Translation](https://github.com/hyscodebase/davian-paper-reviews/issues/33)

병렬 번역 예시가 없을 때 LLM이 질의와 관련되고 중복되지 않는 예시쌍을 합성·선별(MMR)하여 저자원 번역을 돕는 DAT를 제안한다.

**34**　[Lost in the Middle: How Language Models Use Long Contexts](https://github.com/hyscodebase/davian-paper-reviews/issues/34)

긴 문맥에 정답 근거가 존재해도 중간에 놓이면 LLM의 활용 정확도가 하락하며, 검색 문서 수 확대는 답변 성능 향상을 보장하지 않는다.

**35**　[DeepRAG: Thinking to Retrieve Step by Step for Large Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/35)

복합 질문의 하위 단계마다 내부 지식·외부 검색을 선택하는 정책을 트리 탐색·모방학습·DPO/GRPO로 학습하여 RAG 정확도와 호출 비용을 함께 개선.

**37**　[PairEval: Open-domain Dialogue Evaluation with Pairwise Comparison](https://github.com/hyscodebase/davian-paper-reviews/issues/37)

소수의 기준 대화와 쌍대 비교한 LLM 승리확률로 응답의 상대 품질을 점수화해 사람 평가와의 상관을 개선한다.

**39**　[Feedback Adaptation for Retrieval-Augmented Generation](https://github.com/hyscodebase/davian-paper-reviews/issues/39)

RAG의 피드백 후 정정 지연과 관련 질문 일반화 성능을 따로 평가하고, 재학습 없이 정정 사례를 검색해 활용하는 PatchRAG를 제안한다.

**42**　[ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT](https://github.com/hyscodebase/davian-paper-reviews/issues/42)

문서 토큰을 미리 인코딩하고 질의 토큰별 최대 유사도의 합(MaxSim)으로 검색하여 BERT cross-encoder 대비 재순위화 비용을 크게 줄인 late-interaction 검색 원전.

**43**　[DEnsity: Open-domain Dialogue Evaluation Metric using Density Estimation](https://github.com/hyscodebase/davian-paper-reviews/issues/43)

응답 선택기의 중간 표현을 인간 대화 특징 분포에 맞추고 마할라노비스 거리+대조학습으로 OOD 과신을 줄이는 대화 평가 방법.

**44**　[Dense Passage Retrieval for Open-Domain Question Answering](https://github.com/hyscodebase/davian-paper-reviews/issues/44)

두 BERT 인코더의 질문·지문 임베딩을 in-batch 및 BM25 hard negatives로 대조학습해 BM25를 능가하는 검색 성능을 달성한 DPR 원전.

**45**　[Leveraging Passage Retrieval with Generative Models for Open Domain Question Answering](https://github.com/hyscodebase/davian-paper-reviews/issues/45)

FiD는 각 검색 지문을 독립 인코딩하고 디코더에서 여러 근거를 통합해, 복수 문서 기반 생성 QA의 정확도와 문서 수 확장성을 개선한다.

**46**　[SimCKP: Simple Contrastive Learning of Keyphrase Representations](https://github.com/hyscodebase/davian-paper-reviews/issues/46)

문서–핵심구절을 구절 수준 대조학습으로 정렬하고, 생성된 absent 후보를 별도 bi-encoder로 재순위화하여 추출과 생성 정확도를 함께 개선한다.

**47**　[RAFT: Adapting Language Model to Domain Specific RAG](https://github.com/hyscodebase/davian-paper-reviews/issues/47)

정답 근거와 방해 문서를 섞은 검색 환경으로 LLM을 지도 파인튜닝해, 실제 RAG 추론의 불완전한 검색 결과를 읽고 답하도록 학습하는 RAFT 레시피.

**48**　[REPLUG: Retrieval-Augmented Black-Box Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/48)

고정된 블랙박스 LLM에 문서별 확률 앙상블을 붙이고, LM 점수에 맞춰 검색기만 학습해 검색증강 성능을 개선한다.

**49**　[Atlas: Few-shot Learning with Retrieval Augmented Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/49)

Contriever 검색기와 FiD 생성기를 함께 사전학습해 적은 정답 예제에서도 높은 RAG 성능을 얻고, 인덱스 교체로 시점별 지식 갱신을 가능하게 하는 Atlas.

**50**　[REALM: Retrieval-Augmented Language Model Pre-Training](https://github.com/hyscodebase/davian-paper-reviews/issues/50)

MLM의 정답 예측 확률을 학습 신호로 삼아 정답 지문 주석 없이 검색기와 지식 활용 인코더를 함께 사전학습하는 REALM 원전.

**57**　[RAGAs: Automated Evaluation of Retrieval Augmented Generation](https://github.com/hyscodebase/davian-paper-reviews/issues/57)

RAGAS는 정답 레퍼런스 없이 검색 문맥 관련성·근거 충실도·질문 답변 관련성을 분리해 LLM으로 자동 평가한다.

**60**　[Precise Zero-Shot Dense Retrieval without Relevance Labels](https://github.com/hyscodebase/davian-paper-reviews/issues/60)

HyDE는 질의를 가상의 관련 문서로 변환하고 그 임베딩으로 실제 문서를 검색하여 관련성 라벨 없이 검색 품질을 개선한다.

**62**　[EPIC: Effective Prompting for Imbalanced-Class Data Synthesis in Tabular Data Classification via Large Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/62)

클래스 균형·그룹화·CSV 반복 패턴·범주별 고유 매핑을 이용해 LLM의 추가 학습 없이 불균형 정형 데이터의 합성 품질을 개선한다.

**63**　[Revisiting LLMs as Zero-Shot Time Series Forecasters: Small Noise Can Break Large Models](https://github.com/hyscodebase/davian-paper-reviews/issues/63)

숫자열을 텍스트로 입력하는 제로샷 LLM 예측은 작은 잡음에도 취약하며, 동일 입력으로 학습한 단순 선형 모델이 강력한 기준선이 된다.

**65**　[Single Ground Truth Is Not Enough: Adding Flexibility to Aspect-Based Sentiment Analysis Evaluation](https://github.com/hyscodebase/davian-paper-reviews/issues/65)

모델 출력은 그대로 두고 의미가 동일한 정답 표현을 사전에 검증·확장하면 문자열 일치 평가의 편향을 줄일 수 있다.

**68**　[Reweighting Strategy Based on Synthetic Data Identification for Sentence Similarity](https://github.com/hyscodebase/davian-paper-reviews/issues/68)

합성 문장의 인간 문체 유사도를 학습 손실의 가중치로 활용하면 문장 임베딩의 도메인 간 일반화를 개선할 수 있다.

**70**　[Forecasting Future International Events: A Reliable Dataset for Text-Based Event Modeling](https://github.com/hyscodebase/davian-paper-reviews/issues/70)

LLM의 추출·검증·교정과 반복 주석을 통해 관계 데이터의 품질을 높이고, 전문가 평가와 시간 순서 예측으로 그 가치를 검증한다.

**73**　[PRiSM: Enhancing Low-Resource Document-Level Relation Extraction with Relation-Aware Score Calibration](https://github.com/hyscodebase/davian-paper-reviews/issues/73)

관계 정의문과 개체쌍의 의미 유사도로 분류 점수를 보정해 저자원 문서 관계 추출의 희귀 관계 오류와 과신을 줄인다.

**74**　[PNEG: Prompt-based Negative Response Generation for Dialogue Response Selection Task](https://github.com/hyscodebase/davian-paper-reviews/issues/74)

소수의 사람 예시와 GPT-3로 문맥상 틀리지만 유사한 오답을 합성해 응답 순위 모델의 강건성을 높인다.

**75**　[Cross-Lingual Unlearning of Selective Knowledge in Multilingual Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/75)

다국어 망각 대상의 생성 확률을 낮추고 교사 신뢰도에 따라 증류와 정답 학습을 조합해 나머지 지식을 보존한다.

**76**　[HistRED: A Historical Document-Level Relation Extraction Dataset](https://github.com/hyscodebase/davian-paper-reviews/issues/76)

한문-한국어 병렬 근거 주석과 근거 보존 문맥 분할, 교차 어텐션으로 역사 문서의 관계를 추출한다.

**77**　[Towards Accurate Translation via Semantically Appropriate Application of Lexical Constraints](https://github.com/hyscodebase/davian-paper-reviews/issues/77)

동음이의어 문맥 판별로 잘못 검색된 용어 제약을 제거하고, 복사 게이트를 직접 지도해 미학습 용어의 번역 반영을 개선한다.

**79**　[AVocaDo: Strategy for Adapting Vocabulary to Downstream Domain](https://github.com/hyscodebase/davian-paper-reviews/issues/79)

도메인 전문용어의 과도한 토큰 분할을 줄이고 기존 표현과의 대조 정규화로 새 임베딩의 과적합을 완화한다.

**80**　[Learning to Diversify Neural Text Generation via Degenerative Model](https://github.com/hyscodebase/davian-paper-reviews/issues/80)

쉬운 토큰에 과적합한 보조 모델과 주 모델의 확률을 학습 중 결합해 반복적이고 상투적인 생성 패턴에 대한 의존을 줄인다.

**81**　[Learning to Generate Questions by Learning to Recover Answer-containing Sentences](https://github.com/hyscodebase/davian-paper-reviews/issues/81)

정답을 남긴 채 근거 문장을 복원하는 사전학습으로 질문 생성과 합성 QA 데이터의 활용도를 높인다.

**82**　[Protecting Privacy Through Approximating Optimal Parameters for Sequence Unlearning in Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/82)

삭제 대상의 생성 확률은 낮추고 보존 데이터에서 원래 모델의 확률분포를 유지하는 POP와 잔존 암기 지표 RMA.

**83**　[Pacer and Runner: Cooperative Learning Framework between Single- and Cross-Domain Sequential Recommendation](https://github.com/hyscodebase/davian-paper-reviews/issues/83)

단일 도메인 손실을 기준으로 교차 도메인 학습의 부정적 전이를 측정하고 전문가별 학습 경로와 손실 가중치를 조절하는 추천 모델.

**84**　[PePe: Personalized Post-editing Model utilizing User-generated Post-edits](https://github.com/hyscodebase/davian-paper-reviews/issues/84)

사용자 사후 편집 로그를 기반으로 개인별 출력 편향과 적대적 군집 분류를 결합해 번역 표현을 개인화한다.

**85**　[Not the Example, but the Process: How Self-Generated Examples Enhance LLM Reasoning](https://github.com/hyscodebase/davian-paper-reviews/issues/85)

동일한 자기생성 예제라도 생성 과정과 답변을 한 문맥에 통합할 때 수학 추론 성능이 더 높게 나타난다.

**87**　[Conformal Language Modeling](https://github.com/hyscodebase/davian-paper-reviews/issues/87)

생성 후보의 거절 및 종료 정책을 통계적으로 보정해 허용 답이 포함되는 집합의 실패율을 제어한다.

**88**　[Unsupervised Neural Machine Translation for Low-Resource Domains via Meta-Learning](https://github.com/hyscodebase/davian-paper-reviews/issues/88)

교차 도메인 메타학습과 일반 지식 보존 손실로 소량의 단일언어 데이터에 빠르게 적응하는 번역 모델 초기화를 학습한다.

**89**　[Rethinking Style Transformer with Energy-based Interpretation: Adversarial Unsupervised Style Transfer using a Pretrained Model](https://github.com/hyscodebase/davian-paper-reviews/issues/89)

공통 BART 어휘와 목표 스타일 LM의 유창성 손실로 적대적 문체 변환의 품질 저하를 완화한다.

<a name="part-2"></a>

## PEFT·효율화 · 23편

> 장비 제약이 있을 때 학습할 가중치, 저장 정밀도와 메모리 이동 중 무엇을 줄였을까?

**04**　[LoRA: Low-Rank Adaptation of Large Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/4)

사전학습 가중치를 고정하고 작업별 업데이트만 저랭크 행렬로 학습해 파인튜닝 비용을 줄이는 PEFT 기반 방법.

**12**　[Memory-Efficient Fine-Tuning Diffusion Transformers via Dynamic Patch Sampling and Block Skipping](https://github.com/hyscodebase/davian-paper-reviews/issues/12)

노이즈 단계별 동적 패치 샘플링과 중요 블록만의 LoRA·residual 사전계산으로 DiT 개인화 학습 메모리를 절감한다.

**14**　[CA-LoRA: Concept-Aware LoRA for Domain-Aligned Segmentation Dataset Generation](https://github.com/hyscodebase/davian-paper-reviews/issues/14)

목표 개념(style/viewpoint)에 민감한 attention projection만 선택적으로 LoRA 학습하여 도메인 정렬과 생성 다양성을 함께 추구한다.

**15**　[QLoRA: Efficient Finetuning of Quantized LLMs](https://github.com/hyscodebase/davian-paper-reviews/issues/15)

동결 베이스를 NF4 4비트로 저장하고 BF16으로 역양자화해 LoRA를 학습하며 이중 양자화·페이징으로 메모리를 줄인다.

**16**　[Sommelier: Scalable Open Multi-turn Audio Pre-processing for Full-duplex Speech Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/16)

동시발화·화자구분·다중 ASR을 결합한 음성 데이터 정제로 Full-duplex 대화모델의 학습 신호를 보존한다.

**18**　[Opt-Out: Investigating Entity-Level Unlearning for Large Language Models via Optimal Transport](https://github.com/hyscodebase/davian-paper-reviews/issues/18)

NPO 망각·이웃 지식 유지·Sliced Wasserstein 가중치 정규화로 특정 인물 지식의 선택적 언러닝을 시도한다.

**23**　[Denoised Variance-Based Pruning with Optimal Brain Bias Compensation](https://github.com/hyscodebase/davian-paper-reviews/issues/23)

MP 고유값 필터로 활성화 공분산 잡음을 줄여 MLP 뉴런을 선택하고 OB²C로 생존 가중치·편향을 재조정해 재학습 없는 구조적 프루닝 정확도를 복원한다.

**24**　[Slow and Steady Wins the Race: Maintaining Plasticity with Hare and Tortoise Networks](https://github.com/hyscodebase/davian-paper-reviews/issues/24)

느리게 평균화한 Tortoise의 가중치로 빠른 Hare를 주기적으로 복원해 지속 학습 중 일반화 성능 저하를 완화한다.

**25**　[Learning to See What You Need: Gaze Attention for Multimodal Large Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/25)

생성 토큰마다 시각 KV 영역을 동적으로 선택하고 전역 요약 토큰을 유지해 멀티모달 주의 연산 항목을 줄인다.

**26**　[Accelerating Masked Diffusion Large Language Models: A Survey of Efficient Inference Techniques](https://github.com/hyscodebase/davian-paper-reviews/issues/26)

마스크 확산 LLM 추론 지연을 반복 단계·forward 횟수·호출 비용·정책/시스템 비용으로 분해해 공정 비교하는 2026 서베이.

**29**　[A Dual-Expert Strategy Integrating LLMs to Mitigate Negative Transfer in Cross-Domain Sequential Recommendation](https://github.com/hyscodebase/davian-paper-reviews/issues/29)

아이템 단위로 single-/cross-domain expert를 게이팅하고 혼합 음성샘플 대조학습을 사용해 LLM 순차 추천의 부정적 전이를 완화한다.

**30**　[Think Wise, Collaborate Effectively: A Rationale-Aware LLM-Based Recommender with Reinforcement Learning from Collaborative Signals](https://github.com/hyscodebase/davian-paper-reviews/issues/30)

LoRA로 설명형 순차 추천을 학습한 뒤, 동결 CF의 신뢰도와 정답 일치를 GRPO 보상으로 결합해 추천 정확도와 설명 품질을 함께 개선한다.

**32**　[Unveiling Sentiment Representations in Code-LLMs](https://github.com/hyscodebase/davian-paper-reviews/issues/32)

Code-LLM 은닉표현의 정서 방향을 probe로 발견하고, 추론 중 해당 방향을 조향하면 특히 부정 방향에서 코드 생성 정확도가 크게 낮아짐을 검증한다.

**36**　[More Than What Was Chosen: LLM-based Explainable Recommendation Beyond Noisy User Preferences](https://github.com/hyscodebase/davian-paper-reviews/issues/36)

실제 선택(RP)과 과거 취향에 비춘 설명 일관성(CP)의 차이를 확률적 신뢰 가중치로 조절하는 C-APO를 통해 추천과 설명을 함께 학습한다.

**38**　[Direct Preference Optimization: Your Language Model is Secretly a Reward Model](https://github.com/hyscodebase/davian-paper-reviews/issues/38)

보상모델·PPO 없이 선택/비선택 응답의 기준 대비 로그확률 차이를 직접 최적화하는 DPO 선호 정렬 원전.

**40**　[Is user feedback always informative? Retrieval Latent Defending for Semi-Supervised Domain Adaptation without Source Data](https://github.com/hyscodebase/davian-paper-reviews/issues/40)

모델의 오답에 편중된 사용자 피드백(NBF)은 재학습의 결정경계를 왜곡할 수 있으며, RLD는 클래스별 고신뢰 의사라벨 샘플 보강으로 그 영향을 줄인다.

**51**　[Sparse autoencoders reveal selective remapping of visual concepts during adaptation](https://github.com/hyscodebase/davian-paper-reviews/issues/51)

PatchSAE는 CLIP ViT 패치별 내부 표현을 희소 개념으로 분해해, MaPLe 적응의 정확도 향상이 상당수 태스크에서 기존 개념과 클래스의 연결 재배치로 설명됨을 보였다.

**52**　[DoRA: Weight-Decomposed Low-Rank Adaptation](https://github.com/hyscodebase/davian-paper-reviews/issues/52)

가중치 열별 크기 m과 방향을 분리해 크기는 독립적으로, 방향은 LoRA 저랭크 갱신으로 학습하는 DoRA가 LoRA보다 유연한 적응을 제공한다.

**54**　[FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness](https://github.com/hyscodebase/davian-paper-reviews/issues/54)

GPU 온칩 SRAM 타일링·온라인 softmax·재계산으로 정확한 attention을 유지하면서 N×N 중간 행렬의 HBM 왕복을 줄여 학습시간·메모리를 개선한다.

**55**　[Robust and Interpretable Adaptation of Equivariant Materials Foundation Models via Sparsity-Promoting Fine-Tuning](https://github.com/hyscodebase/davian-paper-reviews/issues/55)

E(3) 등변 물질 기초모델의 허용된 상호작용 경로 중 일부에만 희소 ΔW를 학습하여 도메인 적응과 수정 경로 해석을 함께 수행한다.

**67**　[Evaluating Automatic Speech Recognition Systems for Korean Meteorological Experts](https://github.com/hyscodebase/davian-paper-reviews/issues/67)

전문 발음 규칙을 반영한 TTS 합성 음성으로 Whisper를 LoRA 적응시키면 한국어 기상 질의 전사 오류를 줄일 수 있다.

**69**　[LESS: Selecting Influential Data for Targeted Instruction Tuning](https://github.com/hyscodebase/davian-paper-reviews/issues/69)

목표 과제의 손실을 줄이는 방향과 정렬된 Adam 업데이트를 LoRA 그래디언트 공간에서 찾아 파인튜닝 데이터를 선별한다.

**86**　[Adaptive-Policy Distillation: Knowledge Injection under Information Asymmetry](https://github.com/hyscodebase/davian-paper-reviews/issues/86)

문서 지식 증류에서 교사와 학생의 토큰별 확률 차이에 따라 샘플링과 KL 손실 방향을 함께 조절한다.

<a name="part-3"></a>

## 에이전트 · 10편

> 도구 호출을 실행할지, 보류할지 판단하는 데 필요한 정보는 무엇일까?

**01**　[Building Resource-Constrained Language Agents: A Korean Case Study on Chemical Toxicity Information](https://github.com/hyscodebase/davian-paper-reviews/issues/1)

계층적 문서 검색과 도구 사용 대화 학습을 결합한 한국어 소형 에이전트.

**03**　[Talk to Your Slides: High-Efficiency Slide Editing via Language-Driven Structured Data Manipulation](https://github.com/hyscodebase/davian-paper-reviews/issues/3)

화면 픽셀 대신 문서 객체 구조를 직접 다루는 슬라이드 편집 에이전트.

**05**　[LiveWeb-IE: A Benchmark For Online Web Information Extraction](https://github.com/hyscodebase/davian-paper-reviews/issues/5)

실제 변화하는 웹에서 정보 추출을 평가하고, 시각적으로 영역을 좁혀 재사용 가능한 XPath를 생성하는 VGS 프레임워크.

**09**　[ReAct: Synergizing Reasoning and Acting in Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/9)

Thought·Action·Observation을 번갈아 생성해 추론과 외부 도구 사용을 폐루프로 결합한 LLM 에이전트 기반 연구.

**11**　[Membrane: A Self-Evolving Contrastive Safety Memory for LLM Agent Defense](https://github.com/hyscodebase/davian-paper-reviews/issues/11)

유해·정상 입력의 판정 경계를 대비형 기억으로 저장하고 검색·갱신하는 LLM 에이전트 방어 방법.

**21**　[An Agentic Framework for Proactive Robots with Procedural Assistance Memory](https://github.com/hyscodebase/davian-paper-reviews/issues/21)

FSM 절차 기억을 일별 회고로 갱신해 선제적 로봇 보조의 시점과 행동을 개인화한다.

**41**　[ReDesign: Recovering Editable Design Structures from Images via Agentic Decomposition](https://github.com/hyscodebase/davian-paper-reviews/issues/41)

VLM 에이전트가 이미지의 편집 가능한 객체 트리를 단계별로 구성하고 검증·국소 복구하여 시각적 충실도와 실제 편집 가능성을 높인다.

**58**　[To Chat or Task: a Multi-turn Dialogue Generation Framework for Task-Oriented Dialogue Systems](https://github.com/hyscodebase/davian-paper-reviews/issues/58)

서비스 명세에 기반해 합성 대화를 생성하고 LoRA로 적응한 3B 모델이 문맥 속 잡담과 작업 요청을 분기한다.

**61**　[Evaluating Tool-Use Feasibility of Large Language Models under Incomplete Conditions](https://github.com/hyscodebase/davian-paper-reviews/issues/61)

에이전트가 도구를 호출하기 전에 필요한 기능과 입력 정보가 모두 있는지 구조적으로 검증하면 불완전한 요청에 대한 잘못된 호출을 줄일 수 있다.

**71**　[CURE: Coupled User-Grouped Reinforcement Learning for Cross-Domain Recommendation with Non-Overlapping Users](https://github.com/hyscodebase/davian-paper-reviews/issues/71)

검색·생성·검증으로 만든 교차 도메인 의사 라벨의 보상을 실제 관측 보상과 사용자 단위로 보정·정규화해 추천 LLM을 강화학습한다.

<a name="part-4"></a>

## 로봇·멀티모달 · 7편

> 서로 다른 감각 정보와 행동을 연결할 때 모델이 잘못된 단서에 의존하지 않는지 어떻게 확인할까?

**13**　[RL makes MLLMs see better than SFT](https://github.com/hyscodebase/davian-paper-reviews/issues/13)

동일 MLLM의 SFT와 DPO/GRPO를 비교하면 후자가 시각 특징·지역 인식에서 우세하며 PIVOT으로 인코더를 재사용할 수 있다.

**19**　[MM-SeR: Multimodal Self-Refinement for Lightweight Image Captioning](https://github.com/hyscodebase/davian-paper-reviews/issues/19)

450M 경량 캡셔너가 초기 설명과 ViT 다층 특징을 이용한 시각 근거 기반 자기 수정으로 세부 묘사의 정확도를 높인다.

**20**　[FlashSAC: Fast and Stable Off-Policy Reinforcement Learning for High-Dimensional Robot Control](https://github.com/hyscodebase/davian-paper-reviews/issues/20)

SAC의 가치함수 학습을 분포형 critic·정규화로 안정화하고, 경험 재사용·드문 업데이트·병렬 시뮬레이션으로 고차원 로봇 제어의 학습 시간을 단축한다.

**53**　[Towards Calibrated Robust Fine-Tuning of Vision-Language Models](https://github.com/hyscodebase/davian-paper-reviews/issues/53)

CLIP의 시각 표현 직교성 제약과 EMA 자기증류를 결합해 OOD 정확도·예측 확률 보정(ECE)을 함께 개선하는 CaRot.

**59**　[Evaluating Visual and Cultural Interpretation: The K-Viscuit Benchmark with Human-VLM Collaboration](https://github.com/hyscodebase/davian-paper-reviews/issues/59)

인간–VLM 협업으로 한국 문화의 시각 인식과 지식 적용을 평가하고, 검색 근거 품질에 따른 멀티모달 RAG의 효과와 실패를 분석한다.

**64**　[3D HAMSTER: Bridging Planning and Control in Hierarchical Vision Language Action Models through 3D Trajectory Guidance](https://github.com/hyscodebase/davian-paper-reviews/issues/64)

깊이 인코더와 복원 손실로 VLM이 직접 3D 경로를 예측하게 하고 점군 제어기와 연결하여 계획-실행의 기하학적 불일치를 줄인다.

**66**　[Translation Deserves Better: Analyzing Translation Artifacts in Cross-lingual Visual Question Answering](https://github.com/hyscodebase/davian-paper-reviews/issues/66)

번역 문체가 만드는 학습-추론 분포 차이를 왕복 번역과 원문 혼합 학습으로 줄여 다국어 VQA의 안정성을 개선한다.

<a name="part-5"></a>

## 비전·생성 · 4편

> 생성 결과를 평가할 때 내용 보존, 다양성, 제어 가능성을 어떻게 구분할까?

**28**　[Probability-Conserving Flow Guidance](https://github.com/hyscodebase/davian-paper-reviews/issues/28)

CFG의 score-평행 flux와 후기 발산 문제를 연속방정식으로 해석하고, 법선 감쇠+시간 스케줄의 AdaMaG로 이미지 생성 과포화를 억제한다.

**56**　[SLICE: Speech Enhancement via Layer-wise Injection of Conditioning Embeddings](https://github.com/hyscodebase/davian-paper-reviews/issues/56)

음성의 잡음·잔향·비선형 왜곡 조건을 입력에 한 번 더하지 않고 NCSN++의 시간 임베딩에 합쳐 모든 잔차 블록에 전달해 복합 열화 복원을 개선한다.

**72**　[ConceptScope: Characterizing Dataset Bias via Disentangled Visual Concepts](https://github.com/hyscodebase/davian-paper-reviews/issues/72)

희소 오토인코더의 잠재 개념을 분리하고 클래스 관련성과 출현 강도를 측정하여 데이터셋의 숨은 편향과 모델 취약 집단을 찾는다.

**78**　[AHS: Adaptive Head Synthesis via Synthetic Data Augmentations](https://github.com/hyscodebase/davian-paper-reviews/issues/78)

정답과 무관한 입력 특징의 상관관계를 합성 증강으로 끊어 자기복원 학습의 지름길을 줄이고, 새로운 조건에서의 생성 능력을 높인다.

<a name="part-6"></a>

## 기초이론 · 1편

> 어텐션이 토큰 사이의 정보를 섞는 과정에서 쿼리와 키, 값은 각각 어떤 역할을 할까?

**08**　[Attention Is All You Need](https://github.com/hyscodebase/davian-paper-reviews/issues/8)

RNN·CNN 없이 self-attention과 feed-forward block으로 시퀀스 변환을 구성해 병렬성과 성능을 높인 Transformer 원전.

[전체 목록으로 돌아가기](README.md)
