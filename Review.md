# AIFFEL Campus Agent Code Review Templete
- 개발자 : 장재연
- 리뷰어 : 김성민

# ART(Agent Review Template)

> 리뷰어가 fork한 저장소를 직접 실행하여 확인한 근거를 첨부합니다.
> (1단계 로컬 앱 실행, 2단계 RLS 자동검사 실행, 보안 동작 재현)

[x] **1. 원하는 기능이 의도한 대로 동작하나요?**
- 요청(프롬프트)한 기능이 정상적으로 구현되었는지?
- 실제 실행 화면/결과물을 캡처하여 근거로 첨부

PRD의 기능 요구사항(F1~F10)과 완료 기준을 기준으로 **1단계(로컬 SQLite) 앱을 직접 실행**해 확인했습니다. 추가·목록·완료·삭제(CRUD), 정렬(미완료 먼저 → 마감일 빠른 순 → 마감일 없는 항목 뒤 → 완료 맨 아래), 마감일 배지(지난 항목 "지남", 오늘 "오늘"), "전체 / 오늘" 보기 전환, 완료 항목 취소선·흐림 처리가 모두 의도대로 동작했습니다.

| 확인 항목 | 결과 |
|---|---|
| CRUD · 정렬 · 마감일 배지("지남"/"오늘") · 완료 취소선 | 정상 (아래 그림 1) |
| "오늘" 필터 — 오늘 마감 항목만 노출 | 정상 (아래 그림 2) |
| 서버를 껐다 켜도 데이터 유지(DB 저장) | 정상 (아래 그림 3) |

**그림 1. 로컬 앱 — 전체 목록 (정렬·마감일 배지·완료 취소선)**
![로컬 앱 전체 목록](Review_fig/fig-01-local-all.jpg)

**그림 2. 로컬 앱 — "오늘" 보기 (오늘 마감 항목만)**
![로컬 앱 오늘 필터](Review_fig/fig-02-local-today.jpg)

**그림 3. 서버를 껐다 켜도 할 일 6건이 그대로 유지됨**
![재시작 후 데이터 유지](Review_fig/fig-06-persistence.png)

> 2단계(Supabase) 버전은 실제 Supabase 프로젝트·키가 있어야 UI까지 띄울 수 있어, 리뷰어는 **RLS 정책 자동검사(`npm run test:rls`)로 교차 확인**했고 라이브 화면은 개발자가 저장소에 올린 `screenshots/supabase-*` 캡처로 대조했습니다. (RLS 결과는 아래 2번 그림 6)

<br>

[x] **2. 보안 검토를 수행했나요?**
- API 키, 비밀번호 등 민감 정보가 코드에 하드코딩되지 않았는지
- 사용자 입력값 검증 등 기본 보안 사항 확인
- 외부 데이터/의존성 사용 시 출처와 위험 검토했는지

| 점검 항목 | 확인 내용 | 결과 |
|---|---|---|
| 민감정보 하드코딩 | 접속 키는 `.env`에서만 읽고(`src/config.js`), `.env`·`todo.db`는 `.gitignore`로 제외. 화면 코드는 키를 모름 | 양호 |
| RLS 우회 키 차단 | `service_role`/`sb_secret_` 키를 넣으면 서버가 시작을 거부(종료코드 1) | 양호 (그림 4) |
| 입력값 검증 | 제목 trim·길이(≤200), 날짜 `YYYY-MM-DD` 실존 검증, `id` 정수 검증, `view` 화이트리스트 | 양호 |
| XSS 방지 | 화면이 `textContent`로 렌더 → 스크립트 문자열이 실행되지 않고 텍스트로 표시 | 양호 (그림 5) |
| SQL 인젝션 | SQLite는 파라미터 바인딩, Supabase는 쿼리 빌더 사용 | 양호 |
| 인증·세션 | Supabase Auth 사용(직접 구현 X), 세션은 httpOnly 쿠키, CSRF는 Origin 검사로 차단 | 양호 |
| RLS 정책 | 조회/추가/수정/삭제 4개 정책 + 권한(GRANT)으로 "내 것만" 강제, 수정은 `is_done`만 허용 | 양호 (그림 6) |
| 외부 의존성 | `express`, `@supabase/ssr`, `@supabase/supabase-js`, `dotenv`, (dev)`@electric-sql/pglite` — 널리 쓰이는 패키지, 버전 고정 | 양호 |

**그림 4. 보안 — RLS 우회 키(service_role / sb_secret_) 거부로 서버 시작 차단**
![secret 키 거부](Review_fig/fig-05-secret-key-rejected.png)

**그림 5. 보안 — XSS 입력이 실행되지 않고 텍스트 그대로 표시(textContent 이스케이프)**
![XSS 이스케이프](Review_fig/fig-03-xss-escaped.jpg)

**그림 6. 보안 — RLS 정책 자동검사 16/16 통과 (인터넷·Supabase 없이 PGlite로 검증)**
![RLS 자동검사 16/16](Review_fig/fig-04-rls-test.jpg)

<br>

[ ] **3. 에러가 난 부분을 디버깅하여 "문제를 해결한 기록"을 남겼나요?**
- 에이전트가 만든 코드의 오류를 어떻게 발견하고 수정했는지
- 새로운 시도 및 추가 실험이 기록되어 있는지

**부분 충족.** 최종 코드의 품질과 검증 장치(RLS 자동검사 `test/rls.test.js`, README의 "확인 기록", 선택 근거를 담은 주석)는 잘 갖춰져 있으나, **에이전트가 만든 코드에서 어떤 오류를 만나 어떻게 고쳤는지에 대한 명시적 기록(디버깅 로그/시행착오)**은 저장소에서 확인되지 않았습니다. 커밋 이력도 4건(대부분 README·캡처)으로 과정 추적이 어렵습니다.

- 있는 것(검증·결정 근거): RLS 자동검사 16/16, README "확인 기록", 코드 주석(예: IPv6 폴백 `.on('error')`, 요청 실패 시 입력 복원, secret 키 거부 사유)
- 없는 것(개선 여지): 발견 → 원인 → 수정으로 이어지는 문제 해결 기록, 과정이 드러나는 커밋 단위

<br>

## 제출 전 체크리스트 검증 (5/5 충족)

리뷰어가 fork한 저장소를 기준으로, 제출 전 체크리스트 5개 항목을 직접 확인했습니다.

| 체크 항목 | 리뷰어 검증 | 결과 |
|---|---|---|
| `PRD.md`가 제출물에 포함 | 저장소 루트에 존재 (`git ls-files` 확인) | ✅ |
| CRUD 동작 + 앱을 껐다 켜도 데이터 유지 장면 | 로컬 앱 직접 실행·재시작 확인(그림 1·3) + `screenshots/local-1~4` | ✅ |
| 로컬·Supabase 저장 확인 + 클라우드 전환·RLS 확인 기록 | README "확인 기록" + RLS 자동검사 16/16(그림 6) + `screenshots/supabase-*` | ✅ |
| 비로그인(시크릿 창)에서 저장소를 열어도 `PRD.md`·`README.md`의 화면 캡처가 보임 | 캡처 11장 모두 커밋됨, README에 상대경로로 삽입 → GitHub에서 렌더 (공개 저장소 전제) | ✅ |
| 파일 목록에 `.env`와 `todo.db`가 없음 | `git ls-files` 결과 `.env.example`만 추적, `.env`·`*.db` 없음 | ✅ |

<br>

# 참고 링크 및 코드 개선

## 1.리뷰 시 참고한 링크가 있다면 링크와 간략한 설명을 첨부합니다.

| 링크 | 관련 | 설명 |
|---|---|---|
| [Node.js `node:sqlite` 문서](https://nodejs.org/api/sqlite.html) | 개선 3 | 1단계가 쓰는 내장 SQLite API의 실험적(Experimental) 상태·지원 범위 확인 |
| [SQLite `CREATE TABLE`(CHECK 제약)](https://www.sqlite.org/lang_createtable.html) | 개선 2 | `due_date` 형식을 DB 수준에서 강제하기 위한 CHECK 제약 근거 |
| [SQLite 날짜·시간 함수](https://www.sqlite.org/lang_datefunc.html) | 개선 4 | `datetime('now','localtime')`의 의미와 시각 저장 방식 확인 |
| [PostgreSQL 날짜/시간 타입(`timestamptz`)](https://www.postgresql.org/docs/current/datatype-datetime.html) | 개선 4 | 2단계 `timestamptz`와 1단계 로컬시간 문자열의 차이 비교 |
| [MDN `Date`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | 개선 1 | 서버/브라우저 "오늘" 판정의 로컬·UTC 경계 이해 |

## 2.리뷰를 통해 개선을 제안할 부분이 있다면 내용과 간략한 설명을 첨부합니다.

전반적으로 치명적 결함은 없었고, 아래는 경계·일관성·프로세스 수준의 보완 제안입니다.

**1. [백엔드] "오늘" 기준 타임존 경계**
`GET /api/todos?view=today`는 **서버** `localToday()`로 필터하고, 화면의 "지남/오늘" 배지는 **브라우저** `localToday()`로 판정합니다. 같은 PC면 문제없지만 서버와 브라우저의 타임존·날짜가 다르면 목록과 배지가 어긋날 수 있습니다.
→ 기준을 한쪽으로 통일(예: 서버 응답에 기준일 포함, 또는 클라가 `today`를 전달)하거나 "로컬 전용 전제"를 주석/README에 명시.

**2. [DB] 1단계 `due_date` 방어적 제약 부재**
로컬 `todos` 표는 `title`엔 CHECK가 있으나 `due_date` 형식 제약이 없어, 앱(서버 `isValidDate`)을 거치지 않고 DB에 직접 접근하면 잘못된 날짜가 저장될 수 있습니다.
→ `CHECK (due_date IS NULL OR due_date GLOB '____-__-__')` 등으로 DB 불변식 보강(2단계는 `date` 타입이라 이미 안전).

**3. [DB] `node:sqlite` 실험적 API 의존**
1단계가 Node 내장 `node:sqlite`(실험 단계)를 사용해, Node 버전에 따라 동작·경고가 달라질 수 있습니다(`engines: >=22.13`).
→ 실험 단계임을 README에 명시하고 지원 버전을 고정, 장기적으로 안정 드라이버(예: `better-sqlite3`) 대안 검토.

**4. [DB] 두 버전의 시각 타입 불일치**
1단계 `created_at`은 `datetime('now','localtime')`(타임존 없는 로컬시간 문자열), 2단계는 `timestamptz`(UTC 기준)로 의미가 다릅니다.
→ 단일 PC 학습용이라 수용 가능하나, 일관성을 위해 1단계도 UTC 저장 또는 의미를 주석으로 명시 권장.

**5. [프로세스] 문제 해결 기록·기능 단위 커밋 남기기**
에이전트가 만든 코드에서 만난 오류와 해결 과정(발견→원인→수정)이 저장소에 남아 있지 않고, 커밋도 4건이라 과정 추적이 어렵습니다(ART 3번과 연결).
→ 막혔던 지점·해결을 README나 별도 `NOTES`에 남기고 커밋을 기능 단위로 쪼개면 과정 재현성과 완성도가 높아집니다.


# 총평

장재연 님의 Todo 앱은 PRD 요구사항과 제출 전 체크리스트(5/5)를 빠짐없이 충족했습니다. 특히 **RLS를 애플리케이션 코드가 아닌 DB 계층에서 강제**하고, `service_role` 키 차단·`textContent` 기반 XSS 방어·CSRF Origin 검사까지 갖춘 **보안 설계가 돋보입니다**. 무엇보다 RLS 정책을 PGlite로 **인터넷 없이 16케이스 자동검증**(16/16 통과)한 점이 인상적이며, "화면은 DB를 모르고 백엔드 API만 호출"하는 계층 분리도 1·2단계에서 일관되게 지켜졌습니다.

개선할 부분은 대체로 경계·일관성 수준입니다. "오늘" 기준의 서버/브라우저 타임존 통일, 1단계 DB의 방어적 제약과 시각 타입 일관성, 실험적 `node:sqlite` 의존 명시가 그것입니다. 더불어 **오류→원인→수정의 문제 해결 기록과 기능 단위 커밋**을 남기면(ART 3번) 과정 재현성과 완성도가 한층 높아지겠습니다.

종합하면, 요구사항 충족도와 보안 설계 완성도가 높은 모범적인 제출물이며, 위 보완점은 "잘 만든 결과물을 더 탄탄하게" 다듬는 수준의 제안입니다.
