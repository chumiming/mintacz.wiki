# 주요 명령어

표의 `맵`, `플레이어`, `금액` 등은 실제 값으로 바꾸는 입력 자리입니다. `/raid admin` 하위 명령어와 맵 수정 명령어는 OP 권한이 필요합니다.

## 플레이어

| 명령어 | 기능 |
|---|---|
| `/raidmenu` | 로비 메뉴 |
| `/stash` | 개인 창고·장비 편집. 사격장에서는 사격장 메뉴 |
| `/shop` | 서버 상점 |
| `/market` | 플레이어 거래소 |
| `/raid ready` | 장비 편집 저장·종료 |
| `/raid join` | 출격할 맵 선택 |
| `/raid join 맵` | 지정한 맵의 출격 대기열 참가 |
| `/raid leave` | 출격 대기 취소 |
| `/raid status` | 레이드·대기열·잔액 상태 확인 |
| `/raid map` | 맵 선택 메뉴 |
| `/raid map list` | 등록 맵 목록 |
| `/raid map info 맵` | 맵 설정 확인 |
| `/raid range` | 사격장 입장 |
| `/raid lobby` | 사격장에서 로비 복귀. 그 외에는 로비 메뉴 |
| `/raid target edit` | 바라보는 표적의 설정 메뉴. 이용 상태에 따른 권한 확인 |

## OP: 맵과 출격

| 명령어 | 기능 |
|---|---|
| `/raid admin lobby` | 현재 위치를 로비로 설정 |
| `/raid map create 맵` | 새 맵 설정 생성 및 편집 대상으로 선택 |
| `/raid map select 맵` | 편집할 맵 선택 |
| `/raid map enable 맵` | 맵 활성화 |
| `/raid map disable 맵` | 맵 비활성화 |
| `/raid map delete 맵` | 맵 설정 삭제. 건축물은 유지 |
| `/raid admin spawn 맵` | 현재 위치를 해당 맵 스폰으로 등록 |
| `/raid admin extract 맵` | 현재 위치를 해당 맵 탈출구로 등록 |
| `/raid admin queue 최소 최대 대기초` | 모든 맵의 인원·대기 시간 공통 설정 |
| `/raid admin start 맵` | 대기 중인 참가자로 레이드 강제 시작 |
| `/raid admin stop` | 진행 레이드 종료 |
| `/raid admin range` | 현재 위치를 사격장 입장 위치로 설정 |
| `/raid target add` | 표적 생성 |
| `/raid target remove` | 바라보는 표적 삭제 |

## OP: 상점과 보급

| 명령어 | 기능 |
|---|---|
| `/setsupply 등급 맵` | 현재 빈 위치에 등급별 보급 상자 등록 |
| `/raid admin refill 맵` | 맵 보급 상자 리필 |
| `/raid admin supplies` | 보급 설정 메뉴 |
| `/raid admin loot 등급` | 등급별 보급 목록 편집 메뉴 |
| `/raid admin loot 등급 확률` | 주 손 아이템을 해당 등급에 확률 0~1로 등록 |
| `/raid admin price 구매가 판매가` | 주 손 아이템의 상점 가격 등록 |
| `/raid admin givecoins 플레이어 금액` | 대상에게 코인 추가 지급 |
| `/raid admin giveitem 플레이어` | 주 손 아이템을 대상 창고에 복사 지급 |

## OP: 반동 배수

| 명령어 | 기능 |
|---|---|
| `/taczrecoil` | 현재 배수 확인 |
| `/taczrecoil 2` | 반동 2배 |
| `/taczrecoil 0.5` | 반동 절반 |
| `/taczrecoil 0` | 조준 반동 제거 |
| `/taczrecoil reset` | 기본 1배 복구 |

반동 명령어는 TaCZ 방어구 모드의 기능이며 OP 권한 레벨 2 이상 또는 서버 콘솔에서 사용합니다.

이 페이지는 초기 운영과 플레이에 필요한 주요 명령어 모음입니다. 몹·보스·금고 등의 추가 설정은 해당 명령어를 입력한 뒤 Tab 자동 완성으로 현재 빌드의 하위 항목을 확인하세요.
