# 10_db

> SQLite 데이터베이스 실습

## 📚 Exercises

| # | File             | Topics                                  |
|---|------------------|-----------------------------------------|
| 1 | [ex1.py](ex1.py) | `sqlite3`, CRUD, DAO 클래스 (`Student`) |

## 🔑 Key Concepts

- **SQLite**: 서버 없이 파일 하나에 저장하는 가벼운 관계형 DB (`sqlite3` 기본 내장)
- **사용 순서**: `connect()` → `cursor()` → `execute()` → `commit()` → `close()`
- **기본 SQL**: `CREATE TABLE`, `INSERT`, `SELECT`, `UPDATE`, `DELETE`
- **Placeholder `?`**: 값은 튜플로 따로 전달 → **SQL Injection 방지**
- **DAO (Data Access Object)**: 테이블 처리를 클래스 하나로 감싸서 관리
