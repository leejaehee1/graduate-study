# 인공지능

인공지능 과목 학습 내용을 정리합니다. 교재 *Artificial Intelligence: A Modern Approach* (Russell & Norvig) 기반 **이론 강의** 와 YOLO를 이용한 **실무 프로젝트(실습)** 로 나뉩니다.

---

## 🎯 시험 안내 — 기말고사 (실습 100%)

> [!IMPORTANT] **기말고사 출제 방식 공지**
> 교수님 공지사항: **기말고사는 이론에서 배운 내용은 일절 출제되지 않고, 오직 실습(Computer Vision & YOLO)에서 배운 내용만 출제됩니다.**
> - **시험 일시**: **2026-12-15(화)**
> - **출제 범위**: **실습 전 범위 (실무 프로젝트 1·2 등)**
> - **시험 대비**: 다음 주 화요일 수업 시간에 교수님께서 **시험 예상 문제를 전체적으로 공지 및 설명** 해 주실 예정입니다. 공지 즉시 예상 문제를 반영하여 기말고사 대비 자료를 업데이트합니다.

| 구분 | 일정 | 출제 범위 | 시험 특징 및 준비 방향 | 관련 자료 |
|---|---|---|---|---|
| **기말고사 (실습)** | **🔥 2026-12-15 (화)** | **실습 전 범위 (실무 프로젝트)**<br>(이론 미출제, 실습 100%) | • YOLO 및 컴퓨터 비전 핵심 원리<br>• 모델 학습(Fine-tuning), 데이터셋(COCO8), 추론 코드<br>• 다음 주 화요일 공지되는 예상 문제 집중 대비 | **[실무 프로젝트 1](./04-YOLO.md)**<br>**[실무 프로젝트 2](./06-YOLO-finetuning.md)** |
| **중간고사 (이론)** | ✅ 2026-11-17 (화) 완료 | 이론 전 범위 (7개 단원) | 단답형 + 중요 용어·개념 설명 완료 | [중간고사 완벽 대비 노트](./midterm-review.md) |

---

## 📚 이론 강의 (Theory)

교재 *Artificial Intelligence: A Modern Approach* 기반의 이론 강의 노트 목록입니다.

| 장 | 주제 | 핵심 내용 | 원본 자료 |
|---|---|---|---|
| **[Chapter 1. 인공지능 개요](./01-introduction.md)** | AI 개요, Turing Test, Rational Agent, 역사 | AI의 4가지 접근, 튜링 테스트(6대 필수 능력), 합리적 에이전트 개념, AI 태동기~현대 발전사 | `AI-ch01.pdf` |
| **[Chapter 2. 지능형 에이전트](./02-intelligent-agents.md)** | 에이전트 구조, PEAS, 환경 6유형, 에이전트 4유형 | 에이전트 함수 vs 프로그램, 합리성 4요소, PEAS 모델, 환경의 6가지 특성, 4대 구조와 학습 에이전트 | `AI-ch02.pdf` |
| **[Chapter 3. 탐색](./03-search.md)** | 문제 정의, 무정보 탐색, 휴리스틱 탐색(A\*) | 문제 공식화 4요소, 탐색 평가 4기준, 무정보(BFS·UCS·DFS·DLS·IDS), 휴리스틱 탐색(Greedy·A\*) | `AI-ch03.pdf` |
| **[Chapter 7. 논리적 에이전트](./05-logical-agents.md)** | 지식 기반 에이전트, 웜푸스 세계, 명제 논리 | 지식 기반 에이전트(`Tell`/`Ask`), Wumpus World 모델, 논리적 함의($\models$)와 도출($\vdash$), 건전성과 완전성 | `AI-ch07.pdf` |
| **[Chapter 8. 일차 논리 (First-Order Logic)](./07-first-order-logic.md)** | FOL 문법, 한정사($\forall, \exists$), 상황 미적분 | 객체·관계·함수, 존재론적·인식론적 개입, 모델과 해석, DB 의미론(UNA·CWA·DC), 상황 미적분과 프레임 문제 | `AI-ch08.pdf` |
| **[제4장. 전문가 시스템 (Expert Systems)](./08-expert-systems.md)** | 규칙 기반 시스템, 순방향·역방향 추론, 충돌 해법 | 생성 규칙(`IF-THEN`), 장기 기억(규칙)과 단기 기억(사실), 순방향/역방향 추론 방식, 충돌 해법 3가지 | `제4장 전문가 시스템.pptx` |
| **[Chapter 10 (제5장). 지식 표현 (KR)](./09-knowledge-representation.md)** | 온톨로지, 범주 실체화, 사건 미적분, 시맨틱 망 | 온톨로지 공학, 범주와 실체화(Reification), `Disjoint`·`PartOf`, 사건 미적분(6대 술어), 시간 구간, 시맨틱 네트워크 | `제05장 지식표현(강의)-변경.key` |
| **[📋 중간고사 대비 총정리](./midterm-review.md)** | **전 범위 단답형 필수 용어 · 10대 핵심 비교표** | **7개 전 단원 필수 핵심 용어 사전 및 실전 예상 35제 총망라** | **시험 대비 요약본** |

---

## 🛠️ 실무 프로젝트 (실습 · 기말고사 출제 범위)

기말고사 시험 범위에 해당하는 YOLO 기반 실무 프로젝트 실습 노트입니다.

| 회차 | 주제 | 핵심 실습 내용 | 학습 날짜 |
|---|---|---|---|
| **[실무 프로젝트 1. Computer Vision과 Object Detection](./04-YOLO.md)** | CNN·풀링, YOLO 구조, IoU·mAP | • 합성곱(CNN)과 풀링(Pooling) 원리<br>• YOLO 1-Stage Detector 구조와 특징<br>• Bounding Box, IoU(교집합/합집합), Precision·Recall·mAP<br>• 사전 학습된 YOLO 모델을 활용한 객체 탐지 실습 | 2026-09-21 |
| **[실무 프로젝트 2. YOLO 학습(Fine-tuning)과 응용](./06-YOLO-finetuning.md)** | 데이터셋 구조, COCO8 학습, 추론 | • YOLO 데이터셋 디렉터리 구조 및 `data.yaml` 설정<br>• COCO8 미니 데이터셋 전이 학습(Transfer Learning)<br>• 이미지·동영상·웹캠 실시간 객체 탐지 추론 실습<br>• 하이퍼파라미터(`epochs`, `imgsz`, `batch`) 설정 | 2026-10-13 |
