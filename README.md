# NEST / 외국인 유학생 맞춤형 학사·생활 지원 서비스

> 한양대 ERICA 유학생이 학교 공지에서 자신이 해야 할 일을 확인하고, 익숙한 언어로 게시글과 주변 생활정보를 살펴볼 수 있는 서비스입니다.
> NEST helps international students at Hanyang University ERICA find out what they need to do after reading a notice and explore community posts and local information in their preferred language.

**배포 URL / Live URL:** https://aix-2026-nest.vercel.app/login · [최종 시연 영상](https://www.youtube.com/watch?v=KDwimYUblEE)

## 1. 문제 정의 / Problem Definition

- 사용자 / Users: 한양대학교 ERICA 외국인 유학생
- 상황 / Situation: 한국어로 된 학교 공지에서 내가 대상인지 확인하거나 LMS 과제 안내에서 할 일과 기한을 파악할 때, 학교 근처 병원·약국을 찾거나 다른 학생과 소통할 때
- 페인포인트 / Pain point:
  - 공지 한 건을 처리하려면 ① 원문을 번역기에 옮기고, ② 자신이 대상인지 본문과 첨부 자료에서 다시 확인하고, ③ 준비할 서류와 절차를 정리하고, ④ 마감일을 개인 일정에 따로 적어야 하는 경우가 있다.
  - ⑤ 국내 유학생은 병원을 찾는 등 건강정보를 알아볼 때 언어 장벽과 낯선 의료 체계로 어려움을 겪을 수 있다. [윤정원(2021)](https://doi.org/10.3743/KOSIM.2021.38.4.231)
  - ⑥ 한국 학생과 이야기할 기회가 있어도 한국어로 대화를 이어가기 어려울 수 있다. [한대신문(2024)](https://www.hynews.ac.kr/news/articleView.html?idxno=12577)
- 성공 기준 / Success criteria:
  - **SCHOOL** — 공지 상세에서 본인의 해당 여부와 이유, 할 일과 마감을 선호 언어로 확인하고, 저장 가능한 마감을 개인 일정에 추가해 다시 찾을 수 있다. 대상이나 기한이 불확실하면 원문을 확인할 수 있다.
  - **LIFE · 생활 정보** — 학교 근처 병원·약국·마트를 종류별로 찾아 지도에서 위치를 보고, 긴급전화와 주한 공관 연락처를 확인할 수 있다.
  - **LIFE · 소통** — 게시판에 글과 댓글을 작성하고, 다른 언어의 글과 댓글을 선호 언어로 읽거나 원문으로 전환할 수 있다. 시연에서 새 글과 댓글은 작성한 탭에만 저장된다.

## 2. 사용자 확인 / User Validation

사전 인터뷰 4명 요지 / Summary of four interviews (2026년 10월 29일)

1. A(스위스 대학 3학년)는 학교 공지보다 현지 행정기관 공지가 더 어렵다고 했다. 학교 공지는 모르는 부분을 전담 직원에게 물을 수 있었다.
2. B(캐나다 대학 2학년)는 긴 과제 공지에 할 일이 많으면 헷갈려 생성형 AI로 요약했다. 학교 공지 요약과 개인 상황에 맞는 행정 안내를 원했다.
3. C(캐나다 대학 4학년)는 최근 한 달 동안 공지를 이해하는 데 어려움이 없었으며 별도로 필요한 기능도 없다고 답했다.
4. D(말레이시아 유학 경험자)는 서면 응답에서 행사 공지의 내용과 목적을 이해하기 어려워 번역 앱에 옮겨 읽었고, 생활 정보는 친구·선배에게 먼저 물었다고 답했다.

최근 한 달간 공지를 이해하기 어려웠던 횟수는 A~D 순서로 1회, 2회, 0회, 2회였다. 네 명 모두 공지 때문에 일을 놓치거나 늦게 마친 경험은 없었다. 팀은 공지를 번역한 뒤 대상·할 일·마감을 다시 찾고 정리하는 수고를 줄이는 데 집중했다.

11월 26일에는 사전 인터뷰 참여자 중 팀 외 2명에게 배포본 사용을 요청했다. 보고서에 사용 소감이 기록된 1명은 ‘쉬운 설명’에서 대상·서류·마감을 한눈에 볼 수 있었지만, 목록에 ‘확인 필요’가 뜬 이유는 상세를 열어야 알 수 있었다고 했다. AI의 배포본 점검 13개 항목은 별도로 기록했다.

## 3. 실행 방법 / How to Run

주차별 기록은 [활동지](docs/)에서 확인할 수 있다. 앱을 로컬에서 실행하려면 Git, Node.js 24, JDK 21을 준비하고 아래와 같이 서비스 저장소를 받는다.

```bash
git clone https://github.com/kyle891204/aix-2026-NEST.git
cd aix-2026-NEST

# 터미널 1 · 백엔드 (로컬 게스트 모드)
cd backend
cp .env.example .env
AUTH_DEMO_GUEST=true ./mvnw spring-boot:run

# 터미널 2 · 새 터미널에서 복제한 aix-2026-NEST 폴더로 이동한 뒤 실행
cd frontend
cp .env.example .env.local
npm ci
npm run dev
```

브라우저에서 `http://localhost:5173`을 열면 게스트로 동의·프로필 입력 후 SCHOOL과 LIFE를 둘러볼 수 있다. 게스트 모드에서 백엔드를 재시작하면 새 게스트 ID가 발급되어 동의·프로필을 다시 입력해야 하고 이전 ID로 저장한 개인 일정도 보이지 않는다. 11월 29일 송선우가 새 Windows PC에서 프론트·백엔드 실행과 API 연결을 확인했다. Windows PowerShell 명령은 [서비스 저장소의 실행 방법](https://github.com/kyle891204/aix-2026-NEST#3-실행-방법--how-to-run)을 참고한다.

시연할 때는 SCHOOL의 전체공지에서 공지 상세를 먼저 연다. 첫 조회 때 AI가 공지를 분석하고 결과를 서버 메모리에 저장한다. 홈의 ‘나에게 해당하는 공지’에는 분석 결과가 내 프로필에 ‘해당’하는 공지만 표시되므로 서버 재시작 직후에는 목록이 비어 있을 수 있다.

필요한 환경변수 / Required environment variables: Google 로그인은 `GOOGLE_CLIENT_ID`, 공지 분석·번역은 `GEMINI_API_KEY`, 공통 데모 계정의 과목 조회는 `LMS_API_TOKEN`을 백엔드에 설정한다. 지도는 프론트의 `VITE_KAKAO_MAP_JS_KEY`를 사용한다. 개발용 키는 팀에 문의한다. 공개 배포에서는 방문자가 데모 암호를 입력해 공통 계정의 과목을 조회한다. `VITE_DEMO_GUEST`는 백엔드 게스트 모드 없이 프론트 화면을 미리 보는 설정이다. [백엔드 환경설정 예시](https://github.com/kyle891204/aix-2026-NEST/blob/main/backend/.env.example) · [프론트 환경설정 예시](https://github.com/kyle891204/aix-2026-NEST/blob/main/frontend/.env.example) · [배포 문서](https://github.com/kyle891204/aix-2026-NEST/blob/main/docs/deployment.md)

## 4. 아키텍처 / Architecture

![architecture](https://raw.githubusercontent.com/kyle891204/aix-2026-NEST/main/docs/architecture.png)

- 표현 계층 / Presentation: React가 SCHOOL·LIFE 화면, 선호 언어와 원문 전환을 담당한다. 프로필·동의·화면 언어·게시글·댓글은 현재 탭에, 개인 일정·입출국 체크리스트·공지별 할 일 체크는 계정별로 같은 브라우저에 저장한다. 회원 DB와 프로필·동의의 서버 저장, 개인별 LMS 연결은 이번 시연 범위에서 제외했다.
- 로직 계층 / Logic: Spring Boot가 인증·세션을 확인하고, 공지에서 추출한 조건과 사용자 프로필을 비교해 해당 여부와 이유를 반환한다. 단과대는 공지 조회 범위를 정하는 데 쓴다.
- 데이터 계층 / Data: 학교·국제처·단과대 공개 게시판에서 공지를 수집해 분석 결과와 함께 서버 메모리에 보관한다. 학사일정은 JSON으로 제공하고, 과목알림은 공통 데모 계정의 Canvas LMS API에서 읽는다. [서비스 구조 문서](https://github.com/kyle891204/aix-2026-NEST/blob/main/docs/architecture.md)

## 5. 기술 스택과 선택 이유 / Tech Stack and Rationale

- **React · TypeScript · Vite** — 공지·과목·게시판을 화면별로 구성하고, API 응답의 자료형을 프론트에서 확인한다.
- **Java 21 · Spring Boot** — 로그인 세션과 공지 판별 규칙을 한곳에서 관리하고, 외부 API 키는 서버에 보관한다.
- **jsoup · Gemini** — jsoup으로 공개 게시판 HTML에서 공지 본문과 원문 링크를 수집한다. Gemini는 문맥에 따라 대상·기한·서류를 추출하고 공지와 게시글·댓글을 번역한다.
- **Canvas LMS API · Kakao Maps SDK** — LMS가 제공하는 과제 마감을 읽어 일정에 저장하고, 병원·약국·마트는 지도에서 위치를 확인할 수 있게 한다.
- **Vercel · Render** — 프론트와 백엔드를 각각 배포하고, Vercel이 화면의 `/api` 요청을 Render로 전달한다.

## 6. 팀 구성 / Team

| 이름 Name | 담당 영역 Area | 주요 이슈 Issues |
|---|---|---|
| 강수연 | 사용자 인터뷰, 학교 공지 수집·AI 분석·번역, 입출국 체크리스트, 공지·과제 마감 저장, 서버 보안 | [#7](https://github.com/kyle891204/aix-2026-NEST/issues/7) · [#8](https://github.com/kyle891204/aix-2026-NEST/issues/8) · [#10](https://github.com/kyle891204/aix-2026-NEST/issues/10) |
| 김용태 | 로그인·회원가입, 게시글 AI 번역, 다국어 UI·디자인, 국적별 긴급연락처, 배포 | [#5](https://github.com/kyle891204/aix-2026-NEST/issues/5) · [#13](https://github.com/kyle891204/aix-2026-NEST/issues/13) · [#16](https://github.com/kyle891204/aix-2026-NEST/issues/16) · [#20](https://github.com/kyle891204/aix-2026-NEST/issues/20) |
| 송선우 | 장터·질문 게시판, 주변 편의시설 지도·정보, 통합 검증, 발표자료 시안, 개발 문서 정리 | [#11](https://github.com/kyle891204/aix-2026-NEST/issues/11) · [#12](https://github.com/kyle891204/aix-2026-NEST/issues/12) · [#14](https://github.com/kyle891204/aix-2026-NEST/issues/14) · [#18](https://github.com/kyle891204/aix-2026-NEST/issues/18) |
| 이재림 | 맞춤 대시보드, LMS 과목알림, 학사·개인 일정, 학교 공지 수집, 학교 데이터·공지 번역, 공통 API | [#6](https://github.com/kyle891204/aix-2026-NEST/issues/6) · [#9](https://github.com/kyle891204/aix-2026-NEST/issues/9) · [#10](https://github.com/kyle891204/aix-2026-NEST/issues/10) · [#71](https://github.com/kyle891204/aix-2026-NEST/issues/71) |

## 7. 라이선스 / License

MIT — 선택 이유 / Why: 수업에서 공개한 결과물을 저작권 표시와 라이선스 고지를 유지하는 조건으로 참고·수정·재사용할 수 있도록 선택했다. 학교 공지와 학사일정, 공관 연락처 등 외부 자료는 각 출처의 이용 조건을 따른다. [활동지 저장소 라이선스](LICENSE) · [서비스 저장소 라이선스](https://github.com/kyle891204/aix-2026-NEST/blob/main/LICENSE)
