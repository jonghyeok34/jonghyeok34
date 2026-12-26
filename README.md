# 박종혁 · AI & Backend

8년 차 백엔드 개발자로, 기업 IR 업무를 자동화하는 AIR의 **제품 운영을 총괄**합니다. 초기 제품(MVP)에서 DART 공시 수집기와 IR 문서 생성 API를 개발했습니다. 이후 IR 담당자용 AI 에이전트를 설계하고 배포했습니다. 답변 평가 도구를 개발하고 운영 중 발견한 오류를 개선해 왔습니다.

[AIR 기술 사례와 실행 예제](https://github.com/jonghyeok34/ai-agent-air-showcase) · [AIR 서비스](https://iragentair.com/about) · [에이전트 사용 화면](https://docs.iragentair.com/guides/dashboard-ai-navigator) · [포트폴리오](https://jonghyeok34.github.io/portfolio/) · [이메일](mailto:jonghyeok34.work@gmail.com)

## AIR · 기업 IR 업무 자동화

**메뉴를 안내하던 대화창에서 FAQ 초안까지 저장할 수 있게 했습니다.**  
서버에서 요청과 권한을 검증해 조회 7종은 즉시 실행합니다. FAQ 초안 저장, 문서 생성, 공시 번역 시작, 챗봇 말투 변경은 담당자가 대화창에서 확인한 뒤 실행합니다. [FAQ 편집과 게시](https://docs.iragentair.com/guides/investor-questions-publish-faq)는 별도 화면에서 진행합니다.

**답변을 보류해야 할 때도 평가했습니다.**  
기업 10곳의 요약 자료와 FAQ를 검색하는 IR 채팅에 **사실 확인 120문항과 답변 보류 20문항**을 구성했습니다. 검색 근거에 충실하게 답하는지, 정보가 부족할 때 추측을 삼가는지 평가했습니다.

**운영 중 정상 답변을 잘못 분류한 원인을 추적했습니다.**  
표가 잘리거나 수치가 반올림되면 올바른 답도 저신뢰로 분류됐습니다. 사실 검증과 미답변·부분 답변 선별을 분리한 뒤, 오탐 3건을 다시 평가해 모두 정상으로 확인했습니다.

**공시 번역의 공식 용어 일치 여부를 비교했습니다.**  
사용자가 승인한 용어를 유지하며 OpenDART 공식 영문 표기를 적용했습니다. 동일 보고서 한 건의 번역 초안에서 재무 항목 40개 중 공식 표기와 일치한 항목이 **19개에서 33개로** 늘었습니다.

## 주력 기술과 검색 시스템 경험

- **AIR** · TypeScript, Next.js, PostgreSQL, pgvector, RAG
- **버즈니** · Python, Elasticsearch, Kafka로 하루 100만 건 이상의 요청을 처리하는 검색 시스템을 개발·운영했습니다.
