# Persona Chat Lab

FastAPI, React, Gemini API를 사용해 만든 **상태 기반 AI 캐릭터 챗봇 프로토타입**입니다. 단순 질의응답을 넘어, 대화의 감정·친밀도·이벤트 상태를 분리해 관리하고 화면에 반영하는 구조를 구현했습니다.

## 핵심 기능

- Gemini 기반 대화 응답 생성
- 6가지 감정 상태와 1~10 단계 감정 강도 분석
- 대화 내용에 따른 친밀도 및 관계 단계 변화
- 관계 단계별 이벤트와 대화 주제 제안
- SQLite 기반 사용자별 대화·감정·친밀도 기록
- React 기반 캐릭터 선택, 대화, 상태 표시 UI

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Frontend | React 19, Vite, CSS |
| Backend | Python, FastAPI, Uvicorn |
| AI | Google Gemini API (`gemini-2.5-flash`) |
| Database | SQLite, SQLAlchemy |

## 구조

```text
backend/
  main.py                 # FastAPI API 및 Gemini 연동
  emotion_system/         # 감정 분석·친밀도 관리·응답 상태
  event_system/           # 관계 단계 이벤트
  database.py, models.py  # SQLite 모델과 세션
frontend/
  src/                    # React UI
```

## 실행 방법

### 1. 백엔드

```bash
cd backend
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

`backend/.env` 파일을 만들고 Google AI Studio에서 발급한 키를 설정합니다.

```env
GOOGLE_API_KEY=your_google_ai_api_key
```

```bash
uvicorn main:app --reload --port 8001
```

### 2. 프론트엔드

```bash
cd frontend
npm install
npm run dev
```

기본 주소는 `http://localhost:5173`이며, 백엔드는 `http://localhost:8001`에서 실행됩니다.

## 설계 포인트

- 감정 분석, 친밀도 계산, 이벤트 처리를 별도 모듈로 나눠 대화 로직의 결합도를 낮췄습니다.
- 사용자별 상태를 SQLite에 저장해 새로고침 이후에도 대화 맥락을 이어갈 수 있도록 설계했습니다.
- API 키와 대화 데이터베이스는 `.gitignore`로 관리하며 저장소에 포함하지 않습니다.

## 프로젝트 범위

개인 학습 목적의 프로토타입입니다. 포함된 캐릭터 이미지·페르소나는 기술 데모를 위한 소재이며, 상업적 서비스나 공식 제휴 프로젝트가 아닙니다.

## 개선 예정

- [ ] 캐릭터 에셋을 자체 제작 또는 라이선스 가능한 에셋으로 교체
- [ ] API 응답 검증과 예외 처리 테스트 추가
- [ ] HTTPOnly 쿠키 기반 사용자 세션 도입
- [ ] Docker 기반 실행 환경 제공

## Author

이우진
