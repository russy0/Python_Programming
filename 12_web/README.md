# 12_web

> Streamlit 웹앱 기초 실습

## 📚 Exercises

| # | File             | Topics                                                      |
|---|------------------|-------------------------------------------------------------|
| 1 | [ex1.py](ex1.py) | 텍스트/데이터 출력, 차트, 입력 위젯, 상태 메시지, 세션 상태 |

## ▶️ Run

```bash
streamlit run 12_web/ex1.py
```

브라우저에서 http://localhost:8501 접속

## 🔑 Key Concepts

- **Streamlit**: 파이썬만으로 웹앱을 만드는 프레임워크 (HTML/CSS/JS 불필요)
- 위젯을 조작하면 **스크립트 전체가 처음부터 다시 실행(Rerun)** 됨
- **텍스트**: `st.title`, `st.header`, `st.text`, `st.markdown`, `st.write`
- **데이터**: `st.dataframe`, `st.table`, `st.json`
- **차트**: `st.line_chart`, `st.bar_chart`
- **입력 위젯**: `st.text_input`, `st.number_input`, `st.slider`, `st.selectbox`, `st.radio`, `st.checkbox`, `st.date_input`
- **상태 메시지**: `st.success`, `st.info`, `st.warning`, `st.error`
- **st.session_state**: Rerun 되어도 값을 유지
