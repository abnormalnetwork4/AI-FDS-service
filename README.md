# AI-FDS: 사내 AI 사용 이상행위 탐지 서비스

사내 AI(챗봇·LLM) 사용 기록을 **사후 분석**해 위험한 사용 구간을 찾아내는 Out-of-Path FDS(이상거래탐지시스템)입니다.
사용자와 AI 사이의 원본 통신은 그대로 흐르고, FDS는 별도로 수집한 관측 기록 복사본만 분석합니다. 요청을 전달하거나 허용·차단하지 않으므로 FDS가 멈추거나 느려져도 AI 사용에는 영향이 없습니다.

## 구성도

```mermaid
flowchart LR
    U[사용자] <-->|원본 통신| AI[사내 AI 채팅 서버 :8100]
    AI -->|답변 생성| LLM[Claude API]
    AI -.->|관측 기록 복사본| F[FDS 수집·저장 :8000]
    C[외부 패킷·Flow 수집기] -.->|관측 메타데이터| F
    F --> P[프롬프트 위험 모델]
    F --> N[네트워크 위험 모델]
    P --> R[사용자별 5분 구간 통합 점수]
    N --> R
    R -->|SSE 실시간 갱신| UI[React 대시보드]
```

## 주요 기능

- **사용자·단말별 5분 구간 분석**: 이벤트가 들어오는 즉시 분석하고, 사용자·단말마다 고정 5분 구간으로 묶어 판정합니다.
- **프롬프트 위험 모델**: TF-IDF + LogisticRegression 분류기 4개로 `AI 탈취`, `프롬프트 인젝션`, `악용 행위`, `토큰 낭비·반복`을 탐지합니다.
- **네트워크 위험 모델**: XGBoost 모델로 전송량·요청 간격·재시도 등 24개 행동 피처를 판정합니다.
- **통합 점수(100점)**: 프롬프트 최고 점수(최대 60점)와 네트워크 점수 × 0.4(최대 40점)를 더해 `정상`(0~29) / `주의`(30~49) / `경고`(50~69) / `위험`(70~100)으로 나눕니다. 한쪽 점수가 기준을 넘으면 합계와 관계없이 `위험`으로 판정합니다(강제 위험 규칙).
- **대시보드**: 위험도 순 사용자 현황, 날짜별 사용자 점수 그래프, 구간 상세 분석(점수 구성·탐지 근거), 프롬프트 직접 테스트, CSV 내보내기를 제공합니다.
- **사내 AI 채팅**: FDS와 분리된 채팅 서버가 실제 AI 답변을 주고, FDS에는 관측 기록만 보냅니다.

점수는 보안 담당자의 **검토 우선순위**이며 위반 확정이 아닙니다. 분석이 끝나지 않았거나 오류가 난 구간은 `미판정`으로 표시하며, 안전하다는 뜻이 아닙니다.

## 폴더 구조

| 폴더 | 내용 | 안내 |
|---|---|---|
| [`backend/`](backend/) | FDS 분석 서버(FastAPI + SQLite), 사내 AI 채팅 서버, 시연 데이터 스크립트 | [백엔드 README](backend/README.md) |
| [`frontend/`](frontend/) | React 대시보드와 채팅 화면 | [프론트엔드 README](frontend/README.md) |
| [`model/`](model/) | 서버가 시작할 때 불러오는 프롬프트·네트워크 모델 파일 | [모델 README](model/README.md) |
| [`deploy/`](deploy/) | AWS EC2(Ubuntu 24.04) 배포 스크립트, systemd, nginx 설정 | [배포 README](deploy/README.md) |

## 빠른 시작

Python 3.12와 Node.js 22.12 이상이 필요합니다. 저장소 루트에서 터미널 세 개를 사용합니다(Windows 명령은 [프론트엔드 README](frontend/README.md) 참고).

```bash
# 1) FDS 분석 서버 (최초 한 번만 가상환경 생성·설치)
cd backend
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000

# 2) 대시보드
cd frontend
npm ci
npm run dev

# 3) 시연 데이터 넣기 (FDS 서버가 켜진 상태에서)
cd backend
source .venv/bin/activate
python examples/video_demo.py
```

http://127.0.0.1:5173 에서 대시보드를 엽니다. 시연 데이터는 오늘 날짜(KST) 10:00~10:20에 가상 사용자 10명의 관측 기록을 넣으며 실제 AI 요청은 보내지 않습니다.

사내 AI 채팅까지 쓰려면 `backend/.env.example`을 `backend/.env`로 복사해 API 키를 채우고, 별도 터미널에서 채팅 서버를 실행합니다. 화면은 http://127.0.0.1:5173/chat.html 입니다.

```bash
cd backend
source .venv/bin/activate
python -m uvicorn app.chat_main:app --host 127.0.0.1 --port 8100
```

API 목록은 FDS 서버 실행 후 http://127.0.0.1:8000/docs 에서 확인할 수 있습니다.

## 배포

EC2 서버 한 대에 FDS 서버, 채팅 서버, 대시보드를 nginx(기본 인증) 뒤에 올립니다. 순서는 [배포 README](deploy/README.md)를 참고하세요.

## 테스트

```bash
# backend 폴더 (가상환경 활성화 후)
python -m pytest

# frontend 폴더
npm test
```
