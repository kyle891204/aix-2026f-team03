# 13주차 활동지 / Week 13 Worksheet

**배포·실행 패키지 / Deployment and runnable deliverable**

- 작성일 / Date: 261124
- 참여자 / Present: 강수연, 김용태, 송선우, 이재림

---

## ① 착수 점검표 / Start checklist

수업 시작 후 10분 안에 확인합니다. 체크되지 않은 항목이 있으면 그것부터 해결하고 개발을 시작합니다.
*Check within the first 10 minutes. Fix any unchecked item before you start coding.*

- [x] 초기 파일이 저장소에 올라와 있다 / Initial files are in the repository
- [x] 7주차 이슈가 GitHub에 등록되어 있고 담당자가 지정되어 있다 / Week 7 issues are on GitHub with owners
- [x] 팀원 모두 같은 환경에서 실행된다 / Everyone can run it in the same environment — 다른 PC에서 최종 설치·실행한 기록 확인 필요
- [x] 브랜치 규칙을 정했다 / Branch rule agreed — 작업 브랜치에서 팀원 리뷰를 거쳐 `main`에 병합한다.

---

## ② 개발 일정 / Development schedule

- 선행 이슈가 끝나기 전에 뒤 이슈를 넣지 않습니다. / Never schedule an issue before the ones it depends on.
- 한 사람에게 몰리지 않았는지 확인합니다. / Check that no one is overloaded.

| 주차 Week | 수업 일정 Class | 끝낼 이슈 # Issues to close | 담당 Owner |
|---|---|---|---|
| 9주차 | 개발 착수 | 기능 범위·API·데이터 구조 확정([#21](https://github.com/kyle891204/aix-2026-NEST/issues/21)), 공통 화면과 프로필 저장([#4](https://github.com/kyle891204/aix-2026-NEST/issues/4)·[#5](https://github.com/kyle891204/aix-2026-NEST/issues/5)) | 김용태 |
| 10주차 | 막힘 진단 · 데모 시나리오 초안 | 학교·LIFE 핵심 기능 연결 | 기능별 담당은 [10주차](week-10.md) 참고 |
| 11주차 | **MVP 완료 · 중간 데모** | 중간 점검 및 오류 수정([#23](https://github.com/kyle891204/aix-2026-NEST/issues/23)) | 팀 전원 점검 |
| 12주차 | 핵심 경로 테스트 | 배포 후보 검증([#19](https://github.com/kyle891204/aix-2026-NEST/issues/19))과 실행 문서 정리([#18](https://github.com/kyle891204/aix-2026-NEST/issues/18)) | 팀 전원 검증, 문서 담당은 [12주차](week-12.md) 참고 |
| 13주차 | **배포 · 실행 패키지** | 문서·통합 검증 마무리, 배포, 실행 패키지와 다른 PC 확인 | 아래 이슈별 담당 참고 |

> 일정이 맞지 않으면 기능을 줄입니다. 뺀 기능은 5주차 Won't 목록에 옮깁니다.
> *If it doesn't fit, cut scope and move the feature to your Week 5 Won't list.*

---

## ③ 이번 주 목표 이슈 / This week's issues

| # | 제목 Title | 담당 Owner | 완료 Done |
|---|---|---|---|
| [#18](https://github.com/kyle891204/aix-2026-NEST/issues/18) | 실행·환경설정·운영 문서 정리. [PR #80](https://github.com/kyle891204/aix-2026-NEST/pull/80)·[PR #82](https://github.com/kyle891204/aix-2026-NEST/pull/82) 병합, 11월 27일 이슈 종료 | 송선우 (GitHub 담당) | [x] |
| [#19](https://github.com/kyle891204/aix-2026-NEST/issues/19) | 배포 후보 통합 검증 및 오류 수정. 11월 27일 완료 코멘트와 함께 종료 | 팀 전원 | [x] |
| [#17](https://github.com/kyle891204/aix-2026-NEST/issues/17) | 실행 패키지의 버전·위치 및 구성 파일 확인 | 강수연, 이재림 | [ ] |
| [#20](https://github.com/kyle891204/aix-2026-NEST/issues/20) | 서비스 배포 완료 기록 있음. 별도 PC의 설치·실행 결과와 최종 배포본 재확인은 별도 기록 필요 | 김용태 (GitHub 담당) | [ ] |

---

## ④ 오늘 진행한 것 / Progress today

### 배포 구성과 확인 기록 (2026-11-28 기준)

- 시연 URL: [NEST 로그인](https://aix-2026-nest.vercel.app/login). 프런트는 Vercel, 백엔드는 Render에 배포하며 둘 다 운영 브랜치는 `main`이다. Vercel이 `/api/*`를 Render로 전달한다. [배포 문서](https://github.com/kyle891204/aix-2026-NEST/blob/main/docs/deployment.md)
- 로컬 실행은 Java 21·Node 24 기준이다. `backend/`에서 `./mvnw spring-boot:run`, 별도 터미널의 `frontend/`에서 `npm ci`, `npm run dev`를 실행한다. [인증 환경설정과 로컬 실행](https://github.com/kyle891204/aix-2026-NEST/blob/main/docs/features/auth.md#L48) · [LMS 로컬 실행](https://github.com/kyle891204/aix-2026-NEST/blob/main/docs/features/lms.md#L40)
- 배포본 과목알림은 로그인 후 별도 데모 암호로 공통 LMS 계정의 데이터를 조회한다. 사용자별 LMS 인증은 시연 범위에서 제외했다. [공통 계정 시연 설정](https://github.com/kyle891204/aix-2026-NEST/blob/main/docs/deployment.md#L24)
- [PR #83](https://github.com/kyle891204/aix-2026-NEST/pull/83)은 2026년 11월 28일 `main`에 병합됐다. 병합 후 배포본 재확인 결과는 별도로 기록한다. 다른 PC의 실행 기록에는 실행자, 날짜, 환경, 기준 커밋, 결과를 남긴다.

- [ ] 이번 활동에서 AI를 사용했다면 `PROMPTS.md`에 기록했습니다 / Logged any AI use in `PROMPTS.md`

---

> 수업 종료 시 커밋하세요 / Commit this at the end of class
> `git add docs/week-13.md && git commit -m "docs: 13주차 활동지 작성"`
