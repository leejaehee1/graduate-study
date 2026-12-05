# 컴퓨터 특론

컴퓨터 특론 과목 학습 내용을 정리합니다. 교재 *밑바닥부터 만들면서 배우는 LLM* (Build a Large Language Model From Scratch) 기반입니다.

## 목차

| 장 | 주제 |
|---|---|
| [1장. LLM 이해하기](./01-understanding_LLM.md) | 다음 토큰 예측, 사전 훈련·미세 튜닝, 트랜스포머, BERT vs GPT |
| [2장. 텍스트 토큰화](./02-tokenize.md) | 임베딩, 어휘사전, 특수 토큰, BPE |
| [3장. 데이터 샘플링과 임베딩](./03-sampling_embedding.md) | 슬라이딩 윈도, 데이터 로더, 토큰·위치 임베딩 |
| [4장. 셀프 어텐션](./04-self_attention.md) | 점곱·소프트맥스·문맥 벡터, 쿼리·키·값, 스케일드 점곱 어텐션 |
| [5장. 코잘·멀티 헤드 어텐션](./05-causal_multihead_attention.md) | 코잘 마스크, 드롭아웃, 멀티 헤드 어텐션 |
| [6장. GPT 구성 요소](./06-gpt_components.md) | 층 정규화, GELU, 피드 포워드, 숏컷 연결 |
| [7장. 트랜스포머 블록과 GPT 완성](./07-transformer_block_gpt.md) | 트랜스포머 블록, 사전·사후 층 정규화, GPTModel, 가중치 공유, 그리디 디코딩 |
| [8장. 생성 평가와 사전 훈련](./08-evaluation_pretraining.md) | 크로스 엔트로피 손실, 혼잡도(Perplexity), 데이터 로더, 사전 훈련 루프, AdamW와 과대적합 |
| [9장. 디코딩 전략과 가중치 로드](./09-decoding_weights.md) | 확률적 샘플링, 온도 스케일링, 탑-k 샘플링, `generate`, `state_dict`·체크포인트, 오픈AI GPT-2 가중치 로드 |
| [10장. 분류 미세 튜닝 준비](./10-classification_finetuning_prep.md) | 지시 vs 분류 미세 튜닝, SMS 스팸 데이터셋 언더샘플링·분할, `SpamDataset` 패딩(`50256`), GPT-2 베이스 초기화 |
| [11장. 분류 헤드와 훈련](./11-classification_head_training.md) | 분류 헤드 교체(`50257 → 2`), 층 동결(5.7%), 마지막 토큰 로짓, 대리 손실, `train_classifier_simple` (테스트 95.67%), `classify_review` |

---

## 📝 실습 과제

> ✅ **2026-11-16(월) 8장 실습 과제 제출 완료**

<details><summary>📋 지난 실습 과제 가이드 보기</summary>

| 과제명 | 마감일 | 제출처 · 파일명 | 가이드 링크 |
|---|---|---|---|
| **8장 실습 과제** (새로운 훈련 텍스트 GPT 훈련 및 보고) | **2026-11-16(월)** 완료 | `hello0048@hanyang.ac.kr`<br>`8장실습과제_사번_이름.zip` (`.ipynb` + `.docx` + `.txt`) | **[8장 실습 과제 완벽 가이드](./08-evaluation_pretraining.md#_12-8장-실습-과제-완벽-가이드-마감-11월-16일)** |

</details>

---

## 중간고사

> ✅ **2026-10-20(화) 중간고사 완료** (범위: 1장 ~ 5장)

<details><summary>📋 지난 중간고사 범위 및 대비 자료 보기</summary>

| 항목 | 내용 |
|---|---|
| **시험일** | **2026-10-20(화)** 완료 |
| **범위** | **1장 ~ 5장**, 25문항 (각 장 연습 문제 출제) |
| **대비 자료** | [중간고사 대비 — 공지 범위, 연습 문제 10개, 예상 100제 요약](./midterm-review.md) |

</details>
