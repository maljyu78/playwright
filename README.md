# playwright
- 진행 인원 : 1명
- 목적 : SauceDemo 웹사이트를 대상으로 POM(Page Object Model) 구조를 설계하고 자동화 테스트 시나리오 생성
- 테스트 대상 : https://www.saucedemo.com (Swag Labs)
- 언어 및 프레임워크 : Playwright (TypeScript), Node.js
- 인프라 및 AI : Generative AI(GPT Chat model), GitHub Actions, Slack Webhook
- 결함 관리 : GitHub Issues

[진행 상황]
- Playwright + TypeScript 프로젝트 초기 환경 세팅
- 테스트 케이스, 페이지 클래스, 테스트 데이터 파일을 나누어 POM 구조로 설계
- Gen AI를 활용하여 GitHub Actions CI 기본 파이프라인 연동 및 Slack Webhook을 통한 테스트 결과 전송
- 구현된 기능의 동작을 바탕으로 초기 Regression test에 적합한 케이스로 자동화 테스트 시나리오 생성
- 테스트 중 발견한 결함은 GitHub Issues 탭에 등록 및 자동화 테스트 케이스 추가

[주요 파일 구조]

data
- test-data.ts

pages
- components
  - header.ts
- base.ts
- cart.ts
- checkout.ts
- complete.ts
- login.ts
- overview.ts
- product.ts

tests
- cartPageTest.spec.ts
- checkoutPageTest.spec.ts
- loginPageTest.spec.ts
- productPageTest.spec.ts
