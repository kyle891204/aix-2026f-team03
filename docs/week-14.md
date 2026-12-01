# 14주차 활동지 / Week 14 Worksheet

**최종 데모데이 / Final demo day**

- 작성일 / Date: 261202
- 참여자 / Present: 강수연, 김용태, 송선우, 이재림
- 결과보고서 / Report chapter: 6장 결과·7장 사용자 테스트·8장 AI 활용·9장 한계
- 최종 반영 / Feeds into: 최종 평가 / final assessment

---

## 7분 발표 구성과 담당자 / 7-minute structure and speakers

1. 문제·사용자 Problem & users: 한국어 공지를 번역한 뒤에도 대상·할 일·마감을 찾아 정리해야 하는 외국인 유학생의 부담을 설명한다. 담당 미기입.
2. 시연 Live demo: Google 로그인 후 SCHOOL 홈에서 ‘나에게 해당하는 공지’와 ‘과목일정’ 탭을 차례로 보여준다. 과목일정은 과목알림에 데모 암호를 입력한 상태에서 시연한다. 학교공지 탭으로 돌아가 공지 상세를 열고 대상·할 일·마감·원문을 확인한다. 과목알림에서 마감 전 과제를 골라 개인 일정에 저장하고, LIFE 예시 글·답글에서 선호 언어 전환과 원문 보기를 보여준다. [공지](https://github.com/kyle891204/aix-2026-NEST/blob/main/docs/features/notices.md) · [과목알림](https://github.com/kyle891204/aix-2026-NEST/blob/main/docs/features/courses.md) · [게시판 번역 시연](https://github.com/kyle891204/aix-2026-NEST/blob/main/docs/features/translation.md#L5). 담당 미기입.
3. 어려웠던 결정 Hard decision: 비자별 안내 대신 일반 입출국 체크리스트를 제공하고, 개인 LMS 연결 대신 공통 데모 계정으로 과목알림을 시연한 이유를 설명한다. [입출국](https://github.com/kyle891204/aix-2026-NEST/blob/main/docs/features/immigration.md) · [공통 LMS](https://github.com/kyle891204/aix-2026-NEST/blob/main/docs/deployment.md#L24). 담당 미기입.
4. AI 활용 Use of AI: Gemini는 학교 공지 상세에서 핵심 정보를 추출하고 본문을 번역한다. 게시글·답글, 대시보드·과목알림·학사일정의 제목도 번역한다. 편의시설 실시간 검색에서는 목록에 보이는 시설 이름과 상세를 연 시설의 주소를 번역한다. 주요 시설 15곳에는 고정 번역을 쓴다. LMS 과제 마감은 Canvas 값을 사용하며, LMS 공지 마감은 본문 규칙으로 찾는다. 번역에 실패하면 원문을 다시 확인할 수 있다. 담당 미기입.
5. 남은 과제 Remaining work: 개인별 LMS 연동, 게시글의 탭·기기 간 공유, 실제 유학생 대상 사용성 검증을 구분해 설명한다. 담당 미기입.

## 시연 준비 / Demo preparation

- [x] URL: [NEST 시연 주소](https://aix-2026-nest.vercel.app/login)
- [x] 데이터 Data: 마감이 남은 LMS 과제가 저장되는지 시연 직전에 확인한다. 로그인 후 과목알림에서 데모 암호를 입력한다. LIFE는 예시 글과 가상 댓글을 사용한다.
- [x] 녹화본 Recording: 최종 시연 영상의 위치 또는 링크 확인 후 표시.
- [x] 화면공유 Screen share: 발표 환경에서 창·화면공유와 로그인·언어 전환을 실행해 본 후 표시.

## 답하지 못한 질문 / Questions you could not answer

## 결과보고서 진행 상황 / Report progress

- [x] 1~3장 (문제와 사용자·요구사항·기존 서비스와의 차이)
- [x] 4~5장 (범위 결정·설계와 구현)
- [x] 6~7장 (결과·사용자 테스트와 개선)
- [x] 8~10장 (AI 활용과 판단·한계와 윤리적 판단·결론과 소감)
- 담당자 / Who writes what: 김용태



---

> 수업 종료 시 커밋하세요 / Commit this at the end of class
> `git add docs/week-14.md && git commit -m "docs: 14주차 활동지 작성"`
