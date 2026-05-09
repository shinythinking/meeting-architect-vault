# Meeting Architect — 회의록 시스템 설계 Vault

> 사업 회의록을 **자동으로 정리하고, 검색하고, 질문에 답하는** AI 시스템.
> 본 Vault는 시스템 설계서이자 Claude Code 작업 매뉴얼입니다.

---

## 핵심 의사결정 (사용자 답변 기반)

| 변수 | 결정 |
|---|---|
| 플랫폼 | **웹 기반** (Next.js + Spring Boot/Kotlin), 향후 모바일 녹음 추가 |
| 입력 방식 | **수동 업로드 우선** (음성 파일 / 카톡 `.txt` / 디스코드 녹음) |
| LLM | **Claude API 메인** + Provider 인터페이스로 Gemini/OpenAI 확장 가능 |
| 사용자 | **본인 단독 + 팀원 화이트리스트 공유** (Google OAuth) |
| 검색 | **임베딩 기반 RAG** (pgvector) |
| 부가 산출물 | **화자 분리 / 액션 아이템 / 후속 회의 연결** |
| MVP | **본격 사용형** (1~2개월) |
| 출력 | **마크다운** + Obsidian Vault 동기화 |

---

## Vault 구조

```
Meeting-Architect-Vault/
├── README.md                      ← 지금 보고 계신 파일. 시작점.
├── 01_Strategy.md                 ← 3개 전략 비교 + 권장안
├── 02_Architecture.md             ← 시스템 구조, 데이터 모델, 파이프라인, 기술 스택
├── 03_Roadmap.md                  ← 8주 단계별 로드맵
├── CLAUDE.md                      ← Claude Code의 진입 컨텍스트 (프로젝트 헌법)
├── 04_Claude_Code_Prompting.md    ← Claude Code를 효과적으로 사용하는 법
└── 05_Pipeline_Prompts.md         ← 시스템 내부 LLM 프롬프트 템플릿 (5-pass)
```

---

## 권장 사용 순서

**1단계: 설계 검토 (1~2시간)**
1. `01_Strategy.md` 읽기 — 3개 전략 중 권장안이 왜 채택되었는지 이해.
2. `02_Architecture.md` 읽기 — 전체 시스템 구조와 데이터 흐름 파악.
3. `03_Roadmap.md` 훑기 — 8주 일정의 큰 그림.

**2단계: Claude Code 환경 준비 (30분)**
1. 신규 프로젝트 디렉토리 생성: `mkdir meeting-architect && cd meeting-architect`
2. Vault의 `CLAUDE.md`를 프로젝트 루트로 복사.
3. `04_Claude_Code_Prompting.md`를 한 번 읽고 작업 패턴 숙지.

**3단계: Phase 1 시작**
1. `03_Roadmap.md`의 Phase 1 작업 목록을 기준으로 Claude Code 세션 시작.
2. 각 태스크는 `04_Claude_Code_Prompting.md`의 템플릿을 활용.
3. 회의록 처리 LLM 호출 코드를 작성할 시점에 `05_Pipeline_Prompts.md`를 참조.

---

## Obsidian 사용 팁

- 본 Vault 폴더를 Obsidian Vault로 직접 열 수 있습니다 (`Open folder as vault`).
- 시스템이 생성한 회의록도 같은 Vault에 저장되도록 하면 **그래프뷰**에서 회의 간 연결이 시각화됩니다.
- 권장 폴더 구조 (운영 시):
  ```
  Obsidian-Vault/
  ├── _Design/                ← 본 설계 문서
  ├── Meetings/               ← 자동 생성 회의록
  │   ├── 2025-11-08-roadmap-review.md
  │   └── ...
  ├── Action-Items/           ← 액션 아이템 통합 보드
  └── Decisions/              ← 결정사항 통합 보드
  ```

---

## 이 Vault의 작성 원칙

본 문서들은 다음 원칙으로 작성되었습니다:
1. **원리 → 구조 → 표면**의 순서. 각 결정의 *왜*를 먼저 설명.
2. **Claude Code 친화적**. 각 문서는 LLM이 읽고 작업하기 좋도록 구조화됨.
3. **수정·확장 가능**. 단순 매뉴얼이 아닌, 사인 님이 직접 다듬어 사용하는 살아있는 문서.

---

## 다음 액션

- [ ] `01_Strategy.md` 읽고 권장안에 대한 자체 검토
- [ ] 권장안 수정/보완 사항이 있다면 본 Vault를 직접 편집
- [ ] `02_Architecture.md`의 데이터 모델에서 누락된 필드 확인
- [ ] 신규 프로젝트 디렉토리 생성 및 `CLAUDE.md` 복사
- [ ] Phase 1 시작
