# 4-4 · 프로세스 장애 분석

제공된 x86-64 실행 파일 `agent-app-leak`을 같은 Debian VM에서 `agent-admin`으로 8회 실행했다. 관제 스크립트, 프로그램 표준 출력, Linux 프로세스·스레드 측정값을 UTC 시각으로 맞췄다.

## 검증

| 현상 | 판정 근거 | 설정 변경 결과 |
|---|---|---|
| [메모리 누수와 보호 종료](docs/oom.md) | 같은 PID의 RSS 증가, MemoryGuard 로그, SIGKILL | 50 → 100 → 200MB에서 6.42 → 13.42 → 26.30초 |
| [CPU 피크와 Watchdog](docs/cpu.md) | `top`에서 같은 PID의 0 → 30%, 앱의 위반·SIGTERM 로그 | CPU 상한 100 → 20%에서 32.50초 보호 종료 → 관측한 160.01초 동안 동작 |
| [교착 상태](docs/deadlock.md) | 서로 반대 자원을 기다리는 두 로그, 살아 있는 PID와 같은 대기 채널 | CPU 상한 20%에서 멀티스레드 해제 후 작업 진행 재개 |

**추가 확인** · [메모리 그래프](evidence/rss.png) · [교착 재현 스택](evidence/kernel-stacks.txt) · [멈춤 진단 순서, 복구 우선순위와 코드 개선안](docs/operations.md)

위 표의 세 보고서와 증빙을 이 저장소에 모았다. 12월 22일 교착 상태를 한 번 더 재현해 커널 스택을 남겼다. 이 추가 실행은 12월 17일의 8회·632개 표본 통계에서 제외했다.

## 실행 방법과 측정 기준

1. 4-2의 경로·권한을 갖춘 VM에서 일반 서비스와 장애 분석 프로그램이 같은 15034 포트를 쓰므로 한 번에 하나만 실행했다. `AGENT_LOG_DIR=/var/log/agent-app`을 사용했다.
2. 각 보고서의 설정으로 제공 실행 파일을 일반 계정에서 시작했다. `monitor.sh --process agent-app-leak`으로 서비스 상태·게스트 사용률·대상 RSS를 기록했다. 별도로 약 0.7초 이상 간격으로 같은 프로세스의 `/proc/PID/stat`에서 RSS(페이지 → KiB)와 구간 CPU(틱 차 / 틱 주파수 / 경과 시간)를 읽었다. 런처와 워커는 PID로 구분했다.
3. 약 4초 이상 간격으로 `ps -L`을 기록했다. CPU 재시험에서는 기동이 끝난 뒤 `top -b -d 0.10 -p PID`도 실행했다. `top`의 구간 CPU와 `ps`의 생애 평균 CPU는 집계 구간이 다르다.
4. 실행 창이 끝나도 살아 있던 경우는 `end_of_observation`으로 분류했다. 이때 수집기가 보낸 SIGTERM과 앱이 스스로 종료한 `program_exit`을 구분했다. 실험 후 일반 앱과 기존 cron을 복구했다.

[8회 실행 조건과 종료 구분](evidence/runs.txt) · [전체 632개 프로세스 표본 CSV](evidence/samples.csv) · [사용한 관제 코드](https://github.com/xorua917/codyssey-linux-monitor/blob/main/bin/monitor.sh)

### 관제 로그를 읽는 방법

`monitor.sh`의 `[HEALTH CHECK]`에서 프로세스 PID와 포트를 먼저 확인하고 `[RESOURCE MONITORING]`에서 게스트 전체의 CPU·메모리·디스크를 읽는다. `[PROCESS]` 행의 `PID`, `RSS_KiB`, `CPU_lifetime`, `STAT`은 해당 프로세스만의 값이다. 예를 들어 `grep -F '[PROCESS]' evidence/memory.txt`로 후보를 뽑고 같은 실행·PID끼리 비교한다. CSV는 별도의 `/proc` 수집 결과여서 관제 행과 시각이나 RSS가 조금씩 다를 수 있다.

## 보너스 · 스케줄링 추론

<!-- G-001 -->
A·B·C의 중단·재개·완료 시각을 비교하고, 앱의 순환 순서와 운영체제가 표시한 스레드 클래스를 대조했다. [라운드 로빈 추론과 원문](docs/scheduling.md)
