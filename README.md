# 김수진 | 백엔드 · AI 서비스 개발

사용자가 다음에 무엇을 하려는지 생각하며 서비스를 만듭니다. 장애를 조사하는 사람에게는 AI가 인용한 로그가, 영어를 연습하는 사람에게는 방금 교정받은 표현을 다시 써 볼 기회가 필요했습니다.

Kotlin과 Spring Boot로 API와 데이터 저장 구조를 설계하고, Python과 FastAPI로 분석·추천 기능을 개발했습니다.

## Featured Projects

### [LogGuard](https://github.com/lightleaping/case-based-anomaly-agent) · 웹 서비스 장애 조사

**5인 팀장 · AI Agent와 백엔드 개발 · 시스템 통합**  
운영자가 이상 징후를 발견한 시점부터 조치 결과를 기록할 때까지 관련 자료를 사건별로 모았습니다. AI가 인용한 기록의 ID를 서버에서 대조하고, 보고서에는 작성 당시의 근거를 남겼습니다.

[로그 선별과 AI 분석](https://github.com/lightleaping/case-based-anomaly-agent/blob/6d724e8a149be67b37818d42de399b0c7a0f08c8/apps/api/src/main/kotlin/dev/logguard/api/GenerativeAnalysis.kt#L114) · [잘못된 근거를 거부하는 테스트](https://github.com/lightleaping/case-based-anomaly-agent/blob/6d724e8a149be67b37818d42de399b0c7a0f08c8/apps/api/src/test/kotlin/dev/logguard/api/GenerativeOutputValidatorTest.kt) · [보고서 버전 관리](https://github.com/lightleaping/case-based-anomaly-agent/blob/6d724e8a149be67b37818d42de399b0c7a0f08c8/apps/api/src/main/kotlin/dev/logguard/api/IncidentReport.kt)

### [BizTalk AI](https://github.com/lightleaping/biztalk-ai) · 업무 영어 회화

**개인 졸업작품 · 웹과 Android 앱 기획·개발**  
대화에서 교정받은 표현이 저장돼도 복습 목록에 보이지 않던 문제를 해결했습니다. 다른 학습자와 연습 주제를 공유할 때는 개인의 답변과 점수를 공개하지 않도록 했습니다.

[교정 결과와 복습 목록 연결](https://github.com/lightleaping/biztalk-ai/blob/63f00d25f6474f845c355839c304427f43381bf0/backend/src/main/kotlin/com/lightleaping/bizenglish/application/scenario/ScenarioSessionService.kt#L580) · [주제 공유 API](https://github.com/lightleaping/biztalk-ai/blob/63f00d25f6474f845c355839c304427f43381bf0/backend/src/main/kotlin/com/lightleaping/bizenglish/api/community/CommunityController.kt#L100) · [두 계정으로 확인한 커뮤니티 기능](https://github.com/lightleaping/biztalk-ai/blob/63f00d25f6474f845c355839c304427f43381bf0/web/scripts/community-multiuser-e2e.mjs)

### [Structured Bloom](https://github.com/lightleaping/structured-bloom-ai-service) · 일상 활동 추천

**개인 프로젝트 · 사용자 피드백 반영과 웹 앱 개발·배포**  
처음에는 사용자의 상태와 여유 시간에 맞춰 행동 하나를 추천했습니다. 상황을 더 설명하고 싶다는 의견을 듣고, 요약을 수정한 뒤 세 가지 행동을 비교해 고를 수 있도록 바꿨습니다.

[추천 규칙](https://github.com/lightleaping/structured-bloom-ai-service/blob/f787f7360dbac6b550afa40f0d31142f79177a2e/backend/app/service.py) · [사용자 시나리오 테스트](https://github.com/lightleaping/structured-bloom-ai-service/blob/f787f7360dbac6b550afa40f0d31142f79177a2e/frontend/tests/mvp-scenarios.test.mjs) · [개선 전](https://s23.aiweb2026.site/app/) · [개선 후](https://s23.aiweb2026.site/mvp/)

## Product & Engineering

Kotlin · Spring Boot · Python · FastAPI · React · TypeScript · JavaScript · SQL · PostgreSQL · MySQL · Docker · GitHub Actions

[GitHub] https://github.com/lightleaping · [Email] workingskyroad@gmail.com
