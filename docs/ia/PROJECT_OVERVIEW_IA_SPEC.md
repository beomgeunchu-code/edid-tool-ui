# Project Overview IA 설계 사양서

> 마지막 업데이트: 2026-05-22
> 범위: 열린 EDID 프로젝트의 자료와 DDC 현황 홈
> 기준 문서: `docs/EDID_PLATFORM_PLAN.md`, `docs/ia/WORKSPACE_IA_SPEC.md`

---

## 1. 핵심 정의

Project는 열린 EDID 프로젝트의 자료와 DDC 현황을 보는 홈 화면이다.

Workspace는 프로젝트를 시작하거나 여는 런처이고, Project는 사용자가 특정 프로젝트를 연 뒤 가장 먼저 보는 프로젝트 내부 홈이다. Project는 Editor가 아니며, field/byte 직접 수정이나 긴 hex 확인을 담당하지 않는다.

```text
Workspace
  -> 새 프로젝트 생성 -> Generation -> Project
  -> 기존 프로젝트 불러오기 -> Project
  -> 추가된 프로젝트 선택 -> Project

Project
  -> Editor
  -> Compare
  -> Output
```

메뉴 라벨은 `Project`로 둔다. 화면 제목은 `프로젝트 자료와 DDC 현황`으로 풀어 쓴다.

---

## 2. 담당 범위

Project는 아래 질문에 답한다.

- 이 프로젝트에 어떤 자료가 연결되어 있는가?
- Panel 사양서, 신규 모델 사양서, 기준 EDID 세트가 준비되어 있는가?
- 현재 DDC 세트에는 어떤 EDID 항목이 있는가?
- 수정, 비교, 검증 전달 중 다음에 어디로 가야 하는가?

Project에서 보여줄 정보:

| 영역 | 내용 |
|---|---|
| 프로젝트 요약 | 프로젝트명, 모델명, 상태, 마지막 수정, 담당자 |
| 프로젝트 자료 | 신규 모델 사양서, Panel Timing Profile, 기준 EDID 세트, 현재 DDC 폴더, 출력 자료 |
| DDC 현황 | HDMI1/HDMI2/DP, Normal/PBP/PIP/VRR/VRROFF EDID 항목 목록 |
| 다음 행동 | Editor에서 수정, Compare에서 차이 확인, Output 검증 전달 준비 |

---

## 3. 하지 않는 것

Project는 아래 기능을 직접 수행하지 않는다.

- Field 직접 수정
- Hex byte 직접 편집
- 긴 hex dump 표시
- 전체 diff matrix 표시
- Tool 계산 로그 전체 표시
- Checksum, Bandwidth, Timing 계산 상세 실행
- 신규 프로젝트 생성 wizard
- Workspace의 새 프로젝트/기존 프로젝트 선택 CTA 반복

이 기능들의 담당 화면:

| 기능 | 담당 화면 |
|---|---|
| 신규 EDID 제품군 생성 | Generation |
| 단일 Field 수정 | Editor |
| 여러 DDC 일괄 수정 | Editor |
| DDC 항목 차이 비교 | Compare |
| Timing/BW 독립 계산 | Tools |
| `.ddc`, `.xml`, `.txt`, 검증 전달 메모 준비 | Output |

---

## 4. 좌측 메뉴 위치

Project는 Workspace와 Generation 사이가 아니라, Workspace 다음의 독립 메뉴로 둔다.

```text
Workspace
Project
Generation
Editor
Compare
Tools
Output
Settings
```

이 순서는 사용자의 실제 진입 흐름을 반영한다.

```text
프로젝트를 연다
  -> 프로젝트 자료와 DDC 현황을 본다
  -> 생성 / 수정 / 비교 / 검증 전달 중 하나로 이동한다
```

Project를 Workspace 아래 하위 메뉴처럼 두지 않는다. Workspace는 어떤 프로젝트도 열지 않은 상태의 런처이고, Project는 이미 열린 프로젝트의 홈이기 때문이다.

---

## 5. 화면 구조

### 5.1 Top Bar

Top Bar는 열린 프로젝트의 얕은 맥락만 보여준다.

필수:

- 제품명: `EDID Engine`
- 현재 화면: `Project`
- 프로젝트명
- 모델명
- 프로젝트 상태

표시하지 않음:

- Port selector
- EDID 모드 selector
- Version selector
- 전역 `DDC 불러오기`
- 전역 `적용` 버튼

Port, EDID 모드, Version은 DDC 현황 목록이나 각 후속 화면에서 다룬다.

### 5.2 Center

Center는 아래 순서로 구성한다.

```text
1. 프로젝트 요약
2. 프로젝트 자료
3. DDC 현황
4. 다음 작업
```

기본 화면은 프로젝트 자료, DDC 현황, 다음 행동을 먼저 보여준다. 상세 출처, 파일 경로, 생성 이력은 접힘 영역으로 둔다.

### 5.3 Left Area

Project에서는 전역 rail만 둔다.

허용:

- Workspace / Project / Generation / Editor / Compare / Tools / Output / Settings

제거:

- Workspace용 시작 CTA
- Editor용 field tree
- Compare용 Matrix row 탐색
- Tools용 계산기 selector

### 5.4 Right Area

오른쪽 `EDID Co-Pilot`은 Project 맥락에서만 동작한다.

| 탭 | 역할 |
|---|---|
| `Alerts` | 자료 누락, DDC 누락, 확인 필요한 항목을 요약 |
| `Guide` | 다음 작업 추천과 화면 이동 이유 안내 |
| `Chat` | 프로젝트 자료, 특정 DDC 위치, 다음 작업에 대한 한국어 질의응답 |

Co-Pilot은 field/byte 값을 직접 고치지 않는다. 수정이 필요하면 Editor 이동을 제안한다.

---

## 6. Project Materials 패턴

Project Materials는 연결 자료를 카드 또는 compact table로 보여준다.

권장 필드:

| 자료 | 파일 / 기준 | 마지막 수정 | 다음 확인 |
|---|---|---|---|
| 신규 모델 사양서 | 사양서 파일명 | 날짜 | 사양서 row 기준 확인 |
| Panel Timing Profile | Timing profile 파일명 | 날짜 | Timing 후보 근거 확인 |
| 기준 EDID 세트 | 기준 DDC 세트명 | 날짜 | 기준 출처 메모 확인 |
| 현재 DDC 폴더 | DDC 폴더명 | 날짜 | DDC 현황 보기 |
| 출력 자료 | 출력 draft 폴더명 | 날짜 | Output 열기 |

Project Materials는 자료 관리 화면이 아니다. 파일 교체, 세부 parsing, 자동 생성 계획은 Generation 또는 후속 구현 단계에서 처리한다.

---

## 7. DDC 현황 패턴

DDC 현황은 프로젝트 안의 EDID 항목을 한눈에 보는 목록이다.

권장 컬럼:

| 컬럼 | 예시 |
|---|---|
| EDID 항목 | HDMI1 PBP(3440) |
| 파일명 | `LS49G93_H1_PBP3440-1.ddc` |
| Product ID | `745F` |
| Block | Base + CTA |
| 마지막 수정 | 2026-05-22 10:20 |
| 수정 | Editor |

기본 규칙:

- DDC별 상세 byte는 보여주지 않는다.
- 상태 컬럼은 두지 않는다. 필요한 주의 항목은 row 보조 문구나 Co-Pilot Alerts에서 짧게 안내한다.
- 사용자가 특정 DDC를 수정하려면 해당 row의 Editor로 이동한다.
- 사용자가 여러 DDC의 차이를 보거나 검증 전달을 준비하려면 DDC row가 아니라 `다음 작업`의 Compare / Output으로 이동한다.

---

## 8. Navigation Rules

| 사용자 행동 | 다음 화면 | 이유 |
|---|---|---|
| Workspace에서 기존 프로젝트 불러오기 | Project | 열린 프로젝트의 자료/DDC 현황부터 확인 |
| Workspace에서 내 프로젝트 열기 | Project | 저장된 프로젝트 재진입 |
| Generation에서 초안 세트 생성 완료 | Project | 생성된 DDC 세트와 연결 자료 확인 |
| Project에서 특정 DDC 수정 | Editor | 실제 field/byte 수정 |
| Project에서 여러 DDC 일괄 수정 | Editor | 대상 DDC 선택과 적용 전 확인 |
| Project에서 DDC 차이 확인 | Compare | 의도된 차이와 확인 필요 차이 분류 |
| Project에서 검증 전달 준비 | Output | 산출물과 검증 전달 메모 준비 |

---

## 9. 상태 노출 원칙

Project의 표 안에서는 `상태` 컬럼을 반복 노출하지 않는다. Project는 자료와 DDC 현황을 빠르게 훑는 홈이므로, 상태 배지는 상단 프로젝트 요약이나 Co-Pilot Alerts처럼 화면 전체 맥락을 잡는 곳에만 제한적으로 둔다.

표 안에서는 아래 방식으로 표현한다.

| 상황 | 표현 방식 |
|---|---|
| 자료 출처 확인 필요 | 자료 row의 `다음 확인`에 짧게 기재 |
| DDC 확인 필요 | EDID 항목의 보조 문구 또는 Co-Pilot Alerts에 기재 |
| 출력 준비 여부 | Output의 담당 화면에서 판단 |
| 수정 진행 여부 | Editor의 담당 화면에서 판단 |

피해야 할 표현:

- Review Gate
- Queue
- Handoff
- Batch
- Variant
- Policy

선호 표현:

- 검증 전달
- 확인 필요 항목
- 일괄 수정
- EDID 항목
- EDID 모드
- 기준 / 적용 기준

---

## 10. 새 기능 검토 체크리스트 답변

`docs/workflow-discovery.md`의 새 기능 검토 기준에 대한 Project Overview의 답변이다.

| 질문 | 답변 |
|---|---|
| 누가 사용하는가? | EDID 담당자, 펌웨어/검증 담당자 |
| 프로젝트당 몇 번 쓰는가? | 기존 프로젝트 재진입, 초안 생성 후 확인, 출력 전 확인 때 반복 사용 |
| 없으면 어떻게 처리하는가? | Workspace에서 바로 Editor로 이동해 자료/DDC 전체 맥락을 잃기 쉽다 |
| 어떤 페인포인트를 해결하는가? | 열린 프로젝트의 사양서, 기준 EDID 세트, DDC 묶음 구성을 한눈에 보기 어렵다는 문제 |
| 현재 우선순위 안인가? | 실제 데이터 연동 전환 기준의 자료/DDC 연결성 강화에 해당한다 |
| 성공 측정 | 사용자가 Project에서 수정/비교/검증 전달 진입점을 1회 클릭으로 찾는다 |
| 현재 화면으로 우회 가능한가? | 가능하지만 Editor가 자료 현황까지 떠안게 되어 역할이 흐려진다 |
| 영향 화면 | Workspace, Generation, Editor, Compare, Output |
| 연결성 강화 여부 | Workspace 런처와 Editor 수정 화면 사이의 열린 프로젝트 홈을 제공한다 |
| Tool 독립성 영향 | Tools는 그대로 독립 계산기로 유지한다 |
| 자동화 로그가 Tools를 덮는가? | Project에는 Tool 로그 전체를 두지 않으므로 덮지 않는다 |

---

## 11. Acceptance Criteria

Project Overview는 아래 기준을 만족해야 한다.

- Workspace와 역할이 겹치지 않는다.
- Editor와 역할이 겹치지 않는다.
- 열린 프로젝트의 자료와 DDC 현황이 한눈에 보인다.
- Panel 사양서, 신규 모델 사양서, 기준 EDID 세트, 현재 DDC 폴더가 어떤 자료로 연결되어 있는지 보인다.
- DDC 현황은 EDID 항목, 파일명, Product ID, Block, 마지막 수정, 수정 진입점 중심으로 보인다.
- 특정 DDC 수정은 Editor로 이동한다.
- 여러 DDC 차이 확인은 Compare로 이동한다.
- 검증 전달 자료 준비는 Output으로 이동한다.
- 새 프로젝트 생성 wizard는 Project에 들어오지 않는다.
- Co-Pilot은 자료 누락과 다음 작업을 안내하되, field/byte 직접 판단은 후속 화면으로 넘긴다.

---

## 12. 구현자 메모

Project Overview의 핵심은 기능 추가보다 역할 분리다.

```text
Workspace = 프로젝트를 시작하거나 여는 곳
Project = 열린 프로젝트의 자료와 DDC 현황을 보는 곳
Generation = 신규 EDID 제품군 생성
Editor = 실제 DDC / Field 수정
Compare = DDC 차이 검증
Output = 검증 전달 자료 준비
```

따라서 Project를 만들 때도 Workspace처럼 가볍고 빠른 첫 화면을 유지한다. Project가 Editor, Compare, Output의 기능을 흡수하기 시작하면 IA가 다시 흐려지므로, 기본 화면은 자료 현황과 다음 행동만 보여준다.

