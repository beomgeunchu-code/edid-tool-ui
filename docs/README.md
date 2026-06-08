# EDID 문서 지도

> 상태: Active
> 마지막 업데이트: 2026-06-08
> 문서 유형: Documentation Guide
> 기준 문서: `docs/EDID_PLATFORM_PLAN.md`

---

## 1. 목적

이 문서는 `docs/` 아래 Markdown 문서의 역할과 읽는 순서를 고정한다.
제품 방향과 현재 결정의 최상위 기준은 항상 `docs/EDID_PLATFORM_PLAN.md`다.

문서 간 결정이 충돌하면 아래 순서로 판단한다.

```text
EDID_PLATFORM_PLAN.md
-> workflow-discovery.md
-> 화면별 IA / 기능 상세 사양
-> 도메인 지식
-> POC 리뷰 기록
```

---

## 2. 읽는 순서

| 상황 | 먼저 읽을 문서 |
|---|---|
| 전체 방향 확인 | `docs/EDID_PLATFORM_PLAN.md` |
| 새 기능 검토 | `docs/workflow-discovery.md` |
| G93SC EDID 사실 근거 확인 | `docs/domain/G93SC_EDID_KNOWLEDGE.md` |
| Generation 상세 설계 확인 | `docs/specs/EDID_FAMILY_GENERATION_SPEC.md` |
| Workspace 변경 | `docs/ia/WORKSPACE_IA_SPEC.md` |
| Project Overview 변경 | `docs/ia/PROJECT_OVERVIEW_IA_SPEC.md` |
| 와이어프레임 산출물 작성 | `docs/WireFrame_Agent.md` |
| POC 판단 히스토리 확인 | `docs/reviews/POC_USER_REVIEW_20260521.md` |

---

## 3. 문서 분류

| 경로 | 문서 유형 | 역할 |
|---|---|---|
| `docs/EDID_PLATFORM_PLAN.md` | Master | 목표, IA, Goal 1~4, 현재 상태, 다음 작업 순서 |
| `docs/workflow-discovery.md` | Workflow Rule | 새 화면/기능/상태 모델 변경 전 11문 체크리스트 |
| `docs/WireFrame_Agent.md` | Wireframe Guide | 와이어프레임 산출물 작성, Action ID, Microstate Matrix, Handoff 기준 |
| `docs/domain/G93SC_EDID_KNOWLEDGE.md` | Domain Knowledge | G93SC 실제 사양서/DDC 기반 EDID 판단 근거 |
| `docs/specs/EDID_FAMILY_GENERATION_SPEC.md` | Feature Spec | 기준 EDID 세트 기반 EDID 제품군 자동 생성 상세 사양 |
| `docs/ia/WORKSPACE_IA_SPEC.md` | IA Spec | Workspace 프로젝트 런처 IA |
| `docs/ia/PROJECT_OVERVIEW_IA_SPEC.md` | IA Spec | 열린 프로젝트 자료/DDC 현황 홈 IA |
| `docs/reviews/POC_USER_REVIEW_20260521.md` | Review Archive | 2차 POC 판단과 실제 데이터 연동 전 검증 과제 |

---

## 4. 운영 원칙

- Master 결정은 `docs/EDID_PLATFORM_PLAN.md`에만 둔다.
- `AGENTS.md`는 Codex 실행 가이드이며, 제품 결정의 원본이 아니다.
- POC 리뷰 문서는 현재 설계 기준이 아니라 판단 히스토리로만 사용한다.
- 도메인 지식 문서는 Product ID, Block, Timing, VRR/VRROFF, DDC parsing 같은 사실 근거에 집중한다.
- 화면 방향과 IA는 `docs/ia/` 문서에서 관리한다.
- 기능 상세는 `docs/specs/` 문서에서 관리한다.
- 문서 이동이나 큰 수정 전에는 `docs/backups/`에 백업을 남긴다.

---

## 5. 제외된 문서

- `CLAUDE.md`는 `AGENTS.md`와 중복되어 제거했다.
- `POC_USER_REVIEW_20260520.md`는 구버전 POC 리뷰라 active 문서에서 제거했다.

