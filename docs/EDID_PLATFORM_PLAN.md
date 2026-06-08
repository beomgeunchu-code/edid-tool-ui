# EDID 생성 자동화 플랫폼 - 기획 마스터 문서

> 마지막 업데이트: 2026-05-22
> 담당 도메인 전문가: 추추 (beomgeun.chu@ax.forclouduse.samsung.com)
> UX 설계 파트너: Codex 협업 세션
> 현재 활성 작업본: `edid-platform-flow-v2`

---

## 1. 과제 목표

EDID 분석, 검토, 생성, 비교, 일괄 수정, 출력 업무를 자동화하는 AI 기반 플랫폼 UX를 설계한다.

이 프로젝트는 단순 EDID 편집기가 아니다. 제품개발팀 전문가가 실제 사양서와 DDC 파일을 함께 보며, 아래 질문에 빠르게 답할 수 있는 업무 플랫폼을 지향한다.

- 어떤 EDID가 아직 생성되지 않았는가?
- 어떤 DDC가 사양서와 다르게 보이는가?
- 어떤 차이는 의도된 변형이고, 어떤 차이는 확인이 필요한가?
- 어떤 Field/Byte를 수정하면 어떤 DDC에 영향이 생기는가?
- 최종적으로 `.ddc`, `.xml`, `.txt`, 검증 전달 메모를 준비할 수 있는가?

**해결하려는 핵심 문제**

- 수작업 검토로 인한 시간 증가
- checksum, block count, Product ID, timing, feature flag 누락 같은 휴먼에러
- EDID 숙련자 의존
- 제품 변형군 대응 시 반복 작업 증가
- 협력사/검증 전달용 산출물 준비의 수작업 부담

**지향하는 플랫폼 성격**

- AI가 업무 흐름을 이끌되, 전문가가 근거를 보고 승인한다.
- LLM은 해석과 조율을 담당하고, Tool은 계산과 검증을 담당한다.
- 초보자에게는 방향을 제시하고, 숙련자에게는 field/byte 근거를 제공한다.
- 생성에서 끝나지 않고 Compare, 일괄 수정, Output까지 이어진다.

---

## 2. UX 판단 기준

모든 화면과 기능은 아래 기준으로 판단한다.

1. **자동화 우선**
   - 화면은 단순 보기보다 `감지 -> 설명 -> Tool 검증 -> Preview -> 적용/출력` 흐름을 제공해야 한다.

2. **제품개발팀 전문가 관점**
   - 문구와 샘플은 Product ID, EDID Version, HF-EEODB, DTD, VIC, HDR Metadata, FreeSync, VRR, DSC, Range Limit, Checksum 같은 실제 HW/EDID 용어를 사용한다.

3. **AI 판단과 Tool 계산 분리**
   - AI는 해석, 조율, 설명, 다음 행동 제안을 담당한다.
   - Tool은 Timing, Bandwidth, Checksum, Rule, Block, Field 계산 결과를 카드로 보여준다.

4. **사양서와 실제 DDC의 왕복**
   - Excel 사양서의 의도와 실제 `.ddc`/`.txt`/`.xml` 파일의 값을 함께 확인할 수 있어야 한다.

5. **변형군 대응**
   - 단일 EDID보다 HDMI/DP, Normal/PBP/PIP/VRR/VRROFF 변형군을 함께 비교하고 수정하는 흐름이 중요하다.

6. **Field/Hex/Spec 연결**
   - Editor에서는 field-level 의미, hex byte 위치, spec/checklist 근거가 서로 연결되어야 한다.

7. **산출물까지 연결**
   - 생성/수정/비교 결과가 `.ddc`, `.xml`, `.txt`, 검증 전달 메모로 이어져야 한다.

---

## 3. 실제 G93SC 자료 기준

현재 프로토타입의 도메인 기준은 `docs/domain/G93SC_EDID_KNOWLEDGE.md`다.

Generation의 구현 직전 상세 사양은 `docs/specs/EDID_FAMILY_GENERATION_SPEC.md`를 기준으로 한다. 이 문서는 기준 모델 EDID 세트 기반 전체 EDID 제품군 자동 생성, Panel Timing과 EDID Timing 후보 기반 Frame Path 판정, EDID 구성요소 자동 구성, 확인 목록, 초안 세트 생성까지의 데이터 모델과 workflow를 정의한다.

이 문서는 아래 로컬 자료를 바탕으로 한다. `Knowledge/` 원본 폴더는 Git에 포함하지 않고, 공유 저장소에는 정리된 지식 문서만 포함한다.

- `Knowledge/G93SC_EDID_사양서_20230605.xlsx`
- `Knowledge/EDID_G93SC_0605`
- `Knowledge/게이밍모니터_EDID_공통사항_Check_List_v0p2_260402_1.xlsx`

현재 화면의 샘플 문구와 데이터는 G93SC의 실제 EDID 관리 구조를 따른다.

```text
Model: G93SC
  HDMI1 / HDMI2 / DP
  Normal / PBP / PIP / VRR / VRROFF
  Product ID / EDID Ver / Block count / HF-EEODB / Preferred Timing / Max Timing / HDR / FreeSync / VRR / DSC
```

중요한 설계 기준:

- Workspace는 사양서-DDC 대조나 업무 추천을 수행하는 화면이 아니라 프로젝트 런처다. 새 프로젝트 생성은 Generation으로, 기존 프로젝트 불러오기와 이미 추가된 프로젝트 선택은 Project로 이동한다. Project는 열린 프로젝트의 자료와 DDC 현황을 보는 홈이며, 실제 수정은 Editor에서 수행한다.
- Compare는 checklist 자체를 중앙 표로 만들지 않고, 실제 DDC의 EDID 항목 차이를 중심에 둔다.
- Checklist rule은 Co-Pilot이 차이를 해석하는 근거로 사용한다.
- HDMI VRR/VRROFF의 사양서 block 수와 실제 DDC block 수 차이는 즉시 오류가 아니라 `Block 구성 확인 필요`로 표현한다.

---

## 4. 현재 최종 산출물

| 파일 | 현재 상태 |
|---|---|
| `edid-platform-flow-v2/EDID Workspace Board.html` | 프로젝트 런처. 새 프로젝트 생성 -> Generation, 기존/추가 프로젝트 열기 -> Project |
| `edid-platform-flow-v2/EDID Project Overview.html` | 정적 초안 생성됨. 열린 프로젝트의 자료, 기준 EDID 세트, DDC 현황, Editor/Compare/Output 진입점 |
| `edid-platform-flow-v2/EDID Generation Wizard v2.html` | 기준 모델 EDID 세트 기반 신규 모델 EDID 제품군 생성 검토 허브, AI 사양서 초안, 초안 DDC 파일 생성 |
| `edid-platform-flow-v2/EDID Unified Editor.html` | 단일 Field 수정 + 여러 DDC 일괄 수정 중심의 EDID 수정 작업 표면 |
| `edid-platform-flow-v2/EDID Matrix Compare.html` | 여러 DDC의 EDID 항목 차이를 비교하는 Spec-aware multi-DDC Matrix |
| `edid-platform-flow-v2/EDID Tool Center.html` | 제품개발 담당자가 자주 쓰는 CVT 1.2 Generator / Timing Calculator를 독립 실행하는 실무 Tool 화면 |
| `edid-platform-flow-v2/EDID Output Center.html` | 검증 전달 Gate, 수정 필요 항목 경로, `.ddc`/`.xml`/`.txt` 산출물 파일 상세와 검증 전달 메모 준비 화면 |
| `docs/reviews/POC_USER_REVIEW_20260521.md` | 2차 POC 사용자 관점의 최종 판단과 실제 데이터 연동 전 검증 과제 |
| `docs/ia/WORKSPACE_IA_SPEC.md` | Workspace 프로젝트 런처 IA 사양 |
| `docs/ia/PROJECT_OVERVIEW_IA_SPEC.md` | Project Overview IA 사양. 열린 프로젝트의 자료/DDC 현황과 후속 작업 연결 기준 |

공통 IA:

```text
Workspace
  -> 새 프로젝트 생성 -> Generation
  -> 기존 프로젝트 불러오기 / 추가된 프로젝트 선택 -> Project
Generation
  -> 1 생성 자료 확인
  -> 1A 생성 재료 준비
  -> 1B BASE EDID 배정
  -> 2 AI 생성 계획
  -> 2A 타이밍 추천 검토
  -> 2B EDID 구성요소 검토
  -> 3 AI 초안 사양 생성
  -> 4 전체 EDID 초안 생성 후 Project
Project
  -> Editor / Compare / Output
Editor / Compare / Tools / Output / Settings
```

후속 화면 공통 제품 컨텍스트:

```text
Project / Model / Interface Port / EDID 모드 / Version / Status
```

Workspace는 위 컨텍스트를 모두 보여주지 않고 프로젝트명, 유형, 마지막 수정, 가벼운 상태만 보여준다. Project는 열린 프로젝트의 자료와 DDC 현황을 보여주되, field/byte 직접 수정이나 상세 diff는 Editor/Compare로 넘긴다.

---

## 5. 공통 화면 구조

모든 화면이 완전히 같은 좌우 구성을 가질 필요는 없다. 다만 공통 shell과 Co-Pilot 원칙은 유지한다.

```text
[Top Bar]   Brand, Project, Model, Port, EDID 모드, Version, Status, 주요 조치
[Left]      화면별 탐색 또는 대상 선택
[Center]    현재 업무의 주 작업 surface
[Right]     EDID Co-Pilot - Alerts / Guide / Chat
[Bottom]    Checksum, Bandwidth, Compliance, Buffer, Tool 상태 요약
```

화면별 center 역할:

| 화면 | Center surface |
|---|---|
| Workspace | 새 프로젝트 생성, 기존 프로젝트 불러오기, 추가된 프로젝트 선택 |
| Project | 프로젝트 자료, Panel Timing Profile, 기준 EDID 세트, 현재 DDC 현황, 후속 작업 진입점 |
| Generation | 1 생성 자료 확인, 1A 생성 재료 준비, 1B BASE EDID 배정, 2 AI 생성 계획, 2A 타이밍 추천 검토, 2B EDID 구성요소 검토, 3 AI 초안 사양 생성, 4 전체 EDID 초안 생성 |
| Editor | 단일 Field 수정, 여러 DDC 일괄 수정, 적용 전 영향 미리보기와 최종 확인 |
| Compare | Base/CTA/DisplayID/File 항목 차이 Matrix |
| Tools | CVT 1.2 Generator, Timing Calculator 두 개의 독립 실무 계산 Tool |
| Output | 검증 전달 Gate, 출력 가능/확인 필요/출력 보류 요약, 수정 필요 항목 경로, 산출물 파일 상세, 검증 전달 메모 |

---

## 6. EDID Co-Pilot 공통 패턴

오른쪽 Co-Pilot 패널은 모든 주요 화면에서 유지한다. Workspace도 예외가 아니며, 단 프로젝트 런처 역할에 맞게 프로젝트 생성/불러오기/선택 안내만 제공한다.

### 6.1 Header

- `EDID Co-Pilot` 제목
- live 상태 점
- 현재 화면 맥락: Workspace, Project, Generation, Editor, Compare, Tools, Output

### 6.2 Tabs

| 탭 | 역할 |
|---|---|
| `Alerts` | 지금 확인해야 할 자동화 판단, mismatch, 누락, 검증 리스크 |
| `Guide` | 현재 화면에서 추천하는 업무 흐름, 담당자 확인 포인트, Tool 결과 카드 |
| `Chat` | 한국어 기본 질의응답과 화면별 quick prompt |

### 6.3 화면별 Co-Pilot 역할

| 화면 | Co-Pilot 역할 |
|---|---|
| Workspace | 프로젝트 생성/불러오기/선택 안내. EDID 분석, Tool 근거, 확인 필요 항목 추천은 하지 않음 |
| Project | 열린 프로젝트의 자료 누락, DDC 현황, 다음 작업 진입점을 안내. field/byte 수정과 상세 diff 판단은 Editor/Compare로 넘김 |
| Generation | 생성 목표, Panel Timing 입력, BASE EDID 배정, 2A/2B 검토, AI 초안 사양 보드, Chat 기반 사양 조정과 Tool 근거 설명 |
| Editor | 선택 field와 여러 DDC 일괄 수정의 의미, byte 영향, checksum 영향, 적용 전 확인 보조 |
| Compare | 의도된 차이, 확인 필요 차이, checklist 예외 기준을 분류 |
| Tools | CVT 1.2 Generator와 Timing Calculator의 입력/출력, 계산식, 결과 해석을 안내 |
| Output | 최종 정합성 검토 결과, `.ddc`/`.xml`/`.txt`, 결과 레포트 준비 상태를 점검하고 수정 필요 항목의 수정 위치를 안내 |

### 6.4 절대 규칙

- AI 설명과 Tool 계산 결과는 시각적으로 분리한다.
- Co-Pilot 문구는 한국어를 기본으로 한다.
- 일반 SW 프로젝트 용어보다 모니터 EDID/HW 개발 용어를 우선한다.
- 과거 결함 사례는 자동 수정 근거가 아니라 검증 보조 지식으로만 사용한다.

### 6.5 Defect Knowledge 보조 카드

`Knowledge/e2e_DEFECT_LIST_20260429_Basic/rag/edid_rag_corpus.jsonl`은 1년간 제품개발 이슈 중 EDID 연관 사례 73건을 RAG 청크로 정리한 자료다. 1차 UX 반영은 "Co-Pilot이 학습해서 정답을 낸다"가 아니라 **과거 결함 사례를 참조해 주의 항목을 제안한다**로 정의한다.

공통 카드명은 `과거 결함 사례`이며, 보조 문구는 `1년간 제품개발 이슈 중 EDID 연관 사례 73건 기준`으로 고정한다. 카드 필드는 `유사 사례 / 연관 EDID 항목 / 과거 증상 / 과거 원인 / 추천 확인` 순서를 사용한다.

초기 반영 위치:

- Generation: Step 2A `타이밍 추천 검토`, Step 2B `EDID 구성요소 검토`, Step 3 `AI 초안 사양 생성`에서 `유사 결함 주의` 카드
- Compare: VRR/VRROFF, HDR, DTD 차이 해석 옆 `과거 유사 사례` 카드
- Output: 검증 전달 자료에 남길 `과거 결함 참고 메모` 카드

Workspace는 프로젝트 런처이므로 과거 결함 사례 카드를 노출하지 않는다.

사용자 액션은 `유사 사례 보기`, `검증 항목에 추가`, `Output 메모에 남기기` 3개만 둔다. 원문 defect 내용은 기본 노출하지 않고 case id와 요약만 보여주며, 실제 embedding 검색과 상세 drawer는 이후 단계에서 연결한다.

---

## 7. 핵심 목표 4가지

### POC 이후 제품 방향

2026-05-20 POC 사용자 리뷰 이후, 다음 단계의 최우선 목표는 실제 parser/import/export 구현보다 먼저 **POC 설득력 강화: Generation 생성 계획 이해 + 화면 연결감 + Workspace 진입 단순화**를 문서와 정적 HTML에 고정하는 것이다.

POC 사용자는 Generation의 전체 EDID 제품군 자동 생성 흐름에는 충분한 가능성을 보았다. 다만 Workspace를 업무 허브로 계속 확장하면 첫 실행 사용자가 프로젝트를 어떻게 시작하거나 여는지 놓칠 수 있다. 따라서 Workspace는 프로젝트 런처로 단순화하고, EDID 생성/분석/검증은 후속 화면에서 시작한다.

따라서 P0 우선순위는 아래 3개로 재정렬한다.

1. Workspace를 EDID Co-Pilot이 있는 프로젝트 런처로 단순화한다.
   - `새 프로젝트 생성`, `기존 프로젝트 불러오기`, `추가된 프로젝트 선택`만 전면에 둔다.
   - 새 프로젝트 생성은 Generation으로 이동한다.
   - 기존 프로젝트 불러오기와 추가된 프로젝트 선택은 Project로 이동한다.
   - EDID Co-Pilot은 유지하되 프로젝트 시작 안내만 제공한다.
   - Workspace에서는 자료 출처, 자동 대조 항목, 사양서 범위, Matrix, Co-Pilot 추천 시작점, Tool 근거를 보여주지 않는다.
2. Project를 열린 프로젝트의 홈으로 추가한다.
   - Project는 Panel 사양서, 신규 모델 사양서, 기준 EDID 세트, 현재 DDC 묶음, 출력 자료 상태를 한눈에 보여준다.
   - Project에서는 field/byte 직접 수정, 긴 hex dump, 상세 diff matrix, Tool 계산 로그 전체를 보여주지 않는다.
   - 사용자가 수정하려면 Editor, 차이를 보려면 Compare, 검증 전달을 준비하려면 Output으로 이동한다.
   - 새 프로젝트는 Generation에서 초안 세트 생성 후 Project로 들어온다.
3. Generation Step 1은 생성 자료 확인 Gate이며, 1A/1B 보조 흐름으로 부족 자료와 BASE EDID 배정을 연결한다.
   - Step 1은 신규 모델 사양, 패널 타이밍, 기준 EDID 세트의 준비 상태와 선택/입력 행동을 compact하게 보여준다.
   - Step 1A `생성 재료 준비`는 신규 모델 사양과 패널 타이밍만 확정한다.
   - Step 1B `BASE EDID 배정`은 기준 EDID 세트로 항목별 BASE DDC와 추천 근거를 정리한다.
   - Co-Pilot은 첫 진입 시 Chat을 기본으로 열어 1A/1B에서 무엇을 확인하고, 그 결과가 Step 2 생성 계획에 어떻게 쓰이는지 바로 묻도록 한다.
   - 반영 상태: Step 1을 `생성 자료 확인` Gate로 재정리하고, 생성 범위와 Tool 준비 상태는 기본 화면에 노출한다.
4. Editor / Compare / Output은 별도 공통 결정 카드를 두지 않고 각 화면의 핵심 업무 근거로 연결한다.
   - Editor는 field/byte 수정 근거와 적용 전 확인을 본문 안에서 보여준다.
   - Compare는 의도된 차이와 확인 필요 차이를 비교 요약과 Matrix 안에서 바로 구분한다.
   - Output은 검증 전달 Gate, 수정 필요 항목, Tool 검산값, 산출물 상태 중심으로 닫는다.
   - 반영 상태: Editor / Compare / Output 상단의 별도 결정 이력 카드는 제거하고, 화면별 본문 근거 중심으로 정리.

이 중 Generation/Editor/Compare/Output 정리는 정적 UX 기준으로 일부 반영되었다. Workspace는 이전 업무 허브 시안을 폐기하고 `docs/ia/WORKSPACE_IA_SPEC.md` 기준으로 프로젝트 런처로 유지한다. Project Overview는 `docs/ia/PROJECT_OVERVIEW_IA_SPEC.md`를 기준으로 새로 설계한다.

### Workspace IA 재정의

2차 POC 이후 보수 검토 결과, Workspace는 업무 허브가 아니라 프로젝트 런처로 재정의한다. 사용자가 처음 실행했을 때 필요한 것은 EDID 분석 결과가 아니라 프로젝트 시작 선택지다.

```text
Workspace
  -> 새 프로젝트 생성
     -> Generation
  -> 기존 프로젝트 불러오기
     -> Project
  -> 추가된 프로젝트 선택
     -> Project
```

Workspace에서는 EDID Co-Pilot 패널은 유지하되, 자료 출처, 자동 대조 항목, 사양서 범위, 사양서-DDC Matrix, Co-Pilot 추천 시작점, Tool 근거, 과거 결함 사례 카드는 제거한다. 열린 프로젝트의 자료와 DDC 현황은 Project에서 확인한다. 자세한 IA는 `docs/ia/WORKSPACE_IA_SPEC.md`를 기준으로 한다.

### 2차 POC 전 P0 정리

POC 담당자 2차 검토 기준으로, 현재 프로토타입은 2차 POC 확장 가능 상태다. 다만 2차 POC 전에는 새 기능을 늘리기보다 **Output / Tool / 상태 용어 신뢰도 정리**를 먼저 닫는다.

2차 POC의 메인 스토리는 아래 흐름이다.

```text
Workspace에서 새 프로젝트 생성 또는 기존 프로젝트 선택
  -> 신규 프로젝트는 Generation에서 전체 EDID 제품군 생성 계획 작성
  -> 기존/추가 프로젝트는 Project에서 자료와 DDC 현황 확인
  -> Generation에서 기준 EDID 세트 기반 전체 초안 계획 작성
  -> Project에서 생성된 DDC 세트와 연결 자료 확인
  -> 사용자는 사양 초안을 대화로 확인/조정
  -> Tool은 field/byte/spec/checksum 근거 계산
  -> Editor / Compare / Output에서 화면별 핵심 근거로 확인/승인
  -> 검증 전달 자료로 닫기
```

2차 POC 전 P0 반영 기준:

1. Output과 Editor의 전면 상태 용어를 `출력 가능 / 출력 보류 / 확인 필요 / 초안 / 생성 / 미리보기 / 적용` 중심으로 통일한다.
2. 생성 결정 정보는 후속 화면 상단의 공통 카드로 고정하지 않는다. Generation 안에서는 Step 2 `AI 생성 계획`을 초안 전 검토 허브로 두고, Step 2A `타이밍 추천 검토`, Step 2B `EDID 구성요소 검토`, Step 3 `AI 초안 사양 생성`, Step 4 `전체 EDID 초안 생성`을 명확히 보여준다. 후속 화면은 각 화면의 본문 근거로 이어받는다.
3. Tool Center는 자동화 로그 화면이 아니라, 제품개발 담당자가 EDID 개발 때 자주 확인하는 `CVT 1.2 Generator`와 `Timing Calculator`를 각각 독립 실행하는 실무 Tool 화면으로 정의한다. 생성 결정 정보와 자동화 로그는 별도 sheet로 두지 않는다.
4. Workspace는 EDID Co-Pilot이 있는 프로젝트 런처로 둔다. 첫 화면에는 `새 프로젝트 생성`, `기존 프로젝트 불러오기`, `추가된 프로젝트 선택`만 전면 노출한다.
5. Workspace의 EDID Co-Pilot은 프로젝트 시작/불러오기/선택 안내만 제공한다. `자료 출처`, `자동 대조 항목`, `사양서 범위`, `DDC 불러오기`, `사양서 연결`, `기준 세트 선택`, `Co-Pilot 추천 시작점`은 보여주지 않는다. 자료 선택과 기준 확인은 Generation 또는 Project에서 처리한다.
6. Project는 열린 프로젝트의 홈으로 둔다. Panel 사양서, 신규 모델 사양서, 기준 EDID 세트, DDC 현황, 산출물 상태를 보여주고, 수정/비교/검증 전달은 Editor/Compare/Output으로 넘긴다.
7. Editor는 `단일 Field 수정`과 `여러 DDC 일괄 수정` 두 수정 방식만 전면 탭으로 두고, 전역 프로젝트 정보와 중복 액션은 제거한다. 별도 `검증 근거` 섹션은 두지 않고, `비교 근거`, `Tool 계산`, `원본 DDC Hex`, `Output 기록`은 필요할 때 각 수정 방식의 본문 또는 적용 전 확인에서만 다룬다.
8. 색좌표 일괄 수정은 2차 POC 메인 흐름이 아니라 시간이 남을 때 확인하는 보조 시나리오로 둔다.

### 2차 POC 결과와 다음 단계

2026-05-21 2차 POC 사용자 결론은 **가능성이 높다: 2차 POC 이후 실제 데이터 연동으로 진행**이다. 정적 화면 기준으로는 `AI가 전체 EDID 제품군 작업을 계획하고, 포트/EDID 항목별 사양 초안을 설계하며, 담당자가 Chat과 Tool 근거로 필요한 기준만 조정해 검증 전달까지 닫는 플랫폼`이라는 주제가 전달된다.

다만 이 결론은 실제 업무 승인 가능성을 확정한 것이 아니다. 다음 단계의 핵심은 정적 UX를 더 늘리는 것이 아니라, 화면에 보이는 근거가 실제 데이터와 연결되는지 검증하는 것이다.

실제 데이터 연동 전환 기준:

1. Generation과 Project에서 선택된 프로젝트의 사양서, 기준 EDID 세트, DDC 파일, 생성 대상, Tool 재계산 대기가 실제 파일/row와 연결되어야 한다.
2. Co-Pilot 추천은 우선순위와 주의 항목을 구분하고, 1순위 이유를 더 강하게 보여줘야 한다.
3. Generation은 Step 1, Step 2, Step 3, Step 4를 핵심 동선으로 우선 노출하고, Step 1A/1B와 Step 2A/2B를 각 상위 단계의 하위 검토 흐름으로 둔다.
4. Tool 계산 결과는 현재 EDID의 DTD/CTA/DisplayID field와 byte 위치로 직접 추적되어야 한다.
5. 과거 결함 사례는 `1년간 73건`의 출처, 기간, 필터, 분류 기준을 접힘 근거로 보여줘야 한다.
6. 화면 간 추적 키는 별도 추적 카드가 아니라 실제 spec row, DDC 파일명, EDID 항목, field/byte 위치로 연결되어야 한다.
7. `Manual Edit`, `Dry-run`, `Batch` 같은 잔여 표현은 HW/EDID 업무 언어로 정리한다. Output의 `Release Note`는 개별 리뷰 파일이나 제외 사유 기록이 아니라 기준 DDC/이전 revision 대비 변경 이력으로 사용한다.

### Goal 1 - EDID Family Generation

**목표**

기준 모델 EDID 세트, 신규 모델 사양, Panel Timing Profile을 바탕으로 Co-Pilot이 신규 모델의 HDMI1/HDMI2/DP 전체 EDID 제품군 생성안을 제안하고, Tool이 Panel Timing과 EDID Timing 후보로 Bypass/FRC 가능성을 계산/검증한 뒤 AI가 포트/EDID 항목별 사양 초안을 설계하고 전문가가 Chat으로 필요한 기준만 조정하는 흐름을 만든다.

**현재 상태: 진행 중**

상세 구현 기준은 `docs/specs/EDID_FAMILY_GENERATION_SPEC.md`다. 현재 `EDID Generation Wizard v2.html`은 정적 UX 시안 수준에서 단일 PBP EDID 항목 중심 Wizard를 벗어나, 기준 모델 EDID 제품군을 기반으로 신규 모델의 HDMI1/HDMI2/DP 전체 초안 세트를 생성하는 흐름으로 재구성되었다.

구현 목표:

- 단일 EDID가 아니라 신규 모델의 전체 EDID 제품군을 생성 대상으로 삼는다.
- 신규 모델 사양의 HDMI1/HDMI2/DP, Normal/PBP/PIP/VRR/VRROFF EDID 항목 전체를 Step 3 `AI 초안 사양 생성`에서 사양 보드로 보여준다.
- 기준 EDID 세트에서 각 신규 EDID 항목에 가장 적절한 기준 EDID 항목을 자동 매칭한다.
- Panel Timing Profile은 모든 EDID 항목의 timing 추천에 사용하고, Bypass/FRC는 확정된 panel timing과 EDID timing 후보를 기준으로 Tool이 판정한다.
- Timing 추천과 Data Block 추천을 분리하되, 최종 초안 세트에서는 하나의 생성 계획으로 합친다.
- 사용자는 전체 EDID 항목을 수동 생성하지 않고, Co-Pilot이 만든 생성 계획과 AI 초안 사양을 compact하게 검토한 뒤 필요한 기준만 묻거나 조정한다.

현재 반영된 요소:

- Workspace는 EDID Co-Pilot이 있는 프로젝트 런처로 재정의했다. 이전 시안의 `Co-Pilot 추천 시작점`, 프로젝트 자료 관리, 사양서-DDC Matrix는 Workspace에서 제거하고 Project / Generation / Editor / Compare로 역할을 옮긴다.
- Step 1 `생성 자료 확인`은 `새 프로젝트 생성` 이후 Generation에서 AI 생성 계획에 필요한 신규 모델 사양, 패널 타이밍, 기준 EDID 세트의 준비 상태와 선택/입력 행동을 확인하는 Gate로 둔다.
- Generation 좌측 단계는 Step 1 아래에 Step 1A `생성 재료 준비`, Step 1B `BASE EDID 배정`을 보조 흐름으로 표시하고, Step 2부터 핵심 생성 계획으로 이어지게 한다.
- Step 1 기본 화면은 3개 자료 카드를 따로 나열하지 않고, `A. 생성 재료 준비`와 `B. BASE EDID 배정` compact workflow만 보여준다. `신규 모델 사양`과 `패널 타이밍`은 A 안의 입력 항목으로, `기준 EDID 세트`는 B 안의 BASE EDID 배정 입력으로 둔다. Step 2 `AI 생성 계획`의 현재 계획 카드는 Step 1 본문에서 분리한다.
- Generation의 EDID Co-Pilot은 첫 진입 시 `Chat`을 기본 활성화한다. Guide는 보조 설명, Alerts는 확인 필요 자료가 있을 때의 보조 알림으로 둔다. Chat에는 신규 모델 사양을 대화로 채우는 짧은 예시를 먼저 보여준다.
- Step 1A `생성 재료 준비`는 기본 화면에서 `신규 모델 사양`, `패널 타이밍` 2개 카드만 보여준다.
- Step 1A의 `신규 모델 사양`은 `Excel로 넣기`와 `Co-Pilot과 채우기` 두 경로를 제공한다. Co-Pilot 입력 경로에서는 우측 Chat 예시와 연결해 Product ID 범위, EDID 모드 구성, Preferred/Max, HDR/VRR/DSC 기준처럼 추가 질문할 항목을 먼저 보여준다.
- Step 1A 카드 안에는 현재 읽힌 요약을 compact하지만 더 뚜렷하게 보여준다. 신규 모델 사양은 모델명, 생성 범위, 대표 EDID 항목, 모드 구성, 주요 기준, 정책 확인, 다음 사용처를 보여주고, 패널 타이밍은 Native, Range, MAX240/MAX120/MAX60 확인 상태를 보여준다.
- Step 1A의 `패널 타이밍`은 패널 표 선택, 값 입력, 확인값 보기, 확정 행동만 남기고, 상세 표와 Tool 근거는 기본 화면에서 제거한다.
- Step 1A 하단은 `A 완료 조건 -> 1B BASE EDID 배정` 한 줄 CTA로 닫는다. 별도 `결과 전달 상태` 설명 카드는 두지 않는다.
- `Frame Path 판정 Tool`은 사용자가 넣는 재료가 아니라 Step 2A 타이밍 추천 검토와 Step 3 AI 초안 사양 생성 전후에 패널 사양과 EDID Timing 후보를 바탕으로 산출되는 Tool 결과로 표현한다.
- Base EDID를 단일 파일이 아니라 HDMI 18개 + DP 9개 수준의 `기준 모델 EDID 세트`로 표현
- Step 1B `BASE EDID 배정`은 `AI가 추천`과 `Base 프로젝트 수동 지정` 두 경로로 정리한다. AI 추천은 A에서 받은 사양/패널 타이밍으로 BASE DDC를 제안하고, 수동 지정은 담당자가 기준으로 삼을 Base 프로젝트를 지정하는 흐름이다.
- Step 1B 상단은 추천 BASE DDC, 신뢰도, 추천 이유, 확인 필요 항목을 한 줄 요약으로 보여준다. 기본 표는 전체 후보가 아니라 확인 필요한 EDID 항목 중심의 compact table로 둔다.
- Step 2의 상위 IA 라벨은 `AI 생성 계획`으로 유지하되, 본문은 상세 계획표가 아니라 `초안 사양 생성 전 검토 허브`로 둔다. Step 2는 사용자가 2A `타이밍 추천 검토`, 2B `EDID 구성요소 검토`로 자연스럽게 이동하게 하는 것이 핵심이다.
- Step 2에서는 `현재 EDID 생성 계획` 표와 `Co-Pilot Chat에서 정할 것` 섹션을 두지 않는다. 생성 자료, 타이밍, 구성요소를 확인한 뒤 `AI 초안 사양 생성으로 진행` 버튼을 누르는 흐름만 남긴다.
- Step 2의 Co-Pilot Chat은 세부 결정을 길게 보여주는 영역이 아니라, 사용자가 `이제 뭘 해야 해?`라고 물었을 때 2A/2B 확인 체크리스트와 다음 CTA를 짧게 안내하는 역할로 둔다.
- Step 2A `타이밍 추천 검토`는 Preferred, Max, CTA DTD, DisplayID Timing, CTA VIC가 어디에 반영될지 확인하는 하위 검토 화면이다.
- Step 2B `EDID 구성요소 검토`는 Product ID, Block count, Extension Flag, HF-EEODB, Base/CTA/HDR/VRR/DSC, Checksum 대기 기준을 확인하는 하위 검토 화면이다.
- Step 3 `AI 초안 사양 생성`은 사용자가 `생성해`를 실행한 뒤 AI가 HDMI1/HDMI2/DP별 EDID 제품군 사양서를 초안으로 설계해 보여주는 핵심 단계다. 이 단계는 byte-level DDC 파일을 만드는 화면이 아니라, Normal/PBP/PIP/VRR/VRROFF별 Base/CTA/DisplayID/Timing/HDR/VRR/DSC/Audio 구성의 큰 틀을 보여주는 사양 설계 보드다.
- Step 4 `전체 EDID 초안 생성`은 Step 3의 AI 초안 사양을 바탕으로 실제 생성할 초안 `.ddc` 파일명을 설정하고 DDC 초안 세트를 생성하는 단계다. 생성 후에는 Editor에서 field/byte 수정을 이어가며, `.xml/.txt` export와 Release Note 생성은 Output에서 수행한다.
- Step 2 기본 화면은 `AI 생성 계획` 아래 `초안 사양 생성 전 2가지만 확인합니다` 메시지, `생성 대상 EDID`, `T 타이밍 추천 검토`, `E EDID 구성요소 검토`, Chat 체크리스트 예시, `AI 초안 사양 생성으로 진행` CTA로 압축한다.
- Step 2의 별도 `개발자 검토 필요`, `계획 검토 카드`, `전체 EDID 항목 상세보기`, `현재 EDID 생성 계획` 표는 제거한다. 세부 근거는 2A/2B에서 기본 노출한다.
- Step 2의 상태 표현은 `검토 허브`, `초안 전 단계`, `2A/2B 검토`, `AI 초안 사양 생성` 중심으로 둔다.
- Step 2에서 적용 미리보기와 상세 계획표는 제거하고, 우측 Chat은 다음 행동 체크리스트와 누락 확인 질문을 안내하는 창구로 둔다.
- Step 2 상단 요약은 `생성 대상 EDID`, `T 타이밍 추천 검토`, `E EDID 구성요소 검토` 3개만 둔다. `T`와 `E` 카드에는 각각 Step 2A/2B로 이동하는 버튼을 넣고, 우측 `보류 후보` 카드는 두지 않는다.
- HDMI1 9종 전체 EDID 항목과 HDMI2/DP 요약 항목을 샘플로 보여 전체 EDID 제품군 생성 의도를 강조
- Step 2A `타이밍 추천 검토`에서 Base DTD, CTA DTD, DisplayID Type I, CTA VIC, YCbCr 4:2:0 Capability Map 위치와 timing 후보를 연결한다.
- Step 2A 기본 화면은 `현재 검토 EDID 항목`, 후보 수 요약, AI 추천 수 요약을 제거하고 `Timing 추천 묶음표`로 바로 시작한다. 표의 앞 열은 `대표 Timing`으로 두고 `추천 묶음`은 그 뒤에 배치한다.
- Step 2A의 `Timing 세부 내용`과 `Detail Timing`은 기본으로 열린 상태로 둔다. `Tool calc` 같은 자리표시 문구 대신 첨부 timing 표 기준의 실제 값 예시를 보여준다. 예: Aspect Ratio 16:9, Pixel Clock 2129, H Total 5424, H Active 3840, H Blank 1584, H Front Porch 360, H Sync 432, H Back Porch 792, V Total 2379, V Active 2160, V Front Porch 3, V Sync 5, V Back Porch 211, V Freq 164.991.
- 기본 UI 라벨은 `Bypass 가능`, `FRC 필요`, `확인 필요`, `제외 권장`으로 단순화하고, Tool 근거에는 `Bypass`, `Bypass via same-ratio scaling`, `FRC Lock`, `FRC Freerun`, `Review Required`를 노출
- `3840x1080`은 5120x1440 panel의 32:9 같은 비율 축소 호환 timing으로, CTA VIC와 QHD/FHD compatibility 후보는 자동 삭제하지 않고 확인 후보로 표현
- Step 2B `EDID 구성요소 검토`에서 Base Block, CTA Extension, DisplayID, Product ID, Extension Flag, HF-EEODB, CTA DTD, DisplayID Type I, CTA VIC, YCbCr 4:2:0 Capability Map, Audio, HF-VSDB, HDR Static Metadata, FreeSync/AMD VSDB, HDMI VRR, DSC, Checksum을 자동 생성 대상으로 표시한다.
- Step 2B 기본 화면은 `현재 EDID 검토항목`, `유지`, `수정`, `제거 후보`, `확인 필요`, `재계산` 같은 상단 요약을 제거하고, `EDID 모드별 구성 기준`과 `EDID 구성 추천 묶음표`로 바로 시작한다.
- Step 2B `EDID 구성 추천 묶음표`는 `구성 묶음`, `대상 Block`, `AI 추천`, `Tool 근거`, `상태`, `사용자 결정`, `다음 반영` 7개 컬럼만 기본 노출하고, 세부 field/source/byte 영향은 접힘 근거 영역에서 확인한다.
- Step 2B의 EDID 모드별 구성 기준과 EDID 구성 출처 근거는 기본으로 열린 상태로 둔다. `선택 구성요소 상세 미리보기`, 상단 요약 카드, 별도 `EDID 구성요소 Tool 카드`는 제거하고, 세부 변경 판단은 Co-Pilot Chat에서 field/byte/checksum 영향을 확인한 뒤 승인하는 흐름으로 둔다.
- Step 3 상단은 `AI 초안 사양 생성 완료`로 시작한다. 사용자가 이미 `생성해`를 누른 상태이므로, 화면은 추가 확인 목록이 아니라 AI가 설계한 사양 초안의 전체 구조를 보여준다.
- Step 3 기본 화면은 `포트별 EDID 사양 맵`과 선택 EDID 항목별 compact 사양 카드 중심으로 둔다.
- Step 3의 EDID 항목 카드는 전체 엑셀 사양서를 그대로 펼치지 않는다. 기본 노출은 `Product ID`, `Block 구성`, `Preferred / Max Timing`, `CTA VIC`, `HDR / VRR / DSC`, `Audio / HF-VSDB`, `생성 상태` 정도로 제한한다.
- Step 3에는 `사양 초안 조정 흐름`을 둔다. Co-Pilot Chat에서 요청한 변경이 Step 3 사양 초안, Step 4 DDC 초안 생성 조건, Editor/Compare 검토 근거로 어떻게 넘어가는지 보여준다.
- Step 3의 오른쪽 Co-Pilot은 Chat을 기본 탭으로 연다. 사용자는 `HDMI1 PBP(3440)에서 HDR/VRR/DSC 왜 제거했어?`, `VRR과 VRROFF 차이만 보여줘`, `PIP 480/720 Timing 기준을 바꿔줘`, `PBP 계열에 VIC118 유지해도 돼?`처럼 묻고 수정 요청할 수 있어야 한다.
- Step 3의 수정은 표 직접 편집이 아니라 Chat 또는 카드 액션으로 사양 기준을 바꾸는 방식이다. Co-Pilot은 변경 전/후와 영향 EDID 항목을 보여주고, 적용하면 사양 초안이 갱신된다.
- Step 3에서 남는 미결정/주의 항목은 화면 중심 개념이 아니다. `확인 필요`는 카드 badge나 Chat 답변의 보조 상태로만 표현하고, Step 3의 주 목적은 AI가 설계한 EDID 사양 초안을 이해하고 조정하는 것이다.
- Step 4는 `전체 EDID 초안 생성` 실행 화면으로 둔다. Step 3 사양 맵을 바탕으로 파일명 규칙, 생성 대상 `.ddc` 목록, 생성 버튼, 생성 후 Editor 이어서 수정 버튼을 제공한다.
- Step 4 기본 화면은 `파일명 설정 -> 생성 대상 DDC 파일 목록 -> 전체 EDID 초안 생성 -> Editor에서 이어서 수정` 흐름으로 압축한다.
- Step 4의 화면 본문은 파일명과 생성 실행에 집중한다. 세부 판단, 일부 Port 선생성, 생성 후 먼저 볼 파일 같은 질문은 오른쪽 EDID Co-Pilot Chat에서 처리한다.
- Editor / Compare / Output 상단의 별도 공통 결정 카드를 제거하고, PBP(3440) HDR/VRR/DSC 제거, CTA VIC 확인 후보, Base + CTA 2Block 후보, CTA VDB/Checksum 대기 상태는 각 화면의 본문 근거와 수정/비교/검증 전달 흐름 안에서 확인하도록 정리
- Step 2~3에는 선택 EDID 항목 기준 요약을 유지하되, Step 4는 프로젝트 전체 초안 DDC 파일명 설정과 생성 실행 화면으로 분리한다.
- Step 2 검토 허브에서 `Timing 확인`, `구성요소 검토`, `AI 사양 초안`, `전체 EDID 초안 생성` 조치를 Step 2A/2B/3/4 흐름과 연결한다.
- Step 2A/2B/3에는 선택 EDID 항목 기준 반영 흐름을 추가하고, Step 4에서는 Step 3 사양 맵이 프로젝트 전체 DDC 파일 목록과 생성 실행으로 이어지는 구조를 표시한다.
- Step 3에는 `사양 초안 조정 흐름`을 추가해 `AI 사양 초안 -> Co-Pilot 질문 -> 변경 영향 확인 -> 사양 초안 갱신 -> 전체 EDID 초안 생성 가능` 상태 전이를 표시한다.
- Step 4에는 EDID 항목별 적용 결과 표를 두지 않고, 프로젝트 전체의 파일명 규칙과 생성 대상 `.ddc` 목록을 먼저 보여준다.
- Step 2~3의 선택 EDID 항목 헤더를 `현재 상태`, `기준 Base EDID`, `Preferred / Max`, `다음 조치` 중심으로 통일하고, Step 4는 프로젝트 전체 `전체 EDID 초안 생성` 실행 화면으로 분리한다.
- Step 3의 선택 EDID 항목 사양 카드는 `Base Block`, `CTA / VIC`, `Timing`, `HDR/VRR/DSC`, `HF-VSDB / Audio`, `DisplayID` 묶음으로 압축하고, 각 묶음에 `AI 설계값`, `기준 EDID 출처`, `변경 요청`, `Step 4 영향`을 배치한다.
- Step 4의 EDID 항목별 적용 결과와 후속 화면 전달 상세는 제거하고, 기본 화면을 파일명 설정, 생성 대상 DDC 파일 목록, 생성 버튼, Editor 이어서 수정 버튼 중심으로 압축한다.
- 신규 사양 확인, 기준 EDID 세트 확인, AI BASE EDID 배정 점수, 패널 타이밍 확인, Frame Path 판정 Tool, EDID Timing 확인, Bandwidth / DSC Checker, CTA VIC 확인, Data Block Composer, Block Builder 입력 정리, Compare 근거 정리, 검토 메모 정리 카드

신규 기획 결정:

- Generation의 1순위 목표는 `기준 모델 기반 전체 EDID 제품군 자동 생성`이다.
- 기존에 논의한 Panel Timing, Bypass/FRC, CTA VIC, QHD 호환 timing, Data Block 구성은 전체 EDID 제품군 생성의 하위 엔진이자 2순위 목표로 둔다.
- `Panel Timing Profile`은 Generation의 필수 입력값으로 둔다.
- Scaler 동작 조건은 별도 사용자 입력으로 두지 않는다. Bypass/FRC는 패널 사양과 EDID Timing 후보에 의해 결정되는 Tool 판정 결과로 둔다.
- Panel Timing 입력과 신규 모델 사양은 Step 1A `생성 재료 준비`에서 처리하고, Base 프로젝트 수동 지정과 BASE DDC 추천은 Step 1B `BASE EDID 배정`에서 처리한다. Step 1 기본 화면에서는 자료별 독립 카드를 반복하지 않고 A/B compact workflow로 보여준다.
- Base EDID는 단일 파일이 아니라 `기준 모델 EDID 세트`로 선택하고, 각 신규 EDID 항목에 대해 `기준 EDID 항목`을 자동 매칭한다.
- 패널 사양서 표를 붙여넣거나 직접 입력해 `Native`, `Panel mode`, `Range`, `TH/TV`, `fDCLK/lane`을 학습한다.
- 유사 모델 EDID는 Timing만 가져오는 것이 아니라 Product ID, Block 구조, HDR, FreeSync/VRR, DSC, CTA VIC, Audio, Compatibility timing까지 포함한 생성 기준본으로 사용한다.
- Co-Pilot은 먼저 Panel/Profile과 Base EDID 전체를 함께 분석한 뒤, `Timing 구성 추천`과 `Data Block 구성 추천`을 분리해서 제안한다.
- Co-Pilot은 먼저 전체 EDID 구성요소별 추천안을 만들고, 사용자는 채택/제외/수정 요청을 대화로 조정한다.
- Timing 추천은 `제품 핵심 Timing`, `패널 비율 호환 Timing`, `QHD/PBP/PC 호환 후보`, `HDMI/Source 호환 CTA VIC`, `확인 필요/제외 후보`로 분류한다.
- Timing 구성은 `Base DTD`, `CTA DTD`, `DisplayID Type I`, `CTA Video Data Block/VIC`, `YCbCr 4:2:0 Capability Map` 같은 실제 EDID 위치와 연결해서 추천한다.
- Data Block 구성은 `Base Block`, `CTA Extension`, `DisplayID`, `HDR Static Metadata`, `FreeSync/AMD VSDB`, `HDMI VRR`, `DSC`, `Audio`, `HF-VSDB`, `Extension Flag`, `Checksum`까지 포함한다.
- 기본 표기는 `Bypass 가능`, `FRC 필요`, `확인 필요`, `제외 권장` 정도로 단순화하고, 세부 근거는 기본으로 열린 `Detail Timing`과 Co-Pilot Chat에서 확인한다. 별도 타이밍 Tool 카드는 두지 않는다.
- 상세 Tool 근거에는 `Bypass`, `Bypass via same-ratio scaling`, `FRC Lock`, `FRC Freerun`, `Review Required`, `Exclude Recommended`를 구분한다.
- 패널 ground rule은 우선 `panel timing min/max range 안이면 frame-sync bypass`, `수평 차이는 line-buffer로 대응 가능`, `패널 native와 같은 H/V 비율 축소는 기본 scaling으로 대응 가능`으로 둔다.

보수 검토 후 보완 우선순위:

1. `생성 재료 준비`에서 사용자가 실제로 무엇을 넣고, AI가 무엇을 추출/확정하는지 더 직관화한다. **1차 반영 완료**
2. Panel Timing + Base EDID + Checklist에서 Timing 후보가 만들어지는 추천 과정을 시각화한다. **1차 반영 완료**
3. Timing 외 EDID 구성 추천을 `유지/수정/제거/확인 필요/재계산` 중심으로 정리하되, Step 3에서는 이를 사양 초안의 설계값과 출처로 보여준다. **재정의 예정**
4. Step 2A `타이밍 추천 검토`와 Step 2B `EDID 구성요소 검토`를 AI 생성 계획의 하위 검토 화면으로 유지하고, Step 3은 그 결과를 바탕으로 AI가 만든 포트/EDID 항목별 사양 초안을 보여준다. **재정의 예정**
5. Co-Pilot Chat이 Step 2에서는 다음 행동 체크리스트를 안내하고, Step 3 이후에는 AI 초안 사양을 조정하는 느낌을 강화한다. **재정의 예정**
6. 초안 세트 생성 이후 Editor / Compare / Output 검증 전달을 단순 링크가 아니라 검증 흐름으로 구체화한다. **1차 반영 완료**
7. `Queue`, `Batch`, `Handoff`, `Variant`, `Family`, `row` 같은 SW/플랫폼 중심 용어를 화면 전면에서는 HW 엔지니어가 익숙한 `확인 필요 항목`, `일괄 적용/수정`, `검증 전달/다음 검증으로 보내기`, `EDID 모드`, `EDID 제품군/세트`, `EDID 항목`으로 정리한다. **1차 반영 완료**
8. 문서와 화면의 영어 단계명/한국어 단계명 정합성을 정리한다.
9. 선택 EDID 항목 기준으로 Step 2 검토 허브, Step 2A 타이밍, Step 2B 구성 근거, Step 3 AI 초안 사양 생성까지 이어지고, Step 4에서는 프로젝트 전체 EDID 초안 생성 실행으로 전환되는 정적 UX 흐름을 만든다. **재정리 완료**
10. Co-Pilot Chat 변경 요청이 AI 초안 사양과 DDC 초안 생성 조건을 어떻게 바꾸는지 전/후 상태로 보여준다. **재정리 완료**
11. 선택 EDID 항목 공통 헤더, 진행 상태 rail, 사양 카드를 정돈해 Step 2~3이 같은 EDID 항목을 보고 있다는 감각을 강화하고, Step 4는 프로젝트 전체 파일 생성으로 전환한다. **재정리 완료**
12. 선택 EDID 항목 전환 시 Step 2~4 요약, Step 2A Timing 결정표, Step 2B EDID 구성 추천 묶음표가 함께 바뀌는 정적 mock 연동을 추가한다. **1차 반영 완료**
13. Step 2A/2B 기본 표는 결정에 필요한 컬럼 위주로 압축하고, 출처/추천 목적/반영 근거는 기본 노출 근거 영역과 Chat에서 확인한다. **재정리 완료**
14. Step 3 AI 초안 사양 생성의 포트 탭, EDID 항목 카드, Block 설계 요약, Chat quick prompt가 선택 EDID 항목별로 바뀌도록 정적 mock 연동을 확장한다. **신규 정의**
15. Step 4는 선택 EDID 항목 연동이 아니라 프로젝트 전체 초안 DDC 파일명 설정, 27개 생성 대상 목록, 생성 실행, Editor 이어서 수정 흐름으로 둔다. **1차 반영 완료**
16. Step 2A Timing 후보 선택 시 Timing 세부 카드와 Detail Timing 표가 후보별로 바뀌도록 정적 mock 연동을 추가한다. **재정리 완료**
17. Step 2 첫 화면은 상위 라벨 `AI 생성 계획`을 유지하되, 본문은 `초안 사양 생성 전 검토 허브`로 정리한다. **재정리 완료**
18. Step 2에서 `전체 EDID 항목 상세보기`, `개발자 검토 필요`, `계획 검토 카드`, `현재 EDID 생성 계획`, `Co-Pilot Chat에서 정할 것`을 제거한다. **재정리 완료**
19. Step 2는 상세 계획표 대신 `생성 대상 EDID`, `T 타이밍 추천 검토`, `E EDID 구성요소 검토` 3개 카드와 각 하위 단계 이동 버튼을 보여준다. **재정리 완료**
20. Step 2 상태 표현은 `검토 허브`, `초안 전 단계`, `2A/2B 검토`, `AI 초안 사양 생성` 중심으로 둔다. **재정리 완료**
21. Step 2 기본 노출 순서를 `AI 생성 계획 요약 -> T/E 하위 검토 이동 -> Chat 체크리스트 예시 -> AI 초안 사양 생성 CTA`로 재정렬한다. **재정리 완료**
22. IA 라벨은 Step 2 `AI 생성 계획`, Step 2A `타이밍 추천 검토`, Step 2B `EDID 구성요소 검토`, Step 3 `AI 초안 사양 생성`, Step 4 `전체 EDID 초안 생성`으로 정리하고, Step 2 본문 산출물은 별도 계획표가 아니라 초안 전 검토 완료 흐름으로 둔다. **재정리 완료**
23. Step 2의 우측 Chat은 사용자가 `이제 뭘 해야 해?`라고 물었을 때 2A/2B 확인 체크리스트와 초안 생성 CTA를 안내한다. **재정리 완료**
24. Step 2A `타이밍 추천 검토`의 기본 화면은 상단 요약 카드 없이 `대표 Timing -> 추천 묶음` 순서의 `Timing 추천 묶음표`로 바로 시작하고, `Timing 세부 내용`과 `Detail Timing`에는 실제 timing 값 예시를 기본 노출한다. 별도 타이밍 Tool 카드는 제거한다. **재정리 완료**
25. Step 2B `EDID 구성요소 검토`의 기본 화면은 상단 요약 카드 없이 EDID 모드별 구성 기준과 7개 컬럼 `EDID 구성 추천 묶음표`로 바로 시작한다. `선택 구성요소 상세 미리보기`와 별도 Tool 카드는 제거한다. **재정리 완료**
26. Step 3 `AI 초안 사양 생성`의 기본 화면을 포트/EDID 항목별 compact 사양 보드, Block 설계 요약, Chat 기반 조정 중심으로 재구성한다. **신규 정의**
27. Step 4 `전체 EDID 초안 생성`의 기본 화면을 Step 3 사양 초안 기반의 파일명 규칙, 생성 대상 DDC 파일 목록, 생성 실행, Editor 이어서 수정 중심으로 재압축한다. **1차 반영 완료**

남은 과제:

- 실제 `.ddc` parsing, Target Spec import, Panel Timing Profile 입력값 연동
- Step 2A/2B에서 EDID 항목 선택 시 Timing/Data Block detail을 실제 import 데이터로 전환
  - 현재는 HDMI1 Normal, HDMI1 PBP(3440), HDMI1 VRR, HDMI1 VRROFF, DP VRR 대표 항목을 정적 mock으로 연동해 Step 2 AI 생성 계획, Step 2A 타이밍 추천 검토, Step 2B 구성요소 검토, Step 3 AI 초안 사양 생성, Step 4 전체 EDID 초안 생성과 Editor/Compare 검토 흐름을 확인할 수 있게 한다.
- 신규 생성 timing의 Pixel Clock, H/V porch/total, byte offset 값을 Tool 계산 결과로 채우기
- Frame Path 판정 Tool의 FRC Lock/FRC Freerun rule을 실제 panel timing과 EDID timing 후보 기준으로 정교화
- Block Builder와 Output 산출물 생성의 실제 byte buffer, 자동 계산, `.ddc`/`.xml`/`.txt` export 연결
- Project 초안 세트, Editor, Compare, Output 간 출처 근거 전달을 실제 데이터 구조로 연결

### Goal 2 - 검토 상태 관리

**목표**

EDID가 Draft, 검증 중, 수정 필요, 승인, 배포 가능 중 어디에 있는지 추적한다.

**현재 상태: 낮은 우선순위, 부분 반영**

상태 배지와 출력 전 점검 개념은 여러 화면에 흩어져 있지만, 별도의 리뷰 워크플로우 화면이나 타임라인은 아직 만들지 않았다. 사용자는 현재 이 기능이 당장 필요한지 확신하지 않았으므로, 새로운 화면으로 확장하기보다 현재 화면의 status wording 수준에서 유지한다. Output에는 `출력 가능 / 확인 필요 / 출력 보류 / 수정 필요` 중심의 최종 정합성 상태와 수정 필요 항목의 수정 경로 안내를 반영한다.

남은 과제:

- 정말 필요한 경우에만 상태 모델과 이력 UI를 설계
- `Review Gate` 같은 표현보다 `검증 전달`, `출력 준비`, `확인 필요` 중심의 HW 업무 표현 사용

### Goal 3 - 일괄 수정 UX

**목표**

여러 DDC에 동일하게 적용되어야 하는 수정 사항을 선택, 적용 전 영향 미리보기, 검증, 적용할 수 있게 한다.

**현재 상태: 진행 중**

`EDID Unified Editor.html`은 `단일 Field 수정`과 `여러 DDC 일괄 수정` 두 핵심 모드로 단순화했다. 별도 검증 근거 섹션은 두지 않고, 여러 DDC 일괄 수정에서는 `일괄 수정 기준`, `적용 전 영향 미리보기`, `적용 전 확인`만 남긴다.

현재 반영된 요소:

- 왼쪽 대상 DDC 선택기
- G93SC 전체 DDC 중 적용 대상 선택
- Base Color Characteristics 색좌표 일괄 변경 예시
- 적용 전 영향 미리보기
- 영향 field/byte를 확인하는 방향
- 단일 Field 수정은 field/byte/checksum 영향을 본문 안에서 확인하고, 여러 DDC 일괄 수정은 `일괄 수정 기준 -> 적용 전 영향 미리보기 -> 적용 전 확인` 순서로 판단

남은 과제:

- Workspace/Compare에서 선택한 DDC를 일괄 수정으로 넘기는 흐름
- 적용 후 Compare/Output 검증 연결
- 색좌표 외 다른 일괄 수정 시나리오 정의

### Goal 4 - Tool 실행 시각화

**목표**

엔지니어가 AI 결과를 신뢰할 수 있도록, Tool 계산의 입력/출력/근거를 명확히 보여준다.

**현재 상태: 진행 중**

`EDID Tool Center.html`은 제품개발 담당자가 EDID 개발 때 자주 확인하는 Timing/BW 계산 Tool을 플랫폼 안에서 실행하는 화면이다. CVT 1.2 Generator와 Timing Calculator는 서로를 강제 호출하는 흐름이 아니라 각각 필요한 순간에 여는 실무 계산기다. Tool Center에는 두 계산기만 남기고, 생성 결정 이력과 자동화 로그는 별도 sheet로 두지 않는다.

Tools 화면에는 사용자가 제공한 학습자료 파일 경로, 설계 중 합의한 프롬프트성 문장, 자동화 실행 로그가 직접 노출되면 안 된다. 내부 기준 자료는 계산 기준으로 반영하되, UI에는 `CVT 1.2 공식 기준`, `Video Timings Calculator 방식 참고`, `계산 결과는 자동 적용하지 않으며 검토 메모로 남김`처럼 사용자가 바로 판단할 수 있는 업무 문구로 표현한다.

현재 반영된 요소:

- AI 말풍선과 Tool 계산 카드의 역할 분리
- 내부 CVT 기준 자료의 계산 성격은 반영하되, 화면에는 파일 경로 대신 `CVT 1.2 공식 기준`으로 표시
- Tom Verbeure Video Timings Calculator의 입력/결과 구조는 참고하되, 화면에는 URL 대신 `Video Timings Calculator 방식 참고`로 표시
- 좌측 계산기 선택: `CVT 1.2 Generator`, `Timing Calculator`
- CVT Variant에 `Custom Timing`을 추가해 H/V blank, front porch, sync width, back porch를 수동 조절하는 방향 정의
- Timing Calculator는 해상도, refresh, bpc, color format, blanking을 compact 입력 폼으로 두고, `CVT / CVT-RB / CVT-RBv2 / CEA-861 / DMT / Custom` 기준을 한 줄 strip으로 요약 비교한 뒤, 선택 기준 상세를 항목/값/단위 compact table과 DP/HDMI 전송 여유 표로 검산하는 구조로 정의
- Timing Calculator의 기본 예시는 `3840x2160@165Hz / 8 bpc / RGB 4:4:4 / Custom Blank H80 V6`로 두고, CEA-861/DMT에 매칭되는 기준이 없으면 빈칸 대신 `해당 기준 없음`으로 표시
- Custom Timing은 기본적으로 H Blank / V Blank만 전면 입력으로 두고, Porch / Sync / Polarity / VIC / DMT ID는 선택 기준 상세 compact table에서 확인
- Tools 상단의 Project / Model / Port / EDID 모드 / Version / 상태 컨텍스트는 제거하고, 각 계산기의 입력/결과/검토 메모 액션만 본문에 둠
- `Timing Calculator로 자동 연결되지 않습니다` 같은 설계 메모성 문구는 UI에 노출하지 않고, `계산 결과는 자동 적용하지 않으며, 필요 시 검토 메모로 남깁니다`로 통일
- Checksum, Block, PID, Timing, Checklist Rule 등의 Tool 카드 표현
- Co-Pilot 공통 탭 `Alerts / Guide / Chat`
- Output에서 Spec Match, Block Count, Timing, VRR Rule, HF-VSDB, File Sync, Checksum, Exporter 결과를 최종 정합성 검토로 통합 표시
- VRR 수정 필요 예시처럼 수정 필요 항목에서 Editor field 위치, Compare 변형군 차이, Generation 구성 기준으로 되돌아가는 수정 경로를 표시
- 최종 정합성 결과 레포트 초안에 Source DDC, 사양서 EDID 항목, Tool 검증 근거, 수정 경로, 확인 필요 항목을 남기는 흐름 반영

남은 과제:

- Tool Center는 `CVT 1.2 Generator`, `Timing Calculator` 두 독립 계산 Tool만 유지하고, 결정 이력/자동화 로그 sheet는 두지 않는다.
- CVT 1.2 Generator의 `Custom Timing` 입력 UX와 Timing Calculator의 BW/전송 여유 검산 UX를 구체화한다.
- 각 화면의 Tool 카드 형식 더 통일
- 패널 타이밍 확인, EDID Timing 확인, Bandwidth/DSC Checker의 입력/출력/source trace 통일
- 실제 데이터 연동 시 Tool provenance 기록
- Output의 최종 정합성 검토를 실제 parser/exporter 결과와 연결하고, 수정 필요 항목 수정 후 부분 재검토와 전체 재검토를 구분

---

## 8. 현재 대표 시나리오

새 화면을 계속 늘리기보다, 아래 시나리오가 전체 화면을 관통하는지 우선 검증한다.

### 8.1 PBP(3440) 누락 EDID 생성

```text
Workspace
  -> 사양서 대비 PBP(3440) 누락 또는 확인 필요 감지
Generation
  -> 기준 DDC와 사양서 값을 바탕으로 Co-Pilot 생성안 제안
Editor
  -> Block Field와 Hex 영향 확인
Compare
  -> PBP 계열 변형과 EDID 항목 차이 확인
Output
  -> 최종 정합성 검토, 수정 필요 항목 경로 확인, .ddc / .xml / .txt / 결과 레포트 준비
```

### 8.2 VRR / VRROFF 차이 검증

```text
Workspace
  -> VRR/VRROFF의 확인 필요 항목 표시
Compare
  -> Product ID, FreeSync/VRR, HDR/DSC, Block count 차이 확인
Co-Pilot
  -> checklist rule 기준으로 의도된 차이와 확인 필요 항목 분류
Output
  -> VRR Rule 최종 정합성 검토, 수정 필요/확인 필요 항목의 수정 위치와 검증 전달 문구 정리
```

### 8.3 색좌표 Project-wide 일괄 수정

```text
Workspace / Compare
  -> 여러 DDC에 동일해야 하는 색좌표 차이 감지
Editor 일괄 수정
  -> Target DDC 선택
  -> Base Color Characteristics 변경 정의
  -> 적용 전 영향 미리보기
  -> 영향 field/byte 확인
Compare / Output
  -> 적용 후 차이 확인, 최종 정합성 재검토, 산출물 준비
```

### 8.4 신규 모델 EDID 제품군 자동 생성

```text
Generation
  -> 생성 목표 설정에서 신규 모델 전체 EDID 항목 범위 확인
  -> Step 1A 생성 재료 준비에서 신규 모델 사양과 Panel Timing Profile 확정
  -> Step 1B BASE EDID 배정에서 기준 모델 EDID 세트로 항목별 BASE EDID 자동 배정
  -> Step 2 AI 생성 계획에서 2A 타이밍 추천 검토와 2B EDID 구성요소 검토로 이동
  -> Step 2A 타이밍 추천 검토에서 Preferred / Max / CTA DTD / DisplayID 후보 확인
  -> Step 2B EDID 구성요소 검토에서 Base / CTA / HDR / VRR / DSC / Checksum 대기 기준 확인
  -> Step 3 AI 초안 사양 생성에서 HDMI1/HDMI2/DP별 EDID 사양서를 compact하게 확인하고 Co-Pilot Chat으로 조정
  -> Step 4 전체 EDID 초안 생성에서 파일명 규칙과 생성 대상 DDC 목록을 확인하고 초안 .ddc 파일 세트 생성
Tools
  -> 필요 시 CVT 1.2 Generator 또는 Timing Calculator를 독립 실행해 timing/BW를 검산
Editor / Compare / Output
  -> 생성된 초안 DDC를 Editor에서 field/byte 수정하고, Compare/Output에서 차이 확인과 산출물 자료 준비
```

판단 기준:

- 단일 EDID가 아니라 전체 EDID 제품군을 생성 대상으로 보여준다.
- Panel Timing Profile은 Step 1A `생성 재료 준비`에서 처리하고, BASE EDID 선택은 Step 1B `BASE EDID 배정`에서 처리한다.
- Panel Timing Profile은 Generate의 첫 재료이며, Timing 전용 독립 기능처럼 보이지 않게 한다.
- Co-Pilot은 추천과 조율을 맡고, Tool은 기준 EDID 세트 parsing, DisplayID/CTA/VIC 파싱, panel range 판정, Frame Path 판정, bandwidth/DSC, checksum 계산을 맡는다.
- Tools 화면의 CVT 1.2 Generator와 Timing Calculator는 Generation 내부 실행 흐름이 아니라 EDID 담당자가 필요할 때 직접 여는 독립 실무 Tool이다.
- 유사 모델의 CTA VIC, QHD 호환 timing, FHD/콘솔/Source 호환 timing은 자동 삭제하지 않고 별도 후보군으로 추천한다.
- 세부 timing은 EDID 항목 선택 시 `Pixel Clock`, `H/V Active`, `H/V Blank`, `FP`, `Sync Width`, `Polarity`, `EDID 반영 위치`를 drawer에서 확인할 수 있어야 한다.
- Data Block 추천은 `Base Block`, `CTA Extension`, `DisplayID`, `HDR/VRR/DSC`, `Audio`, `HF-VSDB`, `Checksum`까지 포함하고, 사용자가 Step 3의 Co-Pilot Chat에서 유지/제거/수정할 수 있어야 한다.
- Step 3은 전체 엑셀 사양서를 그대로 펼치지 않고, 포트/EDID 항목 카드와 Block 설계 요약으로 큰 틀을 보여준다. 세부 row/field는 Chat 질의나 접힘 근거에서 확인한다.
- `확인 필요` 상태는 Step 3의 중심 화면이 아니라 사양 카드 badge, Chat 답변, Step 4/Editor/Compare 검토 근거로 이어지는 보조 상태로 둔다.

---

## 9. 다음 작업 순서

- [x] Step 1 - v2 기준선 복구 및 활성 폴더 정리
- [x] Step 2 - IA 정리: Workspace / Project / Generation / Editor / Compare / Tools / Output / Settings
- [x] Step 3 - Workspace를 EDID Co-Pilot이 있는 프로젝트 런처로 단순화: 새 프로젝트 생성 / 기존 프로젝트 불러오기 / 추가된 프로젝트 선택
- [~] Step 4 - Compare를 여러 DDC EDID 항목 차이 Matrix로 개선
- [~] Step 5 - Editor를 실제 EDID Block Field 수동 편집 surface로 개선
- [~] Step 6 - Editor 내부 일괄 수정과 대상 DDC 선택기 초안 반영
- [~] Step 7 - Generation을 Co-Pilot Driven EDID Generation 흐름으로 개선
- [~] Step 8 - Output을 검증 전달 Gate, 수정 필요 항목 경로, `.ddc`/`.xml`/`.txt`/검증 전달 메모 준비 화면으로 개선
- [~] Step 9 - Co-Pilot 공통 UX를 `Alerts / Guide / Chat`으로 표준화
- [x] Step 10 - Generation에 Panel Timing Profile 입력과 Timing 추천/상세 확인 UX 반영
- [x] Step 11 - Base Model 기반 EDID Family Generation 상세 설계사양서 작성
- [x] Step 12 - Generation 화면을 전체 EDID 제품군 생성 흐름 중심으로 재구성
- [x] Step 13 - Workspace 프로젝트 런처 IA 사양서 작성
- [x] Step 14 - Project Overview IA 사양서 작성
- [x] Step 15 - Project Overview HTML 초안 작성
- [~] Step 16 - 문서와 실제 HTML 상태를 지속 동기화
- [~] Step 17 - 대표 시나리오 기준으로 화면 간 연결성 점검
  - 2차 POC 사용자 관점 리뷰는 `docs/reviews/POC_USER_REVIEW_20260521.md`에 정리했다.

2차 POC 이전에는 실제 데이터 연동보다 먼저 **Workspace 시작점, Generation 초반 대화 데모, 후속 화면별 핵심 근거**를 정적 UX에 반영하는 것이 우선이었다. 2차 POC 이후에는 이 정적 UX가 실제 `.ddc`, spec row, field/byte 위치, checksum/export 결과와 연결되는지 검증하는 단계로 전환한다.

2차 POC 이후 실행 순서:

1. [x] Workspace HTML을 프로젝트 런처로 재구성하고 첫 화면을 `새 프로젝트 생성`, `기존 프로젝트 불러오기`, `추가된 프로젝트 선택`만 남긴다.
2. [x] Workspace의 `새 프로젝트 생성`은 Generation으로, `기존 프로젝트 불러오기`와 `추가된 프로젝트 선택`은 Project로 연결하는 IA로 재정의한다.
3. [x] Project Overview IA 사양서를 작성해 열린 프로젝트의 자료/DDC 현황과 Editor/Compare/Output 진입 역할을 고정한다.
4. [x] Generation Step 1~2에 `사용자 요청 -> Co-Pilot 변경안 -> 적용 전/후 -> Tool 대기` 예시 추가
5. [x] Editor / Compare / Output 상단의 별도 공통 결정 카드 제거, 화면별 본문 근거 중심으로 정리
6. [x] 주요 화면 전면 용어를 `일괄 수정`, `출력 전 검증`, `출력 보류`, `확인 필요`, `EDID 항목`, `EDID 모드` 중심으로 1차 정리
7. [x] Tool Center를 `CVT 1.2 Generator + Timing Calculator` 두 개의 독립 실무 계산 Tool로 정리
8. [x] Defect Knowledge 기반 `과거 결함 사례` 보조 카드를 Generation / Compare / Output의 Co-Pilot 안에 1차 정적 UX로 반영. Workspace에는 노출하지 않는다.
9. [x] Workspace의 이전 프로젝트 자료 상태, `DDC 불러오기 / 사양서 연결 / 기준 세트 선택 / 자료 관리`, 사양서-DDC Matrix, Co-Pilot 추천 카드는 제거
10. [x] Editor를 `단일 Field 수정 / 여러 DDC 일괄 수정` 두 핵심 모드와 `적용 전 확인` 구조로 단순화
11. [x] Workspace를 프로젝트 런처 IA로 재정의하고 `docs/ia/WORKSPACE_IA_SPEC.md` 작성
12. [x] Workspace HTML에서 이전 `Workspace Home / New Project Setup / Active Workspace` 시안을 걷어내고 프로젝트 런처 화면으로 재구성
13. [x] Project Overview HTML 초안을 작성해 Workspace/Generation 이후 열린 프로젝트 홈을 검증
14. [~] 실제 `.ddc` parsing, spec row import, field/byte 위치 추적, checksum/export 결과 연결을 다음 단계 P0로 진행
15. [ ] CVT 1.2 Generator / Timing Calculator 계산 결과를 현재 EDID의 DTD/CTA/DisplayID 반영 위치로 연결
16. [ ] Defect Knowledge 73건의 출처, 기간, 필터, 분류 기준을 접힘 근거로 노출하고 이후 defect case 검색 API를 연결
17. [ ] spec row, DDC 파일명, EDID 항목, field/byte 위치를 화면 간 추적 키로 연결하고 잔여 영어/소프트웨어 중심 용어를 HW/EDID 업무 언어로 정리

UX 정리 진행 상태:

- [x] Workspace UX 재정의: EDID Co-Pilot은 유지하고, `오늘 먼저 볼 항목`, 프로젝트 자료, Spec-DDC Matrix, Tool 계산 근거, Co-Pilot 추천 카드를 제거해 프로젝트 런처로 단순화
- [x] Project Overview IA 정의: 열린 프로젝트의 자료/DDC 현황을 보는 홈을 Workspace와 Editor 사이에 두고, 수정은 Editor, 비교는 Compare, 검증 전달은 Output으로 넘기는 역할 분리를 문서화
- [x] Project Overview HTML 초안 생성: `EDID Project Overview.html`을 추가하고 프로젝트 요약, 프로젝트 자료, DDC 현황, Editor/Compare/Output 다음 작업, Project 맥락 Co-Pilot을 정적 UX로 구성
- [x] Project Overview IA 연결: Workspace의 기존 프로젝트 불러오기와 내 프로젝트 열기를 Project로 전환하고, 주요 화면 좌측 rail에 Project 메뉴를 추가
- [x] Generation 핵심 Step polish: Step 1~4를 기본 동선으로 강조하고, `자료 확인 / 검토 허브 / AI 초안 사양 / 전체 EDID 초안 생성` 중심으로 상태 문구 정리
- [~] Generation Step 1~4 재정리: `생성 자료 확인`을 신규 모델 사양 / 패널 타이밍 / 기준 EDID 세트 상태와 선택/입력 행동을 확인하는 compact Gate로 정리. Step 1A는 `생성 재료 준비`, Step 1B는 `BASE EDID 배정` 보조 흐름으로 낮추고, Step 2는 `AI 생성 계획` 라벨 아래 2A/2B 검토 허브와 Chat 체크리스트, `AI 초안 사양 생성으로 진행` CTA만 남기는 방향으로 재정리했다. Step 2A는 `대표 Timing -> 추천 묶음` 순서와 열린 `Detail Timing`, Step 2B는 열린 구성 기준/근거와 Chat 기반 변경 확인을 반영했다. Step 3/4는 각각 AI 초안 사양과 전체 EDID 초안 생성으로 둔다.
- [x] Output UX polish: 상단 프로젝트/모델/포트/버전/상태 selector와 별도 설명형 헤더를 제거하고, 좌측을 긴 DDC 파일 트리 대신 넓은 `프로젝트 / 출력 자료 상태 / 검색형 DDC 콤보박스 / 상태 filter`로 재구성했다. 파일명은 Product ID를 빼고 `LS49G93_H1_PBP3440-1.ddc`처럼 출력 revision을 붙이는 규칙으로 정리했다. 중앙은 `자동화 검토`로 바로 시작하며, 자동화 검토 안에서 `자동 검토 실행`, 수동 수정 필요, Co-Pilot 수정 가능, 확인 필요, 출력 가능 항목을 분리한다. 출력 자료 생성은 `전체 출력 자료 생성`이 주 동작이고, 선택 DDC 영역에는 `선택 DDC 출력` 버튼을 고정 노출하되 출력 가능 상태에서만 활성화한다. `기준 DDC와 비교`는 확인 필요/비교 필요 상태에서만 노출하고, `Release Note`는 별도 기준/작성 목적 설명 없이 실제 EDID 항목의 변경 전/후 값, 변경 사유, 검증 근거, 상태를 담는 프로젝트 변경 이력 표로 둔다. Release Note는 `.xlsx` 형식의 `Release Note Excel 출력` 버튼으로 별도 출력할 수 있다.
- [x] Editor / Compare UX polish: Editor는 상단 프로젝트/모델/포트/버전/상태 정보와 전역 `DDC 불러오기`, `적용 전 영향 확인 완료` 버튼을 제거하고 `단일 Field 수정 / 여러 DDC 일괄 수정` 두 모드를 중앙의 주 선택지로 정리했다. 왼쪽 패널은 단일 모드에서 프로젝트 DDC 세트와 선택 DDC Field 구조를 분리 표시하고, 일괄 수정 모드에서는 대상 DDC 선택만 담당한다. 여러 DDC 일괄 수정은 `일괄 수정 기준`, `적용 전 영향 미리보기`, `적용 전 확인`만 남긴다. Compare는 상단 프로젝트/모델/포트/버전/상태 정보와 전역 Tool/Output 버튼을 제거하고, 화면 전면 용어를 `DDC 항목 차이 비교`, `확인 필요 항목`, `비교 기준`, `Co-Pilot 해석 기준` 중심으로 정리했다.
- [x] Tools UX polish: CVT 1.2 Generator와 Timing Calculator를 실무 계산기로 정리하고, 상단 프로젝트 컨텍스트와 학습자료 경로/프롬프트성 문구를 제거했다. 계산 결과는 자동 적용하지 않고 `계산 결과 복사`, `검토 메모에 추가`, `입력값 초기화` 흐름으로만 다룬다. Timing Calculator는 compact 입력 폼, 한 줄 기준 선택 strip, 선택 기준 상세 table, DP 1.2/1.4/2.1 및 HDMI 2.1/2.0 전송 여유 표와 실무 Chat 예시로 압축했다.

---

## 10. 용어 원칙

피해야 할 표현과 선호 표현:

| 피하기 | 선호 |
|---|---|
| Review Gate | 검증 전달 / 출력 준비 / 확인 필요 |
| Review package | 검증 전달 자료 |
| Automation Queue | 자동 대조 필요 항목 |
| Queue / Review Queue | 확인 필요 항목 / 검토 필요 항목 / 확인 목록 |
| Batch | 일괄 적용 / 일괄 수정 / 여러 DDC 일괄 처리 |
| Handoff | 검증 전달 / 다음 검증으로 보내기 / 전달 데이터 |
| Variant | EDID 모드 / EDID 항목 종류 |
| Row / rows | EDID 항목 / EDID 항목별 |
| Family | EDID 제품군 / EDID 세트 |
| Target Spec | 신규 모델 사양 |
| Base EDID Family | 기준 EDID 세트 |
| Feature Payload | HDR/VRR/DSC 구성 |
| Policy | 기준 / 적용 기준 / 구성 기준 |
| Source label | 출처 표기 |
| Fallback | 대체 후보 |
| Coverage | 사양서 대비 DDC 생성 현황 |
| Generate Missing | 누락 DDC 생성 |
| Validate Selected | 선택 DDC 검증 |
| Prepare Review | 검증 전달 준비 |
| Sync Needed | 사양서-파일 대조 필요 |
| Propagation Source | 파생 EDID 기준본 |
| Timing Wizard | Panel 기반 Timing 추천 / Timing 추천 |
| Timing Details | Timing 상세 / Timing 근거 |
| Auto Decide | 추천 / 채택 후보 / 확인 필요 |

---

## 11. 작업 원칙

- 새 화면이나 큰 기능을 만들기 전 `docs/workflow-discovery.md`의 11문 체크리스트를 확인한다.
- 화면 전면 라벨과 버튼명은 HW 엔지니어 실무 용어를 우선한다. `Queue`, `Batch`, `Handoff`, `Variant`, `Family`, `row`, `payload`, `policy` 같은 SW/플랫폼 용어는 내부 설계 용어로만 제한하고, UI에는 `확인 필요 항목`, `일괄 적용/수정`, `검증 전달`, `EDID 모드`, `EDID 제품군/세트`, `EDID 항목`, `HDR/VRR/DSC 구성`, `기준` 계열 표현을 쓴다.
- 실제 G93SC 샘플을 바탕으로 하되, 특정 한 케이스에만 과적합되지 않도록 대표 시나리오를 3개 이상 유지한다.
- HTML 수정 전에는 백업을 남긴다.
- 한글 인코딩이 깨지지 않도록 UTF-8 기준으로 다룬다.
- 작업 결과로 현재 상태가 바뀌면 이 문서를 직접 갱신한다.

