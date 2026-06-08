# EDID 제품군 자동 생성 설계사양서

> 버전: v0.1
> 작성일: 2026-05-19
> 목적: 기준 모델 EDID 세트를 기반으로 신규 모델의 전체 EDID 제품군을 자동 생성하기 위한 구현 직전 UX/데이터/Tool 설계
> 기준 자료: `docs/EDID_PLATFORM_PLAN.md`, `docs/domain/G93SC_EDID_KNOWLEDGE.md`, `docs/workflow-discovery.md`

---

## 1. 제품 목표

Generation은 단일 `.ddc` 생성 Wizard가 아니다. 신규 모델 하나에 필요한 HDMI1, HDMI2, DP 전체 EDID 제품군을 기준 모델에서 자동 파생하고, Panel Timing과 EDID Timing 후보 기반 Frame Path 판정을 반영해 Timing/Data Block/Checksum까지 생성하는 **EDID 제품군 자동 생성 플랫폼**이어야 한다.

우선순위는 아래와 같다.

1. **기준 모델 기반 전체 EDID 제품군 자동 생성**
   - 예: 모델 1개 -> HDMI1 9종, HDMI2 9종, DP 9종 수준의 전체 EDID 항목 생성 계획을 AI가 먼저 만든다.
   - 사용자는 20~30개 EDID를 하나씩 만들지 않는다.
   - Co-Pilot은 전체 계획표를 생성하고, 확인 필요한 EDID 항목만 확인 목록으로 모은다.

2. **Panel Timing / EDID Timing 기반 Frame Path 판정**
   - Panel Timing Profile은 모든 EDID 항목의 timing 가능 여부를 판단하는 필수 입력이다.
   - Bypass, FRC Lock, FRC Freerun, 확인 필요 판정은 사용자가 별도 Scaler 값을 넣는 방식이 아니라, 패널 사양과 EDID Timing 후보를 Tool이 비교해 산출한다.
   - EDID 위치인 Base DTD, CTA DTD, DisplayID Type I, CTA VIC, YCbCr 4:2:0 Map까지 함께 추천한다.

3. **Data Block 자동 구성**
   - Product ID, EDID Version, Block Count, Extension Flag, HF-EEODB, Base Block, CTA Extension, DisplayID, Audio, HF-VSDB, HDR, FreeSync/AMD VSDB, HDMI VRR, DSC, Checksum을 EDID 항목별로 추천한다.
   - Timing만 자동화하고 나머지는 수동 편집하는 구조는 목표가 아니다.

4. **전문가 승인형 자동화**
   - AI는 해석, 추천, 조율, 설명을 담당한다.
   - Tool은 parsing, timing 계산, bandwidth, block composition, checksum, rule 판정을 담당한다.
   - 최종 적용 전에는 field/byte/source trace를 전문가가 확인할 수 있어야 한다.

---

## 2. 대표 입력과 출력

### 2.1 입력

| 입력 | 설명 | 필수 여부 | 담당 |
|---|---|---:|---|
| 신규 모델 사양 | 신규 모델의 EDID 항목 계획표. Interface, Port, EDID 모드, Product ID, Preferred/Max, HDR/VRR/DSC 기준 포함 | 필수 | Spec Parser / User |
| 기준 모델 EDID 세트 | 유사 모델의 전체 `.ddc` 세트. HDMI/DP, Normal/PBP/PIP/VRR/VRROFF 포함 | 필수 | EDID Parser |
| Panel Timing Profile | Native, mode range, TH/TV min/typ/max, fDCLK/lane, panel interface | 필수 | Panel Timing Extractor |
| Interface Capability | HDMI FRL, DP version, DSC capability, color format, audio/video capability | 권장 | Spec / Tool |
| Checklist Rules | CTA VIC, YCbCr 4:2:0 map, AMD VSDB, ALLM, custom timing 등 rule context | 권장 | Rule Engine |

### 2.2 출력

| 출력 | 설명 |
|---|---|
| 전체 생성 계획표 | 신규 EDID 항목별 기준 EDID 항목 매칭, Product ID, Block, Timing, Data Block, 상태 |
| 확인 목록 | 확인 필요 EDID 항목과 field만 모은 작업 목록 |
| EDID 초안 세트 | EDID 항목별 `.ddc` 초안 buffer, `.xml`, `.txt` 변환 대상 |
| Tool 근거 | EDID 항목별 출처 근거, 계산, confidence, checksum 결과 |
| 비교 자료 | Base Model 대비 diff, Target Spec 대비 mismatch, 생성 의도 |
| 출력 자료 | `.ddc`, `.xml`, `.txt`, Release Note, 검증 전달 요약 |

---

## 3. 전체 Workflow

```text
0. 생성 목표 설정
   -> 신규 모델, interface/port/EDID 모드 범위, 생성 목표 확인

1. 생성 재료 준비
   -> Target Model Spec 불러오기
   -> Panel Timing Profile 입력/추출/확정
   -> 기준 모델 EDID 세트 선택

2. 기준 모델 자동 매칭
   -> 신규 EDID 항목과 기준 EDID 항목 자동 매칭
   -> EDID 항목별 신뢰도와 대체 후보 이유 표시

3. 전체 EDID 생성 계획
   -> 전체 EDID 항목 계획표에서 Product ID, Block, Timing, HDR/VRR/DSC 구성 기준 추천
   -> 확인 필요 EDID 항목만 확인 목록으로 분리

4. AI 초안 생성
   -> 포트/EDID 모드/Base/CTA/DisplayID Block별 사양서 초안 생성
   -> Timing, Data Block, 확인 필요 항목을 compact한 초안 표와 Chat으로 확인
   -> Bypass / FRC Lock / FRC Freerun / 확인 필요 판정

5. EDID 구성요소 검토
   -> Base Block, CTA Extension, DisplayID, Audio, HF-VSDB, HDR, VRR, DSC, Checksum 구성 추천

6. 개발자 확인 항목
   -> AI가 자동 확정하지 않은 EDID 항목/field만 대화로 조정
   -> 조정 이력과 이유를 초안 metadata에 저장

7. 초안 구성 결과
   -> Editor/Compare로 넘길 초안 구성과 확인 항목 정리
   -> 실제 `.ddc/.xml/.txt` 산출물 생성은 Output에서 수행

8. 비교 및 출력 준비
   -> Target Spec, Base Model, 생성 초안 diff 확인
   -> 검증 전달 산출물 생성
```

---

## 4. 화면 구조 사양

### 4.1 Step 0 - Model Generation Brief

목적: 사용자가 “EDID 하나 생성”이 아니라 “신규 모델 전체 EDID 제품군 생성”을 시작한다는 것을 즉시 이해한다.

Center UI:

| 영역 | 표시 내용 |
|---|---|
| 신규 모델 | 신규 모델명, project, panel native, interface 구성 |
| EDID 제품군 범위 | HDMI1/HDMI2/DP별 EDID 모드 항목 수 |
| 생성 목표 | 전체 생성, 누락 EDID 항목 생성, 특정 port만 재생성 중 선택 |
| 예상 산출물 | `.ddc` set, `.xml`, `.txt`, 결과 레포트, 비교 자료 |

Co-Pilot 문구 예:

```text
이 생성은 PBP(3440) 한 개 EDID가 아니라 신규 모델의 HDMI1/HDMI2/DP 전체 EDID 제품군을 생성하는 흐름입니다.
먼저 신규 모델 사양, Panel Timing, 기준 모델 EDID 세트를 준비하겠습니다. Bypass/FRC는 별도 입력이 아니라 패널 사양과 EDID Timing 후보로 Tool이 판정합니다.
```

POC 필수 설득 장면:

Step 0 또는 Step 1 오른쪽 Co-Pilot에는 대화가 실제 생성 계획을 바꾸는 짧은 데모를 고정 노출한다. 사용자는 자동 생성 흐름을 끝까지 읽기 전에, 대화가 Timing 후보, EDID 구성요소, 확인 항목, 초안 생성 가능 수에 어떤 영향을 주는지 먼저 봐야 한다.

```text
사용자: PBP 계열은 HDR/VRR/DSC 빼고 2Block 기준으로 만들어줘.
Co-Pilot: PBP/PIP 소형 EDID 6개에서 HDR/VRR/DSC 구성 제거 후보를 만들겠습니다.
적용 전: 확인 필요 6개, 초안 가능 21개
적용 후: 확인 필요 4개, 초안 가능 23개 예상
Tool 대기: Block Builder, Checksum Tool
```

데모 카드 구조:

| 단계 | 표시 내용 |
|---|---|
| 사용자 요청 | 실제 EDID 담당자가 말할 법한 한글 quick prompt |
| Co-Pilot 변경안 | 어떤 EDID 항목과 구성요소를 바꾸는지 |
| 적용 전/후 영향 | 확인 필요 수, 초안 가능 수, 개발자 검토 필요 수 변화 |
| Tool 대기 | Block Builder, Data Block Composer, Checksum Tool처럼 실행 대기 Tool |

화면 용어 원칙:

- 내부 설계 설명에서는 `Review Queue`, `Batch`, `Handoff`를 사용할 수 있지만, 사용자에게 직접 보이는 화면 라벨과 버튼명은 HW 엔지니어가 쓰는 업무 용어를 우선한다.
- Step 제목, 카드 제목, 버튼, Co-Pilot 문구는 `Target Spec`, `Base EDID Family`, `Policy Review`보다 `신규 모델 사양`, `기준 EDID 세트`, `기준 검토/구성 검토`를 우선한다.
- `Queue`는 `확인 필요 항목`, `검토 필요 항목`, `확인 목록`으로 표현한다.
- `Batch`는 `일괄 적용`, `일괄 수정`, `여러 DDC 일괄 처리`로 표현한다.
- `Handoff`는 `검증 전달`, `다음 검증으로 보내기`, `전달 데이터`로 표현한다.
- `Variant`는 화면 전면에서 `EDID 모드` 또는 `EDID 항목 종류`로 표현한다.
- `row`는 화면 전면에서 `EDID 항목`, `EDID 항목별`, `선택 EDID 항목`, `기준 EDID 항목`으로 표현한다.
- `Family`는 화면 전면에서 `EDID 제품군` 또는 `EDID 세트`로 표현한다. 기준본은 `기준 EDID 세트`, 생성 대상은 `전체 EDID 제품군`을 우선한다.
- `Target Spec`은 `신규 모델 사양`, `Base EDID Family`는 `기준 EDID 세트`, `Feature Payload`는 `HDR/VRR/DSC 구성`, `policy`는 `기준/적용 기준/구성 기준`, `source label`은 `출처 표기`, `fallback`은 `대체 후보`로 표현한다.

### 4.2 Step 1 - 생성 재료 준비

목적: AI가 고려할 모든 입력을 한 단계에서 확정하되, 사용자가 `무엇을 넣어야 하는지`, `무엇이 부족한지`, `다음 단계로 가도 되는지`를 먼저 이해하게 한다.

Step 1은 source와 Tool 근거를 많이 보여주는 화면이 아니라, `생성 재료 준비 체크리스트`여야 한다. 기본 화면은 아래 3단 구조로 구성한다.

```text
상단: 생성 재료 준비 상태 요약
중앙: 3개 재료 카드
하단: AI 추출값 / Tool 검증 근거 접힘 영역
```

상단 상태 요약:

| 재료 | 상태 | 사용자에게 보여줄 의미 |
|---|---|---|
| 신규 모델 사양 | 준비 완료 | HDMI1/HDMI2/DP 전체 EDID 항목을 읽었고 EDID 제품군 범위를 만들 수 있음 |
| 패널 타이밍 | 확인 필요 | AI가 읽은 TH/TV/fDCLK 값이 실제 패널 사양서와 맞는지 확인 필요 |
| 기준 모델 EDID 세트 | 준비 완료 | 유사 모델 HDMI/DP 전체 DDC set을 기준본으로 사용할 수 있음 |

다음 조치 문구 예:

```text
패널 타이밍을 확정하면 Co-Pilot이 기준 모델 자동 매칭을 실행하고 전체 EDID 생성 계획을 만들 수 있습니다.
```

중앙 3개 재료 카드:

| 카드 | 사용자가 넣는 것 | AI가 읽은 내용 | 사용자 확인 필요 | 다음에 쓰이는 곳 |
|---|---|---|---|---|
| 신규 모델 사양 | 신규 모델 EDID 항목 계획표, Product ID, Preferred/Max, Block/HDR/VRR/DSC 기준 | HDMI1 9 / HDMI2 9 / DP 9, EDID 모드별 항목 범위 | Product ID 패턴과 누락 EDID 항목 여부 | 전체 EDID 제품군 범위, 신규 EDID 항목 생성 |
| 패널 타이밍 | 패널 사양서 표, Excel, PDF, 이미지, 이전 Profile | 5120x1440 / 240~47Hz / TH, TV / fDCLK | MAX240 / MAX120 / MAX60 값이 사양서와 맞는지 확인 | Timing 추천, Bypass/FRC 판단 |
| 기준 모델 EDID 세트 | 유사 모델의 HDMI/DP 전체 DDC 세트 | HDMI 18개, DP 9개, Base/CTA/DisplayID Block, Timing 후보군 | 기준 모델로 사용할지 확인 | 기준 모델 자동 매칭, Timing 후보, Data Block 추천 |

패널 타이밍 카드는 단순 상태 카드로 끝나지 않고 아래의 입력/추출/검증/확정 흐름을 가진다.

| 단계 | UI | 설명 |
|---|---|---|
| 입력 | 패널 표 붙여넣기 / 이미지·PDF·Excel 불러오기 / 직접 입력 / 이전 Profile 복사 | 사용자가 가장 현실적인 방식으로 패널 사양서를 넣는다 |
| AI 추출 | MAX240/MAX120/MAX60 preview table | Resolution, Hz range, TH, TV, fDCLK/lane을 AI가 읽어 표시한다 |
| Tool 검증 | Panel Timing Validator | TH=THD+THB, TV=TVD+TVB, fDCLK/lane, panel envelope를 검증한다 |
| 사용자 확정 | 원본 대조 / 수정 / 확정 | 확정된 값만 Timing 추천과 Frame Path 판정에 사용한다 |

패널 타이밍 추출 Preview 예:

| Panel Mode | Resolution | Hz Range | TH Min/Typ/Max | TV Min/Typ/Max | fDCLK/lane | 상태 |
|---|---|---|---|---|---|---|
| MAX240 | 5120x1440 | 240~47Hz | 5536 / 5600 / 5664 | 1612 / 1620 / 8263 | 68.04 MHz typ | 확인 필요 |
| MAX120 | 5120x1440 | 120~47Hz | 11136 / 11200 / 11264 | 1612 / 1620 / 4136 | 68.04 MHz typ | 확인 필요 |
| MAX60 | 5120x1440 | 60~47Hz | 22336 / 22400 / 22464 | 1612 / 1620 / 2068 | 68.04 MHz typ | 확인 필요 |

Bypass/FRC는 Step 1에서 별도 입력으로 확정하지 않는다. AI 초안 생성 전후에 패널 타이밍과 EDID Timing 후보를 기준으로 `Frame Path Classifier`가 자동 판정하며, Step 4에서는 결과를 사양서 초안의 보조 근거로 확인한다.

하단의 `AI 추출값 / Tool 검증 근거 보기`는 접힘 영역으로 둔다. 기본 화면에서는 사용자의 다음 행동이 먼저 보여야 하며, Tool 근거는 필요할 때만 펼쳐본다.

용어 규칙:

- `Target Model Spec` 대신 `신규 모델 사양`
- `Panel Timing Extract Preview` 대신 `AI가 읽은 패널 타이밍`
- `Confirmed Panel Timing Profile` 대신 `확정된 패널 타이밍`
- `Frame Path Classifier`: 사용자가 넣는 재료가 아니라 패널 사양 + EDID Timing 후보 기반 Tool 판정
- `Base Model EDID Family` 대신 `기준 모델 EDID 세트`
- `Source Readiness` 대신 `생성 재료 준비 상태`
- `Base EDID Row`: 내부 데이터 모델명으로만 사용하고, 화면에는 특정 신규 EDID 항목에 매칭되는 `기준 EDID 항목`으로 표현

Base Model 추천 기준:

| 점수 요소 | 설명 |
|---|---|
| 모델 유사도 | 같은 제품군 또는 panel family |
| Interface match | HDMI/DP, port 구조 일치 |
| EDID 모드 보유 범위 | Normal/PBP/PIP/VRR/VRROFF EDID 항목 보유 |
| Timing 후보군 풍부도 | native, same-ratio, QHD/PBP, CTA VIC 보유 |
| HDR/VRR/DSC 유사도 | HDR, VRR, FreeSync, DSC, Audio, HF-VSDB 유사성 |
| Block structure | Base+CTA, DisplayID, HF-EEODB 구성 유사성 |
| Validation history | checksum valid, release note 이슈 해결 이력 |

### 4.3 Step 2 - 기준 모델 자동 매칭

목적: 신규 모델 EDID 항목 전체를 기준 EDID 항목과 자동 매칭한다.

Step 2는 두 층으로 구성한다.

1. 기준 모델 추천 근거
2. 신규 EDID 항목과 기준 EDID 항목 매칭

기준 모델 추천 근거는 EDID 항목 매칭 전에 사용자가 `왜 이 모델을 기준본으로 쓰는지` 납득하게 하는 영역이다.

| 후보 모델 | 유사도 | Port/EDID 모드 보유 범위 | Timing 후보군 | HDR/VRR/DSC 유사도 | Block 구조 | AI 추천 |
|---|---:|---|---|---|---|---|
| G93SC EDID 세트 | 0.92 | HDMI1/HDMI2/DP, 27개 EDID 항목 | 5120x1440, 3840x1080, QHD, CTA VIC | HDR/VRR/FreeSync/DSC 유사 | Base + CTA + DisplayID/HF-EEODB 보유 | 기준본 추천 |
| 동일 패널 이전 Project | 0.81 | HDMI/DP 일부 EDID 모드 부족 | Native/QHD 충분, PIP 출처 부족 | VRR 기준 일부 다름 | DisplayID 보유 범위 제한 | 대체 후보 |
| DP 중심 유사 모델 | 0.68 | HDMI FRL/HF-VSDB 부족 | DP high-refresh 중심 | HDMI 입력 호환성 낮음 | CTA/HF-VSDB 차이 큼 | 대체 우선순위 낮음 |

Matrix columns:

```text
신규 Port
EDID 모드
신규 Product ID
신규 Preferred / Max
추천 기준 EDID 항목
매칭 신뢰도
Why this base
대체 후보
Review Status
```

매칭 우선순위:

1. 같은 interface + 같은 port + 같은 EDID 모드
2. 같은 interface + 같은 EDID 모드
3. 같은 EDID 모드 계열
4. 같은 preferred/max timing family
5. HDR/VRR/DSC 기준이 가장 유사한 EDID 항목
6. Timing 후보군이 가장 풍부한 EDID 항목

예외:

- VRR 기준본을 PBP 대상에 사용할 수는 있지만, 이 경우 Timing 후보군은 참고하고 HDR/VRR/DSC 구성은 제거 후보가 된다.
- DP 기준본을 HDMI 대상에 쓰는 것은 대체 우선순위 최하위다. CTA/HF-VSDB/FRL이 다르므로 `확인 필요`가 기본이다.
- Block count가 다른 EDID 항목을 기준본으로 삼을 수는 있지만, Extension Flag/HF-EEODB/Checksum은 반드시 재계산한다.

### 4.4 Step 3 - 전체 EDID 생성 계획

목적: 전체 EDID 제품군 생성 계획을 한 화면에서 보고, 예외만 다룬다.

Step 3는 상세 편집표가 아니라 `AI 생성 계획`을 개발자가 이해하는 화면이어야 한다. 사용자는 AI가 어떤 기준 DDC에서 출발해 무엇을 복사하고 무엇을 바꾸려 하는지 확인하고, 자동 확정하지 않은 항목만 개발자 검토 대상으로 본다. Step 3에서는 값을 적용하지 않고, 궁금한 기준은 우측 Co-Pilot Chat에 질문한다.

| 요약 항목 | 예시 | 의미 |
|---|---:|---|
| 전체 초안 대상 | 27 | HDMI1 9, HDMI2 9, DP 9 |
| 생성 가능 | 21 | 기준 DDC와 신규 사양 기준이 맞아 초안 생성 준비가 된 EDID 항목 |
| 개발자 검토 필요 | 5 | Block, VRR 제거 기준, CTA VIC, DSC처럼 AI가 자동 확정하지 않는 항목 |
| 기준 출처 확인 | 1 | HDMI2 출처 표기처럼 실제 파일/사양서 출처 확인이 필요한 항목 |
| Checksum 대기 | 27 | byte buffer 생성 후 Tool 실행 |

기본 화면 구조:

```text
AI 생성 계획 준비 상태
Workspace 요청 항목
선택 항목 생성 방식
전체 EDID 생성 계획표
개발자 검토 필요
Co-Pilot Chat에 물어볼 것
AI 준비 근거 요약
```

전체 EDID 생성 계획표 columns:

```text
EDID 항목
기준 EDID
생성 방식
바꿀 내용
상태
조치
```

상태:

| 상태 | 의미 |
|---|---|
| 생성 가능 | 기준 DDC와 신규 사양 기준이 맞아 초안 생성 준비가 된 상태 |
| 개발자 검토 필요 | AI가 자동 확정하지 않고 담당자가 기준을 확인해야 하는 상태 |
| 기준 출처 확인 | 기준 EDID 세트, 사양서 row, 실제 DDC 출처 확인이 필요한 상태 |
| 제외 | 이번 생성 대상에서 제외 |

UX 원칙:

- 기본 화면은 `AI 생성 계획 준비 상태`로 시작한다.
- 사용자가 Workspace에서 들어온 요청 항목을 먼저 보도록 `Workspace 요청 항목`을 전면에 둔다.
- `선택 항목 생성 방식`은 선택한 EDID 항목을 어떤 기준 DDC에서 출발해 어떻게 만들지 보여준다.
- `전체 EDID 생성 계획표`는 6개 컬럼만 보여주고, Port/EDID 모드별 상세는 필요할 때만 펼친다.
- `개발자 검토 필요` 섹션은 AI가 자동 확정하지 않은 항목만 모은다.
- 이전 우선 검토 카드와 적용 미리보기는 Step 3 전면에서 제거한다.
- 기준 DDC 선택 이유, 유지/제거 기준, 위험 항목은 우측 Co-Pilot Chat으로 질문한다.
- Product ID, Block, Timing, Data Block, Frame Path 전체 상세는 접힘 영역에서 필요할 때만 펼친다.
- 계획표의 조치 버튼은 `Timing 근거`, `구성 검토`, `검토 항목`, `생성 조건`처럼 다음 단계와 연결되어야 한다.
- Step 3 상태 표현은 `생성 가능`, `개발자 검토 필요`, `기준 출처 확인`으로 통일한다.

### 4.5 Step 4 - AI 초안 생성

목적: Step 3의 AI 생성 계획을 바탕으로 포트/EDID 모드/Base/CTA/DisplayID Block별 EDID 사양서 초안을 생성하고, 개발자가 한눈에 확인할 수 있는 compact spec view로 보여준다.

Step 4는 `타이밍 기준 검토` 화면이 아니다. Timing, Data Block, Frame Path, CTA VIC 같은 근거는 초안 사양서 안에 녹아 들어가고, 사용자는 전체 Excel 사양서를 다시 보는 대신 핵심 구조와 개발자 확인 항목만 본다.

Step 4의 UX 목표는 사용자가 아래 인과 흐름을 이해하게 하는 것이다.

```text
AI 생성 계획 확인
  + 기준 EDID 세트 선택
  + 신규 모델 사양 / Panel Timing Profile
  + Checklist / CTA VIC / QHD 호환 후보
  -> AI가 포트/EDID 모드별 사양서 초안 생성
  -> Base Block / CTA / DisplayID 구성과 유지/수정/제외 기준 표시
  -> 자동 확정하지 않은 VIC/HF-VSDB/Block 기준만 개발자 확인 항목으로 분리
  -> 세부 이유나 변경 요청은 오른쪽 Co-Pilot Chat으로 처리
```

#### 4.5.0 기본 화면 구조

```text
상단: AI 초안 생성 목적과 전체 상태
중앙: Port / EDID 모드 / 보기 기준 strip
중앙: 포트별 EDID 사양서 초안 compact table
중앙: 선택 EDID Block 요약
중앙: 개발자 확인 필요 항목
우측: EDID Co-Pilot Chat 예시와 quick prompt
```

Step 4에서 파일 출력 버튼은 두지 않는다. `.ddc`, `.xml`, `.txt`, Release Note 생성은 Output의 책임이다. Step 4의 버튼은 `초안 설명`, `기준 DDC와 다른 점`, `확인 항목만 보기`, `초안 구성 결과 확인`처럼 검토와 질문 중심이어야 한다.

#### 4.5.1 AI 초안 생성 요약

Step 4 상단에는 AI가 전체 후보를 분석해 사양서 초안을 구성했다는 느낌을 주는 summary를 둔다. 기본 화면은 아래 항목을 먼저 보이고, Base EDID 후보 수, 신규 생성 후보 수, CTA VIC / Checklist 후보 수 같은 세부 통계는 접힘 근거 또는 Chat에서 확인한다.

| Summary 항목 | 예시 | 의미 |
|---|---:|---|
| 후보 수집 완료 | 18 | Target, Panel, Base EDID, Checklist, CTA VIC에서 수집한 후보 |
| AI 적용 추천 | 9 | Preferred, Max, 호환 Timing으로 바로 반영 가능한 후보 |
| 사용자 확인 | 6 | QHD 목적, CTA VIC 출처처럼 사람이 결정할 후보 |
| 제외 후보 | 3 | 목적 불일치 또는 FRC 가능성이 큰 후보 |
| Tool 판정 | 7/2 | Bypass 가능 / FRC 필요 후보 수 |

#### 4.5.2 Timing 출처 추적

Timing 후보는 반드시 출처 근거를 가진다. 단, `Panel Native`, `기준 EDID 전체 Timing Pool`, `Checklist 후보` 같은 전역 기준과 `현재 선택 EDID 항목`의 timing source를 한 표에 섞으면 사용자가 혼란스러울 수 있으므로 `전체 기준 출처`와 `선택 EDID 항목 출처`를 구분한다.

| 구분 | Source | 가져온 값 | AI 해석 | Tool 검증 | 다음 사용처 | 상태 |
|---|---|---|---|---|---|---|
| 전체 기준 출처 | Panel Native | 5120x1440, 240~47Hz, TH/TV range | 패널 전체 timing envelope | Panel Timing Validator PASS | Panel range와 Bypass 가능성 판단 | 확정 |
| 전체 기준 출처 | 기준 EDID 전체 Timing Pool | 5120x1440 / 3840x1080 / QHD / CTA VIC | 유사 모델 호환 timing 후보 | EDID Timing Parser PASS | Timing 후보 결정표의 source 후보 | 추천 |
| 전체 기준 출처 | Checklist / CTA VIC 후보 | VIC97/96, 63/16/31, VIC118 | 인증/Source 호환성 후보 | CTA VIC Parser 출처 분리 | CTA VDB / YCbCr 4:2:0 Map 확인 목록 | 확인 필요 |
| 선택 EDID 항목 출처 | HDMI1 PBP(3440) 신규 모델 사양 | 3440x1440@60 Preferred / @120 Max | 현재 선택 EDID 항목 핵심 timing | Timing Encoder 필요 | Base DTD / CTA DTD 후보 | 준비 완료 |
| 선택 EDID 항목 출처 | 매칭된 기준 EDID 항목 | G93SC-H1-PBP(3440) | PBP 계열 2Block 기준본 | 기준 EDID 세트 Parser PASS | Product/Block/Timing/Data Block 추천 | 추천 |
| Tool Derived | Frame Path 판정 | 패널 사양 + EDID Timing 후보 | Bypass/FRC 라벨 산출 | Frame Path Classifier | 확인 목록 또는 추천 적용 | 후보별 판정 |

#### 4.5.3 AI Timing 추천 과정

AI 추천 과정은 단계형 카드로 보여준다. 이 영역은 AI가 임의로 추측한 결과가 아니라, AI가 workflow를 구성하고 Tool이 검증한다는 점을 드러낸다.

| 단계 | 이름 | 설명 | Tool / 근거 |
|---:|---|---|---|
| 1 | 후보 수집 | Target Spec, Base EDID DTD/DisplayID/CTA VIC, Checklist, Panel native에서 후보 수집 | EDID Timing Parser |
| 2 | 후보 정규화 | 해상도, refresh, Pixel Clock, H/V Total, EDID source 위치 기준으로 중복 정리 | Timing Encoder |
| 3 | Panel Range 검증 | TH/TV, refresh range, fDCLK/lane 기준으로 Panel Timing Validator 실행 | Panel Timing Validator |
| 4 | Frame Path 판정 | 패널 사양과 EDID Timing 후보 기준으로 Bypass/FRC/확인 필요 분류 | Frame Path Classifier |
| 5 | EDID 위치 추천 | Base DTD, CTA DTD, DisplayID Type I, CTA VDB, YCbCr 4:2:0 Map 중 반영 위치 추천 | Placement Planner |
| 6 | 확인 목록 분리 | CTA VIC 충돌, FRC 판단 불명확, 정책 후보를 확인 목록으로 이동 | 확인 항목 분류 |

#### 4.5.4 Timing 후보 결정표

Timing 후보 결정표는 화면 과밀을 막기 위해 기본 표시 컬럼과 접힘 근거 컬럼을 분리한다.

기본 표시 컬럼:

```text
추천 묶음
대표 Timing
Tool 판단
EDID 반영 위치
상태
사용자 결정
다음 반영
```

접힘 근거 영역:

```text
Source
추천 목적
Frame Path
상세 Timing
Pixel Clock / porch / total / polarity
Source block / byte offset
Tool trace
```

후보 그룹:

| 후보 그룹 | 예시 | 기본 처리 |
|---|---|---|
| 제품 핵심 Timing | 3440x1440@60/120 | 추천 적용 |
| Panel Native / Max Timing | 5120x1440@240 | native/max reference, EDID 항목 기준 확인 |
| 같은 비율 축소 호환 Timing | 3840x1080@60/120/240 | Bypass 가능 후보 |
| QHD / PBP / PC 호환 Timing | 2560x1440@60/120/240 | PBP/PC 목적 확인 |
| HDMI / Source CTA VIC | VIC 97/96, 63/16/31 | Base source 유지 후보 |
| Checklist 후보 | VIC118 | 인증 목적 확인 후보 |
| 확인 필요 / 제외 권장 | 1920x1080@240 등 | 확인 목록 또는 제외 |

추천 상태는 `추천 적용`, `확인 필요`, `제외 권장`, `보류`를 사용한다. 사용자 결정은 `채택`, `채택 후보`, `보류`, `제외`, `확인 항목 이동`을 사용한다.

`다음 반영`은 사용자의 선택이 전체 생성 흐름에 어디로 연결되는지 보여준다.

| 사용자 결정 | 반영 결과 |
|---|---|
| 채택 | Step 3 Timing Plan 반영 |
| 채택 후보 | Step 3 호환 Timing 후보 유지 |
| 확인 항목 이동 | Step 6 Timing 확인 또는 CTA/VIC 확인으로 이동 |
| 보류 | Co-Pilot 재검토 필요 |
| 제외 | 초안 세트에서 제외 |

#### 4.5.5 Timing 상세 / 추천 이유

상세 영역은 기본 화면에 항상 펼쳐두지 않고, `선택 Timing 상세 미리보기` 또는 `추천 근거 자세히 보기` 접힘 영역에서 제공한다. 필수 필드는 아래와 같다.

```text
Pixel Clock
H Active
H Front Porch
H Sync Width
H Back Porch
H Total
V Active
V Front Porch
V Sync Width
V Back Porch
V Total
Refresh Rate
H Frequency
Sync Polarity
Scan Type
EDID Encoding Type
Source Block
Byte Offset
EDID 반영 위치
Tool 근거
추천 이유
```

`Tool 근거`와 `추천 이유`는 분리한다. Tool 근거는 계산/검증 근거이고, 추천 이유는 사용자가 판단할 수 있도록 요약된 설명이다.

예:

```text
Tool 근거: Panel Timing Validator PASS · Frame Path Classifier PASS
추천 이유: Target Spec의 Max Timing과 일치하고 Panel range 안에 있음
```

추천 이유 예:

- Target Spec의 Max Timing과 일치한다.
- Panel MAX240 range 안에 있다.
- 기준 EDID 세트에서 동일 계열 DisplayID Type I timing이 존재한다.
- 패널 사양과 EDID Timing 후보 기준으로 frame-sync bypass 가능 후보이다.
- Base EDID source에는 없고 checklist/인증 후보이므로 확인 목록에 둔다.

#### 4.5.6 Co-Pilot 조정 Prompt

Step 4의 Co-Pilot은 AI 초안의 구성 이유, 기준 DDC에서 상속한 항목, 신규 사양으로 바뀐 항목, 자동 확정하지 않은 항목을 설명해야 한다. Quick prompt 예시는 아래와 같다.

```text
HDMI1 PBP(3440) 초안 설명해줘
VRR과 VRROFF 차이만 보여줘
기준 EDID에서 온 항목만 보여줘
VIC118은 왜 확인 필요야?
PBP 계열 HDR/VRR/DSC 제외 기준 보여줘
이 초안에서 Base Block과 CTA Block이 어떻게 나뉘어?
HDMI2는 HDMI1 초안을 어떻게 재사용해?
DP는 왜 DisplayID 중심으로 구성했어?
초안 구성 결과로 넘길 항목만 보여줘
```

Timing 후보 그룹:

| 그룹 | 예시 | 목적 |
|---|---|---|
| 제품 핵심 Timing | Preferred, Max timing | 사양서 핵심 |
| 같은 비율 호환 | 3840x1080 for 5120x1440 panel | scaler 기본 scaling/bypass 후보 |
| QHD/PBP/PC 호환 | 2560x1440 60/120/240 | PC/PBP 호환 |
| HDMI/Source CTA VIC | VIC 97/96, 63/16/31, checklist VIC 118 | source/console/인증 호환 |
| 제외/확인 후보 | 1920x1080@240 등 | 정책 확인 또는 제외 |

EDID 위치 추천:

| 위치 | 사용 조건 |
|---|---|
| Base DTD | Preferred timing, OS/기본 인식에 중요한 timing |
| CTA DTD | HDMI/CTA extension의 max 또는 target timing |
| DisplayID Type I | 고해상도/high refresh 상세 timing |
| CTA Video Data Block | VIC 기반 source compatibility |
| YCbCr 4:2:0 Capability Map | VIC별 4:2:0 capability가 필요한 HDMI 호환 |

Detailed Timing fields:

```text
Pixel Clock
H Active
H Front Porch
H Sync Width
H Back Porch
H Total
V Active
V Front Porch
V Sync Width
V Back Porch
V Total
Refresh Rate
H Frequency
Sync Polarity
Scan Type
EDID Encoding Type
Source Block
Byte Offset
```

Frame path 판정:

| 상세 판정 | 기본 UI 라벨 | 조건 |
|---|---|---|
| Bypass | Bypass 가능 | Panel range 안, scaler가 frame-sync 유지 가능 |
| Bypass via same-ratio scaling | Bypass 가능 | H/V가 panel native와 같은 비율로 축소되고 scaler 기본 scaling 가능 |
| FRC Lock | FRC 필요 | frame cadence 변환이 필요하지만 input/output lock 조건이 명확함 |
| FRC Freerun | FRC 필요 | input/output cadence가 독립 동작하거나 freerun 가능성이 있음 |
| Review Required | 확인 필요 | Frame Path 판정, source 호환 목적, panel range 판단이 불충분 |
| Exclude Recommended | 제외 권장 | target policy와 맞지 않거나 품질/검증 리스크가 큼 |

주의:

- 기본 Matrix에는 `Bypass 가능`, `FRC 필요`, `확인 필요`, `제외 권장`만 노출한다.
- 상세 drawer 또는 Tool trace에는 `Bypass`, `FRC Lock`, `FRC Freerun`을 노출한다.
- Horizontal 차이와 vertical/frame cadence 변경은 별도 입력이 아니라 Frame Path Classifier의 후보별 판정 결과로 확인한다.

### 4.6 Step 5 - EDID 구성요소 검토

목적: Timing 이외의 모든 EDID 구성요소를 자동 생성 대상으로 다룬다.

Step 5는 `EDID에는 Timing 외에도 많은 구성요소가 있다`는 사실을 화면에서 선명하게 보여주되, EDID 편집기처럼 모든 field를 전면에 펼치지 않는다. 기본 화면은 AI가 기준 EDID 세트의 구성요소를 어떻게 자동 분류했는지와 사용자가 무엇만 결정하면 되는지를 먼저 보여준다.

기본 화면 구조:

```text
상단: EDID 구성요소 추천 요약
중앙: 선택 EDID 항목 구성 영향
중앙: EDID 구성 추천 묶음표
접힘: EDID 모드별 구성 기준
접힘: 선택 구성요소 상세 / 추천 이유
접힘: EDID 구성 Source Trace / Tool 상세
```

상단에는 유지/수정/제거 후보/사용자 확인/재계산 요약을 둔다.

| 분류 | 예시 개수 | 의미 |
|---|---:|---|
| 유지 | 18 | Base EDID에서 그대로 상속 |
| 수정 | 9 | Product ID, DTD, Block 정책 변경 |
| 제거 후보 | 6 | PBP의 HDR/VRR/DSC 구성 제거 |
| 사용자 확인 | 5 | CTA VIC, HF-VSDB, AMD VSDB 등 |
| 재계산 | 27 | Extension Flag, Checksum |

EDID 구성 plan은 접힘 근거에서 아래 범위를 확인할 수 있어야 한다.

| 영역 | 생성/검토 항목 |
|---|---|
| Base Block | Header, Manufacturer ID, Product ID, Serial, Week/Year, EDID Version, Basic Display, Color Characteristics, Established/Standard Timing, Base DTD, Range Limit, Monitor Name, Extension Flag, Checksum |
| CTA Extension | CTA Header, DTD offset, Native DTD count, Video Data Block, Audio Data Block, Speaker Allocation, HDMI VSDB, HF-VSDB, HDR Static Metadata, YCbCr capability, DSC 구성, Checksum |
| DisplayID | Product Identification, Display Parameters, Type I timing, CTA replacement/extension relationship, checksum |
| HDR/VRR/DSC 구성 | HDR, HDR10+, FreeSync, AMD VSDB, HDMI VRR, DSC, ALLM, MCCS, FRL |
| File/Package | `.ddc`, `.xml`, `.txt`, release note, compare metadata |

EDID 구성 추천 묶음표는 아래 7개 컬럼만 기본 노출한다. `Base 값`, 세부 field, source, byte 영향은 접힘형 Source Trace에서 확인하고, 기본 결정표는 사용자의 결정과 다음 반영을 우선한다.

```text
구성 묶음
대상 Block
AI 추천
Tool 근거
상태
사용자 결정
다음 반영
```

예:

| 구성 묶음 | 대상 Block | AI 추천 | Tool 근거 | 상태 | 사용자 결정 | 다음 반영 |
|---|---|---|---|---|---|---|
| Base Block | Product ID | PBP(3440) 신규 Product ID 745F로 수정 | 신규 모델 사양 Parser PASS | 수정 | 채택 | Block0 Product ID byte 변경 |
| CTA Extension | CTA VIC / YCbCr 4:2:0 Map | 기준본 출처와 checklist 후보 분리 | CTA VIC Parser 확인 | 확인 항목 | 확인 항목 이동 | Step 4C CTA/VIC 확인 이동 |
| HDR/VRR/DSC 구성 | HDR Static Metadata | PBP EDID 항목은 제거 후보 | HDR Parser PASS | 제거 권장 | 채택 후보 | CTA HDR block 제거 후보로 저장 |
| HDR/VRR/DSC 구성 | FreeSync / AMD VSDB / HDMI VRR | PBP 제거, VRR 유지, VRROFF 제거 | Data Block Composer + Checklist #14 확인 | 사용자 확인 | 확인 항목 이동 | EDID 모드별 구성 기준 결정 이력 반영 |
| File | Checksum | 모든 EDID 항목 재계산 | Checksum Tool Pending | 생성 후 실행 | 대기 | Step 7 Checksum Valid 전환 |

선택 항목 상세는 기본적으로 접어두고 필요할 때 2~3개 preview를 보여준다.

| 상세 Preview | 보여줄 내용 |
|---|---|
| CTA VIC / YCbCr 4:2:0 Map | Base source VIC와 checklist 후보를 분리하고, 자동 삭제하지 않는 이유를 설명 |
| FreeSync / AMD VSDB / HDMI VRR | VRR, VRROFF, PBP/PIP EDID 항목별 유지/제거 기준 차이를 설명 |
| Extension Flag / HF-EEODB / Checksum | 2Block/3Block/4Block 선택이 Extension Flag, HF-EEODB, Checksum에 미치는 영향 |

EDID 구성 Source Trace는 기본 노출하지 않고 접힘 영역으로 둔다.

| Source | 읽은 값 | AI 해석 | Tool 검증 | 다음 사용처 | 상태 |
|---|---|---|---|---|---|
| 신규 모델 사양 | Product ID, Block 수, HDR/VRR/DSC 기준 | EDID 모드별 유지/제거 기준 | 신규 모델 사양 Parser PASS | EDID 구성 추천 묶음표 | 확정 |
| 기준 EDID 세트 | Base/CTA/DisplayID, HF-VSDB, AMD VSDB, Audio | 상속 가능한 기준본 | 기준 EDID 세트 Parser PASS | Block/HDR/VRR/DSC 구성 후보 | 추천 |
| Checklist | VIC97/118, AMD VSDB, ALLM, YCbCr 4:2:0 Map | 인증/호환성 확인 후보 | Rule trace 연결 | Step 4C 개발자 확인 | 확인 필요 |
| Tool Derived | Extension Flag, HF-EEODB, Checksum | byte buffer 확정 후 재계산 | Block Builder / Checksum Tool 대기 | Step 7 초안 DDC 생성 | 대기 |

EDID 모드별 구성 기준은 기본 화면 전면에 두지 않고 접힘 영역에서 짧은 표로 확인한다.

| EDID 모드 | 기본 Timing 기준 | HDR/VRR/DSC 구성 기준 | Block 기준 |
|---|---|---|---|
| Normal | normal preferred/max | feature 최소 | 보통 Base + CTA |
| PBP | PBP window timing preferred/max | HDR/VRR/DSC 제거 가능성 높음 | 보통 Base + CTA |
| PIP small | window size timing 제한 | feature 최소 | 보통 Base + CTA |
| PIP Main | native/main timing 일부 유지 | DSC 여부 확인 | Base + CTA + DisplayID 가능 |
| VRR | native max/high refresh | HDR/FreeSync/VRR/DSC 유지 | DisplayID/HF-EEODB 가능 |
| VRROFF | native max/high refresh | HDR/DSC 유지, FreeSync/VRR 제거 | DisplayID/HF-EEODB 가능 |

Co-Pilot 조정 prompt 예:

```text
이 EDID 항목에서 제거할 구성만 보여줘
PBP 계열은 HDR/VRR/DSC 구성을 전부 제외해줘
VIC97은 인증 때문에 남기고 VIC118은 확인 후보로 둬
2Block으로 줄일 때 Extension Flag와 HF-EEODB 영향은?
AMD VSDB를 넣으면 VRROFF 정책과 충돌하는지 보여줘
```

### 4.7 Step 4C - 개발자 확인 항목

목적: AI 초안 생성 후 전체 EDID 항목 중 담당자 확인이 필요한 항목만 최종 결정한다.

Step 4C는 상세 검토 화면을 하나 더 늘리는 단계가 아니다. Step 4 AI 초안 생성 결과에서 자동 확정하지 않은 항목만 담당자가 결정하는 보조 흐름이다. 사용자는 전체 27개 EDID 항목을 다시 검토하지 않고, 초안 구성 결과와 후속 Editor/Compare 검증에 영향을 주는 EDID 항목/field/block만 결정한다.

기본 화면 구조:

```text
상단: 남은 개발자 확인 요약
중앙: 우선 확인 항목
중앙: 개발자 확인 카드
중앙: 선택 EDID 항목 결정 반영 흐름
하단: 결정 미리보기 / 일괄 적용
접힘: 확인 항목 Tool 근거
```

확인 그룹:

| 그룹 | 예시 |
|---|---|
| 기준 매칭 확인 | 기준 EDID 항목 confidence 낮음 |
| Timing 확인 | FRC Lock/Freerun, panel range 밖, custom timing |
| CTA/VIC 확인 | 기준본 VIC와 checklist 후보 충돌 |
| Data Block 확인 | HDR/VRR/DSC/HF-VSDB/ALLM 정책 확인 |
| Block 확인 | 3Block/4Block 기준본을 2Block target으로 줄임 |
| Checksum 대기 | byte buffer 확정 전 |

확인 목록 상단에는 그룹별 수량을 먼저 보여준다.

| 그룹 | 예시 개수 | 목적 |
|---|---:|---|
| 기준 매칭 확인 | 1 | 기준 EDID 항목/출처 표기 확인 |
| Timing 확인 | 3 | QHD/PBP/CTA 후보 확인 |
| CTA/VIC 확인 | 2 | VIC97/118 출처 분리 확인 |
| EDID 구성 확인 | 3 | HDR/VRR/DSC/HF-VSDB 기준 확인 |
| Block/Checksum 확인 | 2 | 3Block/4Block, checksum 대기 확인 |

추가로 초안 영향 기준 요약을 보여준다.

| 요약 항목 | 예시 개수 | 의미 |
|---|---:|---|
| 확인 필요 항목 | 11 | 전체 27개 EDID 항목 중 사용자가 직접 결정해야 하는 예외 |
| 초안 생성 차단 | 2 | 결정 전 Step 7 초안 세트 생성 조건을 막는 항목 |
| 바로 적용 가능 | 5 | 동일 기준으로 빠르게 적용 가능한 항목 |
| Step 4 Timing | 3 | Timing 후보 결정표에서 넘어온 항목 |
| Step 5 EDID 구성 | 3 | EDID 구성 추천 묶음표에서 넘어온 항목 |
| 출처 확인 | 1 | 기준 매칭/출처 표기 확인 항목 |

우선 확인 항목 표는 기본 화면에서 아래 7개 컬럼만 가진다. 발생 Step, 위험, 추천 조치, 결정 메모는 접힘 상세로 내려 화면 밀도를 낮춘다.

```text
우선순위
EDID 항목
확인 항목
AI 추천
Tool 근거
결정
초안 영향
```

확인 항목에는 반드시 아래가 있어야 한다.

```text
Source Step
대상 EDID 항목
Affected field/block
AI recommendation
Tool evidence
Risk
Recommended action
User decision
Decision note
Reflection result
```

선택 EDID 항목 결정 반영 흐름은 사용자가 누른 결정이 어디로 반영되는지 먼저 보여준다.

```text
확인 전 -> Co-Pilot 추천 -> 사용자 결정 -> 계획표 반영 -> 초안 가능
```

예시:

| 단계 | HDMI1 PBP(3440) 예시 | 반영 위치 |
|---|---|---|
| 확인 전 | CTA VIC, HF-VSDB, QHD 목적 미결정 | Step 4C 개발자 확인 |
| Co-Pilot 추천 | VIC97/96 유지, VIC118 확인 후보, PBP HDR/VRR/DSC 구성 제거 후보 | 개발자 확인 카드 |
| 사용자 결정 | QHD는 PBP 목적만 유지, HDR/VRR/DSC 제거 적용 | 결정 미리보기 |
| 계획표 반영 | Step 3 Timing/Data Block Plan 갱신 | 전체 EDID 생성 계획 |
| 초안 가능 | CTA VDB 재작성, Checksum 대기 | Step 7 초안 DDC 생성 조건 |

결정 미리보기는 즉시 적용 전에 아래를 보여준다.

| 필드 | 설명 |
|---|---|
| 영향 영역 | Step 3 Plan, Step 5 구성 계획, Step 7 초안 세트 등 |
| 변경 전 | 현재 확인 항목 또는 Plan 상태 |
| 변경 후 | 사용자 결정 적용 후 예상 상태 |
| 반영 위치 | metadata, Data Block Plan, Block Builder 입력 등 |
| 초안 세트 영향 | 생성 가능 EDID 항목 증가, checksum 재계산 대기, Output naming 영향 |
| 상태 | 적용 대기, 미리보기, 보류 |

Step 4C의 핵심 수치는 기본 화면에 바로 보여준다.

```text
개발자 검토 필요 2개 결정
생성 가능 21 -> 23 예상
Checksum 27개 대기
```

일괄 결정 예:

```text
PBP 계열 HDR/VRR/DSC 제거를 일괄 적용해줘
VIC118은 확인 후보로 유지해줘
Checksum 대기는 초안 생성 단계로 넘겨줘
HDMI1 PBP 계열만 먼저 확정해줘
```

Co-Pilot은 Step 6에서 설명보다 우선순위와 결정 보조를 담당한다.

예시 문구:

```text
생성 전 결정이 필요한 항목은 2개입니다.
먼저 HDMI1-VRR Block 구성과 HDMI1-VRROFF HDR/VRR/DSC 구성 기준을 결정하면 Step 7 Block Builder 입력값이 확정됩니다.
이 결정은 Step 3 Data Block Plan과 Step 7 초안 세트 생성 조건에 반영됩니다.
```

### 4.8 Step 7 - 초안 DDC 생성

목적: Step 6의 AI 초안 사양을 바탕으로 실제 생성할 초안 `.ddc` 파일 세트의 파일명 규칙을 정하고, 생성 실행 후 Editor에서 이어서 수정할 수 있게 한다.

Step 7은 Editor/Compare로 넘기는 검토 화면이 아니다. 이 단계의 기본 화면은 파일명 설정, 생성 대상 DDC 파일 목록, 생성 버튼, 생성 후 Editor 진입 버튼만 전면에 둔다. 세부 판단, 일부 Port 선생성, 생성 후 먼저 볼 파일 같은 질문은 오른쪽 EDID Co-Pilot Chat에서 처리한다.

기본 화면 구조:

```text
상단: 초안 DDC 생성 실행 보드
중앙: 파일명 설정
중앙: 생성 대상 DDC 파일 목록
하단: 초안 DDC 생성 / Editor에서 이어서 수정
오른쪽: EDID Co-Pilot Chat
```

상단 실행 보드는 생성 대상과 다음 작업만 압축해서 보여준다.

| 요약 항목 | 예시 | 의미 |
|---|---:|---|
| 생성 대상 | 27 | HDMI1 9, HDMI2 9, DP 9 |
| 파일 형식 | `.ddc` | Generation에서는 초안 DDC 파일 세트 생성 |
| 초안 Revision | `v0.1` | 파일명 suffix에 반영 |
| 다음 작업 | Editor | 생성 후 field/byte 수정으로 이동 |

파일명 설정은 프로젝트 전체 DDC 파일에 적용되는 규칙이다.

| 설정 | 예시 | 의미 |
|---|---|---|
| Project Code | `G90XF` | 프로젝트 코드 |
| Model | `LS27FG900` | 대상 모델명 |
| Revision | `v0.1` | 초안 revision |
| Suffix | `draft` | 초안 파일 표기 |
| File Name Template | `{ProjectCode}_{Model}_{Port}_{EDIDMode}_PID{ProductID}_{Suffix}_{Revision}.ddc` | 전체 파일명 규칙 |

파일명 예시:

```text
G90XF_LS27FG900_HDMI1_VRR_PID7463_draft_v0.1.ddc
G90XF_LS27FG900_HDMI1_PBP3440_PID745F_draft_v0.1.ddc
G90XF_LS27FG900_DP_VRR_PID7458_draft_v0.1.ddc
```

생성 대상 DDC 파일 목록은 Step 6 사양 맵의 Port/EDID 항목을 파일명으로 펼친다.

| Port | EDID 항목 | Product ID | 생성 파일명 | 상태 |
|---|---|---|---|---|
| HDMI1 | VRR | 7463 | `G90XF_LS27FG900_HDMI1_VRR_PID7463_draft_v0.1.ddc` | 준비됨 |
| HDMI1 | PBP_3440 | 745F | `G90XF_LS27FG900_HDMI1_PBP3440_PID745F_draft_v0.1.ddc` | 준비됨 |
| HDMI2 | VRROFF | 749B | `G90XF_LS27FG900_HDMI2_VRROFF_PID749B_draft_v0.1.ddc` | 준비됨 |
| DP | VRR | 7458 | `G90XF_LS27FG900_DP_VRR_PID7458_draft_v0.1.ddc` | 준비됨 |

생성 후 다음 작업:

| 액션 | 의미 |
|---|---|
| 초안 DDC 생성 | 27개 초안 `.ddc` 파일 세트를 생성한다 |
| Editor에서 이어서 수정하기 | 생성된 초안 DDC의 Product ID, Timing, CTA, Block, Checksum 관련 field/byte를 수정한다 |
| 생성 파일 목록 보기 | 생성된 파일명을 다시 확인한다 |

Co-Pilot prompt 예:

```text
생성될 DDC 파일명 규칙 설명해줘
HDMI1 PBP(3440) 파일명만 바꿔줘
Product ID를 파일명에서 빼도 돼?
HDMI1만 먼저 생성하면 영향 있어?
생성 후 Editor에서 먼저 볼 파일 알려줘
```

실제 `.xml/.txt` export, Release Note 생성, 검증 전달 package 구성은 Output에서 수행한다.
---

## 5. 데이터 모델 사양

주의: 아래 JSON key의 `row`, `variant`, `payload`는 내부 데이터 구조 이름으로만 사용한다. 화면 전면 라벨과 Co-Pilot 문구에서는 각각 `EDID 항목`, `EDID 모드`, `HDR/VRR/DSC 구성`으로 표현한다.

### 5.1 GenerationProject

```json
{
  "projectId": "string",
  "targetModel": "string",
  "baseModel": "string",
  "generationScope": "family | selected_ports | selected_rows",
  "targetRows": [],
  "panelTimingProfile": {},
  "baseModelFamily": {},
  "generationPlan": {},
  "reviewQueue": [],
  "draftSet": []
}
```

### 5.2 TargetEdidRow

```json
{
  "rowId": "HDMI1-PBP3440",
  "interface": "HDMI",
  "port": "HDMI1",
  "variant": "PBP(3440)",
  "edidVersion": "1.3",
  "productId": "745F",
  "preferredTiming": "3440x1440@60",
  "maxTiming": "3440x1440@120",
  "expectedBlocks": 2,
  "hfEeodb": false,
  "features": {
    "hdr": false,
    "freeSync": false,
    "vrr": false,
    "dsc": false
  }
}
```

### 5.3 BaseEdidRow

```json
{
  "rowId": "G93SC-HDMI1-VRR",
  "filePath": "string",
  "interface": "HDMI",
  "port": "HDMI1",
  "variant": "VRR",
  "productId": "7463",
  "blockCount": 4,
  "blockTypes": ["Base", "CTA", "DisplayID", "DisplayID"],
  "timingPool": [],
  "dataBlocks": [],
  "checksumValid": true
}
```

### 5.4 PanelTimingProfile

```json
{
  "nativeResolution": { "h": 5120, "v": 1440 },
  "aspectRatio": "32:9",
  "panelInterface": "Vx1",
  "laneCount": 32,
  "modes": [
    {
      "name": "MAX240",
      "rangeHz": { "min": 47, "max": 240 },
      "th": { "min": 5536, "typ": 5600, "max": 5664 },
      "tv": { "min": 1612, "typ": 1620, "max": 8263 },
      "fDclkPerLaneMHz": { "typ": 68.04 }
    }
  ],
  "source": "pasted_table | excel | pdf | image | previous_profile",
  "status": "preview | confirmed"
}
```

### 5.5 FramePathRuleContext

Frame Path 판정은 사용자가 별도 Scaler capability 값을 입력하는 데이터 모델이 아니다. 확정된 Panel Timing Profile과 각 EDID Timing 후보, 그리고 제품 공통 rule context를 함께 사용해 Tool이 산출한다.

```json
{
  "source": "derived",
  "inputs": ["panelTimingProfile", "timingCandidate", "interfaceCapability", "checklistRules"],
  "uiLabels": ["Bypass 가능", "FRC 필요", "확인 필요", "제외 권장"],
  "toolTraceLabels": ["Bypass", "Bypass via same-ratio scaling", "FRC Lock", "FRC Freerun", "Review Required"]
}
```

### 5.6 MappingDecision

```json
{
  "targetRowId": "HDMI1-PBP3440",
  "recommendedBaseRowId": "G93SC-HDMI1-PBP3440",
  "fallbackBaseRowIds": ["G93SC-HDMI1-PBP2560", "G93SC-HDMI1-VRR"],
  "confidence": 0.92,
  "reasons": [
    "same interface",
    "same PBP family",
    "same block policy"
  ],
  "reviewStatus": "ready | review | conflict"
}
```

### 5.7 TimingCandidate

```json
{
  "timingId": "3440x1440-120",
  "resolution": { "h": 3440, "v": 1440 },
  "refreshHz": 120,
  "pixelClockMHz": 319.75,
  "h": { "active": 3440, "frontPorch": null, "sync": null, "backPorch": null, "total": null },
  "v": { "active": 1440, "frontPorch": null, "sync": null, "backPorch": null, "total": null },
  "polarity": { "h": "+", "v": "-" },
  "source": "target_spec | base_dtd | cta_dtd | displayid_type_i | cta_vic | generated",
  "purpose": "core | same_ratio | qhd_pbp_pc | hdmi_source | review | exclude"
}
```

### 5.8 FramePathDecision

```json
{
  "timingId": "3840x1080-240",
  "rawDecision": "bypass | bypass_same_ratio | frc_lock | frc_freerun | review | exclude",
  "uiLabel": "Bypass 가능 | FRC 필요 | 확인 필요 | 제외 권장",
  "reason": "panel range 안, 5120x1440과 같은 32:9 비율 축소",
  "tool": "PanelTimingValidator + FramePathClassifier"
}
```

### 5.9 TimingPlacementPlan

```json
{
  "targetRowId": "HDMI1-PBP3440",
  "placements": [
    {
      "edidLocation": "Base DTD",
      "timingId": "3440x1440-60",
      "role": "preferred",
      "status": "apply"
    },
    {
      "edidLocation": "CTA DTD",
      "timingId": "3440x1440-120",
      "role": "max",
      "status": "apply"
    }
  ]
}
```

### 5.10 DataBlockPlan

```json
{
  "targetRowId": "HDMI1-PBP3440",
  "baseBlock": [],
  "ctaExtension": [],
  "displayId": [],
  "featurePayload": [],
  "filePlan": {
    "blockCount": 2,
    "extensionFlag": 1,
    "checksumStatus": "pending"
  }
}
```

---

## 6. Tool / LLM 책임 분리

| 영역 | LLM(Co-Pilot) | Tool |
|---|---|---|
| Source 준비 | 필요한 입력 설명, 누락 안내 | Spec/EDID/Panel parsing |
| 기준 EDID 매칭 | 왜 이 기준 EDID 항목이 적절한지 설명 | similarity score 계산 |
| Timing 추천 | 목적별 grouping, 사용자 질문 대응 | detailed timing 계산, panel range, scaler path 판정 |
| Data Block 추천 | 유지/제거/확인 이유 설명 | block parser/composer, byte offset, checksum |
| 확인 목록 | 우선순위와 위험 설명 | conflict detection |
| 초안 생성 | 다음 액션 안내 | byte buffer 생성, export |

원칙:

- LLM은 checksum, byte offset, pixel clock을 직접 계산하지 않는다.
- LLM은 Tool 결과를 해석하고, 선택지를 조율하고, 결정 메모를 남긴다.
- Tool 결과에는 input, output, source, timestamp, confidence가 남아야 한다.
- 이 문서의 Tool은 Generation 내부 계산 엔진을 뜻한다. `Tools` 화면의 `CVT 1.2 Generator`와 `Timing Calculator`는 별도 실무 계산 Tool이며, Generation 내부 실행 단계로 강제 연결하지 않는다.
- Generation 생성 계획과 Tool 계산 결과는 후속 화면의 본문 근거로 이어지되, Tools 화면에는 별도 결정 이력/자동화 로그 sheet를 두지 않는다.

---

## 7. Acceptance Criteria

구현 완료 판단 기준:

- 신규 모델 1개에 대해 HDMI1/HDMI2/DP 전체 EDID 항목 계획표를 생성 계획으로 보여준다.
- 각 신규 EDID 항목은 기준 EDID 항목과 자동 매칭되고 confidence/reason을 가진다.
- Panel Timing Profile과 EDID Timing 후보가 Family 전체 timing 및 Frame Path 판정에 사용된다.
- Timing 후보는 EDID 위치(Base DTD, CTA DTD, DisplayID, CTA VIC)와 함께 추천된다.
- Step 1 `생성 재료 준비`는 상태 요약, 3개 재료 카드, 접힘형 Tool 근거로 구성되어 사용자의 다음 행동을 먼저 보여준다.
- Step 1에서 패널 타이밍은 붙여넣기, 이미지/PDF/Excel, 직접 입력, 이전 Profile 복사 중 하나로 입력되고, MAX240/MAX120/MAX60 AI 추출값을 원본과 대조해 확정할 수 있다.
- Step 2에서 Base Model 후보의 모델 레벨 추천 근거를 먼저 보여준 뒤 신규 EDID 항목과 기준 EDID 항목 매칭을 보여준다.
- Step 3은 AI 생성 계획 요약과 전체 계획표를 함께 보여주며, EDID 항목별 조치가 Step 4 AI 초안 생성과 구성 근거, 개발자 확인 항목으로 연결된다.
- Step 3에서 현재 선택 EDID 항목을 명확히 표시하고, 선택 EDID 항목 요약은 Step 4 AI 초안과 Step 4C 개발자 확인 항목까지 이어진다. Step 7은 프로젝트 전체 초안 DDC 파일 생성 화면으로 전환한다.
- Step 3은 선택 EDID 항목 진행 상태를 `계획 -> AI 초안 -> 개발자 확인 -> 초안 DDC 생성` 흐름으로 보여주고, 조치 버튼은 `AI 초안 생성`, `구성 근거`, `확인 항목 보기`, `초안 DDC 생성`으로 정리한다.
- Step 4~6은 선택 EDID 항목 기준 요약을 유지해 사용자가 현재 검토 중인 EDID 항목을 놓치지 않게 한다.
- Step 4~6의 선택 EDID 항목 헤더는 `현재 상태`, `기준 Base EDID`, `Preferred / Max` 또는 단계별 핵심값, `다음 조치`를 같은 순서로 표시한다.
- Step 3의 Co-Pilot 대화 요청은 값을 적용하지 않고 기준 DDC 선택 이유, 유지/제거 기준, 개발자 검토 필요 이유를 설명한다.
- Timing 출처 추적은 전체 기준 출처와 선택 EDID 항목 출처를 구분한다.
- Timing 후보 결정표는 사용자 결정의 `반영 결과`를 Step 3 Timing Plan, Step 4C 개발자 확인, Step 6 AI 초안 사양 반영 등과 연결해 보여준다.
- Timing 상세에는 Pixel Clock, H/V FP/Sync/BP/Total, Polarity, Source, Byte Offset, Frame Path 판정이 표시된다.
- Timing 상세에서 `Tool 근거`와 `추천 이유`는 분리되어 표시된다.
- Frame Path 상세 판정은 Bypass, FRC Lock, FRC Freerun, Review를 구분하고, 기본 UI 라벨은 단순하게 유지한다.
- Data Block 구성은 Base Block, CTA, DisplayID, HDR/VRR/DSC, Audio, HF-VSDB, Extension Flag, Checksum까지 포함한다.
- Step 5 EDID 구성 추천 묶음표는 AI 추천, Tool 근거, 상태, 사용자 결정, 다음 반영을 기본 노출하고, Base 값과 byte 영향은 접힘 근거에서 보여준다.
- 확인 항목은 전체 EDID 항목 중 확인 필요한 EDID 항목/field만 모아주며, 각 item은 발생 Step과 반영 결과를 가진다.
- Step 4C 개발자 확인 항목은 AI가 자동 확정하지 않은 항목, 즉시 결정 가능 항목, Step 4 초안 출처를 구분하고, 사용자 결정 전후가 Step 3 생성 계획과 Step 7 초안 DDC 생성 조건에 미치는 영향을 미리보기로 보여준다.
- Step 4C는 선택 EDID 항목의 `확인 전 -> Co-Pilot 추천 -> 사용자 결정 -> 계획표 반영 -> 초안 DDC 생성 조건` 상태 전이를 한 줄 흐름으로 보여준다.
- Step 4C는 선택 EDID 항목의 확인 항목을 `CTA VIC`, `QHD/PBP Timing`, `HDR/VRR/DSC`, `HF-VSDB` 네 개 결정 카드로 압축하고, 각 카드에 사용자가 바로 고를 수 있는 조치를 둔다.
- Co-Pilot prompt로 Timing과 Data Block 정책을 대화식으로 조정할 수 있다.
- Step 7은 Step 6/4C 결정 반영 결과를 바탕으로 프로젝트 전체 초안 `.ddc` 파일명을 설정하고 생성 실행을 제공한다.
- Step 7은 `파일명 설정`, `생성 대상 DDC 파일 목록`, `초안 DDC 생성`, `Editor에서 이어서 수정하기`를 기본 화면에 둔다.
- Step 7은 `.xml/.txt` export, Release Note, 검증 전달 package를 만들지 않는다. 해당 산출물은 Output에서 수행한다.
- 생성된 초안 DDC는 Editor에서 field/byte 수정으로 이어지고, Compare/Output은 이후 검토 및 산출물 단계로 이어진다.
- Tools 화면에서는 CVT 1.2 Generator와 Timing Calculator를 독립 Tool로 다루며, 결정 이력/자동화 실행 근거 sheet는 두지 않는다.
- 사용자에게 직접 보이는 주요 라벨과 버튼은 HW 엔지니어 업무 용어를 우선하며, `Queue`, `Batch`, `Handoff`, `Variant`, `Family`, `row`, `payload`, `policy` 같은 SW 중심 용어를 전면에 노출하지 않는다.

---

## 8. 구현 전 Open Questions

| 질문 | 확인 담당 | 이유 |
|---|---|---|
| Base Model 추천 Top N을 몇 개까지 보여줄 것인가? | UX/EDID | 너무 많으면 자동화 느낌이 약해짐 |
| Frame Path Classifier가 FRC Lock/Freerun 판정을 어디까지 자동화할 것인가? | EDID/Tool | AI 추론으로 처리하면 위험 |
| PBP/PIP window timing의 CVT-RB 생성 rule은 CVT 1.2 Generator와 Custom Timing 중 어떤 기준으로 검산할 것인가? | EDID/Tool | Pixel Clock/porch 산출 정확도와 blank 수동 조절 필요성 |
| CTA VIC checklist 후보는 기본 유지인가 기본 확인인가? | EDID/QA | 인증/호환성 정책과 직결 |
| HDMI VRR/VRROFF 3Block vs 실제 4Block discrepancy는 어떤 release standard를 따를 것인가? | EDID/HW | Block plan 자동화의 핵심 |
| 초안 생성 시 `.ddc`, `.xml`, `.txt` 중 무엇을 primary buffer로 삼을 것인가? | Tool/Platform | 변환 손실과 checksum 흐름 |

---

## 9. 구현 Phase 제안

### Phase 1 - 정적 UX / Mock Data

- Family Generation Matrix 화면 구성
- Source Preparation 카드 구성
- Base-to-Target Mapping mock
- Timing/Data Block plan mock
- 확인 목록 mock

### Phase 2 - Real DDC Parsing

- `.ddc` hex text -> byte decode
- EDID block parser
- CTA/DisplayID timing parser
- checksum validator

### Phase 3 - Recommendation Engine

- 기준 EDID 항목 매칭 점수
- EDID 모드별 구성 기준 engine
- Timing grouping and placement recommendation
- Data Block policy recommendation

### Phase 4 - Panel / Frame Path Tool

- Panel Timing Profile parser
- Panel Timing Validator
- Frame Path Classifier
- Bandwidth/DSC Checker

### Phase 4-1 - Standalone Practical Tools

이 Phase는 Generation 내부 실행 흐름이 아니라 Tools 화면의 독립 실무 Tool 기준이다.

- CVT 1.2 Generator
  - Source: `Knowledge/CVT1.2 Generator_6k_165_250925.xlsx`
  - CVT Variant: CVT Standard, CVT-RB, CVT-RBv2, Custom Timing
  - Custom Timing: H/V blank, front porch, sync width, back porch, polarity, pixel clock override를 수동 조절
- Timing Calculator
  - Reference: `tomverbeure.github.io/video_timings_calculator`
  - 입력: H/V active, refresh, margin/interlace, bpc, color format, video optimized 여부, custom blank
  - 출력: pixel clock, total/blank/porch/sync, peak/line/active bandwidth, DP/HDMI/DVI 전송 여유, modeline 참고값
- 별도 결정 이력/자동화 실행 근거/계산 로그 sheet는 두지 않는다.

### Phase 5 - 초안 세트 생성

- Base/CTA/DisplayID block composer
- Extension Flag / HF-EEODB / Checksum recalculation
- `.ddc`, `.xml`, `.txt` exporter
- Compare/Output 검증 전달 자료 생성

---

## 10. 다음 UI 수정 방향

현재 `EDID Generation Wizard v2.html`은 전체 EDID Family 생성 계획표, AI 초안 사양 생성, 초안 DDC 생성 흐름으로 전환되었다. 다음 UI 수정에서는 보수 검토에서 나온 보완 우선순위를 순서대로 반영한다.

1. `생성 재료 준비`에서 사용자가 실제로 무엇을 넣고, Co-Pilot이 무엇을 추출하고, Tool이 무엇을 확정하며, 다음 단계에 어떻게 반영되는지 먼저 보여준다. **1차 반영 완료**
2. Panel Timing + Base EDID + Checklist에서 Timing 후보가 만들어지는 추천 과정을 시각화한다. **1차 반영 완료**
3. Co-Pilot 대화가 생성 계획표와 AI 초안 사양을 실제로 갱신하는 흐름을 강화한다. **1차 반영 완료**
4. 초안 DDC 생성 이후 Editor / Compare / Output으로 이어지는 후속 흐름을 구체화한다. **1차 반영 완료**
5. 화면 전면 용어를 HW 엔지니어 업무 용어 중심으로 정리한다. **1차 반영 완료**
6. 선택 EDID 항목 기준으로 Step 3 계획표, Step 4 Timing, Step 5 EDID 구성, Step 6 AI 초안 사양까지 이어 보여주고, Step 7은 프로젝트 전체 초안 DDC 생성으로 전환한다. **1차 반영 완료**
7. 선택 EDID 항목의 개발자 확인 결과가 계획표와 AI 초안 사양에 어떻게 반영되는지 전/후 상태로 보여준다. **1차 반영 완료**
8. 선택 EDID 항목 공통 헤더, 진행 상태 rail, 개발자 확인 카드, AI 초안 사양 요약을 정돈해 사용자가 같은 EDID 항목을 계속 보고 있다는 감각을 강화한다. **1차 반영 완료**
9. 선택 EDID 항목을 바꾸면 Step 3~6 요약과 Step 4/5 결정표가 함께 바뀌고, Step 7은 전체 파일 생성 목록으로 독립 동작하는 정적 mock 연동을 추가한다. **1차 반영 완료**
10. Step 4/5 기본 결정표를 압축하고, 출처/추천 목적/Tool 상세/반영 근거는 접힘 영역과 상세 카드에서 보게 해 화면 밀도를 낮춘다. **1차 반영 완료**
11. Step 6 AI 초안 사양 생성은 프로젝트 전체 EDID 사양 맵을 컴팩트하게 보여주고, 세부 질문과 변경은 Co-Pilot Chat으로 처리한다. **재정리 완료**
12. Step 7 초안 DDC 생성은 파일명 설정, 생성 대상 DDC 파일 목록, 생성 버튼, Editor에서 이어서 수정하기를 중심으로 보여준다. **재정리 완료**
13. Step 4 Timing 후보 선택 시 Timing 상세 카드와 Panel Timing Validator 상세 표가 후보별로 바뀌도록 한다. **1차 반영 완료**
14. Step 3 첫 화면을 `AI 생성 계획 준비 상태`로 시작하고, AI가 어떤 기준 DDC에서 출발해 무엇을 복사/변경하려 하는지 먼저 보이게 한다. **재정리 완료**
15. Step 3의 이전 우선 검토 카드와 적용 미리보기를 제거하고, `개발자 검토 필요` 섹션과 우측 Chat 질문 흐름으로 대체한다. **재정리 완료**
16. Step 3 기본 계획표를 `전체 EDID 생성 계획표`로 정리하고, EDID 항목 / 기준 EDID / 생성 방식 / 바꿀 내용 / 상태 / 조치만 전면에 둔다. **재정리 완료**
17. Step 3 상태 숫자를 생성 가능 21개, 개발자 검토 필요 5개, 기준 출처 확인 1개, Checksum 대기 27개로 통일한다. **재정리 완료**
18. Step 3 기본 노출 순서를 `AI 생성 계획 준비 상태 -> Workspace 요청 항목 -> 선택 항목 생성 방식 -> 전체 EDID 생성 계획표 -> 개발자 검토 필요 -> Co-Pilot Chat에 물어볼 것`으로 정리한다. **재정리 완료**
19. IA 라벨을 Step 3 `AI 생성 계획`, Step 6 `AI 초안 사양 생성`, Step 7 `초안 DDC 생성`으로 분리해 계획, 사양, 파일 생성 업무가 겹쳐 보이지 않게 정리한다. **재정리 완료**
20. Step 3은 적용 전/후 미리보기를 직접 보여주지 않고, Step 6 AI 초안 사양과 Step 7 초안 DDC 생성으로 이동하는 조치 버튼을 제공한다. **재정리 완료**
21. Step 7 기본 화면을 초안 DDC 생성 실행 보드, 파일명 설정, 생성 대상 DDC 파일 목록 중심으로 재압축하고, 세부 판단은 EDID Co-Pilot Chat에서 처리한다. **재정리 완료**
22. 문서 본문에 남은 내부 설계 용어와 화면 라벨의 정합성을 정리한다.

