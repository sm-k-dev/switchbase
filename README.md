# SwitchBase

기계식 키보드 스위치를 데이터와 취향으로 정리하는 위키 + 커뮤니티.

> 모든 결정과 판단은 사람이 하고, AI는 활용할 뿐이다.

**스펙은 하나의 정답, 체감은 각자의 의견.** 스펙은 위키처럼 모두가 고치고(개정 이력·비교·되돌리기), 체감은 평가를 모아 집계합니다. 스펙 항목에는 출처를 붙이고, 체감 평균 옆에는 항상 표본 수를 함께 보여줍니다.

- **스택:** Java 25 · Spring Boot 4.1.1 · Gradle(Kotlin DSL) · Thymeleaf + htmx · Spring Data JPA + Querydsl · Flyway · PostgreSQL 17 · Spring Security · Testcontainers
- **화면:** 서버 렌더링(Thymeleaf), 부분 갱신만 htmx — SPA 없음
- **언어:** 한국어 우선, 스위치 이름·제조사는 영문 원어 유지

---

## 지금 되는 것

| 영역 | 내용 |
|---|---|
| **스위치 위키** | 스펙 등록·수정, 개정 이력(`switch_revision`), 두 리비전 비교, 최신 수정 되돌리기, 최근 변경 목록, 스펙 출처(`spec_source`: 제조사 공식·판매처·리뷰·커뮤니티) |
| **체감 평가** | 소리 크기, 소리 성향(도각·쪅·묵직·둔탁), 타건감(부드러움·명확함·걸림), 피로도, 별점, 윤활 여부 + 개조 태그(자동완성) — 선택적으로 내 빌드 기준 |
| **집계** | 스위치별 평균(소리·피로도·별점)과 표본 수(평가 인원·평가 건수)를 `switch_rating_stats`에 캐시, 평가가 바뀔 때 같은 트랜잭션에서 다시 계산, 관리자 전체 재계산 |
| **후기** | 스위치당 1건(수정으로 갱신), 추천 대상(입문자·조용한 환경·부드러운 타건·택타일 선호), 도움됨 투표 |
| **빌드** | 하우징·보강판·마운트·키캡 재질과 메모. 평가 한 건에 붙는 선택 정보(빌드 없이도 평가 가능) |
| **컬렉션** | 즐겨찾기·보유·써봤음 3개 독립 토글, 내 컬렉션 공개 여부, 회원별 공개 컬렉션 |
| **회원** | 이메일 + 비밀번호 가입, 이메일 인증(24시간 토큰), 탈퇴 시 익명화 |
| **신고·관리** | 후기·평가·빌드 신고, 관리자 숨김/기각, 관리자 스위치 CSV 임포트 |

### 화면

| 경로 | 화면 | 접근 |
|---|---|---|
| `/` | 홈 | 공개 |
| `/switches` | 스위치 목록·검색 | 공개 |
| `/switches/{id}` | 스위치 상세(스펙·출처·평가 요약·후기·컬렉션) | 공개 |
| `/switches/{id}/history`, `/switches/{id}/compare?from=&to=` | 개정 이력, 리비전 비교 | 공개 |
| `/changes` | 최근 변경(20건 단위) | 공개 |
| `/switches/{id}/edit`, `POST /switches/{id}` | 위키 수정 | 로그인 |
| `/switches/{id}/revisions/{no}/revert` | 수정 되돌리기 | 로그인(그 리비전 작성자 또는 관리자, 최신 리비전만) |
| `/switches/{id}/ratings/new`, `/ratings/{id}/edit` | 체감 평가 작성·수정 | 로그인 |
| `/switches/{id}/reviews/new`, `/reviews/{id}/edit` | 후기 작성·수정 | 로그인 |
| `/builds`, `/builds/{id}`, `/builds/new` | 빌드 목록·상세·작성 | 목록·상세 공개, 작성은 로그인 |
| `/me/collection`, `/members/{id}/collection` | 내 컬렉션, 공개 컬렉션 | 로그인 / 공개 |
| `/reports/new` | 신고 | 로그인 |
| `/signup`, `/verify`, `/login`, `/me/withdraw` | 가입·인증·로그인·탈퇴 | 공개 / 로그인 |
| `/admin/switches/new`, `/admin/switches/import`, `/admin/reports` | 관리자 콘솔 | `ADMIN` |

관리자 통계 재계산은 `POST /admin/stats/recompute`입니다.

---

## 기술 스택

| 영역 | 선택 |
|---|---|
| 언어 / 프레임워크 | Java 25, Spring Boot 4.1.1 |
| 빌드 | Gradle (Kotlin DSL) |
| 화면 | Thymeleaf + thymeleaf-extras-springsecurity6, htmx 2.0.4(CDN) |
| 데이터 접근 | Spring Data JPA + Querydsl 7.7 (동적 필터) |
| 마이그레이션 | Flyway (`V1`~`V10`), JPA는 `ddl-auto: validate` — 테이블은 Flyway만 만든다 |
| DB | PostgreSQL 17 |
| 인증 | Spring Security, 이메일 + 비밀번호 + 이메일 인증 |
| 테스트 | JUnit 5, Spring Boot Test, Testcontainers(PostgreSQL) |
| CI | GitHub Actions — `./gradlew build` (Java 25) |

---

## 실행

**요구사항:** JDK 25, Docker Desktop(로컬 PostgreSQL용)

```bash
# 저장소 루트에서
./gradlew bootRun          # Windows: .\gradlew.bat bootRun
# → http://localhost:8090
```

`spring-boot-docker-compose`가 `compose.yaml`의 PostgreSQL 17 컨테이너를 자동으로 띄웁니다(앱을 꺼도 DB는 유지). DB만 따로 띄우려면:

```bash
docker compose up -d postgres
```

| 환경 변수 | 기본값 | 설명 |
|---|---|---|
| `BASE_URL` | `http://localhost:8090` | 인증 메일 링크를 만들 때 쓰는 주소 |
| `ADMIN_EMAIL` | `admin@switchbase.local` | 첫 관리자 이메일 |
| `ADMIN_NICKNAME` | `admin` | 첫 관리자 닉네임(2~20자) |
| `ADMIN_PASSWORD` | (없음) | 설정해야 관리자 계정을 만든다(8자 이상 72바이트 이하) |

### 첫 관리자

기동할 때 `ADMIN_PASSWORD`가 있으면 관리자 계정을 만듭니다. 이미 같은 이메일이 있으면 아무것도 바꾸지 않고, 비밀번호·닉네임·이메일 형식이 규칙에 맞지 않거나 닉네임이 이미 사용 중이면 경고 로그만 남기고 건너뜁니다.

### 스위치 데이터 넣기

`data/switches.csv`에 초기 스위치 249종(헤더 포함 250줄)이 있습니다. 관리자로 로그인한 뒤 `/admin/switches/import`에서 올리면 됩니다.

- 컬럼: `manufacturer, brand, model_name, variant, switch_type, actuation_force_g, bottom_out_force_g, pre_travel_mm, total_travel_mm, release_year, aliases, source_url`
- `aliases`는 `|`로 구분합니다(예: `저월백|저소음 월백`)
- 이미 있는 스위치(제조사 + 이름 + 변형)는 건너뛰고, 한 줄이 틀려도 나머지 줄은 계속 처리하며 오류 줄을 모아 보여줍니다.

---

## DB와 마이그레이션

```
V1  keyboard_switch            V6  keyboard_build
V2  revision + spec_source     V7  rating (+ mod_tag)
V3  brand / aliases            V8  switch_rating_stats
V4  member                     V9  review / review_vote / collection_item / report
V5  revision editor            V10 report.deleted_at 제거
```

- 스키마는 `src/main/resources/db/migration/`만이 만듭니다. 엔티티가 스키마와 어긋나면 기동 시 검증에서 실패합니다.
- 리비전은 Hibernate Envers 대신 `switch_revision`을 도메인 데이터로 직접 둡니다. 비교·되돌리기·최근 변경이 모두 이 테이블을 씁니다.
- 평가 유일성: `(switch_id, member_id, build_id)`에 부분 유니크 인덱스(`deleted_at IS NULL`, `NULLS NOT DISTINCT`) — 같은 조건의 중복 평가를 막고, 삭제 후 재작성은 허용합니다.
- 후기 유일성: `(switch_id, member_id)` 부분 유니크 — 스위치당 1건, 수정으로 갱신합니다.
- 신고는 `(reporter_member_id, target_type, target_id)` 유니크 — 같은 대상을 두 번 신고할 수 없습니다.

## 테스트

```bash
./gradlew test
```

Docker가 필요합니다(Testcontainers가 실제 PostgreSQL을 띄웁니다). `SchemaMigrationTest`가 Flyway 마이그레이션과 엔티티 매핑이 일치하는지 확인하고, 나머지는 회원 가입·로그인·인증, 위키 수정·리비전·되돌리기, 평가·집계, 후기·컬렉션·신고, 관리자 접근 제어를 다룹니다(`src/test` 아래 테스트 파일 19개).

## 패키지 구조

```
src/main/java/com/switchbase
├─ keyswitch/     스위치 스펙, 위키 수정·이력·비교·되돌리기, CSV 임포트, 관리자 등록
├─ ratings/       체감 평가, 개조 태그, 스위치별 집계 캐시
├─ builds/        키보드 빌드(하우징·보강판·마운트·키캡)
├─ reviews/       후기, 도움됨 투표
├─ collections/   즐겨찾기·보유·써봤음
├─ reports/       신고와 관리자 처리
├─ member/        가입·인증·로그인·탈퇴·첫 관리자
└─ common/        보안 설정, Querydsl 설정, 예외 처리, 30일 보관 정리
```

## 접근 규칙

- **비로그인:** 스위치 목록·상세·이력·비교·최근 변경, 평가·후기·빌드 읽기, 공개 컬렉션
- **로그인:** 위키 수정·되돌리기, 평가·후기·빌드 작성과 수정, 컬렉션 토글, 신고, 탈퇴
- **관리자(`ADMIN`):** `/admin/**` 전체
- 동시 수정은 `@Version` 낙관적 락으로 막고, 충돌하면 `409`와 함께 "그 사이 다른 사람이 먼저 고쳤어요"를 보여줍니다.

## 개인정보와 보관

- 이메일 인증 토큰은 원문을 저장하지 않고 SHA-256 해시만 둡니다(24시간 유효, 미사용 토큰 최대 5개).
- 탈퇴하면 이메일·비밀번호 해시를 지우고 닉네임을 `탈퇴회원{id}`로 바꾸며, 컬렉션과 후기 도움됨 투표는 삭제하고 신고자 연결을 끊습니다. 글과 편집 기록의 행은 남겨 작성자 참조를 유지합니다.
- 탈퇴 후 30일 동안은 글과 평가가 남고, 이후 목록·집계에서 빠지며 매일 04:30에 완전 삭제됩니다(`RetentionScheduler`). 같은 기간 이메일 재가입도 막습니다.

## 설계 문서

- `docs/HANDOFF.md` — 프로젝트 원칙, 확정된 기술 선택, 데이터 모델 요약
- `docs/work/` — 기능별 설계와 화면 정의: `wiki-design`, `wiki-screens`, `rating-design`, `rating-screens`, `build-design`, `build-screens`, `stats-design`, `review-*`, `member-*`
- `docs/review.md` — 사전 리뷰 기록

## 아직 없는 것

타건음 샘플(유튜브 임베드), AI 요약·검색, 위키 검토 대기 상태, 소셜 로그인(OAuth2), 배포 파이프라인. `docs/HANDOFF.md`의 계획에는 있으나 현재 코드에는 포함되어 있지 않습니다.
