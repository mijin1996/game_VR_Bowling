# 밸런스 · 데이터

> 데이터 파일 (JSON · Unity `JsonUtility`로 바로 읽는 구조): [`rule_params.json`](planner_Balance/rule_params.json) · [`level_goal.json`](planner_Balance/level_goal.json)
> 값은 `BowlingGame` 씬 · 프리팹에 저장된 실제 값 기준


`D06-BAL` · v1.1 · `Review` · 밸런스 기획자

## 1. 규칙 파라미터 (`rule_params.json`)
| 항목 | 값 | 위치 |
|---|---|---|
| 최대 레벨 / 레벨당 목표 증가 / 핀 점수 | 10 / 500 / 100 | `LevelManager`, `GameManager` |
| 시작 기회 / ONE MORE 기회 / 최소 핀 / 레벨당 최대 | 1 / +1 / 1개 / 3번 | `LevelManager` |
| 판정 대기 / MISS 대기 / 던지기 제한 | 1.5초 / 8초 / 30초 | `LevelManager` |
| 쓰러짐 각도 / 고정 해제 거리 / 고정 해제 공 속도 | 45도 / 0.05m / 0.2m/s | `Pin` |
| 새 공 대기 / 던짐 인정 거리 / 회수 시간 | 0.5초 / 0.2m / 30초 | `BallSpawner`, `BALL` 프리팹 |
| 보관대 / 소켓 / 레인 / 레인당 핀 | 3 / 5 / 4 / 10 | 씬 |
| 판정 문구 페이드 / 표시 / 시작 크기 | 0.5초 / 1.5초 / 1.6배 | `ButtonManager` |
| 랭킹 보관 / 표시 | 10 / 5 | `Ranking`, `RankingBoard` |

## 2. 레벨당 최대 투구 수
**[흐름도] 레벨당 최대 투구 수**
```mermaid
flowchart TD
  T1(["▶ 1번째 투구"]):::start --> D1{"1개 이상 쓰러짐?"}:::dec
  D1 -->|N| MISS["✏️ MISS · 기회 0"]:::data --> F1(["⏹ FAIL"]):::endc
  D1 -->|Y| O1["✏️ ONE MORE 1 · 기회 +1"]:::data --> T2(["▶ 2번째 투구"]):::start --> D2{"1개 이상?"}:::dec
  D2 -->|N| F2(["⏹ FAIL"]):::endc
  D2 -->|Y| O2["✏️ ONE MORE 2 · 기회 +1"]:::data --> T3(["▶ 3번째 투구"]):::start --> D3{"1개 이상?"}:::dec
  D3 -->|N| F3(["⏹ FAIL"]):::endc
  D3 -->|Y| O3["✏️ ONE MORE 3 · 기회 +1"]:::data --> T4(["▶ 4번째 투구 (마지막)"]):::start --> F4(["⏹ 기회 0 → 끝"]):::endc
  classDef start fill:#2F8F6B,color:#fff,stroke:#2F8F6B
  classDef data fill:#A33A33,color:#fff,stroke:#A33A33
  classDef dec fill:#EE7E1C,color:#fff,stroke:#EE7E1C
  classDef endc fill:#6B7280,color:#fff,stroke:#6B7280
```

```
최대 투구 = 시작 기회 + ONE MORE 최대 = 1 + 3 = 4
          (ONE MORE를 받으려면 앞의 3번이 모두 1개 이상 맞혀야 함)
최대 점수 = 4 × 10핀 × 100 = 4,000점 (공 하나로 한 레인씩 칠 때)
```

## 3. 목표 점수 (`level_goal.json`)
```
목표(레벨)      = 레벨 × 500
투구당 필요 핀   = 목표 ÷ 100 ÷ 4
```
| 레벨 | 목표 | 필요 핀 | 투구당 필요 핀 | 공 하나로 한 레인씩 가능? |
|---|---|---|---|---|
| 1 | 500 | 5 | 1.25 | O |
| 3 | 1,500 | 15 | 3.75 | O |
| 5 | 2,500 | 25 | 6.25 | O |
| 7 | 3,500 | 35 | 8.75 | O |
| 8 | 4,000 | 40 | 10.00 | O (4투구 모두 스트라이크) |
| 9 | 4,500 | 45 | 11.25 | X |
| 10 | 5,000 | 50 | 12.50 | X |

**[막대그래프] 레벨별 투구당 필요 핀 (4투구 기준)**
```mermaid
xychart-beta
  title "레벨별 투구당 필요 핀"
  x-axis ["L1", "L3", "L5", "L7", "L8", "L9", "L10"]
  y-axis "핀" 0 --> 14
  bar [1.25, 3.75, 6.25, 8.75, 10, 11.25, 12.5]
```

## 4. 시간
```
one chance
|<------------- throw limit 30s ------------->|
                       |<- roll ->|<- 1.5s ->|
                     throw                 JUDGE
```
| 구간 | 시간 |
|---|---|
| 던지기 제한 | 기회마다 30초 (판정 중에는 멈춤) |
| 판정 대기 (핀이 멈춘 뒤) | 1.5초 |
| MISS 대기 (하나도 안 쓰러짐) | 8초 |
| 판정 문구 | 페이드 0.5초 · 표시 1.5초 |
