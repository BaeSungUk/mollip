# 몰입

**세미 프로젝트** · 공부 시간 기록과 스터디 그룹 활동을 연결하는 학습 관리 서비스

<p align="center"><img src="frontend/public/images/logo.png" width="220" alt="몰입 로고" /></p>

## 프로젝트 소개

공부 시간 기록과 스터디 그룹 활동을 연결하는 학습 관리 서비스입니다. 팀 단위로 진행한 프로젝트이며, 아래 기능은 팀 프로젝트 전체 범위입니다.

## 주요 기능

- 과목별 타이머와 학습 기록
- 스터디 그룹 배정 및 실시간 학습 상태 공유
- 목표·일정 관리 및 AI 학습 리포트

## 기술 스택

- React · Vite
- Node.js · Express · MongoDB · Redis
- Socket.IO · FastAPI · OpenAI

## 프로젝트 구성

| 폴더 | 역할 |
| --- | --- |
| `frontend/` | 타이머·목표·그룹·통계 화면 |
| `backend/` | 인증·학습 기록·그룹·관리자 API |
| `ai/` | AI 학습 리포트 API |
| `docs/` | API·ERD 문서 |

## 빠른 시작

Node.js 24+, Python 3.12+, MongoDB, Redis와 서비스별 `.env` 설정이 필요합니다. 각 명령은 프로젝트 루트에서 별도 터미널로 실행합니다.

```bash
cd backend
npm install
npm run dev
```

```bash
cd frontend
npm install
npm run dev
```

```bash
cd ai
pip install -r requirements.txt
uvicorn main:app --reload
```

## 실행 방법과 상세 문서

설치 순서, 환경변수, 디렉터리 구성과 팀 정보는 [프로젝트 가이드](PROJECT_GUIDE.md)를 참고하세요.

## 저장소 안내

실제 `.env`, 인증서, 로컬 DB 백업, 의존성 설치 폴더와 대용량 모델·데이터는 포함하지 않습니다. 실행에 필요한 설정과 데이터는 각 실행 문서에 따라 별도로 준비하세요.
