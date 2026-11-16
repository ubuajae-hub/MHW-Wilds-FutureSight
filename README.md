# Monster Hunter Wilds — Artian / Gogma FutureSight

**무료 · 비상업적 · 비공식 팬 도구 · GitHub 공개 준비 중**  
**Free · Non-commercial · Unofficial fan-made tool · Preparing for GitHub release**

몬스터 헌터 와일즈의 **일반 아티어**와 **거극 아티어** 관측 기록을 관리하고, Base Seed 및 카운터를 역산하여 앞으로의 제작·복원·스킬 결과를 살펴보는 **로컬 HTML 도구**입니다.

A **local HTML tool** for Monster Hunter Wilds that records **standard Artian** and **Gogma Artian** observations, recovers an RNG base seed and counters, and explores future crafting, reinforcement, and skill outcomes.

> **사용 범위 / Intended use**  
> 한국어: 몬스터 헌터 와일즈 커뮤니티를 위한 무료·비상업적 도구입니다. 개인 연구와 예측 결과 확인을 목적으로 하며, 공식 게임 도구가 아닙니다. 게임 파일이나 세이브를 자동으로 수정하지 않습니다.  
> English: This free, non-commercial tool is intended for the Monster Hunter Wilds community, for personal research and exploring predictions. It is not an official game tool and does not automatically modify game files or saves.

## 파일 구성 / Repository contents

한국어: GitHub 저장소에는 다음 **두 파일만** 보관합니다.  
English: The GitHub repository is intended to contain **only these two files**.

```text
MHW-Wilds-FutureSight/
├── README.md
└── MHW-Wilds-FutureSight.zip
```

ZIP 압축 파일의 권장 구조 / Recommended ZIP layout:

```text
MHW-Wilds-FutureSight/
├── MHW-Wilds-FutureSight.html
└── mhw-data/
    └── observations.json
```

한국어: HTML 파일명은 예시입니다. 실제 완성 HTML 파일명은 달라도 되지만, **완성된 실행용 HTML**이 ZIP에 반드시 포함되어야 합니다. `observations.json`은 실제 개인 기록이 아닌 **가상 테스트 데이터**입니다.

English: The HTML filename is illustrative; the completed HTML may use a different filename. The ZIP **must include the runnable, completed HTML**. The included `observations.json` is **synthetic test data**, not a real player's records.

## 파일 무결성 검증 / File integrity verification (SHA-256)

한국어: 아래 체크섬은 **배포 파일의 특정 내용**에 대한 SHA-256 값입니다. 압축 해제한 HTML과 다운로드한 ZIP이 아래 값과 일치하는지 확인하세요. 일치하지 않으면 파일 변경 또는 손상 가능성이 있으므로 실행하지 말고 원본을 다시 확인하세요.

English: These SHA-256 checksums identify the **exact file contents** of this release. Compare them with the extracted HTML and downloaded ZIP. If a hash does not match, the file may have changed or become corrupted; do not run it until the source is checked.

| 파일 / File | SHA-256 |
|---|---|
| `MHW-Wilds-FutureSight.html` | `A767936DEF9A192FD1A85E9493BFCA2940E67DA00DD13BFD86DDB7850E225897` |
| `MHW-Wilds-FutureSight.zip` | `6198B14F924C8287076C2D7F8C06A17113FB761B4A2DE71356682DA7A4149C5F` |

한국어: HTML 해시는 업로드된 파일과 대조했으며, ZIP 해시는 배포자가 Windows PowerShell에서 계산해 제공한 값입니다. **ZIP 파일 자체는 여기서 별도로 재검증하지 않았습니다.** HTML이나 ZIP을 수정·재압축하면 해당 파일의 해시를 새로 계산하고 README도 업데이트해야 합니다.

English: The HTML hash was independently compared with the uploaded file. The ZIP hash was supplied by the distributor from a local Windows PowerShell calculation; **the ZIP archive has not been independently rechecked here**. After modifying or repackaging either file, recalculate its hash and update this README.

**Windows PowerShell에서 확인 / Verify in Windows PowerShell:**

```powershell
Get-FileHash .\MHW-Wilds-FutureSight.html -Algorithm SHA256
Get-FileHash .\MHW-Wilds-FutureSight.zip  -Algorithm SHA256
```

> **주의 / Note:** SHA-256 일치는 해당 파일이 기록된 체크섬과 같다는 뜻이지, 코드가 안전하다거나 게임 내 예측이 정확하다는 보증은 아닙니다.  
> A matching SHA-256 hash confirms file integrity against the published checksum; it does not guarantee that the software is safe or that its predictions are correct.

## 주요 기능 / Key features

| 한국어 | English |
|---|---|
| 일반 아티어 제작 관측값 기록 및 무기별 제작 카운터 추적 | Record standard Artian crafting observations and track per-weapon crafting counters |
| 거극 아티어 복원 보너스, 시리즈 스킬, 그룹 스킬 관측 | Record Gogma reinforcement bonuses, series skills, and group skills |
| 캐릭터별 공통 Base Seed와 독립적인 카운터 관리 | Maintain a shared base seed and separate counters for each character |
| 최대 10명 캐릭터의 관측 기록을 `observations.json`에 저장 | Store observation records for up to 10 characters in `observations.json` |
| 관측값 역산, 미래시 필터링 및 CSV 내보내기 | Reverse-search recorded outcomes, filter forecasts, and export CSV files |
| 한국어 / English 인터페이스 전환 | Korean / English interface toggle |
| 브라우저에서 로컬 실행 | Run locally in a browser |

## 시작하기 / Getting started

**1. ZIP 다운로드 및 압축 해제 / Download and extract**

한국어: `MHW-Wilds-FutureSight.zip`을 다운로드한 다음 전체 압축을 풉니다.  
English: Download `MHW-Wilds-FutureSight.zip` and extract all files.

**2. HTML 실행 / Open the HTML tool**

한국어: 압축을 푼 폴더에서 HTML 파일을 **Chrome 또는 Edge**로 엽니다.  
English: Open the HTML file from the extracted folder in **Chrome or Edge**.

**3. 샘플 관측 기록 불러오기 / Import sample observations**

한국어: 화면의 **관측 기록 불러오기** 기능을 사용해 `mhw-data/observations.json`을 선택합니다. 테스트용 캐릭터가 불러와지는지 확인합니다.  
English: Use the **Import observations** feature to load `mhw-data/observations.json`. Confirm that the test character appears.

**4. 역산 실행 / Run the reverse search**

한국어: 일반 아티어 또는 거극 아티어의 **역산 시작**을 눌러 아래의 가상 기준값과 비교합니다. 샘플에는 정답 Base Seed나 확정 카운터를 미리 저장하지 않았습니다.  
English: Start the reverse search in either standard Artian or Gogma Artian mode and compare the output with the synthetic reference values below. The sample does not pre-store the answer as a confirmed base seed or counter.

**5. 실제 캐릭터 기록은 따로 보관 / Keep real character data separate**

한국어: 실제 기록을 사용하기 전에 개인 `observations.json`을 별도 위치에 백업하세요. 샘플 파일로 덮어쓰지 마세요.  
English: Back up your personal `observations.json` separately before using real character data. Do not overwrite it with the sample.

> **폴더 접근 / Folder access**  
> 한국어: 브라우저에서 폴더를 직접 연결하고 저장하는 기능은 브라우저 지원 여부와 접근 권한에 따라 달라질 수 있습니다.  
> English: Direct folder access and saving depend on browser support and permissions.

## 샘플 데이터 / Synthetic observation sample

한국어: 제공된 `observations.json`은 **실제 플레이어 데이터를 포함하지 않습니다**. 가상 Base Seed와 카운터를 정하고, v27 계산식에 따라 일반 아티어·거극 아티어 관측값을 순방향으로 생성한 테스트 파일입니다.

English: The provided `observations.json` **contains no real player's observations**. It was generated from a synthetic base seed and counters using the v27 calculation rules for standard Artian and Gogma Artian outcomes.

**형식 / Data format:** `mhw-observations`, `formatVersion: 3`  
**캐릭터 / Character:** `샘플 헌터 (가상)` / Synthetic Sample Hunter

### 역산 기대 결과 / Expected reverse-search results

| 항목 / Item | 기대값 / Expected value |
|---|---|
| Base Seed (가상 / synthetic) | `35722` |
| 일반 아티어 / Standard Artian | 차지액스 (Charge Blade) · 불속성 (Fire) |
| 일반 제작 카운터 / Crafting counter | `163` |
| 거극 아티어 / Gogma Artian | 태도 (Long Sword) · 용속성 (Dragon) |
| 거극 복원 카운터 / Gogma reinforcement counter | `807` |
| 거극 스킬 카운터 / Gogma skill counter | `1051` |
| 일반 아티어 관측 / Standard Artian observations | 10회 × 5칸 / 10 rolls × 5 slots |
| 거극 복원 관측 / Gogma reinforcement observations | 10회 × 5칸 / 10 rolls × 5 slots |
| 거극 스킬 관측 / Gogma skill observations | 10회 × 2개 / 10 rolls × 2 skills |

**검증 상태 / Validation status**

- 한국어: 가상 데이터 생성에 사용한 RNG 계산식으로 관측 결과를 재현하고 카운터 일치를 확인했습니다.
- English: The observation sequences were reproduced with the RNG calculation logic used to generate the synthetic data, and the target counters were checked for consistency.
- 한국어: **완성 HTML에서 실제 브라우저 역산이 성공하는지는 별도 확인이 필요합니다.** 데이터 일치는 실제 게임 결과나 전체 검색 범위에서의 유일성을 보장하지 않습니다.
- English: **Successful reverse searching in the completed HTML still requires a separate browser test.** Matching synthetic data does not guarantee in-game accuracy or uniqueness across the full search space.

## 주의사항 / Important notes

- **저장 시점 / Save state:** 한국어 — 관측 시작 전 세이브 상태와 이후 추첨 횟수가 달라지면 예측이 어긋날 수 있습니다.  
  English — Forecasts may differ if the save state or number of RNG draws has changed since the observations began.
- **실제 검증 / In-game validation:** 한국어 — 중요한 재료를 사용하기 전에는 추가 관측으로 결과를 검증하세요.  
  English — Verify predictions with additional observations before spending valuable materials.
- **개인정보 / Personal data:** 한국어 — 실제 캐릭터의 세이브 파일, 계정 정보, 개인용 관측 JSON은 이 저장소에 올리지 않는 것을 권장합니다.  
  English — Avoid committing real save files, account information, or personal observation JSON files to this repository.
- **백업 / Backups:** 한국어 — 새 버전 ZIP을 올리기 전에 이전 버전을 보관하세요.  
  English — Keep a copy of the previous ZIP before replacing it with a new version.
- **호환성 / Compatibility:** 한국어 — 게임 업데이트나 도구 변경으로 계산 결과가 달라질 수 있습니다.  
  English — Game updates or changes to the tool may affect compatibility and results.

## 이용자 책임 및 면책 / User responsibility and disclaimer of liability

**한국어**

본 도구 및 샘플 데이터는 개인적인 연구·참고 목적으로 **현재 상태 그대로(AS IS)** 제공됩니다. 개발자·관리자·기여자는 계산 결과의 정확성, 완전성, 안전성, 특정 목적에 대한 적합성, 게임 업데이트 이후의 호환성 또는 중단 없는 작동을 **보증하지 않습니다**.

**도구를 다운로드·설치·실행·수정하거나 예측 결과를 게임에 적용할지는 이용자가 스스로 판단하며, 그 사용에 따른 위험과 책임은 이용자 본인에게 있습니다.** 이용자는 사용 전에 세이브 파일과 중요한 데이터를 별도로 백업하고, 중요한 재료나 자원을 소비하기 전에 게임 내에서 결과를 독립적으로 확인해야 합니다.

**관련 법률이 허용하는 최대 범위에서**, 개발자·관리자·기여자는 본 도구의 사용, 오용 또는 사용 불능으로 발생하는 게임 데이터·세이브 손실, 아이템·재료 손실, 계정 제재, 데이터 손상, 소프트웨어·시스템 문제, 시간·금전적 손해 및 기타 직접적·간접적·부수적·특별·결과적 손해에 대하여 책임을 지지 않습니다. **다만 법률상 배제하거나 제한할 수 없는 책임은 제외합니다.** 이 문구가 게임 서비스 이용약관이나 제3자의 권리를 면제하는 것은 아닙니다.

**English**

This tool and its sample data are provided **"AS IS"**, for personal research and reference purposes only, **without warranties** of accuracy, completeness, safety, fitness for a particular purpose, compatibility with future game updates, or uninterrupted operation.

**Each user independently decides whether to download, install, run, modify, or rely on this tool and assumes the risks and responsibilities arising from their own use.** Users should maintain separate backups of saves and important data and independently verify any prediction in-game before spending valuable resources.

**To the maximum extent permitted by applicable law**, the developer, maintainer, and contributors disclaim liability for any loss of game data or saves, in-game items or materials, account sanctions, data corruption, software or system issues, loss of time or money, or other direct, indirect, incidental, special, or consequential damages arising out of the use, misuse, or inability to use this tool. **Nothing in this disclaimer excludes or limits liability that cannot legally be excluded or limited.** It does not waive game service terms or any third party's rights.

한국어: 이 도구는 Capcom 또는 게임 제작사·운영사의 공식 제품이 아니며, 승인이나 제휴를 의미하지 않습니다.  
English: This is an unofficial fan-made tool and is not endorsed by, affiliated with, or approved by Capcom or the game's developer/publisher.

## 출처 및 라이선스 / Credits and licensing

**한국어**

이 프로젝트는 몬스터 헌터 와일즈 커뮤니티를 위한 **무료·비상업적 파생 프로젝트**입니다. 아래 공개 도구의 연구와 구현을 참고하여 PS5 시드 역산, 일반 아티어·거극 아티어 미래시, 한국어·영어 인터페이스 등을 통합하고 확장했습니다.

원저작자의 기여와 권리를 존중합니다. 본 프로젝트는 아래 원본 프로젝트의 공식 후속작이 아니며, 원저작자와 공식적인 제휴 관계가 없습니다.

**English**

This is a **free, non-commercial derivative project** for the Monster Hunter Wilds community. It draws on research and implementations from the public tools below, bringing together and extending features such as PS5 seed recovery, standard Artian and Gogma Artian RNG forecasting, and a Korean/English interface.

All original authors retain their respective rights and credit. This project is not an official successor to or affiliated with the original projects.

### 원본 프로젝트 / Original projects

- **Gogma Artian Roll Planner (GARP)** — WiseHorror  
  https://github.com/WiseHorror/Gogma-Artian-Roll-Planner
- **Gogma Seed Finder** — apeshinzo78  
  https://github.com/apeshinzo78/GogmaSeedFinder

### Special Thanks / 특별 감사

- **비스트 헌터즈 (Beast Hunters)** — 몬스터 헌터 와일즈 커뮤니티  
  https://open.kakao.com/o/g50ORbXg

### 라이선스 안내 / Licensing notice

**한국어**

이 저장소는 현재 **MIT, Apache 2.0 등 프로젝트 전체에 적용되는 별도의 라이선스를 선언하지 않습니다**. 이 사실이 원본 코드의 라이선스를 변경하거나 원저작자의 권리를 대신하지는 않습니다.

원본에서 재사용한 코드와 자료는 각각의 원래 라이선스 및 허용 조건을 따릅니다. 해당 조건에 저작권 표시나 라이선스 고지 유지 의무가 있다면 이를 준수해야 합니다. GitHub 공개 전에 실제 재사용한 파일의 출처와 허용 조건을 확인합니다. 저장소 공개만으로 제3자에게 원본 자료의 무제한 재사용 권한이 부여되는 것은 아닙니다.

**English**

This repository currently **does not declare an MIT, Apache 2.0, or other project-wide license**. This does not relicense upstream code or supersede the original authors' rights.

Any reused upstream code or materials remain subject to their original licenses and permissions. Copyright notices and license texts must be retained where required. Before GitHub publication, verify the applicable conditions for any upstream files actually reused. Publishing this repository does not grant unrestricted rights to reuse third-party materials.

---

**상태 / Status:** GitHub 공개 준비 중 / Preparing for GitHub release  
**게임 / Game:** Monster Hunter Wilds  
**프로젝트 / Project:** MHW-Wilds-FutureSight
