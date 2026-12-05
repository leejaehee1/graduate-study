# 실무 프로젝트 3. NLP 기초 — 토큰화, 임베딩과 BERT Attention 분석

> **인공지능 실무 프로젝트 정리 노트 (2026년 11월 10일 화요일 실습 내용)**  
> 이전 실습: [실무 프로젝트 2. YOLO 학습(Fine-tuning)과 응용](./06-YOLO-finetuning.md) · 다음 실습: [실무 프로젝트 4. Attention & LLM](./12-attention-llm.md)

---

## 📌 목차

1. [실습 목표](#_1-실습-목표)
2. [컴퓨터는 언어를 어떻게 인식하는가?](#_2-컴퓨터는-언어를-어떻게-인식하는가)
3. [NLP의 정의와 파이프라인](#_3-nlp의-정의와-파이프라인)
4. [토큰화 (Tokenization)](#_4-토큰화-tokenization)
5. [불용어 (Stopword)와 형태소 (Morpheme)](#_5-불용어-stopword와-형태소-morpheme)
6. [단어 빈도 벡터와 임베딩 (Embedding)](#_6-단어-빈도-벡터와-임베딩-embedding)
7. [실습 ① 환경 준비와 BERT 모델 로드](#_7-실습-1-환경-준비와-bert-모델-로드)
8. [실습 ② 한국어 문장 토큰화](#_8-실습-2-한국어-문장-토큰화)
9. [실습 ③ Attention 분석 및 히트맵 시각화](#_9-실습-3-attention-분석-및-히트맵-시각화)
10. [핵심 요약](#_10-핵심-요약)
11. [셀프 체크 퀴즈](#_11-셀프-체크-퀴즈)

> 📝 표기: **[보충]** 이 붙은 내용은 슬라이드에 없지만 이해를 돕기 위해 추가한 설명이다.

### 이 강의의 흐름

```text
컴퓨터의 문자 인식(유니코드) ──▶ NLP 정의 & 파이프라인 ──▶ 토큰화 · 불용어 · 형태소 ──▶ 벡터 & 임베딩 ──▶ BERT 토큰화 & Attention 시각화 실습
```

---

## 1. 실습 목표

- **LLM(대규모 언어 모델)** 에 들어가기에 앞서 **NLP(자연어 처리)** 의 기본 개념을 이해한다.
- 텍스트를 컴퓨터가 계산할 수 있게 바꾸는 핵심 단위인 **토큰(Token), 형태소(Morpheme), 벡터(Vector)** 의 개념을 익힌다.
- **감정 분석(Sentiment Analysis)** 흐름과 **BERT 모델의 토큰화·Attention 히트맵** 을 직접 코드로 확인한다.

---

## 2. 컴퓨터는 언어를 어떻게 인식하는가?

컴퓨터에게 `"안녕"`, `"Hi"` 같은 글자를 입력했을 때, 컴퓨터는 그 단어의 **의미** 를 알지 못한다. 단지 **유니코드(Unicode) 번호** 라는 숫자로만 저장하고 인식할 뿐이다.

| 문자 | 유니코드 번호 | 컴퓨터의 인식 |
|:---:|:---:|---|
| `안` | `50504` | 단순한 정수 코드 |
| `녕` | `45397` | 단순한 정수 코드 |
| `H` | `72` | 단순한 정수 코드 |
| `i` | `105` | 단순한 정수 코드 |

- 컴퓨터는 `"안녕"` 과 `"Hi"` 가 모두 **"인사"** 라는 같은 의미를 가진다는 것을 스스로 이해하지 못한다.
- 따라서 글자의 **의미와 문맥** 을 다루기 위한 별도의 처리 기술이 필요하며, 이것이 바로 **NLP(Natural Language Processing)** 다.
- **대표 활용 예시**: 검색 엔진, 번역기, 챗봇(GPT, Claude 등)

---

## 3. NLP의 정의와 파이프라인

### 3.1 NLP의 정의

- **자연어 (Natural Language)**: 사람이 일상에서 쓰는 말과 글. 프로그래밍 언어처럼 문법이 엄격하게 고정된 형식 언어와 구별된다.
- **NLP (Natural Language Processing, 자연어 처리)**: 자연어를 컴퓨터가 처리하고 분석하도록 하는 기술 분야.
- **주요 과제**: 기계 번역, 감정 분석(Sentiment Analysis), 문서 분류, 스팸 필터링, 정보 수집(추출) 등.

### 3.2 NLP 처리 파이프라인 (감정 분석 예시)

```text
┌───────────────────┐     ┌─────────────────────────┐     ┌─────────────────────────┐     ┌─────────────────────────┐
│       Text        │ ──▶ │      Preprocessing      │ ──▶ │        Analysis         │ ──▶ │         Output          │
│  "I LOVE YOU!"    │     │    (정리하고 나누기)      │     │    (계산하고 판단)       │     │     (최종 결과 출력)     │
│                   │     │   i / love / you        │     │ love = 긍정 단어 1개     │     │   긍정적 (Positive)      │
└───────────────────┘     └─────────────────────────┘     └─────────────────────────┘     └─────────────────────────┘
```

| 단계 | 역할 | 예시 (`"I LOVE YOU!"`) |
|---|---|---|
| **① Text (입력)** | 원본 자연어 문장 | `"I LOVE YOU!"` |
| **② Preprocessing (전처리)** | 대소문자 통일, 특수문자 제거, 토큰 분할 | `i` / `love` / `you` |
| **③ Analysis (분석)** | 특징 계산 및 의미 판단 | `love` 는 긍정적인 단어: 1개 |
| **④ Output (출력)** | 최종 분류·생성 결과 | 이 문장은 긍정적 (**Positive**) |

---

## 4. 토큰화 (Tokenization)

> 문장을 컴퓨터가 다루기 쉬운 작은 단위인 **토큰(Token)** 으로 나누는 과정

| 방식 | 나누는 기준 | 예시 | 특징 **[보충]** |
|---|---|---|---|
| **단어 단위 (Word-level)** | 공백·단어 기준 | `I` / `love` / `computer` / `science` | 직관적이지만, 어휘 사전이 커지고 처음 보는 단어(OOV)에 취약 |
| **서브워드 단위 (Subword-level)** | 자주 쓰이는 조각(접두사·어근·접미사 등)으로 분해 | `un` / `happi` / `ness` | **BERT·GPT 등 현대 LLM의 표준**. 신조어나 복합어도 조합해서 표현 가능 |

> 💡 **[보충]** 아래 BERT 실습에서도 `"맛있는 사과를"` 이 `맛`, `##있는`, `사`, `##과`, `##를` 처럼 **서브워드 단위** 로 쪼개지는 것을 확인할 수 있다. 여기서 `##` 기호는 앞 토큰에 이어 붙는 서브워드임을 뜻한다.

---

## 5. 불용어 (Stopword)와 형태소 (Morpheme)

### 5.1 불용어 (Stopword)

- **정의**: 텍스트 분석에 큰 도움이 되지 않는 아주 흔한 단어 (예: 한국어 `은`, `는`, `이`, `가` 등).
- **⚠️ 감정 분석에서의 주의점 (시험 단골 포인트!)**:
  - 영어의 **`not`** 은 일반적으로 불용어 목록에 포함되지만, **감정 분석** 에서는 섣불리 제거해서는 안 된다.
  - 예: `"I do not like this movie"` 에서 `not` 을 제거하면 `"I like this movie"` 가 되어 **문장의 뜻이 정반대로 바뀔 위험** 이 있다.

### 5.2 형태소 (Morpheme)

- **정의**: **뜻을 가진 가장 작은 단위** 로 문장을 나누는 것.
  - 예: `"나는 사랑합니다"` → `나` / `사랑` / `하` / `ㅂ니다`
- **한국어 처리 시 주의점**:
  - 한국어는 교착어 특성상 명사·동사 뒤에 **조사, 어미** 가 다양하게 붙어 단어의 형태가 계속 바뀐다 (예: `사과가`, `사과를`, `사과에게`, `먹었다`, `먹고`, `먹으니`).
  - 따라서 모델 선정이나 라벨링(labeling) 단계에서 **일반화** 에 주의해야 하며, 사용하는 **도구(형태소 분석기·토크나이저)와 기준에 따라 결과가 달라질 수 있다**.

---

## 6. 단어 빈도 벡터와 임베딩 (Embedding)

컴퓨터는 숫자를 통해 계산하므로, 토큰화된 글자를 **숫자 벡터** 로 변환해야 한다.

### 6.1 단어 빈도 벡터 (Bag of Words / Count Vector)

- 단어가 문장에 **몇 번 등장했는지** 횟수만 기록하는 방식.
- **한계**: 단어의 **의미** 나 어순을 담고 있지 않다 (`love` 와 `hate` 가 반대 의미라는 사실을 벡터만 보고 알 수 없음).

| 문장 \ 단어 사전 | `i` | `love` | `you` | `hate` | 벡터 표현 |
|---|:---:|:---:|:---:|:---:|---|
| `"I love You"` | 1 | 1 | 1 | 0 | `[1, 1, 1, 0]` |
| `"I hate You"` | 1 | 0 | 1 | 1 | `[1, 0, 1, 1]` |

### 6.2 임베딩 (Embedding)

- **정의**: **의미가 비슷한 단어를 벡터 공간에서 비슷한 숫자(가까운 위치)** 로 표현하는 밀집 벡터(Dense Vector) 기법.
- **비교 정리**:

| 구분 | 단어 빈도 벡터 (Count / One-Hot) | 임베딩 (Embedding) |
|---|---|---|
| **표현 방식** | 등장 횟수(0, 1, 2, …) 기반 희소 벡터 | 실수 값으로 채워진 밀집 벡터 (예: 768차원) |
| **의미 반영** | ❌ 의미 반영 안 됨 | ✅ 비슷한 의미의 단어가 비슷한 벡터를 가짐 |
| **예시** | `love` 와 `like` 의 거리가 `love` 와 `apple` 의 거리와 동일 | `love` 와 `like` 는 가깝고, `apple` 과는 멀게 배치 |

---

## 7. 실습 ① 환경 준비와 BERT 모델 로드

### 7.1 라이브러리 설치 및 임포트

```python
!pip install -q transformers matplotlib seaborn
!pip install koreanize-matplotlib   # matplotlib 한글 깨짐 해결용

import torch
import matplotlib.pyplot as plt
import seaborn as sns

# 한글 깨짐 해결용
import koreanize_matplotlib
from transformers import AutoTokenizer, AutoModel
```

### 7.2 사전 학습된 다국어 BERT 모델 불러오기

```python
# 기본 bert-base (더 좋은 모델로 변경 가능)
model_name = "bert-base-multilingual-cased"

tokenizer = AutoTokenizer.from_pretrained(model_name)

model = AutoModel.from_pretrained(
    model_name,
    attn_implementation="eager"
)

model.eval()
print("success>>>>>>>>!")
```

**핵심 코드 해설**

| 코드 | 의미 및 역할 |
|---|---|
| `"bert-base-multilingual-cased"` | 한국어를 포함한 104개 언어를 지원하는 다국어 BERT 모델 (`cased`: 대소문자 구분) |
| `AutoTokenizer.from_pretrained(...)` | 해당 모델에 맞는 토크나이저(어휘 사전 119,547개) 자동 로드 |
| `attn_implementation="eager"` | **Attention 가중치를 직접 추출(`output_attentions=True`)** 하기 위해 기본 행렬 연산 구현체(`eager`)를 명시 지정 **[중요]** |
| `model.eval()` | 드롭아웃(Dropout) 등을 비활성화하여 추론(평가) 모드로 전환 |

> 💡 **[보충] 왜 `attn_implementation="eager"` 를 쓸까?**  
> 최신 PyTorch/Transformers는 속도를 위해 기본적으로 SDPA(Scaled Dot-Product Attention 최적화 커널)를 사용하는데, 이 모드에서는 내부 Attention 가중치 행렬을 반환하지 않는 경우가 있다. 따라서 히트맵 시각화를 위해 `eager` 모드로 지정한다.

---

## 8. 실습 ② 한국어 문장 토큰화

```python
sentence = "맛있는 사과를 먹었다. 진짜로 맛있었다."

inputs = tokenizer(
    sentence,
    return_tensors="pt"
)

print(inputs)
print(tokenizer.convert_ids_to_tokens(inputs["input_ids"][0]))
```

### 실행 결과

```text
['[CLS]', '맛', '##있는', '사', '##과', '##를', '먹', '##었다', '.', '진', '##짜', '##로', '맛', '##있', '##었다', '.', '[SEP]']
```

> 📝 Colab 실습에서는 `"맛있는 사과를 먹었다. 진짜 맛있는 사과였다."` 로도 실행했으며, 출력 딕셔너리 `inputs` 에는 다음 3가지 텐서가 들어 있다:
> - `input_ids`: 각 토큰에 대응하는 어휘 사전 고유 번호 (예: `[CLS]` = `101`, `맛` = `9254`, `[SEP]` = `102`)
> - `token_type_ids`: 문장 구분 ID (단일 문장이므로 모두 `0`)
> - `attention_mask`: 실제 토큰(`1`)과 패딩(`0`)을 구분하는 마스크

**토큰화 결과 관찰 포인트**

| 토큰 | 의미 |
|---|---|
| `[CLS]` | 문장의 시작을 알리는 특수 토큰 (Classification 토큰) |
| `[SEP]` | 문장의 끝(또는 두 문장의 경계)을 알리는 특수 토큰 (Separator 토큰) |
| `##있는`, `##과`, `##를` | WordPiece 서브워드 토크나이저에서 **앞 토큰에 이어지는 조각** 임을 표시하는 `##` 접두사 |
| `return_tensors="pt"` | 결과를 PyTorch 텐서(`torch.Tensor`) 형태로 반환 |

---

## 9. 실습 ③ Attention 분석 및 히트맵 시각화

### 9.1 모델 순전파 및 Attention 가중치 추출

```python
with torch.no_grad():
    outputs = model(
        **inputs,
        output_attentions=True
    )

# 0번 레이어(첫 번째 층)의 0번 배치, 0번 어텐션 헤드 선택
attention = outputs.attentions[0][0, 0]

tokens = tokenizer.convert_ids_to_tokens(
    inputs["input_ids"][0]
)

print("Attention 행렬 크기:", attention.shape)
# 출력 예: torch.Size([17, 17])  ← (토큰 수 × 토큰 수)
```

- `with torch.no_grad():` — 추론만 수행하므로 그래디언트(기울기) 계산을 꺼서 메모리를 절약한다.
- `outputs.attentions` — BERT의 12개 레이어별 Attention 텐서 튜플이다. 각 텐서의 shape은 `(batch_size, num_heads, seq_len, seq_len)` 이다.
- `outputs.attentions[0][0, 0]` — 첫 번째 레이어(`[0]`)의 첫 번째 문장(`0`), 첫 번째 헤드(`0`)의 `seq_len × seq_len` 가중치 행렬을 꺼낸다.

### 9.2 Seaborn 히트맵으로 시각화

```python
plt.figure(figsize=(10, 8))

sns.heatmap(
    attention.numpy(),
    xticklabels=tokens,
    yticklabels=tokens,
    cmap="Blues",
    annot=True,
    fmt=".2f"
)

plt.title("이미지로 나타내기")
plt.xlabel("Key")
plt.ylabel("Query")
plt.xticks(rotation=45)
plt.yticks(rotation=0)
plt.tight_layout()
plt.show()
```

### 시각화 결과

![BERT Attention 히트맵 (슬라이드 실행 결과: "맛있는 사과를 먹었다. 진짜로 맛있었다.")](./AI-11-images/bert-attention-heatmap-slide.png)

> 💡 **히트맵 읽는 법** (다음 [실무 프로젝트 4. Attention & LLM](./12-attention-llm.md)으로 바로 이어진다!):
> - **세로축(Query)**: 현재 집중의 주체가 되는 토큰
> - **가로축(Key)**: 참고 대상이 되는 문장 내 모든 토큰
> - **각 행(Row)의 합은 항상 `1.0`** 이며(Softmax 결과), 색이 진할수록 높은 Attention 가중치를 의미한다.
> - 예를 들어 Query가 첫 번째 **`맛`** 일 때, 자기 자신(`맛`: `0.22`), 두 번째 **`맛`** (`0.22`), 그리고 동사 **`먹`** (`0.21`)에 높은 가중치가 집중되어 문맥 관계를 파악하고 있음을 볼 수 있다!

---

## 10. 핵심 요약

| 개념 | 한 줄 정리 |
|---|---|
| **NLP** | 사람이 쓰는 자연어를 컴퓨터가 이해·분석·생성하도록 만드는 기술 |
| **Tokenization** | 문장을 컴퓨터가 다루는 작은 단위(단어 또는 서브워드)로 쪼개는 과정 |
| **Stopword (불용어)** | 흔해서 정보량이 적은 단어. 단, 감정 분석에서 `not` 처럼 의미를 뒤집는 단어는 제거 주의 |
| **Morpheme (형태소)** | 뜻을 가진 가장 작은 단위. 한국어는 조사·어미 변화가 많아 도구와 기준에 따라 결과가 달라짐 |
| **Embedding** | 단순 빈도 벡터와 달리 **의미가 비슷한 단어를 가까운 숫자 벡터** 로 표현 |
| **BERT Attention 실습** | `attn_implementation="eager"` + `output_attentions=True` 로 토큰 간 문맥 집중도를 히트맵으로 확인 |

---

## 11. 셀프 체크 퀴즈

<details><summary>Q1. 컴퓨터가 "안녕"과 "Hi"가 같은 의미인지 바로 알지 못하는 이유는?</summary>

컴퓨터는 글자를 단순한 **유니코드 번호** (예: `안`=50504, `H`=72)로만 저장할 뿐, 기호 뒤에 담긴 의미나 문맥을 알지 못하기 때문이다.

</details>

<details><summary>Q2. 감정 분석(Sentiment Analysis)에서 영어 "not"을 불용어로 무조건 제거하면 안 되는 이유는?</summary>

`not` 은 부정 의미를 담당하므로 제거할 경우 `"not good"` 이 `"good"` 이 되는 등 **문장의 긍정/부정 의미가 완전히 반대로 바뀔 위험** 이 있기 때문이다.

</details>

<details><summary>Q3. 단어 빈도 벡터(Bag of Words)와 임베딩(Embedding)의 가장 큰 차이는?</summary>

단어 빈도 벡터는 단어가 몇 번 등장했는지만 세어 **의미를 담지 못하지만**, 임베딩은 **의미가 비슷한 단어를 벡터 공간에서 비슷한 숫자(가까운 위치)** 로 표현한다.

</details>

<details><summary>Q4. Hugging Face BERT 모델에서 Attention 히트맵을 그리기 위해 꼭 넣어야 하는 핵심 옵션 두 가지는?</summary>

1. 모델 로드 시 `attn_implementation="eager"`
2. 모델 추론 시 `output_attentions=True`

</details>
