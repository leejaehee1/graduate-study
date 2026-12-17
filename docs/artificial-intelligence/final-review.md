# 인공지능 기말고사 범위 및 핵심 정리 (실습 전 범위)

> 한양대학교 공학대학원 컴퓨터공학 · 인공지능  
> **시험일**: **2026-12-15(화)** 완료 (이론 미출제 · **실습 100% 출제**, 총 **8문제 중 5문제 힌트 공개**)  
> 돌아가기: [인공지능 목차](./index.md)

---

## 📌 목차

1. [교수님 공개 출제 힌트 5선 (주차별)](#_1-교수님-공개-출제-힌트-5선-주차별)
2. [추가 출제 대비 핵심 개념 정리](#_2-추가-출제-대비-핵심-개념-정리)
3. [계산 문제 3종 핵심 공식 요약](#_3-계산-문제-3종-핵심-공식-요약)
4. [실습 코드 핵심 패턴 요약](#_4-실습-코드-핵심-패턴-요약)

---

## 1. 교수님 공개 출제 힌트 5선 (주차별)

총 **8문제** 중 수업 중 교수님이 직접 언급한 **5개 핵심 출제 포인트** 이다.

| 번호 | 수업 일자 | 공개 힌트 | 핵심 암기 포인트 | 복습 노트 |
| :---: | :---: | :--- | :--- | :---: |
| **1** | 9월 21일 | **YOLO 평가 지표** | **IoU** (교집합 / 합집합), **Precision · Recall**, **AP · mAP** (`mAP@0.5`, `mAP@0.5:0.95`) | [실무 프로젝트 1](./04-YOLO.md) |
| **2** | 9월 21일 | **실습 코드** | YOLO 추론(`YOLO('yolo11n.pt')`, `model.predict()`), 학습(`model.train(data=..., epochs=..., imgsz=...)`) 및 하이퍼파라미터 | [실무 프로젝트 1](./04-YOLO.md) · [2](./06-YOLO-finetuning.md) |
| **3** | 10월 12일 | **YOLO 파일 구조 & YOLO11n 구조** | 데이터셋 폴더 구조(`images/train,val`, `labels/train,val`, `data.yaml`) 및 **YOLO11n 구조(Backbone / Neck / Head, 볼드체 핵심 모듈)** | [실무 프로젝트 2](./06-YOLO-finetuning.md) |
| **4** | 11월 10일 | **NLP 토큰화 실습 코드** | 단어/서브워드 토큰화, `AutoTokenizer.from_pretrained(...)`, 특수 토큰 **`[CLS]` · `[SEP]`**, 토큰 ID 변환 | [실무 프로젝트 3](./11-nlp-basics.md) |
| **5** | 12월 1일 | **Self-Attention Output 가중치 계산** | $Q, K, V$ 행렬 기반 **Scaled Dot-Product Attention** 단계별 계산 (`내적 → 스케일링 → Softmax → V 가중합`) | [실무 프로젝트 4](./12-attention-llm.md) |

---

## 2. 추가 출제 대비 핵심 개념 정리

### 2.1 Computer Vision · YOLO 핵심

- **CNN 연산 및 풀링(Pooling)**:
  - **합성곱(Convolution)**: 커널(필터)이 입력 특징 맵 위를 슬라이딩하며 **내적** 으로 지역 특징(엣지·질감·패턴) 추출.
  - **풀링(Max / Average Pooling)**: 공간 해상도를 축소해 파라미터 수와 연산량을 줄이고 위치 변화에 강인한 특징 유지.
- **YOLO 3단 아키텍처 (Backbone / Neck / Head)**:
  - **Backbone**: 입력 이미지에서 다중 스케일 특징 맵 추출 (예: `Conv`, `C3k2`, `SPPF`, `C2PSA`).
  - **Neck**: 서로 다른 크기의 특징 맵을 융합해 작은 객체~큰 객체 탐지 성능 향상 (FPN/PAN 구조, `Upsample`, `Concat`).
  - **Head (`Detect`)**: 최종 바운딩 박스 좌표(`x, y, w, h`), 객체 신뢰도, 클래스 확률 예측.
- **YOLO 데이터셋 파일 구조**:
  ```text
  dataset/
  ├── data.yaml          # train/val 경로, 클래스 수(nc), 클래스 이름(names)
  ├── images/
  │   ├── train/         # 학습 이미지
  │   └── val/           # 검증 이미지
  └── labels/
      ├── train/         # 각 이미지 대응 .txt (class_id x_center y_center width height, 0~1 정규화)
      └── val/
  ```

### 2.2 NLP · Transformer · LLM 핵심

- **BERT 특수 토큰**:
  - **`[CLS]` (Classification)**: 문장 맨 앞에 붙으며, 문장 전체의 대표 벡터로 분류 작업에 사용.
  - **`[SEP]` (Separator)**: 문장의 끝을 표시하거나 두 문장을 구분할 때 사용.
- **BERT vs GPT 핵심 비교**:

| 구분 | BERT | GPT |
| :---: | :--- | :--- |
| **구조** | Transformer **Encoder** 기반 | Transformer **Decoder** 기반 |
| **어텐션 방향** | **양방향(Bidirectional)** 문맥 참조 | **단방향(Causal / Masked)** — 미래 토큰 마스킹 |
| **사전 학습 방식** | MLM (마스크 언어 모델) · NSP | 다음 토큰 예측 (자기회귀, Autoregressive) |
| **주요 강점** | 문맥 이해, 분류, 개체명 인식, 질의응답 | 텍스트 생성, 요약, 대화 |

- **Causal Attention (인과적 어텐션)**: 현재 토큰이 **자기보다 뒤에 나오는 미래 토큰을 보지 못하도록** 어텐션 스코어 행렬의 상삼각 부분을 $-\infty$ 로 마스킹(Softmax 후 확률 `0`)하는 기법.
- **LLM 커스터마이징(활용) 4대 기법**:
  1. **Prompt Engineering**: 가중치 수정 없이 프롬프트 설계(Zero-shot / Few-shot / CoT)만으로 출력 제어
  2. **RAG (Retrieval-Augmented Generation)**: 외부 최신 지식 DB를 검색해 프롬프트에 주입(환각 감소)
  3. **Fine-Tuning (LoRA / QLoRA 등 PEFT)**: 특정 도메인 데이터로 모델 파라미터 일부/전체를 추가 학습
  4. **Pre-Training (사전 학습)**: 대규모 말뭉치로 모델을 처음부터 학습(비용 최대)

---

## 3. 계산 문제 3종 핵심 공식 요약

### 3.1 Self-Attention Output 가중치 계산

$$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{Q K^T}{\sqrt{d_k}}\right) V$$

1. **유사도 계산 (벡터 내적)**: $S = Q K^T$
2. **스케일링**: 차원이 커져 내적 값이 폭주하는 것을 막기 위해 $\sqrt{d_k}$ 로 나눔
3. **어텐션 가중치**: 행(Row)별 **Softmax** 적용 (합이 `1` 인 확률 분포)
4. **최종 Output**: 어텐션 가중치와 $V$ 행렬의 가중합 계산

### 3.2 벡터 내적 (Dot Product)

$$\mathbf{a} \cdot \mathbf{b} = \sum_{i=1}^{n} a_i b_i = a_1 b_1 + a_2 b_2 + \cdots + a_n b_n$$

### 3.3 객체 탐지 평가 지표 (IoU · Precision · Recall · mAP)

- **IoU (Intersection over Union)**:
  $$\text{IoU} = \frac{\text{Area}(\text{Box}_{\text{pred}} \cap \text{Box}_{\text{gt}})}{\text{Area}(\text{Box}_{\text{pred}} \cup \text{Box}_{\text{gt}})}$$
- **Precision (정밀도)** = $\frac{TP}{TP + FP}$, **Recall (재현율)** = $\frac{TP}{TP + FN}$
- **AP (Average Precision)**: Precision-Recall 곡선 아래 면적(AUC)
- **mAP (mean Average Precision)**: 모든 클래스($N$개)의 AP 평균
  $$\text{mAP} = \frac{1}{N} \sum_{i=1}^{N} \text{AP}_i$$

---

## 4. 실습 코드 핵심 패턴 요약

### 4.1 YOLO 학습 및 하이퍼파라미터

```python
from ultralytics import YOLO

model = YOLO("yolo11n.pt")  # 사전 학습 가중치 로드
results = model.train(
    data="coco8.yaml",      # 데이터셋 설정 파일
    epochs=100,             # 전체 데이터셋 반복 학습 횟수
    imgsz=640,              # 입력 이미지 크기 (640x640)
    batch=16,               # 미니배치 크기
    lr0=0.01                # 초기 학습률
)
```

### 4.2 BERT 토큰화 코드

```python
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")
encoded = tokenizer(
    "Hello, BERT!",
    return_tensors="pt",    # PyTorch 텐서 반환
    padding=True,
    truncation=True
)
tokens = tokenizer.convert_ids_to_tokens(encoded["input_ids"][0])
# ['[CLS]', 'hello', ',', 'bert', '!', '[SEP]']
```
