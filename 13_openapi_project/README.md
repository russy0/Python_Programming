# 13_openapi_project

> Open API + DB + Web 연동 프로젝트: 🍚 급식 조회 앱

## 📚 Modules

| File                       | Role                              |
|----------------------------|-----------------------------------|
| [app.py](app.py)           | 메인 모듈 (Streamlit 웹 화면)     |
| [meal_api.py](meal_api.py) | 나이스 급식 Open API 호출         |
| [meal_db.py](meal_db.py)   | SQLite 급식 테이블 생성/저장/조회 |

## 🔄 Flow

1. 날짜 선택 → **[급식 조회하기]** 버튼
2. 먼저 DB 조회 → DB에 없으면 API 호출 후 DB 저장
3. 화면에 급식 정보 출력

## ▶️ Run

`.env`에 `NEIS_API_KEY`를 설정한 뒤 ([11_openapi](../11_openapi/README.md) 참고)

```bash
cd 13_openapi_project
streamlit run app.py
```

## 🔑 Key Concepts

- **모듈 분리**: 화면 / API / DB 역할별로 파일을 나눔
- **캐싱 전략**: DB에 저장된 데이터는 API를 다시 호출하지 않음
- **executemany()**: 하루 조/중/석식 여러 건을 한 번에 저장
- 급식이 없는 날은 API 결과 코드 `INFO-200`
