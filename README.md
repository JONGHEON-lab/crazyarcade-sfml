# CrazyArcade-SFML

C++ · SFML 3.1.0 기반 **2인 로컬 물풍선 대전 게임** (팀 프로젝트)

한 대의 PC에서 두 명이 함께 플레이하며, 물풍선으로 블록을 부수고 아이템을 모아 상대를 먼저 가두면 승리합니다.

- 기간: 2026.09.14 ~ 2026.09.17
- 인원: 5명 (모블교육센터 C++ 팀 프로젝트)
- 원본 팀 저장소: [jsh161379/CrazyArcade-SFML](https://github.com/jsh161379/CrazyArcade-SFML)

## 시연영상

[![시연영상 보기](https://img.youtube.com/vi/TofVtgR45LY/hqdefault.jpg)](https://youtu.be/TofVtgR45LY)

▶ [YouTube에서 시연영상 보기](https://youtu.be/TofVtgR45LY)

## 주요 기능
- P1 / P2 키보드 입력·이동, 벽·블록 충돌 처리
- 물풍선 설치·타이머, 십자 폭발 범위, 연쇄 폭발
- 고정 벽 / 파괴 가능한 블록 / 밀 수 있는 상자 / 숨을 수 있는 수풀 타일
- 블록 파괴 시 확률적 아이템 생성 (물풍선 개수, 물줄기 길이, 속도, 바늘)
- 시작 · 캐릭터 선택 · 결과 화면, HUD, BGM·효과음

## 기술 스택
C++17 · SFML 3.1.0 (Graphics / Window / Audio) · Visual Studio 2022 · Git / GitHub (기능별 브랜치 개발)

## 내 담당 (노종헌) — 맵 · 블록 시스템
| 파일 | 내용 |
|---|---|
| `TileMap.h` / `TileMap.cpp` | 15×13 타일 맵 구조와 레이아웃, 맵 출력(지면·오브젝트 행 단위 렌더링) |
| | 타일 종류 판정: 고정 벽, 파괴 가능 블록, 밀 수 있는 상자, 수풀 |
| | 이동 가능 여부 판단(`isWalkable`), 월드 좌표 → 타일 좌표 변환(`worldToTile`) |
| | 블록 파괴(`destroyBlock`), 상자 밀기(`tryPushCrate`), 맵 초기화(`reset`) |

## 팀 역할 분담
| 파트 | 내용 |
|---|---|
| 플레이어 | P1/P2 입력·이동, 충돌 방지, 생존·상태 관리, 렌더링 (`Player.*`) |
| 맵 / 블록 | 맵 구조·출력, 벽·블록, 이동 가능 판단, 블록 파괴 (`TileMap.*`) — **노종헌** |
| 물풍선 / 폭발 | 설치·타이머, 폭발 범위·충돌, 연쇄 폭발, BGM (`WaterBalloon.cpp`) |
| 아이템 / UI | 아이템 생성·획득·효과, HUD/UI (`Item.*`, `UI.*`) |
| Game / 통합 | 게임 루프·상태, 화면 전환, 승패·재시작, 통합·테스트 (`Game.*`) |

## 빌드 방법 (Windows)
1. [SFML 3.1.0](https://www.sfml-dev.org/download/) (Visual C++ 17 2022, 64-bit)을 `C:\SFML-3.1.0`에 설치
2. `CrazyArcade.sln`을 Visual Studio 2022로 열고 **x64** 구성으로 빌드
3. `C:\SFML-3.1.0\bin`의 SFML DLL을 실행 파일 옆(또는 작업 디렉터리)에 복사
4. 작업 디렉터리를 프로젝트 폴더로 두고 실행 (`assets/`, `*.mp3`를 상대 경로로 불러옵니다)

## 폴더 구조
```
├── Game.*          게임 루프 · 화면 상태
├── Player.*        플레이어
├── TileMap.*       맵 · 블록   ← 내 담당
├── TileArt.*       타일 그리기(텍스처 없을 때 코드 드로잉)
├── WaterBalloon.cpp 물풍선 · 폭발
├── Item.*          아이템
├── UI.*            HUD
├── assets/         캐릭터 · 아이템 · 배경 이미지, 폰트
└── *.mp3           BGM · 효과음
```
