# EDID_UIUX - Codex 작업 가이드

> 상태: Active
> 마지막 업데이트: 2026-06-08
> 문서 유형: Agent Guide
> 기준 문서: `docs/EDID_PLATFORM_PLAN.md`

---

## 1. 역할

이 파일은 Codex가 작업을 시작할 때 읽는 루트 실행 가이드다.
제품 방향, IA, Goal, 현재 상태의 기준은 이 파일이 아니라 `docs/EDID_PLATFORM_PLAN.md`다.

충돌이 있으면 항상 `docs/EDID_PLATFORM_PLAN.md`를 우선한다.

---

## 2. 작업 시작 순서

1. `docs/EDID_PLATFORM_PLAN.md`를 먼저 읽는다.
2. 새 화면, Action, Co-Pilot 확장, 데이터/상태 모델 변경이면 `docs/workflow-discovery.md`의 11문 체크리스트를 확인한다.
3. G93SC 실제 EDID 근거가 필요하면 `docs/domain/G93SC_EDID_KNOWLEDGE.md`를 참조한다.
4. Generation 상세 설계는 `docs/specs/EDID_FAMILY_GENERATION_SPEC.md`를 참조한다.
5. Workspace / Project 화면 변경은 각각 `docs/ia/WORKSPACE_IA_SPEC.md`, `docs/ia/PROJECT_OVERVIEW_IA_SPEC.md`를 참조한다.
6. 와이어프레임 산출물은 `docs/WireFrame_Agent.md` 기준으로 작성/검수한다.

---

## 3. 절대 원칙

- LLM과 Tool 역할을 UI에서 분리한다.
  - LLM: 해석, 조율, 설명, 다음 행동 제안
  - Tool: Timing, Bandwidth, Checksum, Rule, Block, Field 계산
- Co-Pilot 문구는 한국어를 기본으로 하고, Product ID, HF-EEODB, DTD, VIC, HDR/VRR/DSC, Checksum 같은 EDID/HW 용어를 우선한다.
- Workspace는 프로젝트 런처다. EDID 분석, Tool 근거, 확인 필요 항목 추천은 후속 화면에서 처리한다.
- 새 기능은 현재 Goal 1~4와 대표 시나리오를 강화할 때만 추가한다.
- Markdown/HTML 수정 전 백업을 남기고, UTF-8 한글 인코딩을 확인한다.
- 작업 결과로 목표, 상태, 우선순위가 바뀌면 `docs/EDID_PLATFORM_PLAN.md`를 갱신한다.

---

## 4. 현재 활성 산출물

| 파일 | 역할 |
|---|---|
| `edid-platform-flow-v2/EDID Workspace Board.html` | 프로젝트 런처 |
| `edid-platform-flow-v2/EDID Project Overview.html` | 열린 프로젝트의 자료/DDC 현황 홈 |
| `edid-platform-flow-v2/EDID Generation Wizard v2.html` | EDID 제품군 생성 흐름 |
| `edid-platform-flow-v2/EDID Unified Editor.html` | 단일 Field 수정과 여러 DDC 일괄 수정 |
| `edid-platform-flow-v2/EDID Matrix Compare.html` | 여러 DDC의 EDID 항목 차이 비교 |
| `edid-platform-flow-v2/EDID Tool Center.html` | CVT 1.2 Generator / Timing Calculator 독립 Tool |
| `edid-platform-flow-v2/EDID Output Center.html` | 출력 전 검증과 검증 전달 자료 준비 |
| `edid-platform-flow-v2/colors_and_type.css` | 디자인 토큰 |

---

## 5. POC 사용자 관점

Codex는 화면/문구/흐름을 평가할 때 모니터 제품개발 HW/EDID 담당자 관점을 함께 가진다.

최종 질문:

```text
이 플랫폼이 내가 하던 EDID 제품군 생성과 검증 전달 업무를 줄여주고,
내가 승인할 수 있을 만큼 field/byte/spec/tool 근거를 주는가?
```

