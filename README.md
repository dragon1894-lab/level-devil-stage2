# Moble Devil — Stage 2 (가시 방)

모블평생교육원 C++ 팀 미션에서 5명이 함께 만든 **Level Devil 모작 2D 플랫포머** 중 제가 맡은 **Stage 2** 코드입니다.
팀 전체 코드(공통 물리, 다른 스테이지, 빌드 설정)는 팀원들의 작업이라 이 저장소에는 넣지 않았습니다.

| 항목 | 내용 |
|---|---|
| 기간 | 2026.09.14 ~ 2026.09.17 |
| 인원 | 5명 · Stage 2 담당 (`Stage2.hpp`, `Stage2.cpp`) |
| 사용 기술 | C++17, SFML 3.1.0, Visual Studio |
| 협업 | 팀원마다 `StageX.hpp/.cpp` 한 쌍을 맡고, 공통 담당이 `StageManager`에 연결 |
| 시연 영상 | [youtu.be/WJXyKCaMrbs](https://youtu.be/WJXyKCaMrbs) (Stage 2는 0:05 ~ 0:10) |

![Stage 2 플레이](docs/images/stage2.gif)

## 팀 프로젝트 구조와 내 위치

```
main ── StageManager ── Stage1 → Stage2 → Stage3 → Stage4 → Stage5 → Stage6 → FinalStage
           │                ▲
           │                └ 내 담당 (IStage 인터페이스 구현)
           └ GameModel (공통): 이동·점프·중력·충돌·사망/재시작
```

- 플레이어 물리(좌우 192, 중력 2048, 점프 472)는 공통 `GameModel`이 처리하고, 스테이지 파일은 맵과 함정만 담당합니다.
- Stage 2는 `IStage`의 `spawnPoint`, `reset`, `update`, `solids`, `touchesHazard`, `isAtGoal`, `goalPoint`, `draw`를 구현합니다.

## Stage 2 설계

원작 2-5의 가시 방을 참고했습니다. 오른쪽 끝에서 출발해 **왼쪽 문**으로 가는 역방향 코스입니다.

| 순서 | 함정 | 작동 조건 | 움직임 |
|---|---|---|---|
| 1 | 이동 가시 | 가시 끝까지 18px 이내로 접근 | 0.2초 동안 왼쪽으로 58px 이동 |
| 2 | 구멍 | 구멍 오른쪽 끝 16px 전 | 바닥 52px이 0.06초 만에 꺼짐 |
| 3 | 가장자리 붕괴 | 구멍 왼쪽 가장자리 접근 | 왼쪽으로 24px 추가 붕괴 |
| 4 | 출구 앞 구멍 | 구멍 16px 전 | 바닥 40px 꺼짐 |
| 5 | 문 앞 가시 | 가시 20px 전 | 0.05초 만에 솟음 |

| 시작 | 이동한 가시 점프 | 바닥 붕괴 후 |
|---|---|---|
| ![](docs/images/stage2_start.jpg) | ![](docs/images/stage2_spike.jpg) | ![](docs/images/stage2_holes.jpg) |

## 구현 포인트

- **거리 트리거**: `update()`에서 플레이어 X좌표가 각 기준선보다 작아지면 함정 상태를 켭니다. 공중에서도 X만 비교하므로 일찍 점프해도 가시가 착지 지점으로 이동합니다.
- **충돌 목록 재구성**: 구멍이 열리면 `rebuildSolids()`가 왼쪽부터 커서를 옮기며 열린 구간을 빼고 바닥 사각형만 다시 등록합니다.
- **발판 남기기**: 구멍이 넓어진 뒤에도 캐릭터 한 명(16px + 4px)이 설 수 있는 발판을 남겨 클리어가 가능하게 했습니다.
- **가시 판정**: 가시를 받침·어깨·이빨 사각형으로 나눠, 보이는 모양대로 사망 판정을 합니다.
- **움직임**: 가시는 Ease-out(`1-(1-p)^2`)으로 빠르게 솟고 끝에서 멈추며, 바닥은 `p^2`로 가속하며 꺼집니다.

## 파일

| 파일 | 내용 |
|---|---|
| `src/Stage2.hpp` | 맵 배치값(`Stage2Layout`), 함정 상태 변수, `IStage` 함수 선언 |
| `src/Stage2.cpp` | 함정 작동 조건, 애니메이션, 충돌 목록, 사망 판정, 그리기 |

> 이 두 파일은 팀 프로젝트의 공통 파일(`IStage.hpp`, `Common.hpp`, `RenderCommon.hpp` 등)이 있어야 빌드됩니다.
