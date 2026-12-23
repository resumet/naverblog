# 사진 갤러리 블로그 PRD

- 문서 버전: v1.0
- 작성일: 2026-12-23
- 상태: 개발 착수용
- 프로젝트명(가칭): 빛과 장면

## 1. 제품 개요

사진을 작품처럼 전시할 수 있는 갤러리형 블로그를 구축한다. 운영자는 웹 관리자 화면 또는 외부 API를 이용해 사진과 설명을 게시할 수 있어야 한다. 서버 관리가 필요 없는 서버리스 구조를 사용하고, 초기 및 소규모 운영 단계에서는 가능한 한 무료 서비스 범위 안에서 운영한다.

핵심 방향:

1. 방문자는 로그인 없이 사진을 감상한다.
2. 운영자는 웹 화면에서 사진을 직접 등록·삭제한다.
3. 외부 프로그램과 자동화 도구는 API로 사진을 게시한다.
4. GitHub에 코드를 push하면 Cloudflare로 자동 배포한다.
5. 프런트엔드와 API를 하나의 Cloudflare Workers 프로젝트로 관리한다.

## 2. 목표와 성공 기준

### 제품 목표

- 사진 중심의 반응형 갤러리 제공
- 코딩 없이 사용할 수 있는 관리자 업로드 화면 제공
- 외부 자동화가 가능한 사진 포스팅 API 제공
- 설치·운영·백업 절차 단순화
- 개인 또는 소규모 갤러리 기준 월 운영비 0원 지향
- Git 기반 버전 관리와 자동 배포

### 성공 기준

- 운영자가 1분 이내에 사진 한 건을 게시할 수 있다.
- API 사용자가 한 번의 HTTP 요청으로 사진과 메타데이터를 게시할 수 있다.
- 모바일과 PC에서 이미지 비율을 유지한 갤러리를 볼 수 있다.
- 운영 브랜치에 push한 뒤 별도 수동 작업 없이 배포된다.
- 사진 1,000장 수준에서도 별도 서버 운영 없이 정상 동작한다.

## 3. 범위

### MVP 포함

- 공개 갤러리 홈
- 사진 상세 모달 또는 상세 화면
- 더 보기 또는 무한 스크롤
- 태그 필터
- 관리자 인증 화면
- 웹 기반 사진 업로드와 미리보기
- 게시물 목록과 삭제
- 사진 포스팅 REST API
- 게시물 조회·삭제 API
- 이미지 파일 저장
- 게시물 메타데이터 저장
- GitHub 연동 자동 배포
- 기본 오류 처리와 업로드 제한
- 접근성용 대체 텍스트

### MVP 제외

- 다중 운영자 권한 관리
- 방문자 회원가입
- 댓글·좋아요·팔로우
- 결제·유료 구독
- AI 자동 보정과 이미지 생성
- 사진 원본 판매
- 복잡한 CMS 편집기
- 자체 통계 시스템
- 모바일 앱

## 4. 사용자

### 방문자

- 공개된 사진을 본다.
- 제목, 설명, 촬영일, 장소, 태그를 확인한다.
- 태그별로 사진을 필터링한다.
- 모바일과 PC에서 동일한 콘텐츠를 감상한다.

### 운영자

- 관리자 화면에서 API 토큰으로 인증한다.
- 사진과 정보를 입력하고 게시한다.
- 등록된 게시물을 확인하고 삭제한다.
- 외부 자동화 도구에 API 사용법을 제공한다.

### 외부 API 사용자

- Bearer 토큰으로 인증한다.
- multipart/form-data 요청으로 사진을 게시한다.
- 게시 결과와 공개 URL을 JSON으로 받는다.

## 5. 권장 기술 구조

| 영역 | 서비스 | 역할 | 선택 이유 |
|---|---|---|---|
| 프런트엔드 | Cloudflare Workers Static Assets | 갤러리·관리자 UI | 별도 호스팅 불필요 |
| API | Cloudflare Workers | 조회·등록·삭제 API | 서버 관리 불필요, Git 자동 배포 지원 |
| 이미지 저장 | Cloudflare R2 | 원본 이미지 저장 | 무료 10GB-month, 인터넷 전송 비용 무료 |
| 메타데이터 | Cloudflare D1 | 게시물 정보 저장 | SQLite 기반 서버리스 DB |
| 형상 관리 | GitHub | 소스 저장·변경 이력 | Cloudflare Git 연동 지원 |
| 배포 | Cloudflare Workers Builds | push 기반 자동 배포 | 별도 GitHub Actions 불필요 |

### 시스템 흐름

```mermaid
flowchart TD
    A[방문자] --> B[갤러리 UI]
    C[운영자] --> D[관리자 UI]
    E[외부 자동화] --> F[사진 포스팅 API]
    B --> G[Cloudflare Worker]
    D --> G
    F --> G
    G --> H[(D1 메타데이터)]
    G --> I[(R2 이미지)]
    J[GitHub push] --> K[Workers Builds]
    K --> G
```

### 유지보수 원칙

- 하나의 저장소와 하나의 Worker 프로젝트만 사용한다.
- 별도 서버, Docker, 상시 실행 프로세스를 두지 않는다.
- 프런트엔드 빌드 의존성을 최소화한다.
- 이미지 원본은 R2 한 곳에만 저장한다.
- 공개 저장소에 API 토큰을 넣지 않는다.
- 런타임 비밀값은 Cloudflare Secrets로 관리한다.

## 6. 공개 갤러리 UI

### 홈

- 상단에 블로그명과 한 줄 설명을 표시한다.
- 사진은 원본 비율을 유지하는 Masonry 또는 반응형 그리드로 노출한다.
- 각 카드에는 사진, 제목, 촬영 장소 또는 촬영일을 표시한다.
- 사진 클릭 시 상세 보기를 연다.
- 최초 24개를 표시하고 이후 더 보기를 제공한다.
- 모바일 1~2열, 태블릿 2~3열, PC 3~5열을 기준으로 한다.
- 주요 이미지를 제외하고 lazy loading을 적용한다.

### 상세 보기

- 큰 이미지
- 제목과 본문
- 촬영일과 촬영 장소
- 태그
- 닫기 및 이전·다음 탐색
- 키보드 ESC로 닫기
- 이미지 대체 텍스트

### 빈 화면과 오류

- 게시물이 없으면 안내 문구를 표시한다.
- 조회 실패 시 재시도 버튼을 제공한다.
- 이미지가 깨지면 대체 영역과 제목을 표시한다.

## 7. 관리자 UI

### 접근 경로

- 기본 경로: `/admin/`
- 공개 메뉴에서는 관리자 링크를 노출하지 않는다.

### 인증

- MVP는 Cloudflare Secret에 저장된 단일 `API_TOKEN`을 사용한다.
- 관리자는 관리자 화면에서 토큰을 입력한다.
- 토큰은 요청의 Authorization 헤더에만 사용한다.
- 기본값으로 localStorage에 저장하지 않는다.
- 선택 시 현재 탭의 sessionStorage에만 저장할 수 있다.
- 인증 실패 시 토큰 값이나 내부 로그를 노출하지 않는다.

### 업로드 폼

필수 항목:

- 사진 파일
- 제목

선택 항목:

- 설명
- URL 슬러그
- 대체 텍스트
- 촬영 장소
- 촬영일
- 쉼표 구분 태그

필수 동작:

- 파일 선택과 드래그 앤드 드롭
- 업로드 전 미리보기
- 파일 유형과 크기 검증
- 등록 버튼 중복 클릭 방지
- 업로드 진행 상태
- 성공 시 게시물 URL과 갤러리 보기 버튼
- 실패 시 이해 가능한 한국어 메시지
- 성공 후 폼 초기화

### 게시물 관리

- 최근 게시물 목록
- 썸네일, 제목, 등록일, 공개 URL
- 삭제 버튼
- 삭제 전 확인 모달
- 삭제 성공 후 즉시 갱신

### 이미지 제한

- JPG, PNG, WebP, AVIF
- 최대 15MB
- SVG와 실행 가능한 파일 형식 차단
- EXIF 제거는 MVP 필수는 아니지만 개인정보 보호 안내 표시

## 8. API

### 공통

- 기본 경로: `/api`
- 응답 형식: JSON
- 쓰기 API: `Authorization: Bearer {API_TOKEN}`
- 공개 조회 API: 인증 없음
- 오류 응답: `error`, `code` 포함
- 운영 환경에서 CORS 허용 도메인을 실제 블로그 도메인으로 제한 가능해야 함

### 엔드포인트

| 메서드 | 경로 | 인증 | 설명 |
|---|---|---:|---|
| GET | `/api/site` | 없음 | 블로그명과 설명 |
| GET | `/api/posts` | 없음 | 공개 게시물 목록 |
| GET | `/api/posts/:slug` | 없음 | 공개 게시물 한 건 |
| POST | `/api/posts` | 필요 | 사진 게시 |
| DELETE | `/api/posts/:slug` | 필요 | 게시물과 이미지 삭제 |

### 목록 조회

```http
GET /api/posts?limit=24&before=2026-12-23T09:00:00Z&tag=서울
```

```json
{
  "posts": [{
    "slug": "seoul-after-rain",
    "title": "비 온 뒤의 서울",
    "description": "늦은 밤, 젖은 골목의 반사광.",
    "image_url": "/media/2026-12-23/example.webp",
    "alt_text": "비에 젖은 서울 골목",
    "location": "서울 을지로",
    "shot_at": "2026-12-23T00:00:00.000Z",
    "tags": ["서울", "야경", "거리"],
    "width": 1600,
    "height": 2000,
    "created_at": "2026-12-23T09:00:00.000Z"
  }],
  "next_before": null
}
```

### 사진 게시

요청 형식: `multipart/form-data`

| 필드 | 필수 | 제한 |
|---|---:|---|
| `image` | 예 | JPG, PNG, WebP, AVIF / 15MB 이하 |
| `title` | 예 | 120자 이하 |
| `description` | 아니오 | 5,000자 이하 |
| `slug` | 아니오 | 80자 이하, 미입력 시 자동 생성 |
| `alt_text` | 아니오 | 300자 이하, 미입력 시 제목 |
| `location` | 아니오 | 160자 이하 |
| `shot_at` | 아니오 | ISO 8601 |
| `tags` | 아니오 | 쉼표 구분, 최대 20개 |
| `width`, `height` | 아니오 | 양의 정수 |

```bash
curl -X POST "https://gallery.example.com/api/posts" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -F "image=@./seoul-night.jpg" \
  -F "title=비 온 뒤의 서울" \
  -F "description=늦은 밤, 젖은 골목의 반사광." \
  -F "location=서울 을지로" \
  -F "shot_at=2026-12-23" \
  -F "tags=서울,야경,거리"
```

성공 응답:

```json
{
  "post": {
    "slug": "비-온-뒤의-서울",
    "url": "/posts/비-온-뒤의-서울",
    "image_url": "/media/2026-12-23/example.jpg"
  }
}
```

### 오류 코드

| HTTP | 코드 | 상황 |
|---:|---|---|
| 400 | `INVALID_INPUT` | 필수값 누락 또는 형식 오류 |
| 401 | `UNAUTHORIZED` | 토큰 누락 또는 불일치 |
| 404 | `NOT_FOUND` | 게시물 없음 |
| 409 | `SLUG_CONFLICT` | 슬러그 중복 |
| 413 | `FILE_TOO_LARGE` | 15MB 초과 |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | 허용되지 않은 파일 |
| 429 | `RATE_LIMITED` | 요청 제한 초과 |
| 500 | `INTERNAL_ERROR` | 내부 오류 |

## 9. 데이터 모델

### posts 테이블

| 필드 | 형식 | 필수 | 설명 |
|---|---|---:|---|
| `id` | INTEGER | 예 | 내부 PK |
| `slug` | TEXT UNIQUE | 예 | 공개 식별자 |
| `title` | TEXT | 예 | 제목 |
| `description` | TEXT | 아니오 | 설명 |
| `image_key` | TEXT | 예 | R2 객체 키 |
| `image_url` | TEXT | 예 | 공개 이미지 경로 |
| `alt_text` | TEXT | 아니오 | 대체 텍스트 |
| `location` | TEXT | 아니오 | 촬영 장소 |
| `shot_at` | TEXT | 아니오 | 촬영일시 |
| `tags` | TEXT JSON | 아니오 | 태그 배열 |
| `width` | INTEGER | 아니오 | 원본 너비 |
| `height` | INTEGER | 아니오 | 원본 높이 |
| `published` | INTEGER | 예 | 공개 여부 |
| `created_at` | TEXT | 예 | 생성일시 |
| `updated_at` | TEXT | 예 | 수정일시 |

### R2 객체 키

```text
YYYY-MM-DD/{UUID}.{확장자}
```

원본 파일명은 객체 키에 직접 사용하지 않는다. 필요하면 제한된 길이로 custom metadata에 저장한다.

## 10. 보안

- API 토큰은 Cloudflare Secret으로만 저장한다.
- 저장소, 브라우저 코드, 로그에 실제 토큰을 포함하지 않는다.
- 관리자 토큰은 기본적으로 브라우저 영구 저장소에 저장하지 않는다.
- 업로드 파일의 MIME type과 확장자를 모두 검증한다.
- 최대 크기를 Worker와 UI 양쪽에서 검증한다.
- API 오류 응답에 내부 스택과 저장소 키를 노출하지 않는다.
- 이미지 응답에 `X-Content-Type-Options: nosniff`를 적용한다.
- 삭제 API는 인증과 확인 절차를 거친다.
- 운영 도메인이 정해지면 CORS를 해당 도메인으로 제한한다.
- API 토큰 교체 절차를 README에 문서화한다.

## 11. 성능과 접근성

- 첫 화면 주요 이미지 외에는 lazy loading
- width와 height 저장으로 레이아웃 이동 최소화
- 이미지 장기 Cache-Control
- 키보드로 상세 화면 열기·닫기
- 모든 사진에 대체 텍스트
- WCAG AA 수준 색상 대비 지향
- `prefers-reduced-motion` 지원
- 목록 API 최대 60개
- 페이지네이션 쿼리에 필요한 D1 인덱스 생성

## 12. GitHub → Cloudflare 자동 배포

### 권장 방식

Cloudflare Workers Builds의 GitHub 직접 연동을 사용한다. 별도 GitHub Actions는 MVP에 포함하지 않는다.

### 최초 설정

1. GitHub에 프로젝트 저장소를 만든다.
2. Cloudflare에서 D1 데이터베이스와 R2 버킷을 만든다.
3. D1 database ID와 R2 binding을 Wrangler 설정에 기록한다.
4. D1 스키마를 최초 한 번 적용한다.
5. `API_TOKEN`을 Cloudflare Secret으로 등록한다.
6. Cloudflare Workers & Pages에서 Create application을 선택한다.
7. GitHub 저장소를 연결한다.
8. 운영 브랜치를 `main`으로 설정한다.
9. 배포 명령을 `npx wrangler deploy`로 설정한다.
10. 첫 배포 후 `/api/site` 응답과 갤러리를 확인한다.

### 배포 규칙

- `main` push: 운영 배포
- 다른 브랜치 또는 PR: 미리보기 배포
- Worker 프로젝트명과 Wrangler `name` 값은 동일해야 한다.
- 비밀값은 GitHub가 아니라 Cloudflare에 저장한다.
- D1 스키마 변경은 자동 배포와 분리해 명시적으로 실행한다.

### 빌드 설정

| 항목 | 값 |
|---|---|
| Root directory | `/` |
| Build command | 없음 또는 `npm ci` |
| Deploy command | `npx wrangler deploy` |
| Production branch | `main` |
| Preview builds | 사용 |

## 13. 무료 운영 기준

2026-12-23 기준 공식 무료 한도 참고:

| 서비스 | 무료 한도 | 개인 갤러리 예상 |
|---|---:|---|
| Workers | 100,000 요청/일 | 일반 개인 블로그에 충분 |
| Static Assets | 무료·무제한 정적 요청 | UI 제공에 적합 |
| R2 Standard | 10GB-month/월 | 평균 3MB 사진 약 3,300장 |
| R2 Class A | 100만 요청/월 | 업로드 규모에 충분 |
| R2 Class B | 1,000만 요청/월 | 이미지 조회 규모에 충분 |
| D1 | 500만 행 읽기/일 | 소규모 목록 조회에 충분 |
| D1 | 10만 행 쓰기/일 | 사진 등록 규모에 충분 |
| D1 저장공간 | 총 5GB | 메타데이터 저장에 충분 |

주의:

- R2 시작 시 결제수단 등록 절차가 필요할 수 있다.
- 사용량 알림과 지출 한도를 설정한다.
- 이미지 용량이 커지면 원본과 웹용 이미지를 분리한다.
- 가격과 한도는 변경될 수 있으므로 배포 시점에 공식 문서를 다시 확인한다.

공식 문서:

- Workers Builds: https://developers.cloudflare.com/workers/ci-cd/builds/
- Workers 요금: https://developers.cloudflare.com/workers/platform/pricing/
- R2 요금: https://developers.cloudflare.com/r2/pricing/
- D1 요금: https://developers.cloudflare.com/d1/platform/pricing/

## 14. 운영과 백업

- D1 Time Travel 또는 정기 export로 메타데이터를 백업한다.
- R2 원본은 월 1회 객체 목록과 용량을 확인한다.
- 삭제는 D1 레코드 삭제 후 R2 객체 삭제 순서로 처리한다.
- DB 등록 실패 시 업로드된 R2 객체를 삭제해 고아 파일을 막는다.
- 6~12개월마다 API 토큰을 교체한다.
- 배포 실패 시 이전 Worker 버전으로 롤백할 수 있어야 한다.

## 15. 개발 단계

### 1단계: 기반

- Worker 프로젝트
- Static Assets
- D1·R2 binding
- D1 스키마
- Secret

### 2단계: API

- 공개 목록·상세
- 토큰 인증
- 업로드·삭제
- 파일 검증
- 오류 표준화

### 3단계: 공개 갤러리

- 반응형 목록
- 상세 모달
- 더 보기
- 태그 필터
- 빈 화면·오류 처리

### 4단계: 관리자 UI

- 토큰 입력
- 드래그 앤드 드롭
- 미리보기와 검증
- 게시물 목록과 삭제
- 성공·오류 안내

### 5단계: 배포와 검증

- GitHub 연결
- Workers Builds
- 운영·미리보기 배포
- 모바일·PC 테스트
- API 예제 검증
- 백업·토큰 교체 문서

## 16. 인수 조건

### 공개 갤러리

- [ ] 모바일과 PC에서 사진 비율이 깨지지 않는다.
- [ ] 사진 클릭 시 상세 정보가 표시된다.
- [ ] 24개 초과 게시물은 더 보기로 불러온다.
- [ ] 태그 필터가 동작한다.
- [ ] 키보드로 상세 화면을 닫을 수 있다.

### 관리자 UI

- [ ] 올바른 토큰으로 관리자 기능을 사용할 수 있다.
- [ ] 잘못된 토큰은 401로 처리된다.
- [ ] JPG, PNG, WebP, AVIF를 업로드할 수 있다.
- [ ] 15MB 초과 파일은 업로드 전에 차단된다.
- [ ] 업로드 성공 후 공개 갤러리에 바로 표시된다.
- [ ] 삭제 확인 후 게시물과 이미지가 모두 삭제된다.
- [ ] 토큰이 localStorage에 자동 저장되지 않는다.

### API

- [ ] curl 예제로 사진을 게시할 수 있다.
- [ ] 응답에 slug, 게시물 URL, 이미지 URL이 포함된다.
- [ ] 잘못된 입력에 정의된 오류 코드가 반환된다.
- [ ] 중복 슬러그가 안전하게 처리된다.
- [ ] DB 저장 실패 시 R2 고아 파일이 남지 않는다.

### 배포

- [ ] `main` push 시 자동 운영 배포가 실행된다.
- [ ] PR 또는 별도 브랜치에 미리보기 배포가 생성된다.
- [ ] API 토큰이 GitHub 저장소에 존재하지 않는다.
- [ ] 배포 후 `/api/site`와 갤러리가 정상 응답한다.

## 17. 향후 확장

- 사진 순서 수동 변경
- 비공개 초안과 예약 발행
- 운영자 계정 다중화
- Cloudflare Access 기반 관리자 인증
- 이미지 자동 리사이징과 썸네일
- EXIF 자동 추출·제거
- RSS, Open Graph, 사이트맵
- 사진 검색
- 컬렉션·전시회 분류
- 다운로드 허용 여부
- 간단한 방문 통계

## 18. 개발 판단 기준

기능 추가 요청은 다음 순서로 판단한다.

1. 사진 감상 또는 게시 경험에 직접 필요한가?
2. 별도 유료 서비스나 상시 서버 없이 구현 가능한가?
3. 데이터 이관과 백업을 어렵게 만들지 않는가?
4. 한 명의 운영자가 이해하고 유지할 수 있는가?

위 기준을 충족하지 못하는 기능은 MVP 이후로 보류한다.
