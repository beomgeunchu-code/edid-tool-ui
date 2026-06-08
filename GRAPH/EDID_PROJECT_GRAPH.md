# EDID Project Graph Specification

Last updated: 2026-06-08

This document defines the core business-object graph for the EDID automation platform. It is a porting reference for implementation work: which business nodes, relationships, automation states, screen projections, and transfer data must survive when the static UX in `edid-platform-flow-v2` is moved into an implementation project.

UX projection source scope:

| Source | Role in this graph |
|---|---|
| `edid-platform-flow-v2/EDID Workspace Board.html` | Project launcher projection |
| `edid-platform-flow-v2/EDID Project Overview.html` | Project status, source set, DDC status, and module entry projection |
| `edid-platform-flow-v2/EDID Generation Wizard v2.html` | Generation planning and draft DDC projection |
| `edid-platform-flow-v2/EDID Unified Editor.html` | Field edit and bulk edit projection |
| `edid-platform-flow-v2/EDID Matrix Compare.html` | Multi-DDC comparison projection |
| `edid-platform-flow-v2/EDID Tool Center.html` | Tool execution and evidence projection |
| `edid-platform-flow-v2/EDID Output Center.html` | Output gate and validation package projection |

References:

- [Mermaid Flowchart](https://mermaid.js.org/syntax/flowchart.html)
- [Mermaid ER Diagram](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)
- [Mermaid State Diagram](https://mermaid.js.org/syntax/stateDiagram.html)

## 1. Graph 작성 원칙

### 1.1 Automation-first graph

이 graph는 "사용자가 폼을 채우는 화면"이 아니라 "자료가 들어오면 플랫폼이 분석하고, Tool이 근거를 만들고, 사용자가 승인한 결과가 다음 화면으로 전달되는 자동화 흐름"을 기준으로 작성한다.

기본 흐름:

```text
자료 연결 -> Co-Pilot 분석/추천 -> Tool 계산/검증 -> 사용자 결정 -> 편집/비교/출력으로 전달
```

모든 화면은 아래 질문에 답해야 한다.

| 확인 질문 | 의미 |
|---|---|
| 어떤 업무 Node를 보여주는가? | Project, Source, EDID 항목, DDC, Field, Tool 근거, 사용자 결정 등 |
| 어떤 Edge를 만들거나 갱신하는가? | recommends, validates, confirms, edits, compares, exports 등 |
| 다음 화면으로 무엇을 넘기는가? | EDID 항목, 기준 DDC, 확인 필요 field/byte, Tool 근거, 사용자 결정 등 |
| 자동화 상태가 어디까지 진행됐는가? | 자료 없음, 분석 중, 후보 생성, Tool 근거 대기, 사용자 결정 대기, 전달 가능 등 |

### 1.2 AI / Tool / User 책임 분리

| 주체 | 허용 역할 | 금지 역할 |
|---|---|---|
| EDID Co-Pilot | 자료 해석, 후보 추출, 추천, 확인 필요 항목 focus, 다음 작업 안내 | Timing 확정, byte 직접 적용, checksum 확정, 출력 승인 |
| Tool Runner | Timing, Bandwidth, Frame Path, Block, Rule, Field, Checksum, Export 계산/검증 | 업무 판단 승인, 예외 승인, 대화형 추천 |
| User | 채택, 보류, 제외, 예외 처리, 최종 출력 승인 | Tool 계산 결과를 생성한 주체로 표시 |

Timing, byte range, checksum은 Co-Pilot 단독 확정 Edge를 가지면 안 된다. Co-Pilot은 설명할 수 있고, Tool은 계산할 수 있으며, User가 승인한다.

### 1.3 예시 데이터 일반화 원칙

`PBP(3440)`, `VRR`, `VRROFF`, `27개` 같은 값은 특정 프로젝트의 예시 row로만 사용한다. Core graph에는 아래처럼 일반화된 Node 또는 속성으로 표현한다.

| 예시 표현 | Graph 표현 |
|---|---|
| PBP(3440) | EDID 항목 후보의 모드/해상도 속성 |
| VRR / VRROFF | Interface Capability 또는 EDID 항목 variation |
| 27개 | 후보 count 또는 필터 결과 count |
| HDMI / DP | Port 또는 Interface Capability 속성 |

### 1.4 화면 용어와 구현 Key 분리

화면 전면에는 업무 용어를 우선한다.

- EDID 항목
- 기준 DDC
- Tool 근거
- 사용자 결정
- 확인 필요
- 검증 전달
- 출력 자료
- 일괄 수정
- 영향 미리보기

구현 식별자는 화면의 주 설명이 아니라 구현 Key 매핑에서 관리한다. 단, Field 위치, Byte 영향 범위, Checksum 상태는 HW/EDID 담당자가 승인해야 하는 근거이므로 화면의 세부 근거 영역에 노출될 수 있다.

## 2. 전체 Automation Graph

```mermaid
flowchart LR
  subgraph "Project Entry"
    Workspace["Workspace Board"]
    Project["Project"]
    ProjectList["Project List"]
  end

  subgraph "Source Layer"
    SourceSet["Project Source Set"]
    NewSpec["New Model Spec"]
    SpecRow["Spec Row"]
    PanelTiming["Panel Timing Profile"]
    InterfaceCap["Interface Capability"]
    BaseSet["Base EDID Set"]
    Checklist["Checklist Rule"]
  end

  subgraph "Review Support"
    DefectKnowledge["Defect Knowledge"]
  end

  subgraph "Automation Actors"
    Copilot["EDID Co-Pilot"]
    ToolRunner["Tool Runner"]
    User["User"]
  end

  subgraph "EDID Work Objects"
    ProductFamily["EDID Product Family"]
    ItemCandidate["EDID Item Candidate"]
    EdidItem["EDID Item"]
    DdcFile["DDC File"]
    EdidBlock["EDID Block"]
    Field["EDID Field"]
    ByteRange["Byte Range"]
    FieldEncoding["Field Encoding Profile"]
    ToolInput["Tool Input Profile"]
    ToolEvidence["Tool Evidence"]
    UserDecision["User Decision"]
    OutputGate["Output Gate"]
    OutputPackage["Output Package"]
  end

  subgraph "UI State"
    SearchFilter["Search / Filter State"]
    DdcSelection["DDC Selection"]
    PlatformSetting["Platform Setting"]
  end

  Workspace -->|"creates"| Project
  Workspace -->|"opens"| Project
  Workspace -->|"focuses"| ProjectList
  Project -->|"has"| SourceSet
  SourceSet -->|"contains"| NewSpec
  SourceSet -->|"contains"| PanelTiming
  SourceSet -->|"contains"| BaseSet
  SourceSet -->|"contains"| Checklist
  NewSpec -->|"contains"| SpecRow

  Copilot -->|"extracts"| SpecRow
  Copilot -->|"recommends"| ItemCandidate
  ToolRunner -->|"validates"| PanelTiming
  ToolRunner -->|"validates"| InterfaceCap
  ToolRunner -->|"calculates"| ToolEvidence
  DefectKnowledge -->|"flags"| OutputGate

  ProductFamily -->|"contains"| ItemCandidate
  ItemCandidate -->|"confirms into"| EdidItem
  EdidItem -->|"contains"| DdcFile
  DdcFile -->|"contains"| EdidBlock
  EdidBlock -->|"contains"| Field
  Field -->|"maps"| ByteRange
  Field -->|"uses"| FieldEncoding
  ToolInput -->|"creates"| ToolEvidence
  ToolEvidence -->|"supports"| UserDecision
  UserDecision -->|"gates"| OutputGate
  OutputGate -->|"exports"| OutputPackage

  SearchFilter -->|"focuses"| DdcSelection
  DdcSelection -->|"selects"| DdcFile
  PlatformSetting -->|"configures"| ToolRunner
```

Core automation state:

```mermaid
stateDiagram-v2
  [*] --> NoProject: 프로젝트 없음
  NoProject --> ProjectReady: 프로젝트 생성 또는 열기
  ProjectReady --> SourceAttached: 사양서/Panel Timing/기준 EDID 연결
  SourceAttached --> CopilotAnalyzing: Co-Pilot 분석
  CopilotAnalyzing --> CandidateReady: EDID 항목 후보 생성
  CandidateReady --> ToolEvidencePending: Tool 근거 대기
  ToolEvidencePending --> UserDecisionPending: Tool 근거 표시
  UserDecisionPending --> Confirmed: 사용자 채택
  UserDecisionPending --> Held: 사용자 보류
  UserDecisionPending --> Rejected: 사용자 제외
  UserDecisionPending --> ExceptionMarked: 예외 처리
  Confirmed --> DraftGenerated: 초안 DDC 생성
  DraftGenerated --> EditorReady: Editor 전달 가능
  EditorReady --> OutputReview: 출력 전 검토
  OutputReview --> OutputReady: 출력 가능
  OutputReview --> ReturnToEditor: 수정 필요
  ReturnToEditor --> EditorReady: 수정 후 재검토
  OutputReady --> [*]
```

## 3. Core Node Catalog

### 3.1 Responsibility Model

| Graph ID | Node | Type | 핵심 역할 | 금지 역할 |
|---|---|---|---|---|
| ACT_USER | User | Actor | 채택, 보류, 제외, 예외 처리, 최종 출력 승인 | Tool 계산 결과 조작 |
| ACT_COPILOT | EDID Co-Pilot | Actor/Automation | 자료 해석, 후보 추천, 확인 필요 항목 focus, 설명 | Timing/byte/checksum/output 확정 |
| ACT_TOOL_RUNNER | Tool Runner | Actor/Automation | Timing, Bandwidth, Frame Path, Block, Rule, Field, Checksum, Export 계산/검증 | 업무 판단 승인, 예외 승인 |

### 3.2 Core Business Nodes

| Graph ID | 업무 Node | Type | 생성/갱신 주체 | 핵심 역할 | Source |
|---|---|---|---|---|---|
| PRJ_PROJECT | Project | Project | Workspace/User | EDID 업무 단위 | Workspace, Project |
| PRJ_PROJECT_LIST | Project List | Project | System/User | 최근 프로젝트, 추가된 프로젝트, 검색 결과 프로젝트 묶음 | Workspace |
| PRJ_SOURCE_SET | Project Source Set | Project | Project/User | 사양서, 기준 EDID, 체크리스트 묶음 | Project, Generation |
| SRC_NEW_MODEL_SPEC | New Model Spec | Source | User/Co-Pilot | 신규 제품 사양 원천 | Generation |
| SRC_SPEC_ROW | Spec Row | Source | Co-Pilot/Parser | 사양서 row 단위 근거 | Generation |
| SRC_PANEL_TIMING_PROFILE | Panel Timing Profile | Source | User/Tool | Panel Timing 입력/검증 원천 | Generation, Tool Center |
| SRC_INTERFACE_CAPABILITY | Interface Capability | Source | Co-Pilot/Tool | Port, lane, bandwidth, HDR, 가변 주사율, 압축 등 인터페이스 능력 | Generation |
| SRC_BASE_EDID_SET | Base EDID Set | Source | User/Parser | 기준 DDC/기존 EDID 묶음 | Project, Generation |
| SRC_CHECKLIST_RULE | Checklist Rule | Source | User/Tool | 검토 기준, 필수 항목, 금지 조합 | Generation, Compare, Output |
| EDID_PRODUCT_FAMILY | EDID Product Family | EDID Structure | Generation/User | Port/Mode/Variation 전체 EDID 세트 | Generation |
| EDID_ITEM_CANDIDATE | EDID Item Candidate | EDID Structure | Co-Pilot/Tool | 생성 후보 row | Generation |
| EDID_ITEM | EDID Item | EDID Structure | User Decision | 확정된 EDID 생성 단위 | Generation, Editor, Compare, Output |
| DDC_FILE | DDC File | EDID Structure | Source/Generation/Editor | 기준 DDC, 초안 DDC, 수정본 DDC | Project, Editor, Compare, Output |
| EDID_BLOCK | EDID Block | EDID Structure | Parser/Tool | Base/CTA/DisplayID 등 block 단위 | Editor, Compare |
| EDID_FIELD | EDID Field | EDID Structure | Parser/Tool/User | 수정/검토 가능한 field 단위 | Editor, Compare, Output |
| BYTE_RANGE | Byte Range | EDID Structure | Tool | 실제 byte 영향 범위 | Editor, Tool Center, Output |
| FIELD_ENCODING_PROFILE | Field Encoding Profile | EDID Structure | Parser/Tool | Product ID, Range Limit, HF-VSDB, DSC, Color 등 field type별 encode/decode 규칙 | Editor |
| TE_TOOL_INPUT_PROFILE | Tool Input Profile | Tool Evidence | User/Tool Runner | 해상도, refresh, bpc, color format, blanking, link 조건 등 Tool 입력 묶음 | Tool Center |
| TE_TOOL_EVIDENCE | Tool Evidence | Tool Evidence | Tool Runner | Timing, Bandwidth, Frame Path, Block, Rule, Checksum, Export 근거 | Generation, Editor, Compare, Output |
| REV_USER_DECISION | User Decision | Review/Decision | User | 채택, 보류, 제외, 예외 처리 | Generation, Editor, Compare, Output |
| ECO_OUTPUT_GATE | Output Gate | Output | Tool/User | 출력 전 자동 검토 gate | Output |
| ECO_OUTPUT_PACKAGE | Output Package | Output | Output/User | DDC/XML/TXT/Release Note/검증 메모 묶음 | Output |

### 3.3 Support Nodes

| Graph ID | Node | Type | 핵심 역할 | Source |
|---|---|---|---|---|
| UI_PLATFORM_SETTING | Platform Setting | UI State | Tool 기준, export 옵션, 표시 단위, 사용자 preference | Settings |
| UI_SEARCH_FILTER_STATE | Search / Filter State | UI State | 검색어, filter, visible set, empty result, selected result | Workspace, Project, Generation, Editor, Compare, Output |
| UI_DDC_SELECTION | DDC Selection | UI State | 현재 선택 DDC와 선택 EDID 항목 context | Project, Editor, Compare, Output |
| REV_DECISION_HISTORY | Decision History | Review Support | 승인된 결정과 예외 처리의 추적 기록 | Generation, Editor, Output |
| REV_COPILOT_DRAFT_MEMO | Co-Pilot Draft Memo | Review Support | Release Note, 검증 메모, 확인 목록에 반영 전인 초안 문구 | Generation, Compare, Output |
| SRC_DEFECT_KNOWLEDGE | Defect Knowledge | Review Support | PLM/시장불량/SQA 이력 기반 보조 검토 근거 | Generation, Compare, Output |

Core structural ER view:

```mermaid
erDiagram
  PROJECT ||--o{ PROJECT_SOURCE_SET : has
  PROJECT_SOURCE_SET ||--o{ NEW_MODEL_SPEC : contains
  PROJECT_SOURCE_SET ||--o{ PANEL_TIMING_PROFILE : contains
  PROJECT_SOURCE_SET ||--o{ BASE_EDID_SET : contains
  PROJECT_SOURCE_SET ||--o{ CHECKLIST_RULE : contains
  NEW_MODEL_SPEC ||--o{ SPEC_ROW : contains
  SPEC_ROW ||--o{ EDID_ITEM_CANDIDATE : yields
  BASE_EDID_SET ||--o{ DDC_FILE : contains
  EDID_ITEM_CANDIDATE ||--o{ EDID_ITEM : materializes
  EDID_ITEM ||--o{ DDC_FILE : contains
  DDC_FILE ||--o{ EDID_BLOCK : contains
  EDID_BLOCK ||--o{ EDID_FIELD : contains
  EDID_FIELD ||--o{ BYTE_RANGE : maps
  EDID_FIELD ||--o{ FIELD_ENCODING_PROFILE : uses
  TOOL_INPUT_PROFILE ||--o{ TOOL_EVIDENCE : creates
  TOOL_EVIDENCE ||--o{ USER_DECISION : supports
  USER_DECISION ||--o{ OUTPUT_GATE : gates
  OUTPUT_GATE ||--o{ OUTPUT_PACKAGE : exports
  DEFECT_KNOWLEDGE ||--o{ OUTPUT_GATE : flags
```

## 4. Edge Catalog

| Edge | From | To | Actor | Meaning | UI / Graph rule |
|---|---|---|---|---|---|
| `opens` | User/System | Project, Screen Context, Settings | User/System | 프로젝트, 화면, 설정 panel을 연다 | projectId, ddcFileId, fieldPath context를 잃지 않는다 |
| `creates` | User/System/Tool | Project, Generation Plan, Draft DDC, Output Package | User/System/Tool | 새 업무 객체를 만든다 | 생성 직후 status와 source trace를 남긴다 |
| `contains` | Source Set, DDC File, EDID Block, Output Package | Source, Block, Field, Artifact | System/Parser | 구조적 포함 관계 | 반복 가능한 구조로 표현한다 |
| `maps` | EDID Field | Byte Range | Tool Runner | field와 byte 위치가 연결된다 | Editor/Compare/Output 근거 영역에 표시한다 |
| `extracts` | EDID Co-Pilot/Parser | Spec Row, Model Brief | EDID Co-Pilot/Parser | 입력 자료에서 후보 정보를 추출한다 | 추출 실패 시 사용자 직접 확인 상태로 둔다 |
| `recommends` | EDID Co-Pilot | EDID Item Candidate, Generation Plan | EDID Co-Pilot | 후보/계획을 추천한다 | 추천은 승인 아님 |
| `validates` | Tool Runner | Timing, Block, Rule, Checksum, Export | Tool Runner | 계산/규칙 검증을 수행한다 | 결과는 pass/warn/fail/pending으로 표시한다 |
| `calculates` | Tool Runner | Byte Range, Checksum, Bandwidth, Transport Margin | Tool Runner | 수치/byte/checksum 계산을 수행한다 | Co-Pilot 단독 계산 Edge 금지 |
| `confirms` | User | User Decision | User | 추천/근거를 채택한다 | 다음 단계 또는 적용 Action의 활성 조건 |
| `edits` | User/Editor | EDID Field, DDC File | User/Editor | field 또는 여러 DDC를 수정한다 | 적용 전 Preview와 적용 후 재검증 필요 |
| `previews_impact` | Tool Runner | Change Preview | Tool Runner | 수정 영향 범위를 계산한다 | 일괄 수정 전 필수 |
| `compares` | Compare | Compare Matrix, Diff Finding | Tool/Compare | 여러 DDC field 차이를 비교한다 | spec-aware 차이와 단순 byte diff를 구분 |
| `gates` | Output Gate | Output Package | Tool/User | 출력 가능 여부를 판단한다 | 수정 필요 시 Editor로 돌아간다 |
| `exports` | Output | Output Package | Output/Tool | 산출물 묶음을 만든다 | Export Evidence와 사용자 승인 필요 |
| `returns_to` | Output/Compare | Editor/Generation | User/System | 수정 필요 경로로 되돌아간다 | 전달 Node를 잃으면 안 된다 |

Edge guardrails:

| Rule | Allowed | Not allowed |
|---|---|---|
| Co-Pilot recommendation | `extracts`, `recommends` | `confirms`, `calculates checksum`, `writes byte`, `finalizes output` |
| Tool evidence | `validates`, `calculates`, `previews_impact` | `approves exception`, `decides business intent` |
| User decision | `confirms`, `edits`, `returns_to` | `fabricates Tool result` |

## 5. 화면별 Graph Projection

### 5.1 Workspace Board

Source: `edid-platform-flow-v2/EDID Workspace Board.html`

| 항목 | Projection |
|---|---|
| 화면 역할 | 새 프로젝트 생성, 기존 프로젝트 불러오기, 추가된 프로젝트 선택 |
| 만드는 Node | Project, Project List, Search / Filter State |
| 갱신하는 Edge / State | `creates` Project draft, `opens` Project, Project List focus |
| 다음 화면 전달 데이터 | 새 프로젝트는 Generation entry context, 기존/추가 프로젝트는 Project Overview context |

### 5.2 Project Overview

Source: `edid-platform-flow-v2/EDID Project Overview.html`

| 항목 | Projection |
|---|---|
| 화면 역할 | 열린 프로젝트의 자료, 기준 EDID 세트, DDC 현황, 후속 모듈 진입점 표시 |
| 만드는 Node | Project Source Set status, DDC File status, Review Status summary |
| 갱신하는 Edge / State | Project `contains` source/DDC status, DDC Selection update, module entry context ready |
| 다음 화면 전달 데이터 | Editor: selected DDC/field status, Compare: DDC set/base set, Output: review status/DDC set, Generation: source context |

### 5.3 Generation Wizard v2

Source: `edid-platform-flow-v2/EDID Generation Wizard v2.html`

| 항목 | Projection |
|---|---|
| 화면 역할 | 신규 모델 자료에서 EDID 제품군 생성 계획과 초안 DDC를 만든다 |
| 만드는 Node | Spec Row, EDID Item Candidate, Generation Plan, Tool Evidence, Draft DDC |
| 갱신하는 Edge / State | Co-Pilot `extracts/recommends`, Tool `validates/calculates`, User `confirms`, Generation `creates` Draft DDC |
| 다음 화면 전달 데이터 | Draft DDC set, EDID item list, field/byte 확인 후보, Tool Evidence, unresolved review status |

### 5.4 Unified Editor

Source: `edid-platform-flow-v2/EDID Unified Editor.html`

| 항목 | Projection |
|---|---|
| 화면 역할 | 단일 Field 수정과 여러 DDC 일괄 수정의 적용 전 영향을 확인한다 |
| 만드는 Node | Field Edit, Batch Edit Request, Impact Preview, Checksum Evidence |
| 갱신하는 Edge / State | User `edits`, Tool `maps/calculates/previews_impact`, User `confirms` edit decision |
| 다음 화면 전달 데이터 | updated DDC candidate, fieldPath, byteRange, checksum status, change preview, validation memo candidate |

### 5.5 Matrix Compare

Source: `edid-platform-flow-v2/EDID Matrix Compare.html`

| 항목 | Projection |
|---|---|
| 화면 역할 | 여러 DDC의 EDID 항목 차이를 비교하고 의도된 차이와 확인 필요 차이를 분류한다 |
| 만드는 Node | Compare Matrix, Diff Finding, Review Status update |
| 갱신하는 Edge / State | Compare `compares`, Tool `validates`, Co-Pilot recommends focus target, User confirms exception/memo route |
| 다음 화면 전달 데이터 | diffFindingId, affected DDC, fieldPath, rule/checksum evidence, Output Gate input 또는 Editor route |

### 5.6 Tool Center

Source: `edid-platform-flow-v2/EDID Tool Center.html`

| 항목 | Projection |
|---|---|
| 화면 역할 | CVT 1.2 Generator와 Timing Calculator를 독립 실행해 계산 근거를 만든다 |
| 만드는 Node | Tool Input Profile, Tool Evidence, Timing/Frame Path/Bandwidth/Transport Margin result |
| 갱신하는 Edge / State | Tool Input Profile configures Tool Run, Tool Runner `calculates/validates`, Tool Evidence supports User Decision |
| 다음 화면 전달 데이터 | toolRunId, 입력 snapshot, result values, pass/warn/fail/pending status, related field/byte reference |

### 5.7 Output Center

Source: `edid-platform-flow-v2/EDID Output Center.html`

| 항목 | Projection |
|---|---|
| 화면 역할 | 출력 전 자동 검토, 수정 필요 경로, 산출물 묶음, 검증 전달 메모를 닫는다 |
| 만드는 Node | Output Gate, Export Evidence, Output Package, Release Note, Validation Memo |
| 갱신하는 Edge / State | Output Gate `gates`, Tool `validates`, Output `exports`, Output `returns_to` Editor/Compare when blocked |
| 다음 화면 전달 데이터 | outputPackageId, generated artifacts, release note, validation memo, blocked field route |

## 6. 업무 용어 <-> 구현 Key 매핑

Implementation keys are supporting identifiers. They should not become the main screen language. Use them in implementation specs, telemetry, handoff payloads, and debug views.

| 화면/업무 용어 | 구현 Key | 사용 위치 | 비고 |
|---|---|---|---|
| 프로젝트 | `projectId` | 모든 화면 context | 업무 단위 식별 |
| 선택 DDC | `selectedDdcFileId` | Project, Editor, Compare, Output | 현재 작업 대상 DDC |
| 검색/필터 상태 | `filterStateId` | Workspace, Project, Generation, Editor, Compare, Output | query, active filter, visible set, empty result |
| EDID 항목 후보 / EDID 항목 | `edidItemId` | Generation, Editor, Compare, Output | 후보와 확정 항목 모두 같은 식별 체계를 쓰되 status로 구분 |
| DDC 파일 / 기준 DDC / 초안 DDC | `ddcFileId` | Project, Generation, Editor, Compare, Output | 기준/초안/수정본 상태를 별도 속성으로 구분 |
| Field 위치 | `fieldPath` | Editor, Compare, Output | 화면 근거 영역에 노출 가능 |
| Field encoding profile | `fieldEncodingProfileId` | Editor | field type별 byte packing, validation, checksum 영향 규칙 |
| Byte 영향 범위 | `byteRange` | Editor, Tool Center, Output | HW/EDID 승인 근거이므로 노출 가능 |
| Tool 실행 근거 | `toolRunId` | Tool Center, Generation, Editor, Output | Tool 결과 추적 |
| Tool 입력 묶음 | `toolInputProfileId` | Tool Center | Tool Evidence 생성 시 입력 snapshot으로 보관 |
| 사용자 결정 | `decisionId` | Generation, Editor, Compare, Output | 채택/보류/제외/예외 처리 |
| 확인 상태 | `reviewStatus` | All major screens | 출력 가능/확인 필요/수정 필요/출력 보류 |
| Checksum 상태 | `checksumStatus` | Editor, Output | pending/pass/warn/fail |
| 출력 패키지 | `outputPackageId` | Output | 산출물 묶음 식별 |
| 변경 미리보기 | `changePreviewId` | Editor | 일괄 수정 적용 전 영향 |
| 비교 차이 | `diffFindingId` | Compare, Output | field/spec-aware 차이 항목 |
| Co-Pilot 초안 메모 | `copilotDraftMemoId` | Generation, Compare, Output | 사용자 승인 전 Release Note/검증 메모 초안 |
| 결함/검토 지식 | `knowledgeRefId` | Generation, Compare, Output | PLM/SQA/시장불량 참조. Project Source Set 기본 자료로 취급하지 않음 |

## 7. Current UX Action Graph

### 7.1 해석 기준

현재 `edid-platform-flow-v2`의 HTML은 정적 UX 산출물이다. 따라서 버튼이 화면에 있다는 사실은 기능 구현 완료를 의미하지 않는다. 모든 버튼, 링크, 탭, 필터, 입력, quick prompt는 구현 시 Action Contract로 정규화되어야 한다.

Action Graph의 최소 단위:

| 단위 | 설명 |
|---|---|
| Trigger | 사용자가 누른 버튼, 링크, 탭, 필터, row action, quick prompt |
| Target Node | 해당 Action이 대상으로 삼는 업무 Node |
| Edge | Action이 생성하거나 갱신하는 관계 |
| State Change | 자료/분석/Tool/User 결정 상태 변화 |
| Enable Condition | 해당 Action을 활성화할 수 있는 최소 조건 |
| UI Projection | 화면에서 실제로 바뀌어야 하는 영역 |
| Transfer Data | 다음 화면 또는 다음 Action으로 넘길 데이터 |

Co-Pilot quick prompt의 결과 타입:

| Result Type | 사용 조건 | 반영 규칙 |
|---|---|---|
| `Copilot Summary` | 자동 검토 결과 요약, Tool 근거 요약 | 화면 설명만 갱신하고 업무 상태를 확정하지 않는다 |
| `Copilot Filter Intent` | 확인 필요 DDC만 보기, 수정 필요 항목만 보기 | Search / Filter State를 갱신하고 visible set을 바꾼다 |
| `Copilot Draft Memo` | Release Note 초안, 검증 전달 메모 초안 | User Decision 전까지 Release Note/Output Package에 기록하지 않는다 |
| `Copilot Suggested Route` | 수정 위치 안내, 기준 DDC 비교 안내 | route target만 제안하고 이동은 User action으로 수행한다 |

### 7.2 Action Contract Graph

```mermaid
flowchart LR
  UIAction["Static UX Control"]
  ActionContract["Action Contract"]
  TargetNode["Target Business Node"]
  EdgeChange["Edge Create or Update"]
  StateChange["Automation State Change"]
  EnableCondition["Enable Condition"]
  ToolDependency["Tool Dependency"]
  UserDecision["User Decision"]
  ScreenProjection["Screen Projection"]
  TransferData["Transfer Data"]

  UIAction -->|"normalized_as"| ActionContract
  ActionContract -->|"targets"| TargetNode
  ActionContract -->|"updates"| EdgeChange
  ActionContract -->|"moves"| StateChange
  ActionContract -->|"requires"| EnableCondition
  ActionContract -->|"may_request"| ToolDependency
  ActionContract -->|"may_require"| UserDecision
  ActionContract -->|"updates"| ScreenProjection
  ActionContract -->|"passes"| TransferData
```

## 8. Action -> Node -> Edge -> State Matrix

### 8.1 Matrix 목적

이 Matrix가 기능 포팅의 기본 골격이다. 구현자는 버튼을 먼저 구현하지 않고, 아래 Action Contract가 요구하는 Node, Edge, State, Tool dependency를 먼저 구현해야 한다.

원칙:

- 모든 버튼, 링크, 탭, 필터, drawer, popup, row action, quick prompt는 하나의 Action Contract에 속해야 한다.
- 모든 Action Contract는 Target Node, Edge, State Change를 가져야 한다.
- 모든 확정성 Action Contract는 Enable Condition을 가져야 한다.
- 단순 화면 표시 Action도 `selectedDdcFileId`, `visibleSet`, `activeFilter`, `openDrawer` 같은 상태를 바꿔야 한다.
- 실제 기능 구현 시 Action Contract가 없는 버튼은 추가하지 않는다.
- Tool 결과 없이 Timing, byteRange, checksum, export 가능 상태를 확정하지 않는다.

공통 Enable Condition:

| Action group | Enable condition |
|---|---|
| 화면 이동 | target screen이 있고, 유지할 project context가 있으면 함께 전달 가능 |
| Settings 변경 | 변경 권한이 있고, 변경 후 영향받는 Tool/Export 상태를 stale 처리 가능 |
| DDC 선택 | `ddcFileId`가 존재하고 parser status를 확인할 수 있음 |
| Field 수정 | `fieldPath`, `fieldEncodingProfileId`, 원본 byteRange가 존재함 |
| 변경 적용 | Change Preview와 Checksum Evidence가 pending/pass/warn 상태로 생성됨 |
| 일괄 수정 적용 | 대상 DDC set, 영향 field list, byteRange, checksum impact가 모두 계산됨 |
| Tool 실행 | Tool Input Profile이 유효하고 필수 입력값이 모두 있음 |
| Output export | Output Gate가 output ready이고 Checksum/Exporter Evidence가 pass |
| Co-Pilot draft 반영 | Co-Pilot Draft Memo가 있고 User Decision이 confirm 상태 |

### 8.2 Action ID Namespace

| Namespace | Scope |
|---|---|
| `COMMON-NAV-*` | 공통 rail 화면 이동 |
| `COMMON-SETTINGS-*` | 설정 panel, Tool 기준, export 옵션, 표시 preference |
| `COMMON-SEARCH-*` | 검색어, filter, visible set, empty result, selected result |
| `COMMON-DDC-*` | DDC 선택, 선택 DDC context 전파 |
| `COMMON-COP-*` | EDID Co-Pilot tabs, quick prompt, chat send |
| `WS-*` | Workspace 프로젝트 시작/선택 |
| `PRJ-*` | Project Overview 모듈 진입과 프로젝트 상태 focus |
| `GEN-SOURCE-*` | Generation 자료 입력/추출 |
| `GEN-BASE-*` | 기준 EDID 세트 추천/선택/배정 |
| `GEN-PLAN-*` | 생성 계획 반영/예외/상위 Step 진행 |
| `GEN-TIM-*` | Timing 후보, VIC, Timing Tool 근거 |
| `GEN-COMP-*` | EDID 구성요소, Block/Data Block 근거 |
| `GEN-DRAFT-*` | AI 초안 사양, 초안 DDC 생성, Editor 전달 |
| `EDIT-FIELD-*` | 단일 Field 수정 |
| `EDIT-ENC-*` | Product ID, Range Limit, HF-VSDB, DSC, Color 등 field type별 encoding |
| `EDIT-BULK-*` | 여러 DDC 일괄 수정 |
| `CMP-*` | Matrix Compare 차이 분류와 검증 전달 |
| `TOOL-*` | 독립 Tool 실행과 메모 |
| `OUT-*` | Output 자동 검토, 출력 자료, 수정 경로 |

### 8.3 Representative Action Matrix

| Action ID | Trigger / Current control | Target Node | Edge | State before -> after | Tool dependency | Required transfer data |
|---|---|---|---|---|---|---|
| COMMON-NAV-OPEN | rail screen link | Project Context, Screen Context | `opens` | Any -> Screen Context Ready | none | project context, selected DDC if available |
| COMMON-DDC-SELECT | DDC row / DDC combo | DDC Selection, DDC File | UI State update | Any DDC Context -> Focused DDC Ready | parser state read | selectedDdcFileId, review status |
| GEN-SOURCE-SPEC-ATTACH | 사양서 선택 / Excel 선택 / 직접 입력 | New Model Spec, Spec Row | `contains`, `extracts` | No Source -> Source Attached | Spec Parser | source, spec row candidates |
| GEN-DRAFT-CREATE | 전체 EDID 초안 생성 | Draft DDC, DDC File | `creates` | Draft Spec Ready -> Draft DDC Generated | Block Builder, Checksum pending | draft DDC set, checksum status |
| EDIT-FIELD-CHANGE | field input/select 변경 | EDID Field, Byte Range | `edits`, `maps` | Field Mode -> Field Draft | Field Encoder / Checksum pending | fieldPath, draft value |
| EDIT-BULK-PREVIEW | 적용 전 영향 미리보기 | Impact Preview | `previews_impact` | Batch Draft -> Impact Preview Ready | Byte Mapper, Checksum Tool | affected DDC set, byte ranges |
| CMP-ROUTE-EDITOR | 선택 항목 Editor에서 확인 | EDID Field | `returns_to` | Diff Finding -> Editor Ready | parser state required | fieldPath, ddcFileId |
| TOOL-RUN | 계산 다시 실행 | Tool Input Profile, Tool Evidence | `calculates`, `validates` | Input Ready -> Result Ready | timing calculator | tool input snapshot, tool result |
| OUT-PREFLIGHT | 자동 검토 실행 | Output Gate, Review Finding, Export Evidence | `gates`, `validates` | Review Pending -> Review Complete | Rule, Checksum, Exporter | review findings, evidence |
| OUT-PACKAGE-ALL | 전체 출력 자료 생성 | Output Package | `exports` | Output Ready -> Package Generated | Exporter, Checksum pass | output package |

### 8.4 HTML Action Inventory

이 Inventory는 활성 HTML 7개에 보이는 모든 고유 조작 라벨을 화면별로 추적한다. 같은 라벨이 여러 row나 동적 template에서 반복되는 경우 하나의 Action Contract로 정규화하고, 대상 Node만 달라진다.

#### Workspace Board

| UI Label | Control Type | Action Namespace | Representative Action | 의미 |
|---|---|---|---|---|
| Workspace / Project / Generation / Editor / Compare / Tools / Output | rail link | `COMMON-NAV-*` | COMMON-NAV-OPEN | 공통 화면 이동. project context와 selected DDC가 있으면 유지한다. |
| Settings | button | `COMMON-SETTINGS-*` | COMMON-SETTINGS-OPEN | 설정 panel 또는 후속 설정 화면을 연다. |
| 생성 시작 | link | `WS-*` | WS-NEW-PROJECT | 새 프로젝트 생성을 시작하고 Generation entry context를 만든다. |
| 불러오기 | link | `WS-*` | WS-LOAD-PROJECT | 기존 프로젝트를 선택해 Project Overview로 이동한다. |
| 열기 | link | `WS-*` | WS-LOAD-PROJECT | 추가된/최근 프로젝트를 Project Overview로 연다. |
| Alerts / Guide / Chat | tab button | `COMMON-COP-*` | COMMON-COP-TAB | Workspace 맥락의 Co-Pilot panel tab을 전환한다. |
| 새 모델 프로젝트 만들기 | button | `WS-*` | WS-NEW-PROJECT | 새 모델 프로젝트 draft를 만들고 Generation으로 연결한다. |
| 기존 프로젝트 현황 보기 | button | `WS-*` | WS-LOAD-PROJECT | 선택 가능한 기존 프로젝트 상태를 Project Overview 기준으로 본다. |
| 최근 프로젝트 찾기 | button | `COMMON-SEARCH-*` | COMMON-SEARCH-QUERY | Project List의 최근/검색 filter 상태를 갱신한다. |
| Co-Pilot 질문 | textarea | `COMMON-COP-*` | COMMON-COP-SEND | Workspace 시작/선택 질문을 입력한다. |
| 보내기 / ↗ | button | `COMMON-COP-*` | COMMON-COP-SEND | Co-Pilot 질문을 전송한다. |

#### Project Overview

| UI Label | Control Type | Action Namespace | Representative Action | 의미 |
|---|---|---|---|---|
| Workspace / Project / Generation / Editor / Compare / Tools / Output | rail link | `COMMON-NAV-*` | COMMON-NAV-OPEN | 공통 화면 이동. |
| Settings | button | `COMMON-SETTINGS-*` | COMMON-SETTINGS-OPEN | 설정 panel 또는 후속 설정 화면을 연다. |
| Editor | row link | `PRJ-*` | PRJ-OPEN-EDITOR | 해당 DDC row를 Editor context로 넘긴다. |
| Editor 열기 | link | `PRJ-*` | PRJ-OPEN-EDITOR | 선택 DDC/field status를 Editor로 넘긴다. |
| Compare 열기 | link | `PRJ-*` | PRJ-OPEN-COMPARE | DDC set과 기준 EDID set을 Compare로 넘긴다. |
| Output 열기 | link | `PRJ-*` | PRJ-OPEN-OUTPUT | Review Status와 DDC set을 Output Gate로 넘긴다. |
| Alerts / Guide / Chat | tab button | `COMMON-COP-*` | COMMON-COP-TAB | Project 맥락의 Co-Pilot panel tab을 전환한다. |
| 확인 필요 DDC만 알려줘 | quick prompt | `COMMON-COP-*` | COMMON-COP-QUICK | 확인 필요 DDC filter intent를 만든다. |
| HDMI1 PBP는 어디서 수정해? | quick prompt | `COMMON-COP-*` | COMMON-COP-QUICK | Editor route 제안을 만든다. |
| 검증 전달 준비 가능한 항목은? | quick prompt | `COMMON-COP-*` | COMMON-COP-QUICK | Output 가능/확인 필요 상태 요약을 만든다. |
| Co-Pilot 질문 | textarea | `COMMON-COP-*` | COMMON-COP-SEND | Project 맥락 질문을 입력한다. |
| 보내기 / ↗ | button | `COMMON-COP-*` | COMMON-COP-SEND | Co-Pilot 질문을 전송한다. |

#### Generation Wizard v2

| UI Label | Control Type | Action Namespace | Representative Action | 의미 |
|---|---|---|---|---|
| Workspace / Project / Generation / Editor / Compare / Tools / Output | rail link | `COMMON-NAV-*` | COMMON-NAV-OPEN | 공통 화면 이동. |
| Settings | button | `COMMON-SETTINGS-*` | COMMON-SETTINGS-OPEN | 설정 panel 또는 후속 설정 화면을 연다. |
| 이전 / 다음 | button | `GEN-PLAN-*` | GEN-PLAN-GOTO-DETAIL | Generation step context를 이전/다음 단계로 이동한다. |
| 사양 채우기 | button | `GEN-SOURCE-*` | GEN-SOURCE-SPEC-ATTACH | Step 1A source 입력으로 이동한다. |
| 사양서 선택 / Excel 선택 | button | `GEN-SOURCE-*` | GEN-SOURCE-SPEC-ATTACH | New Model Spec과 Spec Row 후보를 만든다. |
| 직접 입력 / 대화로 입력 | button | `GEN-SOURCE-*` | GEN-SOURCE-CHAT-FILL | 대화 또는 직접 입력으로 Model Brief/Spec source를 보완한다. |
| 항목표 보기 / 예시 보기 | button | `GEN-SOURCE-*` | GEN-SOURCE-SPEC-DRAWER | Spec Row 또는 입력 예시 drawer를 연다. |
| 패널 표 선택 / 값 입력 | button | `GEN-SOURCE-*` | GEN-SOURCE-PANEL-ATTACH | Panel Timing Profile 입력 상태를 갱신한다. |
| 확인값 보기 / 확정 | button | `GEN-SOURCE-*` | GEN-SOURCE-PANEL-CONFIRM | Panel Timing 검증값을 확인하고 사용자 확정 상태로 전환한다. |
| AI 추천 보기 | button | `GEN-BASE-*` | GEN-BASE-RECOMMEND | 기준 EDID 후보와 Base DDC Match 추천을 표시한다. |
| 직접 선택 / Base 프로젝트 선택 / 기준 세트 바꾸기 | button | `GEN-BASE-*` | GEN-BASE-DIRECT | 기준 EDID 세트를 사용자가 직접 선택한다. |
| 1A. 생성 재료 준비 | button | `GEN-SOURCE-*` | GEN-PLAN-GOTO-DETAIL | 생성 source 준비 단계로 이동한다. |
| 1B. BASE EDID 배정 | button | `GEN-BASE-*` | GEN-PLAN-GOTO-DETAIL | BASE EDID 배정 단계로 이동한다. |
| 추천 적용 | button | `GEN-BASE-*` | GEN-BASE-APPLY | 추천 Base DDC Match를 사용자 결정 후보로 반영한다. |
| 추천 이유 보기 / 다른 기준 보기 | button | `GEN-BASE-*` | GEN-BASE-REASON | 추천 근거와 대체 기준 후보를 연다. |
| Step 2 생성 계획 / 계획 보기 | button | `GEN-PLAN-*` | GEN-PLAN-REFLECT | Base Match 결과를 생성 계획 검토로 넘긴다. |
| 확인 필요만 보기 / 전체 27개 보기 / 기준 EDID 후보만 / 제거 후보만 / VRR 계열만 | filter button | `COMMON-SEARCH-*` | COMMON-SEARCH-QUERY | 후보 row visible set과 count를 갱신한다. |
| 계획 반영 | button | `GEN-PLAN-*` | GEN-PLAN-REFLECT | 선택 후보를 Generation Plan에 반영한다. |
| 예외 기준 | button | `GEN-PLAN-*` | GEN-PLAN-EXCEPTION | 예외 사유와 영향 범위를 User Decision 후보로 만든다. |
| 2A 타이밍 검토 / 2A 타이밍으로 이동 / 타이밍 추천 검토 | button | `GEN-TIM-*` | GEN-PLAN-GOTO-DETAIL | Timing Candidate 검토 단계로 이동한다. |
| 2B 구성 검토 / 2B 구성으로 이동 / EDID 구성요소 검토 | button | `GEN-COMP-*` | GEN-PLAN-GOTO-DETAIL | Component Candidate 검토 단계로 이동한다. |
| 상세 보기 | row button | `GEN-TIM-*` 또는 `GEN-COMP-*` | GEN-TIM-DETAIL / GEN-COMP-DETAIL | 선택 Timing 또는 구성 후보의 근거 drawer를 연다. |
| VIC 보기 | row button | `GEN-TIM-*` | GEN-TIM-VIC | CTA/VIC 후보와 Rule Evidence를 연다. |
| AI 초안 사양 생성으로 진행 | button | `GEN-DRAFT-*` | GEN-DRAFT-SPEC | Draft Spec 생성 단계로 이동한다. |
| Step 4 결과 확인 | button | `GEN-DRAFT-*` | GEN-DRAFT-FILELIST | 초안 생성 결과/파일 목록 영역으로 이동한다. |
| HDMI1 / HDMI2 요약 / DP 요약 / HDMI2 / DP | tab/filter button | `COMMON-SEARCH-*` | COMMON-SEARCH-QUERY | Port별 EDID 항목 visible set을 전환한다. |
| 전체 EDID 초안 생성 | button | `GEN-DRAFT-*` | GEN-DRAFT-CREATE | Draft DDC set을 생성한다. |
| 파일명 중복 확인 | button | `GEN-DRAFT-*` | GEN-DRAFT-FILENAME | File Naming Rule 충돌 여부를 검증한다. |
| Project Code / Model / Revision / Suffix 입력 | input | `GEN-DRAFT-*` | GEN-DRAFT-FILENAME | Draft DDC 파일명 규칙 입력값을 갱신한다. |
| Editor에서 이어서 수정하기 | button | `GEN-DRAFT-*` | GEN-DRAFT-EDITOR | Draft DDC와 우선 확인 field를 Editor로 넘긴다. |
| 생성 파일 목록 보기 | button | `GEN-DRAFT-*` | GEN-DRAFT-FILELIST | 생성 대상/결과 DDC list를 연다. |
| Alerts / Guide / Chat | tab button | `COMMON-COP-*` | COMMON-COP-TAB | Generation 맥락의 Co-Pilot panel tab을 전환한다. |
| Co-Pilot에게 물어보세요 | textarea | `COMMON-COP-*` | COMMON-COP-SEND | Generation 맥락 질문을 입력한다. |
| 보내기 / ↗ | button | `COMMON-COP-*` | COMMON-COP-SEND | Co-Pilot 질문을 전송한다. |
| 유사 사례 보기 | button | `CMP-*` 또는 `OUT-*` | CMP-DEFECT / OUT-MEMO | Defect Knowledge 보조 근거를 연다. |
| 검증 항목에 추가 | button | `CMP-*` 또는 `OUT-*` | CMP-MEMO / OUT-MEMO | 확인 필요 항목 또는 검증 메모 후보에 추가한다. |
| Output 메모에 남기기 | button | `OUT-*` | OUT-MEMO | Output Validation Memo 초안으로 보낸다. |
| `${action}` / `${primaryAction}` / `${secondaryAction}` | dynamic button | `GEN-*` | GEN-DYNAMIC-ACTION | 런타임 생성 결정 카드 Action. 생성 시 target node와 state change를 반드시 지정한다. |
| `${q}` | dynamic quick prompt | `COMMON-COP-*` | COMMON-COP-QUICK | 런타임 생성 Co-Pilot quick prompt. Result Type을 함께 지정한다. |

#### Unified Editor

| UI Label | Control Type | Action Namespace | Representative Action | 의미 |
|---|---|---|---|---|
| Workspace / Project / Generation / Editor / Compare / Tools / Output | rail link | `COMMON-NAV-*` | COMMON-NAV-OPEN | 공통 화면 이동. |
| Settings | button | `COMMON-SETTINGS-*` | COMMON-SETTINGS-OPEN | 설정 panel 또는 후속 설정 화면을 연다. |
| New project | button | `WS-*` | WS-NEW-PROJECT | 새 프로젝트 생성 경로로 이동한다. |
| Refresh | button | `COMMON-DDC-*` | COMMON-DDC-SELECT | 현재 DDC/parser/evidence context를 다시 읽는다. |
| Add model | button | `PRJ-*` | PRJ-SELECT-DDC | 프로젝트 DDC/model set에 새 대상 추가 후보를 만든다. |
| Expand all | button | `EDIT-FIELD-*` | EDIT-FIELD-DESC | Field tree 또는 근거 섹션을 펼친다. |
| Add block | button | `EDIT-FIELD-*` | EDIT-FIELD-CHANGE | EDID Block 추가 후보를 만들며 Tool/Rule 근거가 필요하다. |
| G93SC field, variant, DDC 검색… / DDC / Field 검색 | input | `COMMON-SEARCH-*` | COMMON-SEARCH-QUERY | DDC/Field visible set과 focus를 갱신한다. |
| 단일 Field 수정 | tab button | `EDIT-FIELD-*` | EDIT-MODE-FIELD | 단일 Field 수정 mode로 전환한다. |
| 여러 DDC 일괄 수정 | tab button | `EDIT-BULK-*` | EDIT-MODE-BULK | 여러 DDC 일괄 수정 mode로 전환한다. |
| Field 초기화 | button | `EDIT-FIELD-*` | EDIT-FIELD-RESET | 선택 Field draft 값을 원본으로 되돌린다. |
| 적용 전 영향 확인 완료 | button | `EDIT-FIELD-*` 또는 `EDIT-BULK-*` | EDIT-DECISION-CONFIRM | Preview 확인 완료 상태로 전환한다. |
| Product ID / Range / HF-VSDB / DSC / Color 좌표 등 field 입력 | input/select | `EDIT-ENC-*` | EDIT-ENC-PID/RANGE/HFVSDB/DSC/COLOR | Field type별 encoding profile에 따라 byte impact를 만든다. |
| 보류 | button | `EDIT-FIELD-*` 또는 `EDIT-BULK-*` | EDIT-DECISION-HOLD | 선택 수정 판단을 보류한다. |
| Output 메모에 남기기 | button | `OUT-*` | EDIT-MEMO-OUTPUT | 선택 field context를 Validation Memo 후보로 보낸다. |
| 적용 전 영향 확정 | button | `EDIT-FIELD-*` | EDIT-DECISION-CONFIRM | 단일 Field 수정 preview를 사용자 확정 상태로 바꾼다. |
| 적용 전 영향 미리보기 | button | `EDIT-BULK-*` | EDIT-BULK-PREVIEW | 여러 DDC 대상의 byte/checksum 영향 preview를 만든다. |
| 대상 DDC 다시 선택 | button | `EDIT-BULK-*` | EDIT-BULK-RETARGET | 일괄 수정 대상 DDC set을 다시 선택한다. |
| Alerts / Guide / Chat | tab button | `COMMON-COP-*` | COMMON-COP-TAB | Editor 맥락의 Co-Pilot panel tab을 전환한다. |
| 적용 전 확인으로 보기 | button | `EDIT-FIELD-*` 또는 `EDIT-BULK-*` | EDIT-FIELD-BYTE / EDIT-BULK-PREVIEW | 현재 draft의 적용 전 확인 영역으로 focus한다. |
| 선택 Field 설명 | button | `EDIT-FIELD-*` | EDIT-FIELD-DESC | 선택 Field의 의미, spec/rule 근거를 연다. |
| 변경 byte 확인 | button | `EDIT-FIELD-*` | EDIT-FIELD-BYTE | Byte Range와 Checksum Evidence를 계산/표시한다. |
| 일괄 수정 기준 확인 | button | `EDIT-BULK-*` | EDIT-BULK-RULE | 일괄 수정 기준과 Rule Evidence를 연다. |
| Co-Pilot에게 물어보세요 | textarea | `COMMON-COP-*` | COMMON-COP-SEND | Editor 맥락 질문을 입력한다. |
| Send / 보내기 | button | `COMMON-COP-*` | COMMON-COP-SEND | Co-Pilot 질문을 전송한다. |

#### Matrix Compare

| UI Label | Control Type | Action Namespace | Representative Action | 의미 |
|---|---|---|---|---|
| Workspace / Project / Generation / Editor / Compare / Tools / Output | rail link | `COMMON-NAV-*` | COMMON-NAV-OPEN | 공통 화면 이동. |
| Settings | button | `COMMON-SETTINGS-*` | COMMON-SETTINGS-OPEN | 설정 panel 또는 후속 설정 화면을 연다. |
| 확인 필요 항목만 보기 | button | `CMP-*` | CMP-FILTER-REVIEW | Review status 기준으로 Diff Finding visible set을 제한한다. |
| 선택 항목 Editor에서 확인 | link | `CMP-*` | CMP-ROUTE-EDITOR | 선택 Diff Finding의 fieldPath를 Editor로 넘긴다. |
| Alerts / Guide / Chat | tab button | `COMMON-COP-*` | COMMON-COP-TAB | Compare 맥락의 Co-Pilot panel tab을 전환한다. |
| 동일 유지 항목 보기 | button | `CMP-*` | CMP-FILTER-REVIEW | 동일 유지 항목 visible set으로 전환한다. |
| AMD VSDB 행 보기 | button | `CMP-*` | CMP-EVIDENCE-ROW | AMD VSDB 관련 Diff Finding row로 focus한다. |
| 기준 확인하기 | button | `CMP-*` | CMP-EVIDENCE-ROW | 선택 차이의 기준 DDC/spec/rule 근거를 연다. |
| 유사 사례 보기 | button | `CMP-*` | CMP-DEFECT | Defect Knowledge 보조 근거를 연다. |
| 검증 항목에 추가 | button | `CMP-*` | CMP-MEMO | Diff Finding을 검증 항목 후보로 기록한다. |
| 검증 전달 메모에 남기기 | button | `CMP-*` | CMP-MEMO | Diff Finding 설명을 Validation Memo 후보로 보낸다. |
| Base 항목 보기 | button | `CMP-*` | CMP-FILTER-BLOCK | Base Block 항목 visible set으로 전환한다. |
| Checksum 보기 | button | `CMP-*` | CMP-EVIDENCE-CHECKSUM | Checksum Evidence를 표시한다. |
| CTA 차이 보기 | button | `CMP-*` | CMP-FILTER-BLOCK | CTA Block 차이 visible set으로 전환한다. |
| DisplayID 보기 | button | `CMP-*` | CMP-FILTER-BLOCK | DisplayID 항목 visible set으로 전환한다. |
| Co-Pilot에게 물어보세요 | textarea | `COMMON-COP-*` | COMMON-COP-SEND | Compare 맥락 질문을 입력한다. |
| Send / 보내기 | button | `COMMON-COP-*` | COMMON-COP-SEND | Co-Pilot 질문을 전송한다. |

#### Tool Center

| UI Label | Control Type | Action Namespace | Representative Action | 의미 |
|---|---|---|---|---|
| Workspace / Project / Generation / Editor / Compare / Tools / Output | rail link | `COMMON-NAV-*` | COMMON-NAV-OPEN | 공통 화면 이동. |
| Settings | button | `COMMON-SETTINGS-*` | COMMON-SETTINGS-OPEN | 설정 panel 또는 후속 설정 화면을 연다. |
| CVT Standard / CVT-RB / CVT-RBv2 / Custom Timing | mode button | `TOOL-*` | TOOL-MODE-SELECT | Tool Input Profile의 timing 기준을 바꾼다. |
| 계산 다시 실행 | button | `TOOL-*` | TOOL-RUN | 현재 Tool Input Profile로 Tool Evidence를 다시 계산한다. |
| 계산 결과 복사 | button | `TOOL-*` | TOOL-COPY | 선택 Tool Evidence 표시값을 복사한다. |
| 검토 메모에 추가 | button | `TOOL-*` | TOOL-MEMO | Tool Evidence 요약을 Validation Memo 후보로 보낸다. |
| 입력값 초기화 | button | `TOOL-*` | TOOL-RESET | Tool Input Profile draft를 초기화하고 결과를 stale 처리한다. |
| CVT / CVT-RB / CVT-RBv2 / CEA-861 / DMT / Custom timing option card | option button | `TOOL-*` | TOOL-OPTION-SELECT | 계산 결과 option을 선택하고 세부 근거를 표시한다. |
| Alerts / Guide / Chat | tab button | `COMMON-COP-*` | COMMON-COP-TAB | Tool 맥락의 Co-Pilot panel tab을 전환한다. |
| Custom Timing으로 H-Blank 160을 쓰면? | quick prompt | `COMMON-COP-*` | COMMON-COP-QUICK | Custom timing 입력 영향 질문을 만든다. |
| CVT-RB와 RBv2 차이는? | quick prompt | `COMMON-COP-*` | COMMON-COP-QUICK | Timing 기준 차이 설명을 만든다. |
| 계산 결과를 메모로 남겨줘 | quick prompt | `COMMON-COP-*` | COMMON-COP-QUICK | Tool Evidence를 memo draft로 전환하는 intent를 만든다. |
| 계산 결과나 표준에 대해 물어보세요… | textarea | `COMMON-COP-*` | COMMON-COP-SEND | Tool 맥락 질문을 입력한다. |
| send / 보내기 | button | `COMMON-COP-*` | COMMON-COP-SEND | Co-Pilot 질문을 전송한다. |
| `${q}` | dynamic quick prompt | `COMMON-COP-*` | COMMON-COP-QUICK | 런타임 생성 Tool quick prompt. Result Type을 함께 지정한다. |

#### Output Center

| UI Label | Control Type | Action Namespace | Representative Action | 의미 |
|---|---|---|---|---|
| Workspace / Project / Generation / Editor / Compare / Tools / Output | rail link | `COMMON-NAV-*` | COMMON-NAV-OPEN | 공통 화면 이동. |
| Settings | button | `COMMON-SETTINGS-*` | COMMON-SETTINGS-OPEN | 설정 panel 또는 후속 설정 화면을 연다. |
| 프로젝트 변경 | button | `COMMON-NAV-*` | COMMON-NAV-OPEN | Output 대상 Project context를 변경한다. |
| 전체 / 출력 제외 / 확인 필요 / 출력 가능 | filter button | `COMMON-SEARCH-*` | COMMON-SEARCH-QUERY | Output Gate status 기준 visible set을 갱신한다. |
| 현재 선택 DDC combo | button | `COMMON-DDC-*` | COMMON-DDC-SELECT | 선택 DDC panel, preview, route 상태를 갱신한다. |
| DDC 검색 | input | `COMMON-SEARCH-*` | COMMON-SEARCH-QUERY | DDC 파일명/PID/모드 검색 상태를 갱신한다. |
| 자동 검토 실행 | button | `OUT-*` | OUT-PREFLIGHT | Output Gate의 Rule/Checksum/Exporter Evidence를 실행한다. |
| 수정 위치 열기 | link | `OUT-*` | OUT-ROUTE-EDITOR | blocked field route를 Editor로 넘긴다. |
| 변경 이력 초안 반영 | button | `OUT-*` | OUT-HISTORY | Co-Pilot Draft Memo를 Release Note 후보로 반영한다. |
| 기준 DDC와 비교 | link | `OUT-*` | OUT-ROUTE-COMPARE | 선택 finding을 Compare Matrix context로 넘긴다. |
| 전체 출력 자료 생성 | button | `OUT-*` | OUT-PACKAGE-ALL | Output Package 전체를 생성한다. |
| 선택 DDC 출력 | button | `OUT-*` | OUT-PACKAGE-SINGLE | 선택 DDC의 산출물을 생성한다. |
| 변경 이력 보기 | link/button | `OUT-*` | OUT-HISTORY | Release Note / Decision History 영역으로 focus한다. |
| DDC / XML / TXT | preview tab button | `OUT-*` | OUT-PREVIEW-TAB | 출력 artifact preview tab을 전환한다. |
| Release Note Excel 출력 | button | `OUT-*` | OUT-RELEASE-XLSX | Release Note를 Excel 산출물로 생성한다. |
| Alerts / Guide / Chat | tab button | `COMMON-COP-*` | COMMON-COP-TAB | Output 맥락의 Co-Pilot panel tab을 전환한다. |
| 변경 이력에 반영 | button | `OUT-*` | OUT-HISTORY | 사용자 확인 후 Release Note에 기록한다. |
| 유사 사례 보기 | button | `OUT-*` | OUT-MEMO | Defect Knowledge 보조 근거를 연다. |
| 검증 항목에 추가 | button | `OUT-*` | OUT-MEMO | Output 검증 항목 후보에 추가한다. |
| 변경 이력에 남기기 | button | `OUT-*` | OUT-MEMO | Release Note 또는 Validation Memo 기록 후보로 보낸다. |
| 자동 검토 결과를 요약해줘 | quick prompt | `COMMON-COP-*` | COMMON-COP-QUICK | Output preflight summary를 만든다. |
| 수동 수정이 필요한 DDC만 보여줘 | quick prompt | `COMMON-COP-*` | COMMON-COP-QUICK | 수정 필요 DDC filter intent를 만든다. |
| Co-Pilot이 수정 가능한 항목만 정리해줘 | quick prompt | `COMMON-COP-*` | COMMON-COP-QUICK | 자동 수정 가능 후보 요약을 만든다. |
| 변경 이력 초안을 만들어줘 | quick prompt | `COMMON-COP-*` | COMMON-COP-QUICK | Co-Pilot Draft Memo를 만든다. |
| Co-Pilot에게 물어보세요 | textarea | `COMMON-COP-*` | COMMON-COP-SEND | Output 맥락 질문을 입력한다. |
| 보내기 | button | `COMMON-COP-*` | COMMON-COP-SEND | Co-Pilot 질문을 전송한다. |

### 8.5 Future Implementation Backbone

현재 HTML에는 정적 controls만 있으므로, 실제 구현 시 아래 기능 골격이 우선이다. 화면에 버튼이 약하거나 없더라도 POC 이후 구현 전환에 필요한 최소 Backbone이다.

| Backbone Action | Required Node | Required Edge | Required State | Why needed |
|---|---|---|---|---|
| 실제 사양서 import/parse | New Model Spec, Spec Row | `contains`, `extracts` | Source Attached -> Spec Parsed | Co-Pilot 후보와 EDID 항목 생성의 출발점 |
| 실제 DDC import/parse | Base EDID Set, DDC File, EDID Block, EDID Field | `contains`, `maps` | DDC Attached -> Parsed | field/byte, block, checksum trace의 근거 |
| DDC 선택 context 전파 | DDC Selection, DDC File, Review Finding | UI State update | DDC Set -> Focused DDC Ready | Project/Editor/Compare/Output 이동 시 선택 DDC와 field route 유지 |
| 검색/filter 상태 관리 | Search / Filter State | UI State update | Any List -> Visible Set Ready | 최근 프로젝트, DDC, field, diff finding 검색 결과 추적 |
| 기준 EDID 자동 매칭 | Base EDID Set, EDID Item Candidate | `recommends`, `validates` | Parsed -> Base Candidate Ready | 전체 EDID 제품군 자동 생성의 핵심 |
| Timing 후보 계산 | Tool Input Profile, Tool Evidence | `calculates`, `validates` | Candidate -> Evidence Ready | Bypass/FRC/CTA DTD/VIC 판단 근거 |
| EDID 구성 후보 계산 | EDID Item Candidate, Tool Evidence | `calculates`, `validates` | Component Candidate -> Evidence Ready | Block/HDR/가변 주사율/압축/Audio 구성 자동화 |
| field type별 encoding | Field Encoding Profile, EDID Field, Byte Range | `maps`, `calculates` | Field Focused -> Typed Field Draft | Product ID, Range Limit, HF-VSDB, DSC, Color Characteristics byte packing 분리 |
| byteRange trace | EDID Field, Byte Range | `maps`, `calculates` | Field Draft -> Byte Impact Ready | Editor 승인과 Output 수정 경로의 핵심 |
| checksum 재계산 | Tool Evidence | `calculates`, `validates` | Checksum Pending -> Pass/Warn/Fail | 수정/생성/출력의 필수 gate |
| 일괄 수정 영향 계산 | Batch Edit Request, Impact Preview | `previews_impact` | Batch Draft -> Preview Ready | 여러 DDC 수정의 안전장치 |
| spec-aware compare | Compare Matrix, Diff Finding | `compares`, `validates` | DDC Set -> Diff Classified | 의도된 차이와 수정 필요 차이 분리 |
| 출력 전 자동 검토 | Output Gate, Review Finding, Export Evidence | `gates`, `validates` | Review Pending -> Output Ready/Hold | 검증 전달 package의 gate |
| 산출물 package 생성 | Output Package, Release Note, Validation Memo | `exports`, `contains` | Output Ready -> Package Generated | `.ddc/.xml/.txt/Release Note/검증 메모` 묶음 생성 |
| 화면 간 수정 경로 | EDID Field, Diff Finding, Output Gate | `returns_to` | Finding -> Editor Focused | Output/Compare에서 field 위치로 되돌아가는 경로 |
| Settings 상태 관리 | Platform Setting | `opens` | Any -> Settings Applied | Tool 기준, export 옵션, 표시 preference 변경과 stale evidence 처리 |
