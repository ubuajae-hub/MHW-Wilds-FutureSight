# Monster Hunter Wilds — Artian / Gogma FutureSight (v29)

**개인용 · 비공식 팬 도구 · Private 저장소**  
**Personal use · Unofficial fan-made tool · Private repository**

몬스터 헌터 와일즈의 **일반 아티어**와 **거극 아티어** 관측 기록을 관리하고, Base Seed 및 카운터를 역산하여 앞으로의 제작·복원·스킬 결과를 살펴보는 **로컬 HTML 도구**입니다.

A **local HTML tool** for Monster Hunter Wilds that records **standard Artian** and **Gogma Artian** observations, recovers an RNG base seed and counters, and explores future crafting, reinforcement, and skill outcomes.

> **사용 범위 / Intended use**  
> 한국어: 개인 연구와 백업을 위한 프로젝트입니다. 공식 게임 도구가 아니며, 게임 파일이나 세이브를 자동으로 수정하지 않습니다.  
> English: This project is for personal research and backup. It is not an official game tool and does not automatically modify game files or saves.

## 파일 구성 / Repository contents

한국어: GitHub 저장소에는 다음 **두 파일만** 보관합니다.  
English: The GitHub repository is intended to contain **only these two files**.

```text
MHW-Wilds-FutureSight/
├── README.md
└── MHW-Wilds-FutureSight-v29.zip
```

ZIP 압축 파일의 권장 구조 / Recommended ZIP layout:

```text
MHW-Wilds-FutureSight-v29/
├── 아티어_거극_통합미래시_v29.html
└── mhw-data/
    └── observations.json
```

한국어: HTML 파일명은 예시입니다. 실제 v29 완성 HTML 파일명은 달라도 되지만, **완성된 실행용 HTML**이 ZIP에 반드시 포함되어야 합니다. `observations.json`은 실제 개인 기록이 아닌 **가상 테스트 데이터**입니다.

English: The HTML filename is illustrative; the completed v29 HTML may use a different filename. The ZIP **must include the runnable, completed HTML**. The included `observations.json` is **synthetic test data**, not a real player's records.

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

한국어: `MHW-Wilds-FutureSight-v29.zip`을 다운로드한 다음 전체 압축을 풉니다.  
English: Download `MHW-Wilds-FutureSight-v29.zip` and extract all files.

**2. HTML 실행 / Open the HTML tool**

한국어: 압축을 푼 폴더에서 v29 HTML을 **Chrome 또는 Edge**로 엽니다.  
English: Open the v29 HTML file from the extracted folder in **Chrome or Edge**.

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
- 한국어: **v29 완성 HTML에서 실제 브라우저 역산이 성공하는지는 별도 확인이 필요합니다.** 데이터 일치는 실제 게임 결과나 전체 검색 범위에서의 유일성을 보장하지 않습니다.
- English: **Successful reverse searching in the completed v29 HTML still requires a separate browser test.** Matching synthetic data does not guarantee in-game accuracy or uniqueness across the full search space.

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

## 출처 및 라이선스 / Credits and licensing

한국어: 이 프로젝트는 다음 공개 도구의 연구와 구현을 참고한 **개인용 파생 작업**입니다. 원저작자의 기여와 권리는 존중되어야 합니다.

English: This is a **personal derivative project** informed by the research and implementations in the following public tools. Their creators' contributions and rights remain with them.

- **Gogma Artian Roll Planner (GARP)** — WiseHorror  
  https://github.com/WiseHorror/Gogma-Artian-Roll-Planner
- **Gogma Seed Finder** — apeshinzo78  
  https://github.com/apeshinzo78/GogmaSeedFinder

한국어: 이 저장소에는 현재 **MIT나 Apache 2.0 등 별도의 라이선스를 선언하지 않습니다**. 이것이 원본 코드에 새로운 라이선스를 부여하거나 원저작자의 권리를 대신한다는 뜻은 아닙니다. Private 저장소라고 해서 저작권·라이선스 의무가 없어지는 것도 아닙니다. 외부 공개 또는 재배포 전에는 각 원본의 라이선스 조건과 필요한 허락을 확인해야 합니다.

English: This repository currently **does not declare an MIT, Apache 2.0, or other project-wide license**. This does not relicense upstream code or supersede the original authors' rights. A private repository does not remove copyright or licensing obligations. Before public release or redistribution, review applicable upstream licenses and obtain any necessary permission.

---

**버전 / Version:** v29  
**상태 / Status:** 개인용 Private 보관 / Private personal archive  
**게임 / Game:** Monster Hunter Wilds  
**프로젝트 / Project:** MHW-Wilds-FutureSight
