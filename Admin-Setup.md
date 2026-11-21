# 서버 초기 설정

좌표를 지정하는 명령어는 **OP 플레이어가 원하는 위치에 서서 인게임에서** 실행합니다. 아래 `tvs`는 예시 맵 이름입니다.

## 1. 로비 등록

로비 중심에 서서 실행합니다.

```mcfunction
/raid admin lobby
```

창고·상점은 이 위치의 반경 32블록 안에서 이용합니다. 메뉴를 사용할 공간과 장비를 편집할 공간이 이 범위 안에 들어오도록 배치하세요.

## 2. 맵 생성과 편집 대상 선택

```mcfunction
/raid map create tvs
/raid map select tvs
```

`create`는 맵 설정을 만들고 편집 대상으로 선택합니다. 월드나 건축물을 자동 생성하는 명령어는 아닙니다. 이미 만든 맵은 `select`로 선택합니다.

## 3. 스폰 등록

플레이어가 출격할 위치마다 이동해서 실행합니다.

```mcfunction
/raid admin spawn tvs
```

서로 다른 스폰을 필요한 수만큼 등록합니다. 같은 좌표를 반복 등록해 인원을 늘릴 수는 없습니다. 최대 인원을 모두 수용하려면 그 인원만큼의 서로 다른 스폰을 준비하세요.

## 4. 탈출구 등록

탈출구 중심에 서서 실행합니다.

```mcfunction
/raid admin extract tvs
```

탈출 조건은 반경 3블록 안에서 10초 대기입니다. 탈출구는 여러 곳 등록할 수 있습니다.

## 5. 보급 상자 등록

상자를 놓을 빈 위치에 서서 실행합니다.

```mcfunction
/setsupply common tvs
/setsupply uncommon tvs
/setsupply advanced tvs
/setsupply rare tvs
```

각 명령어는 **실행한 현재 위치에 한 개**를 등록합니다. 네 명령어를 같은 자리에 연달아 실행하라는 뜻은 아닙니다. 스폰·탈출구·보급은 같은 맵 안에서 같은 차원을 사용합니다.

상자 위치를 등록하는 것과 상자 안의 아이템 목록을 등록하는 것은 별도입니다. [상점과 보급품](Economy-and-Supplies)에서 등급별 목록도 설정하세요.

## 6. 인원과 대기 시간

```mcfunction
/raid admin queue 2 16 30
```

최소 2명, 최대 16명, 대기 30초를 설정하는 예시입니다. 이 값은 **모든 맵에 공통 적용**됩니다. 인원은 1~64명 범위에서 최소≤최대, 대기 시간은 5~300초입니다.

## 7. 설정 확인과 시험

```mcfunction
/raid map info tvs
/raid map enable tvs
/raid admin refill tvs
```

스폰 수, 탈출구 수, 보급 수와 인원 설정을 확인합니다. 시험 출격은 로비에서 해당 맵 대기열에 들어간 뒤 진행하세요. 강제 시작·중지는 다음 명령어로 실행합니다.

```mcfunction
/raid admin start tvs
/raid admin stop
```

`stop`은 진행 중 레이드를 종료하는 명령어입니다. 남은 플레이어의 장비 손실 등 종료 처리가 발생할 수 있으므로, 운영 중에는 테스트와 구분해 사용하세요.

## 사격장과 표적

사격장 입장 위치에서 다음을 실행합니다.

```mcfunction
/raid admin range
```

표적을 배치할 위치에서 다음을 실행합니다.

```mcfunction
/raid target add
```

표적을 바라보면서 `/raid target edit`로 설정 메뉴를 엽니다. `/raid target remove`는 바라보는 표적을 삭제합니다.

## 맵 비활성화·삭제

```mcfunction
/raid map disable tvs
/raid map delete tvs
```

삭제는 저장된 맵 설정을 지우는 작업입니다. 실제 건축물을 지우지는 않습니다. 진행 중이거나 대기 인원이 있는 맵은 상태를 먼저 정리해야 합니다.
