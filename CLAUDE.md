# Persona Chat Lab (kaoruko-chatbot)

FastAPI + React 19(Vite) + Gemini API + SQLite로 만든 AI 캐릭터 챗봇 프로토타입(개인 학습·포트폴리오용, 공개 저장소). 대화 응답을 만들고 감정(6종)·호감도·관계 이벤트를 계산해 화면에 반영한다. UI 문구와 주석은 한국어다.

## 구조와 의존 방향

```text
backend/
  main.py            # 라우트(/, /new-user, /chat), 페르소나, Gemini 호출, /chat 흐름 전체
  models.py          # Pydantic 요청·응답 + SQLAlchemy ORM (한 파일)
  database.py        # SQLite 엔진·세션, create_all
  crud.py            # 대화 기록 조회·저장, 사용자 데이터 삭제
  emotion_system/    # AffectionManager, TriggerDetector, EmotionAnalyzer
  event_system/      # EventManager -> AffectionEventHandler
frontend/src/
  main.jsx -> App.jsx  # 화면·상태·상점·개발자 명령이 App 컴포넌트 하나에 있음
  App.css, index.css
```

- `main.py` -> `crud`, `database`, `models`, `emotion_system`, `event_system`. `crud` -> `models` -> `database`.
- `emotion_system`은 함수 안에서 `models`(ORM)를 직접 import한다. 도메인 계층이 따로 없다. `event_system`은 `models`를 import하지 않고 DB 세션만 받는다.
- 화면은 `http://localhost:8001`을 `App.jsx`에 직접 적어 호출하고, 백엔드 CORS는 `http://localhost:5173`만 허용한다. 포트를 바꾸면 양쪽을 함께 고친다.
- 호출되지 않는 코드: `emotion_system/response_generator.py`, `emotion_system/emotion_manager.py`, `event_system/special_events.py` (`__init__.py`에서 export만 함). 여기를 고쳐도 동작은 바뀌지 않는다.
- 루트의 `PLAN.md`, `TODO.md` 등은 코드와 어긋난 내용이 있다. 코드를 기준으로 한다.

## 설치·실행·검사

2026-12-27에 macOS, Python 3.14.7, Node 26.8.2에서 확인. 백엔드 명령은 `backend/`, 프론트엔드 명령은 `frontend/`에서 실행한다.

```bash
# backend/  (DB가 상대 경로라 다른 폴더에서 띄우면 다른 chat_history.db가 생긴다)
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt            # 버전 고정 없음
uvicorn main:app --reload --port 8001      # .env에 GOOGLE_API_KEY 필요
python -m compileall -q -x '\.venv' .      # 문법 검사

# frontend/
npm ci
npm run dev      # http://localhost:5173
npm run lint
npm run build
npm audit        # 17건(개발용 의존성), npm audit --omit=dev 는 0건
```

- 확인함: 위 명령 전부. 키 없이 `GET /` 200, 가짜 모델로 `/new-user`·`/chat` 200.
- 실행하지 않음: 실제 Gemini 호출, `python main.py`, `npm run preview`, Windows `.bat` 3개.
- 자동 테스트, Python 린트·타입 검사, git 훅은 **없다**.
- 테스트에서 실제 Gemini를 부르지 않는다. `main.generative_model`을 가짜 객체로 바꾸고, `dotenv.load_dotenv`를 막고, 임시 폴더를 작업 폴더로 해 DB를 분리한다.

## 도메인 규칙

- 사용자는 `user_name` 문자열로만 구분한다. 빈 값은 `"사용자"`. `/new-user`는 그 이름의 대화·감정·호감도 기록을 모두 지운다.
- 호감도는 -100~100. 변화량 표와 관계 단계 경계(0/21/41/61/81)는 `affection_manager.py`, 이벤트 기준(10/25/50/75/90)은 `affection_events.py`, 환영 문구의 단계 이름은 `event_manager.py`에 따로 있다. 하나를 바꾸면 셋을 함께 확인한다.
- 감정은 수줍음·기쁨·슬픔·화남·놀람·설렘, 강도는 정수 1~10. 서버 `EMOTIONS`와 `App.jsx` 색상표를 함께 맞춘다.
- `/chat` 응답은 `models.ChatResponse`가 계약이다. 필드를 바꾸면 `App.jsx`도 고친다.
- 마이그레이션 도구가 없다. `create_all`은 기존 테이블의 컬럼을 바꾸지 않는다.
- 메시지 한 번에 모델을 두 번 부른다(답변, 감정 분석). 호출을 늘리면 비용이 는다.

## 건드리면 안 되는 것

- `.env`, `*.db`(실제 대화 원문): 읽어서 출력하거나 커밋하거나 지우지 않는다. 키와 대화 내용을 로그·문서·PR에 쓰지 않는다.
- 캐릭터 이미지(`frontend/public/`)는 권리 문제가 README 개선 예정에 있다. 원작 이미지를 더 넣지 않는다.
- `챗봇_종료.bat`은 PC의 모든 `python.exe`, `node.exe`를 강제 종료한다. 실행하지 않는다.

## 알려진 문제 (2026-12-27 확인, 고치면 여기서 지운다)

- 캐릭터를 골라도 화면이 보내지 않고 서버에는 카오루코 페르소나만 있다. 레제도 카오루코로 답한다.
- 인증이 없어 이름만 알면 남의 기록을 이어 보거나 지울 수 있다. `python main.py`는 `0.0.0.0`에 연다.
- 감정 JSON의 `reason`이 null이거나 `intensity`가 7.5면 `/chat`이 500이 된다(호감도는 이미 반영됨).
- `google-generativeai`는 지원 종료 경고가 뜬다. 모델 이름 `gemini-2.5-flash`는 코드에 고정돼 있고 공식 문서상 종료일이 지났다.
- 키가 없어도 모델 객체가 만들어져 503 안내가 나오지 않는다.
- 트리거가 부분 문자열 검사라 오탐이 있다("기다리고" -10, "안 좋아해" +3).
- `update_affection`이 제한 전 변화량을 돌려줘 100에서 이벤트가 반복될 수 있다.
- `conversation_start`가 매번 현재 시각이라 긴 대화 보너스가 실행되지 않는다.
- 화면은 `kaoruko_*` 키로 저장하고 `chatbot_*` 키로 복원해 새로고침하면 호감도가 0으로 보인다.
- 상점의 호감도 즉시 구매는 화면 값만 바꾸고, 호감도 부스터 배수는 적용되지 않는다.
- 예외 문구가 응답에 그대로 나가고, 입력 길이·요청 횟수 제한이 없고, `/dev` 명령이 누구에게나 열려 있다.
- `response_generator.py:204`의 import가 잘못돼 있다(미사용 경로).

## 작업 규칙

1. 구현, 개선, 수정 등 작업 진행은 로컬과 원격에 브랜치/워크트리(반드시 프로젝트 폴더 `.worktrees` 밑에 만들 것) 개설 후 진행.
2. 모든 코드는 '클린아키텍처'와 'SOLID' 원칙을 절대 준수할 것. (아키텍처는 일류적 구성이어야 함.)
3. 설계상 필요한(타당한) 경우를 제외하고 중복구현을 절대 금지함.
4. advisor 및 code-review를 적극 활용해 2번 원칙과 코드 품질을 유지할 것. 리뷰는 변경 전체를 한 번에 하고, 지적 사항을 모두 고친 뒤 고친 부분만 다시 확인할 것. (600줄이 넘어가는 파일은 미준수 의심해볼 것.)
5. 작업 범위를 축소하거나 미루지 말 것. 발견한 결함은 모두 근본 수정. 새 기능은 추가하지 말고 보고.
6. 규칙은 메모리가 아닌 구조(테스트·훅·검사)로 강제할 것.
7. 해당 브랜치를 각 단계별로 커밋(커밋은 항상 원격도 함께)/푸시. (원격 레포가 없는 경우 private 레포 생성)
8. 끝나면, 전체 CI를 통과시킨 뒤 PR로 묶어 메인으로 머지 후 배포·검증. (배포 설정이 되어 있지 않으면 무시) 테스트 합격 여부를 시간·속도나 재실행에 기대지 말 것.
9. 마무리로 해당 브랜치와 워크트리를 로컬·원격 모두 제거(로컬 브랜치 폴더 포함). graphify 지식그래프 갱신.
10. 작업은 의존관계를 파악해 워크플로우 및 다중 에이전트를 활용할 것. (의미없는 대기 시간 최소화)
11. 스킬을 적절하게 활용할 것. (필수: graphify[`graphify-out`은 `.gitignore`에 추가] / 선택: hallmark, Impeccable, unslop, cloudflare/security-audit-skill)
12. 깃허브 CI 사용 금지. (배포를 위한 Caddy 정도만 허용)
13. Paseo Advisor(/paseo-advisor, [Advisor])는 사용자가 별도로 지정하지 않으면 Advisor(Claude)를 우선 사용한다. Claude 사용 불가·한도 초과·서비스 오류일 때만 동일한 요청으로 Advisor Fallback(GPT)을 한 번 호출하고 전환 사실을 알린다. 거절·취소·권한 대기 시에는 전환하지 않는다.

## 이 프로젝트에 적용할 때

- **1 브랜치·워크트리**: `.worktrees/<이름>`. 기본 브랜치는 `main`, 병합은 merge commit. 워크트리에서는 `.venv`, `node_modules`, `.env`를 새로 준비한다.
- **2 클린 아키텍처**: 지금은 계층이 분리돼 있지 않다. 목표 대응은 도메인=호감도·감정·이벤트 규칙(`emotion_system/`, `event_system/`), 유스케이스=`main.py`의 `chat_endpoint`에서 꺼낼 흐름, 어댑터=FastAPI 라우트와 `frontend/`, 인프라=`database.py`·`crud.py`·ORM·Gemini SDK. 새 코드는 도메인에서 SQLAlchemy·FastAPI·Gemini를 직접 import하지 않는다.
- **3 중복**: 관계 단계 정의 3곳, `App.jsx`의 초기화 코드 2곳이 이미 중복이다. 새 정의를 더하지 말고 합친다.
- **4 600줄 초과**: `frontend/src/App.jsx`(1,580), `frontend/src/App.css`(2,608). 손대는 부분은 파일을 나눈다.
- **5 결함**: 위 "알려진 문제"가 작업 범위에 닿으면 근본 원인을 고치고 이 목록을 갱신한다.
- **6 강제**: 지금 강제 장치는 없다. ESLint는 수동 실행이다. 필요한 것: 커밋 훅(lint, build, 테스트, 600줄 검사, `.env`·`*.db` 차단, `main` 직접 커밋 차단), 백엔드 pytest, `.github/workflows` 추가를 막는 검사.
  - 테스트를 추가하는 PR은 `.gitignore`의 `test_*.py` 줄을 먼저 지운다. 지금은 새 테스트가 커밋에서 조용히 빠진다.
  - `.gitignore`의 `lib/`, `build/`, `dist/`, `env/`는 모든 깊이에 적용된다. `frontend/src/lib/`도 무시되므로 `git check-ignore -v <경로>`로 확인한다.
- **8 전체 CI**: GitHub 워크플로가 없다. 로컬에서 `frontend`의 `npm ci && npm run lint && npm run build`, `backend`의 `python -m compileall -q -x '\.venv' .`와 가짜 모델 `/chat` 확인. 배포 설정이 없어 배포 단계는 건너뛴다.
- **9 그래프**: 루트에서 `graphify update .` (LLM 없이 코드만 갱신).
- **11 스킬**: graphify 필수. 화면이 있으므로 화면 작업에는 Impeccable·unslop, 새 페이지를 만들 때는 hallmark. 인증·입력 검증 작업에는 security-audit-skill.
