# 02. 시스템 아키텍처

> 본 문서는 권장안(전략 B)의 구체적 구현 설계입니다. 시스템 구조, 데이터 모델, 회의록 처리 파이프라인, 기술 스택을 통합 기술합니다.

---

## 2.1 시스템 컴포넌트 다이어그램

```mermaid
flowchart TB
    subgraph Client["🌐 Client (Next.js 15)"]
        UI[Web UI]
        Upload[Upload Form]
        Chat[RAG Chat View]
    end

    subgraph Backend["⚙️ Backend (Spring Boot / Kotlin)"]
        API[REST API Layer]
        Auth[Auth Module<br/>Google OAuth2]
        Pipeline[Pipeline Module<br/>5-Pass Orchestrator]
        RAG[RAG Module<br/>Search & QA]
        Sync[Obsidian Sync Module<br/>Markdown + Git]
        InputAdapter[Input Adapter<br/>audio / kakao / discord]
    end

    subgraph Workers["🐍 STT Worker (Python FastAPI)"]
        STT[WhisperX + pyannote<br/>전사 + 화자 분리]
    end

    subgraph External["🌍 External"]
        Claude[Claude API]
        Embedding[Embedding API<br/>OpenAI text-embedding-3-small]
        ObsidianRepo[(Obsidian Vault<br/>Git Repo)]
    end

    subgraph Storage["💾 Storage"]
        Postgres[(PostgreSQL 16<br/>+ pgvector)]
        ObjStore[(Object Storage<br/>MinIO / S3)]
    end

    UI --> API
    Upload --> API
    Chat --> API

    API --> Auth
    API --> Pipeline
    API --> RAG
    API --> Sync

    Pipeline --> InputAdapter
    InputAdapter -->|audio| STT
    Pipeline --> Claude
    Pipeline --> Embedding
    Pipeline --> Postgres
    Pipeline --> ObjStore

    RAG --> Embedding
    RAG --> Postgres
    RAG --> Claude

    Sync --> Postgres
    Sync --> ObsidianRepo

    Auth --> Postgres
```

### 컴포넌트 책임

| 컴포넌트 | 책임 | 주요 인터페이스 |
|---|---|---|
| **Frontend (Next.js)** | 업로드 UI, 회의록 뷰어, RAG 채팅 UI, 인증 콜백 | REST API 호출 |
| **API Layer** | HTTP 라우팅, 요청 검증, 응답 포맷 | `/api/v1/...` |
| **Auth Module** | Google OAuth2, 화이트리스트 검증, JWT 발급 | `AuthService` |
| **Pipeline Module** | 5-pass 회의록 생성 오케스트레이션 | `MeetingProcessor` |
| **Input Adapter** | 입력 모달리티별 전처리 (음성 → STT, 카톡 → 파싱) | `InputAdapter` 인터페이스 |
| **RAG Module** | 임베딩, 벡터 검색, QA 답변 생성 | `RagService` |
| **Obsidian Sync** | 회의록 → Markdown → Git push | `ObsidianSyncService` |
| **STT Worker** | WhisperX 전사 + pyannote 화자 분리 | gRPC or HTTP |
| **LLM Provider** | Claude/Gemini/OpenAI 추상화 | `LlmProvider` 인터페이스 |

---

## 2.2 모듈러 모놀리스 패키지 구조

```
backend/
├── src/main/kotlin/io/meetingarchitect/
│   ├── api/                      # Controllers, DTOs
│   ├── auth/                     # OAuth2, JWT, Whitelist
│   ├── pipeline/                 # 5-pass orchestration
│   │   ├── adapter/              # InputAdapter 구현체
│   │   ├── pass/                 # Pass1~5 Service
│   │   └── MeetingProcessor.kt
│   ├── rag/                      # 임베딩, 검색, QA
│   ├── llm/                      # LlmProvider 인터페이스 + 구현
│   │   ├── LlmProvider.kt
│   │   └── AnthropicProvider.kt  # GeminiProvider, OpenAiProvider는 placeholder
│   ├── stt/                      # STT Worker 클라이언트
│   ├── obsidian/                 # Markdown export + Git push
│   ├── domain/                   # Entity, Repository
│   └── common/                   # 공통 유틸
└── src/main/resources/
    ├── application.yml
    └── db/migration/             # Flyway
```

**원칙**:
- 모듈 간은 **인터페이스를 통해서만** 호출. 직접 Repository 호출 금지.
- 각 모듈은 독립 테스트 가능해야 함 (필요시 별도 ApplicationContext).

---

## 2.3 데이터 모델

### ERD

```mermaid
erDiagram
    users ||--o{ meetings : creates
    users ||--o{ allowed_users : "added by admin"
    meetings ||--o{ meeting_sources : has
    meetings ||--o{ utterances : contains
    meetings ||--o{ topics : contains
    meetings ||--o{ action_items : produces
    meetings ||--o{ decisions : produces
    meetings ||--o{ chunks : "indexed as"
    meetings ||--o{ followup_links : "links to/from"
    topics ||--o{ utterances : groups
    topics ||--o{ chunks : produces
    chunks ||--|| chunk_embeddings : has
    action_items ||--o{ followup_links : "carried by"
    speakers }o--|| meetings : "appear in"

    users {
        uuid id PK
        string email UK
        string name
        string avatar_url
        timestamp created_at
    }

    allowed_users {
        uuid id PK
        string email UK
        string note
        uuid added_by FK
        timestamp created_at
    }

    meetings {
        uuid id PK
        uuid user_id FK
        string title
        text raw_input_summary
        string input_type "audio|kakao|discord"
        timestamp meeting_date
        string status "uploaded|processing|completed|failed"
        text summary
        jsonb metadata
        timestamp created_at
    }

    meeting_sources {
        uuid id PK
        uuid meeting_id FK
        string storage_key
        string original_filename
        string mime_type
        bigint size_bytes
    }

    speakers {
        uuid id PK
        uuid meeting_id FK
        string label "예: 화자1, 사인, 김PM"
        boolean is_resolved "사용자가 이름 매핑했는지"
    }

    utterances {
        uuid id PK
        uuid meeting_id FK
        uuid speaker_id FK
        uuid topic_id FK "Pass 2 후 채워짐"
        int sequence
        text content
        timestamp start_time
        timestamp end_time
    }

    topics {
        uuid id PK
        uuid meeting_id FK
        int sequence
        string title
        text body_markdown
        text summary
    }

    action_items {
        uuid id PK
        uuid meeting_id FK
        text content
        string assignee
        date due_date
        string status "open|in_progress|done|cancelled"
        timestamp created_at
    }

    decisions {
        uuid id PK
        uuid meeting_id FK
        text content
        text rationale
        timestamp decided_at
    }

    chunks {
        uuid id PK
        uuid meeting_id FK
        uuid topic_id FK
        text content
        jsonb metadata
        int sequence
    }

    chunk_embeddings {
        uuid chunk_id PK,FK
        vector(1536) embedding
        string model_name
        timestamp created_at
    }

    followup_links {
        uuid id PK
        uuid from_meeting_id FK
        uuid to_meeting_id FK
        uuid action_item_id FK
        string link_type "carries_action|references|continues"
        text rationale
    }
```

### 핵심 테이블 DDL (요약)

```sql
-- pgvector 확장
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE meetings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    title TEXT NOT NULL,
    input_type TEXT NOT NULL CHECK (input_type IN ('audio', 'kakao', 'discord', 'mixed')),
    meeting_date TIMESTAMPTZ NOT NULL,
    status TEXT NOT NULL DEFAULT 'uploaded',
    summary TEXT,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE chunk_embeddings (
    chunk_id UUID PRIMARY KEY REFERENCES chunks(id) ON DELETE CASCADE,
    embedding vector(1536) NOT NULL,
    model_name TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 검색 인덱스 (HNSW)
CREATE INDEX chunk_embeddings_vec_idx ON chunk_embeddings
USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 64);

-- 메타데이터 필터링용
CREATE INDEX chunks_meeting_idx ON chunks (meeting_id);
CREATE INDEX chunks_metadata_idx ON chunks USING GIN (metadata);
```

**설계 원칙**:
- `utterances`는 발화 단위, `topics`는 회의 내 의미 단위, `chunks`는 검색용 청크. 셋이 분리되는 이유는 각각 다른 라이프사이클을 가지기 때문.
- 청크는 `topic_id` 기반으로 생성. 즉 청크 경계가 의미 경계와 일치 → 검색 품질이 가장 결정적인 부분.
- `followup_links`는 회의 간 그래프 엣지. 옵시디언 그래프뷰와 자연스럽게 매핑.

---

## 2.4 회의록 처리 파이프라인 (5-Pass)

### 흐름도

```mermaid
flowchart TD
    Start([업로드 완료]) --> Detect{입력 타입}

    Detect -->|audio| STT[STT Worker<br/>WhisperX + pyannote]
    Detect -->|kakao .txt| KakaoParse[카톡 파서<br/>발화자/시간 추출]
    Detect -->|discord 음성| STT

    STT --> Utterances[Utterance 리스트<br/>화자, 시작/끝, 내용]
    KakaoParse --> Utterances

    Utterances --> Pass1[Pass 1: 전사 정리<br/>필러어/오타 정리]
    Pass1 --> Pass2[Pass 2: 주제 클러스터링<br/>Step-Back, 큰 주제 추출]
    Pass2 --> Pass3[Pass 3: 주제별 세부 정리<br/>소제목 + 본문]
    Pass3 --> Pass4[Pass 4: 요약 + 액션 + 결정<br/>병렬 추출]
    Pass4 --> RagSearch[이전 회의 RAG 검색<br/>관련 액션·논의]
    RagSearch --> Pass5[Pass 5: 후속 연결<br/>followup_links 생성]
    Pass5 --> Embed[청크 임베딩<br/>OpenAI 또는 BGE-M3]
    Embed --> Save[(DB 저장)]
    Save --> Sync[Obsidian Vault에<br/>Markdown export + Git push]
    Sync --> Done([완료])
```

### Pass별 책임

| Pass | 입력 | 출력 | LLM 호출 |
|---|---|---|---|
| 1. 전사 정리 | Utterance 리스트 (raw) | 정리된 Utterance 리스트 | Claude Sonnet, 1회 |
| 2. 주제 클러스터링 | 정리된 Utterances | `topics[]` 골격 (title만) + utterance→topic 매핑 | Claude Sonnet, 1회 (Step-Back 적용) |
| 3. 주제별 정리 | 각 topic의 utterances | 각 topic의 `body_markdown` | Claude Sonnet, topic 수만큼 (병렬) |
| 4. 요약/액션/결정 | 정리된 전체 | `summary`, `action_items[]`, `decisions[]` | Claude Sonnet, 1회 (구조화 출력) |
| 5. 후속 연결 | RAG로 찾은 이전 회의 + 현재 회의 | `followup_links[]` | Claude Sonnet, 1회 |

각 Pass의 구체 프롬프트는 [05_Pipeline_Prompts.md](./05_Pipeline_Prompts.md) 참조.

### 비용 추정 (회의 1시간, 약 8000~10000 토큰 입력 기준)

| 항목 | 모델 | 입력 토큰 | 출력 토큰 | 추정 단가 (USD) |
|---|---|---|---|---|
| Pass 1 | Sonnet | 10,000 | 8,000 | ~$0.15 |
| Pass 2 | Sonnet | 10,000 | 1,500 | ~$0.05 |
| Pass 3 | Sonnet | 5,000 × 5 topics | 2,000 × 5 | ~$0.30 |
| Pass 4 | Sonnet | 12,000 | 3,000 | ~$0.08 |
| Pass 5 | Sonnet | 6,000 | 1,500 | ~$0.04 |
| 임베딩 | text-embedding-3-small | 12,000 | - | ~$0.0003 |
| **합계** | | | | **~$0.62** |

> 회의 1건당 약 800~900원. 월 30회 기준 2.5만원 내외. 비용에 민감하면 Pass 1·2는 Haiku로 다운그레이드 가능.

---

## 2.5 RAG 모듈 설계

### 청킹 전략

- **단위**: `topics`의 `body_markdown`이 청크 본체. 큰 주제는 단락 단위로 분할 (~600 토큰).
- **메타데이터**: `meeting_id`, `meeting_date`, `topic_title`, `speakers`, `tags`. 검색 시 필터링.
- **헤더 prefix 포함**: 청크 본문 앞에 회의 제목 + 주제 제목을 prefix로 붙여 임베딩. 이는 의미 검색 품질을 크게 향상시킴 (소위 "contextual chunking").

### 검색 + QA

```
사용자 질문
  ↓
[Step 1] 질문에서 메타데이터 필터 추출 (LLM, 작은 호출)
  예: "지난달 마케팅" → {date: "2025-10", tags: ["마케팅"]}
  ↓
[Step 2] 임베딩 검색 (top-k=10) + 메타데이터 필터
  ↓
[Step 3] (선택) 리랭커 또는 LLM-as-judge로 top-3
  ↓
[Step 4] 답변 생성 (Claude Sonnet)
  - 컨텍스트: top-3 청크 + 출처 회의 메타데이터
  - 프롬프트: "근거 회의록을 인용하며 답변. 모르면 모른다고 답할 것."
  ↓
사용자에게 답변 + 출처 회의 링크 제공
```

리랭커는 1차 출시에 미포함 (Step 3은 단순 top-3 패스). 검색 품질 미흡 시 2차에서 추가.

---

## 2.6 기술 스택 결정

| 영역 | 선택 | 사유 |
|---|---|---|
| 백엔드 언어/프레임워크 | **Kotlin + Spring Boot 3.x** | `camomile` 경험 직결, JVM 생태계, Coroutine으로 비동기 깔끔. |
| 프론트엔드 | **Next.js 15 (App Router) + TypeScript** | DKU Mob Cloud VPN 페이지 경험. SSR로 회의록 SEO/공유 미리보기 가능. |
| UI 컴포넌트 | **shadcn/ui + Tailwind CSS** | 빠른 개발, 디자인 일관성. |
| DB | **PostgreSQL 16 + pgvector 0.7+** | 단일 DB로 메인 + 벡터 처리. 운영 부담 최소. |
| 인증 | **Spring Security OAuth2 (Google)** | `camomile` 패턴 재사용. |
| STT | **WhisperX large-v3 + pyannote 3.x** | 한국어 성능 우수, 화자 분리 정확. Python FastAPI로 분리. |
| LLM | **Anthropic SDK (Claude Sonnet 4.5)** | 사용자 결정. Provider 인터페이스로 추후 확장. |
| 임베딩 | **OpenAI text-embedding-3-small (1536d)** | 한국어 성능 충분, 저렴. 추후 BGE-M3 로컬 옵션. |
| 마이그레이션 | **Flyway** | 사인 님 선호. 컨벤션: 새 파일만 추가, 기존 수정 금지. |
| 객체 저장 | **MinIO (개발), S3 호환** | 로컬에서도 운영 환경과 동일 동작. |
| 빌드/배포 | **Gradle (Kotlin DSL) + Docker Compose** | 단순. 추후 K8s 이전(이미 경험 있음). |
| 옵시디언 동기화 | **JGit (Spring 안에서)** | 별도 워커 불필요. Sync 모듈에서 직접 commit/push. |

### 외부 서비스 의존성

- **Anthropic API**: Claude Sonnet 4.5
- **OpenAI API**: 임베딩 전용 (Anthropic은 임베딩 모델 미제공)
- **Google OAuth2**: 인증
- **Git 호스팅**: GitHub 비공개 레포 (Obsidian Vault 보관)

---

## 2.7 보안·프라이버시 결정

1. **저장 데이터 암호화**: PostgreSQL 디스크 암호화 (`pgcrypto`로 민감 필드 추가 암호화 옵션, 2차).
2. **HTTPS 강제**: 프론트/백엔드 모두 HTTPS. nginx에서 종료.
3. **API 호출 로그**: LLM 호출은 메타데이터만 기록 (회의 내용은 로그에 남기지 않음).
4. **Anthropic ZDR**: 가능하면 Zero Data Retention 정책 활성화 (Anthropic 영업팀 문의 필요).
5. **Obsidian Vault Git**: 비공개 레포. SSH 키는 Spring 환경 변수로 주입.
6. **사용자 데이터 삭제**: 회의 삭제 시 cascade로 chunks, embeddings, sources(객체 저장소 포함)까지 모두 삭제.

---

## 2.8 미해결 결정 (1차 출시 전 결정 필요)

- [ ] STT Worker를 같은 Docker Compose에 두는가, 별도 서버에 두는가?
- [ ] 임베딩 모델 OpenAI vs BGE-M3 로컬 — 1차에 어느 쪽?
- [ ] 옵시디언 Vault Git repo는 별도 사설 GitHub vs 사내 Gitea?
- [ ] 회의 1건당 평균 길이 가정 — 30분/1시간/2시간 중 어느 기준으로 비용 모델링?
- [ ] 화자 매핑 UI: 회의록 생성 직후 강제 vs 선택?
