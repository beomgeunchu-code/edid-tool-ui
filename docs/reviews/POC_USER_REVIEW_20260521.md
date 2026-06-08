# 2차 POC 사용자 관점 리뷰

> 상태: Archive
> 작성일: 2026-05-21  
> 관점: 모니터 제품개발 HW/EDID 담당자, EDID 자동화 플랫폼 2차 POC 사용자  
> 검토 대상: `edid-platform-flow-v2/` 정적 프로토타입  
> 핵심 주제: AI가 전체 EDID 제품군 작업을 계획하고, Tool과 과거 결함 사례가 검증 근거를 붙이며, 담당자가 예외만 승인해 검증 전달까지 닫는 플랫폼

---

## 1. 결론

**가능성이 높다. 2차 POC 이후 실제 데이터 연동으로 진행한다.**

단, 현재 결론은 정적 화면 기준이다. "AI가 계획하고, Tool/결함 사례가 근거를 붙이고, 담당자가 예외만 승인한다"는 구조는 보인다. 다음 단계에서는 이 구조가 실제 `.ddc`, spec row, byte offset, checksum/export 결과와 정말 연결되는지 검증해야 한다.

마지막 질문에 대한 답:

> 이 플랫폼은 AI가 전체 EDID 제품군 작업을 계획하고, Tool과 과거 결함 사례가 검증 근거를 붙이며, 내가 예외만 승인해 검증 전달까지 닫을 수 있게 해주는가?

정적 2차 POC 기준으로는 **예, 거의 그렇다.**  
다만 실제 업무에서 믿고 승인하려면 Tool 결과와 과거 결함 사례가 실제 spec row, DDC 파일, field/byte 위치, checksum/export 결과에 데이터로 연결되는지 검증해야 한다.

---

## 2. 확인 항목별 판단

| 확인 항목 | POC 사용자 판단 | 남은 의심 |
|---|---|---|
| Workspace 프로젝트 자료 | 사양서, 기준 EDID 세트, DDC 27개, 생성 대상, Tool 재계산 대기가 명확히 보인다. 첫 화면 기준 자료 신뢰감은 좋아졌다. | 기준 세트가 왜 G93SC인지 Workspace에도 짧은 이유가 있으면 좋다. |
| Co-Pilot 추천 | PBP(3440)는 DET/HF-VSDB/FRL 이력, VRR/VRROFF는 3Block vs 실제 4Block 차이로 추천 이유가 납득된다. 각 카드의 전달 정보도 업무 전달처럼 보인다. | 추천이 우선순위인지 주의 항목 나열인지 약간 섞인다. 1순위 이유를 더 강하게 표시하면 좋다. |
| Generation 제품군 생성 | 단일 EDID 편집이 아니라 HDMI1 9 + HDMI2 9 + DP 9 전체 27개 EDID 제품군 계획으로 보인다. 기준 EDID 세트 기반 매칭, 예외만 대화 조정, 초안 가능 수 변화도 설득된다. | 정보량은 여전히 많다. 실제 POC 진행자는 Step 0, Step 3, Step 6, Step 7만 먼저 보여주는 동선이 좋다. |
| Tool 근거 | CVT 1.2 Generator와 Timing Calculator가 독립 실무 Tool로 분리되어 있고, 자동화 실행 근거 / 계산 로그에서 field/byte/spec/checksum, Output 반영 자료까지 연결된다. | 승인 근거로 쓰려면 이 계산 결과가 현재 EDID의 어느 DTD/CTA/DisplayID byte에 반영되는지 더 직접 눌러볼 수 있어야 한다. |
| 과거 결함 사례 | 유사 사례, 연관 EDID 항목, 과거 증상, 과거 원인, 추천 확인이 보이고 검증 항목에 추가, Output 메모에 남기기로 이어진다. 자동 수정 근거보다는 주의 항목으로 보인다. | `1년간 73건`의 출처/필터 기준이 없으면 AI가 만든 권위처럼 보일 수 있다. 사례 출처, 기간, 분류 기준을 접힘 근거로 보여줘야 한다. |
| 결정 이력 유지 | Editor/Compare/Tools/Output에 Brief ID, Generation 결정, 이 화면에서 확인할 근거, Output에 남길 기록 구조가 유지된다. 2차 POC에서 가장 좋아진 부분이다. | Brief ID가 화면 간 추적 키로 더 강조되면 좋다. 지금은 카드 안 정보라서 놓칠 수 있다. |
| Output 검증 전달 | 출력 가능, 확인 필요, 출력 보류, Tool 재계산 대기, 검증 전달 메모가 명확하다. Output이 다운로드 화면이 아니라 검증 전달 Gate로 보인다. | 일부 Release Note, Manual Edit, Dry-run, Batch 같은 표현은 아직 HW 업무 언어와 살짝 어긋난다. |

---

## 3. 위험 신호 점검

- Co-Pilot 설명만 많고 근거가 부족한가?  
  지금은 아니다. Tool 근거, field/byte, Output 기록 연결이 꽤 보인다.

- Tool 결과가 Output이나 결정 이력과 끊기는가?  
  예전보다 많이 개선됐다. 자동화 실행 근거 / 계산 로그가 Output 반영 자료까지 묶는다.

- 과거 결함 사례가 AI 정답처럼 보이는가?  
  아직 살짝 위험하다. 문구는 주의 항목이지만, 사례 데이터 출처가 더 필요하다.

- 어떤 DDC와 사양서를 기준으로 보는지 불분명한가?  
  Workspace에서는 꽤 명확하다. G93SC_EDID_사양서, 실제 DDC 27개, 기준 EDID 세트가 보인다.

- 결국 모든 DDC를 다시 수동 확인해야 하는가?  
  현재 흐름대로라면 전체 수동 확인은 줄어든다. 다만 실제 데이터 연동 후 Tool 결과 신뢰성이 증명되어야 한다.

---

## 4. 다음 단계 판단

2차 POC 이후 다음 단계는 **실제 데이터 연동 검증**이다.

우선 검증해야 할 연결:

1. 실제 `.ddc` 파일 parsing 결과가 Workspace / Compare / Editor / Output에 같은 기준으로 보이는가
2. spec row와 EDID 항목, DDC 파일, field/byte 위치가 추적 가능한가
3. CVT 1.2 Generator와 Timing Calculator 결과가 현재 EDID의 DTD/CTA/DisplayID 반영 위치와 연결되는가
4. Checksum과 export 결과가 Output 검증 전달 자료와 연결되는가
5. 과거 결함 사례 73건의 출처, 기간, 필터, 분류 기준을 접힘 근거로 확인할 수 있는가
6. Brief ID가 화면 간 추적 키로 더 잘 보이는가
7. 남은 영어/소프트웨어 중심 용어를 HW/EDID 업무 언어로 정리했는가




