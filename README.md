<img src="docs/images/cover.svg" alt="기업분석 리포트 툴" width="100%">

# 기업분석 리포트 툴

**회사 이름을 검색하면 공시·재무·주가·뉴스를 모아, 출처가 붙은 기업분석 리포트를 만들어 주는 웹 도구입니다.**

기업 하나를 이해하려면 DART, 뉴스, 경제 지표를 따로 찾아야 합니다. 이 과정을 한 번에 묶고, 숫자마다 "무슨 뜻이고 어디서 나왔는지"를 확인할 수 있게 했습니다.

<!-- 화면 캡처를 docs/images/ 에 넣은 뒤, 이 줄과 아래 닫는 줄을 지우면 이미지가 보입니다.
![리포트 첫 화면](docs/images/summary.png)
![실적 분석](docs/images/earnings.png)
![현금흐름 분석](docs/images/cashflow.png)
-->

## 주요 기능

| 영역 | 내용 |
| --- | --- |
| 재무 분석 | 5개년 손익·재무상태·현금흐름, 재무비율, 듀퐁 분석, 전년 대비 신호등 |
| 경쟁사 비교 | 국내 상장사 중 최대 6곳을 추천해 재무 지표와 PER·PBR 비교 |
| 사업 이해 | 사업보고서에서 사업 구조, 경영진단, 위험 요인을 원문 인용과 함께 정리 |
| 외부 환경 | 환율·기준금리, 주제별 뉴스 검색 결과 |
| 기록 | 리포트 저장, 섹션별 내 코멘트 |

## 핵심 설계: 숫자는 코드가, 설명은 AI가

```mermaid
flowchart LR
    A["공시·시장 데이터<br/>DART, ECOS, 공공데이터"] --> B["계정 표준화<br/>재무 계산 (Python)"]
    B --> C["AI 해석"]
    C --> D{"코드 검증"}
    D -->|통과| E["리포트"]
    D -->|근거 없음| F["버림"]
    B --> E
```

AI가 재무 숫자를 지어내면 리포트 전체를 믿을 수 없습니다. 그래서 역할을 나눴습니다.

- **계산** : 비율·증감·듀퐁은 모두 Python 코드가 계산합니다. ([`calc/`](backend/app/calc))
- **추출** : AI가 뽑은 금액은 인용문이 원문에 있고, 값이 그 인용문 안에 있을 때만 씁니다.
- **해석** : AI 문장에 자료에 없는 숫자가 있으면 그 문장을 버립니다. ([`ai_verify.py`](backend/app/ai_verify.py))

## 검증 결과

| 대상 | 대조한 값 | 결과 |
| --- | --- | --- |
| SK하이닉스 2025 사업보고서 (연결) | 매출액, 영업이익, 자산·부채·자본, 현금흐름 등 17건 | 모두 일치 |
| SK하이닉스 2026 반기보고서 (연결) | 누적 실적 6건, 이익률·증감 6건 | 모두 일치 |

## 기술 스택

- **백엔드** : Python, FastAPI, SQLAlchemy, SQLite, pdfplumber
- **프론트엔드** : React, TypeScript, Vite, Recharts
- **데이터** : OpenDART, 한국은행 ECOS, 공공데이터포털 주식시세, 네이버 검색 API
- **AI** : OpenAI API
- **테스트** : pytest, Vitest

## 실행 방법

Python 3.13, Node.js 24에서 개발했습니다.

```bash
# 백엔드
cd backend
python -m venv .venv
.venv/bin/pip install -r requirements.txt
cp .env.example .env        # API 키 입력
./run-fake.sh               # AI 예시 응답 모드 (AI 비용 없음)

# 프론트엔드 (새 터미널)
cd frontend
npm install
npm run dev                 # http://localhost:5173
```

AI 예시 응답 모드에서도 기업 검색과 재무 수집에는 OpenDART 키가 필요합니다. 예시 응답은 SK하이닉스 기준입니다.

```bash
cd backend && .venv/bin/python -m pytest   # 백엔드 테스트 (API 키 없이 실행)
cd frontend && npm test                    # 프론트엔드 테스트
```

## 한계

- 은행·증권·보험 등 금융회사는 분석하지 않습니다.
- 원문 대조는 SK하이닉스 중심으로 했습니다. 다른 회사는 계정과목 이름에 따라 빠지는 값이 있을 수 있습니다.
- 업종명 표(KSIC)는 저장소에 없어, 새로 받은 환경에서는 일부 업종명이 표시되지 않습니다.
- 로컬에서 쓰는 개인용 도구이며, 투자 의견이나 목표 주가는 제공하지 않습니다.

## 만든 방식

개인 프로젝트입니다. 기획, 분석 항목과 판정 기준 결정, 결과 확인은 직접 했고 코드는 AI 코딩 도구와 함께 작성했습니다. 과정은 [기획서](docs/prd.md), [설계서](docs/spec.md), [진행 기록](docs/progress.md)에 남겼습니다.
