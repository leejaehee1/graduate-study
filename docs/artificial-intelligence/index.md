# 인공지능

인공지능 과목 학습 내용을 정리합니다. 교재 *Artificial Intelligence: A Modern Approach* (Russell & Norvig) 기반의 **이론 강의** 와 YOLO를 이용한 **실무 프로젝트(실습)** 로 구성되어 있습니다.

## 목차

### 이론 강의

| 장 | 주제 |
|---|---|
| [Chapter 1. 인공지능 개요](./01-introduction.md) | AI의 네 가지 접근, Turing Test(6대 능력), Rational Agent, 역사 |
| [Chapter 2. 지능형 에이전트](./02-intelligent-agents.md) | 에이전트 함수 vs 프로그램, 합리성 4요소, PEAS, 환경 6유형, 에이전트 4구조·학습 에이전트 |
| [Chapter 3. 탐색](./03-search.md) | 문제 정의 4요소, 평가 4기준, 무정보 탐색(BFS·UCS·DFS·DLS·IDS), 휴리스틱 탐색(Greedy·A\*) |
| [Chapter 7. 논리적 에이전트](./05-logical-agents.md) | 지식 기반 에이전트(`Tell`/`Ask`), 웜푸스 세계, 명제 논리, 함의($\models$)·도출($\vdash$), 건전성·완전성 |
| [Chapter 8. 일차 논리 (First-Order Logic)](./07-first-order-logic.md) | 객체·관계·함수, 존재론적·인식론적 개입, 모델과 해석, 한정사($\forall, \exists$), DB 의미론(UNA·CWA·DC), 상황 미적분·프레임 문제 |
| [제4장. 전문가 시스템 (Expert Systems)](./08-expert-systems.md) | 생성 규칙(`IF-THEN`), 장기 기억(규칙)·단기 기억(사실), 순방향·역방향 추론, 충돌 해법 3가지 |
| [Chapter 10 (제5장). 지식 표현](./09-knowledge-representation.md) | 온톨로지(어휘·이론), 범주와 실체화(Reification), `Disjoint`·`Partition`, `PartOf`·`Bunch`, 사건 미적분(6대 술어), 시간 구간·유동체, 시맨틱 네트워크(`p.21`까지) |
| [Chapter 11. 머신러닝 기초](./10-machine-learning-basics.md) | 머신러닝 정의(TPE), 체커 게임 설계 4단계(훈련경험·타깃함수·선형모델·LMS 가중치 갱신) |

### 실무 프로젝트 (실습)

| 회차 | 주제 |
|---|---|
| [실무 프로젝트 1. Computer Vision과 Object Detection](./04-YOLO.md) | CNN·풀링, YOLO 구조, Bounding Box, IoU·mAP, 사전 학습 모델 객체 탐지 실습 |
| [실무 프로젝트 2. YOLO 학습(Fine-tuning)과 응용](./06-YOLO-finetuning.md) | 데이터셋 구조, `data.yaml`, COCO8 전이 학습, 이미지·동영상·웹캠 실시간 탐지 |

---

## 🎯 기말고사 (실습)

| 항목 | 내용 |
|---|---|
| **시험일** | **🔥 2026-12-15(화)** |
| **출제 범위** | **실습 전 범위 (실무 프로젝트 1·2 등)** ※ 이론 미출제, 실습 100% 출제 |
| **특징 및 대비** | • YOLO 및 컴퓨터 비전 핵심 원리, 모델 학습(Fine-tuning), 추론 코드 실습<br>• 다음 주 화요일 수업 시간에 교수님께서 **시험 예상 문제를 전체적으로 공지 및 설명** 해 주실 예정입니다. (공지 즉시 반영) |
| **대비 자료** | **[실무 프로젝트 1 (YOLO 기초)](./04-YOLO.md)** · **[실무 프로젝트 2 (YOLO 응용)](./06-YOLO-finetuning.md)** |

---

## 중간고사

> ✅ **2026-11-17(화) 중간고사 완료** (범위: 이론 7개 챕터 전체)

<details><summary>📋 지난 중간고사 범위 및 대비 자료 보기</summary>

| 항목 | 내용 |
|---|---|
| **시험일** | **2026-11-17(화)** 완료 |
| **범위** | **이론 전 범위 (Chapter 1 ~ Chapter 10 지식 표현 `p.21` 시맨틱 네트워크까지)** |
| **출제 유형** | 단답형 + 중요한 용어·개념을 설명하는 문제 |
| **대비 자료** | [중간고사 완벽 대비 — 필수 용어 사전 · 10대 핵심 비교표 · 실전 예상 35제](./midterm-review.md) |

</details>
