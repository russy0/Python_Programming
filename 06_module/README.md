# 06_module

> 모듈과 패키지 실습

## 📚 Exercises

| # | File                                | Topics                                       |
|---|-------------------------------------|----------------------------------------------|
| 1 | [ex1.py](ex1.py)                    | 표준 라이브러리, 써드 파티, 사용자 정의 모듈 |
| 2 | [ex2.py](ex2.py)                    | 패키지, `__init__.py`, re-export             |
| - | [mymath.py](mymath.py)              | 사용자 정의 모듈                             |
| - | [mypackage/](mypackage/__init__.py) | 사용자 정의 패키지                           |

## 🔑 Key Concepts

- **모듈**: 함수, 클래스, 변수를 모아놓은 파이썬 파일 한 개
- **패키지**: 여러 모듈을 디렉터리 단위로 묶은 것 (패키지 → 모듈 → 함수/클래스/변수)
- **import 방법**
  - `import math`, `import math as m`
  - `from math import sqrt, pi`
  - `from mypackage.mymath import add`
- **표준 라이브러리**: `math`, `sys` 등 파이썬 기본 제공
- **써드 파티**: `pip install requests`로 설치 ([PyPI](https://pypi.org/))
- **`if __name__ == "__main__":`**: 모듈을 직접 실행했을 때만 동작
- **`__init__.py`**: 패키지 로드 시 실행되는 초기화 파일, re-export에 사용
- **`__pycache__`**: import 시 컴파일된 바이트코드(`.pyc`) 캐시
