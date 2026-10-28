# 온보딩 가이드

> **문서 상태:** 초안 · **담당:** kjinwoo12 (관련 역할: 프로그래밍) · **마지막 정리:** 2026-10-27
>
> 상태 뜻과 고치는 규칙은 [[홈|Home]]의 "문서 운영 규칙"을 보세요.

처음 합류한 분이 프로젝트를 받아 열고 실행해 보기까지의 순서입니다.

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
| GitHub 계정 | 팀 레포를 Fork하고 PR을 올릴 때 필요합니다 |

## 3. 받아서 열기

1. GitHub에서 팀 레포(https://github.com/kjinwoo12/UE5NetworkFps)를 Fork합니다. 팀 레포는 나중에 GitHub 조직으로 옮기며, 그때 주소가 바뀝니다.
2. 자기 Fork를 받고, 팀 레포를 upstream으로 등록합니다.
   ```
   git clone https://github.com/<내 계정>/UE5NetworkFps.git
   cd UE5NetworkFps
   git remote add upstream https://github.com/kjinwoo12/UE5NetworkFps.git
   ```
3. `UE5NetworkFps.uproject`를 더블클릭합니다. "모듈을 다시 빌드할까요?" 창이 뜨면 **예**를 누릅니다(수 분~수십 분).
   - 빌드가 실패하면 `.uproject` 우클릭 → *Generate Visual Studio project files* → `.sln`을 열고 `Development Editor` / `Win64`로 빌드합니다.
4. 에디터가 열리면 콘텐츠 브라우저 설정에서 **Show Plugin Content**를 켭니다(히어로·맵 에셋은 `FpsCore`, `FpsMaps` 플러그인 안에 있습니다). 무기 에셋은 `Content/FpsWeapons/`, 1인칭 애님 블루프린트와 컨트롤 릭은 `Content/Characters/Heroes/Mannequin/`에 있습니다.

## 4. 실행해 보기

| 레벨 | 위치 | 용도 |
|---|---|---|
| `L_FpsFiringRange_WP` | `FpsMaps/Maps/` | 사격장. 1인칭, 사격, 정조준 확인 |
| `L_FpsRigTest` | `FpsMaps/Maps/` | 평지. 치수 실측, 애니메이션 1인칭 확인 |

레벨을 열고 **Play**를 누릅니다(FPS Experience로 들어가야 1인칭이 적용됩니다). 조작: WASD 이동, 마우스 시점, 좌클릭 사격, 우클릭 정조준, Space 점프, Ctrl 앉기, Left Shift 대시(히어로 스킬로 교체 예정).

**애니메이터·캐릭터 아티스트:** 새 애니메이션이나 메시는 반드시 플레이 중 1인칭 화면에서 확인합니다. 3인칭 미리보기에서 괜찮아도 1인칭(눈 위치)에서 손·팔·목이 이상할 수 있습니다. 아래를 끝까지 내려다보고, 걷고, 정조준까지 해 봅니다.

**멀티 확인:** Play 옆 메뉴에서 *Number of Players* 2, *Net Mode* Play As Listen Server로 두 창을 띄워 상대 화면(3인칭)을 함께 봅니다.

## 5. 작업 공유와 합치기

### 할 일과 결정

- 작업과 의사 결정은 GitHub [Issues](https://github.com/kjinwoo12/UE5NetworkFps/issues)로 만듭니다. 이슈를 만들 때 "작업" 또는 "의사 결정" 템플릿을 고릅니다.
- 진행 상황은 [Projects 보드](https://github.com/users/kjinwoo12/projects/4)(Todo / In Progress / Done)에서 봅니다.
- 로드맵은 [마일스톤](https://github.com/kjinwoo12/UE5NetworkFps/milestones)(M0~M5)으로 관리합니다.

### 스크럼

주 1회 스크럼에서 각자 Done, Todo, Issue를 공유합니다. 기록은 [Discussions](https://github.com/kjinwoo12/UE5NetworkFps/discussions)의 General 카테고리에 남깁니다. 요일과 시간은 【미정】(팀원이 모이면 정함).

### 브랜치와 PR

브랜치는 git flow로 관리합니다.

| 브랜치 | 용도 |
|---|---|
| `main` | 배포 |
| `develop` | 다음 배포를 모으는 곳 |
| `feature/<이름>` | 기능 작업 |
| `release/<버전>` | 배포 준비 |
| `hotfix/<이름>` | 배포 후 긴급 수정 |

1. 자기 Fork 안에서는 브랜치를 자유롭게 씁니다.
2. 작업이 끝나면 팀 레포의 해당 `feature/<이름>` 브랜치로 PR을 올립니다.
3. `feature/*`를 `develop`에 합치는 것은 메인테이너가 합니다.
4. 팀 레포의 최신 내용은 `git fetch upstream`으로 받아 자기 브랜치에 합칩니다.

커밋 메시지 규칙은 【미정】입니다.

### 바이너리 에셋 주의

- `.uasset`, `.umap`은 바이너리라 **두 사람이 같은 파일을 동시에 고치면 합칠 수 없습니다.** 공용 에셋(공용 애님 BP, 히어로 섀시, 공용 맵)을 고치기 전에 채널에 먼저 알립니다. 【파일 잠금 방식 미정】
- GitHub는 100MB가 넘는 파일을 받지 않습니다. lfs 사용은 일정 크기 이상부터는 유료이므로, 큰 텍스처·사운드 원본은 저장소에 넣지 않고, 엔진에 들어가는 크기로 줄여 넣습니다.
- 원본 작업 파일(.blend, .spp, .psd 등)은 저장소 밖에 둡니다. 【공유 위치 미정】
- `Saved/`, `Intermediate/`, `Binaries/`, `DerivedDataCache/`는 커밋하지 않습니다(`.gitignore`에 있음).

## 6. 1인칭 관련 파일을 고쳤다면

1인칭 몸·무기·애니메이션(특히 `ABP_Mannequin_FirstPersonCopy`, 그립 프로파일, 이동 애니메이션)을 바꿨다면 회귀 검사를 돌려 통과를 확인합니다. 실행법은 저장소 `Tools/FpRigRegression/README.md`를 보세요. 직접 돌리기 어려우면 메인테이너에게 요청합니다. 걸을 때 오른손목 항목의 실패는 알려진 결과입니다.

## 7. 질문은

- 기획 문서에서 이해가 안 되거나 사양과 다르게 해야 할 이유가 있으면, 고치기 전에 먼저 물어봅니다.
- 소통 채널: 【미정】. 주 1회 스크럼은 5장을 보세요.
