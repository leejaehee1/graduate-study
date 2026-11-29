# Chapter 11. 머신러닝 기초 (Introduction to Machine Learning)

> **인공지능 강의 정리 노트 (11월 24일 수업 내용)**  
> **교재/자료**: Tom Mitchell, *Machine Learning* (McGraw-Hill, 1997) Chapter 1 Introduction 슬라이드 (1~21쪽)  
> 📝 **수업 핵심 강조 (`p.20` 필기)**: **"머신러닝은 4단계를 통해서 가중치(Weight)의 최적을 찾는 과정이다. 규칙·패턴이나 논리를 사람이 일일이 찾는 것이 아니다."**  
> 이전 장: [Chapter 10. 지식 표현](./09-knowledge-representation.md) · 실습 연계: [실무 프로젝트 1. Computer Vision & YOLO](./04-YOLO.md)

---

## 📌 목차

1. [머신러닝의 등장 배경과 3대 틈새 영역 (Why Machine Learning?)](#_1-머신러닝의-등장-배경과-3대-틈새-영역-why-machine-learning-p-1-p-10)
2. [잘 정의된 학습 문제 (Well-Defined Learning Problem) — TPE 정의](#_2-잘-정의된-학습-문제-well-defined-learning-problem-—-tpe-정의-p-11)
3. [체커 게임 학습 시스템 설계 4단계 (Design Choices)](#_3-체커-게임-학습-시스템-설계-4단계-design-choices-p-12-p-20-★★★-핵심)
   - [1단계: 훈련 경험 유형 결정 (Determine Type of Training Experience)](#_3-1-1단계-훈련-경험-유형-결정-determine-type-of-training-experience-p-13)
   - [2단계: 타깃 함수 선정 (Determine Target Function)](#_3-2-2단계-타깃-함수-선정-determine-target-function-p-14-p-15)
   - [3단계: 가설 표현 방식(모델) 결정 (Determine Representation)](#_3-3-3단계-가설-표현-방식-모델-결정-determine-representation-p-16-p-17)
   - [4단계: 학습 알고리즘 결정 (Determine Learning Algorithm — LMS 규칙)](#_3-4-4단계-학습-알고리즘-결정-determine-learning-algorithm-—-lms-규칙-p-18-p-20)
4. [머신러닝의 주요 연구 쟁점 (Some Issues in Machine Learning)](#_4-머신러닝의-주요-연구-쟁점-some-issues-in-machine-learning-p-21)
5. [한눈에 정리하는 핵심 요약 & 자가 점검 퀴즈](#_5-한눈에-정리하는-핵심-요약-자가-점검-퀴즈)

---

## 1. 머신러닝의 등장 배경과 3대 틈새 영역 (Why Machine Learning? `p.1`~`p.10`)

### 1.1 머신러닝이 급부상한 4대 동인 (`p.2`)
1. **알고리즘 및 이론의 발전 (Recent progress in algorithms and theory)**: 신경망, 결정 트리, 베이즈 학습, 경사 하강법 등 수학적 기반 정립
2. **온라인 데이터의 폭증 (Growing flood of online data)**: 인터넷과 센서 보급으로 방대한 디지털 데이터 축적 (빅데이터)
3. **가용 컴퓨팅 파워의 향상 (Computational power is available)**: 대규모 행렬 연산과 복잡한 반복 학습을 처리할 수 있는 하드웨어(CPU/GPU) 보급
4. **신흥 산업의 형성 (Budding industry)**: 전자상거래, 의료, 금융 등에서 데이터 기반 자동화 수요 급증

---

### 1.2 머신러닝이 필수적인 3대 틈새 영역 (Three Niches, `p.2`)

전통적인 프로그래밍 방식(사람이 규칙을 직접 코딩)으로는 해결하기 어렵고, 머신러닝이 가장 강력한 위력을 발휘하는 **3가지 핵심 영역** 입니다:

```mermaid
flowchart TD
    ML["기계학습 (Machine Learning) 필수 영역"]
    N1["1. 데이터 마이닝 (Data Mining)<br>과거 방대한 데이터로부터 숨겨진 지식 발견"]
    N2["2. 수작업 코딩 불가 소프트웨어<br>규칙을 명시적으로 서술하기 너무 복잡한 작업"]
    N3["3. 사용자 맞춤형 자가 적응 프로그램<br>개별 사용자의 성향·관심사에 맞추어 진화"]
    
    ML --> N1
    ML --> N2
    ML --> N3
```

#### ① 데이터 마이닝 (Data Mining): 과거 데이터 $\rightarrow$ 의사결정 개선 (`p.3`~`p.6`)
* **의료 지식 추출 (Medical Diagnosis)**:
  * 9,714명의 산모 임신·출산 기록(산모당 215개 특징 피처) 분석
  * 데이터로부터 규칙 도출:
    $$\text{IF (과거 질식분만 경험 없음) AND (임신 중기 초음파 이상) AND (입원 시 태위 이상)}$$
    $$\text{THEN (응급 제왕절개 확률 = 0.6)}$$
* **신용 위험도 분석 (Credit Risk Analysis, `p.5`)**:
  * 고객의 연체 계좌 수, 대출 잔액, 연체 주기, 소득 등을 바탕으로 신용카드 발급 여부(`Profitable customer?`) 자동 승인/거절 룰 학습
* **고객 구매 행동 및 이탈 방지 (Customer purchase & retention, `p.6`)**:
  * 고객의 하드웨어/소프트웨어 보유 현황으로 차기 소프트웨어 구매 예측
  * 예금 잔액 추이 등을 바탕으로 고객 이탈 사전 감지

#### ② 사람이 손으로 직접 프로그래밍할 수 없는 작업 (`p.7`)
* **자율주행 자동차 (ALVINN, Autonomous Land Vehicle in a Neural Network)**:
  * 카네기멜론 대학교(CMU)의 Pomerleau가 개발한 자율주행 차량
  * $30 \times 32$ 해상도의 전방 센서/카메라 입력을 입력층(960개 유닛)으로 받고, 4개 은닉 유닛(Hidden Units)을 거쳐 30개 조향 각도(Sharp Left $\sim$ Straight Ahead $\sim$ Sharp Right)를 출력하는 3층 인공신경망 구성
  * 고속도로에서 **70 mph (약 112 km/h)** 로 성공적인 자율주행 달성

![ALVINN 자율주행 신경망 구조](./AI-10-images/ch10-alvinn-driving.png)

#### ③ 사용자 맞춤형 자가 적응 프로그램 (Self customizing programs, `p.8`)
* 개별 사용자가 글을 읽고 평점/선호도를 매길 때마다 이를 실시간 학습하여 개인화된 콘텐츠를 추천하는 뉴스 리더 시스템 (예: WiseWire)

---

### 1.3 머신러닝의 지향점과 관련 학문 분야 (`p.9`~`p.10`)
* **현재 (빙산의 일각)**: 정형 데이터베이스(DB) 기반의 1세대 알고리즘(신경망, 결정 트리, 회귀 등)
* **미래 (엄청난 파급력)**:
  * 복합 미디어(텍스트, 이미지, 오디오, 비디오) 전반에 걸친 통합 학습
  * 능동적 실험(Active experimentation)을 통한 학습
  * 단순 예측을 넘어선 **의사결정(Decisions) 학습**
  * 평생 누적 학습 (Lifelong learning)
* **관련 학문 (Relevant Disciplines)**: 인공지능, 통계학, 베이지안 방법론, 제어 이론, 정보 이론, 계산 복잡도 이론, 신경생물학, 인지심리학 등

---

## 2. 잘 정의된 학습 문제 (Well-Defined Learning Problem) — TPE 정의 (`p.11`)

> **톰 미첼(Tom Mitchell, 1997)의 기계학습 공식 정의**:  
> "A computer program is said to **learn** from experience $E$ with respect to some class of tasks $T$ and performance measure $P$, if its performance at tasks in $T$, as measured by $P$, **improves with experience $E$**."

![TPE 학습 문제 정의 슬라이드](./AI-10-images/ch10-tpe-learning-definition.png)

### 2.1 TPE 3요소 (수업 필기 핵심)
📝 **수업 필기**: **"특정 태스크(T)를 경험(E: 지식, 데이터)을 통해 발전시킨다. 머신러닝 문제는 TPE로 정의된다."**

| 기호 | 요소 | 의미 | 설명 |
| :---: | :--- | :--- | :--- |
| **$T$** | **Task (작업 / 대상)** | 시스템이 수행해야 할 목표 작업 | 컴퓨터가 처리해야 할 행동이나 문제 자체 |
| **$P$** | **Performance measure (성능 척도)** | 작업 수행 능력을 정량적으로 평가하는 기준 | 학습 전후로 얼마나 나아졌는지 측정하는 지표 (승률, 정확도, 오차율 등) |
| **$E$** | **Experience (경험 / 데이터)** | 시스템이 실력을 개선하기 위해 축적하는 경험 | 학습 데이터, 과거 전적, 시뮬레이션 자가 대국 기회 등 |

### 2.2 체커(Checkers) 게임에서의 TPE 구체화
* **$T$ (대상 / 작업)**: 체커 게임 두기 (`Play checkers`)
* **$P$ (성능)**: 세계 토너먼트 경기 승률 (`% of games won in world tournament`)
* **$E$ (경험)**: 자신과의 대국 기회 (`opportunity to play against self` — 셀프 플레이)

---

## 3. 체커 게임 학습 시스템 설계 4단계 (Design Choices, `p.12`~`p.20`) ★★★ 핵심

체커 게임을 플레이하는 프로그램을 머신러닝으로 구축할 때 거쳐야 하는 **4가지 핵심 설계 단계** 입니다.

> 📝 **수업 핵심 필기 (`p.20`)**:  
> **"4단계를 통해서 weight(가중치)의 최적을 찾는다. 패턴이나 논리를 사람이 찾는 것이 아니다."**

```mermaid
flowchart TD
    Step1["<b>1단계. 훈련 경험의 유형 결정</b><br>(Determine Type of Training Experience)<br>전문가 대국 vs 셀프 대국 vs 정답 수 테이블"]
    Step2["<b>2단계. 타깃 함수 선정</b><br>(Determine Target Function)<br>다음 수 선택 함수 vs 보드 상태 가치 평가 함수 V: Board → ℝ"]
    Step3["<b>3단계. 가설 표현 방식(모델) 결정</b><br>(Determine Representation of Learned Function)<br>규칙? 신경망? 6대 특징 기반 선형 함수 V-hat(b)"]
    Step4["<b>4단계. 학습 알고리즘 결정</b><br>(Determine Learning Algorithm)<br>경사 하강법 기반 LMS 가중치 갱신 규칙 (w ← w + c·f·error)"]
    Final["<b>최적 가중치(w0~w6) 획득 및 설계 완성</b><br>최적의 가치 평가 모델 완성"]

    Step1 --> Step2 --> Step3 --> Step4 --> Final
```

---

### 3.1 1단계: 훈련 경험 유형 결정 (Determine Type of Training Experience, `p.13`)

📝 **수업 필기**: **"1단계는 유형을 나눈다. 타입을 정하고, 전문가와의 대국인지 셀프인지 결정."**

1. **직접 피드백 vs 간접 피드백 (Direct or indirect?)**:
   * **직접(Direct)**: 보드의 각 상태마다 "이 상황에서는 이 수가 최선이다"라는 개별 정답 수(Move)를 교사가 알려줌 (데이터 구축 비용 큼)
   * **간접(Indirect)**: 게임이 끝난 후 최종적으로 이겼는지(Win) 졌는지(Loss) 결과만 주어짐 (어느 수가 결정적인지 파악하는 **신용 할당 문제(Credit Assignment Problem)** 가 발생)
2. **교사의 유무 (Teacher or not?)**:
   * 지도자(스승)가 있어서 최선의 수를 지도해 주는가, 아니면 학습자 혼자 자가 플레이(Self-play)를 통해 스스로 배우는가?
3. **훈련 경험의 대표성 문제 (Key Issue)**:
   * **"Is training experience representative of performance goal?"**
   * 훈련 때 겪은 대국 경험이 실제 토너먼트(최종 성능 평가 환경)의 상대방 패턴을 충분히 대표할 수 있는가? 만약 자가 대국만 편향되게 학습하면 실전에서 새로운 전술에 취약해질 수 있습니다.

---

### 3.2 2단계: 타깃 함수 선정 (Determine Target Function, `p.14`~`p.15`)

📝 **수업 필기**: **"타깃을 정하고"**

학습기가 실제로 학습해야 할 수학적 함수(Target Function)를 무엇으로 둘 것인가의 문제입니다:

1. **후보 1: $ChooseMove: Board \to Move$**
   * 현재 보드 상태를 입력받아 둘 수를 직접 출력하는 함수
   * *단점:* 매우 복잡하여 직접 학습하기 어려움
2. **후보 2: $V: Board \to \mathbb{R}$ (선택!)**
   * 임의의 보드 상태 $b$를 입력받아 그 보드가 나에게 얼마나 유리한지 점수(실수값)로 환산하는 **가치 평가 함수**
   * 보드 평가 점수를 매길 수 있으면, 다음 둘 수 있는 합법적인 수들 중에서 **가장 높은 $V(b)$를 갖는 보드 상태로 이동** 하면 되므로 최적의 수를 자연스럽게 고를 수 있습니다!

#### 이상적인 타깃 함수 $V(b)$의 정의 (`p.15`)
* 만약 $b$가 **승리(Won)** 한 최종 보드 상태이면 $\rightarrow$ **$V(b) = +100$**
* 만약 $b$가 **패배(Lost)** 한 최종 보드 상태이면 $\rightarrow$ **$V(b) = -100$**
* 만약 $b$가 **무승부(Drawn)** 로 끝난 최종 보드 상태이면 $\rightarrow$ **$V(b) = 0$**
* 만약 $b$가 게임 진행 중인 중간 상태이면:
  $$V(b) = V(b')$$
  (여기서 $b'$는 $b$ 상태에서 시작하여 양 플레이어가 끝까지 최적으로 대국했을 때 도달하는 최선의 최종 보드 상태)

> ⚠️ **중요 한계점**:  
> **"This gives correct values, but is not operational"**  
> (이 정의는 수학적으로 완벽하지만, 게임 끝까지 모든 경우의 수를 완전 탐색해야 하므로 **실제 연산이 불가능** 합니다. 따라서 우리는 $V$를 효율적으로 근사(Approximate)하는 함수 **$\hat{V}(b)$** 를 학습해야 합니다!)

---

### 3.3 3단계: 가설 표현 방식(모델) 결정 (Determine Representation, `p.16`~`p.17`)

📝 **수업 필기**: **"모델을 정한다. 모델이 뭐냐? decision tree냐? 너무 복잡하면 오버헤드 발생, 너무 단순하면 답을 못 구한다."**

함수 $\hat{V}(b)$를 표현할 수 있는 모델 구조(표현 가설 공간)를 정해야 합니다:
* 규칙들의 모음 (Collection of rules)
* 인공신경망 (Artificial Neural Network)
* **보드 피처들의 선형 함수 (Linear function of board features) — 채택!**

#### 6대 보드 특징(Features) 기반 선형 가설 모델 (`p.17`)

$$\hat{V}(b) = w_0 + w_1 \cdot bp(b) + w_2 \cdot rp(b) + w_3 \cdot bk(b) + w_4 \cdot rk(b) + w_5 \cdot bt(b) + w_6 \cdot rt(b)$$

| 피처 기호 | 의미 | 기대 가중치 부호 (내 말이 흑색일 때) |
| :---: | :--- | :---: |
| **$w_0$** | 기본 편향 (상수항) | - |
| **$bp(b)$** | 보드 위 **흑색 말(Black Pieces)** 의 개수 | 양수 ($w_1 > 0$) |
| **$rp(b)$** | 보드 위 **적색 말(Red Pieces)** 의 개수 | 음수 ($w_2 < 0$) |
| **$bk(b)$** | 보드 위 **흑색 킹(Black Kings)** 의 개수 | 큰 양수 ($w_3 \gg 0$) |
| **$rk(b)$** | 보드 위 **적색 킹(Red Kings)** 의 개수 | 큰 음수 ($w_4 \ll 0$) |
| **$bt(b)$** | 흑색에게 위협받고 있는 적색 말의 개수 (다음 턴에 잡힐 수 있는 적의 말) | 양수 ($w_5 > 0$) |
| **$rt(b)$** | 적색에게 위협받고 있는 흑색 말의 개수 (다음 턴에 잡힐 위험이 있는 내 말) | 음수 ($w_6 < 0$) |

* **표현력과 학습 효율의 트레이드오프 (Trade-off)**:
  * 모델이 너무 복잡하면(고차 다항식, 복잡한 트리) $\rightarrow$ 계산 오버헤드가 급증하고 과대적합 발생
  * 모델이 너무 단순하면(소수 피처 선형 함수) $\rightarrow$ 체커의 미묘한 전술적 가치를 충분히 표현하지 못함

---

### 3.4 4단계: 학습 알고리즘 결정 (Determine Learning Algorithm — LMS 규칙, `p.18`~`p.20`)

📝 **수업 필기**: **"알고리즘은 뭐냐? gradient descent(경사 하강법)가 유명. 4단계를 통해서 weight(가중치 $w_0 \sim w_6$)의 최적을 찾는다. 패턴이나 논리를 찾는 것이 아니다."**

#### ① 훈련 레이블 $V_{train}(b)$ 추정하기 (`p.18`)
게임 중간 상태 $b$의 참값 $V(b)$를 알 수 없으므로, **현재 상태 $b$의 다음 상태($Successor(b)$)의 가치 평가값을 이용해 현재 상태의 훈련 레이블을 추정** 합니다:
$$V_{train}(b) \leftarrow \hat{V}(Successor(b))$$
(※ 이는 후일 강화학습의 핵심인 **TD(Temporal Difference, 시간차 학습)** 의 모태가 됩니다!)

#### ② LMS(Least Mean Squares) 가중치 갱신 규칙 (`p.19`)
훈련 예제 보드 $b$를 무작위로 선택한 후 반복 수행합니다:

1. **오차(Error) 계산**:
   $$error(b) = V_{train}(b) - \hat{V}(b)$$
   (예측치 $\hat{V}(b)$가 목표치 $V_{train}(b)$와 얼마나 차이나는가?)
2. **각 보드 피처 $f_i$에 대해 가중치 $w_i$ 업데이트**:
   $$w_i \leftarrow w_i + c \cdot f_i \cdot error(b)$$
   * $c$: **학습률(Learning Rate)** 역할을 하는 작은 상수 (예: $0.1$). 학습 속도 조절
   * 만약 $error(b) > 0$ (과소평가): 활성화된 피처($f_i > 0$)의 가중치 $w_i$를 증가시킴
   * 만약 $error(b) < 0$ (과대평가): 활성화된 피처의 가중치 $w_i$를 감소시킴

![LMS 가중치 업데이트 규칙 슬라이드](./AI-10-images/ch10-lms-tuning-rule.png)

---

### 3.5 설계 선택의 전체 요약 구조도 (`p.20`)

![체커 학습 시스템 설계 선택 트리 (Design Choices)](./AI-10-images/ch10-design-choices-notes.png)

```
[1단계: 훈련 경험 결정] ──> Games against self (자가 대국)
          │
[2단계: 타깃 함수 결정]   ──> Board → Value (V: 보드 평가 실수값)
          │
[3단계: 가설 모델 결정]   ──> Linear function of six features (6대 피처 선형 함수)
          │
[4단계: 학습 알고리즘]    ──> Gradient descent / LMS weight update rule
          │
[설계 완성 (Completed Design)] ──> 최적의 가중치(Weights) 획득!
```

---

## 4. 머신러닝의 주요 연구 쟁점 (Some Issues in Machine Learning, `p.21`)

📝 **수업 필기**: **"근사화(Approximation)"**

머신러닝을 공부하고 적용할 때 던져야 할 핵심적인 근본 질문들입니다:

1. **함수 근사화 능력 (Function Approximation)**:
   * 어떤 알고리즘이 미지의 목표 함수를 잘 근사할 수 있는가? (언제, 어떤 조건에서?)
2. **훈련 데이터 양의 영향 (Sample Complexity)**:
   * 훈련 예제(Training examples)의 개수가 정확도에 얼마나 결정적인 영향을 미치는가?
3. **가설 표현의 복잡도 (Hypothesis Complexity & Overfitting)**:
   * 가설 모델이 복잡해질수록 데이터 적합도는 높아지지만, 새로운 데이터에 대한 일반화 능력은 어떻게 변하는가?
4. **노이즈의 영향 (Noisy Data)**:
   * 데이터에 오류나 노이즈가 섞여 있을 때 학습 알고리즘의 정확도는 얼마나 견고한가?
5. **학습 가능성의 이론적 한계 (Theoretical Limits of Learnability)**:
   * 수학적으로 컴퓨터가 다항 시간 내에 학습할 수 있는 문제의 한계는 어디까지인가? (PAC 학습 이론 등)
6. **사전 지식의 활용 (Prior Knowledge)**:
   * 학습자의 사전 지식(Domain Knowledge)이 새로운 데이터 학습에 어떻게 도움을 줄 수 있는가?

---

## 5. 한눈에 정리하는 핵심 요약 & 자가 점검 퀴즈

### 5.1 핵심 요약 비교표

| 설계 단계 | 체커(Checkers) 게임 선택 사항 | 핵심 개념 및 이유 |
|---|---|---|
| **학습 문제 정의** | $T$: 체커 두기, $P$: 승률, $E$: 자가 대국 | **TPE 3요소** 로 학습 문제를 엄밀히 정식화 |
| **1단계: 훈련 경험** | 자가 대국 (`Games against self`), 간접 피드백 | 교사 없이 스스로 대국하며 게임 종료 승패로부터 학습 |
| **2단계: 타깃 함수** | 보드 가치 평가 함수 ($V: Board \to \mathbb{R}$) | 수 선택($ChooseMove$)보다 보드 평가($V$)가 학습 용이 |
| **3단계: 가설 표현** | 6개 피처 기반 선형 결합 ($\hat{V}(b) = \sum w_i f_i$) | 말 수, 킹 수, 위협받는 말 수로 계산 효율과 표현력 절충 |
| **4단계: 학습 알고리즘** | LMS 가중치 갱신 (경사 하강법) | $w_i \leftarrow w_i + c \cdot f_i \cdot error(b)$ 로 **최적 가중치 탐색** |
| **교수님 강조 결론** | **Weight의 최적을 찾는 과정** | 머신러닝은 **규칙/패턴/논리를 사람이 짜는 것이 아니라 수치적 최적화로 가중치를 갱신** 하는 기법 |

---

### 5.2 자가 점검 퀴즈 (단답형 / 개념 확인)

<details><summary><b>Q1. 톰 미첼(Tom Mitchell)이 제시한 '잘 정의된 기계학습 문제'의 3대 필수 요소를 쓰시오.</b></summary>

**정답: $T$ (Task, 작업), $P$ (Performance measure, 성능 척도), $E$ (Experience, 훈련 경험)**  
(어떤 프로그램이 작업 $T$를 수행할 때, 성능 측정 기준 $P$로 평가한 성능이 경험 $E$를 통해 향상된다면 그 프로그램은 학습한다고 정의함)
</details>

<details><summary><b>Q2. 체커 게임에서 보드 평가의 이상적인 타깃 함수 $V(b)$를 정의할 수 있음에도 불구하고, 실제로는 이를 직접 쓰지 못하고 근사 함수 $\hat{V}(b)$를 학습해야 하는 이유는 무엇인가?</b></summary>

**정답: 연산이 불가능하기 때문 (Not operational)**  
(진행 중인 보드 상태의 참값 $V(b)$를 구하려면 게임이 끝날 때까지 모든 가능한 수의 최적 경로를 끝까지 탐색해야 하는데, 체커의 방대한 경우의 수로 인해 현실적인 시간 내에 계산할 수 없기 때문입니다.)
</details>

<details><summary><b>Q3. 체커 게임의 선형 가설 함수 $\hat{V}(b) = w_0 + w_1 bp(b) + w_2 rp(b) + \dots$ 에서, 학습자가 흑색(Black)일 때 적색 말의 수 $rp(b)$에 곱해지는 가중치 $w_2$의 부호는 일반적으로 양수여야 하는가, 음수여야 하는가?</b></summary>

**정답: 음수 ($w_2 < 0$)**  
(적색 말의 수가 많을수록 상대방에게 유리하고 흑색인 나에게는 불리하므로, 보드 평가 점수를 깎아내리기 위해 가중치는 음수 값을 가져야 합니다.)
</details>

<details><summary><b>Q4. LMS(Least Mean Squares) 알고리즘에서 가중치 갱신 공식 $w_i \leftarrow w_i + c \cdot f_i \cdot error(b)$ 에 포함된 상수 $c$의 역할과 명칭은 무엇인가?</b></summary>

**정답: 학습률 (Learning Rate)**  
(가중치가 한 번에 너무 급격하게 변하지 않도록 학습 속도를 조절하고 수렴을 안정화하는 완충 역할을 합니다.)
</details>

<details><summary><b>Q5. 교수님께서 슬라이드 20쪽에서 강조하신 머신러닝의 본질(목적)은 무엇을 찾는 것이라고 하셨는가?</b></summary>

**정답: 가중치(Weight)의 최적을 찾는 것**  
(머신러닝은 사람이 논리 규칙이나 고정된 패턴을 일일이 정의하는 것이 아니라, 데이터를 통해 목적 함수를 최적화하는 파라미터(가중치)의 최적값을 찾는 과정입니다.)
</details>
