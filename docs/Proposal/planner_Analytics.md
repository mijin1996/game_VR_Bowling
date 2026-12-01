# 로그 · 지표 설계 — VR Bowling (BowllyBoll)



`D10-LOG` · v1.1 · `Draft` · 기획자

## 1. 목적
출시 후 측정할 지표를 정의합니다.
> 지금 구현: 로그 없습니다. VR에서 쓸 수 있는 도구 선택 → [F-08](common_needFix.md#8-정할-것)

## 2. 이름 규칙
- 이벤트 `evt_대상_동작`, 파라미터 `snake_case`, 공통 `app_version` · `device_model` · `session_id`
- 개인정보 · 머리 · 손 추적 원본 데이터는 넣지 않음.

## 3. 이벤트 목록
| 이벤트 | 발생 시점 | 파라미터 | 확인할 지표 |
|---|---|---|---|
| `evt_session_start` | 앱 시작 | first_open, seated_mode | 세션 · 앉아서 모드 비율 |
| `evt_level_start` | 레벨 시작 | level, song_id | 레벨별 시도 |
| `evt_throw` | 투구 판정 끝 | level, lane, pins_down, release_speed, strike, spare, one_more | **투구당 평균 핀 수 ([S-10](common_needFix.md))** · 손맛 ([S-12](common_needFix.md)) |
| `evt_level_end` | 클리어 · 실패 | level, result, score, goal, stars, fail_reason(score / time), play_sec | 레벨별 클리어율 · 실패 이유 |
| `evt_pause` | 일시정지 | reason(headset_off / menu) | [S-03](common_needFix.md) |
| `evt_song_pick` | 노래 선택 | song_id | 인기 곡 |

## 4. 지표 ↔ 이벤트
| 지표 | 계산 |
|---|---|
| 목표 곡선 검증 | 레벨별 `score ÷ goal` 분포 — 클리어율이 레벨마다 완만히 떨어지는지 |
| 투구당 평균 핀 수 | `evt_throw.pins_down` 평균 → [S-04](common_needFix.md) 곡선의 기준점 |
| 실패 이유 | `fail_reason` 비율 — 시간 초과가 많으면 30초가 짧은 것 |

**[선그래프] 레벨별 클리어율 목표 (예시)**
```mermaid
xychart-beta
  title "레벨별 클리어율 목표 (%)"
  x-axis ["L1", "L2", "L3", "L4", "L5", "L6", "L7", "L8", "L9", "L10"]
  y-axis "%" 0 --> 100
  line [90, 85, 80, 72, 65, 58, 50, 43, 36, 30]
```
