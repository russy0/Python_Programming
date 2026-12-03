# 14_ai

> Hugging Face 모델 사용과 파인 튜닝 실습

## 📚 Exercises

| # | File             | Topics                                                    |
|---|------------------|-----------------------------------------------------------|
| 1 | [ex1.py](ex1.py) | `pipeline`으로 텍스트 분류 모델 사용                      |
| 2 | [ex2.py](ex2.py) | 텍스트 분류 파인 튜닝 (급식 리뷰 긍정/부정, KoELECTRA)    |
| 3 | [ex3.py](ex3.py) | 파인 튜닝한 텍스트 분류 모델 불러오기                     |
| 4 | [ex4.py](ex4.py) | 텍스트 생성 파인 튜닝 (디미고 문장, KoGPT2)               |
| 5 | [ex5.py](ex5.py) | 파인 튜닝한 텍스트 생성 모델 불러오기                     |
| 6 | [ex6.py](ex6.py) | `pipeline`으로 이미지 분류 모델 사용 (ViT)                |
| 7 | [ex7.py](ex7.py) | 이미지 분류 파인 튜닝 (뽀로로 / 크롱 / 포비), 데이터 증강 |
| 8 | [ex8.py](ex8.py) | 파인 튜닝한 이미지 분류 모델 불러오기                     |

## 📁 Data & Models

| Path                                  | Contents                         |
|---------------------------------------|----------------------------------|
| `data/positive.json`, `negative.json` | 급식 리뷰 긍정/부정 문장 각 50개 |
| `data/dimigo.json`                    | 디미고 관련 문장 50개            |
| `images/`                             | 이미지 분류 테스트용 사진        |
| `model/my_sentiment_model/`           | ex2 결과 (텍스트 분류)           |
| `model/my_text_generation_model/`     | ex4 결과 (텍스트 생성)           |
| `model/my_image_model/`               | ex7 결과 (이미지 분류)           |

> `*.safetensors` 모델 가중치는 용량 때문에 Git에서 제외되므로, ex2 / ex4 / ex7을 실행해서 직접 생성해야 합니다.

## 🤖 Base Models

| Task        | Model                                                                                                         |
|-------------|---------------------------------------------------------------------------------------------------------------|
| 텍스트 분류 | [monologg/koelectra-small-v3-discriminator](https://huggingface.co/monologg/koelectra-small-v3-discriminator) |
| 텍스트 생성 | [skt/kogpt2-base-v2](https://huggingface.co/skt/kogpt2-base-v2)                                               |
| 이미지 분류 | [google/vit-base-patch16-224](https://huggingface.co/google/vit-base-patch16-224)                             |

## 🔑 Key Concepts

- **Hugging Face**: 학습된 AI 모델을 공유하는 사이트
- **pipeline("작업", model="모델")**: 모델을 내려받아 로컬에서 바로 사용 (최초 1회 다운로드 후 캐시)
- **파인 튜닝**: 사전 학습된 모델을 내 데이터로 추가 학습 → 적은 데이터, 짧은 시간
- **학습 순서**: 데이터 준비 → 모델/토크나이저 불러오기 → 학습 (예측 → 오차 → 수정) → 저장 후 다시 불러오기
- **train / test 분리**: 평가용 데이터는 학습에 절대 사용하지 않음
  - 학습 정확도는 높은데 평가 정확도가 낮으면 **과적합**
- **분류 vs 생성**: 분류는 정답 label을 맞히고, 생성은 다음 토큰을 맞힘 (문장 자체가 정답)
- **ViT**: 이미지를 16x16 patch로 잘라 트랜스포머로 처리
- **데이터 증강**: 좌우 뒤집기, 회전, 확대, 밝기/대비 변화로 학습 사진을 늘림
