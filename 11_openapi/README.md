# 11_openapi

> Open API 호출 실습

## 📚 Exercises

| # | File             | Topics                                                   |
|---|------------------|----------------------------------------------------------|
| 1 | [ex1.py](ex1.py) | 랜덤 강아지/고양이 사진, 대학 검색, 날씨 (인증키 불필요) |
| 2 | [ex2.py](ex2.py) | 기상청 초단기실황, 나이스 급식 조회 (인증키 필요)        |

## 🔐 API Key 설정

[.env.example](.env.example)을 참고해서 `.env` 파일을 만들고 인증키를 입력합니다. (`.env`는 Git에 올리지 않음)

```
DATA_API_KEY=공공데이터포털_인증키
NEIS_API_KEY=나이스_인증키
```

- [공공데이터 포털](https://www.data.go.kr/) - 기상청 단기예보 조회서비스
- [나이스 교육정보 개방 포털](https://open.neis.go.kr/) - 급식식단정보

## 🔑 Key Concepts

- **API**: 프로그램 간에 기능이나 데이터를 주고받기 위한 규칙
- **Open API 사용 순서**: 서비스 확인 → 사용 신청 → 인증키 발급 → 요청 → 응답 (XML / JSON)
- **requests.get(url, params=..., timeout=10)**: HTTP GET 요청
- **response.json()**: JSON 응답을 파이썬 객체로 변환
- **python-dotenv**: `load_dotenv()` + `os.getenv()`로 인증키를 코드와 분리

### 사용한 API

| API                 | URL                                            |
|---------------------|------------------------------------------------|
| Dog API             | https://dog.ceo                                |
| The Cat API         | https://thecatapi.com                          |
| University Domains  | https://github.com/Hipo/university-domains-list |
| Open-Meteo          | https://open-meteo.com                         |
| 기상청 초단기실황   | https://www.data.go.kr                         |
| 나이스 급식식단정보 | https://open.neis.go.kr                        |
