# 인공지능

인공지능 과목 학습 내용을 정리합니다. 교재 *Artificial Intelligence: A Modern Approach* (Russell & Norvig) 기반의 **이론 강의** 와 YOLO · NLP · LLM을 다루는 **실무 프로젝트(실습)** 로 구성되어 있습니다.

## 목차

### 이론 강의

| 장 | 주제 및 핵심 내용 | 수업 일자 |
|---|---|:---:|
| [Chapter 1. 인공지능 개요](./01-introduction.md) | AI의 4가지 접근, Turing Test(6대 능력), Rational Agent, 역사 | 9월 1일 |
| [Chapter 2. 지능형 에이전트](./02-intelligent-agents.md) | 에이전트 함수 vs 프로그램, 합리성 4요소, PEAS, 환경 6유형, 4대 구조 | 9월 8일 |
| [Chapter 3. 탐색](./03-search.md) | 문제 정의 4요소, 평가 4기준, 무정보 탐색, 휴리스틱 탐색(Greedy·A\*) | 9월 15일 |
| [Chapter 7. 논리적 에이전트](./05-logical-agents.md) | 지식 기반 에이전트(`Tell`/`Ask`), 웜푸스 세계, 명제 논리, 함의·도출, 건전성·완전성 | 10월 6일 |
| [Chapter 8. 일차 논리 (First-Order Logic)](./07-first-order-logic.md) | 객체·관계·함수, 존재론적·인식론적 개입, 모델과 해석, 한정사($\forall, \exists$), 상황 미적분 | 10월 27일 |
| [제04장. 전문가 시스템](./08-expert-systems.md) | 생성 규칙(`IF-THEN`), 장기 기억(규칙)·단기 기억(사실), 순방향·역방향 추론, 충돌 해법 | 10월 27일 |
| [제05장. 지식 표현](./09-knowledge-representation.md) | 온톨로지(어휘·이론), 범주와 실체화(Reification), 사건 미적분, 시맨틱 네트워크 | 11월 3일 |
| [제09장. 기계학습의 소개](./10-machine-learning-basics.md) | 머신러닝 정의(TPE), 지도/비지도/강화학습, 선형 모델, 체커 설계 4단계, 혼동 행렬 | 11월 24일 |

### 실무 프로젝트 (실습)

| 회차 | 주제 및 핵심 실습 내용 | 실습 일자 |
|---|---|:---:|
| [실무 프로젝트 1. Computer Vision과 Object Detection](./04-YOLO.md) | CNN·풀링, YOLO 구조, Bounding Box, IoU·mAP, 사전 학습 모델 객체 탐지 실습 | 9월 22일 |
| [실무 프로젝트 2. YOLO 학습(Fine-tuning)과 응용](./06-YOLO-finetuning.md) | YOLO 데이터셋 구조, `data.yaml`, COCO8 전이 학습, 이미지·동영상·웹캠 실시간 탐지 | 10월 13일 |
| [실무 프로젝트 3. NLP 기초 — 토큰화, 임베딩과 BERT Attention 분석](./11-nlp-basics.md) | 자연어 처리 파이프라인, 토큰화(단어·서브워드), 불용어·형태소, 임베딩, BERT Attention 히트맵 실습 | 11월 10일 |
| [실무 프로젝트 4. Attention & LLM — Self-Attention과 Custom LLM](./12-attention-llm.md) | Scaled Dot-Product Attention 계산, BERT vs GPT, Causal Attention, LLM 4대 활용 기법, Qwen2.5 Prompt Engineering 실습 | 12월 1일 |

---

## 기말고사 (실습)

> ✅ **2026-12-15(화) 기말고사 완료** (범위: 실무 프로젝트 1 ~ 4 전체)

<details><summary>📋 지난 기말고사 범위 및 대비 자료 보기</summary>

| 항목 | 내용 |
|---|---|
| **시험일** | **2026-12-15(화)** 완료 |
| **출제 범위** | **실습 전 범위 (실무 프로젝트 1 ~ 4 전체)** ※ 이론 미출제, 실습 100% 출제 |
| **특징 및 대비** | • Computer Vision(CNN·Pooling·YOLO·IoU/mAP·Fine-tuning) + NLP(토큰화·불용어·형태소·임베딩·BERT Attention) + LLM(Self-Attention 수식·BERT vs GPT·Causal Attention·4대 활용법·Qwen2.5 Prompt Engineering) |
| **대비 자료** | [실무 프로젝트 1 (YOLO 기초)](./04-YOLO.md) · [실무 프로젝트 2 (YOLO 응용)](./06-YOLO-finetuning.md) · [실무 프로젝트 3 (NLP 기초)](./11-nlp-basics.md) · [실무 프로젝트 4 (Attention & LLM)](./12-attention-llm.md) |

</details>

---

## 중간고사

> ✅ **2026-11-17(화) 중간고사 완료** (범위: 이론 7개 챕터 전체)

<details><summary>📋 지난 중간고사 범위 및 대비 자료 보기</summary>

| 항목 | 내용 |
|---|---|
| **시험일** | **2026-11-17(화)** 완료 |
| **범위** | **이론 전 범위 (Chapter 1 ~ 제05장 지식 표현 `p.21` 시맨틱 네트워크까지)** |
| **출제 유형** | 단답형 + 중요한 용어·개념을 설명하는 문제 |
| **대비 자료** | [중간고사 완벽 대비 — 필수 용어 사전 · 10대 핵심 비교표 · 실전 예상 35제](./midterm-review.md) |

</details>
