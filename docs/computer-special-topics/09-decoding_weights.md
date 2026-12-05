# 9장. 디코딩 전략과 가중치 로드

> 한양대학교 공학대학원 컴퓨터특론  
> 교재: *밑바닥부터 만들면서 배우는 LLM* (Build a Large Language Model From Scratch) — Ch 5 후반부 (5.3 ~ 5.5)  
> 이전 장: [8장. 생성 평가와 사전 훈련](./08-evaluation_pretraining.md) · 다음 장: [10장. 분류 미세 튜닝 준비](./10-classification_finetuning_prep.md)

---

## 학습 목표

- **그리디 디코딩(Greedy Decoding)** 이 같은 입력에 항상 같은 출력을 내는 이유와, 확률에 비례해 토큰을 고르는 **확률적 샘플링**
- 로짓을 온도로 나눠 토큰 확률 분포의 집중과 분산을 조절하는 **온도 스케일링(Temperature Scaling)**
- 샘플링 후보를 로짓이 큰 $k$개로 제한하는 **탑-k 샘플링(Top-k Sampling)** 과, 두 기법을 결합한 생성 함수 `generate`
- 모델과 옵티마이저의 `state_dict` 를 파일로 저장하고 복원하는 방법 (`torch.save`, `torch.load`)
- 오픈AI가 공개한 **GPT-2 사전 훈련 가중치** 를 직접 구현한 `GPTModel` 에 로드하고 검증하는 과정

---

## 📌 목차

- **Part 1. 디코딩 전략** — 모델의 가중치는 그대로 두고, 다음 토큰을 선택하는 방식을 바꿈
  - [1. 그리디 디코딩의 한계](#_1-그리디-디코딩의-한계)
  - [2. 확률적 샘플링](#_2-확률적-샘플링)
  - [3. 온도 스케일링](#_3-온도-스케일링)
  - [4. 탑-k 샘플링](#_4-탑-k-샘플링)
  - [5. 생성 함수 `generate`](#_5-생성-함수-generate)
- **Part 2. 가중치 저장과 로드** — 훈련한 결과를 다시 훈련하지 않고 사용함
  - [6. `state_dict` 저장과 로드](#_6-state_dict-저장과-로드)
  - [7. 옵티마이저 상태와 체크포인트](#_7-옵티마이저-상태와-체크포인트)
- **Part 3. 오픈AI 가중치 로드** — 대규모 데이터로 사전 훈련된 GPT-2 가중치를 직접 구현한 모델에 대입함
  - [8. 공개 가중치를 쓰는 이유](#_8-공개-가중치를-쓰는-이유)
  - [9. GPT-2 크기별 설정](#_9-gpt-2-크기별-설정)
  - [10. 가중치 대입 `load_weights_into_gpt`](#_10-가중치-대입-load_weights_into_gpt)
  - [11. 로드 실행과 검증](#_11-로드-실행과-검증)
- [장 전체 정리 및 셀프 체크 퀴즈](#장-전체-정리-및-셀프-체크-퀴즈)

---

## Part 1. 디코딩 전략

### 1. 그리디 디코딩의 한계

8장까지의 일곱 단계 가운데 이 장은 **5~7단계** 를 다룬다.

```text
[8장 완료] 1 텍스트 생성 → 2 텍스트 평가 → 3 훈련·검증 손실 → 4 LLM 훈련 함수
[9장 진행] 5 텍스트 생성 전략 (온도·탑-k) → 6 가중치 저장·로드 (state_dict) → 7 오픈AI 가중치 (GPT-2 124M)
```

- **디코딩 전략(Decoding Strategy)**: 모델이 출력한 확률 분포에서 **다음 토큰을 선택하는 방식**.
- **그리디 디코딩(Greedy Decoding)**: 토큰을 생성할 때마다 확률이 가장 큰 토큰 하나만 고르는 방식(`argmax`). 7장의 `generate_text_simple` 이 이 방식을 사용한다.
- **한계**:
  - 무작위 요소가 없어 시작 문맥이 같으면 실행할 때마다 **항상 똑같은 텍스트** 가 나온다.
  - 8장처럼 과대적합된 모델에 쓰면 같은 시작 문맥에서 훈련 세트의 문장을 매번 그대로 출력한다.
- **해결 방향**:
  - 확률에 비례해 토큰을 고르는 **확률적 샘플링** 으로 바꾸고, **온도 스케일링** 과 **탑-k 샘플링** 으로 다양성을 조절한다.
  - ⚠️ 주의: 훈련 세트 문장이 그대로 나오는 빈도는 줄어들지만, **모델 가중치는 바뀌지 않으므로 과대적합 자체를 줄이는 방법은 아니다**.

---

### 2. 확률적 샘플링

GPT-2의 어휘사전(50,257개) 대신 9개 토큰으로 이루어진 작은 예시(`"every effort moves you"`)로 선택 과정을 확인한다 (`pizza` 는 문맥과 어울리지 않는 예시 토큰).

| 토큰 (ID) | closer (0) | every (1) | effort (2) | forward (3) | inches (4) | moves (5) | pizza (6) | toward (7) | you (8) |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **로짓** | 4.51 | 0.89 | -1.90 | **6.75** | 1.63 | -1.62 | -1.89 | **6.28** | 1.79 |
| **확률** | 0.061 | 0.002 | 0.000 | **0.572** | 0.003 | 0.000 | 0.000 | **0.358** | 0.004 |
| **1,000번 선택 횟수** | 73 | 0 | 0 | **582** | 2 | 0 | 0 | **343** | 0 |

- **두 선택 방식**:
  - `torch.argmax`: 확률이 가장 큰 `forward` 만 항상 선택.
  - `torch.multinomial`: **확률에 비례해** 토큰을 샘플링하므로 `forward` 가 가장 자주 나오지만 `toward`(343회), `closer`(73회)도 확률에 비례해 선택된다.
- **소프트맥스를 거치는 이유**: `multinomial` 은 **음이 아닌 값** 만 입력받을 수 있어, 음수가 포함된 로짓 대신 소프트맥스를 거친 확률을 넣는다. 반면 `argmax` 는 값의 크기 순서를 바꾸지 않으므로 로짓에 바로 적용해도 결과가 같다.
- **다양성**: `forward` 대신 `toward` 나 `closer` 가 뽑히면 그 뒤 문맥이 달라지므로 같은 시작 문맥에서도 다양한 텍스트가 생성된다.

---

### 3. 온도 스케일링

**온도 스케일링(Temperature Scaling)** 은 로짓을 **온도($T > 0$)** 로 나눈 뒤 소프트맥스를 적용해 확률 분포의 뾰족함(집중)과 평평함(분산)을 조절한다.

$$
\text{scaled\_logits} = \frac{\text{logits}}{T}, \qquad p = \text{softmax}(\text{scaled\_logits})
$$

```python
def softmax_with_temperature(logits, temperature):
    scaled_logits = logits / temperature
    return torch.softmax(scaled_logits, dim=0)
```

| 온도 ($T$) | 로짓 사이의 차이 | `forward` | `toward` | `closer` | `pizza` | 확률 분포 특성 |
|:---:|---|:---:|:---:|:---:|:---:|---|
| **0.1** | 10배로 커짐 | **0.991** | 0.009 | 0.000 | 0.000 | 로짓이 가장 큰 토큰에 집중 (그리디에 가까움, 일관성↑) |
| **1** | 그대로 | 0.572 | 0.358 | 0.061 | 0.000 | 원래 소프트맥스 확률과 동일 |
| **5** | 1/5로 줄어듦 | 0.242 | 0.220 | 0.155 | **0.043** | 균등 분포에 가까워짐 (다양성↑, 엉뚱한 `pizza` 도 4.3%) |

- **낮은 온도 ($0 < T < 1$)**: 로짓 차이가 증폭되어 최댓값 토큰에 확률이 쏠린다. 단, $T=0.1$ 에서도 `toward` 가 0.009의 확률로 뽑힐 수 있어 그리디와 완전히 같지는 않다.
- **높은 온도 ($T > 1$)**: 로짓 차이가 줄어 확률이 골고루 분산된다. 창의적이고 다양해지지만 문맥과 무관한 토큰(`pizza`)이 뽑힐 위험도 커진다.

---

### 4. 탑-k 샘플링

온도를 높였을 때 `pizza` 처럼 문맥과 어울리지 않는 토큰까지 선택되는 문제를 막기 위해, **탑-k 샘플링(Top-k Sampling)** 은 로짓이 큰 상위 $k$개 토큰만 후보로 남기고 나머지를 제외한다.

```python
top_k = 3
top_logits, top_pos = torch.topk(next_token_logits, top_k)
# top_logits = tensor([6.7500, 6.2800, 4.5100]) -> 기준값 = top_logits[-1] = 4.51

new_logits = torch.where(
    condition=next_token_logits < top_logits[-1],   # 탑-k 밖 토큰 탐색
    input=torch.tensor(float('-inf')),              # -inf로 마스킹
    other=next_token_logits                         # 상위 k개는 원래 로짓 유지
)
topk_probas = torch.softmax(new_logits, dim=0)
# closer: 0.0615, forward: 0.5775, toward: 0.3610, 나머지 모두 0.0
```

- **마스킹 원리**: 기준값(`4.51`)보다 작은 로짓을 소프트맥스 전에 **$-\infty$** 로 바꾼다 (`torch.where`). $e^{-\infty} = 0$ 이므로 제외된 토큰의 확률은 정확히 `0` 이 되고, 남은 $k$개 토큰의 확률 합이 `1` 이 된다 (5장 코잘 어텐션 마스킹과 동일한 원리).
- **온도와 함께 쓰면**: 마스킹된 토큰은 $-\infty / T = -\infty$ 이므로 온도를 아무리 높여도 `pizza` 는 절대 선택되지 않으며, 온도는 남은 $k$개 사이의 분포만 조절한다.

---

### 5. 생성 함수 `generate`

7장의 `generate_text_simple` 에 **탑-k 필터링**, **온도 스케일링**, **조기 종료(`eos_id`)** 를 통합한 함수다.

| 추가 매개변수 | 기본값 | 기본값일 때 | 값을 지정하면 |
|---|:---:|---|---|
| `temperature` | `0.0` | `argmax` (그리디 디코딩) | `> 0` 이면 온도로 나눈 뒤 `multinomial` 확률적 샘플링 |
| `top_k` | `None` | 후보를 제한하지 않음 | 로짓이 큰 상위 `k` 개만 후보로 남김 |
| `eos_id` | `None` | `max_new_tokens` 만큼 모두 생성 | 해당 종료 토큰이 선택되면 즉시 생성 중단 |

```python
def generate(model, idx, max_new_tokens, context_size,
             temperature=0.0, top_k=None, eos_id=None):
    for _ in range(max_new_tokens):
        idx_cond = idx[:, -context_size:]
        with torch.no_grad():
            logits = model(idx_cond)
        logits = logits[:, -1, :]

        if top_k is not None:                    # (1) 탑-k 필터링 먼저 적용
            top_logits, _ = torch.topk(logits, top_k)
            min_val = top_logits[:, -1]
            logits = torch.where(
                logits < min_val,
                torch.tensor(float('-inf')).to(logits.device),
                logits
            )

        if temperature > 0.0:                    # (2) 온도 스케일링 + 확률적 샘플링
            logits = logits / temperature
            probs = torch.softmax(logits, dim=-1)
            idx_next = torch.multinomial(probs, num_samples=1)
        else:                                    # 온도 0 -> 그리디 디코딩
            idx_next = torch.argmax(logits, dim=-1, keepdim=True)

        if idx_next == eos_id:                   # EoS 토큰을 만나면 조기 종료
            break
        idx = torch.cat((idx, idx_next), dim=1)
    return idx
```

- **적용 순서**: **탑-k 필터링 → 온도 스케일링** 순서다. $-\infty$ 는 온도로 나눠도 여전히 $-\infty$ 이므로 마스킹이 유지된다.
- **온도 0과 탑-k**: 탑-k는 가장 큰 로짓을 그대로 두므로, 온도가 0이면 `top_k` 를 지정해도 `argmax` 결과는 변하지 않는다.
- **조기 종료**: 종료 토큰(`eos_id`)이 선택되면 `idx` 에 이어 붙이기 전에 `break` 하므로 반환 결과에 종료 토큰은 포함되지 않는다.

---

## Part 2. 가중치 저장과 로드

### 6. `state_dict` 저장과 로드

- **`state_dict`**: 층 이름을 키(key)로, 해당 층의 파라미터 텐서를 값(value)으로 갖는 파이썬 딕셔너리. 파이토치는 모델 객체 전체보다 **`state_dict` 만 저장** 하는 방식을 권장한다.
- **구조는 저장되지 않음**: `.pth` 파일에는 파라미터 숫자 값만 있고 모델 구조는 없다. 따라서 저장할 때와 **똑같은 설정으로 모델 객체를 먼저 생성** 한 뒤 `load_state_dict` 로 값을 채워 넣는다.

```python
# 저장
torch.save(model.state_dict(), "model.pth")

# 로드 (추론용)
model = GPTModel(GPT_CONFIG_124M)
model.load_state_dict(torch.load("model.pth", map_location=device))
model.eval()   # 추론 시 드롭아웃 비활성화
```

---

### 7. 옵티마이저 상태와 체크포인트

중단한 훈련을 이어 가려면 모델 가중치만으로는 부족하다. **AdamW** 같은 옵티마이저는 파라미터마다 지난 그래디언트의 **이동 평균(1차·2차 모멘트)** 을 저장해 업데이트 폭을 조절하기 때문이다. 이 상태 없이 새 옵티마이저로 재개하면 수렴이 흔들리거나 실패할 수 있다.

```python
# 체크포인트 저장 (모델 + 옵티마이저)
torch.save({
    "model_state_dict": model.state_dict(),
    "optimizer_state_dict": optimizer.state_dict(),
}, "model_and_optimizer.pth")

# 체크포인트 복원 순서 (5단계)
checkpoint = torch.load("model_and_optimizer.pth", map_location=device)
model = GPTModel(GPT_CONFIG_124M)                                        # ① 같은 설정으로 모델 생성
model.load_state_dict(checkpoint["model_state_dict"])                    # ② 모델 상태 로드
optimizer = torch.optim.AdamW(model.parameters(), lr=5e-4, weight_decay=0.1)  # ③ 복원 모델로 옵티마이저 생성
optimizer.load_state_dict(checkpoint["optimizer_state_dict"])            # ④ 옵티마이저 상태 로드
model.train()                                                            # ⑤ 훈련 모드로 전환
```

| 저장 방식 | 파일에 저장되는 것 | 용도 | 로드 후 모드 |
|---|---|---|---|
| **가중치만** | 모델의 `state_dict` | 추론 (텍스트 생성) | `model.eval()` — 드롭아웃 끔 |
| **체크포인트** | 모델 + 옵티마이저의 `state_dict` | 훈련 재개 | `model.train()` — 드롭아웃 동작 |

---

## Part 3. 오픈AI 가중치 로드

### 8. 공개 가중치를 쓰는 이유

- GPT-2 규모를 대규모 데이터로 직접 사전 훈련하려면 수만~수십만 달러의 막대한 비용이 든다.
- 오픈AI가 공개한 GPT-2 가중치는 7장에서 우리가 구현한 `GPTModel` 과 구조가 같으므로, 이를 그대로 로드하면 **훈련 비용 없이 일관된 텍스트 생성** 이 가능하며 10~11장 분류 미세 튜닝의 초기 가중치(파운데이션 모델)로 활용할 수 있다.

---

### 9. GPT-2 크기별 설정

오픈AI가 공개한 4가지 GPT-2 모델은 구조가 같고 아래 3개 하이퍼파라미터(`emb_dim`, `n_layers`, `n_heads`)만 다르다.

| 모델 | 파라미터 수 | 임베딩 차원 (`emb_dim`) | 트랜스포머 블록 수 (`n_layers`) | 어텐션 헤드 수 (`n_heads`) |
|---|:---:|:---:|:---:|:---:|
| **스몰 (이 장에서 로드)** | 1억 2,400만 개 | 768 | 12 | 12 |
| **미디엄** | 3억 5,500만 개 | 1,024 | 24 | 16 |
| **라지** | 7억 7,400만 개 | 1,280 | 36 | 20 |
| **엑스엘** | 15억 5,800만 개 | 1,600 | 48 | 25 |

8장 설정에서 GPT-2 스몰 가중치를 로드하기 위해 **반드시 고쳐야 하는 2가지 설정**:

| 설정 | 8장 | 로드용 | 고치는 이유 |
|---|:---:|:---:|---|
| **`context_length` (문맥 길이)** | `256` | **`1,024`** | 원본 GPT-2 위치 임베딩(`wpe`)은 1,024개 위치로 훈련되어 크기를 맞춰야 함 |
| **`qkv_bias` (쿼리·키·값 편향)** | `False` | **`True`** | 최근 LLM은 생략하지만 원본 GPT-2는 편향을 사용해 훈련했으므로 파라미터가 필요함 |

---

### 10. 가중치 대입 `load_weights_into_gpt`

오픈AI 구현(텐서플로)과 직접 구현한 파이토치 모델은 층 이름과 행렬 배치가 다르므로, 크기 검사 함수 `assign` 을 거쳐 하나씩 매핑한다.

| 공개 가중치의 키 (`params`) | 직접 구현한 모델의 층 (`gpt`) | 처리 방법 |
|---|---|---|
| `wpe` / `wte` | 위치 임베딩 / 토큰 임베딩 | 그대로 대입 |
| `blocks → attn → c_attn` | 쿼리·키·값 Linear 층 3개 | `np.split(..., 3, axis=-1)` 로 3등분, **가중치는 전치(`.T`)** |
| `blocks → attn → c_proj` | 어텐션 출력 투영 층 (`out_proj`) | **가중치는 전치(`.T`)**, 편향은 그대로 |
| `blocks → mlp → c_fc, c_proj` | 피드 포워드 Linear 층 2개 | **가중치는 전치(`.T`)**, 편향은 그대로 |
| `blocks → ln_1, ln_2 → g, b` | 블록 층 정규화 2개 (`scale`, `shift`) | 1차원 벡터라 그대로 대입 |
| `g` / `b` (최상위) | 최종 층 정규화 (`final_norm`) | 그대로 대입 |
| `wte` (재사용) | 출력층 (`out_head.weight`) | **전치하지 않고 그대로 대입 — 가중치 묶기(Weight Tying)** |

- **전치(`.T`) 이유**: 파이토치 `nn.Linear` 는 출력 뉴런 하나당 가중치를 **행** 에 저장하지만, 오픈AI 배열은 **열** 에 저장하기 때문이다.
- **크기 검사(`assign`)의 한계**: 쿼리·키·값 가중치는 `768 × 768` 정방행렬이므로 전치를 빼먹어도 크기 검사를 통과한다. 이런 실수는 최종적으로 **텍스트를 생성해 보아야** 드러난다.
- **가중치 묶기(Weight Tying)**: GPT-2는 입력 토큰 임베딩과 출력층에 `wte` 행렬(`50257 × 768`)을 공유한다. 두 행렬의 모양이 같으므로 출력층은 `Linear` 층이지만 전치하지 않는다.

---

### 11. 로드 실행과 검증

`download_and_load_gpt2` (텐서플로로 체크포인트 읽기만 수행, 실행은 파이토치)로 받은 가중치를 대입한 뒤, 시작 문맥 `"Every effort moves you"` 로 생성 결과를 비교한다 (시드 123).

| 모델의 가중치 | 선택 방식 | 시작 문맥 `"Every effort moves you"` 뒤에 생성된 텍스트 |
|---|---|---|
| 난수로 초기화 | 그리디 디코딩 | `rentingetic wasnم refres RexMeCHicular stren Mortgage TT remember gard …` |
| 난수로 초기화 | 후보 수 25, 온도 1.4 | `Everyiliaralso stabbed OrleansAllowsean 52anche crime winter unbeaten …` |
| **GPT-2 스몰** | **후보 수 50, 온도 1.5** | **`toward finding an ideal new way to practice something! What makes us want to be on top of that?`** |

- 높은 온도(`1.5`)와 넓은 후보(`50`)에서도 문법에 맞고 뜻이 통하는 새 문장(소설에 없는 문장)이 생성되므로, 전치 누락 같은 실수 없이 가중치가 완벽히 로드되었음이 검증된다.

---

## 장 전체 정리 및 셀프 체크 퀴즈

<details><summary>Q1. 온도 스케일링에서 온도를 0.1로 낮추면, 혹은 5로 높이면 확률 분포가 어떻게 변하는가?</summary>

- **온도 0.1 (낮음)**: 로짓 간 차이가 10배로 커져 가장 큰 로짓의 토큰에 확률이 집중된다 (일관성 증가, 그리디와 유사).
- **온도 5 (높음)**: 로짓 간 차이가 1/5로 줄어 모든 토큰에 확률이 고르게 분산된다 (다양성 증가, 엉뚱한 토큰 선택 가능성 증가).

</details>

<details><summary>Q2. 탑-k 샘플링에서 후보 밖 토큰을 0이 아니라 음의 무한대(-inf)로 바꾸는 이유는?</summary>

소프트맥스 계산 시 $e^0 = 1$ 이 되어 오히려 확률이 남아버리지만, $e^{-\infty} = 0$ 이 되어야 해당 토큰의 확률이 정확히 `0` 이 되고 남은 $k$개 토큰의 확률 합이 `1` 이 되기 때문이다.

</details>

<details><summary>Q3. 훈련을 중단했다가 이어서 재개할 때 모델의 state_dict만 저장하면 안 되는 이유는?</summary>

AdamW 같은 옵티마이저는 파라미터별 그래디언트 이동 평균 상태를 유지한다. 옵티마이저의 `state_dict` 없이 새로 시작하면 이동 평균이 초기화되어 수렴이 흔들리거나 실패할 수 있으므로, 모델과 옵티마이저 상태를 함께 저장한 **체크포인트** 가 필요하다.

</details>

<details><summary>Q4. 오픈AI GPT-2 가중치를 로드할 때 Linear 층은 전치(.T)하지만 출력층(out_head)에 wte를 넣을 때는 전치하지 않는 이유는?</summary>

GPT-2는 입력 토큰 임베딩과 출력층을 공유하는 **가중치 묶기(Weight Tying)** 를 사용하며, `wte` 의 크기(`50257 × 768`)가 파이토치 `out_head.weight` 의 크기(`50257 × 768`)와 이미 정확히 일치하기 때문이다.

</details>
