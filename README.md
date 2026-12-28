# 유종훈 (Yu Jonghun)
> **Full-Stack Developer** | jh42089@naver.com

다년간의 Full Stack 개발 경험을 보유하고 있으며, 특히 Backend(PHP, NodeJS) 및 데이터베이스 설계와 처리에 높은 숙련도를 갖추고 있습니다. 웹 프론트엔드 태동기부터 현대적인 프레임워크(React, Next.js)까지 폭넓은 기술 스택을 실무에 적용해 왔습니다.

---

## 🛠 Tech Stack

- **Frontend**: Javascript (ReactJS, Next.js), HTML/CSS, jQuery
- **Backend**: PHP (Codeigniter, Wordpress), Javascript (NodeJS, NestJS)
- **Database**: MySQL, Oracle
- **Cloud/Infra**: AWS, CI/CD (Github, Gitlab)
- **Other**: GraphQL (Apollo Server), TypeScript
- **AI**: Claude API (구조화 출력, 프롬프트 캐싱), MCP 서버, LLM 에이전트 설계, 프롬프트 엔지니어링

---

## 🚀 Side Project

### legacy-db-mcp: 레거시 MySQL용 읽기 전용 MCP 서버 | 2026.12
[github.com/Enosh-Yu/legacy-db-mcp](https://github.com/Enosh-Yu/legacy-db-mcp)

외래 키도 설명도 없는 오래된 MySQL을 AI가 근거를 갖고 이해하고, 읽기 전용으로만 조회하게 하는 MCP 서버. 관계와 상태값의 뜻을 스키마가 아니라 **PHP 코드에서 찾아 파일과 줄 번호로 제시**합니다.
- **관계 추정**: 컬럼 이름, 실제 값의 겹침, CodeIgniter 3의 JOIN을 합쳐 판단. 외래 키가 없는 테스트용 쇼핑몰 DB에서 관계 35개 중 34개를 찾았고 틀린 것은 없음
- **권한 설계**: SELECT 전용 계정 강제, SQL 검사, 읽기 전용 트랜잭션, 자원 제한, 민감 컬럼 차단을 겹쳐 적용. 공개된 우회 사례를 포함한 공격 SQL 56개 차단
- **사람의 확정**: 추정과 확정을 구분하고, 확정은 사람이 관리하는 용어 사전으로만 가능
- **Tech**: TypeScript, Node.js, MCP SDK v2, MySQL 5.7/8.0, php-parser, Vitest, Docker, GitHub Actions

### php2nest: 레거시 PHP → NestJS AI 마이그레이션 에이전트 | 2026.12
[github.com/Enosh-Yu/php2nest](https://github.com/Enosh-Yu/php2nest)

CodeIgniter 3 컨트롤러와 모델을 읽어 NestJS 모듈과 Jest 테스트로 옮기는 CLI 도구. 성공 기준을 "그럴듯한 코드"가 아니라 **원본 PHP와 같은 요청에 같은 응답을 내는지**로 두고 설계했습니다.
- **분석기**: php-parser AST로 라우트, 검증 규칙, Query Builder 체인, 응답 상태 코드, SQL 스키마를 구조화된 JSON으로 추출
- **생성 에이전트**: Claude API로 모델과 컨트롤러를 생성하되, Prisma 스키마와 앱 뼈대, mysqli 문자열 반환이나 CI3 검증 순서 같은 레거시 동작은 결정적 코드와 런타임 도우미로 고정
- **자기 수정 루프**: 생성 결과를 설치, 타입 체크하고 PHP 원문에서 기대값을 뽑은 Jest 테스트를 만들어 실행한 뒤, 실패를 파일을 만든 단계로 되돌려 최대 3회 수정
- **골든 테스트**: 라우트와 검증 규칙에서 경계값 요청을 자동 생성해 두 앱의 응답과 DB 결과를 비교하는 `verify` 명령. 벤치마크 앱에서 108개 요청과 4개 테이블 모두 일치, 일부러 넣은 버그는 필드 단위로 검출
- **Tech**: TypeScript, Node.js, Claude API, NestJS 11, Prisma 7, Jest, Vitest, Docker, GitHub Actions

---

## 💼 Work Experience

### 퍼퓸그라피(주) | 2022.04 ~ 2026.05
**핵심 역할: 자사 서비스 유지보수 및 개발 인프라 최적화**
- **AI 기반 개발 프로세스 혁신**: Gemini 및 Claude 등 LLM을 활용한 코드 최적화, 자동화 스크립트 작성으로 개발 생산성 30% 이상 향상
- **사내 기술 세미나 주도**: '비개발자를 위한 개발 지식', '초보자를 위한 LLM', 'Gemini CLI 업무 활용법', '프롬프트 엔지니어링 소개' 등 발표로 기술 공유 문화 확산
- **사내 NAS 인프라 구축 및 운영**: Synology/Linux 기반 NAS에 Gitea(Self-hosted Git), Git-runner(CI/CD), VPN, n8n(워크플로우 자동화) 등을 설치 및 운용하여 독자적인 개발 환경 구축
- **사내 어드민/백오피스 사이트 구축**: 비즈니스 운영 효율화를 위한 전용 관리 시스템 개발 및 고도화
  - **Tech**: Next.js, NestJS (NodeJS), AWS, Docker
- 카페24 플랫폼 기반의 향수 쇼핑몰 사이트 유지 보수 및 기능 최적화

### 클라우봇(주) | 2018.03 ~ 2022.03
**핵심 역할: 다양한 교육 플랫폼(LMS) 및 비대면 학습 솔루션 구축**
- **비대면 학습 플랫폼 구축**: NodeJS, GraphQL(Apollo), TypeScript, React 기반의 모던 웹 아키텍처 설계
- **청담교육/새김교육 LMS 구축**: Codeigniter 및 React를 활용한 학습툴 및 관리자 페이지 개발
- **자사 LMS 유지보수**: Legacy PHP 기반 시스템 고도화 및 학습툴 추가 개발

### 아이니웨딩네트웍스(주) | 2015.07 ~ 2018.02
- 사내 홈페이지 및 고객관리시스템(CRM) 유지보수
- PHP(Codeigniter) 기반의 신규 프로모션 페이지 및 서비스 개발

### 이파트(주) | 2013.03 ~ 2015.06
**핵심 역할: 공공기관 및 교육기관 웹 서비스 통합 구축**
- **서울대 농생대/경기연구원/경기관광공사**: PHP 및 CMS(Wordpress)를 활용한 예약/스케줄/기기 관리 시스템 구축 (Oracle/MySQL 연동)
- **경륜경정 홈페이지 리뉴얼**: Java(JSP, Struts, iBatis) 기반 프레임워크 활용 기능 구현
- 독립기념관, 서울284 등 다수의 대외용 웹사이트 구축 총괄

### 서울전시간훈련 (비영리단체) | 2008.02 ~ 2013.02
- Moodle(LMS) 커스터마이징을 통한 온라인 훈련 사이트 구축 및 운영 (PHP, MySQL)

### 미디어코러스(주) | 2004.12 ~ 2007.12
- SKT MMS Client 프로젝트 개발 및 포팅 지원 (C++, WIPI)
- 피처폰 환경에서의 SMS/MMS 문자 통신 프로그램 최적화

---

## 🎓 Education
- **서울시립대학교** 전자전기공학부 학사 (1997.03 ~ 2004.02)
