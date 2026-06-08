# Workspace IA 설계 사양서

> 마지막 업데이트: 2026-05-22
> 범위: Workspace 프로젝트 런처
> 기준 문서: `docs/EDID_PLATFORM_PLAN.md`

---

## 1. 핵심 정의

Workspace는 EDID를 분석하거나 검증하는 화면이 아니다. Workspace는 프로젝트를 시작하거나 여는 **Project Launcher**다.

Workspace의 화면 구성은 아래 4개로 제한한다.

1. 새 프로젝트를 생성한다.
2. 기존 프로젝트를 불러온다.
3. 이미 추가된 프로젝트를 선택한다.
4. EDID Co-Pilot이 프로젝트 시작/불러오기/선택을 안내한다.

Workspace에서 새 프로젝트를 생성하면 `Generation`으로 이동한다. 기존 프로젝트를 불러오거나 이미 추가된 프로젝트를 선택하면 `Project`로 이동한다.

```text
새 프로젝트 생성
  -> Generation

기존 프로젝트 불러오기
  -> Project

이미 추가된 프로젝트 선택
  -> Project
```

---

## 2. Workspace에서 하지 않는 것

아래 기능은 Workspace에서 제거한다.

- 자료 출처 탐색
- 사양서 범위 탐색
- 자동 대조 항목
- 사양서-DDC Matrix
- Co-Pilot 추천 시작점
- Tool 계산 근거
- 과거 결함 사례 카드
- Generation / Compare / Output 업무 카드
- 자료 준비 wizard
- 사양서 연결, DDC 연결, 기준 EDID 세트 선택 단계

이 기능들은 각각 실제 업무 화면에서 처리한다.

| 기능 | 담당 화면 |
|---|---|
| 신규 EDID 제품군 생성 | Generation |
| 사양서, DDC, 기준 EDID 세트 기반 생성 계획 | Generation |
| 열린 프로젝트의 자료와 DDC 현황 확인 | Project |
| 기존 DDC / 프로젝트 편집 | Editor |
| 사양서-DDC 대조 또는 변형군 비교 | Compare |
| Timing / BW 계산 | Tools |
| 검증 전달 자료 준비 | Output |

---

## 3. 전체 IA

```text
Workspace
├─ Header
│  ├─ EDID Workspace
│  ├─ 프로젝트 런처 맥락
│  └─ 사용자 정보
│
├─ Main Actions
│  ├─ 새 프로젝트 생성
│  └─ 기존 프로젝트 불러오기
│
├─ My Projects
│  ├─ 프로젝트 목록
│  ├─ 최근 수정일
│  ├─ 프로젝트 상태
│  └─ 열기
│
└─ Empty State
   ├─ 아직 프로젝트가 없음
   ├─ 새 프로젝트 생성
   └─ 기존 프로젝트 불러오기
```

---

## 4. 화면 레이아웃

### 4.1 Top Bar

Top Bar는 프로젝트 런처 맥락만 보여준다.

필수 요소:

- 제품명: `EDID Workspace`
- 맥락: `프로젝트 런처`
- 프로젝트 수 또는 가벼운 상태
- 사용자 정보

표시하지 않는 요소:

- Interface
- EDID 모드
- Spec version
- 자동 대조 상태
- Checksum 상태
- 특정 모델의 사양서 출처

### 4.2 Center

Center는 한 화면에서 아래 순서로 구성한다.

```text
상단: Workspace 제목과 짧은 설명
중앙: 새 프로젝트 생성 / 기존 프로젝트 불러오기 큰 액션 2개
하단: 내 프로젝트 목록
```

권장 문구:

```text
EDID 프로젝트를 시작합니다
새 EDID 제품군을 만들거나, 기존 프로젝트를 열어 자료와 DDC 현황을 확인합니다.
```

### 4.3 Left Area

Workspace에서는 좌측 정보 탐색 패널을 두지 않는다.

허용:

- 전역 앱 rail: Workspace / Project / Generation / Editor / Compare / Tools / Output / Settings

제거:

- 자료 출처
- 자동 대조 항목
- 사양서 범위
- HDMI1/HDMI2/DP tree
- Product ID / Block / Timing 탐색 tree

### 4.4 Right Area

Workspace에서도 오른쪽 `EDID Co-Pilot` 패널을 유지한다.

허용:

- 프로젝트 생성과 불러오기 설명
- 최근 프로젝트 선택 안내
- 새 프로젝트는 Generation으로, 기존/추가 프로젝트는 Project로 이동한다는 안내
- Chat quick prompt

금지:

- EDID 분석 결과
- 확인 필요 항목 추천
- Tool 근거
- 과거 결함 사례
- Matrix 해석
- 특정 DDC/field/byte 판단

권장: `Alerts / Guide / Chat` 구조는 유지하되, Workspace의 내용은 프로젝트 시작 안내로만 제한한다.

---

## 5. 주요 행동

### 5.1 새 프로젝트 생성

목적:

새로운 EDID 제품군을 생성하기 위해 Generation으로 진입한다.

동작:

```text
Workspace: 새 프로젝트 생성 클릭
-> Generation Wizard 열기
-> Generation에서 프로젝트명, 모델명, 사양서, DDC, 기준 EDID 세트, 생성 범위 입력
```

CTA 문구:

- `새 프로젝트 생성`

이동:

- `EDID Generation Wizard v2.html`

Workspace에서 입력하지 않는 것:

- 사양서 연결
- DDC 폴더 연결
- 기준 EDID 세트 선택
- 자동 대조 시작

이들은 Generation에서 처리한다.

### 5.2 기존 프로젝트 불러오기

목적:

이미 저장된 프로젝트, DDC 묶음, 또는 작업 폴더를 열어 Project로 진입한다.

동작:

```text
Workspace: 기존 프로젝트 불러오기 클릭
-> 파일/폴더 선택
-> Project 열기
```

CTA 문구:

- `기존 프로젝트 불러오기`

이동:

- `EDID Project Overview.html`

Workspace에서 하지 않는 것:

- 불러온 프로젝트의 DDC 분석
- 차이 비교
- 검증 전달 판단

이들은 Project 또는 후속 화면에서 처리한다. 불러온 프로젝트의 자료와 DDC 현황은 Project에서 먼저 확인하고, 실제 수정은 Editor로 이동한다.

### 5.3 이미 추가된 프로젝트 선택

목적:

저장된 프로젝트 목록에서 하나를 선택해 작업을 이어간다.

동작:

```text
Workspace: 프로젝트 카드 선택 또는 열기 클릭
-> Project 열기
```

CTA 문구:

- `열기`

이동:

- `EDID Project Overview.html`

---

## 6. 프로젝트 목록

프로젝트 목록은 분석 결과가 아니라 프로젝트 식별과 재진입 정보를 보여준다.

### 6.1 카드 또는 표 필드

| 필드 | 예시 | 설명 |
|---|---|---|
| 프로젝트명 | G93SC EDID | 사용자가 알아볼 이름 |
| 모델명 | LS49G93SC | 대상 모델 |
| 유형 | 신규 생성 / 기존 편집 | 프로젝트 시작 방식 |
| 마지막 수정 | 2026-05-21 15:20 | 정렬 기준 |
| 상태 | 편집 중 / 생성 중 / 검증 완료 | 가벼운 진행 상태 |
| 열기 | Project로 이동 | 주 행동 |

### 6.2 상태값

Workspace 상태값은 프로젝트 관리 수준으로만 둔다.

허용 상태:

- 생성 중
- 편집 중
- 검증 완료
- 보관

피해야 할 상태:

- 확인 필요 4개
- Block 구성 확인
- Checksum 재계산 대기
- 출력 가능 23개
- 검증 전달 준비

위 상태들은 Workspace가 아니라 Project, Editor, Compare, Output에서 보여준다.

### 6.3 프로젝트 카드 예시

```text
G93SC EDID
모델: LS49G93SC
유형: 기존 편집
마지막 수정: 2026-05-21 15:20
상태: 편집 중
[열기]
```

```text
G95SC 신규 EDID
모델: LS49G95SC
유형: 신규 생성
마지막 수정: 2026-05-21 14:05
상태: 생성 중
[열기]
```

---

## 7. 빈 상태

프로젝트가 없으면 아래만 보여준다.

```text
아직 추가된 EDID 프로젝트가 없습니다.
새 EDID 제품군을 만들거나 기존 프로젝트를 불러와 시작합니다.

[새 프로젝트 생성]
[기존 프로젝트 불러오기]
```

빈 상태에서 보여주지 않는 것:

- 샘플 프로젝트
- G93SC Matrix
- Co-Pilot 추천 시작점
- 자동 대조 결과
- 자료 준비 단계

샘플 프로젝트는 필요하면 별도 `샘플 열기` 링크로 작게 둘 수 있지만, 기본 CTA보다 강하게 보이면 안 된다.

---

## 8. Navigation Rules

| 사용자 행동 | 다음 화면 | 이유 |
|---|---|---|
| 새 프로젝트 생성 | Generation | 신규 EDID 제품군 생성은 Generation의 책임 |
| 기존 프로젝트 불러오기 | Project | 열린 프로젝트의 자료와 DDC 현황 확인은 Project의 책임 |
| 프로젝트 카드 열기 | Project | 저장된 프로젝트 재진입은 Project에서 시작 |
| Project에서 DDC 수정 필요 | Editor | 실제 field/byte 편집은 Editor |
| Project에서 DDC 차이 확인 필요 | Compare | DDC 항목 차이 비교는 Compare |
| Project에서 검증 전달 준비 | Output | 검증 전달 자료 준비는 Output |
| Generation에서 생성 초안 확인 후 수정 | Editor | 실제 field/byte 편집은 Editor |
| Editor에서 비교 필요 | Compare | field diff 확인은 Compare |
| Editor/Compare에서 출력 필요 | Output | 검증 전달은 Output |

---

## 9. HTML 수정 방향

현재 `EDID Workspace Board.html`은 프로젝트 런처로 단순화되어 있다. Workspace를 다시 업무 허브로 확장하지 않도록 아래 요소는 계속 제거 상태를 유지한다.

제거 대상:

- `Workspace Navigator`
- 자료 출처 / 자동 대조 항목 / 사양서 범위
- `New Project Setup` 6단계 카드
- `Active Workspace` 안내 섹션
- G93SC 사양서-DDC Matrix
- Co-Pilot 추천 시작점
- Tool/자료 근거 카드
- 오른쪽 Co-Pilot 분석 패널
- 하단의 DDC/Checksum/Block 상태

유지 대상:

- 전역 rail
- Top Bar
- 오른쪽 `EDID Co-Pilot` 패널
- 프로젝트 목록
- 새 프로젝트 생성 CTA
- 기존 프로젝트 불러오기 CTA

현재 Workspace HTML은 프로젝트 목록의 `열기`와 기존 프로젝트 불러오기 흐름을 `EDID Project Overview.html`로 연결한다. Top Bar에는 중복 CTA를 두지 않고, 시작 행동은 본문 Main Actions에만 둔다.

---

## 10. Acceptance Criteria

Workspace 재구성은 아래 기준을 만족해야 한다.

- 첫 화면에서 `새 프로젝트 생성`, `기존 프로젝트 불러오기`, `프로젝트 목록`만 명확히 보인다.
- 사용자가 처음 봐도 Workspace가 프로젝트를 시작하거나 여는 곳임을 알 수 있다.
- 새 프로젝트 생성은 Generation으로 이동한다.
- 기존 프로젝트 불러오기와 프로젝트 선택은 Project로 이동한다.
- 좌측에 자료 출처, 자동 대조 항목, 사양서 범위가 없다.
- 중앙에 사양서-DDC Matrix가 없다.
- EDID Co-Pilot은 보이되 프로젝트 시작 안내만 제공한다.
- Co-Pilot 추천 시작점이나 Tool 근거 카드가 없다.
- 프로젝트 목록 상태값은 `생성 중 / 편집 중 / 검증 완료 / 보관` 수준으로만 보인다.
- EDID 분석, 자동 대조, 검증 판단은 Workspace가 아니라 후속 화면에서 시작한다.

---

## 11. 구현자 메모

이번 재정의의 핵심은 기능 축소다.

Workspace는 `프로젝트 런처`로만 유지한다.
새 프로젝트 생성 이후의 사양서/DDC/기준 세트 입력은 Generation에서 다룬다.
기존 프로젝트와 이미 추가된 프로젝트 재진입은 Project에서 시작한다. Project에서 자료와 DDC 현황을 본 뒤, 실제 수정은 Editor로 이동한다.

따라서 Workspace 화면은 작고 빠르게 열려야 하며, EDID 도메인 정보는 최소화한다.

