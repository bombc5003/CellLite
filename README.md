# CellLite — 가벼운 xlsx 뷰어

엑셀(xlsx) 파일을 빠르게 열어 보고, 간단히 손보고, 인쇄하는 윈도우 도구입니다.

## 기능

열기·셀 편집, 찾기·바꾸기(Ctrl+H), 서식(굵게·기울임·밑줄·글자색·배경색·정렬·테두리·폰트 크기), 다중 시트 탭, 행·열 삽입·삭제·숨기기, 셀 병합, 인쇄 미리보기, 10개 언어 메뉴.

수식 자동 계산은 하지 않습니다. 값과 서식을 보고 편집하는 용도입니다.

## 설치

릴리스의 설치본(CellLite_Setup)을 실행하거나, 소스를 직접 실행합니다.

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

## 라이선스

MIT License. 자유롭게 쓰되 모든 책임은 사용자에게 있습니다.

Copyright (c) 2026 박병진 (Vibe Toolsmith)
