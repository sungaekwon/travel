# 🧳 놀러가자

> 국내 여행 정보를 한 곳에서 탐색하고, 찜 · AI 일정 · 가이드 예약 · 결제 · 리뷰까지 이어지는 여행 플랫폼

<p>
  <img src="https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white">
  <img src="https://img.shields.io/badge/Servlet%2FJSP-Model%202%20MVC-F8981D">
  <img src="https://img.shields.io/badge/Tomcat-9-F8DC75?logo=apachetomcat&logoColor=black">
  <img src="https://img.shields.io/badge/MySQL-8.4-4479A1?logo=mysql&logoColor=white">
  <img src="https://img.shields.io/badge/AWS-Lightsail-FF9900?logo=amazonaws&logoColor=white">
  <img src="https://img.shields.io/badge/Nginx-HTTPS-009639?logo=nginx&logoColor=white">
</p>

| 항목 | 내용 |
|---|---|
| 주제 | 국내여행 소개 & 가이드 예약 |
| 개발 기간 | 2026.09.21 ~ 2026.10.25 (5주) |
| 팀 | KH정보교육원 K-Digital Training 3팀 (4명) |
| 배포 주소 | https://trave2026.kro.kr/travel/ (시연 기간 운영) |

<br>

## 📌 목차
1. [프로젝트 소개](#-프로젝트-소개)
2. [대표 화면](#-대표-화면)
3. [주요 기능](#-주요-기능)
4. [기술 스택](#-기술-스택)
5. [시스템 구조](#-시스템-구조)
6. [ERD](#-erd)
7. [팀원 및 담당](#-팀원-및-담당)
8. [문제 해결 기록](#-문제-해결-기록)
9. [팀 협업 규칙](#-팀-협업-규칙)
10. [회고](#-회고)
11. [실행 방법](#-실행-방법)

<br>

## 💡 프로젝트 소개

### 기획 배경
- 여행 정보가 여행지 · 숙박 · 맛집 서비스로 흩어져 있음
- 장소를 찾은 뒤 지도 · 예약 · 일정 서비스로 다시 이동해야 함
- 정보 탐색과 실제 행동(찜 · 예약 · 일정)의 연결이 약함

### 차별점
- 지역을 중심으로 **여행지 · 숙박 · 음식 · 문화유산**을 한 흐름으로 탐색
- **AI 일정 생성 → 가이드 예약 → 토스 결제**까지 실제 행동 지원
- **한국어 · 영어 · 일본어 번역**, 날씨 · 실시간 채팅 등 여행 보조 기능

<br>

## 🖥 대표 화면

| 메인 | 숙박 (지도 · AI 리뷰 요약) |
|---|---|
| <img src="docs/images/main.jpg" width="420"> | <img src="docs/images/accommodation.jpg" width="420"> |

| AI 여행 일정 생성 | 가이드 예약 · 결제 |
|---|---|
| <img src="docs/images/chatbot_result.jpg" width="420"> | <img src="docs/images/payment.jpg" width="420"> |

<details>
<summary><b>화면 더 보기 (클릭)</b></summary>
<br>

| 여행지 | 음식 |
|---|---|
| <img src="docs/images/travel.jpg" width="420"> | <img src="docs/images/food.jpg" width="420"> |

| 문화유산 | 가이드 목록 |
|---|---|
| <img src="docs/images/cultural.jpg" width="420"> | <img src="docs/images/guide.jpg" width="420"> |

| 숙박 주변 검색 | AI 일정 조건 입력 |
|---|---|
| <img src="docs/images/accommodation_nearby.jpg" width="420"> | <img src="docs/images/chatbot_input.jpg" width="420"> |

| 리뷰 게시판 | Q&A |
|---|---|
| <img src="docs/images/review.jpg" width="420"> | <img src="docs/images/qna.jpg" width="420"> |

| 마이페이지 찜 | 마이페이지 예약 |
|---|---|
| <img src="docs/images/mypage.jpg" width="420"> | <img src="docs/images/mypage_reservation.jpg" width="420"> |

| 번역 (영어) · 날씨 | 실시간 채팅 |
|---|---|
| <img src="docs/images/translate.jpg" width="420"> | <img src="docs/images/live_chat.jpg" width="260"> |

| 로그인 | 관리자 (예약 현황) |
|---|---|
| <img src="docs/images/login.jpg" width="300"> | <img src="docs/images/admin.jpg" width="420"> |

</details>

<br>

## ✨ 주요 기능

| 영역 | 기능 | 구현 방법 |
|---|---|---|
| 회원 | 회원가입 · 이메일 인증 · 카카오 로그인 · 아이디/비밀번호 찾기 · 탈퇴 | 세션 키 `loginId` 통일, `LoginCheckFilter` 접근 제어, BCrypt 암호화, 탈퇴는 상태 전환(WITHDRAWN) |
| 메인 | 추천 여행지 · 숙소 · 맛집 · 문화유산 · 최근 리뷰 · 날씨 | `MainController`가 도메인별 Service/DAO를 모아 전달, `main.jsp` 공통 레이아웃 |
| 여행지 | 지역 · 키워드 검색, 상세 · 지도, 찜 | TourAPI 연동 + LRU 메모리 캐시(목록·상세 1시간, 검색 10분), Kakao Maps |
| 숙박 | 지역별 숙소 · 업체 검색 · 주변 500m/1km/3km · AI 장단점 요약 · 찜 | 공공데이터 배치 수집 → DB, `ST_Distance_Sphere` 거리 계산, OpenRouter 요약을 DB에 저장해 재사용 |
| 음식 | 지도 주변 맛집 · 관광지, 지역 · 메뉴 검색, 찜 | TourAPI + Naver Local Search, DB에 없는 음식점은 찜할 때 자동 등록(`GET_LOCK`으로 중복 방지) |
| 문화유산 | 지역 필터 · 정렬 · 페이지네이션 · 상세 모달 · 찜 | TourAPI 데이터를 DB에 동기화, 상세는 fetch JSON |
| 가이드 · 결제 | 가이드 검색 · 날짜/인원 선택 · 토스 테스트 결제 | 서버에서 금액 재계산, 생성 컬럼 + UNIQUE로 이중 예약 차단, `PENDING → CONFIRMING → PAID` 상태 전이로 중복 승인 방지 |
| AI 일정 | 조건 입력 → AI 일자별 일정 · 지도 경로 · PDF · 저장(15개) · 카카오톡 공유 | OpenRouter JSON 응답 렌더링, 요청 + 일차별 계획을 한 트랜잭션으로 저장, UUID 공유 키 |
| 커뮤니티 | 리뷰(이미지 · 댓글 · 좋아요) · Q&A | 작성자 권한 검사, 이미지 BLOB 저장, UNIQUE로 중복 좋아요 방지, CSRF 토큰 |
| 마이페이지 | 찜 통합(숙소 · 여행지 · 음식 · 문화유산) · 예약 · 일정 · 내 리뷰 · 탈퇴 | 타입별 찜 결과 통합 · 중복 제거, 탭별 fetch 조회 |
| 공통 | 한국어 · 영어 · 일본어 번역 · 날씨 · 실시간 채팅 | Google 번역 + MutationObserver, 기상청 API, WebSocket |
| 관리자 | 회원 · 가이드 예약 · 새 리뷰를 년 · 월별 조회 | ADMIN 세션만 `/Admin/*` 접근, 화면용 DTO 분리 |

<br>

## 🛠 기술 스택

| 구분 | 사용 기술 |
|---|---|
| Language | Java 21, JavaScript, HTML / CSS |
| Backend | Servlet / JSP (Model 2 MVC), JSTL, Jackson, Gson, jBCrypt, JavaMail |
| Database | MySQL 8.4 (AWS Lightsail 관리형), JNDI 커넥션 풀 |
| External API | 한국관광공사 TourAPI, 공공데이터포털(숙박 · 기상청), Kakao(지도 · 장소 · 로그인 · 공유), Naver(지도 · Local Search), OpenRouter(AI), Toss Payments, Google Translation |
| Infra | AWS Lightsail(Ubuntu), Tomcat 9, Nginx(HTTPS · Let's Encrypt), 도메인 trave2026.kro.kr |
| Tool | Eclipse, MySQL Workbench, GitHub |

<br>

## 🏗 시스템 구조

### 배포 구조
<img src="docs/images/architecture.png" width="860">

- 사용자 → **Nginx(443, HTTPS)** → **Tomcat(8123)** `/travel` → **MySQL(Lightsail 관리형 DB)**
- 배포 순서: WAR export → 서버 업로드 → `webapps` 복사 → Tomcat 재시작

### MVC 요청 흐름
```
브라우저 ──▶ Filter(로그인 · 권한) ──▶ Controller(Servlet · URL 분기)
         ──▶ Service(비즈니스 로직) ──▶ DAO(SQL · JDBC) ──▶ MySQL / 외부 API
응답: 화면 요청은 JSP forward · redirect, fetch 요청은 상태코드 + JSON
```

<br>

## 🗂 ERD

<img src="docs/images/erd.png" width="860">

- **회원(register) 중심 설계**: 찜 · 예약 · 리뷰 · 일정 · Q&A가 회원 ID로 연결
- **이중 예약 방지**: 진행 중인 예약에만 날짜가 들어가는 생성 컬럼 `booking_date_key` + `UNIQUE(guide_id, booking_date_key)`
- **중복 데이터 방지**: 찜 · 좋아요는 `(회원, 대상)` UNIQUE
- **탈퇴 처리**: `status` · `withdrawn_at`으로 상태만 바꿔 결제 · 작성 기록 보존

<br>

## 👥 팀원 및 담당

| 이름 | 역할 | 담당 영역 | 주요 기여 |
|---|---|---|---|
| 권성애 | 팀장 | 숙박 · AI 챗봇/일정표 · 관리자 | 숙박 공공데이터 배치 수집 · 거리 검색 · AI 요약 캐시, AI 일정 생성 · 저장 · 카카오톡 공유, 관리자 조회, AWS 배포 · HTTPS |
| 배수환 | 부팀장 | 여행지 · 가이드 · 예약/결제 · 번역 · 실시간 채팅 | TourAPI 여행지 · 캐시, 가이드 예약 · 토스 결제(이중 예약 · 중복 승인 방지), 한 · 영 · 일 번역, WebSocket 채팅 |
| 이재준 | 팀원 | 음식 · Q&A · 마이페이지 | 지도 기반 맛집 탐색 · API와 DB 병합, Q&A 게시판, 마이페이지 통합, 발표 PPT |
| 한상희 | 팀원 | 문화유산 · 메인 · 회원 · 리뷰 | 문화유산 동기화 · 필터 · 상세 모달, 메인 페이지, 회원가입 · 로그인 · 카카오 로그인 · 탈퇴, 리뷰 게시판 |

<br>

## 🔧 문제 해결 기록

| 문제 | 증상 | 원인 | 개선 |
|---|---|---|---|
| 세션 키 통일 | 마이페이지 음식 · 여행지 찜이 0건으로 보임 | 세션 키 `id`와 `loginId`를 섞어 씀 | `loginId` 기준으로 세션 키 통일 |
| 회원 탈퇴 FK | 회원 탈퇴 시 FK 오류 발생 | 회원 행을 삭제하면 리뷰 · 예약 · 댓글 관계가 깨짐 | PK 유지 + 개인정보 익명화 + WITHDRAWN 상태 전환 |
| 결제 금액 검증 | 결제 금액 조작 위험 | 금액을 브라우저에서 넘어온 값으로 계산 | DB 가격 × 인원으로 서버에서 재계산, 중복 예약은 UNIQUE 키로 차단 |
| API 키 보호 | API 키 노출 · 화면 로딩 느림 | 공공 API를 화면 JS에서 직접 호출 | 서블릿 배치 수집 후 DB 저장, 키는 `config.properties`로 분리 |
| Git 병합 충돌 | 최종 병합 때 충돌 급증 | 오래된 브랜치 + `build/*.class` 추적 + 넓은 범위 파일 수정 | main 변경을 주기적으로 병합, `build/*.class`는 Git 제외 |
| AI 요약 반복 호출 | 숙소를 열 때마다 AI 요약이 느리고 호출 비용 증가 | 같은 숙소 리뷰 요약을 매번 OpenRouter에 요청 | 요약 결과를 DB(`accommodation_review`)에 저장해 재사용 |

<details>
<summary><b>동시성 처리 더 보기 (클릭)</b></summary>
<br>

| 문제 | 해결 |
|---|---|
| 같은 가이드 · 같은 날짜 동시 예약 | 생성 컬럼 + UNIQUE → 두 번째 요청은 1062 에러를 409로 응답 |
| 결제 성공 화면 새로고침으로 중복 승인 | `UPDATE ... WHERE status='PENDING'` 조건부 상태 전이, 바뀐 행이 1개일 때만 승인 |
| 같은 맛집을 여러 명이 동시에 처음 찜 | MySQL `GET_LOCK` + `UNIQUE(content_id)` |
| 찜 버튼 연타 | `(회원, 대상)` UNIQUE + `ON DUPLICATE KEY` / `INSERT IGNORE` |
| 일정 요청 · 일차별 계획 부분 저장 | 두 테이블 저장을 하나의 트랜잭션으로 처리 |

</details>

<br>

## 🤝 팀 협업 규칙

| 항목 | 규칙 |
|---|---|
| 상태코드 | 400 · 401 · 403 · 404 · 409 · 500 구분 |
| 요청 처리 | 화면 요청은 forward · redirect, fetch 요청은 상태코드 + JSON |
| 세션 키 | 로그인 아이디는 `loginId`로 통일 |
| 정적 파일 | CSS · JS는 `WEB-INF` 밖 `resources` 폴더 |
| 설정 분리 | API 키 · DB 정보는 `config.properties` · `context.xml`, `.gitignore`로 Git 제외 |

<br>

## 📝 회고

**잘한 점**
- TourAPI · Kakao · Naver · OpenRouter · Toss · 번역 등 외부 API 6종 실제 연동
- AI 요약 DB 저장 · 여행지 캐시로 외부 호출과 비용 절감
- 도메인별 MVC(Controller–Service–DAO–JSP) 분담 후 main.jsp 공통 레이아웃으로 통합
- 회원(register) 중심 테이블 설계, 탈퇴는 상태 전환으로 기록 보존
- 이중 예약 · 결제 중복 승인을 DB 제약(UNIQUE)과 상태 전이로 방지
- AWS Lightsail + Nginx + HTTPS로 실제 도메인 배포까지 완료

**아쉬운 점**
- 도메인별 테이블 네이밍 · 타입 규칙이 완전히 통일되지 않음
- 외부 API 타임아웃 · 호출 한도 초과 등 장애 대응이 일부 기능에 빠져 있음
- 자동 테스트 없이 수동 점검에 의존
- 공통 규칙(세션 키 · 파일 위치 · JSON 응답 형식)을 개발 초반에 정하지 않아 기존 코드 수정이 필요했음
- `.class` · `build` · `.settings` 같은 빌드 · 이클립스 설정 파일까지 Git에 올려 병합 충돌이 늘어남

**추후 개선**
- 프로젝트 시작 단계에서 DB 스키마 · 컬럼 이름 · 응답 형식 등 팀 규칙을 문서로 정하고, 코드 리뷰로 지키며, 기존 테이블은 규칙에 맞춰 마이그레이션
- 외부 API 타임아웃 · 캐시 · 재시도 · 대체 응답을 갖추고, 사용량 · 장애 모니터링과 알림 체계 강화
- JUnit · 통합 테스트를 도입하고 GitHub Actions로 빌드 · 테스트 자동화
- 프로젝트 시작 때 `.gitignore`로 빌드 · 설정 파일을 제외하고, 작은 단위로 자주 병합하며 PR 리뷰 후 main에 반영

<br>

## ▶ 실행 방법

### 1. 개발 환경
- JDK 21, Apache Tomcat 9, MySQL 8.x, Eclipse (Dynamic Web Project)
- Eclipse 프로젝트 Properties → **Targeted Runtimes**에서 Tomcat 9 선택

### 2. 데이터베이스
```sql
CREATE DATABASE travel DEFAULT CHARACTER SET utf8mb4;
```
- MySQL Workbench → Server → Data Import로 구조 덤프와 예시 데이터를 `travel` 스키마에 넣기

### 3. DB 연결 (`src/main/webapp/META-INF/context.xml`)
```xml
<Context>
  <Resource name="jdbc/travel" auth="Container" type="javax.sql.DataSource"
            driverClassName="com.mysql.cj.jdbc.Driver"
            url="jdbc:mysql://localhost:3306/travel?serverTimezone=Asia/Seoul&amp;characterEncoding=UTF-8&amp;allowPublicKeyRetrieval=true&amp;useSSL=false"
            username="DB_계정" password="DB_비밀번호"
            maxTotal="50" maxIdle="10" maxWaitMillis="-1"/>
</Context>
```

### 4. API 키 설정 (`config.properties`)
클래스패스 루트(빌드 후 `WEB-INF/classes`)에 `config.properties`를 만들고 발급받은 키를 넣습니다.
톰캣이 웹앱을 시작할 때 `AppConfigListener`가 한 번 읽어 메모리에 올리며, 파일이 없으면 배포가 실패합니다.

```properties
# AI 리뷰 요약 · 여행 일정 (OpenRouter)
openrouter.api.key=

# 공공데이터포털 · 한국관광공사 TourAPI
public.api.decoding.key=
tour.api.key=
tour.api.js.key=
CulturalHeritageController.api.key=
weather.api.key=

# 카카오 (지도 · 장소 검색 · 로그인 · 공유)
kakao.api.key=
kakao.api.key1=
kakao.api.js.key=
kakao.login-api.key=

# 네이버 (지도 · Local Search)
naver.api.client-id=
naver.api.client-secret=
naver.map.client-id=

# 회원가입 이메일 인증 (네이버 메일 SMTP)
NAVER_EMAIL=
NAVER_APP_PASSWORD=

# 번역 (Google Translation)
google.api.key=

# 결제 (Toss Payments 테스트 키)
toss.client.key=
toss.secret.key=
```

> ⚠️ `config.properties`와 `context.xml`에는 실제 키 · 비밀번호가 들어가므로 Git에 올리지 않습니다 (`.gitignore` 등록).
> 카카오 로그인 · 지도는 Kakao Developers 콘솔에 **사이트 도메인과 Redirect URI**를 등록해야 동작합니다.

### 5. 실행
- Eclipse Servers 탭에서 Tomcat 9에 프로젝트 추가 → Start
- 접속: `http://localhost:8080/travel/Main`
