# Monster Hunter Wilds — Artian / Gogma FutureSight

**Version: v31.0 RC3 · Release Candidate / 공개 테스트판**  
**Unofficial fan-made local tool · 한국어 / English**

몬스터 헌터 와일즈의 **일반 아티어·거극 아티어** 관측 결과로 Base Seed와 제작·복원·스킬 카운터를 역산하고, 앞으로의 결과를 조회·관리하는 로컬 HTML 도구입니다. 별도 로그인이나 서버 전송 없이 브라우저에서 실행합니다. 게임 세이브를 직접 수정하지 않습니다.

A local browser-based tool to record Artian/Gogma observations, reverse-search RNG seeds and counters, and view future crafting, reinforcement and skill outcomes. It does not modify game saves or upload observations to a server.

## 다운로드 / Download

저장소의 **`MHW-Wilds-FutureSight.zip`**을 다운로드하여 압축 해제하세요.  
Download and extract **`MHW-Wilds-FutureSight.zip`** from this repository.

```text
MHW-Wilds-FutureSight.zip
├── MHW-Wilds-FutureSight.html       # 실행 파일 / Tool
└── mhw-data/
    └── observations.json            # 가상 샘플 / Synthetic demo ONLY
```

압축 해제한 `MHW-Wilds-FutureSight.html`을 **Chrome 또는 Edge**에서 열고 사용하세요. 스마트폰·다른 브라우저에서는 파일 접근이나 장시간 검색이 제한될 수 있습니다. 

Open `MHW-Wilds-FutureSight.html` in **Chrome or Edge**. Folder APIs and heavy searches can be limited on some mobile browsers.

**중요 / Important:** `mhw-data/observations.json`은 실제 플레이어 정보가 전혀 없는 **가상 샘플**입니다. 자신의 기록이 있다면 먼저 별도로 백업하세요. 기존 JSON을 샘플로 덮어쓰지 마세요. 

The included JSON contains **synthetic observations only**. Back up your personal observations separately; never overwrite them with the sample.

## 주요 기능 / Features

- 일반 아티어 제작 카운터 관리 및 무기별 미래시 / Standard Artian crafting and per-weapon forecasts
- 거극 복원 초기화·구성 유지·거극 스킬 미래시 / Gogma Reset, Keep and skill forecasts
- 캐릭터별 Base Seed 및 독립 카운터, 진행 순번 이동·예측 자동 표시 / Character-based counters and roll advancement
- 관측 JSON 백업·복원 및 CSV 내보내기 / JSON backup and restore, CSV export
- 실시간 보너스 입력 검증 및 Reset/Keep 의심 패턴 경고 / Live bonus validation and suspicious Reset/Keep pattern warnings
- 장시간 검색 보호 및 일시정지·재개 / Adaptive search safeguards, pause and resume
- 한국어 / English 전환 / Language toggle

## 가상 샘플 검증 / Synthetic test fixture

샘플 JSON을 **새 캐릭터 기록이 없는 상태에서** 불러오세요. 정답 시드·카운터는 파일에 미리 확정값으로 저장하지 않았습니다. Base Seed를 모르는 전체 역산은 오래 걸릴 수 있습니다. 빠른 검증에는 아래 가상 시드를 직접 입력하세요.

Import the sample into a fresh profile. Its confirmed seed/counters are intentionally unset. For a quick check, supply the known synthetic seed below rather than running a full seed search.

| Test | Expected value |
|---|---|
| Synthetic Base Seed | `35722` |
| Standard Artian | 차지액스 / Charge Blade · 불속성 / Fire |
| Standard Artian counter | `163` |
| Gogma Artian | 태도 / Long Sword · 용속성 / Dragon |
| Gogma Reset counter | `807` |
| Gogma Skill counter | `1051` |
| Observations | Artian 10 × 5; Reset 10 × 5; Skill 10 × 2 |

테스트용 관측값은 이번 RC3의 기존 RNG 함수를 사용해 생성했습니다. 실제 게임 결과와의 일치를 보장하는 자료는 아닙니다.

The fixture was generated from the unchanged RC3 RNG functions and is not an in-game accuracy guarantee.

## SHA-256 / Integrity verification

| File | SHA-256 |
|---|---|
| `MHW-Wilds-FutureSight.html` (inside ZIP) | `5d5edc9da24305599a8581e63a5eb615a421e029040c3875822cd7925af495b6` |
| `MHW-Wilds-FutureSight.zip` | `4435a3cdbcd36ea64f962208eab99b442b066e8aaabadaa5a3e91e8785db1c26` |

Windows PowerShell:

```powershell
Get-FileHash .\MHW-Wilds-FutureSight.zip -Algorithm SHA256
Get-FileHash .\MHW-Wilds-FutureSight.html -Algorithm SHA256
```

파일을 다시 저장하거나 압축을 새로 만들면 SHA-256 값이 달라집니다. 체크섬 일치는 배포 파일의 무결성만 확인하며, 동작 안전성·미래시 정확성을 보증하지 않습니다.

Hashes will change if you edit or repackage the files. Integrity checking does not guarantee safety or in-game correctness.

## v31.0 RC3 변경 사항 / Changes

- 복원 보너스 입력값의 불가능한 조합을 실시간 검사 / Real-time validation of impossible bonus combinations
- 3회 연속 동일 슬롯 구성에 주의, 4회 이상에 강한 경고 / Warnings for 3 or more identical successive slot compositions
- Reset/Keep 방식 사전 검사와 검색 전 종합 검증 / Pre-search Reset vs. Keep validation
- 적응형 검색 보호, 자동 일시정지·재개 / Adaptive search guard with pause/resume
- 부분 일치 관측 오류 진단과 기존 관측·카운터 관리 기능 유지 / Observation mismatch diagnostics and prior features retained
- 이번 배포본의 데모/플레이스홀더를 개인 관측값이 아닌 가상 데이터로 정리 / Replaced embedded demonstration data with synthetic fixture values

## 주의사항 / Disclaimer

**이 도구는 비공식 팬 제작물이며, CAPCOM의 승인·제휴를 받은 제품이 아닙니다.** 게임 업데이트·세이브 시점·관측 방식에 따라 결과가 달라질 수 있습니다. 중요한 재료를 사용하기 전에 게임에서 교차 검증하고 세이브 및 개인 관측 기록을 백업하세요. 본 도구는 개인 연구·참고용이며 **현재 상태 그대로(AS IS)** 제공됩니다. 법률상 배제할 수 없는 책임을 제외하고 정확성·적합성 또는 무중단 동작을 보증하지 않습니다.

This is an unofficial fan tool not endorsed by or affiliated with CAPCOM. Verify predictions in-game and back up saves and observations. Provided **AS IS**, without warranties to the extent permitted by applicable law.

## 출처 및 라이선스 / Credits and licensing

이 프로젝트는 다음 공개 도구의 연구·구현을 참고했습니다. 원저작자의 권리를 존중하며, 원본 코드에 새 라이선스를 부여하지 않습니다. 별도의 프로젝트 전체 MIT/Apache 라이선스를 선언하지 않습니다.

This project builds upon research and implementation from these public tools. Original authors retain their rights; no project-wide MIT/Apache license is declared here.

- **Gogma Artian Roll Planner (GARP)** — WiseHorror: https://github.com/WiseHorror/Gogma-Artian-Roll-Planner
- **Gogma Seed Finder** — apeshinzo78: https://github.com/apeshinzo78/GogmaSeedFinder
- **Special Thanks to 비스트 헌터즈**: https://open.kakao.com/o/g50ORbXg

해당 원본의 적용되는 라이선스·저작권 고지 및 재배포 조건을 따라야 합니다. 원본에 포함된 라이선스가 별도로 요구하는 문구는 유지하세요.

Observe each upstream project's copyright, license notice and redistribution conditions.

**Release:** v31.0 RC3 (pre-release)  
**Date:** 2026-12-07
