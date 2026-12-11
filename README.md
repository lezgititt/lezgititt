# 배승준 · Seungjun Bae

**반복되는 업무를 발견하고, 소프트웨어로 줄이는 일을 합니다.**

성균관대학교 전자전기공학부에서 공부하며, SOPT 서버파트에서 서비스 백엔드를 개발했습니다. 요즘 가장 관심 있는 문제는 문서·ERP처럼 현장에서 이미 쓰는 시스템을 연결해 사람이 매일 하던 일을 줄이는 것입니다.

[업무 자동화 사례](workplace-automation.md) · [개발 블로그](https://lezgititt.github.io/)

## 제품과 팀 프로젝트

### Branchat · 대화를 분기하는 Chrome 확장

긴 AI 대화에서 파생 질문 하나를 다른 갈래에서 이어갈 수 있도록 기획했습니다. 백엔드에서는 채팅과 폴더를 부모·자식 트리로 저장하고, 새 분기에 필요한 부모 맥락은 요약을 만들어 재사용합니다. Google OAuth, 토큰 관리, 컨테이너 배포를 구현했습니다.

[서버 코드](https://github.com/BranchatBH/Branchat-SERVER) · [Chrome 확장](https://github.com/BranchatBH/Branchat)

### NineDot · 만다라트 목표 관리

SOPT 팀의 서버 개발자로 Google 로그인, 회원 온보딩, Gemini 기반 할 일 추천 API를 맡았습니다. 사용자가 적은 목표와 온보딩 정보에 맞춰 할 일을 제안해 목표를 구체적인 행동으로 나누는 서비스입니다.

[서비스](https://ninedot-client.vercel.app/) · [서버 코드](https://github.com/SOPT-36-NINEDOT/NINEDOT-SERVER)

### NORA · 자율주행 시뮬레이션 데이터

SUMO에서 신호·차선·합류 상황별 차량 판단을 재구성할 수 있도록 데이터 컬럼을 설계했습니다. 팀과 함께 수집한 **10,000,262개 주행 전이**를 Hugging Face에 공개했습니다.

[프로젝트 페이지](https://tom020723.github.io/nora-project/) · [팀 코드](https://github.com/tom020723/Artificial-Intelligence-and-Control-for-Autonomous-Driving) · [데이터셋](https://huggingface.co/datasets/skku-av-team7/Nohyeong-AV)

## 현장 업무 자동화

| 업무 | 만든 도구 |
| --- | --- |
| 사내 문서 찾기 | HWP·엑셀·PDF를 색인하고, 대화창에서 필요한 문서를 질문으로 찾을 수 있는 RAG 검색을 MCP로 연결했습니다. |
| 근태 기록 입력 | Windows 프로그램으로 받은 근태 데이터를 검증하고 ERP로 전송하도록 자동화했습니다. |
| 조달 데이터 조회 | 공공 입찰 데이터를 한 화면에서 탐색할 수 있는 대시보드를 만들었습니다. [코드](https://github.com/dongkwangprism/dk_public_dashboard) |
| 준공 서류 작성 | 인수확인증 항목과 현장 사진을 순번으로 연결해 제출용 PDF를 자동 생성했습니다. [도구와 사용법](https://github.com/dongkwangprism/photo-report-generator/tree/main/photo_report_app) |

**기술** · Java · Spring Boot · Python · C# · PostgreSQL · Redis · Docker
