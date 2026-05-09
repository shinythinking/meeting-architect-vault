# CLAUDE.md

> 이 파일은 Claude Code가 본 프로젝트에서 작업할 때 자동으로 참조하는 **프로젝트 헌법**입니다.
> 새 세션을 시작하든, 이미 진행 중인 세션이든, Claude Code는 이 파일의 모든 원칙을 준수해야 합니다.

---

## 1. 프로젝트 정체성

### 무엇을 만드는가
**Meeting Architect**는 사업 회의록을 자동으로 정리·검색·질의응답하는 웹 애플리케이션입니다. 다음 세 가지 입력을 받습니다:
1. 음성 파일 (대면 회의 녹음)
2. 카톡 텍스트 export (`.txt`)
3. 디스코드 음성 녹음

이를 **5-pass 파이프라인**으로 처리하여 다음을 산출합니다:
- 주제별로 정리된 마크다운 회의록
- 요약, 액션 아이템, 결정사항
- 이전 회의와의 후속 연결
- 임베딩 기반 검색 + AI QA

### 누가 사용하는가
- 1차 사용자: 본인 (사업 운영자)
- 2차 사용자: 팀원 (Google OAuth 화이트리스트로 접근)

### 왜 만드는가
사업 시작 후 회의가 급증했지만 정리 시간이 부족함. 단순 메모가 아닌 **검색 가능한 사업의 기억 시스템**을 구축하는 것이 목적.

---

## 2. 핵심 아키텍처 원칙

### 2.1 모듈러 모놀리스
- 백엔드는 **단일 Spring Boot 애플리케이션**이지만 내부적으로 **명확한 모듈 경계**를 갖는다.
- 모듈: `api`, `auth`, `pipeline`, `rag`, `llm`, `stt`, `obsidian`, `domain`, `common`.
- 모듈 간은 **인터페이스를 통해서만** 호출. 한 모듈이 다른 모듈의 Repository를 직접 호출하지 말 것.

### 2.2 API-First
- 모든 비즈니스 로직은 백엔드에. 프론트엔드는 thin client.
- 미래 모바일 앱이 같은 API를 사용할 수 있어야 함.
- 모든 API는 OpenAPI 3.0 스펙으로 문서화 (springdoc-openapi).

### 2.3 LLM Provider 추상화
- 모든 LLM 호출은 `LlmProvider` 인터페이스를 통해서만.
- 1차에는 `AnthropicProvider`만 구현. `GeminiProvider`, `OpenAiProvider`는 인터페이스 메서드만 정의 (placeholder).
- 임베딩은 별도 인터페이스 `EmbeddingProvider`.

### 2.4 비동기 처리
- 회의록 처리는 5-pass로 시간이 걸리므로 비동기.
- 1차에는 Spring `@Async` + DB 큐 (별도 메시지 브로커 도입 안 함).
- SSE로 진행 상태를 클라이언트에 스트리밍.

### 2.5 데이터 모델 분리
- `utterances` (발화 단위) ≠ `topics` (의미 단위) ≠ `chunks` (검색 단위).
- 셋은 각자 독립된 라이프사이클. 함께 관리하지 말 것.
- 임베딩은 별도 테이블 (`chunk_embeddings`)에. 모델 변경 시 재임베딩 가능하도록.

---

## 3. 기술 스택 (변경 금지, 변경 시 사용자 승인 필요)

| 영역 | 기술 |
|---|---|
| 백엔드 | Kotlin 1.9+, Spring Boot 3.x, Coroutine |
| 프론트엔드 | Next.js 15 (App Router), TypeScript, Tailwind, shadcn/ui |
| DB | PostgreSQL 16, pgvector 0.7+ |
| 마이그레이션 | Flyway |
| 빌드 | Gradle (Kotlin DSL), Docker Compose |
| 테스트 | JUnit 5, MockK, Testcontainers (백엔드) / Vitest, Playwright (프론트) |
| 인증 | Spring Security + Google OAuth2 + JWT |
| STT | Python 3.11, FastAPI, WhisperX, pyannote 3.x |
| LLM | Anthropic Kotlin SDK 우선, REST 직접 호출 폴백 |
| 임베딩 | OpenAI text-embedding-3-small (1536d) |
| 객체 저장 | MinIO (개발), S3 호환 (운영) |
| Obsidian Sync | JGit |

---

## 4. 디렉토리 구조

```
meeting-architect/
├── CLAUDE.md                          # 이 파일
├── docker-compose.yml
├── docker-compose.dev.yml
├── README.md
├── backend/                           # Spring Boot
│   ├── build.gradle.kts
│   ├── src/main/kotlin/io/meetingarchitect/
│   │   ├── api/
│   │   ├── auth/
│   │   ├── pipeline/
│   │   │   ├── adapter/
│   │   │   └── pass/
│   │   ├── rag/
│   │   ├── llm/
│   │   ├── stt/
│   │   ├── obsidian/
│   │   ├── domain/
│   │   └── common/
│   └── src/main/resources/
│       ├── application.yml
│       └── db/migration/
├── frontend/                          # Next.js
│   ├── app/
│   │   ├── (auth)/
│   │   ├── meetings/
│   │   ├── chat/
│   │   ├── action-items/
│   │   └── admin/
│   ├── components/
│   └── lib/
├── stt-worker/                        # Python FastAPI
│   ├── main.py
│   ├── requirements.txt
│   └── Dockerfile
└── scripts/
    ├── backup.sh
    └── obsidian-init.sh
```

---

## 5. 코딩 규약

### 5.1 Kotlin
- **함수형 우선**: 가능한 한 `val` 사용, mutable state 최소화.
- **Null 안전성**: 플랫폼 타입은 즉시 명시적 타입으로 변환. `!!` 사용 금지 (단위 테스트 제외).
- **확장 함수 활용**: 도메인 로직은 가능하면 확장 함수로.
- **DTO와 Entity 분리**: API DTO는 `api/dto/`, Entity는 `domain/`. 직접 노출 금지.
- **Coroutine**: 외부 호출(LLM, STT)은 모두 `suspend` 함수로.

### 5.2 TypeScript
- **strict mode 필수**: `tsconfig.json`의 `strict: true`.
- **any 금지**: 타입 모를 때는 `unknown` + 타입가드.
- **서버 컴포넌트 우선**: 가능하면 RSC. 클라이언트 상태가 필요할 때만 `'use client'`.
- **Tailwind 클래스 정렬**: `prettier-plugin-tailwindcss` 사용.

### 5.3 SQL / Flyway
- **마이그레이션 파일은 새로 추가만**. 기존 파일 수정 금지 (사인 님이 강하게 선호).
- 파일명 규약: `V{날짜}__{설명}.sql` 예: `V20251115_001__add_followup_links.sql`.
- 인덱스 생성은 `CONCURRENTLY` 옵션 사용 (운영 영향 최소화).
- 모든 테이블에 `created_at`, `updated_at` 필수.

### 5.4 한국어 응답
- **사용자(사인)와의 대화는 한국어 존댓말**로.
- 코드 내 변수명·함수명은 영어. 도메인 용어 중 적절한 영어 단어가 없으면 한국어 발음 영문 표기 (예: `kakaoFormat`).
- 코드 주석은 영어 (협업 가능성 + LLM 가독성). 단, 한국어 도메인 설명이 필요하면 한국어 OK.

---

## 6. 작업 시 준수 사항

### 6.1 새 기능 추가 시
1. **먼저 [03_Roadmap.md](./Meeting-Architect-Vault/03_Roadmap.md) 확인**. 어느 Phase의 어느 작업인지 명시.
2. **02_Architecture.md의 데이터 모델/모듈 구조에 맞는지 확인**.
3. 인터페이스 → 구현 순서로 작성.
4. 단위 테스트 함께 작성. 커버리지 60% 목표.

### 6.2 LLM 호출 코드 작성 시
- 프롬프트는 별도 파일에. 코드에 인라인 금지 (예외: 매우 짧은 메타 추출).
- 프롬프트 파일 위치: `backend/src/main/resources/prompts/`.
- [05_Pipeline_Prompts.md](./Meeting-Architect-Vault/05_Pipeline_Prompts.md)의 프롬프트를 그대로 옮겨 사용.
- 모든 LLM 호출은 토큰 사용량을 DB에 기록 (`llm_usage_logs` 테이블).

### 6.3 마이그레이션 작성 시
- 새 파일만 추가, 기존 수정 금지.
- 새 컬럼 추가 시 nullable로 시작. 백필 후 NOT NULL로 변경하는 별도 마이그레이션.
- 인덱스 생성은 `CREATE INDEX CONCURRENTLY`.
- 마이그레이션은 항상 reversible하도록 (`Vxxx__add` + `Vyyy__remove` 쌍 가능하게).

### 6.4 테스트 작성 시
- DB 통합 테스트는 Testcontainers Postgres + pgvector.
- LLM 호출은 모킹 (`MockK`로 `LlmProvider` 모킹).
- E2E는 Playwright로 핵심 사용자 흐름만 (업로드 → 회의록 표시, 채팅 질의응답).

---

## 7. Do / Don't

### Do
- ✅ 모듈 경계를 명확히 유지.
- ✅ 인터페이스 먼저, 구현은 나중.
- ✅ 한국어 도메인은 충실히 처리. 한국어 STT, 한국어 LLM 프롬프트, 한국어 UI.
- ✅ 마크다운 출력은 Obsidian 호환 (frontmatter, wikilink).
- ✅ 변경 사항이 데이터 모델에 영향 줄 때는 마이그레이션 추가 + 02_Architecture.md 업데이트 제안.
- ✅ LLM 호출 비용을 항상 의식. Pass별로 모델 선택 가능하도록.
- ✅ 모든 외부 호출(LLM, STT, OpenAI)은 재시도 + 타임아웃 + 로깅.

### Don't
- ❌ 모듈 경계를 무시하고 다른 모듈의 내부 클래스를 직접 import.
- ❌ Flyway 마이그레이션 파일 수정.
- ❌ `any` 타입 (TypeScript), `!!` (Kotlin), unchecked cast.
- ❌ 회의 내용을 평문 로그에 남김 (메타데이터만).
- ❌ 프론트엔드에서 비즈니스 로직 처리 (백엔드 API 우회).
- ❌ LLM 응답을 그대로 DB에 저장 (항상 검증 후).
- ❌ 화자 분리 결과를 무비판적으로 신뢰 (사용자 매핑 단계 필수).
- ❌ 사용자 승인 없이 기술 스택 변경.

---

## 8. 사용자(사인)의 컨텍스트

작업 시 다음을 염두에 두세요:

- 사인 님은 **약 15년 PM 경험을 거친 시니어 개발자**입니다. 구체성과 깊이를 선호합니다.
- 단순 코드 생성보다 **설계 의도와 트레이드오프 설명**을 가치 있게 여깁니다.
- **한국어 존댓말 + 기술 용어는 영어**가 자연스러운 톤입니다.
- 사업 운영 중이므로 **시간 효율**이 중요합니다. 불필요한 옵션/변형 나열보다 **권장안을 제시하고 근거를 설명**하세요.
- Spring Boot/Kotlin 백엔드, Jetpack Compose, Kubernetes 경험이 있어 **이해도가 높습니다**. 입문자용 설명은 불필요합니다.

---

## 9. 진행 상태 관리

### 현재 단계 추적
프로젝트 루트의 `.claude/state.md` 파일에 다음을 유지:
- 현재 Phase 번호
- 완료된 작업 체크리스트
- 다음 작업
- 미해결 결정사항

새 세션 시작 시 Claude Code는 `.claude/state.md`를 먼저 읽고 컨텍스트를 회복해야 합니다.

### 작업 단위
- 한 세션에서는 **하나의 작업(Roadmap의 # 단위)**에 집중.
- 작업 완료 시 `.claude/state.md` 업데이트 + 간단 변경 로그.

---

## 10. 막혔을 때

다음 중 하나라도 해당하면 **작업을 멈추고 사용자에게 질문**하세요:
- 02_Architecture.md의 결정과 충돌하는 구현이 필요할 때.
- 새 기술 스택/라이브러리 도입이 필요해 보일 때.
- 데이터 모델에 큰 변경이 필요할 때.
- LLM 비용이 예상보다 크게 늘어나는 패턴이 보일 때.
- 사용자의 요청이 보안/프라이버시에 영향을 줄 때.

질문은 **선택지와 트레이드오프**와 함께 제시하세요. "그냥 어떻게 할까요?"는 피하세요.
