# G93SC EDID Knowledge Notes

> Last updated: 2026-05-18
> Purpose: Shared reference for the EDID automation platform prototype.
> Scope: G93SC real EDID specification workbook and DDC/TXT/XML files in local-only `Knowledge/`.
> Note: `Knowledge/` is intentionally not committed to Git. This document is the shareable summary.

---

## 1. Source Files

Primary workbook:

- `Knowledge/G93SC_EDID_사양서_20230605.xlsx`

Real EDID project folder:

- `Knowledge/EDID_G93SC_0605/DP`
- `Knowledge/EDID_G93SC_0605/HDMI`

Related timing workbook:

- `Knowledge/CVT1.2 Generator_6k_165_250925.xlsx`

Gaming monitor common checklist:

- `Knowledge/게이밍모니터_EDID_공통사항_Check_List_v0p2_260402_1.xlsx`

Important file access note:

- The `.xlsx` files are not normal ZIP-readable XLSX files from the command line.
- The file header starts with `NASCA DRM FILE - VER1.00`.
- Generic XLSX parsers may fail.
- Excel can open the workbook through the local Excel/DRM environment.
- For future automation, prefer Excel COM or a user-provided exported `.csv/.xlsx` copy if direct parsing is needed.

---

## 2. Workbook Sheets Observed

The workbook contains these relevant sheets:

- `G93SC EDID 사양`
- `Specification`
- `EDID 상세 timing_G93SC_HDMI1,2`
- `EDID 상세 timing_G93SC_DP`
- `G93C Release Note`

Design relevance:

- `G93SC EDID 사양` is the best model for the Workspace table.
- `EDID 상세 timing_G93SC_HDMI1,2` and `EDID 상세 timing_G93SC_DP` are detail drill-down references for Editor/Tool views.
- `G93C Release Note` contains real HW-development change history and vocabulary.

---

## 3. G93SC EDID Management Model

G93SC is not managed as one EDID per product. It is managed as a matrix of interface, port, mode, feature flags, timing, and block structure.

Core hierarchy:

```text
Model: G93SC
  HDMI1
    Normal / PBP / PIP / VRR / VRROFF
  HDMI2
    Normal / PBP / PIP / VRR / VRROFF
  DP
    DP1.1 / DP1.4 VRR / DP1.4 VRROFF / PBP / PIP
```

Primary columns from the workbook:

```text
Interface
EDID Name
EDID ver
Product ID
EDID Block#
HF_EEODB
Preferred Resolution
Maximum Resolution
HDR data
FreeSync
HDMI VRR or VRR
HDMI DSC or DSC
```

Workspace implication:

- The Workspace table should feel close to the real specification table.
- The platform should compare the workbook specification against real `.ddc` files.
- The automation focus should be spec-to-DDC cross-check, missing DDC detection, product ID/block/timing/feature mismatch detection.

---

## 4. G93SC EDID Spec Summary

### HDMI1

| EDID Name | EDID Ver | Product ID | Blocks | HF_EEODB | Preferred | Max | HDR | FreeSync | HDMI VRR | HDMI DSC |
|---|---:|---:|---:|---|---|---|---|---|---|---|
| LS49G93-H1-1.4 | 1.3 | 745B | 2 | X | 3840x1080 @ 60Hz | 3840x1080 @ 60Hz | X | X | X | X |
| LS49G93-H1-PBP(1680) | 1.3 | 745D | 2 | X | 1680x1440 @ 60Hz | 1680x1440 @ 120Hz | X | X | X | X |
| LS49G93-H1-PBP(2560) | 1.3 | 745E | 2 | X | 2560x1440 @ 60Hz | 2560x1440 @ 120Hz | X | X | X | X |
| LS49G93-H1-PBP(3440) | 1.3 | 745F | 2 | X | 3440x1440 @ 60Hz | 3440x1440 @ 120Hz | X | X | X | X |
| LS49G93-H1-PIP(480) | 1.3 | 7460 | 2 | X | 720x480 @ 60Hz | 720x480 @ 60Hz | X | X | X | X |
| LS49G93-H1-PIP(720) | 1.3 | 7461 | 2 | X | 1280x720 @ 60Hz | 1280x720 @ 60Hz | X | X | X | X |
| LS49G93-H1-PIP(MAIN) | 1.3 | 7462 | 3 | O | 5120x1440 @ 120Hz | 5120x1440 @ 120Hz | X | X | X | O |
| LS49G93-H1-VRR | 1.3 | 7463 | 3 | O | 5120x1440 @ 120Hz | 5120x1440 @ 240Hz | O | O | O | O |
| LS49G93-H1-VRROFF | 1.3 | 749B | 3 | O | 5120x1440 @ 120Hz | 5120x1440 @ 240Hz | O | X | X | O |

### HDMI2

HDMI2 mirrors HDMI1 for most rows:

- H2 normal/PBP/PIP use the same Product IDs as H1 in the workbook.
- H2 VRR uses Product ID `7463`.
- H2 VRROFF uses Product ID `749B`.
- Workbook row 22 labels `LS49G93-H1-VRROFF` under HDMI2, but context indicates this is the HDMI2 VRROFF equivalent. Treat this as a label to verify, not a UI truth.

### DP

| EDID Name | EDID Ver | Product ID | Blocks | HF_EEODB | Preferred | Max | HDR | FreeSync | VRR |
|---|---:|---:|---:|---|---|---|---|---|---|
| LS49G93-DP-1.1 | 1.4 | 7452 | 2 | N/A | 3840x1080 @ 60Hz | 3840x1080 @ 60Hz | X | X | X |
| LS49G93-DP-1.4-VRR | 1.4 | 7454 | 3 | N/A | 5120x1440 @ 120Hz | 5120x1440 @ 240Hz | O | O | O |
| LS49G93-DP-1.4-VRROFF | 1.4 | 749C | 3 | N/A | 5120x1440 @ 120Hz | 5120x1440 @ 240Hz | O | X | X |
| LS49G93-DP-PBP(1680) | 1.4 | 7455 | 2 | N/A | 1680x1440 @ 60Hz | 1680x1440 @ 120Hz | X | X | X |
| LS49G93-DP-PBP(2560) | 1.4 | 7456 | 2 | N/A | 2560x1440 @ 60Hz | 2560x1440 @ 120Hz | X | X | X |
| LS49G93-DP-PBP(3440) | 1.4 | 7457 | 2 | N/A | 3440x1440 @ 60Hz | 3440x1440 @ 120Hz | X | X | X |
| LS49G93-DP-PIP(480) | 1.4 | 7458 | 2 | N/A | 720x480 @ 60Hz | 720x480 @ 60Hz | X | X | X |
| LS49G93-DP-PIP(720) | 1.4 | 7459 | 2 | N/A | 1280x720 @ 60Hz | 1280x720 @ 60Hz | X | X | X |
| LS49G93-DP-PIP(MAIN) | 1.4 | 745A | 3 | N/A | 5120x1440 @ 120Hz | 5120x1440 @ 120Hz | X | X | X |

---

## 5. Timing and Feature Highlights

### Normal

- HDMI normal: `3840x1080 @ 59.968Hz`, pixel clock about `266.5MHz`.
- DP1.1 normal: same preferred timing family.

### PBP

- PBP(1680): preferred `1680x1440 @ 60Hz`, max `1680x1440 @ 120Hz`.
- PBP(2560): preferred `2560x1440 @ 60Hz`, max `2560x1440 @ 120Hz`.
- PBP(3440): preferred `3440x1440 @ 60Hz`, max `3440x1440 @ 120Hz`.
- PBP timings use CVT-RB style entries in the detail sheets.

### PIP

- PIP(480): `720x480 @ 60Hz`.
- PIP(720): `1280x720 @ 60Hz`.
- PIP(Main): `5120x1440 @ 120Hz` maximum in the workbook.

### VRR / VRROFF

- HDMI and DP VRR variants target `5120x1440 @ 240Hz` maximum.
- VRR ON includes HDR, FreeSync, VRR, DSC.
- VRROFF keeps HDR/DSC but disables FreeSync/VRR.
- HDMI VRR range: `48~240Hz`.
- HDMI VRROFF range: `30~240Hz` in detailed timing sheet.
- DP VRR/VRROFF range: `48~240Hz` in workbook summary, with DP detailed range rows requiring careful interpretation.

### HDR / FreeSync / DSC

- HDR Static Metadata appears for VRR/VRROFF families.
- FreeSync is present in VRR ON and absent in VRROFF.
- HDMI DSC details include DSC 1.2, Native 4:2:0, 10/12 bpc, max slices, and chunk bytes in the workbook.

### Panel Timing Profile and Scaler Ground Rule

New Generation planning should treat panel timing as a required source, not as an optional timing detail.

Observed panel timing pattern from the current planning discussion:

```text
Panel native: 5120x1440
Panel interface: Vx1 32 lane
Panel modes:
  MAX 240Hz: 240~47Hz
  MAX 120Hz: 120~47Hz
  MAX 60Hz: 60~47Hz
Typical panel output:
  240Hz mode: TH 5600,  TV 1620, fDCLK about 68.04 MHz/lane
  120Hz mode: TH 11200, TV 1620, fDCLK about 68.04 MHz/lane
  60Hz mode:  TH 22400, TV 1620, fDCLK about 68.04 MHz/lane
```

Ground rule for recommendation UX:

- If a timing is inside the panel timing min/max range, classify it as `Bypass 가능`.
- Horizontal differences can usually be handled by scaler line-buffer behavior.
- If H/V are reduced by the same ratio from panel native, the scaler's basic scaling path can usually satisfy the timing without presenting it as FRC.
- FRC should be called out only when the scaler must change frame cadence or the candidate is outside the panel/frame-sync envelope.
- The UI should not expose detailed bypass categories by default. Use only `Bypass 가능`, `FRC 필요`, `확인 필요`, and `제외 권장`, then show detailed reasoning in a Timing Detail drawer or Tool card.

Panel Timing Profile inputs for Generation:

```text
Native resolution
Panel interface and lane count
Mode range, for example 240~47Hz / 120~47Hz / 60~47Hz
THD / THB / TH min-typ-max
TVD / TVB / TV min-typ-max
fDCLK per lane
Ground rule confirmation from scaler/FW owner
```

### HDMI VRR-H1 Timing Pool Example

The local file `E:/Work/01_Enterprise_Product/09_EDID/MODEL_EDID/G93SC/EDID_G93SC_0605/HDMI/LS49G93_VRR-H1_18.ddc` was decoded as a 4-block HDMI VRR EDID with valid checksums.

Metadata:

```text
Manufacturer: SAM
Product ID: 7463
EDID version: 1.3
Range Limit: 48~240Hz
Max pixel clock: 2180MHz
Block structure in actual file: Base + CTA + DisplayID + DisplayID
```

Timing pool:

| Source | Timing | Role for recommendation |
|---|---|---|
| Base DTD | `3840x1080 @ 120.000Hz` | Base-block fallback / 32:9 compatibility |
| CTA DTD | `2560x1440 @ 59.951Hz` | QHD compatibility / PBP or PC compatibility candidate |
| CTA DTD | `2560x1440 @ 119.998Hz` | QHD compatibility / PBP or PC compatibility candidate |
| DisplayID Type I | `5120x1440 @ 239.997Hz` | Max timing candidate |
| DisplayID Type I | `5120x1440 @ 119.985Hz` | Preferred timing candidate |
| DisplayID Type I | `5120x1440 @ 59.992Hz` | Native fallback candidate |
| DisplayID Type I | `3840x1080 @ 240.000Hz` | Same-ratio 32:9 compatibility candidate |
| DisplayID Type I | `2560x1440 @ 239.970Hz` | QHD high-refresh candidate, confirm PBP/display policy |
| DisplayID Type I | `3840x1080 @ 60.000Hz` | Same-ratio 32:9 compatibility candidate |
| DisplayID Type I | `1920x1080 @ 239.997Hz` | FHD high-refresh compatibility candidate, confirm display policy |
| CTA VIC | `3840x2160p@60/50`, `1920x1080p@120/60/50`, `1280x720p@60`, `720x480p@60` | HDMI/source/console compatibility candidates |

Design implication:

- Generation should not recommend only native/max/preferred timing.
- It should preserve the similar model's timing pool and group it by purpose: product core timing, same-ratio compatibility, QHD/PBP/PC compatibility, HDMI CTA VIC/source compatibility, and confirm/exclude candidates.
- CTA VIC timings often carry compatibility intent even when they do not match the panel ratio. The UI should ask the user to keep/exclude them rather than silently deleting them.
- Row-level detail must expose Pixel Clock, H/V Active, H/V Blank, FP, Sync Width, Polarity, source block, byte offset when available, and EDID encoding type.

---

## 6. Real DDC Folder Observations

The `.ddc` files in `Knowledge/EDID_G93SC_0605` are ASCII hex text, not raw binary bytes. Before parsing:

```text
Read file as text
Remove non-hex characters
Convert every two hex chars into one byte
Then parse EDID blocks
```

Observed DDC file groups:

- DP: 9 `.ddc` files
- HDMI: 18 `.ddc` files

Observed block patterns after hex decoding:

| Family | Typical Blocks | Block Types |
|---|---:|---|
| Normal / PBP / PIP small | 2 | Base + CTA |
| PIP(Main) | 3 | Base + CTA + DisplayID |
| DP VRR / DP VRROFF | 3 | Base + CTA + DisplayID |
| HDMI VRR / HDMI VRROFF actual files | 4 | Base + CTA + DisplayID + DisplayID |

All sampled decoded DDC files had valid block checksums after hex decoding.

Important discrepancy to handle carefully:

- Workbook `G93SC EDID 사양` lists HDMI VRR/VRROFF as 3 blocks.
- Actual HDMI VRR/VRROFF `.ddc` files decode to 4 EDID blocks.
- Do not present this as an error without context.
- UI wording should be `Block 구성 확인 필요` or `사양서 표기와 실제 DDC block 수 차이 확인`.

---

## 7. Release Note Learnings

The release note uses practical HW-development issue language. This vocabulary should influence Workspace and Co-Pilot wording.

Representative issues:

- EDID color coordinate mismatch with G95SC.
- HDMI VRR/VRROFF block composition changed because SC CTA2 block was unsupported.
- CTA2 caused HDMI HDR luminance issue.
- PBP `3440x1440@120Hz` detection issue, fixed through HF-VSDB Max FRL value.
- DP chromaticity values missing.
- FreeSync Pro off still allowed AMD control panel VRR behavior.
- HF-VSDB VRR enable check removed for VRROFF.
- PIP Main HF-EEODB wrong reflection.
- Monitor Range Limit values adjusted.
- Base block resolution changed.
- DP VRR ON/OFF H blank value correction.
- FHD 120Hz support entry missing in DP VRR/VRROFF.
- HDMI certification failed because HDMI Video/3D Present exposed unsupported 4Kx2K 30Hz.
- DP HDR10+ Gaming value changed.
- HDR10 metadata value changed to `E5 01 8B 84 90 39`.
- HDMI PIP Main changed from 4 blocks to 3 blocks; HF-EEODB changed `E27803 -> E27802`.
- HDMI/DP VRR and VRROFF product IDs separated.
- PIP 480 mode removed 720x576 because the window size is 720x480.
- DP PIP Main changed Extension Flag from 01 to 02 to include 5K 60/120Hz list.

Design implication:

- Co-Pilot should not sound like software project management.
- It should speak in terms of Product ID, HF-EEODB, Range Limit, FRL, DSC, HDR metadata, VIC, DTD, block count, Extension Flag, checksum, and certification symptoms.

---

## 8. Workspace Direction

The Workspace is now defined as a Co-Pilot-driven work starting hub backed by a specification-to-DDC cross-check surface. The first screen should recommend the next EDID task, while the matrix remains the evidence layer for Product ID, Block, Timing, feature, file, and checksum checks.

Recommended table concept:

```text
Interface
EDID Name
EDID Ver
Product ID
Block
HF-EEODB
Preferred Resolution
Maximum Resolution
HDR
FreeSync
VRR
DSC
DDC File
Auto Check
Action
```

Recommended tabs/filters:

```text
HDMI1 | HDMI2 | DP | All
```

Recommended automation checks:

- Spec row exists but DDC file missing.
- DDC file exists but spec row missing.
- Product ID mismatch.
- EDID version mismatch.
- Block count mismatch or needs confirmation.
- Extension Flag mismatch.
- Preferred resolution mismatch.
- Maximum resolution / DisplayID timing missing.
- HDR metadata expected but missing.
- FreeSync or VRR expected but absent.
- HDMI DSC expected but absent.
- Checksum fail.

Recommended action labels:

- `누락 DDC 생성`
- `선택 DDC 검증`
- `사양서와 대조`
- `Timing 상세 보기`
- `Product ID 확인`
- `Block 구성 확인`
- `검증 전달 준비`

---

## 9. Gaming Monitor Common EDID Checklist Notes

Use this checklist as Co-Pilot vocabulary and rule context. Do not expose every checklist item in the Workspace table. Keep the center table focused on spec-DDC matching, and show only the most relevant checklist rules in the right Co-Pilot panel.

High-value checklist rules for the prototype:

- `Checklist #1 Block 구조`: prefer standard 3Block or 4Block structures. Treat HDMI VRR/VRROFF 3-vs-4 block differences as a release-standard confirmation item, not an immediate error.
- `Checklist #4 Product Code`: DP/HDMI, max resolution, VRR ON/OFF, PIP, and PBP variants must have properly separated Product IDs. HDMI1 and HDMI2 variants can share the same PID when the physical port pair represents the same mode.
- `Checklist #10 HDMI VRR CTA DTD`: HDMI VRR ON/OFF EDIDs should check QHD 60Hz and QHD 120Hz CTA DTD coverage when applicable.
- `Checklist #11 HDMI VRR VIC`: HDMI VRR ON/OFF should check UHD VIC97 and VIC118 support when the scaler/input path supports downscale use cases.
- `Checklist #14 AMD VSDB / MCCS`: HDMI VRR OFF should check FreeSync MCCS VCP Code `E9`; DP VRR OFF should remove the AMD Block.
- `Checklist #15/#16 YCbCr 4:2:0 Capability Map`: HDMI EDID may need VIC97/118 in YCbCr 4:2:0 Capability Map; DP EDID should not carry that block.
- `Checklist #18 HDR / HDR10+ / AMD VSDB brightness`: HDR Static Metadata, HDR10+ index, and AMD VSDB brightness values should match the product support scope.
- `Checklist #20/#21 Custom timing`: DP custom timing should consider Hblank/Vblank CTS and Mac compatibility; minimum vertical blanking interval should be at least 100us when possible.
- `Checklist #22 HF-VSDB ALLM`: scaler monitor EDIDs should confirm ALLM is unchecked unless the product architecture requires otherwise.

Compare implication:

- Compare should center on decoded EDID field diffs across multiple DDC files: `Base`, `CTA`, `DisplayID`, and `File/Checksum`.
- Checklist rules should not become the center matrix rows.
- Use checklist rules as Co-Pilot interpretation hints for Product ID, Extension Count, AMD VSDB, HF-VSDB, MCCS E9, ALLM, and custom timing.

---

## 10. HW-Oriented UI Wording

Avoid generic software/project terms:

| Avoid | Prefer |
|---|---|
| Release / review gate language | 검증 전달 가능 / 검증 전달 후보 / 출력 준비 |
| Review package | 검증 전달 자료 |
| Automation Queue | 자동 대조 필요 항목 |
| Coverage | DDC 생성 현황 / 사양서 대비 생성 현황 |
| Generate Missing | 누락 DDC 생성 |
| Validate Selected | 선택 DDC 검증 |
| Prepare Review | 검증 전달 준비 |
| Sync Needed | 사양서-파일 대조 필요 / 변경점 반영 필요 |
| Propagation Source | 파생 EDID 기준본 |
| Compare-ready | 비교 검토 가능 |

Example Co-Pilot wording:

```text
HDMI1 VRR EDID는 사양서 기준 Product ID 7463, EDID 1.3, HDR/FreeSync/HDMI VRR/DSC 모두 O입니다.
현재 DDC 파일은 checksum 정상이며, DisplayID에 5120x1440@240Hz timing이 포함되어 있습니다.
다만 사양서의 Block# 표기와 실제 DDC block 수가 다르게 보이므로 Block 구성 확인이 필요합니다.
```

Example Tool card wording:

```text
Spec-DDC Cross Check
Product ID: 7463 OK
EDID Ver: 1.3 OK
Checksum: OK
Range Limit: 48~240Hz OK
Block 구성: 사양서 3 / DDC 4, 확인 필요
```

---

## 11. Current v2 Design Application

This knowledge is currently applied as follows:

| Screen | Applied knowledge |
|---|---|
| Workspace | G93SC EDID spec-like table, DDC file status, Product ID/Block/Timing/Feature checks |
| Generation | PBP(3440) 생성 샘플, 기준 DDC와 사양서 source 기반 결정표, Panel Timing Profile 기반 Timing 추천 방향 |
| Editor | ATP Manager-style Block Field editing, Base Color Characteristics 일괄 수정 |
| Compare | Multi-DDC field diff across Base, CTA, DisplayID, File/Checksum groups |
| Output | `.ddc`, `.xml`, `.txt`, Release Note package preparation |
| Co-Pilot | Checklist rule interpretation, HW-oriented Korean wording, AI/Tool separation |

---

## 12. Prototype Scenario Anchors

Use these scenarios when writing new UI samples:

1. **PBP(3440) missing/create flow**
   - Product ID `745F`
   - EDID 1.3
   - 2 blocks
   - Preferred `3440x1440 @ 60Hz`
   - Max `3440x1440 @ 120Hz`

2. **VRR / VRROFF verification flow**
   - VRR Product ID `7463`
   - VRROFF Product ID `749B`
   - HDR/DSC remain enabled
   - FreeSync/VRR disabled for VRROFF
   - HDMI actual DDC block count may differ from workbook summary

3. **Project-wide color coordinate 일괄 수정**
   - Treat color coordinate values as project-wide consistency data.
   - Always show target DDC selection and apply-impact preview before apply.
   - Show affected field/byte and checksum impact.

4. **Panel-based new model EDID generation**
   - Treat Panel Timing Profile as a required Generation input.
   - Analyze a similar model EDID as a full inheritance source, not only as a timing file.
   - Group timing candidates into product core, same-ratio compatibility, QHD/PBP/PC compatibility, CTA VIC/source compatibility, and confirm/exclude.
   - Keep Co-Pilot recommendation simple, but provide Timing Detail and Tool evidence on demand.

