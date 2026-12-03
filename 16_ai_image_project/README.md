# 16_ai_image_project

> AI + DB + Web 연동 프로젝트: 🐧 이미지 파일 분류 (뽀로로 / 크롱 / 포비)

## 📚 Modules

| File                               | Role                          |
|------------------------------------|-------------------------------|
| [app.py](app.py)                   | 메인 모듈 (Streamlit 웹 화면) |
| [character_ai.py](character_ai.py) | 파인 튜닝한 이미지 분류 모델  |
| [character_db.py](character_db.py) | 캐릭터 / 인식 기록 DB 처리    |

## 🔄 Flow

1. 이미지 파일 선택 → AI가 분류 → 분류 결과와 사진 경로를 DB에 저장
2. **이미지 검색**: 분류(전체 / 뽀로로 / 크롱 / 포비)로 DB 검색 → 표에서 행을 선택하면 사진 표시

## ▶️ Run

`model/`에 [14_ai/ex7.py](../14_ai/ex7.py)로 만든 이미지 분류 모델 파일(`model.safetensors` 포함)을 복사한 뒤

```bash
cd 16_ai_image_project
streamlit run app.py
```

## 🔑 Key Concepts

- **@st.cache_resource**: 모델을 한 번만 불러와 재사용
- **st.dataframe(on_select="rerun")**: 행 선택 시 Rerun 되며 선택한 행 번호를 받음
- **DB 테이블**: 캐릭터 테이블 + 인식 기록 테이블 (`id`, `name`, `score`, `image_path`)
