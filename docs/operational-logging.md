# kimd0 운영 로그

Java 로그 첫 줄은 UTC 시각, 레벨, `service`, `instance`, 로거, 스레드, 메시지 순서로 기록한다. 예외 스택은 다음 줄부터 이어진다. Gateway는 HTTP 메서드, 라우트 ID, 요청 ID, 응답 상태를 기록한다. 배치 요청은 작업 이름만 기록하고 실행 결과의 실행 ID와 상태는 별도로 기록한다.

## 출력과 보관

- `common-core`의 `second/logging`에 공통 Logback 설정을 둔다. 파일 로깅을 쓰는 서비스는 기존 프로필별 디렉터리에 `*_app_warn.log`와 `*_app_error.log`를 기록한다. `test`만 활성화하거나 파일 로깅에 해당하는 프로필이 없으면 콘솔에만 기록한다.
- 파일은 UTC 날짜 또는 25MB를 기준으로 회전한다. 보관 파일은 레벨별 최대 7일, 합계 100MB다. 현재 쓰는 파일과 이전 SQL 전용 로그는 이 보관 용량에 포함되지 않는다.
- 스케줄러와 워커는 운영에서 뉴스·해외 RSS 작업의 이벤트를 각각 `server-batch-events.log`, `service-batch-events.log`에 기록한다. 이벤트 파일은 UTC 날짜 또는 10MB에서 회전하고, 회전본은 7일·50MB를 기준으로 보관한다. 스케줄러 응답과 워커 완료 기록은 서로 다른 이벤트다.
- 컨테이너 콘솔은 Compose에서 `json-file`의 `max-size: "20m"`, `max-file: "5"`로 제한한다. 기존 컨테이너에는 해당 설정으로 재생성한 뒤 적용된다.
- 운영 Mattermost와 SBNG는 현재 사용 중인 Compose 파일 목록 뒤에 `docker-compose/server/kimd0-mattermost-logging.yml` 또는 `docker-compose/server/kimd0-sbng-logging.yml`을 마지막 `-f`로 추가한다. 기존 프로젝트 이름, 환경 파일, 볼륨을 사용한다. 이 오버레이는 콘솔 로그 회전만 설정한다.

## 배포 확인

1. 공통 Logback 설정이 들어간 `common-core` 리비전을 먼저 준비하고, 파일 로깅을 쓰는 서비스의 이미지를 같은 리비전으로 빌드한다.
2. 서비스별 기존 Compose 인자에 새 설정을 적용해 `docker compose config --quiet`를 통과시킨다.
3. `service-batch`는 한 워커씩 교체한다. Docker 헬스와 Eureka 등록을 확인하고, 실제 배치 실행이 정상 완료된 뒤 다음 워커를 교체한다.
4. `docker inspect --format '{{json .HostConfig.LogConfig}}' <container>`에서 로그 회전 설정을 확인한다. 각 워커에서 신규 WARN·ERROR 로그의 위치와 시간 형식을 확인하고, 운영 SQL 바인딩 로그에 새 기록이 생기지 않는지 확인한다.
