# UE5 Hack and Slash Survivors
 
몰려오는 몬스터 사이에서 버티는 뱀파이어 서바이버류 핵앤슬래시 게임입니다.
언리얼 엔진 5.6 블루프린트로 만들었고, 스킬·몬스터·아이템을 전부 데이터 테이블로 관리하도록 구성했습니다.
 
<!-- 플레이 영상이나 GIF를 여기에 넣기 -->
 
## 개요
 
| 항목 | 내용 |
| --- | --- |
| 엔진 | Unreal Engine 5.6 |
| 구현 방식 | Blueprint |
| 장르 | 3인칭 서바이벌 핵앤슬래시 |
| 제작 기간 | 2025.10.29 ~ 2025.10.31 |
| 인원 | 1인 |
 
## 게임 흐름
 
1. 시작하면 플레이어 주변에 몬스터가 계속 생성되고 플레이어를 쫓아옴
2. 스킬은 쿨타임마다 자동으로 발동
3. 맵에 생기는 코인과 회복 아이템을 주우면서 최대한 오래 버티기
4. 체력이 0이 되면 게임 오버. 버틴 시간과 모은 코인 표시
 
## 구현 내용
 
### 스킬 시스템
- `SkillComponent`가 스킬 슬롯 배열을 가지고, 슬롯마다 남은 쿨타임을 관리하다가 0이 되면 스킬 액터를 생성
- 스킬 정보(클래스, 데미지, 쿨타임, 지속 시간)는 구조체 `ST_Skill`과 데이터 테이블 `DT_Skill`로 관리
- 새 스킬은 `BP_SkillBase`를 상속하고 데이터 테이블에 한 줄 추가하면 바로 사용 가능
 
| 스킬 | 동작 |
| --- | --- |
| Slash | 플레이어에게 붙어서 주변을 베는 범위 공격 (Niagara 이펙트) |
| Projectile | 앞으로 날아가며 범위 데미지를 주는 투사체 |
| Homing | 적을 따라가는 유도탄, 맞으면 범위 데미지 |
| AroundActor | 플레이어 주위를 도는 회전 공격 |
 
### 몬스터
- 몬스터 8종(슬라임, 버섯, 선인장, 상자 몬스터, 비홀더, 거북이, 벌레 떼 2종)
- 공통 로직은 `BP_MonsterBase`에 두고 종류별 데이터(클래스, 데미지)는 `DT_Monster`로 관리
- **AI**: Behavior Tree와 Blackboard로 플레이어를 찾아 추적 (`BT_Monster`, 커스텀 태스크 `BTTask_FindPlayer`)
- **생성**: `MonsterSpawnComponent`가 타이머마다 플레이어 주변 원 위의 랜덤 위치를 고르고, 바닥이 있고 비어 있는 자리인지 확인한 뒤 생성
- **접촉 데미지**: `OverlapDamageComponent`로 몬스터와 닿아 있는 동안 일정 간격으로 데미지
 
### 아이템
- 코인과 회복 아이템을 `BP_ItemBase` 하나로 묶고 `DT_Item`으로 관리
- `ItemComponent`가 타이머마다 내비게이션 메시 위 랜덤 위치에 아이템 생성
 
### 게임 진행과 UI
- 게임 상태를 `Ready → Play → End`로 나누고, 상태가 바뀌면 GameState의 이벤트 디스패처로 알림
- 코인은 PlayerState에 저장하고 디스패처로 HUD 갱신
- HUD에 경과 시간과 코인 표시, 사망 시 게임 오버 화면
 
### 컴포넌트 구조
스킬, 몬스터 생성, 아이템 생성, 접촉 데미지를 각각 액터 컴포넌트로 분리했습니다.
캐릭터 블루프린트에는 컴포넌트를 붙이기만 하면 돼서 기능별로 따로 고치고 테스트하기 쉬웠습니다.
 
## 폴더 구조
 
```
Content/HackAndSlash
├── AI          # Behavior Tree, Blackboard, AI Controller
├── GameModes   # GameMode, GameState, PlayerState, HUD, 플레이어 캐릭터
├── Skills      # 스킬 BP, SkillComponent, 스킬 데이터
├── Monsters    # 몬스터 BP, 스폰 컴포넌트, 몬스터 데이터
├── Items       # 아이템 BP, 아이템 컴포넌트, 아이템 데이터
├── Widget      # HUD, 게임 오버 화면
└── Level       # Lvl_HackAndSlash (메인 맵)
```
 
## 실행 방법
 
1. 언리얼 엔진 5.6 설치
2. `HackAndSlash_Boot2.uproject` 실행
3. 기본 맵 `Content/HackAndSlash/Level/Lvl_HackAndSlash`에서 플레이
 
## 사용한 에셋
 
- 몬스터: Monster For Survival Game (Fab)
- 플레이어 캐릭터: RPG Hero Squad (Fab)
- 무기 이펙트: Knife Light (출처 기입)
 
