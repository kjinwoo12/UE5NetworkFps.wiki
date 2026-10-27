# 온보딩 가이드

> **문서 상태:** 확정 · **담당:** kjinwoo12 (관련 역할: 프로그래밍) · **마지막 정리:** 2026-10-27
>
> 상태 뜻과 고치는 규칙은 [[홈|Home]]의 "문서 운영 규칙"을 보세요.

처음 합류한 분이 프로젝트를 받아 열고, 첫 작업을 main에 합치기까지의 순서입니다.

## 1. 먼저 읽을 것 (30분)

1. [[컨셉|Concept]]: 어떤 게임인지
2. 자기 역할의 [[작업 목록|Milestones-and-Tasks]]과 거기 걸린 사양 문서
3. [[네이밍 규칙|Naming-Conventions]]
4. 개발 일지(블로그): https://duplicated.tistory.com/134 , https://duplicated.tistory.com/135

## 2. 준비물

| 항목 | 내용 |
|---|---|
| OS | Windows 10/11 64bit |
| 엔진 | Unreal Engine **5.8.3** (Epic Games Launcher). 다른 버전으로 열면 에셋이 저장 버전 문제로 못 돌아갑니다 |
| C++ 빌드 | Visual Studio 2022 + "C++를 사용한 게임 개발" 워크로드 (아트·레벨 담당도 처음 한 번 빌드가 필요합니다) |
| Git | Git for Windows. GUI가 편하면 GitHub Desktop 또는 Fork |
| Git LFS | 【미정】 도입하면 설치 필요 ([[기획자가 정할 것|Planner-Decisions]] 21번) |
| 디스크 | 여유 100GB 이상 권장 (저장소 + 엔진 + 빌드 캐시) |
| GitHub 계정 | 저장소 협업자로 초대받아야 푸시할 수 있습니다 |

## 3. 받아서 열기

1. 저장소를 받습니다.
   ```
   git clone https://github.com/kjinwoo12/UE5NetworkFps.git
   ```
   저장소가 커서 처음 받는 데 시간이 걸립니다.
2. `UE5NetworkFps.uproject`를 더블클릭합니다. "모듈을 다시 빌드할까요?" 창이 뜨면 **예**를 누릅니다(수 분~수십 분).
   - 빌드가 실패하면 `.uproject` 우클릭 → *Generate Visual Studio project files* → `.sln`을 열고 `Development Editor` / `Win64`로 빌드합니다.
3. 에디터가 열리면 콘텐츠 브라우저 설정에서 **Show Plugin Content**를 켭니다(게임 에셋 대부분이 `FpsCore`, `FpsMaps` 플러그인 안에 있습니다).

## 4. 실행해 보기

| 레벨 | 위치 | 용도 |
|---|---|---|
| `L_FpsFiringRange_WP` | `FpsMaps/Maps/` | 사격장. 1인칭, 사격, 정조준 확인 |
| `L_FpsRigTest` | `FpsMaps/Maps/` | 평지. 치수 실측, 애니메이션 1인칭 확인 |

레벨을 열고 **Play**를 누릅니다. 조작: WASD 이동, 마우스 시점, 좌클릭 사격, 우클릭 정조준, Space 점프, Ctrl 앉기.

**애니메이터·캐릭터 아티스트:** 새 애니메이션이나 메시는 반드시 플레이 중 1인칭 화면에서 확인합니다. 3인칭 미리보기에서 괜찮아도 1인칭(눈 위치)에서 손·팔·목이 이상할 수 있습니다. 아래를 끝까지 내려다보고, 걷고, 정조준까지 해 봅니다.

**멀티 확인:** Play 옆 메뉴에서 *Number of Players* 2, *Net Mode* Play As Listen Server로 두 창을 띄워 상대 화면(3인칭)을 함께 봅니다.

## 5. 작업 흐름 (GitHub Flow)

```
main 최신 받기 → 브랜치 만들기 → 작업·커밋 → 브랜치 푸시 → 확인 → main에 합치기
```

1. main을 최신으로 받습니다: `git switch main` → `git pull`
2. 작업 브랜치를 만듭니다: `git switch -c art/assault-base-mesh` (이름 규칙: [[네이밍 규칙|Naming-Conventions]] 5장)
3. 작업하고 커밋합니다. 커밋 메시지 예: `art: Add assault hero base mesh`
4. 브랜치를 푸시합니다: `git push -u origin art/assault-base-mesh`
5. 결과 캡처와 함께 확인을 요청합니다. 확인되면 main에 합칩니다. (팀 합류 후 합치는 방식은 【미정】, [[기획자가 정할 것|Planner-Decisions]] 24번)

### 바이너리 에셋 주의

- `.uasset`, `.umap`은 바이너리라 **두 사람이 같은 파일을 동시에 고치면 합칠 수 없습니다.** 공용 에셋(공용 애님 BP, 히어로 섀시, 공용 맵)을 고치기 전에 채널에 먼저 알립니다. 【파일 잠금 방식 미정】
- GitHub는 100MB가 넘는 파일을 받지 않습니다. 큰 텍스처·사운드 원본은 저장소에 넣지 않고, 엔진에 들어가는 크기로 줄여 넣습니다.
- 원본 작업 파일(.blend, .spp, .psd 등)은 저장소 밖에 둡니다. 【공유 위치 미정】
- `Saved/`, `Intermediate/`, `Binaries/`, `DerivedDataCache/`는 커밋하지 않습니다(`.gitignore`에 있음).

## 6. 1인칭 관련 파일을 고쳤다면

1인칭 몸·무기·애니메이션(특히 `ABP_Mannequin_FirstPersonCopy`, 그립 프로파일, 이동 애니메이션)을 바꿨다면 회귀 검사를 돌려 통과를 확인합니다. 실행법은 저장소 `Tools/FpRigRegression/README.md`를 보세요. 직접 돌리기 어려우면 메인테이너에게 요청합니다. 걸을 때 오른손목 항목의 실패는 알려진 결과입니다.

## 7. 질문은

- 기획 문서에서 이해가 안 되거나 사양과 다르게 해야 할 이유가 있으면, 고치기 전에 먼저 물어봅니다.
- 소통 채널: 【미정】 (추천: 디스코드, 주 1회 온라인 회의)
