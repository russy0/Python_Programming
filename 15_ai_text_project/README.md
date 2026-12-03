# 15_ai_text_project

> AI + DB + Web 연동 프로젝트: 🍚 급식 조회 + 리뷰 분석 앱

## 📚 Modules

| File                         | Role                                   |
|------------------------------|----------------------------------------|
| [app.py](app.py)             | 메인 모듈 (Streamlit 웹 화면)          |
| [meal_api.py](meal_api.py)   | 나이스 급식 Open API 호출              |
| [meal_db.py](meal_db.py)     | 급식 DB 처리                           |
| [review_ai.py](review_ai.py) | 파인 튜닝한 모델로 리뷰 긍정/부정 분류 |
| [review_db.py](review_db.py) | 리뷰 DB 처리                           |

## 🔄 Flow

1. **급식 조회**: 날짜 선택 → DB 조회 → 없으면 API 호출 후 DB 저장
2. **리뷰 작성**: 리뷰 입력 → AI가 긍정/부정과 확률 계산 → DB 저장
3. **리뷰 검색**: 분류(전체 / 긍정 / 부정)와 날짜로 검색

## ▶️ Run

- `.env`에 `NEIS_API_KEY` 설정 ([11_openapi](../11_openapi/README.md) 참고)
- `model/`에 [14_ai/ex2.py](../14_ai/ex2.py)로 만든 감정 분류 모델 파일(`model.safetensors` 포함) 복사

```bash
cd 15_ai_text_project
streamlit run app.py
```

## 🔑 Key Concepts

- **@st.cache_resource**: 모델을 한 번만 불러오고 Rerun / 다른 세션에서도 재사용
- **st.form(clear_on_submit=True)**: 저장 버튼을 눌렀을 때만 한 번에 처리하고 입력창 비우기
