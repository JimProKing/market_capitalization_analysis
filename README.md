# 시가총액 분석 · 수집에서 정리, 요약까지 세 단계

Playwright로 네이버 증권 시가총액 페이지를 수집해 CSV로 정리하고 분석하는 연습입니다.

| 분류 | 상태 | 스택 | 바로 보기 |
| --- | --- | --- | --- |
| 데이터 · 크롤링 | 완료 | Python · Playwright · pandas | — |

## 세 단계로 나눈 작업

| 단계 | 파일 | 하는 일 |
| --- | --- | --- |
| 1 | `step_1_1.py` – `step_1_4.py` | 브라우저 실행, 시가총액 표 수집 → `output/*.json`, `*.csv` |
| 2 | `step_2_1.py` – `step_2_2.py` | 컬럼 정리 · 숫자 변환 |
| 3 | `step_3_1.py` – `step_3_2.py` | 정렬 · 요약 · 결과 저장 |

## 직접 돌려 보기

```bash
pip install playwright pandas
playwright install chromium
python step_1_4.py
```

---

**관련 저장소** · [Web_Crawling](https://github.com/JimProKing/Web_Crawling) · [python-data-structures](https://github.com/JimProKing/python-data-structures) · [OCR_Pra](https://github.com/JimProKing/OCR_Pra) · [Card_Log_Practice](https://github.com/JimProKing/Card_Log_Practice)

<sub>[JimProKing](https://github.com/JimProKing) · 이영찬 — 전체 저장소는 프로필의 프로젝트 지도에서 분야별로 볼 수 있습니다.</sub>
<!-- jpk-footer -->
