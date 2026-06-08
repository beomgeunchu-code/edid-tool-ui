# EDID 생성 자동화 플랫폼 UI/UX 프로토타입

이 저장소는 모니터 제품개발팀 관점에서 **AI를 활용한 EDID 생성, 검증, 비교, 일괄 수정, 출력 업무를 자동화하는 플랫폼**을 설계하기 위한 HTML 기반 UI/UX 프로토타입이다.

단순 EDID Editor를 만드는 것이 목표가 아니다. 제품 사양서와 실제 `.ddc` 파일을 함께 보면서, 어떤 EDID를 생성해야 하는지, 어떤 항목을 검증해야 하는지, 어떤 변형군에 동일 수정이 필요한지, 어떤 산출물을 협력사나 검증 담당에게 전달할 수 있는지를 한 흐름으로 다루는 것이 핵심이다.

POC 이후 핵심 메시지는 더 명확하다. **Co-Pilot이 전체 EDID 제품군 단위로 먼저 계획하고, Tool 근거로 검증하며, 담당자는 예외만 승인한다.** 따라서 다음 개발 방향은 실제 데이터 연동에 앞서 Workspace 런처, Project의 자료/DDC 현황, Generation 초반 대화 데모, Editor/Compare/Output의 화면별 검증 근거를 강화하는 것이다.

---

## 1. 프로젝트의 핵심 관점

이 프로젝트는 항상 아래 관점에서 판단한다.

- **자동화 우선**: 화면은 단순 정보 표시보다 `감지 → 설명 → Tool 검증 → Preview → 적용/출력` 흐름을 먼저 보여준다.
- **제품개발팀 전문가 UX**: 문구와 샘플은 Product ID, Block count, HF-EEODB, DTD, VIC, HDR Metadata, FreeSync, VRR, DSC, Checksum 같은 실제 EDID/HW 용어를 사용한다.
- **AI와 Tool의 분리**: Co-Pilot은 해석과 다음 행동 제안을 담당하고, Timing/Bandwidth/Checksum/Rule 판정은 Tool 카드로 분리해 보여준다.
- **사양서와 DDC의 대조**: Excel 사양서의 행과 실제 `.ddc` 파일을 비교해 누락, 불일치, 확인 필요 항목을 찾는다.
- **변형군 대응**: 하나의 모델에는 Normal, PBP, PIP, VRR, VRROFF, HDMI/DP 변형이 많으므로 Compare와 일괄 수정 UX가 중요하다.

---

## 2. 현재 작업 기준 폴더

현재 활성 프로토타입은 아래 폴더를 기준으로 본다.

```text
edid-platform-flow-v2/
```

이 폴더는 이전 초안을 백업에서 복구한 뒤, 오늘 작업으로 Workspace, Compare, Editor, Generation, Output, Co-Pilot 공통 패턴을 다시 정리한 v2 작업본이다.

---

## 3. 주요 화면

| 화면 | 파일 | 현재 역할 |
|---|---|---|
| Workspace | `edid-platform-flow-v2/EDID Workspace Board.html` | EDID Co-Pilot 안내가 있는 프로젝트 런처. 새 프로젝트 생성, 기존 프로젝트 불러오기, 추가된 프로젝트 선택을 담당 |
| Project | `edid-platform-flow-v2/EDID Project Overview.html` | 열린 프로젝트의 자료, 기준 EDID 세트, DDC 현황, Editor/Compare/Output 진입점을 보여주는 프로젝트 홈 |
| Generation | `edid-platform-flow-v2/EDID Generation Wizard v2.html` | 기준 EDID 세트 기반으로 신규 모델 전체 EDID 제품군 생성 계획, AI 초안 사양, 초안 DDC 파일 생성을 진행하는 화면 |
| Editor | `edid-platform-flow-v2/EDID Unified Editor.html` | 실제 EDID Block Field를 확인/수동 수정하고 여러 DDC 일괄 수정을 수행하는 화면 |
| Compare | `edid-platform-flow-v2/EDID Matrix Compare.html` | 여러 DDC를 Beyond Compare처럼 field 단위로 비교하는 화면 |
| Tools | `edid-platform-flow-v2/EDID Tool Center.html` | 제품개발 담당자가 자주 쓰는 CVT 1.2 Generator / Timing Calculator를 각각 독립 실행하는 실무 Tool 화면 |
| Output | `edid-platform-flow-v2/EDID Output Center.html` | 출력 전 검증과 `.ddc`, `.xml`, `.txt`, 결과 레포트 검증 전달 자료를 준비하는 화면 |

공통 IA는 다음 역할 흐름을 따른다.

```text
Workspace
  -> 새 프로젝트 생성 -> Generation
  -> 기존 프로젝트 불러오기 / 추가된 프로젝트 선택 -> Project
Generation
  -> 전체 초안 세트 생성 후 Project
Project
  -> Editor / Compare / Output
Editor / Compare / Tools / Output / Settings
```

Workspace는 프로젝트 수준의 컨텍스트만 보여주고, Generation 이후 화면은 가능한 한 같은 제품 컨텍스트를 유지한다.

```text
Project / Model / Interface Port / EDID 모드 / Version / Status
```

---

## 4. 현재 대표 시나리오

현재 프로토타입은 G93SC 자료를 기준으로 아래 4개 시나리오를 먼저 검증한다. Workspace는 분석 화면이 아니라 프로젝트 시작점이며, 생성은 Generation에서, 기존 프로젝트 재진입은 Project에서, 실제 DDC 확인과 수정은 Editor에서 시작한다.

### 4.1 신규 모델 EDID 제품군 자동 생성

Workspace에서 `새 프로젝트 생성`을 선택해 Generation으로 진입한다. Generation은 신규 모델 사양, 패널 타이밍, 기준 EDID 세트를 바탕으로 전체 EDID 제품군 초안 계획을 만들고, 사용자는 확인 필요 항목만 대화로 조정한다.

### 4.2 PBP(3440) 누락 EDID 생성

Workspace에서 새 프로젝트를 생성한 뒤 Generation에서 `LS49G93-H1-PBP(3440)` 생성 계획을 만든다. Co-Pilot은 기준 DDC와 사양서 값을 근거로 생성안을 제안하고, Editor에서 필드를 확인한 뒤 Compare와 Output으로 이어진다.

### 4.3 VRR / VRROFF 차이 검증

HDMI VRR/VRROFF의 Product ID, FreeSync/VRR bit, HDR/DSC, Block count 차이를 Compare에서 확인하고, Co-Pilot이 checklist rule 관점에서 의도된 차이와 확인 필요 항목을 설명한다.

### 4.4 색좌표 Project-wide 일괄 수정

Workspace에서 기존 프로젝트를 선택해 Project에서 DDC 현황을 확인하거나, Compare에서 여러 DDC에 동일해야 하는 Base Color Characteristics 차이를 확인한 뒤, Editor의 일괄 수정 모드에서 대상 DDC를 선택하고 적용 전 영향 미리보기 후 일괄 적용하는 흐름을 검토한다.

---

## 5. 문서 지도

| 문서 | 역할 |
|---|---|
| `docs/README.md` | 문서 지도. 문서 유형, 읽는 순서, active/archive 구분을 설명한다. |
| `docs/EDID_PLATFORM_PLAN.md` | 마스터 가이드. 목표, IA, Goal 1~4, 현재 상태와 다음 순서를 관리한다. |
| `docs/ia/WORKSPACE_IA_SPEC.md` | Workspace를 프로젝트 런처로 단순화하는 IA 사양이다. 새 프로젝트 생성은 Generation, 기존/추가 프로젝트는 Project로 연결한다. |
| `docs/ia/PROJECT_OVERVIEW_IA_SPEC.md` | Project를 열린 프로젝트의 자료/DDC 현황 홈으로 정의하는 IA 사양이다. 수정은 Editor, 비교는 Compare, 검증 전달은 Output으로 넘긴다. |
| `docs/specs/EDID_FAMILY_GENERATION_SPEC.md` | 기준 EDID 세트 기반 전체 EDID 제품군 자동 생성 상세 사양이다. |
| `docs/workflow-discovery.md` | 새 기능을 만들기 전 사용자, 업무 단계, 페인포인트, 성공 지표를 점검하는 체크리스트다. |
| `docs/WireFrame_Agent.md` | 와이어프레임 산출물 작성과 검수 기준이다. |
| `docs/domain/G93SC_EDID_KNOWLEDGE.md` | G93SC 실제 사양서, DDC/TXT/XML, 체크리스트에서 뽑은 도메인 지식이다. |
| `docs/reviews/POC_USER_REVIEW_20260521.md` | 2차 POC 판단과 실제 데이터 연동 전 검증 과제 기록이다. |
| `AGENTS.md` | Codex 작업 시작 순서와 프로젝트 작업 원칙을 담은 실행 가이드다. |

새 화면이나 큰 UX 결정을 만들기 전에는 `docs/EDID_PLATFORM_PLAN.md`를 먼저 읽고, 기능 추가가 필요한 경우 `docs/workflow-discovery.md`의 11문 체크리스트를 확인한다.

> `Knowledge/` 폴더의 실제 사양서, DDC, TXT, XML 원본 자료는 Git에 포함하지 않는 로컬 참고자료다. 공유 저장소에는 정리된 지식 문서인 `docs/domain/G93SC_EDID_KNOWLEDGE.md`만 포함한다.

---

## 6. 현재 우선순위

현재는 화면을 계속 늘리는 것보다, POC 사용자가 첫 화면에서 프로젝트를 시작하거나 여는 방법을 바로 이해하고, 이후 Project / Generation / Editor / Compare / Output으로 자연스럽게 이어지는지가 더 중요하다.

1. Workspace 첫 화면을 EDID Co-Pilot이 있는 프로젝트 런처로 단순화한다.
2. `새 프로젝트 생성 -> Generation`, `기존 프로젝트 불러오기 / 추가된 프로젝트 선택 -> Project` 경로를 명확히 한다.
3. Project를 열린 프로젝트의 자료/DDC 현황 홈으로 두고, 수정/비교/검증 전달은 후속 화면으로 넘긴다.
4. Generation 초반에 대화 기반 자동 변경 예시를 보여준다.
5. Editor, Compare, Output은 별도 결정 이력 카드보다 화면별 핵심 검증 근거를 본문에서 바로 보이게 한다.
6. Tools는 CVT 1.2 Generator와 Timing Calculator의 독립 실무 Tool 성격을 먼저 유지한다.
7. Co-Pilot의 `Alerts / Guide / Chat` 패턴과 AI/Tool 분리 규칙을 모든 화면에 유지한다.
8. 실제 데이터 연동 전까지는 G93SC 샘플을 기준으로 UX 의도를 명확히 보여준다.

---

## 7. 작업 시 주의

- HTML과 Markdown의 한글 인코딩이 깨지지 않도록 UTF-8 기준으로 다룬다.
- UI 수정 전에는 백업을 남긴다.
- Co-Pilot 문구는 한국어를 기본으로 하고, 모니터 EDID/HW 개발자가 실제로 쓰는 용어를 우선한다.
- `Review Gate` 같은 일반 소프트웨어 용어보다 `검증 전달`, `출력 패키지`, `사양서-파일 대조`, `Block 구성 확인` 같은 HW 업무 표현을 우선한다.

