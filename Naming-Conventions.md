# 네이밍 규칙

> **문서 상태:** 초안 · **담당:** 【비어 있음】 (관련 역할: 모두) · **마지막 정리:** 2026-10-27
>
> **[검토 대기]** 표시는 기획자가 검토하기 전의 추천안입니다. 확정이 아니므로 이 값으로 작업을 시작하기 전에 확인하세요. 상태 뜻과 고치는 규칙은 [[홈|Home]]의 "문서 운영 규칙"을 보세요.

Lyra(Epic) 관례를 따릅니다. 이름은 영어, 단어는 PascalCase, 구분은 `_`. 한글·공백·특수문자는 쓰지 않습니다. [검토 대기]

## 1. 에셋 접두사

| 종류 | 접두사 | 예 |
|---|---|---|
| 블루프린트(액터, 컴포넌트) | `B_` | `B_FpsRifle`, `B_Payload` |
| 히어로 Pawn 블루프린트 | `BP_FpsHero_` (기존 유지) | `BP_FpsHero_Soldier` |
| 스켈레탈 메시 | `SKM_` | `SKM_Assault` |
| 스켈레톤 | `SK_` | `SK_Mannequin` (공용, 새로 만들지 않음) |
| 스태틱 메시 | `SM_` | `SM_Crate_A` |
| 피직스 에셋 | `PA_` | `PA_Assault` |
| 머티리얼 / 인스턴스 / 함수 | `M_` / `MI_` / `MF_` | `MI_Assault_Body` |
| 텍스처 | `T_` + 접미사 | `T_Assault_Body_D`, `_N`, `_ORM`, `_E`, `_M`(마스크) |
| 애니메이션 시퀀스 | `A_` 또는 Lyra의 `MM_` | `A_Assault_Reload` |
| 애니메이션 몽타주 | `AM_` | `AM_Tank_HammerSwing_L` |
| 블렌드 스페이스 / 에임 오프셋 | `BS_` / `AO_` | `BS_Tank_Walk` |
| 애님 블루프린트 / 레이어 | `ABP_` | `ABP_Tank_Layers` |
| 애님 노티파이 | `AN_` / `ANS_` | `AN_HammerHit` |
| 컨트롤 릭 | `CR_` | `CR_Mannequin_FirstPerson` |
| GameplayAbility / Effect / Cue | `GA_` / `GE_` / `GCN_` | `GA_Assault_Sprint`, `GE_Damage_Rifle`, `GCN_Assault_HealField` |
| 데이터 에셋 / 테이블 | `DA_` / `DT_` | `DA_Grip_Rifle`, `DT_HeroStats` |
| 히어로 데이터 | `HeroData_` (기존 유지) | `HeroData_Soldier` |
| 장비 정의 | `WID_` | `WID_Rifle` |
| 위젯 | `W_` | `W_HeroSelect` |
| Niagara 시스템 / 이미터 | `NS_` / `NE_` | `NS_Rocket_Explosion` |
| 사운드 웨이브 / 큐 / 메타사운드 | `SW_` / `SC_` / `MS_` | `SW_Rifle_Fire_1P_01` |
| 레벨 | `L_` | `L_Payload01` |
| 입력 액션 / 매핑 | `IA_` / `IMC_` | `IA_Skill1` |
| 카메라 모드 | `CM_` | `CM_FirstPerson` |

> 지금 저장소에는 `BP_`(히어로)와 `B_`(무기)가 섞여 있습니다. 새 블루프린트는 `B_`를 쓰고 기존 `BP_FpsHero*`는 그대로 둡니다. [검토 대기] → [[기획자가 정할 것|Planner-Decisions]] 25번

## 2. 접미사·변형

- 변형 번호: `_01`, `_02` (두 자리)
- 1인칭 / 3인칭 버전: `_1P`, `_3P`
- 좌우: `_L`, `_R`

## 3. 폴더

| 대상 | 위치 |
|---|---|
| 히어로 | `Plugins/GameFeatures/FpsCore/Content/Heroes/<히어로>/` 아래 `Meshes`, `Materials`, `Textures`, `Animations`, `Abilities`, `Cosmetics`, `FX`, `Audio` |
| 공용 히어로 에셋 | `.../Heroes/Shared/` |
| 무기 | `Content/FpsWeapons/<무기>/` [검토 대기] (지금은 소총 에셋이 `Content/FpsWeapons/` 바로 아래) |
| 맵 | `Plugins/GameFeatures/FpsMaps/Content/Maps/`, 맵 전용 에셋은 `.../Maps/<맵>/` |
| UI | `Plugins/GameFeatures/FpsCore/Content/UI/` [검토 대기] |
| 개인 실험 | `Content/Developers/<이름>/` (커밋하지 않거나, 커밋해도 다른 에셋이 참조하지 않게) |

## 4. 코드 (C++)

- 언리얼 코딩 표준. 클래스 접두사 `U`/`A`/`F`/`E`/`I`, 게임 클래스는 `Fps` 접두사(`UFpsWeaponGripProfile`).
- 설정은 `UDeveloperSettings` + `Config/DefaultGame.ini`.

## 5. Git

| 대상 | 규칙 |
|---|---|
| 브랜치 | `feature/<이름>`(기능), `docs/<이름>`(문서), `art/<이름>`(아트) [검토 대기], `level/<이름>`(레벨) [검토 대기], `fix/<이름>`(버그) |
| 커밋 메시지 | `<종류>: <요약>` 영어 명령형. 종류: `feat`, `fix`, `docs`, `art`, `level`, `chore`, `test` |
| 예 | `art: Add assault hero base mesh`, `level: Block out payload map section 1` |
