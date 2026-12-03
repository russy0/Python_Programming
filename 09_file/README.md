# 09_file

> 파일 처리와 JSON 실습

## 📚 Exercises

| # | File             | Topics                                                  |
|---|------------------|---------------------------------------------------------|
| 1 | [ex1.py](ex1.py) | 파일 열기/쓰기/읽기, `with`문, 파일 모드 (r, w, a)      |
| 2 | [ex2.py](ex2.py) | JSON 직렬화/역직렬화 (`dumps`, `loads`, `dump`, `load`) |

## 🔑 Key Concepts

### 파일

- **open(경로, 모드, encoding="utf-8")**: 한글이 깨지지 않도록 encoding 지정
- **모드**: `r` 읽기 (없으면 에러), `w` 쓰기 (기존 내용 삭제), `a` 추가
- **with문**: 블록을 벗어나면 자동으로 `close()`
- **read()**: 전체를 문자열로 / **readlines()**: 줄 단위 리스트로 / **for문**: 한 줄씩
- **FileNotFoundError**: 없는 파일을 `r` 모드로 열 때 발생

### JSON

- 키는 반드시 큰따옴표, 마지막 항목 뒤 콤마 X, 주석 X
- **직렬화**: `json.dumps(객체)` → 문자열, `json.dump(객체, f)` → 파일
- **역직렬화**: `json.loads(문자열)` → 객체, `json.load(f)` → 객체
- **ensure_ascii=False**: 한글 그대로 출력 / **indent=4**: 보기 좋게 들여쓰기
