# Python Programming

[![Language](https://img.shields.io/badge/language-Python-blue.svg)](https://en.wikipedia.org/wiki/Python_(programming_language))
[![IDE](https://img.shields.io/badge/IDE-PyCharm-black.svg)](https://www.jetbrains.com/pycharm/)
[![version](https://img.shields.io/badge/version-3.14-orange.svg)](https://www.python.org/about/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

> 2026학년도 1학년 2학기 Python 프로그래밍 수업 실습 코드 저장소입니다.

## 📋 Overview

이 저장소는 Python 프로그래밍 수업에서 다루는 개념들을 단원별로 정리하고, 직접 작성한 실습 코드를 기록합니다.

## 🛠 Develop Environment

| item            | contents |
|-----------------|----------|
| language        | Python   |
| IDE             | PyCharm  |
| Version Control | Git      |
| version         | 3.14     |

## 📁 Project Structure

```
Py_Programming/
├── 00_io/               # 표준 입출력
├── 01_datatype/         # 자료형
├── 02_operator/         # 연산자
├── 03_control/          # 제어문
├── 04_collection/       # 컬렉션 자료형
├── 05_function/         # 함수
├── 06_module/           # 모듈과 패키지
├── 07_class/            # 클래스
├── 08_exception/        # 예외 처리
├── 09_file/             # 파일 처리, JSON
├── 10_db/               # SQLite
├── 11_openapi/          # Open API
├── 12_web/              # Streamlit
├── 13_openapi_project/  # 급식 조회 앱
├── 14_ai/               # Hugging Face, 파인 튜닝
├── 15_ai_text_project/  # 급식 리뷰 분석 앱
├── 16_ai_image_project/ # 캐릭터 이미지 분류 앱
└── 17_ai_test/          # 교실 물건 이미지 분류기
```

| #  | Directory                                          | Topic                                        |
|----|----------------------------------------------------|----------------------------------------------|
| 0  | [00_io](00_io/README.md)                           | 표준 입출력                                  |
| 1  | [01_datatype](01_datatype/README.md)               | 자료형                                       |
| 2  | [02_operator](02_operator/README.md)               | 연산자                                       |
| 3  | [03_control](03_control/README.md)                 | 제어문 (조건문, 반복문)                      |
| 4  | [04_collection](04_collection/README.md)           | 컬렉션 (리스트, 튜플, 딕셔너리, 집합)        |
| 5  | [05_function](05_function/README.md)               | 함수                                         |
| 6  | [06_module](06_module/README.md)                   | 모듈과 패키지                                |
| 7  | [07_class](07_class/README.md)                     | 클래스, 상속, 다형성                         |
| 8  | [08_exception](08_exception/README.md)             | 예외 처리                                    |
| 9  | [09_file](09_file/README.md)                       | 파일 처리, JSON                              |
| 10 | [10_db](10_db/README.md)                           | SQLite 데이터베이스                          |
| 11 | [11_openapi](11_openapi/README.md)                 | Open API                                     |
| 12 | [12_web](12_web/README.md)                         | Streamlit 웹앱                               |
| 13 | [13_openapi_project](13_openapi_project/README.md) | 프로젝트: Open API + DB + Web (급식 조회)    |
| 14 | [14_ai](14_ai/README.md)                           | Hugging Face, 파인 튜닝 (텍스트/이미지)      |
| 15 | [15_ai_text_project](15_ai_text_project/README.md) | 프로젝트: AI + DB + Web (급식 리뷰 분석)     |
| 16 | [16_ai_image_project](16_ai_image_project/README.md) | 프로젝트: AI + DB + Web (캐릭터 이미지 분류) |
| 17 | [17_ai_test](17_ai_test/README.md)                 | 교실 물건 이미지 분류기                      |

## 🚀 Getting Started

### Prerequisites

- Python 3.14 이상
- PyCharm (또는 Python을 지원하는 IDE)
- [uv](https://docs.astral.sh/uv/) (패키지 관리)

### Build & Run

```bash
git clone https://github.com/russy0/Py_Programming.git
cd Py_Programming
uv sync                       # pyproject.toml 의존성 설치
uv run python <filePath>      # 일반 예제 실행
uv run streamlit run <filePath>  # Streamlit 앱 실행 (12_web 이후)
```

### API Key

Open API를 사용하는 예제(11, 13, 15)는 루트에 `.env` 파일이 필요합니다. [11_openapi/.env.example](11_openapi/.env.example) 참고

### Dependencies

`requests`, `python-dotenv`, `pandas`, `streamlit`, `transformers`, `torch`, `torchvision`, `pillow`

## 📄 License

이 프로젝트는 [MIT License](LICENSE)를 따릅니다.