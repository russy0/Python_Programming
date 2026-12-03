# 08_exception

> 예외 처리 실습

## 📚 Exercises

| # | File             | Topics                                         |
|---|------------------|------------------------------------------------|
| 1 | [ex1.py](ex1.py) | `try` / `except` / `else` / `finally`, `raise` |

## 🔑 Key Concepts

- **문법 오류(SyntaxError)**: 실행 전에 발생 / **예외(Exception)**: 실행 중에 발생
- **자주 만나는 예외**
  - `ZeroDivisionError`: 0으로 나눌 때
  - `IndexError`: 범위를 벗어난 인덱스
  - `ValueError`: 값의 형식이 맞지 않을 때 (`int("abc")`)
  - `KeyError`: 딕셔너리에 없는 키
  - `TypeError`: 자료형이 맞지 않는 연산 (`1 + "a"`)
- **try-except**: 예외 발생 시 나머지 코드를 건너뛰고 except로 이동
- **else**: 예외가 없을 때만 실행 / **finally**: 항상 실행
- **raise**: 예외를 직접 발생시킴
- 구체적인 예외 종류를 지정해서 처리하는 것을 권장
