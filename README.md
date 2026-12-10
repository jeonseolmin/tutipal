# TUTIPAL

<p align="center">
  <img src="docs/screenshots/rag-answer.png" width="800" alt="TUTIPAL 수업 화면: 수업 자료를 근거로 출처와 함께 답하는 AI 챗봇">
</p>

**AI 도우미와 함께하는 데스크톱 학습 서비스.** 혼자 하는 공부와 함께하는 수업을 하나의 앱에서 이어 준다.

혼자 공부할 때는 코딩·영어·수학 같은 주제를 골라 AI에게 질문하고, 지금 보고 있는 창을 AI가 읽고 설명해 준다. 수업을 열면 그 수업의 선생님이 되어 자료와 문제를 내고, 학생은 답을 제출하거나 AI에게 묻고, 막히면 선생님에게 도움을 요청해 자기 화면을 보여 주며 설명을 듣는다.

> React · Vite · Electron 데스크톱 앱 + Spring Boot 업무 서버 + FastAPI 추론 서버 · PostgreSQL/pgvector · LiveKit

## 시연 영상

[![TUTIPAL 시연 영상](https://img.youtube.com/vi/-Py5nTKvEv4/maxresdefault.jpg)](https://youtu.be/-Py5nTKvEv4)

▶ 이미지를 누르면 YouTube에서 시연 영상이 재생된다.

## 주요 기능

| 영역 | 기능 |
| --- | --- |
| 개인 학습 | 주제별 AI 튜터 채팅(SSE 스트리밍), 선택한 창의 화면 분석 위젯, 복습 기록과 복습 추천, 학습 결과 |
| 수업 | 수업 개설·초대 코드 참여, 학습 주제 설정, 자료(PDF)·공지·게시판, 참가자 관리와 출석 |
| 문제와 채점 | 선생님 확인을 거치는 AI 문제 초안·변형 문제, 객관식 자동 채점, 주관식 AI 채점 초안 → 선생님 검토 |
| 화면공유와 도움 | 선생님 화면공유, 학생의 개별 도움 요청과 창 선택 공유, 선생님 판서(펜·형광펜·지우개)를 학생 PC 투명 오버레이에 표시 |
| 자료 기반 답변(RAG) | Spring이 PDF를 추출(이미지뿐인 페이지는 비전 OCR)·분할·임베딩해 pgvector에 저장하고, 수업 권한 범위 안에서 근거를 찾아 출처(파일명·페이지)와 함께 답변 |
| 기관 | 학원·학교 단위 강좌, 명단 가져오기, 담당 선생님 지정, 기관 관리자 화면과 알림 |
| 계정 | Spring 세션 로그인, Google·Naver·Kakao 소셜 로그인, 회원 탈퇴와 데이터 처리 |

선생님과 학생은 계정에 고정된 구분이 아니라 **수업마다 정해지는 역할**이다. 한 사람이 A 수업에서는 선생님, B 수업에서는 학생일 수 있다.

## 주요 화면 (AI 기능)

> 데모 계정(김교사·이학생)으로 진행한 "파이썬 기초 3주차" 수업 화면이다.

### 자료 기반 AI 답변 (RAG)

| 선생님: 수업 자료(PDF) 등록 | 학생: 자료 근거와 출처(파일명·페이지)가 붙은 AI 답변 |
| --- | --- |
| <img src="docs/screenshots/material-upload.png" width="420" alt="PDF 자료 등록"> | <img src="docs/screenshots/rag-answer.png" width="420" alt="출처가 붙은 AI 답변"> |

### 주관식 AI 채점

| 학생: 선생님 질문에 답안 제출 | 선생님: AI 채점 초안을 보고 확정 |
| --- | --- |
| <img src="docs/screenshots/quiz-answer.png" width="420" alt="답안 제출"> | <img src="docs/screenshots/grading-review.png" width="420" alt="AI 채점 초안 검토"> |

### 오답 변형 문항

| 학생: 틀린 문항에서 변형 연습 | AI가 만든 변형 문항 |
| --- | --- |
| <img src="docs/screenshots/wrong-answer.png" width="420" alt="오답 문항"> | <img src="docs/screenshots/variant-quiz.png" width="420" alt="변형 문항"> |

### 화면 분석 위젯과 복습

| 분석할 창 선택 | 위젯: 지금 보는 화면을 AI가 요약 |
| --- | --- |
| <img src="docs/screenshots/widget-select.png" width="420" alt="분석할 창 선택"> | <img src="docs/screenshots/widget-summary.png" width="300" alt="화면 요약 위젯"> |

| 복습 기록: 오래 본 화면의 AI 요약을 모아 다시 설명 듣기 |
| --- |
| <img src="docs/screenshots/review-history.png" width="640" alt="복습 기록"> |

## 아키텍처

```mermaid
flowchart TD
    App["Electron 앱<br/>(React 화면 내장)"]
    Spring["Spring Boot<br/>업무 · 권한 · RAG · LiveKit 중계"]
    LK["LiveKit<br/>(WebRTC)"]
    DB["PostgreSQL + pgvector"]
    S3["자료 저장소<br/>(로컬 볼륨 / S3)"]
    AI["FastAPI<br/>채팅 · 비전 · 임베딩 · LangGraph Agent"]
    Model["Ollama 로컬 모델<br/>(대체: Claude 채팅 · OpenAI 임베딩)"]
    App <-->|"HTTPS · WebSocket · SSE"| Spring
    Spring <-->|"제어 중계"| LK
    App <-->|"승인 후 화면 미디어 직접 전송"| LK
    Spring <--> DB
    Spring <--> S3
    Spring <-->|"Spring이 구성한 입력만 전달"| AI
    AI <--> Model
```

- **모든 업무 요청과 실시간 연결 승인은 Spring을 거친다.** 앱이 스스로 권한을 판단하지 않고, LiveKit 접속·재접속도 Spring이 사용자와 수업 관계를 확인한 뒤 허용한다.
- **화면 영상은 Spring을 지나지 않는다.** 승인된 참가자끼리 WebRTC로 LiveKit을 통해 주고받아 서버 부담을 줄인다.
- **DB·자료·RAG는 Spring만 다룬다.** FastAPI는 DB나 S3에 접근하지 않고, Spring이 넘긴 입력으로 모델 계산만 한다.
- 로그인은 Spring 세션 쿠키 방식이다(Redis 미사용).

## 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 데스크톱·화면 | React 19, Vite 8, Electron 45, electron-builder, livekit-client |
| 업무 서버 | Java 21, Spring Boot 4.0.9 (Web MVC, Security, OAuth2 Client, WebSocket, Data JPA, Flyway, Actuator), AWS SDK(S3) |
| AI 서버 | Python 3.12, FastAPI, LangGraph, Ollama / Claude(채팅 대체) / OpenAI(임베딩 대체) |
| 데이터 | PostgreSQL + pgvector (임베딩 1024차원, `bge-m3`) |
| 실시간 | LiveKit (화면공유·판서 신호) |
| 모델 | 채팅·화면 요약 `qwen3.5:4b`, 주관식 채점 QLoRA 파인튜닝 모델 |
| 테스트·CI/CD | JUnit, pytest, Playwright, GitHub Actions, Docker Compose, Docker Hub → SSH 배포 |

## 폴더 구성

| 경로 | 내용 |
| --- | --- |
| `tutipal_front/` | React + Vite + Electron. 내장 화면·위젯·창 선택·캡처·판서 오버레이 |
| `tutipal_back/` | Spring Boot. 기능별 controller/service/repository/entity/dto, 인증·DB·RAG·자료 저장·LiveKit 중계 |
| `tutipal_ai/` | FastAPI 추론 서버(`app/`)와 모델 비교·채점 QLoRA 학습·평가 도구(`training/`) |
| `infra/` | 로컬·개발·운영·AI 노드용 Docker Compose, PostgreSQL·LiveKit 설정, 환경변수 예제 |
| `evaluation/` | 임베딩·RAG 평가 코퍼스와 검증 스크립트 |
| `docs/` | 설계서, API 명세, 개발·배포 안내, 기능별 검증 기록 |
| `.github/workflows/` | 빌드·테스트, E2E·화면공유·LiveKit 검사, 배포 |

## 시작하기

필요한 것: Java 21, Node 24.22.3, Python 3.12.6, Docker Desktop(Linux 컨테이너 모드).

```powershell
# 1) 환경변수 파일 생성 후 서버 묶음(Spring · FastAPI · PostgreSQL · LiveKit) 실행
./infra/init-local.ps1
docker compose --env-file infra/.env.local -f infra/docker-compose.local.yml up -d --build --wait
Invoke-RestMethod http://127.0.0.1:8080/actuator/health

# 2) 데스크톱 앱 실행
Set-Location tutipal_front
npm ci
npm run dev

# Windows 설치 파일 만들기
npm run dist:win
```

- `init-local.ps1`은 기존 비밀값을 보존하고, 새 파일이면 DB·LiveKit·AI 내부 키를 난수로 만든다. 실제 `.env` 파일은 커밋하지 않으며 서버 비밀값을 `VITE_` 변수에 넣지 않는다.
- 개발용 로그인은 기본으로 꺼져 있다. 개인 PC에서만 `infra/.env.local`에 `DEV_LOGIN=true`를 넣고 Compose를 다시 적용한다. 소셜 로그인은 각 서비스의 앱 등록과 환경변수가 필요하다.
- AI 모델: `MODEL_PROVIDER=auto`는 설치된 Ollama 모델을 먼저 쓰고, 없거나 연결할 수 없으면 채팅은 Claude, 임베딩은 OpenAI로 전환한다. `.env.local`의 `MODEL_NAME`·`EMBEDDING_MODEL`(기본 `qwen3.5:4b`·`bge-m3`)과 `GRADE_MODEL_NAME`을 지정한다. 로컬 모델이 없으면 `ANTHROPIC_API_KEY`(`ANTHROPIC_MODEL`, 기본 `claude-haiku-5-5`)와 `OPENAI_API_KEY`(`OPENAI_EMBEDDING_MODEL`)를 설정한다. 주관식 채점은 외부로 보내지 않으며, 로컬 채점 모델이 없으면 선생님 채점으로 넘어간다. 외부로 전환하면 입력이 외부 API로 전송되고 비용이 생길 수 있다. 모델 파일은 저장소에 포함하지 않는다.
- 자료 원본은 로컬에서는 Spring 전용 볼륨, 운영에서는 `MATERIAL_STORAGE=s3`로 S3에 저장한다.

자세한 설치·검증 절차는 [DEVELOPMENT.md](docs/DEVELOPMENT.md), 배포는 [DEPLOYMENT.md](docs/DEPLOYMENT.md)를 본다.

## 문서

- [설계서](docs/TUTIPAL_DESIGN.md) · [설계서 PDF](docs/TUTIPAL-설계문서.pdf)
- [API 명세](docs/API_SPEC.md)
- [AI 워크플로 계약 (수업 학생·개인 학습 Agent)](docs/AI_WORKFLOW_CONTRACT.md)
- [설치·개발·검증](docs/DEVELOPMENT.md) · [배포](docs/DEPLOYMENT.md) · [AWS 이전](docs/AWS_MIGRATION.md)
- [운영 정책](docs/OPERATIONS_POLICY.md) · [스타일 가이드](docs/STYLE_GUIDE.md)
- [모델 비교·채점 파인튜닝 평가](tutipal_ai/training/README.md)

## 팀

| 이름 | GitHub | 주요 담당 |
| --- | --- | --- |
| 전설민 | [@jeonseolmin](https://github.com/jeonseolmin) | PM · Spring 업무 서버(기관·출석·탈퇴·권한), AI(RAG 평가, 주관식 채점 QLoRA, 학습 인사이트) |
| 최진우 | [@JephyrWing](https://github.com/JephyrWing) | 초기 PM · 전체 설계와 아키텍처, 기존 구현 이식, 판서·도움 요청 |
| 김동현 | [@Navii112](https://github.com/Navii112) | 화면 분석 위젯, 개인 복습·학습 결과, 프론트 E2E 테스트 |
| 신오심 | [@shinohshim-cyber](https://github.com/shinohshim-cyber) | Electron 데스크톱(Windows 패키징·보안·트레이), 화면공유·LiveKit 미디어 검사 |
| 맹동영 | [@sylith-77](https://github.com/sylith-77) | 자료 업로드·인덱싱·S3, 문제 출제·변형, CI/CD 배포, 튜터 페르소나 |

팀 작업 방식과 운영 규칙은 [CONTRIBUTING.md](CONTRIBUTING.md)와 [AGENTS.md](AGENTS.md)를 따른다.
