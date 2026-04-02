# 언어별 상세 커리큘럼

> 이 파일은 언어 선택 인터뷰 결과 후 상세 학습 계획 생성 시 참조한다.
> 모든 커리큘럼은 **바이브코딩 대응 역량**을 최종 목적으로 설계되어 있다.

---

## JavaScript / TypeScript 트랙 (웹 프론트엔드 + 풀스택)

### Phase 1 — 기초 (4~6주)
```
Week 1-2: JS 현대 문법
  - let/const, 화살표 함수, 템플릿 리터럴
  - 구조 분해 할당, 스프레드/레스트 연산자
  - 옵셔널 체이닝 (?.), nullish 합산 (??)
  - ❌ 절대 가르치지 않음: var, function() 선언식 남용

Week 3-4: 비동기 처리
  - Promise 개념과 체이닝
  - async/await (현대 표준)
  - fetch API (XMLHttpRequest는 레거시 — 언급만)
  - 에러 핸들링 패턴 (try/catch, .catch())

Week 5-6: TypeScript 입문
  - 왜 TypeScript인가 (AI 코드 읽기에서 타입이 왜 중요한지 설명)
  - 기본 타입, 인터페이스, 타입 별칭
  - 제네릭 기초
  - tsconfig.json 이해
```

### Phase 2 — 핵심 역량 (6~8주)
```
Week 7-9: React 19 (2026년 기준 최신)
  - JSX, 컴포넌트 설계 원칙
  - useState, useEffect, useRef
  - React Compiler 기초 (자동 메모이제이션)
  - Server Components vs Client Components 구분
  ⚠️ 버전 확인 필요: React 19 이후 변경사항 웹 검색으로 확인할 것

Week 10-12: Next.js 15 App Router
  - App Router 구조 (Pages Router는 레거시 — 비교만)
  - Server Actions
  - 데이터 페칭 패턴 (fetch, cache, revalidate)
  - 배포: Vercel, 또는 self-hosted
  ⚠️ 버전 확인 필요: Next.js 최신 릴리스 노트 확인할 것

Week 13-14: 상태 관리 & 데이터
  - Zustand (가볍고 현대적) vs Redux Toolkit (엔터프라이즈)
  - TanStack Query (서버 상태 관리 표준)
  - Zod (런타임 타입 검증 — AI 코드 안전성에 필수)
```

### Phase 3 — 시니어 사고 (8~12주)
```
- 디자인 패턴: 컴포넌트 컴포지션, 커스텀 훅 패턴
- 성능 최적화: Core Web Vitals, 코드 스플리팅
- 테스트: Vitest, React Testing Library, Playwright
- CI/CD: GitHub Actions 워크플로우
- 모노레포: Turborepo 또는 pnpm workspaces
- 보안: XSS, CSRF, 환경변수 관리 (AI 코드의 하드코딩 위험 대응)
```

---

## Python 트랙 (데이터/AI/백엔드/자동화)

### Phase 1 — 기초 (4~6주)
```
Week 1-2: Python 3.13 현대 문법
  - 타입 힌트 (필수 — AI 코드 가독성 핵심)
  - f-string, 구조 분해 할당
  - 리스트 컴프리헨션, 제너레이터
  - dataclasses, Enum

Week 3-4: 함수형 & OOP
  - 함수 일급 객체, 클로저, 데코레이터
  - 클래스 설계 원칙 (언제 클래스, 언제 함수)
  - Protocol, ABC (인터페이스 패턴)

Week 5-6: 비동기 & I/O
  - asyncio 기초
  - httpx (requests는 레거시, 언급만)
  - 파일/JSON 처리 패턴
```

### Phase 2 — 핵심 역량
```
백엔드 방향:
  - FastAPI (현대 Python API 표준)
  - Pydantic v2 (데이터 검증 — AI 코드 안전성)
  - SQLModel 또는 SQLAlchemy 2.0
  - Alembic 마이그레이션

데이터/AI 방향:
  - pandas 2.x, polars (빠른 대안)
  - numpy 기초
  - Jupyter / Marimo (2026년 주목)
  - LangChain / LlamaIndex — AI 파이프라인
  ⚠️ AI 라이브러리는 변화가 매우 빠름. 반드시 최신 버전 확인 후 답변.

자동화 방향:
  - Playwright (웹 자동화 현대 표준)
  - schedule, APScheduler
  - Typer (CLI 앱 제작)
```

### Phase 3 — 시니어 사고
```
- uv (패키지 관리 차세대 표준, pip 대체)
- ruff (linter/formatter 통합, 2026년 사실상 표준)
- pytest + hypothesis (프로퍼티 기반 테스트)
- Docker, GitHub Actions
- 아키텍처: Clean Architecture, Hexagonal
- 모니터링: OpenTelemetry 기초
```

---

## Flutter/Dart 트랙 (모바일 앱)

### Phase 1 — 기초 (4~6주)
```
Week 1-2: Dart 언어
  - 강타입, null safety (필수 이해)
  - async/await, Stream
  - 제네릭, 확장 메서드

Week 3-6: Flutter 기초
  - Widget 트리 개념 (React 컴포넌트와 비교하면 이해 빠름)
  - StatelessWidget vs StatefulWidget
  - 레이아웃: Column, Row, Stack, Flexible
  - 내비게이션: Go Router (현대 표준)
  ⚠️ Flutter 버전 확인 필요: 최신 릴리스 노트 확인할 것
```

### Phase 2 — 핵심 역량
```
- 상태 관리: Riverpod 2.x (현대 표준)
- 네트워크: Dio + Retrofit
- 로컬 저장: Hive 또는 Isar
- Firebase 연동 (인증, Firestore)
- 플랫폼 채널 (네이티브 기능 연동)
```

### Phase 3 — 시니어 사고
```
- 성능 프로파일링 (DevTools)
- 테스트: 유닛, 위젯, 통합 테스트
- 플레이버 (dev/staging/prod 환경 분리)
- CI/CD: Fastlane + GitHub Actions
- App Store / Play Store 배포 자동화
```

---

## 공통 시니어 필수 지식 (모든 트랙 공통)

```
Git & 협업:
  - Git Flow vs Trunk-based development (2026년 주류는 Trunk-based)
  - 좋은 커밋 메시지 (Conventional Commits)
  - PR 리뷰 문화, 코드 리뷰 체크리스트
  - GitHub Copilot / Cursor와 협업하는 법

아키텍처 사고:
  - SOLID 원칙 (이론이 아닌 실전 예시로)
  - 계층 분리: UI / Business Logic / Data
  - 언제 오버엔지니어링인가?
  - 기술 부채 인식과 관리

보안 기초 (AI 코드 위험 대응):
  - 시크릿 관리 (.env, Secret Manager)
  - 의존성 취약점 스캔 (npm audit, pip-audit)
  - OWASP Top 10 기초 개념

관찰 가능성:
  - 로깅 올바르게 하는 법
  - 에러 트래킹 (Sentry 등)
  - 기초 모니터링 지표
```

---

## 학습 속도 가이드

| 투자 시간 | 예상 Phase 1 완료 | 시니어 도달 예상 |
|-----------|------------------|----------------|
| 30분/일 | 12~16주 | 2~3년 |
| 1~2시간/일 | 6~8주 | 1~1.5년 |
| 3시간+/일 | 4~6주 | 6개월~1년 |

> ⚠️ 위 기간은 평균값이며, 이전 경험과 프로젝트 투입 여부에 따라 크게 달라진다.
> 거짓 희망을 주지 말 것 — 꾸준함이 핵심임을 강조한다.
