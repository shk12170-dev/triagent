# Triagent — 오픈소스 이슈 자동 대응 에이전트

- 배포 주소: https://triagent-phi.vercel.app
- 소스: https://github.com/shk12170-dev/triagent

## 참고 논문
클라우드 네이티브 오픈소스 프로젝트에서 활성 기여자 수와 이슈 처리 시간의 관계

## 앱이 될 문장
> 오픈소스 프로젝트에 새로운 이슈가 등록되면, 이 API가 현재 기여자 수 데이터를 즉시 분석해 '조율 비용 지연 위험'을 진단하고, 담당팀 배정·SLA 타이머 시작 같은 해결 조치를 자동으로 실행해 이슈가 미배정 상태로 정체되지 않도록 정상화합니다.

## 실행 방법 (Windows PowerShell 기준)

프론트엔드(React)는 이미 빌드되어 `static/`에 포함되어 있어, **Python만 있으면 된다** (Node.js 불필요).

```powershell
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload
```

서버가 뜨면 브라우저에서 `http://localhost:8000` 접속 — `static/`에 빌드된 React 대시보드를 바로 확인할 수 있다.

### 2) 프론트엔드 (React, `frontend/`)

같은 백엔드 API(`/api/triage`)를 사용하는 반응형 React 앱이 `frontend/` 폴더에 추가되었다.

```powershell
cd frontend
npm install
npm run dev
```

`http://localhost:5173` 접속. 개발 서버는 `/api` 요청을 `http://localhost:8000`으로 프록시하므로 (`vite.config.js`), 백엔드가 먼저 떠 있어야 한다.

배포용 정적 빌드가 필요하면:

```powershell
cd frontend
npm run build
```

`static/`에 결과물이 생성된다 (`vite.config.js`의 `outDir: '../static'`). FastAPI가 이 폴더를 그대로 서빙한다.

### 프론트엔드 소스를 직접 수정하고 싶다면

`frontend/`에 React(Vite) 소스가 들어 있다. 수정 후 다시 빌드하면 `static/`이 갱신된다.

```powershell
cd frontend
npm install
npm run dev      # 개발 중 미리보기 (localhost:5173, /api는 8000으로 프록시됨)
npm run build    # ../static 에 정적 파일로 빌드 (백엔드가 서빙)
```

## 확인 방법 (사용자가 할 일 세 가지)

1. 대시보드 왼쪽 텍스트 박스의 JSON에서 `active_contributors` 값을 수정한다.
2. 값이 25 이상(예: 68)이면 [POST 요청 보내기]를 눌러 서버가 `routing_decision: "Core Team"`으로 응답하는지 확인한다. 화면에 진단(`diagnosis`)·실행된 조치(`executed_steps`)·이슈 상태 변화(`status_before` → `status_after`, "정상화됨")가 함께 표시된다.
3. 값이 25 미만(예: 10)이면 다시 요청을 보내 `routing_decision: "Community Pool"`로 정상 할당되는지 확인한다. 이어서 값이 빈 칸이거나 문자열("많음")인 경우로 다시 보내보고, 서버가 죽지 않고 HTTP 422 에러(상세 사유 포함)를 반환하는지 확인한다.

대시보드의 "예시" 버튼 3개(기여자 68명 / 10명 / 잘못된 값)를 눌러 위 세 가지 케이스를 바로 시험해볼 수 있다.

## 분석 → 해결 → 정상화 로직

- 임계치: 활성 기여자 25명
- 25명 이상 → **진단**: 조율 비용 지연 위험 감지(논문 재분석 결과, 특이값 Envoy 제외 시 기여자 수가 많을수록 조율 비용 증가로 처리 시간이 길어지는 경향이 확인됨, r=+0.226, p=0.017) → **조치**: Core Team 즉시 배정 + SLA 타이머 24시간 + `coordination-risk` 라벨 → **결과**: 이슈가 미배정 상태에서 배정 완료 상태로 정상화됨.
- 25명 미만 → **진단**: 위험 낮음 → **조치**: Community Pool 정상 할당 + 표준 SLA 72시간 → **결과**: 동일하게 정상화됨.
- **중요**: 이 "실행"은 실제 GitHub 저장소를 바꾸지 않는 시뮬레이션이다. 배정·SLA 타이머·라벨링은 이 API 응답 안의 가상 상태로만 기록되며, 응답의 `simulation_notice` 필드에 이 사실을 명시한다. 실제 GitHub API 쓰기 권한 없이도 "분석 → 해결책 도출 → 실행 → 정상화 확인"이라는 자동 대응 흐름 전체를 안전하게 시연하기 위한 설계다.

## 데이터 및 보안

- 요청 예시(`{"project_name": "Envoy", "issue_title": "Memory leak detected", ...}`)는 모두 가상의 더미 데이터이며, 실제 개인정보는 포함하지 않는다.
- 이 서버는 외부 API를 호출하지 않는 자체 로직 기반이므로 API 키/토큰이 필요 없다. 환경 변수(.env)도 사용하지 않는다.

## 폴더 구조

```text
triagent/
├── main.py            FastAPI 서버 로직 및 API 엔드포인트, static/ 서빙
├── static/             React 빌드 결과물 (커밋되어 있어 바로 실행 가능)
│   ├── index.html
│   └── assets/
├── frontend/           React(Vite) 소스 — 대시보드 UI, 반응형 레이아웃
│   └── src/
│       ├── App.jsx     요청 폼 + 진단/조치/정상화 결과 렌더링
│       └── App.css     다크 테마 + 모바일/데스크톱 반응형 스타일
├── requirements.txt    Python 의존성 목록
└── README.md           본 문서
```

## 동료 피드백

> 처음 보는 동료에게 설명 없이 README와 ZIP만 주고 로컬에서 실행해보게 한 뒤 받은 감상(익명):
>
> 1. **논문 결과의 엔지니어링 변환**: 논문의 통계적 결론("기여자가 많을수록 조율 비용이 증가해 처리 시간이 길어진다", r=+0.226, p=0.017)을 '25명'이라는 구체적인 임계치 규칙으로 치환해 트리아지 로직에 적용한 점이 논리적이다. 학술적 분석을 실무적 해결책으로 연결한 사례다.
> 2. **테스트 용이성을 배려한 UX**: 사용자가 할 일 세 가지를 명확히 적었을 뿐 아니라, 대시보드에 예시 버튼 3개를 두어 타이핑 없이 세 가지 케이스(정상 할당, 코어 팀 배정, 에러 처리)를 즉시 시험해볼 수 있게 만들었다.
> 3. **과제 범위에 대한 판단**: AI가 제안한 DB 연동·인증 같은 과도한 확장을 걷어내고, 논문의 실체화와 직관적 시연이라는 과제의 본질에만 집중한 판단이 훌륭하다.

## AI와 나의 판단 (회고)

1. **AI에게 맡긴 일:** FastAPI 뼈대 코드 작성, "분석 → 해결 → 정상화" 흐름을 보여주는 응답 구조(진단/조치/실행 결과) 설계, 바닐라 JS 대시보드를 React(Vite) 기반 반응형 UI로 재작성.
2. **내가 직접 판단한 일:** 논문 결론(기여자 수 증가 → 조율 비용 증가 → 처리 지연 위험)을 바탕으로 기여자 수 기준(threshold=25) 라우팅 분기 로직을 설계한 것. 처음엔 단순 라우팅(누구에게 보낼지)만 했는데, 실제로 문제를 진단하고 조치까지 자동 실행하는 형태를 원해서 진단·권장조치·실행조치·정상화 상태를 응답에 추가하도록 방향을 잡았다.
3. **AI 제안을 따르지 않은 일:** 외부 DB 연동이나 복잡한 인증 절차를 붙이자는 제안, 그리고 실제 GitHub API에 써서 진짜로 이슈를 라벨링·배정하자는 제안도 있었으나, 실제 저장소 쓰기 권한과 부작용 위험까지 감수할 필요는 없다고 판단해 "실제 조치를 실행한 것처럼 보여주되 GitHub는 건드리지 않는" 시뮬레이션으로 범위를 유지했다(`simulation_notice` 필드로 명시).
