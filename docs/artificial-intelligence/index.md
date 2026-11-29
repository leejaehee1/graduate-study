# 인공지능

인공지능 과목 학습 내용을 정리합니다. 교재 *Artificial Intelligence: A Modern Approach* (Russell & Norvig) 기반 **이론** 과 YOLO를 이용한 **실무 프로젝트(실습)** 로 나뉩니다.

---

## 🎯 다가오는 시험 안내 — 기말고사 (실습 100%)

> [!IMPORTANT] **기말고사 출제 방식 공지**
> 교수님 공지사항: **기말고사는 이론에서 배운 내용은 일절 출제되지 않고, 오직 실습(Computer Vision & YOLO)에서 배운 내용만 출제됩니다.**
> - **시험 일시**: **2026-12-15(화)**
> - **출제 범위**: **실습 전 범위 (실무 프로젝트 1·2 등)**
> - **시험 대비**: 다음 주 화요일 수업 시간에 교수님께서 **시험 예상 문제를 전체적으로 공지 및 설명** 해 주실 예정입니다. 공지 즉시 예상 문제를 반영하여 기말고사 대비 자료를 업데이트합니다.

| 구분 | 일정 | 출제 범위 | 시험 특징 및 준비 방향 | 핵심 실습 자료 |
|---|---|---|---|---|
| **기말고사 (실습)** | **🔥 2026-12-15 (화)** | **실습 전 범위 (실무 프로젝트)**<br>(이론 미출제, 실습 100%) | • YOLO 및 컴퓨터 비전 핵심 원리<br>• 모델 학습(Fine-tuning), 데이터셋(COCO8), 추론 코드<br>• 다음 주 화요일 공지되는 예상 문제 집중 대비 | **[실무 프로젝트 1 (YOLO 기초)](./04-YOLO.md)**<br>**[실무 프로젝트 2 (YOLO 응용)](./06-YOLO-finetuning.md)** |
| **중간고사 (이론)** | ✅ 2026-11-17 (화) 완료 | 이론 전 범위 (7개 단원) | 단답형 + 중요 용어·개념 설명 완료 | [중간고사 완벽 대비 아카이브](./midterm-review.md) |

---

## 🛠️ 실무 프로젝트 (실습 · 기말고사 출제 범위)

기말고사 시험 범위에 해당하는 YOLO 기반 실무 프로젝트 실습 노트입니다.

| 회차 | 주제 | 핵심 내용 | 학습 날짜 |
|---|---|---|---|
| **[실무 프로젝트 1. Computer Vision과 Object Detection](./04-YOLO.md)** | CNN·풀링, YOLO 아키텍처, IoU·mAP | • 합성곱(CNN)과 풀링(Pooling) 원리<br>• YOLO 1-Stage Detector 구조와 특징<br>• Bounding Box, IoU(교집합/합집합), Precision·Recall·mAP<br>• 사전 학습된 YOLO 모델을 활용한 객체 탐지 실습 | 2026-09-21 |
| **[실무 프로젝트 2. YOLO 학습(Fine-tuning)과 응용](./06-YOLO-finetuning.md)** | 데이터셋 구조, COCO8 학습, 추론 | • YOLO 데이터셋 디렉터리 구조 및 `data.yaml` 설정<br>• COCO8 미니 데이터셋 전이 학습(Transfer Learning)<br>• 이미지·동영상·웹캠 실시간 객체 탐지 추론 실습<br>• 하이퍼파라미터(`epochs`, `imgsz`, `batch`) 설정 | 2026-10-13 |

---

## 📚 이론 (중간고사 완료 아카이브)

<details><summary><b>📖 지난 중간고사 이론 강의 노트 펼쳐보기 (클릭)</b></summary>

| 장 | 주제 | 원본 |
|---|---|---|
| [Chapter 1. 인공지능 개요](./01-introduction.md) | AI의 네 가지 접근, Turing Test(6대 능력), Rational Agent, 역사 | `AI-ch01.pdf` |
| [Chapter 2. 지능형 에이전트](./02-intelligent-agents.md) | 에이전트 함수 vs 프로그램, 합리성 4요소, PEAS, 환경 6유형, 에이전트 4구조·학습 에이전트 | `AI-ch02.pdf` |
| [Chapter 3. 탐색](./03-search.md) | 문제 정의 4요소, 평가 4기준, 무정보 탐색(BFS·UCS·DFS·DLS·IDS), 휴리스틱 탐색(Greedy·A\*) | `AI-ch03.pdf` |
| [Chapter 7. 논리적 에이전트](./05-logical-agents.md) | 지식 기반 에이전트(`Tell`/`Ask`), 웜푸스 세계, 명제 논리, 함의($\models$)·도출($\vdash$), 건전성·완전성 | `AI-ch07.pdf` |
| [Chapter 8. 일차 논리 (First-Order Logic)](./07-first-order-logic.md) | 객체·관계·함수, 존재론적·인식론적 개입, 모델과 해석, 한정사($\forall, \exists$), DB 의미론(UNA·CWA·DC), 상황 미적분·프레임 문제 | `AI-ch08.pdf` |
| [제4장. 전문가 시스템 (Expert Systems)](./08-expert-systems.md) | 생성 규칙(`IF-THEN`), 장기 기억(규칙)·단기 기억(사실), 순방향·역방향 추론, 충돌 해법 3가지 | `제4장 전문가 시스템.pptx` |
| [Chapter 10 (제5장). 지식 표현 (Knowledge Representation)](./09-knowledge-representation.md) | 온톨로지(어휘·이론), 범주와 실체화(Reification), `Disjoint`·`Partition`, `PartOf`·`Bunch`, 사건 미적분(6대 술어), 시간 구간·유동체, 시맨틱 네트워크(`p.21`까지) | `제05장 지식표현(강의)-변경.key` |
| **[📋 중간고사 대비 총정리](./midterm-review.md)** | **전 범위 단답형 필수 용어 사전 · 10대 핵심 비교표 · 단답/개념 설명 실전 예상 35제** | **시험 대비 요약본** |

</details>
