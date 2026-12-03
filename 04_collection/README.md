# 04_collection

> 컬렉션 자료형 (리스트, 튜플, 딕셔너리, 집합) 실습

## 📚 Exercises

| # | File             | Topics                                                |
|---|------------------|-------------------------------------------------------|
| 1 | [ex1.py](ex1.py) | 리스트 기초 (생성, 인덱싱, 슬라이싱, 합치기)          |
| 2 | [ex2.py](ex2.py) | 리스트 심화 (메소드, 얕은/깊은 복사, zip, 컴프리헨션) |
| 3 | [ex3.py](ex3.py) | 튜플 기초                                             |
| 4 | [ex4.py](ex4.py) | 튜플 심화 (언패킹, swap, Generator 표현식)            |
| 5 | [ex5.py](ex5.py) | 딕셔너리 기초 (해시 테이블, 정렬, lambda)             |
| 6 | [ex6.py](ex6.py) | 딕셔너리 심화 (메소드, 컴프리헨션, Counter)           |
| 7 | [ex7.py](ex7.py) | 집합 기초                                             |
| 8 | [ex8.py](ex8.py) | 집합 심화 (합집합, 교집합, 차집합, 대칭 차집합)       |

## 🔑 Key Concepts

### 자료형 비교

| 자료형 | mutable | iterable | sequence (인덱싱) | 중복       |
|--------|:-------:|:--------:|:-----------------:|:----------:|
| list   | O       | O        | O                 | O          |
| tuple  | X       | O        | O                 | O          |
| dict   | O       | O        | X                 | 키 X, 값 O |
| set    | O       | O        | X                 | X          |

### 리스트 / 튜플

- **`+` 연산**: 새로운 객체를 만듦 (원본을 바꾸려면 `append`, `extend` 사용)
- **얕은 복사 vs 깊은 복사**: 중첩 리스트는 `copy.deepcopy()`로 복사해야 안쪽까지 분리됨
- **zip**: 여러 iterable의 같은 인덱스 원소끼리 튜플로 묶음
- **List Comprehension**: `[x ** 2 for x in range(1, 11) if x % 2 == 0]`
- **Generator 표현식**: `(x for x in ...)`는 튜플이 아니라 generator, 한 번 순회하면 소진됨

### 딕셔너리

- 키는 **hashable(immutable)** 타입만 가능 (숫자, 문자열, 튜플 O / 리스트, 딕셔너리, 집합 X)
- **get**: 없는 키 조회 시 에러 대신 기본값 반환
- **sorted(d.items(), key=lambda x: x[1])**: 값 기준 정렬
- **Dict Comprehension**: `{k: v for k, v in ...}`
- **Counter**: 요소의 빈도수를 세어주는 딕셔너리 서브 클래스

### 집합

- **`|`** 합집합, **`&`** 교집합, **`-`** 차집합, **`^`** 대칭 차집합
- **issubset**: 부분집합 확인
