# 서버 · 데이터 연동 — VR Bowling (BowllyBoll)



`D08-SERVER` · v1.1 · `Draft` · 서버 개발자

## 1. 목적
데이터 저장 위치와 서버 검증 범위를 정의합니다.

## 2. 지금 저장하는 것 (코드 기준)
**아무것도 저장하지 않습니다.** 레벨 진행 · 기록은 앱을 끄면 사라짐.

## 3. 저장 위치 (제안)
| 데이터 | 저장 위치 | 이유 |
|---|---|---|
| 레벨별 최고 점수 · 별 개수 · 클리어 여부 | 기기 | 개인 기록(타 사용자 비공개) |
| 마지막으로 고른 곡 · 음량 | 기기 | |
| 플레이 설정 (앉아서 모드 · 키 높이 · 주손) | 기기 | |
| 레벨 팩 구매 | 스토어 구매 기록 | 재설치 시 복원 |
| 랭킹 (보류) | 서버 또는 스토어 리더보드 | 위조 방지 |

**저장 형식 (제안)** — 데이터 원본 JSON 규칙과 맞춤.
```json
{
  "version": 1,
  "seated_mode": false,
  "dominant_hand": "right",
  "levels": [
    { "level": 1, "best_score": 620, "stars": 3, "cleared": true }
  ]
}
```
> `Application.persistentDataPath`에 파일 하나로 저장합니다. 불러오기 실패 시 기본값으로 시작하고 원본은 `.bak`으로 남김.

## 4. 레벨 데이터
| 항목 | 내용 |
|---|---|
| 지금 | 목표 점수 · 기회 · 시간은 [밸런스](planner_Balance.md) `Balance/level_goal.json` · `rule_params.json`에 정리, 코드 · 씬 값과 같은지 확인 |
| 레벨 팩 | 레벨을 JSON으로 추가하는 구조를 만들면 업데이트 · DLC가 쉬워짐 → [F-05](common_needFix.md#8-정할-것) |
