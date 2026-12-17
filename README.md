# 김수진 | AI Service Developer & Product Builder

## About Me

사람들이 같은 상황에서도 서로 다른 선택을 하는 이유가 궁금합니다. 책을 읽으며 다른 사람의 경험을 접하는 것을 좋아했고, 저도 누군가가 직접 참여하고 선택할 수 있는 서비스를 만들고 싶어 개발을 시작했습니다.

제가 만든 서비스를 써 본 사람의 이야기를 듣고, 그 의견을 다음 버전에 반영할 때 보람을 느낍니다.

## Featured Projects

### [LogGuard](https://github.com/lightleaping/case-based-anomaly-agent) · 웹 서비스 장애 조사

**5인 팀의 팀장 · AI Agent와 백엔드 개발 · 시스템 통합**  
웹 서비스 운영자가 이상 징후를 발견한 시점부터 조치 결과를 기록할 때까지 관련 자료를 사건별로 모았습니다. AI가 인용한 기록의 ID를 서버에서 대조하고, 보고서에는 작성 당시의 근거를 남겼습니다.

`Python` `Kotlin` `Spring Boot` `FastAPI` `AI Agent`

[로그 선별과 AI 분석](https://github.com/lightleaping/case-based-anomaly-agent/blob/6d724e8a149be67b37818d42de399b0c7a0f08c8/apps/api/src/main/kotlin/dev/logguard/api/GenerativeAnalysis.kt#L114) · [잘못된 근거를 거부하는 테스트](https://github.com/lightleaping/case-based-anomaly-agent/blob/6d724e8a149be67b37818d42de399b0c7a0f08c8/apps/api/src/test/kotlin/dev/logguard/api/GenerativeOutputValidatorTest.kt) · [보고서 버전 관리](https://github.com/lightleaping/case-based-anomaly-agent/blob/6d724e8a149be67b37818d42de399b0c7a0f08c8/apps/api/src/main/kotlin/dev/logguard/api/IncidentReport.kt)

### [BizTalk AI](https://github.com/lightleaping/biztalk-ai) · 업무 영어 회화

**개인 졸업작품 · 웹과 Android 앱 기획·개발**  
회의나 협상 상황에서 AI와 영어로 대화하고, 방금 교정받은 표현으로 다시 연습할 수 있게 만들었습니다. 다른 학습자와 연습 주제를 공유할 때는 개인의 답변과 점수를 공개하지 않도록 했습니다.

`Kotlin` `Spring Boot` `MySQL` `OpenAI API`

[교정 결과와 복습 목록 연결](https://github.com/lightleaping/biztalk-ai/blob/63f00d25f6474f845c355839c304427f43381bf0/backend/src/main/kotlin/com/lightleaping/bizenglish/application/scenario/ScenarioSessionService.kt#L580) · [주제 공유 API](https://github.com/lightleaping/biztalk-ai/blob/63f00d25f6474f845c355839c304427f43381bf0/backend/src/main/kotlin/com/lightleaping/bizenglish/api/community/CommunityController.kt#L100) · [두 계정으로 확인한 커뮤니티 기능](https://github.com/lightleaping/biztalk-ai/blob/63f00d25f6474f845c355839c304427f43381bf0/web/scripts/community-multiuser-e2e.mjs)

### [Structured Bloom](https://github.com/lightleaping/structured-bloom-ai-service) · 일상 활동 추천

**개인 프로젝트 · 사용자 피드백 반영과 웹 앱 개발·배포**  
처음에는 사용자의 상태와 여유 시간에 맞춰 행동 하나를 추천했습니다. 상황을 더 설명하고 싶다는 의견을 듣고, 요약을 수정한 뒤 세 가지 행동을 비교해 고를 수 있도록 바꿨습니다.

`Python` `FastAPI` `GitHub Actions`

[추천 규칙](https://github.com/lightleaping/structured-bloom-ai-service/blob/f787f7360dbac6b550afa40f0d31142f79177a2e/backend/app/service.py) · [사용자 시나리오 테스트](https://github.com/lightleaping/structured-bloom-ai-service/blob/f787f7360dbac6b550afa40f0d31142f79177a2e/frontend/tests/mvp-scenarios.test.mjs) · [개선 전](https://s23.aiweb2026.site/app/) · [개선 후](https://s23.aiweb2026.site/mvp/)

## How I Build

- **사용자가 다음에 할 일부터 생각합니다.** 영어 표현을 교정받은 사람이 그 표현을 어디에서 다시 연습할 수 있을지까지 살펴봅니다.
- **기술을 선택한 이유를 설명할 수 있도록 공부합니다.** 낯선 코드는 직접 실행하고 입력값을 바꿔 보며 동작을 확인합니다.
- **배포한 뒤에도 개발을 이어갑니다.** Structured Bloom은 수업이 끝난 뒤에도 사용자 의견을 반영해 다시 만들고, 개선한 버전을 교수님께 시연했습니다.

## Contact

[GitHub](https://github.com/lightleaping) · [workingskyroad@gmail.com](mailto:workingskyroad@gmail.com)
