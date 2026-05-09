# 04. Claude Code 효과적 프롬프팅 전략

> 이 문서는 본 프로젝트를 Claude Code로 개발할 때, **각 작업 유형별 효과적인 프롬프팅 패턴**을 정리한 매뉴얼입니다.
> 일반론이 아니라 본 프로젝트(Meeting Architect)에 맞춰 구체화되어 있습니다.

---

## 4.1 Claude Code의 작동 모델 이해

Claude Code는 단발성 LLM이 아니라 **에이전트형 코딩 도구**입니다. 다음 특성을 알면 프롬프트를 더 잘 짤 수 있습니다.

1. **세션 컨텍스트 관리**: 한 세션은 하나의 작업 흐름. 컨텍스트가 길어지면 품질이 떨어짐 → **작업 단위를 작게 자르는 것**이 핵심.
2. **CLAUDE.md 자동 로드**: 프로젝트 루트의 `CLAUDE.md`를 매 세션 시작 시 읽음. 따라서 반복 지시는 거기에 두면 됨.
3. **파일 탐색 능력**: 디렉토리 구조를 파악하고 관련 파일을 찾아 읽음. 따라서 **"어디에 무엇이 있는지"는 명시할 필요 없음**, 단 약속된 위치에 있어야 함.
4. **Plan 모드**: 큰 작업은 plan 모드로 먼저 설계 후 구현. **새 모듈/기능은 무조건 plan 모드 권장**.
5. **테스트 실행**: 코드 작성 후 자체적으로 테스트 실행. 따라서 **"테스트 통과까지 책임지라"고 명시**하면 더 충실해짐.

---

## 4.2 핵심 7원칙

### 원칙 1. 의도(Why) → 구조(How) → 표면(What) 순서로 지시

❌ 나쁜 예: "Pass 2 서비스를 만들어줘. 입력은 utterances 리스트고, 출력은 topics."

✅ 좋은 예:
```
[의도] 회의록의 두서없는 발화들을 의미 있는 주제 단위로 묶고 싶어. 
사용자가 회의록을 볼 때 주제별 소제목으로 빠르게 스캔할 수 있어야 함.

[구조] 5-pass 파이프라인의 Pass 2. Pass 1에서 정리된 utterances를 받아, 
LLM에게 Step-Back 추론을 시켜 3~7개의 핵심 주제를 추출. 각 utterance가 어느 주제에 속하는지 매핑.

[작업] backend/src/main/kotlin/io/meetingarchitect/pipeline/pass/Pass2Service.kt 생성. 
프롬프트는 backend/src/main/resources/prompts/pass2_topic_clustering.txt 사용.
05_Pipeline_Prompts.md의 Pass 2 섹션 참조.
```

이유: Claude Code가 **본질을 이해하면 더 좋은 구현 결정**을 내립니다. 표면 지시만 주면 글자 그대로의 코드만 나옵니다.

### 원칙 2. CLAUDE.md를 신뢰하고 반복하지 않기

CLAUDE.md에 이미 있는 내용(코딩 규약, 모듈 경계, 기술 스택)은 매번 반복하지 않기. **반복은 시그널을 약화**시킵니다.

대신 **CLAUDE.md를 잘 만드는 것**에 시간 투자.

### 원칙 3. 작업 단위를 "한 PR 크기"로 자르기

- ❌ "Phase 2 전부 구현해줘" (너무 큼)
- ✅ "Pass 2 서비스 + 단위 테스트 + Pass 1과의 연결만"
- ✅ "Pass 3 서비스 (병렬 처리 포함) + 통합 테스트"

이유: 큰 작업은 컨텍스트 부담이 커져 디테일을 놓침. 작은 작업이 누적되면 복리로 품질이 좋아짐.

### 원칙 4. Plan 모드를 적극 활용

새 모듈, 새 기능, 새 파이프라인 단계는 무조건 plan 먼저:

```
[Plan 요청]
이 작업의 plan을 먼저 보여줘. 다음을 포함해서:
1. 만들 파일 목록 (경로 + 책임)
2. 인터페이스 설계 (시그니처)
3. 의존성 (어떤 모듈/클래스를 사용)
4. 위험 요소 (예상되는 막힘 지점)
5. 테스트 시나리오

승인 후 구현 진행.
```

플랜 검토 후 승인하면 구현. 검토에서 잘못된 가정을 잡으면 **재작업 시간을 한 시간 단위로 절약**합니다.

### 원칙 5. 검증 가능한 출구 조건 명시

❌ "구현해줘. 잘 동작하면 됨."
✅ "다음 검증을 통과해야 완료:
   1. `./gradlew :backend:test --tests Pass2ServiceTest` 통과
   2. 샘플 fixture (`test/resources/sample-meeting.json`)로 실행 시 3~7개 토픽 반환
   3. 각 utterance의 topic_id가 채워짐"

Claude Code는 **검증 가능한 목표**를 주면 자체적으로 시도-실패-수정 사이클을 돈다.

### 원칙 6. 참조 파일을 명시적으로 지목

❌ "Pass 1 비슷하게 만들어줘"
✅ "Pass 1의 구조를 본떠서 만들어줘. 참조: `pipeline/pass/Pass1Service.kt`. 
   특히 LlmProvider 호출 패턴, 에러 처리, 토큰 사용량 기록 부분."

명시적 참조가 일관성을 만듭니다.

### 원칙 7. 부정 명령 + 긍정 명령 병기

❌ "DTO 직접 노출하지 마"
✅ "Entity를 컨트롤러에서 직접 반환하지 말고, `api/dto/`의 DTO로 변환해서 반환. 
    변환 로직은 `dto/Mapper.kt`에 확장 함수로."

부정만 주면 모델이 **차선책으로 무엇을 해야 할지** 추론하느라 다른 실수를 만들 수 있습니다.

---

## 4.3 본 프로젝트 특화 작업 패턴

### 패턴 A: Plan → Explore → Implement → Test

본 프로젝트의 권장 작업 패턴:

```
1. Plan
   "이 작업의 plan을 보여줘"
   
2. Explore (Claude Code가 관련 코드 읽음)
   "구현 전 관련 모듈 확인. 의존성/충돌 검토."
   
3. Implement
   "Plan 따라 구현. 검증 출구 조건 통과까지 책임."
   
4. Test
   "단위 테스트 + 통합 테스트 작성. 커버리지 60% 목표."
```

### 패턴 B: 프롬프트 튜닝 작업

LLM 프롬프트(05_Pipeline_Prompts.md)는 코드와 다른 패턴이 효과적:

```
[작업]
Pass 2 프롬프트가 너무 큰 주제 1개로만 묶이는 문제 발생.
backend/src/main/resources/prompts/pass2_topic_clustering.txt 수정.

[현재 동작]
샘플 회의 (test/resources/sample-meeting-marketing.json)에서 
"전체 마케팅 전략" 1개 토픽으로만 추출됨.

[기대 동작]
"가격 정책", "채널 전략", "런칭 일정" 등 3~5개로 분리.

[제약]
- few-shot 예시 추가 가능
- 프롬프트 길이 1500 토큰 이내
- 한국어 회의에 최적화

[검증]
Pass2ServiceTest의 modify된 fixture로 통과. 
modify는 직접 수정 후 git diff 보여줘.
```

### 패턴 C: 데이터 모델 변경

```
[작업]
followup_links 테이블에 confidence_score(float) 컬럼 추가.

[순서]
1. Flyway 마이그레이션 새 파일 추가 (V20251130_001__add_followup_confidence.sql).
2. domain/FollowupLink.kt entity 수정 (nullable로 시작).
3. Pass5Service에서 채우도록 수정.
4. API DTO 수정.
5. 프론트 표시.

[원칙]
- 02_Architecture.md의 ERD 갱신 필요 → 수정안 제시 후 승인 요청.
- 백필 마이그레이션은 별도 PR로.
```

### 패턴 D: 디버깅

```
[증상]
Pass 4의 액션 아이템 추출이 빈 배열을 자주 반환.
회의 ID: <uuid>. 로그: <붙여넣기>.

[가설 검증]
1. 입력 데이터 확인 (utterances + topics 병합 결과).
2. 프롬프트가 받은 실제 메시지 (LLM 호출 직전 로그).
3. LLM 응답 파싱 단계 (JSON Schema 매칭).

[수정 절차]
- 가설 검증 후 수정안 제시.
- 회귀 방지 위한 테스트 케이스 추가.
```

---

## 4.4 태스크 유형별 프롬프트 템플릿

### 템플릿 1: 새 서비스 모듈 생성

```
[목표]
{모듈명} 모듈을 신규 생성합니다. 본 모듈은 {책임}을 담당합니다.

[참조]
- 02_Architecture.md의 {해당 섹션}
- 03_Roadmap.md의 Phase {번호}, 작업 #{번호}
- 비슷한 기존 모듈: {모듈 경로}

[Plan 단계]
먼저 plan을 보여주세요:
- 만들 파일과 패키지 구조
- 인터페이스 + 주요 메서드 시그니처
- 외부 의존성
- 단위 테스트 시나리오 (3개 이상)

[구현 단계 (승인 후)]
- 인터페이스 → Mock 구현체 → 실제 구현 순서
- 통합 지점 (API, DB, 다른 모듈) 명시
- 한국어 도메인을 충실히 처리

[검증 출구 조건]
- {ServiceName}Test 통과
- 통합 테스트로 end-to-end 흐름 한 번 검증
- CLAUDE.md의 Don't 항목 모두 회피
```

### 템플릿 2: API 엔드포인트 추가

```
[목표]
{HTTP method} {경로} 엔드포인트 추가.

[기능]
- 입력: {DTO 또는 path parameter}
- 출력: {DTO}
- 권한: 인증된 사용자, 본인 소유 리소스만

[작업]
1. ApiController에 핸들러 추가
2. Request/Response DTO 정의 (api/dto/)
3. 서비스 호출 (ServiceInterface 사용)
4. OpenAPI 어노테이션 (@Operation, @ApiResponse)
5. 단위 테스트 (MockMvc)
6. 프론트 fetch wrapper에 함수 추가 (frontend/lib/api/)

[보안]
- @PreAuthorize 적용
- 입력 검증 (jakarta.validation)
- 에러는 표준 ErrorResponse로

[검증]
- curl 또는 Postman으로 정상/에러 케이스 테스트
- Swagger UI에서 시도 가능
```

### 템플릿 3: LLM 프롬프트 추가/수정

```
[목표]
{프롬프트 이름} 프롬프트 작성 (또는 수정).

[작업 위치]
backend/src/main/resources/prompts/{filename}.txt

[참조]
- 05_Pipeline_Prompts.md의 {해당 섹션}
- 기존 프롬프트 스타일: {파일 경로}

[프롬프트 구조]
다음 골격 따르기:
1. [역할 및 전문성]
2. [목표 및 성공 기준]
3. [입력 컨텍스트] (변수는 ${} 형식)
4. [사고 절차] (step-back, CoT 필요시)
5. [제약 — Do]
6. [제약 — Don't]
7. [출력 형식] (JSON Schema 또는 명시적 템플릿)
8. [예시] (1~2개 few-shot)

[검증]
- 변수 보간 확인
- 샘플 fixture로 실제 호출하여 출력 형식 검증
- Self-consistency: 같은 입력 3회 → 출력 분산이 의미적으로 작아야 함
```

### 템플릿 4: Flyway 마이그레이션

```
[목표]
{변경 내용} 위한 마이그레이션 추가.

[규칙 (CLAUDE.md 5.3 준수)]
- 새 파일만 추가, 기존 수정 절대 금지
- 파일명: V{YYYYMMDD}_{NNN}__{snake_case_description}.sql
- 인덱스는 CREATE INDEX CONCURRENTLY
- nullable로 추가 → 백필 → NOT NULL 별도 마이그레이션

[작업]
1. 마이그레이션 파일 작성
2. 02_Architecture.md의 ERD 갱신안 제시 (사용자 승인 후 적용)
3. 영향 받는 Entity 클래스 수정
4. 영향 받는 Repository 쿼리 검토

[검증]
- ./gradlew flywayMigrate 성공
- ./gradlew flywayInfo로 적용 확인
- 통합 테스트 통과
```

### 템플릿 5: 버그 디버깅

```
[증상]
{무엇이} {언제} {어떻게 잘못됨}.

[재현]
1. {스텝 1}
2. {스텝 2}
3. 결과: {실제} (기대: {기대})

[로그 / 에러]
{붙여넣기}

[조사 요청]
1. 가설 3개 제시 + 우선순위
2. 각 가설 검증 방법
3. 우선순위 1번 가설 검증 후 수정안

[원칙]
- 증상 만 고치지 말 것. 근본 원인 찾기.
- 회귀 방지 테스트 추가.
- 비슷한 패턴이 다른 곳에도 있는지 검색.
```

### 템플릿 6: 프론트엔드 페이지/컴포넌트 작성

```
[목표]
{경로}에 {기능} 페이지 추가.

[디자인]
- 모바일 반응형 (Tailwind breakpoint sm/md/lg/xl)
- shadcn/ui 컴포넌트 우선 사용
- 다크모드 지원

[데이터]
- API: {엔드포인트}
- 상태 관리: 서버 컴포넌트 우선, 클라이언트 상태는 useState 또는 Tanstack Query

[작업]
1. app/{경로}/page.tsx (서버 컴포넌트)
2. 필요시 components/{도메인}/{컴포넌트}.tsx
3. lib/api/ 에 fetch wrapper
4. 로딩 + 에러 + 빈 상태 모두 처리

[검증]
- 데스크톱/모바일 두 화면 크기에서 확인
- 로딩 스켈레톤 표시
- 에러 시 사용자에게 명확한 메시지
- Playwright 핵심 흐름 E2E (필요시)
```

### 템플릿 7: 통합 테스트 작성

```
[목표]
{시나리오} 통합 테스트 작성.

[범위]
- 시작: {엔트리 포인트}
- 끝: {검증 지점}
- 외부 의존: {모킹할 것 / 실제 사용할 것}

[작성 위치]
backend/src/test/kotlin/io/meetingarchitect/{모듈}/{ScenarioIntegrationTest}.kt

[원칙]
- Testcontainers Postgres + pgvector
- LLM 호출은 MockK로 LlmProvider 모킹
- 외부 STT는 사전 녹화된 응답 파일 사용

[검증]
- 정상 흐름
- 핵심 에러 케이스 2개 이상
- 동시성 이슈 가능성 있으면 동시 호출 테스트
```

---

## 4.5 슬래시 커맨드 (선택)

Claude Code 0.x 이후 버전에서는 `.claude/commands/` 디렉토리에 슬래시 커맨드를 정의할 수 있습니다. 권장 커맨드:

### `/plan-feature`
```markdown
# Plan a Feature

Phase 번호와 작업 번호를 받아 03_Roadmap.md를 참조하여 plan을 생성.
완료 조건과 위험을 명시.
```

### `/add-prompt`
```markdown
# Add or Modify LLM Prompt

05_Pipeline_Prompts.md의 구조를 따라 새 프롬프트 작성 또는 기존 프롬프트 튜닝.
변수는 ${} 형식 사용. 검증 fixture 함께 추가.
```

### `/migrate-up`
```markdown
# Add Flyway Migration

CLAUDE.md 5.3의 규칙에 따라 새 마이그레이션 추가.
nullable로 시작 → 백필 → NOT NULL 패턴 적용 (해당 시).
ERD 갱신안도 함께 제시.
```

### `/debug`
```markdown
# Debug

증상과 로그를 받아 가설 3개 제시 + 우선순위 + 검증 방법.
근본 원인 찾기. 증상만 고치지 말 것.
```

---

## 4.6 일반적인 실수와 회피

| 실수 | 결과 | 회피 |
|---|---|---|
| 작업 단위가 너무 큼 | 디테일 놓침, 컨텍스트 한계 | 한 PR 크기로 자르기 |
| Plan 없이 바로 구현 | 잘못된 가정으로 재작업 | 새 모듈/기능은 항상 plan 먼저 |
| 검증 조건 모호 | 끝났는지 확인 어려움 | 출구 조건을 검증 가능한 형태로 |
| CLAUDE.md 갱신 안 함 | 동일 실수 반복 | 새 결정/규약은 즉시 CLAUDE.md 반영 |
| 참조 파일 안 알려줌 | 일관성 깨짐 | 비슷한 기존 코드 명시적 지목 |
| 한국어/영어 혼용 가이드 부재 | 톤이 제각각 | CLAUDE.md 5.4 따르기 |
| 비용 의식 없음 | LLM 호출 폭증 | 매 LLM 호출에 토큰 로깅 + Pass별 모델 선택 가능하게 |

---

## 4.7 본 프로젝트 페어 작업 시 시작 멘트 예시

새 세션 시작 시:

```
오늘 작업: Phase 2의 #2.7 (Pass 2 - 주제 클러스터링) 진행.

먼저 plan 모드로:
1. 02_Architecture.md의 Pass 2 섹션 + 05_Pipeline_Prompts.md의 Pass 2 프롬프트 검토
2. 만들 파일 목록 + 인터페이스 + 의존성 제시
3. 단위 테스트 시나리오 3개 이상

승인 후 구현. 출구 조건은 Roadmap의 #2.7 검증 칼럼 준수.
```

이렇게 시작하면 Claude Code가 컨텍스트를 정확히 잡고, 작업 범위가 명확해지며, 결과 품질이 올라갑니다.
