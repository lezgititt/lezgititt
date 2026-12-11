# 현장 업무 자동화

## 사내 문서 검색 · MCP / RAG

영업 업무에 필요한 자료가 NAS 여러 폴더에 분산되어 있어, 대화창에서 질문해 문서를 찾는 도구를 만들었습니다.

- **색인** · HWP/HWPX, 엑셀, PDF를 파싱해 검색 단위로 나누고, 문서 경로와 메타데이터를 함께 저장했습니다.
- **검색** · SQLite의 키워드 검색과 벡터 검색으로 후보를 찾고, MCP에서 검색과 원문 확인 기능을 제공했습니다.
- **운영** · 메모리가 제한된 NAS에서 돌아가도록 임베딩을 압축했습니다. 변경된 문서만 다시 색인하도록 증분 처리를 구성했습니다.

## 근태 기록 연동 · C# / Win32 / ECOUNT

기존 Windows 프로그램으로 받은 근태 기록을 담당자가 ERP에 옮겨야 했습니다. 수신과 검증, 전송을 한 흐름으로 연결했습니다.

- API가 없는 수신 프로그램은 Win32 UI 자동화로 조작하고, 수신된 기록에서 전송에 필요한 필드만 읽었습니다.
- 일별로 기록을 처리하고, 전송 결과를 상태로 남겨 재실행할 때 이미 처리한 항목을 구분할 수 있게 했습니다.

## 공개 저장소

- **조달 대시보드** · 나라장터 입찰 데이터를 수집해 업체·품목·기간별로 탐색합니다. [dk_public_dashboard](https://github.com/dongkwangprism/dk_public_dashboard)
- **사진대지 생성기** · 인수확인증 PDF의 항목을 사진 파일과 연결해 시공 사진대지 PDF를 생성합니다. [photo-report-generator](https://github.com/dongkwangprism/photo-report-generator/tree/main/photo_report_app)
