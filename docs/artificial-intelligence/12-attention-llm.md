# 실무 프로젝트 4. Attention & LLM — Self-Attention 원리와 Custom LLM 실습

> **인공지능 실무 프로젝트 정리 노트 (2026년 12월 1일 화요일 실습 내용)**  
> 이전 실습: [실무 프로젝트 3. NLP 기초 — 토큰화, 임베딩과 BERT Attention 분석](./11-nlp-basics.md)

---

## 📌 목차

1. [Attention 히트맵 상세 해석](#_1-attention-히트맵-상세-해석)
2. [Self-Attention 계산 (Scaled Dot-Product Attention)](#_2-self-attention-계산-scaled-dot-product-attention)
3. [Self-Attention Output 가중치 계산 예제](#_3-self-attention-output-가중치-계산-예제)
4. [LLM으로의 진화: BERT vs GPT](#_4-llm으로의-진화-bert-vs-gpt)
5. [Causal Attention (인과적 어텐션)](#_5-causal-attention-인과적-어텐션)
6. [LLM 활용 및 커스터마이징 4가지 방법](#_6-llm-활용-및-커스터마이징-4가지-방법)
7. [실습 ① Pre-trained LLM 모델 불러오기 (Qwen2.5)](#_7-실습-1-pre-trained-llm-모델-불러오기-qwen25)
8. [실습 ② 답변 생성 함수 구현 (`generate_answer`)](#_8-실습-2-답변-생성-함수-구현-generate_answer)
9. [실습 ③ Prompt Engineering으로 Custom LLM 만들기](#_9-실습-3-prompt-engineering으로-custom-llm-만들기)
10. [핵심 요약](#_10-핵심-요약)
11. [셀프 체크 퀴즈](#_11-셀프-체크-퀴즈)

> 📝 표기: **[보충]** 이 붙은 내용은 슬라이드에 없지만 이해를 돕기 위해 추가한 설명이다.

### 이 강의의 흐름

```text
Attention 히트맵 해석 ──▶ Scaled Dot-Product Attention 수식 & 손계산 ──▶ BERT vs GPT · Causal Attention ──▶ LLM 4대 활용 기법 ──▶ Qwen2.5 Prompt Engineering 실습
```

---

## 1. Attention 히트맵 상세 해석

지난 [실무 프로젝트 3](./11-nlp-basics.md)에서 뽑아본 BERT Attention 히트맵을 수식과 구조 관점에서 자세히 들여다보자.

![Attention 상세 히트맵 (Query vs Key)](./AI-12-images/attention-heatmap-detail.png)

### 히트맵의 4가지 핵심 규칙

1. **Query (세로축)와 Key (가로축)**:
   - **Query**: 현재 문맥을 파악하려는 **기준 토큰** (예: `맛`)
   - **Key**: 기준 토큰이 참고할 **대상 토큰들** (예: `먹`, 두 번째 `맛`, `사`, `##과` 등)
2. **각 행(Row)의 합은 항상 `1`**:
   - Softmax 함수를 거쳤기 때문에 한 Query 토큰이 문장 전체 Key 토큰에 분배하는 가중치 총합은 `1.0` 이다.
3. **각 셀은 Attention 가중치(Weight)**:
   - **색이 진할수록 높은 가중치** 를 나타낸다.
4. **문맥 관계 파악**:
   - 예시에서 Query가 첫 번째 **`맛`** 일 때, 다른 단어들 중 **`먹`** 의 가중치가 **`0.21`** 로 매우 높게 나타난다 (두 번째 `맛` 도 `0.22`).
   - 이처럼 높은 가중치를 부여함으로써 Attention은 단어 간 **문맥 관계** 를 파악한다.

---

## 2. Self-Attention 계산 (Scaled Dot-Product Attention)

> 출처 논문: Vaswani et al. (2017), *Attention Is All You Need*

![Scaled Dot-Product Attention 정의 및 수식 (논문 3.2.1절)](./AI-12-images/scaled-dot-product-formula.png)

$$
\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

### 단계별 구조와 역할

![Scaled Dot-Product Attention 구조도](./AI-12-images/scaled-dot-product-diagram.png)

| 단계 | 연산 | 의미와 역할 |
|---|---|---|
| **① 유사도 계산 (MatMul)** | $QK^T$ | **Query($Q$)와 Key($K$) 간의 내적(유사도)** 계산. 두 벡터가 비슷할수록 값이 커진다. |
| **② 스케일링 (Scale)** | $\div \sqrt{d_k}$ | $d_k$ (Key 벡터의 차원)가 커질수록 내적 값이 지나치게 커져 Softmax 기울기가 소실되는 것을 막기 위해 **정규화(Normalize)** 한다 ("너무 큰 값이 많은 영향을 끼치지 않도록"). |
| **③ 마스킹 (Mask, 선택)** | `Mask (opt.)` | Decoder(GPT 등)에서 **미래 토큰을 보지 못하도록** $-\infty$ 로 가리는 단계 (5절 Causal Attention 참고). |
| **④ 확률 변환 (SoftMax)** | $\text{softmax}(\cdot)$ | 각 행의 점수를 **합이 `1` 인 가중치(Attention Weight)** 로 변환한다. |
| **⑤ 가중합 (MatMul)** | $\times V$ | 구한 Attention Weight를 **Value($V$)** 벡터에 곱해 모두 더해 **새로운 문맥 특징 벡터(Attention Output)** 를 생성한다. |

---

## 3. Self-Attention Output 가중치 계산 예제

슬라이드 4번의 예제를 직접 손으로 따라 계산해 보자. Query 토큰이 첫 번째 **`맛`** 이라고 할 때, 주요 Key 토큰 3개의 Attention Weight와 가정된 Value 벡터가 다음과 같다고 하자.

| Key 토큰 | Attention Weight | Value 벡터 (가정) | 가중치 × Value |
|---|:---:|:---:|:---:|
| **맛 (첫 번째)** | `0.22` | `[1, 0]` | $0.22 \times [1, 0] = [0.22,\; 0]$ |
| **먹** | `0.21` | `[0, 1]` | $0.21 \times [0, 1] = [0,\; 0.21]$ |
| **맛 (두 번째)** | `0.22` | `[1, 1]` | $0.22 \times [1, 1] = [0.22,\; 0.22]$ |

이제 이 세 결과를 성분별로 모두 더한다:

$$
[0.22,\; 0] + [0,\; 0.21] + [0.22,\; 0.22] = [0.44,\; 0.43]
$$

- 이렇게 얻어진 **`[0.44, 0.43]`** 이 바로 **Attention Output** 이며, 원래 단어 벡터에 문맥 정보(`먹`, 반복된 `맛`)가 반영된 **새로운 특징 벡터** 가 된다.

---

## 4. LLM으로의 진화: BERT vs GPT

트랜스포머(Transformer)의 Attention 메커니즘을 어떻게 쓰느냐에 따라 대표적인 두 계열의 언어 모델로 갈라진다. **(기말 출제 유력 비교표!)**

| 구분 | BERT | GPT |
|---|---|---|
| **구조** | **Encoder-only** | **Decoder-only** |
| **Attention** | **Bidirectional** (양방향) | **Causal** (단방향 · 인과적) |
| **학습 방식** | **Masked Language Modeling (MLM)**<br>(문장 중간의 빈칸 `[MASK]` 맞추기) | **Next Token Prediction**<br>(앞 토큰을 보고 다음 토큰 예측) |
| **주요 활용** | 문맥 표현, 문장 분류, 개체명 인식, 감정 분석 | 텍스트 생성, 챗봇, 요약, 코드 작성 |

---

## 5. Causal Attention (인과적 어텐션)

> 출처 논문: Radford et al. (2018), *Improving Language Understanding by Generative Pre-Training* (GPT-1)

- **GPT의 작동 원리**: 현재까지 입력되거나 생성된 토큰만을 바탕으로 **다음 토큰을 예측** 한다.
- **핵심 제약**: 아직 생성하지 않은 **미래 토큰의 정보를 사용해서는 안 된다!**
- 이를 구현하기 위해 Attention 행렬의 **오른쪽 위 삼각형(미래 위치)을 `0` 으로 마스킹** 하여 차단하는 것이 **Causal Attention** 이다.

### Bidirectional Attention (BERT) vs Causal Attention (GPT)

| Bidirectional Attention (BERT) | Causal Attention (GPT) |
|:---:|:---:|
| ![Bidirectional Attention Mask](./AI-12-images/bidirectional-attention-mask.svg) | ![Causal Attention Mask](./AI-12-images/causal-attention-mask.svg) |
| 모든 토큰이 문장의 앞·뒤 전체(`✓`)를 모두 참조 가능 | 각 토큰은 **자기 자신과 이전 토큰(`✓`)만** 참조하고, 미래 토큰은 **`0`** 으로 차단 |

> 💡 **[보충]** 수식 구현에서는 Softmax를 통과하기 전에 미래 위치에 $-\infty$ 를 더해준다. 그러면 $e^{-\infty} = 0$ 이 되어 위 오른쪽 그림처럼 미래 토큰의 가중치가 정확히 `0` 이 된다.

---

## 6. LLM 활용 및 커스터마이징 4가지 방법

사전 학습된 LLM을 내 목적에 맞게 활용·특화하는 방법은 **모델 가중치를 바꾸는지 여부** 에 따라 크게 4단계로 나뉜다. **(시험 단골 비교표!)**

| 방법 | 원리 | 모델 가중치 변경 | 특징 및 비용 **[보충]** |
|---|---|:---:|---|
| **Prompt Engineering** | **지시문(프롬프트)** 을 통한 행동·역할 제어 | **X** | 가장 빠르고 비용이 적음 (이번 실습에서 직접 구현!) |
| **RAG** (Retrieval-Augmented Generation) | **외부 지식 및 문서** 를 검색해 프롬프트에 함께 참조 | **X** | 최신 정보·사내 문서 반영 가능, 환각(Hallucination) 감소 |
| **Fine-tuning / LoRA** | 특정 도메인 데이터로 **추가 학습** | **O** (또는 어댑터 학습) | 모델의 말투·전문 지식 자체를 내재화. LoRA는 소수 어댑터 파라미터만 학습해 경량화 |
| **Pre-training** | 대규모 코퍼스로 모델을 **처음부터 학습** | **O** | 막대한 데이터·GPU 비용 필요 (기반 모델 자체를 구축) |

---

## 7. 실습 ① Pre-trained LLM 모델 불러오기 (Qwen2.5)

이번 실습에서는 Hugging Face에서 제공하는 경량 오픈소스 LLM **`Qwen/Qwen2.5-0.5B-Instruct`** (파라미터 5억 개)를 Colab에서 실행하고, **Prompt Engineering** 으로 Custom LLM을 만들어 본다.

### 7.1 라이브러리 설치

```python
# Qwen 작은 모델이라 상용화된 모델들만큼 답변의 질이 좋지는 않음
!pip install -q transformers accelerate
```

### 7.2 모델과 토크나이저 로드

```python
import torch
from transformers import AutoModelForCausalLM
from transformers import AutoTokenizer

model_name = "Qwen/Qwen2.5-0.5B-Instruct"

tokenizer = AutoTokenizer.from_pretrained(model_name)

model = AutoModelForCausalLM.from_pretrained(
    model_name,
    torch_dtype="auto",
    device_map="auto"
)

model.eval()
```

**핵심 코드 해설**

| 코드 | 의미 및 역할 |
|---|---|
| `AutoModelForCausalLM` | 다음 토큰을 생성하는 **Decoder-only (Causal LM)** 모델 로드용 클래스 (지난 실습 BERT의 `AutoModel` 과 구분!) |
| `"Qwen/Qwen2.5-0.5B-Instruct"` | 지시 따르기(Instruction Tuning)가 완료된 0.5B 초경량 Qwen2.5 모델 |
| `torch_dtype="auto"` | 모델 설정에 맞는 최적의 정밀도(예: `float16` / `bfloat16`) 자동 선택 |
| `device_map="auto"` | GPU가 있으면 자동으로 GPU에, 없으면 CPU에 모델 가중치를 배치 (`accelerate` 라이브러리 활용) |
| `model.eval()` | 추론 모드 전환 |

---

## 8. 실습 ② 답변 생성 함수 구현 (`generate_answer`)

시스템 역할(`role`)과 사용자 질문(`question`)을 받아 LLM의 답변 텍스트만 깔끔하게 반환하는 함수를 작성한다.

```python
def generate_answer(question, role):
    messages = [
        {"role": "system", "content": role},
        {"role": "user", "content": question}
    ]

    text = tokenizer.apply_chat_template(
        messages,
        tokenize=False,
        add_generation_prompt=True
    )

    inputs = tokenizer(
        text,
        return_tensors="pt"
    ).to(model.device)

    with torch.no_grad():
        outputs = model.generate(
            **inputs,
            max_new_tokens=150,  # 답변 길이 제한
            do_sample=False      # 그리디 디코딩 (항상 가장 확률 높은 토큰 선택)
        )

    # 입력 프롬프트 길이 이후에 새로 생성된 토큰만 슬라이싱
    generated = outputs[0][inputs.input_ids.shape[1]:]

    return tokenizer.decode(
        generated,
        skip_special_tokens=True
    )
```

**핵심 코드 해설**

| 코드 | 역할 |
|---|---|
| `messages` (`system` / `user`) | 채팅형 LLM의 표준 메시지 형식. `system` 에 역할·규칙을, `user` 에 질문을 넣는다 |
| `tokenizer.apply_chat_template(..., add_generation_prompt=True)` | 메시지 리스트를 모델이 학습한 전용 대화 템플릿 문자열로 변환하고, 끝에 "이제 assistant가 답할 차례"임을 알리는 프롬프트를 붙인다 |
| `.to(model.device)` | 입력 텐서를 모델이 올라가 있는 장치(GPU/CPU)로 이동 |
| `max_new_tokens=150` | 모델이 새로 생성할 최대 토큰 수 제한 |
| `do_sample=False` | 무작위 샘플링을 끄고 매 단계 가장 확률이 높은 토큰만 선택하는 **그리디 디코딩(Greedy Decoding)** 사용 → 실행할 때마다 일관된 답변 출력 |
| `outputs[0][inputs.input_ids.shape[1]:]` | `model.generate()` 는 `[입력 토큰 + 생성 토큰]` 전체를 반환하므로, 입력 길이만큼 잘라내어 **순수 답변 부분만 추출** |
| `skip_special_tokens=True` | `<|im_end|>` 같은 특수 제어 토큰을 숨기고 사람이 읽을 수 있는 문자열로 디코딩 |

---

## 9. 실습 ③ Prompt Engineering으로 Custom LLM 만들기

같은 모델(`Qwen2.5-0.5B-Instruct`)에 **가중치 변경 없이 `system` 프롬프트(`role`)만 바꿔서** 답변 스타일이 어떻게 달라지는지 비교한다.

### 9.1 기본 Assistant 호출

```python
answer = generate_answer(
    question="딥러닝에 대해 알려줘",
    role="You are a helpful assistant."
)

print(answer)
```

### 9.2 System 설정 변경으로 Custom LLM 구현 (Prompt Engineering)

```python
# System 설정 변경으로 Custom LLM (Prompt Engineering)
custom_role = """
You are an AI professor.

Rules:
1. Explain concepts to beginners.
2. Use simple examples.
3. Avoid difficult mathematical expressions.
4. Answer in Korean.
"""

question = "딥러닝이 뭐야?"   # (노트북에서는 "what is deeplearning?" 으로 영문 질문도 테스트)

print(generate_answer(question, custom_role))
```

- **핵심 관찰**:
  - 모델의 가중치(파라미터)를 단 하나도 수정하지 않았지만, **`system` 역할에 페르소나(`AI professor`)와 4가지 규칙(초보자 눈높이, 쉬운 예시, 어려운 수식 회피, 한국어 답변)** 을 명시하는 것만으로 전혀 다른 맞춤형 AI 튜터처럼 동작한다.
  - 심지어 영어로 질문(`"what is deeplearning?"`)을 던져도 규칙 4(`Answer in Korean.`)에 따라 한국어로 초보자용 답변을 생성한다.

---

## 10. 핵심 요약

| 개념 | 한 줄 정리 |
|---|---|
| **Scaled Dot-Product Attention** | $\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}}\right)V$. 내적 유사도를 $\sqrt{d_k}$ 로 정규화해 Softmax 후 Value 가중합 |
| **BERT vs GPT** | BERT는 **Encoder-only · Bidirectional · MLM** (분류/이해), GPT는 **Decoder-only · Causal · Next Token Prediction** (생성) |
| **Causal Attention** | 다음 토큰 예측 시 미래 토큰 정보를 참조하지 못하도록 상삼각 영역을 `0` 으로 마스킹 |
| **LLM 커스터마이징 4단계** | 가중치 변경 없음: **Prompt Engineering**, **RAG** / 가중치 변경 있음: **Fine-tuning·LoRA**, **Pre-training** |
| **Custom LLM 실습** | `AutoModelForCausalLM` + `apply_chat_template` + `system` 프롬프트 규칙 부여로 가중치 변경 없이 행동 제어 |

---

## 11. 셀프 체크 퀴즈

<details><summary>Q1. Scaled Dot-Product Attention 수식에서 QK^T를 √d_k로 나누는 이유는?</summary>

내적($QK^T$) 값이 차원 $d_k$ 가 커짐에 따라 지나치게 커져 특정 토큰이 Softmax에서 너무 큰 영향을 끼치는(기울기 소실) 현상을 방지하고 값을 **정규화(Normalize)** 하기 위해서다.

</details>

<details><summary>Q2. Query "맛"에 대한 가중치가 각각 0.22, 0.21, 0.22이고 Value 벡터가 [1, 0], [0, 1], [1, 1]일 때 Attention Output은?</summary>

$0.22[1, 0] + 0.21[0, 1] + 0.22[1, 1] = [0.22 + 0 + 0.22,\; 0 + 0.21 + 0.22] = \mathbf{[0.44,\; 0.43]}$ 이다.

</details>

<details><summary>Q3. BERT와 GPT의 구조, Attention 방식, 학습 방식을 비교하시오.</summary>

- **BERT**: Encoder-only / Bidirectional(양방향) Attention / Masked Language Modeling (MLM)
- **GPT**: Decoder-only / Causal(인과적·단방향) Attention / Next Token Prediction (다음 토큰 예측)

</details>

<details><summary>Q4. Prompt Engineering, RAG, Fine-tuning/LoRA, Pre-training 중 모델 가중치를 변경하지 않는 두 가지는?</summary>

**Prompt Engineering** (지시문으로 행동 제어)과 **RAG** (외부 지식·문서 참조)는 모델 가중치를 변경하지 않는다(`X`).

</details>

<details><summary>Q5. 실습 코드에서 outputs[0][inputs.input_ids.shape[1]:] 처럼 슬라이싱하는 이유는?</summary>

`model.generate()` 의 출력 텐서에는 **입력 프롬프트 토큰과 새로 생성된 답변 토큰이 이어져서** 반환되므로, 입력 길이(`inputs.input_ids.shape[1]`) 이후만 잘라내어 순수 생성 답변만 디코딩하기 위해서다.

</details>
