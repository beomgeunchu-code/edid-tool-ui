# WireFrame Agent Guide

> 마지막 업데이트: 2026-06-08  
> 적용 범위: `wireframes/` 하위 와이어프레임 산출물  
> 우선 참조: `docs/EDID_PLATFORM_PLAN.md`, `docs/workflow-discovery.md`

---

## 0. 문서 역할

이 문서는 EDID 자동화 플랫폼의 와이어프레임을 만들고 검토할 때 사용하는 공통 작업 기준이다.

목표는 예쁜 UI 시안을 만드는 것이 아니라, 기능 구현 엔지니어가 각 모듈의 기능을 실제 화면 흐름에 포팅할 수 있도록 **화면, 버튼, 상태, 근거, 전달 데이터가 어떻게 연결되는지** 명확히 고정하는 것이다.

이 문서는 다음을 다룬다.

- 화면별 역할과 사용자가 판단해야 하는 내용
- 모든 버튼, 탭, 필터, drawer, popup, quick prompt의 연결 방식
- 클릭 전/후 UI 변화와 상태 변화
- 자료 입력 후 Co-Pilot 분석, Tool 검증, 사용자 승인으로 화면이 갱신되는 자동화 상태
- 화면에 표시되는 값의 출처: 입력값, AI 추출, AI 추천, Tool 계산, 사용자 확정, 예시 데이터
- AI 설명, Tool 근거, 사용자 승인 책임 분리
- EDID 항목, DDC 파일, field/byte, spec row, checksum, export로 이어지는 근거 흐름
- 다음 화면으로 전달되는 데이터
- 산출물 검수 기준

이 문서는 다음을 다루지 않는다.

- 실제 API, DB, parser, exporter 구현 명세
- 하이파이 디자인 시스템
- 색상, 아이콘, 애니메이션 중심의 시각 디자인
- 실제 `.ddc` 생성 로직 또는 checksum 계산 로직

이 문서의 가장 중요한 전제는 다음과 같다.

```text
화면은 고정된 값 목록을 보여주는 정적 입력 양식이 아니다.
사용자가 사양서, DDC, Panel Timing, 기준 EDID 세트를 넣으면
Co-Pilot이 생성 범위와 EDID 항목 후보를 추출/추천하고,
Tool이 계산 근거를 제공하며,
사용자가 확인/수정/승인한 값만 다음 단계로 전달된다.
```

---

## 1. 와이어프레임의 정의

이 프로젝트에서 와이어프레임은 단순 화면 스케치가 아니다.

와이어프레임은 **기능 구현 전 단계에서 화면에 존재하는 모든 기능이 어떤 상태에서 활성화되고, 사용자가 조작하면 무엇이 바뀌며, 어떤 데이터가 다음 단계로 전달되는지 설명하는 기능 연결 명세**다.

따라서 와이어프레임에는 반드시 아래 내용이 있어야 한다.

- 사용자가 이 화면에서 무엇을 확인하고 결정하는지
- 화면의 각 영역이 어떤 역할을 하는지
- 모든 조작 요소의 결과가 무엇인지
- 조작 후 화면이 어떻게 바뀌는지
- AI가 설명하는 내용과 Tool이 계산하는 근거가 어떻게 분리되는지
- EDID 항목과 DDC 파일이 field/byte, spec row, Tool 결과와 어떻게 연결되는지
- 다음 화면으로 어떤 값이 전달되는지

좋은 와이어프레임은 처음 보는 사람이 다음 질문에 답할 수 있어야 한다.

- 이 화면은 무슨 업무를 처리하는가?
- 어떤 버튼을 누르면 무엇이 열리고 무엇이 바뀌는가?
- 어떤 항목은 왜 확인 필요 상태인가?
- AI 설명은 어디까지이고 Tool 근거는 어디부터인가?
- 사용자가 승인해야 하는 지점은 어디인가?
- 이 화면의 결과가 Editor, Compare, Output으로 어떻게 이어지는가?

---

## 2. 핵심 설계 원칙

### 2.1 기능 포팅 기준으로 작성한다

와이어프레임의 1차 독자는 UX 디자이너가 아니라 기능 구현 엔지니어다.

엔지니어가 이 문서를 보고 다음을 나눌 수 있어야 한다.

- 어떤 UI 컴포넌트가 필요한지
- 어떤 상태값이 필요한지
- 어떤 버튼이 어떤 상태를 바꾸는지
- 어떤 Tool 결과를 어느 화면에 노출해야 하는지
- 어떤 데이터가 다음 모듈로 넘어가는지

### 2.2 모든 조작 요소는 결과를 가진다

버튼, 탭, 필터, drawer, popup, row 선택, quick prompt는 모두 결과를 가져야 한다.

나쁜 설명:

```text
확인 필요만 보기 클릭 -> filter 적용
```

좋은 설명:

```text
확인 필요만 보기 클릭
-> 전체 27개 EDID 항목 표에서 reviewStatus가 `확인 필요`인 항목만 남긴다.
-> 상단 count가 `전체 27개`에서 `확인 필요 5개`로 바뀐다.
-> Co-Pilot Alerts도 같은 5개 항목으로 동기화된다.
-> 필터 해제 버튼이 활성화된다.
```

### 2.3 AI, Tool, 사용자의 책임을 분리한다

| 주체 | 역할 |
|---|---|
| AI / Co-Pilot | 입력값 해석, 추천 이유 설명, 확인 필요 항목 요약, 다음 작업 안내 |
| Tool | Timing, Block, Field, byteRange, checksum, rule, bandwidth 계산과 검증 |
| 사용자 | 추천 적용, 예외 기준 채택, 초안 생성, Editor 전달, 출력 승인 |

Co-Pilot은 계산을 확정하지 않는다. Tool은 업무 결정을 승인하지 않는다. 최종 적용은 사용자가 승인한다.

### 2.4 특정 예시에 갇히지 않는다

PBP(3440), VRR, VRROFF 같은 항목은 대표 예시로 사용할 수 있다. 그러나 문서의 본문 규칙은 특정 항목에 고정되면 안 된다.

좋은 표현:

```text
프로젝트의 EDID 항목들이 DDC 파일, spec row, field/byte, Tool 결과와 연결되어 보여야 한다.
예시 row로 PBP(3440), VRR, VRROFF를 사용한다.
```

나쁜 표현:

```text
PBP(3440), VRR, VRROFF만 처리한다.
```

### 2.5 중복 목차를 만들지 않는다

`Action ID 보존 인덱스`와 `Full Microstate Matrix`처럼 같은 정보를 반복해서 나열하면 문서가 길어지고 기준이 흐려진다.

원칙:

- Action ID 목록의 단일 기준은 `Microstate Matrix`다.
- 화면 안에는 버튼 옆에 Action ID만 표시한다.
- 상세 설명은 Matrix에서만 관리한다.
- 상단에는 `문서 읽는 방법`, `범위`, `핵심 흐름`만 둔다.

### 2.6 고정 화면이 아니라 Data-driven 화면으로 작성한다

EDID 자동화 플랫폼의 화면은 고정된 Port, Mode, Product ID, Timing, Block 값을 미리 박아 넣는 화면이 아니다.

화면에 보이는 주요 값은 반드시 아래 중 하나의 출처를 가져야 한다.

| 출처 라벨 | 의미 | 예시 |
|---|---|---|
| `입력됨` | 사용자가 파일, 표, 텍스트, 이전 프로젝트에서 넣은 값 | 신규 모델 사양서, Panel Timing 표 |
| `AI 추출` | Co-Pilot이 입력 자료에서 읽어낸 후보 | HDMI1/HDMI2/DP 후보, EDID 모드 후보 |
| `AI 추천` | Co-Pilot이 기준 EDID 세트와 사양을 바탕으로 제안한 값 | EDID 항목별 BASE DDC 추천 |
| `Tool 계산` | Tool이 계산 또는 검증한 값 | Pixel Clock, byteRange, checksum 대기 |
| `사용자 확정` | 사용자가 채택/보류/예외 기준으로 결정한 값 | Timing 후보 채택, 구성요소 제거 |
| `예시 데이터` | 와이어프레임 설명을 위한 mock 값 | PBP(3440), VRR, VRROFF 예시 row |

따라서 와이어프레임은 `HDMI1 / HDMI2 / DP`, `Normal / PBP / PIP / VRR / VRROFF` 같은 값을 고정 선택지처럼 보여주면 안 된다. 해당 값들은 신규 모델 사양, 기준 DDC, Panel Timing, 기존 프로젝트 자료를 분석한 결과로 생성되는 후보 chip, 후보 row, 확인 필요 항목으로 표현해야 한다.

### 2.7 자동화 상태 모델을 화면에 반영한다

모든 주요 화면은 아래 상태 흐름을 표현해야 한다.

```text
자료 없음
-> 자료 입력됨
-> Co-Pilot 분석 중
-> 분석 결과 후보 표시
-> Tool 근거 대기/완료
-> 확인 필요 항목 분류
-> 사용자 확인/수정/승인
-> 다음 화면 전달
```

상태 흐름을 생략하면 화면이 고정 mock처럼 보인다. 특히 Generation은 `자료 입력 전`, `분석 중`, `분석 결과`, `사용자 확정` 상태가 분명해야 한다.

### 2.8 값의 출처와 상태를 같이 보여준다

화면에 표시되는 주요 값은 값만 보여주지 않고 아래 정보를 함께 가져야 한다.

```text
value
source
derivedBy
confidence
reviewStatus
confirmedByUser
nextUse
```

예시:

```text
value: HDMI1 PBP(3440)
source: 신규 모델 사양서 + 기준 EDID 세트
derivedBy: Co-Pilot 추출 / BASE DDC 자동 매칭
confidence: 0.86
reviewStatus: 확인 필요
confirmedByUser: false
nextUse: Step 2A Timing 후보, Step 2B 구성요소 검토
```

### 2.9 Co-Pilot은 화면을 갱신하는 자동화 레이어다

Co-Pilot은 단순 설명 패널이 아니다. Generation에서는 입력 자료를 분석해 화면의 후보 목록, 확인 필요 항목, 생성 계획을 갱신하는 자동화 레이어로 표현해야 한다.

Co-Pilot이 할 수 있는 일:

- 입력 자료에서 Port, EDID 모드, EDID 항목 후보를 추출한다.
- 기준 EDID 세트와 신규 EDID 항목을 자동 매칭한다.
- 확인 필요 항목을 분류한다.
- 사용자의 Chat 요청을 생성 계획 후보에 반영한다.
- 중앙 화면의 filter, row, drawer focus를 갱신한다.

Co-Pilot이 하면 안 되는 일:

- Tool 계산 없이 Timing, byte, checksum을 확정한다.
- 사용자 승인 없이 추천을 적용 완료 상태로 바꾼다.
- Output 산출물 생성 가능 상태를 강제로 확정한다.

### 2.10 mock 데이터는 항상 예시임을 드러낸다

와이어프레임에는 설명을 위해 mock 데이터가 필요하다. 그러나 mock 데이터가 실제 고정 구조처럼 보이면 실패다.

규칙:

- mock row에는 `예시`, `분석 결과 예시`, `추출 후보 예시` 중 하나를 붙인다.
- mock 값 옆에는 출처 라벨을 둔다.
- mock 값은 “사용자가 직접 선택하는 고정값”처럼 배치하지 않는다.
- mock 값이 다음 Step에서 어떤 상태로 바뀌는지 보여준다.

좋은 표현:

```text
분석 결과 예시
AI 추출: HDMI1 / HDMI2 / DP 후보 3개
AI 추출: Normal / PBP / PIP / VRR / VRROFF EDID 항목 후보 27개
확인 필요: PBP 계열 HDR/VRR/DSC 제거 후보
```

나쁜 표현:

```text
입력 HDMI1, HDMI2, DP
모드 범위 Normal, PBP, PIP, VRR, VRROFF
```

---

## 3. 표준 산출물 구조

와이어프레임 HTML 또는 문서는 아래 순서로 구성한다.

### 3.1 문서 읽는 방법

처음 보는 사람이 산출물의 목적과 읽는 순서를 이해하는 영역이다.

포함 내용:

- 이 산출물이 다루는 화면 범위
- 이 산출물이 다루지 않는 구현 범위
- 화면을 읽는 순서
- Action ID와 Microstate Matrix의 사용법
- AI, Tool, 사용자 책임 분리

피해야 할 표현:

- 보강기준
- 구현자 해석 기준
- 보강 범위 인덱스

위 표현은 내부 작업 메모처럼 보일 수 있다. 대신 아래처럼 쓴다.

- 이 문서의 목적
- 읽는 방법
- 화면 범위
- 기능 연결 기준

### 3.2 Flow Map

화면 또는 Step 간 이동을 보여준다.

포함 내용:

- 진입 조건
- 이전 화면
- 현재 화면의 주요 판단
- 다음 화면
- 되돌아가는 경로

Generation 예시:

```text
Workspace
-> Generation Step 1
-> Step 1A 생성 재료 준비
-> Step 1B BASE EDID 배정
-> Step 2 생성 계획
-> Step 2A Timing 검토
-> Step 2B EDID 구성요소 검토
-> Step 3 AI 초안 사양 생성
-> Step 4 전체 EDID 초안 생성
-> Editor
```

### 3.3 Screen Frames

각 화면의 저충실도 프레임이다.

필수 영역:

- 상단: 프로젝트/모델/상태/현재 단계
- 좌측: Step 또는 화면 이동
- 중앙: 사용자의 주요 작업면
- 우측: EDID Co-Pilot
- 하단: 상태 요약, Tool 대기, checksum, 다음 이동

Screen Frame은 실제 UI를 예쁘게 따라 만드는 것이 아니라, 기능 영역의 역할을 명확히 보여주는 것이 목적이다.

Screen Frame에는 고정된 결과값만 두지 않는다. 주요 영역은 최소 아래 네 상태 중 하나를 표현해야 한다.

| 상태 | 화면 표현 |
|---|---|
| 자료 없음 | 입력 필요 카드, 빈 상태, Co-Pilot 시작 안내 |
| 분석 중 | Co-Pilot 분석 중, Tool 대기, skeleton 또는 pending row |
| 후보 표시 | AI 추출/추천 후보 chip, 후보 row, confidence, 출처 |
| 사용자 확정 | 확정 badge, decisionId, 다음 Step 전달 상태 |

예를 들어 Generation Step 1에서 Port와 EDID 모드가 보인다면, 이는 고정 입력값이 아니라 `AI 추출 후보` 또는 `사용자 확정` 상태로 표시해야 한다.

### 3.4 Action / Microstate Matrix

모든 조작 요소의 단일 기준표다.

이 표는 반드시 있어야 하며, Action ID 상세 설명은 이 표에서만 관리한다.

필수 컬럼:

| 컬럼 | 의미 |
|---|---|
| ID | 고유 Action ID |
| Screen / Step | 액션이 존재하는 화면 |
| 영역 | 상단, 좌측, 중앙, 우측 Co-Pilot, 하단 등 |
| 조작 요소 | 버튼, 탭, 필터, row, drawer, quick prompt 등 |
| 기본 상태 | 초기 활성/비활성/대기 상태 |
| 트리거 | 사용자가 수행하는 조작 |
| UI 변화 | 화면에서 즉시 바뀌는 내용 |
| 상태 변화 | 내부 상태값 또는 badge/status 변화 |
| 전달 데이터 | 다음 Step 또는 화면으로 넘기는 값 |
| 예외/비활성 조건 | disabled, empty, error, 확인 필요 조건 |

자동화 플랫폼 화면에서는 아래 확장 컬럼도 함께 고려한다.

| 확장 컬럼 | 의미 |
|---|---|
| Source | 값이 어디서 왔는지: 입력됨, AI 추출, AI 추천, Tool 계산, 사용자 확정, 예시 데이터 |
| Derivation | 후보가 만들어진 방식: parser, Co-Pilot 분석, 기준 EDID 매칭, Tool 계산 등 |
| Generated Candidate | 조작 후 새로 생기거나 갱신되는 후보 |
| Tool Dependency | 해당 액션이 어떤 Tool 결과를 기다리는지 |
| User Confirmation | 사용자가 어떤 방식으로 확정/보류/예외 처리하는지 |

### 3.5 UI Change Guide

Matrix의 `UI 변화`가 너무 짧아지지 않도록, 주요 액션별 전/후 화면 변화를 별도 설명한다.

특히 다음 유형은 반드시 Before/After를 둔다.

- filter 전/후
- drawer open/close
- popup confirm/cancel
- row 선택
- quick prompt 실행
- 파일 생성 전/후
- Editor 전달 전/후
- Tool 결과 대기/완료

자동화 흐름에서는 아래 유형도 반드시 Before/After를 둔다.

- 자료 입력 전/후
- Co-Pilot 분석 시작/완료
- AI 추출 후보 생성 전/후
- Tool 근거 대기/완료
- 사용자 확정 전/후
- Chat 요청으로 생성 계획이 갱신되기 전/후

### 3.6 Co-Pilot Behavior

Co-Pilot은 화면 오른쪽의 보조 패널이지만, 단순 챗봇이 아니다.

각 화면마다 아래 구조로 정의한다.

| 항목 | 설명 |
|---|---|
| Alerts | 지금 확인해야 하는 항목 |
| Guide | 추천 업무 순서 |
| Chat Quick Prompt | 사용자가 바로 누를 수 있는 질문 |
| 중앙 화면 변화 | quick prompt 또는 alert 클릭 후 중앙 화면에서 바뀌는 영역 |
| Tool 근거 | Co-Pilot이 참조하거나 연결하는 Tool 결과 |
| 금지 동작 | Co-Pilot이 직접 확정하면 안 되는 동작 |

### 3.7 Tool Evidence Trace

Tool 근거는 말로만 설명하지 않고 실제 연결값으로 표현한다.

필수 연결값:

```text
specRowId
edidItemId
ddcFileId
fieldPath
byteRange
toolRunId
decisionId
checksumStatus
reviewStatus
sourceLabel
derivedBy
confidence
confirmedByUser
```

Tool 결과는 아래처럼 읽혀야 한다.

```text
사양서 row
-> EDID 항목
-> DDC 파일
-> fieldPath
-> byteRange
-> Tool 결과
-> 사용자 결정
-> 다음 화면 전달
```

Tool 근거는 AI 추천 후보를 확정하는 장치가 아니다. Tool은 계산 결과를 제공하고, 사용자는 해당 결과를 보고 채택/보류/예외 기준을 결정한다.

### 3.8 Automation Trace

자동화 플랫폼의 와이어프레임은 화면별로 `Automation Trace`를 가져야 한다.

Automation Trace는 다음 질문에 답한다.

- 어떤 자료가 들어왔는가?
- Co-Pilot이 무엇을 추출했는가?
- 어떤 후보가 화면에 새로 생겼는가?
- 어떤 Tool 결과가 아직 대기 중인가?
- 어떤 항목이 확인 필요로 분류됐는가?
- 사용자가 무엇을 확정했는가?
- 다음 화면으로 무엇이 전달되는가?

예시:

```text
Input: 신규 모델 사양서, Panel Timing Profile, 기준 EDID 세트
Co-Pilot Extraction: Port 후보 3개, EDID 항목 후보 27개
Tool Pending: Timing Encoder, Frame Path Classifier, Checksum Tool
Review Required: PBP 계열 HDR/VRR/DSC 구성, VIC 후보, checksum 대기
User Confirmation: 생성 대상 EDID 항목 확정, BASE DDC 매칭 채택/예외
Next: Step 2 생성 계획, Step 2A Timing 후보, Step 2B 구성요소 후보
```

### 3.9 Handoff Trace

화면의 결과가 다음 화면으로 넘어가는 방식을 정의한다.

Generation에서 Editor로 넘길 때 예시:

| 전달 항목 | 의미 |
|---|---|
| `projectId` | 프로젝트 식별자 |
| `briefId` | 생성 요청 또는 사양 초안 식별자 |
| `edidItemId` | EDID 항목 식별자 |
| `ddcFileId` | 초안 DDC 파일 식별자 |
| `fieldPath` | Editor에서 확인할 field 위치 |
| `byteRange` | 실제 byte 영향 후보 |
| `toolRunId` | Timing/Block/Checksum Tool 실행 근거 |
| `decisionId` | 사용자가 채택/보류/예외 처리한 결정 |
| `reviewStatus` | 출력 가능, 확인 필요, 수정 필요, 출력 보류 |

---

## 4. 화면별 작성 템플릿

각 화면 또는 Step은 아래 순서로 작성한다.

```text
1. 화면 목적
2. 사용자가 여기서 판단해야 하는 것
3. 입력 데이터
4. 입력 데이터에서 Co-Pilot이 추출/추천하는 후보
5. Tool이 계산/검증해야 하는 근거
6. 중앙 화면 주요 UI
7. 우측 Co-Pilot 역할
8. 주요 버튼/기능
9. 클릭 전 상태
10. 클릭 후 UI 변화
11. 값의 출처와 상태 변화
12. 전달 데이터
13. 예외/비활성 상태
14. 다음 화면 이동 조건
```

### 4.1 화면 목적

이 화면이 어떤 업무를 닫는지 한 문장으로 쓴다.

예시:

```text
Step 2A는 패널 Timing과 기준 EDID Timing을 비교해 EDID 항목별 Timing 반영 후보를 검토하는 화면이다.
```

### 4.2 사용자 판단

사용자가 직접 결정해야 하는 내용을 쓴다.

예시:

```text
사용자는 추천 Timing을 채택, 보류, 예외 기준, 제외 중 하나로 결정한다.
```

### 4.3 입력 데이터

이 화면이 받는 데이터를 쓴다.

예시:

```text
신규 모델 사양, Panel Timing Profile, 기준 EDID 세트, EDID 항목 목록, 이전 Step 결정 이력
```

입력 데이터는 화면에 곧바로 고정값으로 표시하지 않는다. 입력 데이터는 Co-Pilot 추출, Tool 계산, 사용자 확정 과정을 거쳐 후보 또는 확정값으로 표시한다.

### 4.4 Co-Pilot 추출/추천 후보

입력 데이터에서 Co-Pilot이 무엇을 만들어내는지 쓴다.

예시:

```text
Co-Pilot은 신규 모델 사양서에서 Port 후보, EDID 모드 후보, Product ID 후보를 추출한다.
기준 EDID 세트와 비교해 EDID 항목별 BASE DDC 후보를 추천한다.
확인 필요 항목은 reviewStatus = 확인 필요로 분류한다.
```

### 4.5 Tool 계산/검증 근거

Tool이 무엇을 계산하거나 검증해야 하는지 쓴다.

예시:

```text
Timing Encoder는 Timing 후보의 Pixel Clock, H/V Blank, EDID 반영 위치를 계산한다.
Frame Path Classifier는 Panel Timing과 EDID Timing 후보를 비교해 Bypass/FRC/확인 필요를 분류한다.
Checksum Tool은 생성 또는 수정 이후 checksumStatus를 갱신한다.
```

### 4.6 중앙 화면 주요 UI

사용자가 실제로 보는 표, 카드, drawer, 필터를 쓴다.

예시:

```text
Timing 추천 묶음표, 확인 필요 필터, Timing 상세 drawer, VIC 보기 drawer, 결정 버튼
```

중앙 화면 주요 UI는 고정값 목록이 아니라 분석 결과 후보, Tool 대기/완료, 사용자 확정 상태를 보여줘야 한다.

### 4.7 우측 Co-Pilot 역할

Co-Pilot이 이 화면에서 무엇을 도와주는지 쓴다.

예시:

```text
Co-Pilot은 확인 필요 Timing을 요약하고, 사용자가 quick prompt를 누르면 해당 Timing row와 Tool 근거 drawer를 focus한다.
```

### 4.8 Tool 근거 위치

계산 근거가 화면 어디에 표시되는지 쓴다.

예시:

```text
Tool 근거는 Timing 상세 drawer의 `Tool 결과` 섹션에 표시한다. Co-Pilot 답변에는 요약만 표시하고, 계산 확정은 drawer의 toolRunId에 연결한다.
```

### 4.9 값의 출처와 상태 변화

화면에 표시되는 값이 어디서 왔고 어떤 상태인지 쓴다.

예시:

```text
Port 후보: AI 추출, 사용자 미확정
EDID 항목 후보: AI 추천, 확인 필요 5개
Timing 후보: Tool 계산 완료, 사용자 결정 대기
checksum: Tool 계산 대기
```

### 4.10 다음 화면 이동 조건

다음 단계로 넘어가기 위한 조건을 쓴다.

예시:

```text
확인 필요 Timing이 모두 채택, 보류, 예외 기준, 제외 중 하나로 분류되면 Step 2B 또는 Step 3 이동 버튼이 활성화된다.
```

---

## 5. UI 변화 설명 규칙

모든 액션 설명은 아래 구조를 따른다.

```text
Before:
Trigger:
Immediate UI Change:
State Change:
Source / Derivation:
Generated Candidate:
User Confirmation:
Data Passed:
Exception:
```

### 5.1 Before

사용자가 조작하기 전 화면 상태다.

예시:

```text
Before: 전체 EDID 항목 27개가 표시되고, 확인 필요 항목 5개에는 노란 badge가 표시된다.
```

### 5.2 Trigger

사용자가 누르는 버튼, 탭, row, quick prompt다.

예시:

```text
Trigger: `확인 필요만 보기` 필터 클릭
```

### 5.3 Immediate UI Change

클릭 직후 사용자가 화면에서 보는 변화다.

예시:

```text
Immediate UI Change: 중앙 표가 확인 필요 항목 5개만 표시하고, 필터 chip이 `확인 필요`로 바뀐다.
```

### 5.4 State Change

내부 상태값 또는 화면 상태 변경이다.

예시:

```text
State Change: `activeFilter = reviewRequired`, `visibleEdidItemCount = 5`
```

### 5.5 Source / Derivation

화면에 새로 표시되는 값이 어디서 왔고 어떻게 만들어졌는지다.

예시:

```text
Source / Derivation:
- Port 후보: 신규 모델 사양서에서 Co-Pilot이 AI 추출
- Timing 후보: Panel Timing Profile과 기준 EDID DTD를 Tool이 비교
- checksumStatus: 생성 전이므로 Tool 계산 대기
```

### 5.6 Generated Candidate

조작 후 새로 생기거나 갱신되는 후보 값이다.

예시:

```text
Generated Candidate:
- EDID 항목 후보 27개
- 확인 필요 항목 5개
- BASE DDC 추천 27개
```

### 5.7 User Confirmation

사용자가 확인하거나 승인해야 하는 지점이다.

예시:

```text
User Confirmation:
- 생성 대상 EDID 항목 확정
- BASE DDC 추천 채택/예외
- Timing 후보 채택/보류
```

### 5.8 Data Passed

다음 단계로 전달되는 값이다.

예시:

```text
Data Passed: `edidItemId[]`, `reviewStatus`, `decisionId`
```

### 5.9 Exception

비활성 또는 예외 상태다.

예시:

```text
Exception: 확인 필요 항목이 없으면 빈 상태 메시지를 표시하고 필터는 유지한다.
```

---

## 6. Action ID 규칙

Action ID는 화면 내 조작 요소를 식별하기 위한 키다.

Generation 기준 예시:

| Prefix | 의미 |
|---|---|
| `GEN-NAV-*` | 좌측 rail 또는 화면 이동 |
| `GEN-STEP-*` | Step navigator, 이전/다음 |
| `GEN-S1-*` | Step 1 본문 조작 |
| `GEN-S1A-*` | Step 1A 본문 조작 |
| `GEN-S1B-*` | Step 1B 본문 조작 |
| `GEN-S2-*` | Step 2 본문 조작 |
| `GEN-S2A-*` | Step 2A 본문 조작 |
| `GEN-S2B-*` | Step 2B 본문 조작 |
| `GEN-S3-*` | Step 3 본문 조작 |
| `GEN-S4-*` | Step 4 본문 조작 |
| `GEN-COP-*` | Co-Pilot 탭, quick prompt, Chat 입력 |
| `GEN-TIM-*` | Timing 상세 선택, Timing 근거 보기 |

기존 산출물의 `G1-02`, `G2A-04` 같은 축약 ID는 유지할 수 있다. 다만 새 산출물에서는 Prefix 의미를 문서 상단에 명확히 적는다.

규칙:

- 모든 버튼은 Action ID를 가진다.
- 모든 Action ID는 Microstate Matrix에 정확히 한 번 등장한다.
- 화면 안에는 ID와 버튼명을 표시한다.
- 상세 상태 설명은 Matrix에서만 관리한다.
- 별도의 `Action ID 보존 인덱스`를 만들지 않는다.

---

## 7. Microstate Matrix 작성 기준

Microstate Matrix는 기능 구현자가 가장 많이 보는 표다.

Matrix는 단순 액션 목록이 아니라 **상태 명세**다.

### 7.1 필수 상태

각 액션은 최소 아래 상태를 가져야 한다.

- 기본 상태
- 활성 조건
- 비활성 조건
- 클릭 후 상태
- 화면 변화
- 값의 출처
- 후보 생성 방식
- Tool 의존성
- 사용자 확정 여부
- 전달 데이터
- 예외 상태

### 7.2 상태 표현 예시

나쁜 표현:

```text
상세 보기 -> drawer open
```

좋은 표현:

```text
상세 보기
기본 상태: Timing row 선택 시 활성
트리거 후 상태: Timing 상세 drawer open
UI 변화: 선택 row가 highlight되고, drawer에 Pixel Clock, H/V Active, H/V Blank, FP, Sync Width, Polarity, EDID 반영 위치가 표시된다.
값의 출처: Panel Timing Profile 입력값 + 기준 EDID DTD
후보 생성 방식: Timing Encoder Tool 계산
Tool 의존성: toolRunId 필요
사용자 확정 여부: 채택/보류/예외 기준 선택 전까지 미확정
전달 데이터: `edidItemId`, `timingCandidateId`, `fieldPath`, `byteRange`, `toolRunId`
예외: Tool 결과가 없으면 drawer의 Tool 근거 영역은 `계산 대기`로 표시된다.
```

### 7.3 Matrix와 화면 설명의 관계

화면 설명은 업무 흐름을 이해시키는 역할이다. Matrix는 구현 세부 상태를 고정하는 역할이다.

둘은 중복되면 안 된다.

- 화면 설명: 왜 이 기능이 필요한지, 사용자가 무엇을 보는지
- Matrix: 어떤 조작이 어떤 상태를 만드는지

추가 원칙:

- Matrix는 고정 mock 값 목록이 아니다.
- Matrix는 자료 입력, Co-Pilot 분석, Tool 계산, 사용자 확정이 어떤 상태값을 만드는지 추적해야 한다.
- `HDMI1`, `DP`, `PBP`, `VRR` 같은 값은 `source`와 `derivedBy` 없이 Matrix에 등장하면 안 된다.

---

## 8. Co-Pilot 작성 기준

EDID Co-Pilot은 모든 주요 화면에서 같은 구조를 가진다.

```text
Alerts / Guide / Chat
```

다만 Generation에서 Co-Pilot은 단순히 설명을 제공하는 패널이 아니다. 입력된 자료를 분석해 중앙 화면의 후보, 확인 필요 항목, 생성 계획을 갱신하는 자동화 레이어다.

Generation Co-Pilot의 핵심 동작:

```text
자료 입력 감지
-> 생성 범위 후보 추출
-> EDID 항목 후보 생성
-> 기준 EDID 자동 매칭
-> 확인 필요 항목 분류
-> Tool 근거 요청/대기 표시
-> 사용자 확인/수정 요청
-> 확정된 값만 다음 Step으로 전달
```

### 8.1 Alerts

현재 화면에서 사용자가 확인해야 하는 항목을 보여준다.

Alerts는 반드시 중앙 화면의 row, card, drawer와 연결되어야 한다.

예시:

```text
Alert 클릭
-> 중앙 표에서 해당 EDID 항목 row focus
-> 관련 Tool 근거 drawer 열기 버튼 highlight
```

Alerts는 고정 경고 목록이 아니라 현재 입력 자료와 분석 결과에서 생성된 확인 필요 항목이어야 한다.

예시:

```text
자료 입력 전: Alerts 없음, 자료 입력 안내
Co-Pilot 분석 후: 기준 EDID 매칭 confidence 낮음 3개, Timing Tool 대기 2개
Tool 계산 후: Frame Path 확인 필요 1개, checksum 대기 27개
사용자 확정 후: 확인 필요 count 감소
```

### 8.2 Guide

현재 화면에서 추천하는 업무 순서를 보여준다.

Guide는 단순 설명이 아니라 다음 행동과 연결되어야 한다.

예시:

```text
Guide: `Timing 확인 후 EDID 구성요소 검토로 이동`
-> Step 2A 미완료 badge와 Step 2B 이동 버튼을 함께 표시
```

### 8.3 Chat Quick Prompt

Quick prompt는 반드시 중앙 화면 변화와 연결한다.

나쁜 표현:

```text
왜 이 BASE DDC를 추천했어?
-> 답변 표시
```

좋은 표현:

```text
왜 이 BASE DDC를 추천했어?
-> 추천 이유 drawer open
-> 선택된 BASE DDC row highlight
-> 유사도, 같은 Port/Mode 여부, Block 구조, Timing 근거 표시
```

Quick prompt는 생성 계획을 바꿀 수도 있다. 이 경우 와이어프레임은 답변 bubble만 보여주면 안 되고, 중앙 화면의 후보/상태 변화도 함께 보여줘야 한다.

예시:

```text
사용자: PBP 계열은 HDR/VRR/DSC 빼고 2Block 기준으로 만들어줘.
Co-Pilot 변경안: PBP/PIP EDID 항목의 HDR/VRR/DSC 구성 제거 후보 생성
중앙 화면 변화: Step 2B 구성요소 표에서 해당 EDID 항목 row가 `AI 추천 변경` 상태로 표시
Tool 상태: Block Builder와 Checksum Tool은 `재계산 대기`
사용자 확인: 변경안 적용 / 보류 / 예외 기준 선택
```

### 8.4 금지 동작

Co-Pilot은 아래 동작을 직접 수행하지 않는다.

- byte 직접 적용 완료 처리
- checksum 확정
- Tool 계산 없이 Timing 확정
- 사용자 승인 없이 추천 적용
- 출력 가능 상태 강제 변경

---

## 9. Tool 근거 작성 기준

Tool은 계산과 검증 근거를 제공한다.

Tool 근거는 다음과 같은 형태로 표현한다.

| 항목 | 설명 |
|---|---|
| Tool 이름 | Timing Encoder, Data Block Composer, Block Builder, Checksum Tool 등 |
| 입력값 | 사양서 row, DDC 원본, Panel Timing, EDID 항목 |
| 출력값 | 계산 결과 또는 검증 결과 |
| 연결 위치 | fieldPath, byteRange, block, CTA, DisplayID 등 |
| 상태 | 계산 대기, 계산 완료, 확인 필요, 오류 |
| 사용자 결정 | 채택, 보류, 예외 기준, 제외 |

### 9.1 Tool 근거와 AI 설명 분리

나쁜 표현:

```text
AI가 Timing이 맞다고 판단
```

좋은 표현:

```text
AI 설명: 기준 EDID와 신규 사양의 Timing 차이를 요약한다.
Tool 근거: Timing Encoder가 Pixel Clock, H/V Blank, CTA DTD 반영 위치를 계산한다.
사용자 결정: 해당 Timing 후보를 채택 또는 보류한다.
```

Tool은 생성 후보를 검증하는 근거를 제공한다. Tool 결과가 화면에 나타날 때는 항상 다음 관계가 보여야 한다.

```text
AI 추출/추천 후보
-> Tool 계산/검증
-> 확인 필요 또는 통과 상태
-> 사용자 결정
```

예시:

```text
AI 추천: HDMI1 PBP(3440)에 CTA DTD 후보 추가
Tool 계산: Timing Encoder가 Pixel Clock과 CTA DTD byteRange 계산
상태: Tool 계산 완료, 사용자 결정 대기
사용자 결정: 채택 / 보류 / 예외 기준
```

나쁜 표현:

```text
Tool 결과 PASS -> 자동 채택
```

좋은 표현:

```text
Tool 결과 PASS -> 채택 가능 상태 -> 사용자가 채택
```

### 9.2 checksum 표현

Generation에서는 checksum을 확정하지 않는다.

표현 기준:

- Generation: checksum 대기, 재계산 필요 후보
- Editor: byte 수정 후 checksum 영향 확인
- Output: 출력 전 checksum 최종 검증

화면에서 checksum 값이 보이는 경우에도 출처와 상태를 함께 표시한다.

```text
checksumStatus: pending / recalculationRequired / calculated / outputVerified
source: Tool 계산
confirmedByUser: false
nextUse: Editor 수정 후 재검증 또는 Output 최종 검증
```

---

## 10. Handoff 작성 기준

화면 간 전달은 “이동 버튼”이 아니라 데이터 연결이다.

### 10.1 Generation -> Editor

Generation에서 Editor로 넘기는 것은 초안 DDC와 확인 후보이다.

필수 표현:

- 초안 DDC 파일
- EDID 항목
- field/byte 확인 후보
- Tool 근거
- checksum 대기 상태
- 우선 확인 파일
- 사용자 결정 이력

### 10.2 Editor -> Compare

Editor에서 Compare로 넘기는 것은 적용 전/후 차이이다.

필수 표현:

- 수정 대상 DDC
- 수정 field
- 변경 전/후 byte
- 영향을 받은 EDID 항목
- 재검증 필요 항목

### 10.3 Compare -> Output

Compare에서 Output으로 넘기는 것은 검증 전달 판단이다.

필수 표현:

- 의도된 차이
- 확인 필요 차이
- 수정 필요 차이
- 출력 보류 사유
- 검증 전달 메모 후보

### 10.4 Output -> Editor

Output에서 수정이 필요한 경우 Editor로 되돌아가야 한다.

필수 표현:

- 수정 필요 항목
- Editor에서 열 fieldPath
- byteRange
- 관련 Tool 결과
- reviewStatus

---

## 11. 문구와 용어 기준

화면 전면 문구는 HW/EDID 업무 표현을 우선한다.

| 피할 표현 | 권장 표현 |
|---|---|
| Queue | 확인 필요 항목 |
| Handoff | 검증 전달, 다음 검증으로 보내기, 전달 데이터 |
| Batch | 일괄 수정, 여러 DDC 일괄 적용 |
| Variant | EDID 모드, EDID 항목 |
| Family | EDID 제품군, EDID 세트 |
| Payload | HDR/VRR/DSC 구성 |
| Policy | 기준, 적용 기준 |
| Auto Decide | 추천, 채택 후보, 확인 필요 |
| Release Gate | 출력 전 검증, 검증 전달 Gate |

영문 용어를 써야 하는 경우에도 화면의 핵심 액션은 한국어 업무 표현으로 둔다.

---

## 12. Generation 와이어프레임 재점검 기준

Generation 와이어프레임은 현재까지 만든 v3/v4의 구조 보강만으로 충분하지 않다. 전체 화면이 EDID 자동화 플랫폼의 핵심 흐름을 따르는지 다시 점검해야 한다.

핵심 질문은 다음이다.

```text
이 화면은 사용자가 값을 하나씩 선택하는 고정 양식인가?
아니면 입력 자료를 바탕으로 Co-Pilot이 후보를 만들고,
Tool이 근거를 계산하며,
사용자가 확인 필요한 항목만 승인/조정하는 자동화 화면인가?
```

후자처럼 읽히지 않으면 아직 Generation 와이어프레임으로 충분하지 않다.

### 12.1 Step 1 재점검: 생성 범위는 고정 선택값이 아니다

문제:

- Port, Interface, EDID 모드 범위가 고정 텍스트나 고정 선택지처럼 보이면 안 된다.
- `HDMI1 / HDMI2 / DP`, `Normal / PBP / PIP / VRR / VRROFF`는 사전에 박아둔 메뉴가 아니라 입력 자료 분석 결과여야 한다.

개선:

```text
자료 입력 전: 생성 범위 미확정
자료 입력 후: Co-Pilot이 Port 후보와 EDID 모드 후보 추출
Tool 대기: Timing/Frame Path/Block 근거 계산 대기
사용자 확인: 생성 대상 EDID 항목 확정
다음 전달: Step 2 생성 계획 입력값
```

화면 표현:

- `입력됨`: 신규 모델 사양서, Panel Timing Profile, 기준 EDID 세트
- `AI 추출`: Port 후보, EDID 모드 후보, Product ID 후보
- `AI 추천`: EDID 항목 후보와 BASE DDC 매칭 후보
- `확인 필요`: confidence 낮음, Tool 근거 대기, 사양서-DDC 충돌
- `사용자 확정`: 생성 대상 EDID 항목

### 12.2 Step 1A 재점검: 자료 준비는 입력 양식이 아니라 추출 Preview다

Step 1A는 사용자가 값을 모두 직접 입력하는 화면이 아니다. 자료를 넣고 Co-Pilot이 읽은 값을 preview하며, 사용자가 원본과 대조해 확정하는 화면이다.

필수 상태:

- 자료 없음
- 파일/표/텍스트 입력됨
- Co-Pilot 추출 중
- 추출 Preview 표시
- 원본 row 보기
- 사용자 수정/확정

필수 표시:

- specRowId
- 입력 출처
- AI 추출값
- 사용자 수정값
- 확정 여부
- 다음 사용처

### 12.3 Step 1B 재점검: BASE EDID는 수동 선택 목록이 아니라 자동 매칭 결과다

Step 1B는 사용자가 기준본을 하나씩 고르는 화면이 아니다. 기준 EDID 세트와 신규 EDID 항목을 자동 매칭하고, confidence와 이유를 보여준 뒤 사용자가 예외만 조정하는 화면이다.

필수 표시:

- 신규 EDID 항목
- 추천 BASE DDC
- 기준 EDID 항목
- confidence
- 추천 이유
- 다른 후보 보기
- 확인 필요 사유
- 사용자 결정

### 12.4 Step 2 재점검: 생성 계획은 사용자가 작성하지 않는다

Step 2는 AI 생성 계획을 사용자가 처음부터 작성하는 화면이 아니다. Co-Pilot이 만든 생성 계획을 검토하는 허브다.

필수 상태:

- 1A/1B 결과 수신
- Co-Pilot 생성 계획 작성 중
- 생성 계획 후보 표시
- 2A Timing 검토 필요
- 2B 구성요소 검토 필요
- Step 3 초안 생성 가능

### 12.5 Step 2A 재점검: Timing 후보는 Tool 계산 후보다

Timing row는 고정 목록이 아니라 Panel Timing Profile, 기준 EDID Timing, EDID 항목 요구사항을 바탕으로 Tool이 계산하거나 검증한 후보여야 한다.

필수 표시:

- Timing 후보 출처
- Panel Timing 근거
- 기준 EDID Timing 근거
- EDID 반영 위치: Base DTD, CTA DTD, DisplayID, CTA VIC 등
- fieldPath
- byteRange
- toolRunId
- Frame Path 판정: Bypass, FRC Lock, FRC Freerun, 확인 필요
- 사용자 결정

### 12.6 Step 2B 재점검: 구성요소는 고정 정책이 아니라 구성 후보다

Block, CTA, HDR/VRR/DSC, Audio, HF-VSDB, DisplayID, checksum은 고정 정책표가 아니라 EDID 항목별 구성 후보와 확인 필요 항목으로 표현한다.

필수 표시:

- AI 추천 구성
- Tool 검증 상태
- 영향을 받는 field/byte 후보
- 제거/유지/예외 기준 후보
- checksum 재계산 대기
- 사용자 결정

### 12.7 Step 3 재점검: 초안 사양은 Chat으로 갱신되는 계획 보드다

Step 3의 초안 사양 보드는 정적 표가 아니다. 사용자의 Chat 요청에 따라 생성 계획 후보가 갱신되고, 그 영향이 EDID 항목과 Tool 대기 상태에 반영되어야 한다.

예시:

```text
사용자 요청: PBP 계열은 HDR/VRR/DSC 빼고 2Block 기준으로 만들어줘.
Co-Pilot 변경안: PBP/PIP EDID 항목 구성 후보 변경
중앙 화면 변화: 영향 row badge가 `AI 추천 변경`으로 변경
Tool 상태: Block Builder / Checksum Tool 재계산 대기
사용자 확인: 적용 / 보류 / 예외 기준
```

### 12.8 Step 4 재점검: 파일 목록은 생성 결과와 Editor 전달 후보다

Step 4는 고정 파일명 목록을 보여주는 화면이 아니다. Step 3의 확정된 초안 사양을 바탕으로 생성 대상 DDC 파일 후보를 만들고, Editor에서 확인할 field/byte 후보를 전달하는 화면이다.

필수 표시:

- 생성 대상 파일 후보
- 파일명 생성 규칙
- 생성 상태
- checksumStatus
- Editor 우선 확인 파일
- fieldPath
- byteRange
- toolRunId
- reviewStatus

### 12.9 전체 Generation 금지 패턴

아래 패턴은 피한다.

- Port/Mode/Product ID/Timing/Block 값을 고정 UI처럼 박아두는 것
- Co-Pilot을 단순 도움말 영역처럼만 쓰는 것
- Tool 계산 대기/완료 상태 없이 추천을 바로 확정값처럼 보여주는 것
- PBP/VRR/VRROFF 예시를 전체 구조처럼 보이게 하는 것
- 사용자가 20~30개 EDID 항목을 처음부터 하나씩 선택/작성하는 것처럼 보이는 것
- Generation에서 checksum 또는 byte 수정을 완료 처리하는 것

### 12.10 전체 Generation 목표 상태

Generation 와이어프레임은 아래 흐름으로 읽혀야 한다.

```text
Workspace에서 새 프로젝트 생성
-> Generation에서 자료 입력
-> Co-Pilot이 생성 범위와 EDID 항목 후보 추출
-> 기준 EDID 세트와 자동 매칭
-> Tool이 Timing / Frame Path / Block / checksum 근거 계산 또는 대기 표시
-> 확인 필요 항목만 사용자가 검토
-> Chat으로 생성 기준 조정
-> 전체 EDID 제품군 초안 사양 생성
-> 초안 DDC 파일 후보 생성
-> Editor에서 field/byte 후보를 이어서 확인
```

---

## 13. 검수 체크리스트

와이어프레임 산출물을 완료하기 전에 아래를 확인한다.

### 13.1 이해 가능성

- [ ] 처음 보는 사람이 30초 안에 화면 목적을 이해할 수 있는가?
- [ ] 이 화면에서 사용자가 판단해야 하는 것이 명확한가?
- [ ] 화면이 UI 장식이 아니라 업무 흐름 중심으로 읽히는가?

### 13.2 기능 연결성

- [ ] 모든 버튼, 탭, 필터, drawer, popup, row, quick prompt가 Action ID를 가지는가?
- [ ] 모든 Action ID가 Microstate Matrix에 정확히 한 번 등장하는가?
- [ ] 각 액션에 기본 상태, 트리거, UI 변화, 상태 변화, 전달 데이터, 예외가 있는가?
- [ ] 필터 전/후, drawer open/close, popup confirm/cancel 상태가 보이는가?

### 13.2A 자동화 플랫폼 적합성

- [ ] 화면에 보이는 주요 값이 고정 mock이 아니라 입력 자료 기반 후보/결과로 읽히는가?
- [ ] 자료 없음, 자료 입력됨, Co-Pilot 분석 중, 분석 결과 후보, Tool 근거 대기/완료, 사용자 확정 상태가 구분되는가?
- [ ] Port, EDID 모드, Product ID, Timing, Block 값에 출처 라벨이 있는가?
- [ ] Co-Pilot이 입력 자료에서 후보를 추출/추천하고 중앙 화면을 갱신하는 흐름이 보이는가?
- [ ] Tool 결과가 추천 후보의 근거로 연결되며, 자동 확정값처럼 보이지 않는가?
- [ ] 사용자가 확인 필요한 항목만 승인/조정하는 구조인가?
- [ ] mock 값은 `예시`, `분석 결과 예시`, `추출 후보 예시`로 표시되어 있는가?
- [ ] 사용자가 20~30개 EDID 항목을 처음부터 하나씩 작성하는 화면처럼 보이지 않는가?

### 13.3 EDID 업무 적합성

- [ ] EDID 항목과 DDC 파일이 연결되어 보이는가?
- [ ] spec row, fieldPath, byteRange, toolRunId, checksumStatus가 최소 한 번 이상 드러나는가?
- [ ] 단일 EDID가 아니라 EDID 제품군/세트 관점으로 보이는가?
- [ ] Product ID, DTD, VIC, HDR/VRR/DSC, Checksum 같은 실제 EDID 판단 근거가 보이는가?

### 13.4 AI / Tool / 사용자 책임 분리

- [ ] AI는 설명, 추천, 요약, 다음 작업 안내로 제한되어 있는가?
- [ ] Generation에서 AI는 입력 자료 분석, 후보 추출, 생성 계획 갱신을 수행하되 사용자 승인 없이 확정하지 않는가?
- [ ] Tool은 계산과 검증 근거로 분리되어 있는가?
- [ ] 사용자가 채택, 보류, 예외 기준, 출력 승인 같은 결정을 내리는 지점이 있는가?
- [ ] Co-Pilot이 byte 직접 적용, checksum 확정, 출력 가능 상태 변경을 하지 않는가?

### 13.5 다음 화면 전달

- [ ] 현재 화면 결과가 다음 화면으로 어떤 데이터로 넘어가는지 보이는가?
- [ ] Generation 결과가 Editor의 선택 파일/field 후보/checksum 대기 상태로 연결되는가?
- [ ] Output에서 수정 필요 항목이 Editor로 되돌아가는 경로가 있는가?

### 13.6 문구와 일반화

- [ ] `Queue`, `Handoff`, `Batch` 같은 SW 중심 표현이 화면 전면에서 제거되었는가?
- [ ] PBP/VRR/VRROFF가 특정 전용 로직이 아니라 예시 row로 보이는가?
- [ ] 본문 규칙은 EDID 항목/DDC 항목 전체에 적용 가능하게 작성되었는가?
- [ ] `HDMI1`, `DP`, `Normal`, `PBP`, `VRR` 같은 값이 고정 선택값이 아니라 분석/추천/확정 상태로 표현되는가?

---

## 14. 작업 절차

와이어프레임 작업은 아래 순서로 진행한다.

1. `docs/EDID_PLATFORM_PLAN.md`를 읽는다.
2. `docs/workflow-discovery.md`의 질문 기준으로 화면 범위를 확인한다.
3. 기존 HTML 프로토타입을 직접 확인한다.
4. 새 산출물은 기존 파일을 덮어쓰지 않고 `vN`으로 분리한다.
5. 입력 자료, Co-Pilot 분석 결과, Tool 근거, 사용자 확정값을 구분한다.
6. 화면에 들어갈 mock 값이 고정 UI처럼 보이지 않는지 먼저 점검한다.
7. 먼저 화면 Flow와 Screen Frame을 정리한다.
8. 모든 조작 요소를 Action ID로 목록화한다.
9. Action ID를 Microstate Matrix에 연결한다.
10. 주요 액션의 UI 변화 가이드를 보강한다.
11. Co-Pilot Behavior와 Tool Evidence를 분리한다.
12. Automation Trace와 다음 화면 Handoff를 명시한다.
13. 검수 체크리스트를 통과한 뒤 사용자에게 리뷰를 요청한다.

---

## 15. 기능 구현 엔지니어에게 넘길 산출물 형태

엔지니어에게 넘기는 산출물은 너무 많은 MD 파일로 쪼개지 않는다.

권장 패키지:

```text
wireframes/
  core-flow-v1/
    generation-screen-wireframe/
      generation-screen-wireframe-vN.html
docs/
  WireFrame_Agent.md
```

필요할 때만 추가한다.

```text
generation-action-map.csv
generation-state-map.csv
generation-handoff-map.csv
```

기본 원칙:

- 단일 HTML이 화면과 상태를 최대한 설명한다.
- `WireFrame_Agent.md`는 공통 작성/검수 기준으로 유지한다.
- CSV는 구현자가 실제 티켓 분해에 필요하다고 판단될 때만 만든다.

---

## 16. 최종 판단 질문

와이어프레임을 제출하기 전 마지막으로 아래 질문에 답한다.

```text
이 산출물만 보고 기능 구현 엔지니어가
1. 어떤 화면을 만들어야 하는지,
2. 어떤 버튼과 상태를 구현해야 하는지,
3. 어떤 값이 입력값인지, AI 추출/추천인지, Tool 계산인지, 사용자 확정값인지,
4. 어떤 Tool 근거를 어디에 보여줘야 하는지,
5. 어떤 데이터를 다음 모듈로 넘겨야 하는지,
6. 어떤 예외 상태를 처리해야 하는지,
7. 화면이 고정 mock이 아니라 자료 기반 자동화 흐름으로 갱신되는지
판단할 수 있는가?
```

위 질문에 답할 수 없다면 아직 와이어프레임이 아니다.


