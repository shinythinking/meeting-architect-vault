# 03. 8주 로드맵

> 본 문서는 권장안(전략 B)을 8주에 분배한 단계별 작업 계획입니다. 각 Phase는 끝에 **사용 가능한 부분 산출**을 두어 중간에 멈춰도 가치가 남도록 설계했습니다.

---

## 3.1 전체 타임라인

```mermaid
gantt
    title Meeting Architect 8주 로드맵
    dateFormat  YYYY-MM-DD
    axisFormat  W%V

    section Phase 1: Foundation
    프로젝트 셋업 + 인증     :p1a, 2025-11-10, 7d
    Input Adapter + 업로드   :p1b, after p1a, 7d

    section Phase 2: Pipeline
    STT Worker + Pass 1·2    :p2a, after p1b, 7d
    Pass 3·4 + 회의록 뷰     :p2b, after p2a, 7d

    section Phase 3: RAG & QA
    임베딩 + 검색            :p3a, after p2b, 7d
    QA 채팅 + Pass 5 후속연결:p3b, after p3a, 7d

    section Phase 4: UX & Sync
    Obsidian 동기화 + 모바일 반응형 :p4a, after p3b, 7d
    버그 fix + 운영 안정화   :p4b, after p4a, 7d
```

---

## 3.2 Phase별 의존성 그래프

```mermaid
flowchart LR
    P1[Phase 1: Foundation<br/>인증 + 업로드]
    P2[Phase 2: Pipeline<br/>STT + 5-Pass]
    P3[Phase 3: RAG & QA<br/>검색 + 후속연결]
    P4[Phase 4: UX & Sync<br/>Obsidian + 안정화]

    P1 --> P2
    P2 --> P3
    P3 --> P4

    P1 -.동시 진행 가능.-> P4a[모바일 반응형 일부]
```

각 Phase의 **출구 조건(Exit Criteria)**을 만족해야 다음 Phase로 진입합니다.

---

## 3.3 Phase 1: Foundation (Week 1~2)

### 목표
- 프로젝트 골격 셋업.
- Google OAuth 인증 + 화이트리스트 동작.
- 음성/카톡 파일 업로드 → DB에 메타데이터 + 객체 저장소에 파일 저장.

### Week 1 작업

| # | 작업 | 산출물 | 검증 |
|---|---|---|---|
| 1.1 | Gradle 멀티모듈 (백엔드) + Next.js 프로젝트 (프론트) 초기화 | `backend/`, `frontend/` 디렉토리 | `./gradlew bootRun`, `npm run dev` 실행 |
| 1.2 | Docker Compose: Postgres + MinIO + Backend + Frontend | `docker-compose.yml` | `docker compose up`으로 전체 기동 |
| 1.3 | Flyway 초기 마이그레이션 (`V1__init.sql`) | users, allowed_users, meetings 테이블 | `./gradlew flywayMigrate` 성공 |
| 1.4 | CLAUDE.md를 프로젝트 루트로 복사 + 코딩 규약 적용 | 프로젝트 루트 `CLAUDE.md` | Claude Code가 이 파일을 인식 |

### Week 2 작업

| # | 작업 | 산출물 | 검증 |
|---|---|---|---|
| 1.5 | Spring Security + Google OAuth2 + JWT | `auth/` 모듈 | 로그인 → 화이트리스트 검증 → JWT 발급 |
| 1.6 | Next.js 로그인 화면 + 인증 콜백 + 보호 라우트 | `frontend/app/(auth)/...` | 로그인 후 보호된 페이지 접근 가능 |
| 1.7 | InputAdapter 인터페이스 + AudioInputAdapter, KakaoInputAdapter (Stub) | `pipeline/adapter/` | 빈 구현체로 인터페이스 통과 |
| 1.8 | 업로드 API + MinIO 저장 + DB 메타 기록 | `POST /api/v1/meetings/upload` | 파일 업로드 → DB에 meeting + meeting_sources 생성 |
| 1.9 | 회의 목록 페이지 (간단 테이블) | `frontend/app/meetings/page.tsx` | 업로드된 회의 표시 |

### 출구 조건 (Phase 1 완료 기준)

- [ ] 사인 님이 Google 계정으로 로그인 가능.
- [ ] 화이트리스트에 등록된 다른 계정도 로그인 가능, 미등록 계정은 거부.
- [ ] mp3 파일 또는 카톡 `.txt` 파일 업로드 후 DB에 row 생성됨.
- [ ] 회의 목록에서 업로드된 회의 확인 가능.
- [ ] CLAUDE.md 기반으로 Claude Code가 한국어 응답 + 코딩 규약 따름.

### 위험과 완화

| 위험 | 완화 |
|---|---|
| OAuth2 콜백 도메인 설정 실수로 시간 소비 | 로컬 개발은 `localhost`, 운영은 `meeting.your-domain.com` 분리. Google Console 사전 등록. |
| 멀티모듈 구조 첫날 잘못 잡으면 후반 영향 큼 | Phase 1 첫날 [02_Architecture.md](./02_Architecture.md)의 패키지 구조를 그대로 따라 구성. |

---

## 3.4 Phase 2: Pipeline (Week 3~4)

### 목표
- STT Worker (Python FastAPI + WhisperX + pyannote) 동작.
- 5-Pass 중 Pass 1~4까지 완성.
- 회의록 뷰어 페이지에서 정리된 회의록 + 액션 아이템 + 결정사항 확인 가능.

### Week 3 작업

| # | 작업 | 산출물 | 검증 |
|---|---|---|---|
| 2.1 | STT Worker 스캐폴드 (FastAPI + 헬스체크) | `stt-worker/main.py`, Dockerfile | `curl /health` 200 |
| 2.2 | WhisperX + pyannote 통합 | `/transcribe` 엔드포인트 | 한국어 mp3 → 화자별 utterances 반환 |
| 2.3 | Backend → STT Worker 클라이언트 (`SttClient`) | `stt/SttClient.kt` | 통합 테스트로 음성 → utterances DB 저장 |
| 2.4 | 카톡 `.txt` 파서 (KakaoInputAdapter 본 구현) | `KakaoInputAdapter.kt` + 단위 테스트 | 다양한 카톡 export 포맷에서 utterances 추출 |
| 2.5 | LlmProvider 인터페이스 + AnthropicProvider | `llm/AnthropicProvider.kt` | Claude Sonnet 호출 → 응답 파싱 |

### Week 4 작업

| # | 작업 | 산출물 | 검증 |
|---|---|---|---|
| 2.6 | Pass 1: 전사 정리 (`TranscriptCleanupService`) | `pipeline/pass/Pass1Service.kt` + 프롬프트 | 정리 전후 비교 단위 테스트 |
| 2.7 | Pass 2: 주제 클러스터링 (Step-Back) | `Pass2Service.kt` | 1시간 회의 → 3~7개 주제 추출 |
| 2.8 | Pass 3: 주제별 정리 (병렬) | `Pass3Service.kt` (Coroutine 병렬) | topic별 markdown 본문 생성 |
| 2.9 | Pass 4: 요약 + 액션 + 결정 (구조화 출력) | `Pass4Service.kt` | JSON Schema로 구조화 응답 검증 |
| 2.10 | MeetingProcessor 오케스트레이터 + 비동기 잡 큐 | `pipeline/MeetingProcessor.kt` | 업로드 → 자동으로 Pass 1~4 실행 → status='completed' |
| 2.11 | 회의록 뷰어 페이지 (마크다운 렌더, 액션/결정 패널) | `frontend/app/meetings/[id]/page.tsx` | 정리된 회의록을 사람이 읽기 좋게 표시 |
| 2.12 | 화자 라벨 매핑 UI (선택, 단순한 형태로) | 회의록 페이지 사이드바 | "화자1 → 사인" 매핑 후 본문 라벨 갱신 |

### 출구 조건 (Phase 2 완료 기준)

- [ ] 1시간 음성 파일 업로드 → 자동 처리 → 정리된 회의록 + 화자별 utterances + 액션 아이템 + 결정사항 출력.
- [ ] 카톡 `.txt` 업로드도 동일 결과 출력 (화자는 카톡 닉네임 그대로 사용).
- [ ] 회의록 뷰어에서 사람이 읽기 좋은 형태로 표시됨.
- [ ] 처리 시간이 회의 길이의 0.5배 이내 (1시간 회의 → 30분 이내 처리).

### 위험과 완화

| 위험 | 완화 |
|---|---|
| WhisperX 한국어 화자 분리 정확도 미흡 | 1차에 "화자1, 화자2" 기본 라벨 + UI 매핑으로 완화. 정확도가 매우 낮으면 단일 화자 모드로 폴백. |
| Pass 2 클러스터링이 주제를 잘못 묶음 | Step-Back 프롬프트 + few-shot 예시 강화. [05_Pipeline_Prompts.md](./05_Pipeline_Prompts.md) 튜닝. |
| 5-Pass 비용 폭증 | 모니터링 대시보드 (회의 1건당 토큰/비용 기록). Pass 1·2를 Haiku로 전환 가능하도록. |

---

## 3.5 Phase 3: RAG & QA (Week 5~6)

### 목표
- 임베딩 + 벡터 검색 동작.
- "회의록에 대해 AI에게 질문" 기능 동작.
- Pass 5 (후속 회의 연결) 동작.

### Week 5 작업

| # | 작업 | 산출물 | 검증 |
|---|---|---|---|
| 3.1 | OpenAI 임베딩 클라이언트 + chunk 생성 로직 | `rag/EmbeddingService.kt`, `ChunkBuilder.kt` | 회의록 → 청크 + 임베딩 DB 저장 |
| 3.2 | 청크 임베딩 인덱스 (HNSW) + 검색 API | `rag/RagSearchService.kt` | top-k 의미 검색 동작 |
| 3.3 | 메타데이터 필터 추출 (LLM 작은 호출) | `rag/QueryAnalyzer.kt` | "지난달 마케팅" → 필터 JSON |
| 3.4 | RAG 검색 UI (회의 목록 페이지에 검색 바) | 검색 결과 카드 (회의 제목 + 매칭 청크) | 자연어 질의로 관련 회의록 발견 |

### Week 6 작업

| # | 작업 | 산출물 | 검증 |
|---|---|---|---|
| 3.5 | RAG QA 서비스 (Step 1~4) | `rag/RagQaService.kt` + 프롬프트 | "지난주 결정된 가격 정책" 같은 질문에 출처 포함 답변 |
| 3.6 | 채팅 UI (스트리밍 응답) | `frontend/app/chat/page.tsx` | 질문 입력 → 답변 스트리밍 + 출처 회의 링크 |
| 3.7 | Pass 5: 후속 연결 (`FollowupLinkService`) | `pipeline/pass/Pass5Service.kt` | 신규 회의 → 이전 미해결 액션과 자동 연결 |
| 3.8 | followup_links를 회의록 페이지에 표시 | "관련 이전 회의" 패널 | 클릭 시 이전 회의로 이동 |
| 3.9 | 액션 아이템 통합 보드 | `frontend/app/action-items/page.tsx` | 모든 미해결 액션 + 상태 변경 |

### 출구 조건 (Phase 3 완료 기준)

- [ ] 자연어 질의로 관련 회의 청크가 의미 기반으로 검색됨 (top-3 정확).
- [ ] 채팅 UI에서 질문 → 답변(출처 회의 링크 포함) 받음.
- [ ] 신규 회의 처리 시 이전 회의의 미해결 액션이 followup_links로 자동 연결됨.
- [ ] 액션 아이템 보드에서 상태 변경 가능.

### 위험과 완화

| 위험 | 완화 |
|---|---|
| 한국어 임베딩 품질이 기대 이하 | text-embedding-3-small 우선, 미흡 시 BGE-M3 로컬 전환 (Provider 인터페이스이므로 코드 수정 최소). |
| 메타데이터 필터 추출 실패 시 검색 망가짐 | 필터 추출 실패 시 필터 없이 fallback. 항상 상위 k개를 반환하도록. |
| QA 답변이 환각 | 프롬프트에 "근거 청크 외 정보 사용 금지" + "근거 부족 시 모른다고 답변" 강제. 출처 인용 의무. |

---

## 3.6 Phase 4: UX & Obsidian Sync (Week 7~8)

### 목표
- Obsidian Vault 자동 동기화.
- 모바일 반응형 UI.
- 운영 안정화 (모니터링, 에러 알림, 비용 트래킹).

### Week 7 작업

| # | 작업 | 산출물 | 검증 |
|---|---|---|---|
| 4.1 | 회의록 → Markdown 변환기 (Obsidian 친화 frontmatter) | `obsidian/MarkdownExporter.kt` | 생성된 .md를 옵시디언이 그래프뷰로 인식 |
| 4.2 | JGit으로 Vault 레포 commit/push | `obsidian/ObsidianSyncService.kt` | 회의 처리 완료 후 자동 push |
| 4.3 | 회의 간 wikilink (`[[meeting-2025-10-15]]`) 자동 생성 | `MarkdownExporter` 확장 | followup_links가 옵시디언 그래프뷰에 엣지로 표시 |
| 4.4 | 액션 아이템 / 결정사항 / 회의록 폴더 분리 export | Vault 폴더 구조 | `Action-Items/`, `Decisions/`, `Meetings/` |
| 4.5 | 모바일 반응형 (Tailwind breakpoint) | 회의록 / 채팅 / 액션 보드 | iPhone Safari, Android Chrome에서 사용 가능 |

### Week 8 작업

| # | 작업 | 산출물 | 검증 |
|---|---|---|---|
| 4.6 | 처리 상태 SSE 스트리밍 (업로드 후 실시간 진행률) | `/api/v1/meetings/{id}/events` | 사용자가 처리 진행을 실시간 확인 |
| 4.7 | 에러 핸들링 + 재시도 (Pass 단계별 부분 재처리) | 회의 상태 머신 | Pass 3 실패 시 Pass 1·2 재실행 없이 Pass 3부터 |
| 4.8 | 비용 트래킹 대시보드 (회의별 토큰/비용) | `frontend/app/admin/costs/page.tsx` | 월별/회의별 비용 그래프 |
| 4.9 | 백업 스크립트 (Postgres dump + MinIO sync) | `scripts/backup.sh` | 일 단위 자동 백업 |
| 4.10 | README + 운영 매뉴얼 작성 | 프로젝트 루트 README | 신규 환경 셋업 30분 이내 |

### 출구 조건 (Phase 4 완료 기준)

- [ ] 회의 처리 완료 후 Obsidian Vault 레포에 자동 push.
- [ ] 옵시디언 그래프뷰에서 회의 간 후속 연결이 시각화됨.
- [ ] 모바일 브라우저에서 회의록 조회 + 채팅 + 액션 확인 가능.
- [ ] 처리 실패 시 어느 Pass에서 실패했는지 명확하게 표시 + 재처리 가능.
- [ ] 사인 님 외의 팀원도 회의록을 모바일/PC에서 자연스럽게 사용.

---

## 3.7 Phase 이후 (v1.x)

권장안의 진화 경로 (참고):

| 버전 | 주요 추가 | 예상 기간 |
|---|---|---|
| v1.1 | 모바일 PWA + 현장 녹음 | 2주 |
| v1.2 | 디스코드 봇 자동 캡처 | 1~2주 |
| v1.3 | Gemini/OpenAI Provider 추가 + 사용자 선택 | 1주 |
| v1.4 | 화자 ENROLL (마이크로 등록) + 자동 식별 | 2주 |
| v2.0 | 멀티테넌트 + 외부 파트너 공유 + 권한 관리 | 4주 |

---

## 3.8 매주 리듬 (권장)

```
월요일 오전:  지난주 회고 + 이번 주 작업 우선순위 결정
월~금:       Claude Code 페어 프로그래밍
                - 작업 시작 시 04_Claude_Code_Prompting.md의 템플릿 활용
                - PR 단위로 작업 후 자체 리뷰
금요일 오후:  Phase 출구 조건 점검 + 산출물 데모
```

사업 운영과 병행 가능하도록 **하루 평균 3~4시간 개발**을 가정한 일정입니다. 시간이 더 확보되면 일정 단축 가능하고, 더 부족하면 Phase 4의 일부 작업(비용 대시보드, 백업 스크립트)을 v1.1로 미룰 수 있습니다.
