# 03_control

> 제어문 (조건문, 반복문) 실습

## 📚 Exercises

| # | File             | Topics                                     |
|---|------------------|--------------------------------------------|
| 1 | [ex1.py](ex1.py) | 조건문 `if` / `elif` / `else`, `match`     |
| 2 | [ex2.py](ex2.py) | `while`, `break`, `continue`, `while-else` |
| 3 | [ex3.py](ex3.py) | `for`, `range`, 문자열 순회, 구구단        |

## 🔑 Key Concepts

- **match**: C의 `switch`와 비슷, `case 'C' | 'D'`로 여러 값 매칭, `case _`는 default
- **while-else / for-else**: `break` 없이 반복이 끝났을 때만 `else` 실행
- **range(start, stop, step)**: `stop`은 포함하지 않음, `step`이 음수면 역순
- **continue**: 이번 반복만 건너뛰고 다음 반복으로
- **f-string 포맷**: `f"{i:2d}"`로 자리수 맞춰 출력
