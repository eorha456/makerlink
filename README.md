# MakerLink

제조기업이 자재 요청·공급 등록부터 제안·채택 시 연락처 공개, 홍보 전환 성과 집계까지 처리하는 B2B 자재 매칭 웹 서비스입니다. (개인 프로젝트 / 기획·설계·개발·배포 1인 수행, 집중 개발 약 7일)

- **개발 기간**: `2026.11 ~ 2026.12`
- **실배포 URL**: [https://makerlink.onrender.com](https://makerlink.onrender.com) *(Render 무료 서버 특성상 15분 이상 미접속 후 첫 접속 시 기동에 30~50초가 소요될 수 있습니다.)*
- **상태 확인**: [`/api/ready`](https://makerlink.onrender.com/api/ready)

[![CI](https://github.com/eorha456/makerlink/actions/workflows/ci.yml/badge.svg)](https://github.com/eorha456/makerlink/actions/workflows/ci.yml)
![Live Demo](https://img.shields.io/badge/Live%20Demo-Render-46E3B7?logo=render&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-19%20passed-2ea44f)
![Stack](https://img.shields.io/badge/Stack-Node.js%2024%20%7C%20Express%205%20%7C%20React%2019%20%7C%20MySQL-334155)

### 체험 계정 (상단 전환 바로 별도 가입 없이 즉시 체험)

| 역할 | 진입 방법 | 권한 / 확인 범위 |
| --- | --- | --- |
| 구매기업 (`한빛정밀기계`) | 상단 **구매기업(한빛정밀)** 버튼 클릭 | 자재 요청 등록, 받은 제안 채택·거절, 매칭 연락처 확인, 홍보 성과 대시보드 |
| 공급기업 (`대성패키징`) | 상단 **공급기업(대성패키징)** 버튼 클릭 | 공급 품목 등록, 제안·문의 발송, 매칭 완료 건 상대 기업 연락처 확인 |
| 비로그인 방문자 | 링크 접속 후 바로 조회 | 피드 검색, 카테고리 필터, 게시물 상세 조회 |

> 체험 로그인(`POST /api/auth/demo`)은 `ENABLE_DEMO_LOGIN=true` 환경에서만 허용되며, 허용 목록(`buyer`/`supplier`) 외 계정은 발급하지 않습니다.

---

## 1. 프로젝트 배경

중소 제조기업이 자재를 급히 수급하거나 남는 재고를 처분할 때 전화와 지인 소개에 의존하는 경우가 많아 조건 비교와 이력 관리가 어렵습니다. 모바일·PC 웹에서 자재 요청과 공급 품목을 한곳에 모아 검색하고, 제안 채택 이후에만 연락처를 공개하며, 게시물이 실제 문의로 얼마나 이어졌는지까지 확인할 수 있도록 설계했습니다.

---

## 2. 핵심 기능 시연

### 1) 자재 매칭 피드 조회 · 상세 · 등록
상태 배지(`모집 중`/`협의 중`/`매칭 완료`/`종료`), 게시물 상세 정보·마감 버튼, 자재 게시물 등록 폼 흐름입니다.

![자재 매칭 피드 조회 및 등록 시연](docs/assets/demo-feed-filter.gif)

### 2) 제안 채택 · 계정 전환 · 상호 연락처 공개
구매기업(`한빛정밀기계`)·공급기업(`대성패키징`) 전환과 채택 완료 건의 상호 연락처 공개 흐름입니다.

![제안 채택 및 연락처 공개 시연](docs/assets/demo-offer-accept.gif)

### 3) 기업 홍보 성과 대시보드 반영
상세 조회·문의 클릭·매칭 완료 건수(`1 → 2`) 증가 시 상단 KPI 카드와 전환율이 갱신되는 흐름입니다.

![기업 홍보 성과 대시보드 시연](docs/assets/demo-analytics.gif)

<details>
<summary><strong>고해상도 정적 스크린샷 (포트폴리오 캡처) 펼치기</strong></summary>

- **자재 매칭 피드** — 상단 체험 계정 전환 바, 검색·카테고리 필터, 거래 유형·상태 배지 4종  
  ![자재 매칭 피드](docs/assets/portfolio-feed.png)
- **내 활동 (채택 · 연락처 공개)** — 좌우 2열 제안 관리 및 채택 건 한정 상대 기업 연락처 노출  
  ![내 활동 및 매칭 연락처 공개](docs/assets/portfolio-activity.png)
- **기업 홍보 성과 대시보드** — 상단 4열 KPI와 게시물별 조회·클릭·접수·매칭 수 및 문의 전환율  
  ![기업 홍보 성과 대시보드](docs/assets/portfolio-analytics.png)

</details>

---

## 3. 주요 기능 & 구현 포인트

### 1) B2B 자재 요청·공급 피드 & 제안·채택 상태 연동
- 게시물 상태(`OPEN` → `NEGOTIATING` → `MATCHED` / `CLOSED`)와 제안 상태(`PENDING` → `ACCEPTED` / `REJECTED`)를 MySQL 트랜잭션으로 묶어 처리합니다.
- 한 제안을 채택하면 동일 게시물의 나머지 대기 제안은 자동으로 `REJECTED` 처리되고, 협의 중 마지막 대기 제안이 거절되면 게시물이 자동으로 `OPEN`으로 복귀합니다.
- 부모 행(`posts`) 선잠금(`SELECT ... FOR UPDATE`), `uq_offers_post_company` 유니크 제약, `ER_DUP_ENTRY → HTTP 409` 매핑을 적용하고 `CLOSED` 게시물 제안 결정 시 `409`를 반환하는지 테스트로 검증했습니다.

### 2) 매칭 당사자 한정 연락처 공개 & 홍보 성과 대시보드
- 기업 연락처(`companies.contact`)는 프론트엔드에서 숨기는 대신, `GET /api/offers/mine` SQL `CASE` 조건으로 `status = 'ACCEPTED'`인 거래 당사자 간에만 `counterpartyContact`로 응답합니다.
- 게시물 목록·단건·대시보드 조회 시 현재 대상 ID만 추려 `WHERE post_id IN (...) GROUP BY post_id`로 `post_events`·`offers`를 병렬 집계(`attachPostMetrics`)합니다.
- 상세 조회(`VIEW`)·문의 클릭(`CONTACT_CLICK`) 이벤트 API에 쿨다운 중복 억제(`VIEW` 60초, `CONTACT_CLICK` 10초)와 슬라이딩 윈도우 레이트 리밋(분당 60회)을 적용했습니다.

### 3) Stateless 보안 세션 · 체험 모드 · 자동 검증/배포
- 외부 세션 저장소 없이 `HMAC-SHA256` 서명 쿠키(`HttpOnly`, `SameSite=Lax`, 운영 `Secure`)로 8시간 세션을 관리하며, `crypto.timingSafeEqual` 비교, 쿠키 이름 경계 일치 파싱, Kakao OAuth `state` 검증을 적용했습니다.
- 보안 헤더(`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, 운영 `HSTS`), JSON 본문 `16kb` 제한, `x-powered-by` 비활성화, 에러 메시지 마스킹, `SIGTERM`/`SIGINT` 정상 종료를 구현했습니다.
- `node:test` 기반 API 라우트·인증/검증 테스트 **19건**을 작성했고, [GitHub Actions CI](.github/workflows/ci.yml)에서 `main` 푸시·PR마다 `npm ci → npm test → npm run build`를 자동 실행합니다.

---

## 4. 아키텍처 & DB 구조

```text
[React 19 + Vite 8]
   └─ fetch (credentials: include, /api)
[Express 5 API (apps/api)]
   ├─ auth / demo / companies / posts / offers / analytics
   ├─ shared (requestValidation, eventRateLimit)
   └─ config (mysql.pool TLS 1.2+, database-bootstrap 멱등 보강)
[MySQL / TiDB Cloud Serverless]
   └─ users (1) ─ (1) companies (1) ─ (N) posts (1) ─ (N) post_events / offers
```

### 데이터베이스 테이블 (5개)

| 테이블 | 역할 |
| --- | --- |
| `users` | 카카오 사용자 식별자(`kakao_id` UNIQUE) 및 닉네임 |
| `companies` | 사용자 1:1 기업 프로필(`company_name`, `business_type`, `region`, `contact`, `introduction`) |
| `posts` | 자재 요청(`REQUEST`)·공급(`SUPPLY`) 게시물 및 상태(`OPEN`/`NEGOTIATING`/`MATCHED`/`CLOSED`) |
| `post_events` | 상세 조회(`VIEW`)·문의 클릭(`CONTACT_CLICK`) 퍼널 이벤트 (`idx_post_events_post_type`) |
| `offers` | 기업 간 제안·문의 및 처리 상태 (`uq_offers_post_company`, `idx_offers_post_status`) |

### 주요 API 경로

| 도메인 | 경로 | 설명 |
| --- | --- | --- |
| **Auth** | `GET /api/auth/config`, `GET /api/auth/kakao`, `GET /api/auth/kakao/callback`, `POST /api/auth/demo`, `GET /api/auth/session`, `POST /api/auth/logout` | 인증 설정, 카카오 OAuth, 선택적 체험 로그인, 세션 조회·로그아웃 |
| **Companies** | `GET /api/companies/me`, `PUT /api/companies/me` | 내 기업 프로필 조회 및 등록·수정 |
| **Posts** | `GET /api/posts`, `GET /api/posts/mine`, `GET /api/posts/:postId`, `POST /api/posts`, `PATCH /api/posts/:postId/close`, `POST /api/posts/:postId/events` | 목록(검색·필터·페이징), 내 게시물/단건 조회, 등록, 마감, 이벤트 기록 |
| **Offers** | `GET /api/offers/mine`, `POST /api/offers`, `PATCH /api/offers/:offerId/status` | 받은·보낸 제안 조회(채택 건 한정 연락처), 제안 생성, 채택·거절 트랜잭션 |
| **Analytics** | `GET /api/analytics/dashboard` | 기업별 게시물 성과 및 전체 합계(조회·클릭·접수·매칭) 조회 |
| **Health** | `GET /api/health`, `GET /api/ready` | 프로세스 생존 및 DB 테이블 준비 상태 확인 |

---

## 5. 트러블슈팅

### ① 동시 중복 제안·중복 채택으로 인한 데이터 꼬임 방지
- **원인**: 동일 기업이 같은 게시물에 제안을 동시에 보내거나, 이미 채택·마감된 게시물에 상태 변경 요청이 겹칠 수 있는 구조였습니다.
- **문제**: 사전 `SELECT` 확인만으로는 경쟁 조건을 막지 못해 중복 제안 등록이나 상태 불일치가 생길 수 있었습니다.
- **해결**: [offers.router.js](apps/api/src/modules/offers/offers.router.js)에서 제안 생성·채택·거절을 트랜잭션으로 감싸고 부모(`posts`) 행을 먼저 `SELECT ... FOR UPDATE`로 잠가 락 순서를 통일했습니다. `offers(post_id, company_id)` 유니크 제약과 `ER_DUP_ENTRY → HTTP 409` 매핑을 추가해 DB·애플리케이션 양쪽에서 중복 요청을 차단했습니다.

### ② 성과 집계 조회 부하 및 이벤트 중복·남용 방어
- **원인**: 게시물 목록·대시보드마다 `post_events`·`offers` 집계가 필요하고, 공개 이벤트 API(`POST /api/posts/:postId/events`)는 비로그인 상태에서도 호출할 수 있었습니다.
- **문제**: 데이터가 누적되면 전체 테이블 집계로 응답이 느려지고, 새로고침이나 반복 호출로 조회·클릭 지표가 왜곡될 수 있었습니다.
- **해결**: [material-post-query.js](apps/api/src/modules/posts/material-post-query.js)에서 대상 게시물 ID만 추려 `WHERE post_id IN (...) GROUP BY post_id`로 병렬 집계하고 복합 인덱스(`idx_post_events_post_type`, `idx_offers_post_status`)를 적용했습니다. [eventRateLimit.js](apps/api/src/shared/eventRateLimit.js)로 쿨다운 중복 억제(`VIEW` 60초, `CONTACT_CLICK` 10초)와 슬라이딩 윈도우 레이트 리밋(분당 60회)을 추가했습니다.

### ③ 클라우드 운영 DB 전환 시 호환성 및 스키마 자동 보강
- **원인**: 로컬 MySQL 환경을 Render + TiDB Cloud Serverless로 옮기면서 TLS 필수 연결, `ON DUPLICATE KEY UPDATE` 시 `insertId=0` 반환, 기존 DB의 신규 컬럼·인덱스 누락이 발생했습니다.
- **문제**: 운영 환경에서 DB 연결이 거부되거나 시드 계정 조회가 실패하고, 신규 기능 컬럼이 없어 기동 오류가 날 수 있었습니다.
- **해결**: [mysql.pool.js](apps/api/src/config/mysql.pool.js)에서 TiDB 호스트 감지 시 TLS 1.2+를 자동 적용하고, [demo-seed.js](apps/api/src/modules/demo/demo-seed.js)는 `insertId` 대신 명시적 `SELECT id` 조회로 바꿨습니다. [database-bootstrap.js](apps/api/src/config/database-bootstrap.js)는 기동 시 `information_schema`를 점검해 누락된 `companies.contact` 컬럼과 인덱스를 멱등하게 보강합니다.

---

## 6. 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| **Backend** | Node.js 24, Express 5, `mysql2/promise`, `cors`, `dotenv`, Kakao OAuth 2.0, HMAC-SHA256 쿠키 세션 |
| **Frontend** | React 19, Vite 8, 커스텀 훅(`useHashRoute`, `useMarketplaceFeed`), 순수 CSS (모바일·PC 반응형) |
| **Infra · CI** | MySQL / TiDB Cloud Serverless (TLS 1.2+), Multi-stage Docker (`USER node`), Render, GitHub Actions, `node:test` |

---

## 7. 테스트 & 로컬 실행

### 사전 준비
- Node.js 20+ (권장: Node.js 24) 및 로컬 MySQL 서버
- 로컬 MySQL에 [001-create-makerlink-schema.sql](docs/database/001-create-makerlink-schema.sql) 실행 *(기존 DB는 [002-add-indexes-and-company-contact.sql](docs/database/002-add-indexes-and-company-contact.sql) 적용)*
- [environment-variables.md](docs/architecture/environment-variables.md) 기준으로 `apps/api/.env` 작성

### 실행 및 검증 명령어

```bash
# 1. 의존성 설치
npm ci

# 2. (선택) 시연용 샘플 데이터 멱등 시드
npm run seed:demo

# 3. API / Web 개발 서버 실행 (별도 터미널)
npm run dev:api   # http://localhost:4000
npm run dev:web   # http://localhost:5173

# 4. API 단위·통합 테스트 (19건 통과: api-routes 13건, auth-and-validation 6건)
npm test

# 5. 프론트엔드 프로덕션 빌드
npm run build
```

### 관련 문서
- [아키텍처 기능 경계](docs/architecture/feature-boundaries.md)
- [서버 환경변수 명세](docs/architecture/environment-variables.md)
- [초기 DB 스키마 (001)](docs/database/001-create-makerlink-schema.sql) · [증분 마이그레이션 (002)](docs/database/002-add-indexes-and-company-contact.sql)
- [Render + TiDB Cloud 배포 가이드](docs/deployment/render-tidb.md) · [Railway 배포 가이드](docs/deployment/railway.md)
