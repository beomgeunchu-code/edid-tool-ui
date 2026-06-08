# Workflow Discovery Rule - 사용자/워크플로우 점검 가이드

> 마지막 업데이트: 2026-05-21
> 목적: 새 기능을 만들기 전에 `누가 / 언제 / 왜 / 어떻게` 쓰는지 먼저 확인하고, EDID 자동화 플랫폼의 실제 업무 적합성을 유지한다.

---

## 0. 이 문서를 언제 쓰는가

다음 상황에서는 이 문서를 먼저 확인한다.

- 새 화면을 추가할 때
- 새 Action 버튼을 추가할 때
- Co-Pilot 기능을 확장할 때
- 데이터 모델이나 상태 모델을 바꿀 때
- “이 기능이 지금 필요한가?”가 애매할 때

기능을 먼저 만들고 사용자를 맞추지 않는다. **사용자 시나리오에 빈자리가 있을 때만 기능을 추가한다.**

---

## 1. 현재 프로젝트 가설

현재 프로토타입은 아래 사용자를 1차 기준으로 삼는다.

| 항목 | 현재 가설 |
|---|---|
| Primary Persona | 모니터 제품개발 HW/EDID 담당자 또는 디스플레이 펌웨어 엔지니어 |
| 주요 업무 | 제품 사양서 기준 EDID 생성, DDC 검증, 변형군 비교, 일괄 수정, 산출물 전달 |
| EDID 전문성 | Field 의미와 byte 근거를 모두 확인해야 하는 중급 이상 사용자 |
| 주 사용 OS | Windows |
| 주 사용 언어 | 한국어 |
| 보조 사용자 | QA/검증 담당, 협력사 검증팀, 양산 적용 담당 |
| Anti-Persona | 일반 소비자, EDID와 무관한 HW 회로 설계자, 단순 PM 보고 사용자 |

---

## 2. WHAT - 다루는 데이터와 볼륨

아직 실제 인터뷰 기반 수치는 아니며, G93SC 샘플을 바탕으로 한 작업 가설이다.

| 질문 | 현재 가설 |
|---|---|
| 한 모델당 EDID 변형 수 | HDMI1/HDMI2/DP와 Normal/PBP/PIP/VRR/VRROFF 조합으로 20개 이상 가능. Generation의 기본 단위는 단일 EDID가 아니라 전체 EDID Family다 |
| 한 번에 비교해야 하는 DDC 수 | 2개 1:1 비교보다 4~9개 이상 Matrix 비교가 중요 |
| 반복 수정 대상 | 색좌표, Product ID, HDR Metadata, VRR/FreeSync, DSC, Block/Extension, Timing 관련 값 |
| 주요 source | Excel 사양서, Panel Timing 표, Interface capability, 실제 `.ddc`, Tool 변환 `.txt`, `.xml`, 체크리스트 |
| 가장 위험한 실수 | 사양서와 실제 DDC 불일치, Product ID 혼선, Block count/Extension Flag 차이, panel range 밖 timing 광고, compatibility timing 누락, checksum 누락 |

---

## 3. WHEN - EDID 업무 라이프사이클

현재 플랫폼은 아래 흐름 중 2~6번을 먼저 강하게 다룬다. 다만 신규 EDID 생성에서는 `[1] 모델 사양 결정`의 일부 입력값인 Panel Timing Profile과 Interface capability context를 Generation의 재료로 받아야 한다. Bypass/FRC는 별도 Scaler 입력이 아니라 Panel Timing과 EDID Timing 후보를 바탕으로 Tool이 판정한다.

```text
[1] 모델 사양 결정
[2] EDID 초안 작성
[3] 사양서-DDC 대조 및 내부 검증
[4] 변형군 비교
[5] 일괄 수정과 영향 확인
[6] 산출물 출력 및 검증 전달
[7] 회귀/CTS 검증
[8] 양산 후 이슈 대응
```

현재 약한 영역:

- `[1] 모델 사양 결정`: PM/HW 초기 사양 전체를 별도 화면으로 만들지는 않는다. 단, Panel Timing Profile과 Interface capability context는 Generation 입력 카드에서 확인하고, Frame Path 판정은 Tool 결과로 보여준다.
- `[7] 회귀/CTS 검증`: 현재는 checklist 샘플과 Tool 카드 수준이다.
- `[8] 양산 후 이슈 대응`: 현장 DDC를 받아 비교하는 시나리오는 아직 후순위다.

---

## 4. WHY - 우선 페인포인트

현재 프로토타입에서 우선적으로 해결할 페인포인트는 아래 4개다.

| 우선 | 페인포인트 | 현재 방식 | UX 대응 |
|---:|---|---|---|
| 1 | 256B/512B DDC를 눈으로 비교해야 함 | HEX 에디터, TXT, Excel 수동 비교 | Compare의 multi-DDC field diff Matrix |
| 2 | 사양서와 실제 DDC 일치 여부 확인이 어려움 | Excel과 파일을 별도로 열어 대조 | Generation / Compare의 spec row 기반 사양서-DDC 대조 |
| 3 | 신규 모델 전체 EDID 제품군 초안 작성이 오래 걸림 | 유사 모델 DDC를 EDID 항목별로 복사 후 수동 수정, Panel Timing과 EDID Timing 후보를 별도 해석 | Generation의 기준 EDID 세트 기반 EDID 제품군 자동 생성 + Panel Timing 기반 Timing/Frame Path 추천 |
| 4 | 동일 값을 여러 DDC에 반복 수정해야 함 | 파일별 수동 수정 | Editor 일괄 수정과 적용 전 영향 미리보기 |

후순위 페인포인트:

- 리뷰 타임라인과 승인 이력 관리
- 양산 후 field issue trace
- CTS/인증 예측 자동화

---

## 5. HOW - 성공 지표 초안

| 대상 | Before | After 목표 | 측정 방법 |
|---|---|---|---|
| DDC 비교 | 여러 파일을 수동 비교 | 주요 field 차이를 한 화면에서 확인 | 동일 DDC set 비교 시간 측정 |
| 사양서-DDC 대조 | Excel과 DDC를 따로 확인 | 누락/불일치/확인 필요 항목 자동 표시 | G93SC 샘플 EDID 항목 기준 검출률 |
| EDID 제품군 생성 | 기준 모델 파일들을 EDID 항목별로 복사 후 수동 수정 | 기준 EDID 세트 매칭 + Co-Pilot 제안 + Tool 검증 + 전문가 승인 | 신규 모델 전체 HDMI/DP EDID 제품군 생성 walkthrough |
| Panel 기반 Timing 추천 | 패널 사양서와 유사 EDID를 따로 보며 수동 판단 | 제품 핵심/호환/CTA VIC/확인 필요 timing을 분류 추천 | 신규 모델 생성 walkthrough, timing 채택/제외 이유 기록 |
| 일괄 수정 | 파일별 반복 입력 | 대상 DDC 선택 + 적용 전 영향 확인 | 색좌표 변경 시나리오 walkthrough |

---

## 6. 현재 대표 시나리오

POC 이후 검증된 핵심 흐름은 아래와 같다.

```text
Workspace에서 새 프로젝트 생성 또는 기존 프로젝트 선택
-> 신규 프로젝트는 Generation에서 AI 초안 사양 생성과 초안 DDC 파일 생성
-> 기존/추가 프로젝트는 Project Overview에서 자료와 DDC 현황 확인
-> Editor/Compare에서 field/byte 수정과 의도된 차이 근거 확인
-> Output에서 검증 전달 자료 완성
```

새 기능을 추가하기 전에 이 흐름이나 아래 대표 시나리오 중 어디를 강화하는지 먼저 확인한다.

### 6.0 Workspace 프로젝트 시작

```text
처음 실행
-> Workspace에서 새 프로젝트 생성 / 기존 프로젝트 불러오기 / 추가된 프로젝트 선택 중 하나를 고름
-> 새 프로젝트 생성은 Generation으로 이동
-> 기존 프로젝트 불러오기와 추가된 프로젝트 선택은 Project Overview로 이동
```

질문:

- 처음 실행했을 때 `새 프로젝트 생성`, `기존 프로젝트 불러오기`, `추가된 프로젝트 선택`만 한눈에 보이는가?
- 프로젝트가 없을 때 빈 상태가 복잡한 자료 준비가 아니라 `새 프로젝트 생성`과 `기존 프로젝트 불러오기`를 안내하는가?
- 신규 프로젝트 생성 시 Workspace에서 자료를 받지 않고 바로 Generation으로 이동하는가?
- 기존 프로젝트 불러오기나 이미 추가된 프로젝트 선택 시 Project Overview로 이동하는가?
- Workspace에 EDID Co-Pilot은 보이되, 자료 출처, 자동 대조 항목, 사양서 범위, Matrix, 업무 추천, Tool 근거가 노출되지 않는가?
- 프로젝트 목록의 상태는 `생성 중`, `편집 중`, `검증 완료`, `보관`처럼 가벼운 프로젝트 상태만 보여주는가?

### 6.1 PBP(3440) 누락 EDID 생성

```text
Workspace에서 새 프로젝트 생성 -> Generation -> Editor -> Compare -> Output
```

질문:

- 사양서에서 어떤 값이 생성 기준인가?
- 기준 DDC는 무엇인가?
- Product ID, timing, feature flag, block count는 어떻게 결정되는가?
- Tool 검증 결과와 AI 설명이 분리되어 보이는가?
- 최종 `.ddc`, `.xml`, `.txt`까지 이어지는가?

### 6.2 VRR / VRROFF 차이 검증

```text
Workspace에서 기존 프로젝트 선택 -> Project Overview -> Compare -> Output
```

질문:

- VRR ON/OFF의 Product ID, FreeSync, VRR, HDR, DSC 차이가 field 단위로 보이는가?
- Block count 차이를 즉시 오류가 아니라 확인 필요 항목으로 표현하는가?
- checklist rule은 중앙 표가 아니라 Co-Pilot 해석 근거로 쓰이는가?

### 6.3 색좌표 Project-wide 일괄 수정

```text
Workspace에서 기존 프로젝트 선택 -> Project Overview -> Editor 일괄 수정 -> 대상 DDC 선택 -> 적용 전 영향 미리보기 -> Compare / Output
```

질문:

- 어떤 DDC가 적용 대상인지 명확히 선택할 수 있는가?
- 적용 전 어떤 field/byte가 바뀌는지 보이는가?
- 적용 후 비교와 출력으로 이어질 수 있는가?

### 6.4 신규 모델 EDID 제품군 자동 생성

```text
Workspace에서 새 프로젝트 생성 -> Generation 생성 요청과 범위 확인 -> 생성 재료 준비(신규 모델 사양 + Panel Timing Profile + 기준 EDID 세트) -> 기준 EDID 자동 매칭 -> EDID 제품군 생성 계획 -> AI 초안 사양 생성(포트/EDID 항목별 compact 사양 보드) -> Co-Pilot Chat으로 사양 기준 질의/조정 -> 초안 DDC 파일명 설정과 생성 실행 -> Editor에서 이어서 수정 -> Compare 검토 -> Output 산출물 생성
```

질문:

- Workspace에서 새 프로젝트 생성 후 Generation으로 바로 진입하는가?
- 단일 EDID가 아니라 HDMI1/HDMI2/DP 전체 EDID 제품군이 생성 대상으로 보이는가?
- 신규 모델 사양의 EDID 항목과 기준 EDID 항목을 자동 매칭하고 confidence/reason을 보여주는가?
- Panel Timing Profile과 기준 EDID 세트 선택을 한 단계에서 자연스럽게 처리하는가?
- Panel Timing Profile을 어떤 방식으로 입력하는가? 표 붙여넣기, 이미지/PDF/Excel import, 직접 입력, 이전 프로젝트 복사 중 무엇이 현실적인가?
- Bypass/FRC 판정이 별도 사용자 입력이 아니라 Panel Timing과 EDID Timing 후보 기반 Tool trace로 보이는가?
- 기준 EDID 세트를 선택했을 때 AI가 Timing뿐 아니라 Product ID, Block 구조, CTA VIC, Audio, HDR/VRR/DSC, Checksum까지 기준본으로 쓰는 의도가 보이는가?
- Panel range 안이면 Bypass 가능, 수평 차이는 line-buffer 대응, 같은 H/V 비율 축소는 기본 scaling 대응이라는 ground rule이 실제 업무 판단과 맞는가?
- 상세 Tool trace에서 Bypass, FRC Lock, FRC Freerun, Review Required를 구분하는가?
- Co-Pilot이 제품 핵심 timing, 32:9 호환 timing, QHD/PBP/PC 호환 후보, CTA VIC/Source 호환 후보를 구분해서 추천하는가?
- 유사 모델의 CTA VIC, QHD/FHD compatibility timing을 자동 삭제하지 않고 확인 후보로 남기는가?
- Timing 후보가 Base DTD, CTA DTD, DisplayID Type I, CTA VIC 같은 실제 EDID 위치와 연결되어 추천되는가?
- Timing 외 Product ID, Base Block, CTA Extension, DisplayID, HF-EEODB, HDR, FreeSync/VRR, DSC, Audio, HF-VSDB, Extension Flag, Checksum도 함께 생성 계획에 포함되는가?
- Data Block별 자동 생성안에 대해 사용자가 Co-Pilot에게 `VRR payload는 전부 빼줘`, `VIC97은 인증 때문에 남겨줘`, `2Block으로 줄일 때 Extension Flag 영향은?`처럼 조정할 수 있는가?
- 사용자가 Co-Pilot에게 `FRC 없이 가능한 timing만 남겨줘`, `QHD 후보는 PBP용만 남겨줘`, `CTA VIC는 인증에 필요한 것만 유지해줘`처럼 자연스럽게 조정할 수 있는가?
- EDID 항목 선택 시 Pixel Clock, H/V Active, H/V Blank, FP, Sync Width, Polarity, EDID 반영 위치를 확인할 수 있는가?
- AI 초안 사양 생성 화면에서 포트, EDID 모드, Base/CTA/DisplayID Block별 사양서 초안을 compact하게 확인할 수 있는가?
- Co-Pilot Chat으로 `VRR과 VRROFF 차이`, `PBP HDR/VRR/DSC 제거 이유`, `PIP Timing 기준`, `VIC118 유지 여부`를 묻고 사양 초안을 조정할 수 있는가?
- Generation에서 준비한 Timing, CTA VIC, HDR/VRR/DSC 구성, Block 구성 상태가 먼저 Editor/Compare의 화면별 본문 근거로 이어지고, 검토 완료 후 Output 산출물 생성으로 넘어가는가?

### 6.5 실무 Timing Tool 독립 검산

```text
Tools -> CVT 1.2 Generator 또는 Timing Calculator 선택 -> timing/BW 입력 -> 계산 결과 확인 -> 필요 시 현재 EDID의 DTD/CTA/DisplayID field/byte 반영 위치 확인
```

질문:

- CVT 1.2 Generator와 Timing Calculator가 서로 강제 연결된 흐름처럼 보이지 않는가?
- CVT Generator에서 CVT Standard, CVT-RB, CVT-RBv2, Custom Timing을 구분할 수 있는가?
- Custom Timing에서 H/V blank, front porch, sync width, back porch를 수동 조절할 수 있는가?
- Timing Calculator가 해상도, refresh, bpc, color format, blanking, pixel clock, peak/line/active bandwidth, DP/HDMI 전송 여유를 빠르게 확인하게 해주는가?
- 자동화 로그나 결정 이력 카드가 기본 Tool 화면을 덮지 않고, CVT/Timing 계산을 독립적으로 사용할 수 있는가?

---

## 7. 새 기능 검토 11문 체크리스트

새 기능을 제안받으면 아래 11개 질문에 답한다.

- [ ] 이 기능을 누가 사용하는가?
- [ ] 그 사람이 하루 또는 프로젝트당 몇 번 이 기능을 쓰는가?
- [ ] 이 기능이 없으면 지금 어떻게 처리하는가?
- [ ] 이 기능이 어느 페인포인트를 해결하는가?
- [ ] 그 페인포인트가 현재 우선순위 안에 있는가?
- [ ] 성공 여부를 어떻게 측정할 것인가?
- [ ] 이 기능 없이도 현재 화면으로 우회할 수 있는가?
- [ ] 이 기능을 만들면 Workspace, Generation, Editor, Compare, Output 중 어느 화면에 영향을 주는가?
- [ ] 이 기능이 Workspace의 프로젝트 시작/선택, Generation 생성 계획 이해, 화면별 검증 근거 연결성을 강화하는가?
- [ ] 이 기능이 실무 계산 Tool의 독립 사용성을 해치지 않는가?
- [ ] 자동화 로그/결정 이력 카드가 실무 계산 Tool의 기본 화면을 덮지 않는가?

11개에 답하지 못하면 기능을 바로 만들지 않는다.

용어 체크는 모든 기능 검토에 함께 적용한다.

- [ ] 화면 전면 라벨과 버튼명이 HW 엔지니어가 실제로 쓰는 말인가?
- [ ] `Queue`, `Batch`, `Handoff` 같은 SW 중심 용어를 `확인 필요 항목`, `일괄 적용/수정`, `검증 전달/다음 검증으로 보내기`처럼 업무 용어로 바꿨는가?
- [ ] `Family`, `row`, `Variant`, `Policy` 같은 표현을 화면 전면에서 `EDID 제품군/세트`, `EDID 항목`, `EDID 모드`, `기준/적용 기준`으로 정리했는가?

---

## 8. 인터뷰/검증 액션 아이템

아래 항목은 아직 실제 사용자 검증이 필요하다.

- [ ] Primary Persona 후보 3명에게 30분 인터뷰
- [ ] 실제 하루 DDC 처리량, 한 모델당 EDID 모드 수, 비교 빈도 측정
- [ ] 위 페인포인트 우선순위 재정렬
- [ ] 대표 시나리오를 HTML 프로토타입으로 walkthrough
- [ ] Panel/TCON 담당자에게 Panel Timing Profile 입력 항목과 range 해석 검증
- [ ] Scaler/FW 담당자에게 Bypass/FRC ground rule과 같은 비율 scaling 정책 검증
- [ ] EDID/DDC 담당자에게 유사 모델 timing pool, CTA VIC, QHD 호환 timing 유지 정책 검증
- [ ] EDID/DDC 담당자에게 기준 EDID 항목과 신규 EDID 항목 자동 매칭 우선순위 검증
- [ ] Scaler/FW 담당자에게 FRC Lock/Freerun 판정 기준과 Tool화 범위 검증
- [ ] 사용자가 이해하지 못하는 용어와 버튼명 기록
- [ ] `docs/EDID_PLATFORM_PLAN.md`의 우선순위 업데이트

---

## 9. 살아있는 문서

이 문서는 고정 합의서가 아니라 계속 갱신하는 작업 도구다.

- 실제 인터뷰 수치가 생기면 §2를 업데이트한다.
- 우선순위가 바뀌면 §4를 업데이트한다.
- 새 대표 시나리오가 생기면 §6에 추가한다.
- 현재 Goal 1~4와 충돌하는 기능은 먼저 사용자와 우선순위를 합의한다.

