# 10장. 분류 미세 튜닝 준비

> 한양대학교 공학대학원 컴퓨터특론  
> 교재: *밑바닥부터 만들면서 배우는 LLM* (Build a Large Language Model From Scratch) — Ch 6 전반부 (6.1 ~ 6.4)  
> 이전 장: [9장. 디코딩 전략과 가중치 로드](./09-decoding_weights.md) · 다음 장: [11장. 분류 헤드와 훈련](./11-classification_head_training.md)

---

## 학습 목표

- **지시 미세 튜닝(Instruction Fine-tuning)** 과 **분류 미세 튜닝(Classification Fine-tuning)** 의 차이 및 방식 선택 기준
- SMS 스팸 문자 데이터셋을 내려받아 **언더샘플링(Undersampling)** 으로 클래스 균형을 맞추고, 훈련·검증·테스트(7:1:2) 세트로 분할하는 방법
- **패딩 토큰(`50256`)** 으로 메시지 길이를 맞추는 데이터셋 클래스(`SpamDataset`)와 파이토치 `DataLoader` 구성
- 사전 훈련된 GPT-2 가중치로 베이스 모델을 초기화하고, 텍스트 생성으로 로드를 검증하는 방법
- 사전 훈련만 거친 모델이 스팸 판별 지시에 답하지 못하는 이유와 **분류 미세 튜닝이 필요한 이유**

---

## 📌 목차

- **Part 1. 미세 튜닝 방법** — 사전 훈련된 모델을 특정 작업의 데이터로 추가 훈련함
  - [1. 미세 튜닝 단계 진입](#_1-미세-튜닝-단계-진입)
  - [2. 두 가지 미세 튜닝 방법 (지시 vs 분류)](#_2-두-가지-미세-튜닝-방법-지시-vs-분류)
  - [3. 방식 선택 기준](#_3-방식-선택-기준)
- **Part 2. 데이터셋 준비** — 스팸 문자 데이터를 내려받아 훈련에 쓸 수 있게 정리함
  - [4. 분류 미세 튜닝의 열 스텝](#_4-분류-미세-튜닝의-열-스텝)
  - [5. 데이터셋 다운로드](#_5-데이터셋-다운로드)
  - [6. 클래스 분포와 균형 맞추기 (언더샘플링)](#_6-클래스-분포와-균형-맞추기-언더샘플링)
  - [7. 레이블 정수화와 세트 분할 (70% / 10% / 20%)](#_7-레이블-정수화와-세트-분할-70-10-20)
- **Part 3. 데이터 로더** — 길이가 다른 메시지를 같은 크기의 배치로 만듦
  - [8. 길이 맞추기 — 절단과 패딩](#_8-길이-맞추기-—-절단과-패딩)
  - [9. 데이터셋 클래스 `SpamDataset`](#_9-데이터셋-클래스-spamdataset)
  - [10. 데이터 로더와 배치 구성](#_10-데이터-로더와-배치-구성)
- **Part 4. 모델 초기화** — 사전 훈련된 GPT-2 가중치를 미세 튜닝의 출발점으로 로드함
  - [11. 설정과 가중치 로드](#_11-설정과-가중치-로드)
  - [12. 로드 검증과 미세 튜닝 전 분류 능력](#_12-로드-검증과-미세-튜닝-전-분류-능력)
- [장 전체 정리 및 셀프 체크 퀴즈](#장-전체-정리-및-셀프-체크-퀴즈)

---

## Part 1. 미세 튜닝 방법

### 1. 미세 튜닝 단계 진입

```text
[1~7장] LLM 구현 (토큰화·어텐션·GPT 구조)
   ↓
[8~9장] 사전 훈련 (파운데이션 모델 훈련·평가·공개 GPT-2 가중치 로드)
   ↓
[10~11장] 분류 미세 튜닝 (스팸 분류기: 스팸 / 스팸 아님)  ← 이번 장은 준비 단계!
[12~13장] 지시 미세 튜닝 (개인 비서: 자연어 지시를 따르는 모델)
```

- **파운데이션 모델(Foundation Model)**: 대규모 일반 텍스트로 다음 토큰을 예측하도록 사전 훈련된 모델. 문장을 자연스럽게 이어 쓸 수는 있지만 특정 작업을 수행하도록 훈련되지는 않았다.
- **미세 튜닝(Fine-tuning)**: 파운데이션 모델의 가중치를 초기값으로 삼아 특정 작업의 데이터로 추가 훈련하는 과정. 사전 훈련 지식을 이어받으므로 처음부터 훈련하지 않아도 된다.

---

### 2. 두 가지 미세 튜닝 방법 (지시 vs 분류)

| 구분 | 지시 미세 튜닝 (Instruction Fine-tuning) | 분류 미세 튜닝 (Classification Fine-tuning) |
|---|---|---|
| **훈련 데이터** | 구체적인 자연어 지시문이 포함된 (지시, 입력, 응답) 데이터 | 입력 텍스트와 정답 범주(**클래스 레이블**) 쌍 |
| **입력 형식** | 지시문 + 텍스트 (`"Is the following text 'spam'? ... Answer with 'yes' or 'no'."`) | 텍스트만 입력 (작업이 고정되어 있어 지시문 불필요) |
| **출력 형식** | 지시에 맞춰 생성한 자연어 텍스트 (`"Yes."`) | 정해진 클래스 중 고른 답 (`Spam` / `Not spam`) |
| **활용 범위** | 범용적 — 한 모델로 번역, 요약, 질의응답, 스팸 판별 등 여러 작업 수행 | 전문화 — 훈련한 특정 분류 작업(스팸 필터링, 뉴스 토픽, 의료 진단 등)만 수행 |

---

### 3. 방식 선택 기준

- **지시 미세 튜닝이 적합할 때**: 하나의 모델이 다양한 자연어 지시를 유연하게 처리해야 할 때 (챗봇, 개인 비서 등). 단, 더 큰 데이터셋과 계산 자원이 필요하다.
- **분류 미세 튜닝이 적합할 때**: 출력 범주(클래스)가 명확히 고정되어 있고, **적은 데이터와 계산 자원** 으로 높은 정확도의 전문화된 모델을 만들고 싶을 때 (예: 스팸 분류기).

---

## Part 2. 데이터셋 준비

### 4. 분류 미세 튜닝의 열 스텝

| 단계 | 스텝 | 내용 | 담당 장 |
|---|---|---|:---:|
| **1단계: 데이터셋 준비** | 1~3 | 데이터셋 다운로드 → 데이터셋 준비 → 데이터 로더 생성 | **10장** |
| **2단계: 모델 설정** | 4~5 | 모델 초기화 → 사전 훈련된 가중치 로드 | **10장** |
| **2단계: 모델 설정** | 6~7 | 미세 튜닝을 위한 모델 수정 → 평가 유틸리티 구현 | 11장 |
| **3단계: 미세 튜닝과 활용** | 8~10 | 모델 미세 튜닝 → 미세 튜닝 모델 평가 → 새 데이터 분류 | 11장 |

---

### 5. 데이터셋 다운로드

- UCI 머신러닝 저장소의 **SMS Spam Collection** 데이터셋을 사용한다.
- 압축을 풀면 확장자가 없는 탭(`\t`) 구분 텍스트 파일이 나오므로 `.tsv` 확장자를 붙여 `SMSSpamCollection.tsv` 로 저장한다.
- UCI 서버 접속 실패를 대비해 백업 URL을 함께 두어 순차 시도한다.

---

### 6. 클래스 분포와 균형 맞추기 (언더샘플링)

데이터프레임으로 읽으면 총 **5,572행 2열 (`Label`, `Text`)** 이다.

| 구분 | `ham` (정상) | `spam` (스팸) | 합계 |
|---|:---:|:---:|:---:|
| **원본** | 4,825 | 747 | 5,572 |
| **균형을 맞춘 뒤 (언더샘플링)** | **747** | **747** | **1,494** |

- **클래스 불균형**: 원본은 `ham` 이 `spam` 보다 약 6.5배 많아, 그대로 훈련하면 모델이 다수 클래스(`ham`) 쪽으로 편향된다.
- **언더샘플링(Undersampling)**: 다수 클래스(`ham`)에서 소수 클래스(`spam`, 747개)만큼만 무작위 추출(`random_state=123`)해 결합한다. 편향을 방지하고 훈련 속도가 빨라지지만, 선택되지 않은 `ham` 4,078개는 버려지는 트레이드오프가 있다.

```python
def create_balanced_dataset(df):
    num_spam = df[df["Label"] == "spam"].shape[0]
    ham_subset = df[df["Label"] == "ham"].sample(num_spam, random_state=123)
    balanced_df = pd.concat([ham_subset, df[df["Label"] == "spam"]])
    return balanced_df
```

---

### 7. 레이블 정수화와 세트 분할 (70% / 10% / 20%)

문자열 레이블은 텐서로 변환할 수 없으므로 **`ham` → `0`**, **`spam` → `1`** 로 매핑한 뒤, **반드시 전체 행을 무작위로 섞은(`sample(frac=1, random_state=123)`) 다음** 분할한다.

- ⚠️ **섞지 않고 나누면?**: `balanced_df` 는 앞 747행이 `ham`, 뒤 747행이 `spam` 이므로, 검증·테스트 세트에 `spam` 만 들어가는 치명적 문제가 생긴다.

| 세트 | 비율 | 샘플 수 | 용도 | 저장 파일 |
|---|:---:|:---:|---|---|
| **훈련 (Train)** | 70% | 1,045 | 모델 가중치 훈련 | `train.csv` |
| **검증 (Validation)** | 10% | 149 | 하이퍼파라미터 조정 및 과대적합 확인 | `validation.csv` |
| **테스트 (Test)** | 20% | 300 | 훈련에 쓰지 않은 데이터로 최종 성능 평가 | `test.csv` |

```python
balanced_df["Label"] = balanced_df["Label"].map({"ham": 0, "spam": 1})

def random_split(df, train_frac, validation_frac):
    df = df.sample(frac=1, random_state=123).reset_index(drop=True)
    train_end = int(len(df) * train_frac)
    validation_end = train_end + int(len(df) * validation_frac)
    return df[:train_end], df[train_end:validation_end], df[validation_end:]
```

---

## Part 3. 데이터 로더

### 8. 길이 맞추기 — 절단과 패딩

배치 하나를 직사각형 텐서로 묶으려면 **모든 메시지의 토큰 수** 가 같아야 한다.

| 방식 | 기준 길이 | 장점 | 단점 |
|---|---|---|---|
| **절단 (Truncation)** | 가장 짧은 메시지 | 계산 비용이 적음 | 긴 메시지의 뒷부분이 잘려 정보 손실 및 성능 저하 |
| **패딩 (Padding, 선택)** | 가장 긴 메시지 | 모든 메시지의 내용이 온전히 보존됨 | 짧은 메시지도 긴 길이만큼 연산 수행 |

- **패딩 토큰**: GPT-2 토크나이저의 특수 토큰 `<|endoftext|>` 의 토큰 ID인 **`50256`** 을 토큰화 이후 뒷부분에 덧붙인다.
- 기준은 문자 수가 아니라 **토큰화한 뒤의 토큰 수** 다.

---

### 9. 데이터셋 클래스 `SpamDataset`

```python
class SpamDataset(Dataset):
    def __init__(self, csv_file, tokenizer, max_length=None, pad_token_id=50256):
        self.data = pd.read_csv(csv_file)
        self.encoded_texts = [tokenizer.encode(text) for text in self.data["Text"]]

        if max_length is None:
            self.max_length = self._longest_encoded_length()
        else:
            self.max_length = max_length
            # 기준 길이를 초과하는 메시지는 앞부분만 남기고 절단
            self.encoded_texts = [encoded[:self.max_length] for encoded in self.encoded_texts]

        # 기준 길이까지 패딩 토큰(50256) 덧붙이기
        self.encoded_texts = [
            encoded + [pad_token_id] * (self.max_length - len(encoded))
            for encoded in self.encoded_texts
        ]

    def __getitem__(self, index):
        encoded = self.encoded_texts[index]
        label = self.data.iloc[index]["Label"]
        return (
            torch.tensor(encoded, dtype=torch.long),
            torch.tensor(label, dtype=torch.long)
        )

    def __len__(self):
        return len(self.data)

    def _longest_encoded_length(self):
        return max(len(encoded) for encoded in self.encoded_texts)
```

- **세 세트의 기준 길이 통일**:
  - `train_dataset` 은 `max_length=None` 으로 생성해 훈련 세트 최장 길이인 **`120`** 을 자동 계산한다.
  - `val_dataset` 과 `test_dataset` 은 **`max_length=train_dataset.max_length` (120)** 을 전달해 세 세트의 입력 길이를 동일하게 맞춘다 (120보다 긴 메시지는 절단).
  - 120은 GPT-2 문맥 한도(1,024)보다 훨씬 작다. 연습문제 6.1에서는 `max_length=1024` 로 확장하는 경우도 다룬다.

---

### 10. 데이터 로더와 배치 구성

배치 크기 `batch_size = 8`, 시드 `123` 으로 세 데이터 로더를 만든다.

| 로더 | 샘플 수 | 순서 섞기 (`shuffle`) | 마지막 불완전 배치 (`drop_last`) | 배치 수 |
|---|:---:|:---:|:---:|:---:|
| **훈련 (`train_loader`)** | 1,045 | **섞음 (`True`)** | **버림 (`True`)** | **130** (`8×130=1,040`, 5개 버림) |
| **검증 (`val_loader`)** | 149 | 섞지 않음 (`False`) | 남김 (`False`) | **19** (`8×18=144` + 5개 1배치) |
| **테스트 (`test_loader`)** | 300 | 섞지 않음 (`False`) | 남김 (`False`) | **38** (`8×37=296` + 4개 1배치) |

- **배치 텐서 모양**: 입력 배치 `torch.Size([8, 120])`, 레이블 배치 `torch.Size([8])`.

**사전 훈련 vs 분류 미세 튜닝의 학습 데이터 비교**

| 구분 | 사전 훈련 (8장) | 분류 미세 튜닝 (10~11장) |
|---|---|---|
| **입력** | 토큰 ID 시퀀스 | 토큰 ID 시퀀스 (사전 훈련과 동일) |
| **타깃** | 입력을 한 토큰씩 오른쪽으로 이동한 시퀀스 | 메시지마다 **클래스 레이블 1개** |
| **타깃의 값** | 어휘사전 토큰 ID (50,257가지) | **`0` (ham) 또는 `1` (spam)** |

---

## Part 4. 모델 초기화

### 11. 설정과 가중치 로드

9장에서 사용한 방식 그대로 **GPT-2 스몰 (124M)** 공개 가중치를 로드한다.

```python
CHOOSE_MODEL = "gpt2-small (124M)"
BASE_CONFIG = {
    "vocab_size": 50257,
    "context_length": 1024,
    "drop_rate": 0.0,      # 9장의 0.1에서 0.0으로 변경
    "qkv_bias": True
}
```

- 9장 로드용 설정과의 차이점은 `drop_rate` 를 `0.1` 에서 **`0.0`** 으로 바꾼 것뿐이다.
- 가중치 로드 후 추론 검증을 위해 `model.eval()` 로 평가 모드 전환한다.

---

### 12. 로드 검증과 미세 튜닝 전 분류 능력

그리디 디코딩(`generate_text_simple`)으로 두 문장을 생성해 확인한다.

| 확인할 것 | 입력 | 입력 뒤에 생성된 텍스트 | 판단 |
|---|---|---|---|
| **로드 검증** | `Every effort moves you` | `forward. The first step is to understand the importance of your work` | 문법에 맞고 뜻이 이어짐 → **로드 성공** |
| **분류 능력** | `Is the following text 'spam'? Answer with 'yes' or 'no': 'You are a winner ...'` | `The following text 'spam'? Answer with 'yes' or 'no': 'You are a winner` | `yes`/`no` 대신 입력을 되풀이함 → **판별 실패** |

- **판별 실패 원인**: 이 모델은 다음 토큰을 이어 쓰는 **사전 훈련** 만 거쳤고, 지시를 따르거나 스팸을 분류하는 훈련은 받지 않았기 때문이다.
- **다음 장(11장)으로**: 준비된 3개 데이터 로더와 GPT-2 베이스 모델에 **분류 헤드(출력 2개)** 를 달고 미세 튜닝을 수행한다.

---

## 장 전체 정리 및 셀프 체크 퀴즈

<details><summary>Q1. 스팸 문자 분류처럼 출력 범주가 고정된 작업에서 지시 미세 튜닝 대신 분류 미세 튜닝을 선택하는 이유는?</summary>

분류 미세 튜닝은 정해진 클래스 레이블만 판별하도록 전문화되므로 지시 미세 튜닝보다 **적은 데이터와 계산 자원** 으로 높은 정확도를 얻을 수 있기 때문이다.

</details>

<details><summary>Q2. 언더샘플링으로 ham과 spam을 747개씩 맞춘 뒤, 훈련·검증·테스트로 나누기 전에 반드시 데이터를 섞어야 하는 이유는?</summary>

결합된 데이터프레임은 앞쪽 747개가 모두 `ham`, 뒤쪽 747개가 모두 `spam` 으로 정렬되어 있으므로, 섞지 않고 자르면 검증·테스트 세트에 `spam` 만 들어가는 심각한 편향이 발생하기 때문이다.

</details>

<details><summary>Q3. SpamDataset에서 검증·테스트 세트의 max_length를 자체 최장 길이가 아니라 훈련 세트의 max_length(120)로 지정하는 이유는?</summary>

세 데이터셋의 입력 길이를 훈련 세트 기준(`120`)으로 통일해 모델이 훈련 시 학습한 입력 형태와 일관되게 평가하기 위해서다 (120을 넘는 메시지는 앞부분만 남기고 절단).

</details>

<details><summary>Q4. 훈련 로더(train_loader)에서는 drop_last=True를 쓰고, 검증·테스트 로더에서는 drop_last=False를 쓰는 이유는?</summary>

훈련 시 마지막 불완전한 작은 배치는 손실이 크게 튀어 학습을 불안정하게 만들 수 있어 버리지만(`drop_last=True`), 검증·테스트 평가에서는 **모든 샘플을 빠짐없이** 평가해야 하므로 마지막 배치도 남긴다(`drop_last=False`).

</details>
