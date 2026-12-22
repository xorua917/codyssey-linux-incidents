![코디세이 Linux 실습 4-4 · 프로세스 장애 분석](docs/cover.svg)

# 4-4 · 장애 분석

**포트는 열려 있었지만 작업은 164초 동안 멈췄다.** 한편 메모리와 CPU 시험에서는 앱이 스스로 종료됐다. 세 장애를 구분하기 위해 Debian 13에서 `agent-app-leak`을 8회 실행하고 **632개 프로세스 표본**을 앱·관제 로그와 대조했다.

<!-- codyssey:toc:start -->
[장애별 비교](#장애별-비교) · [검증](#검증) · [실행 방법](#실행-방법) · [대응 순서](#대응-순서) · [보너스 실험](#보너스-실험)
<!-- codyssey:toc:end -->

## 장애별 비교

| 보고서 | Before | After |
| --- | --- | --- |
| [메모리](docs/oom.md) | 한도 50 MB에서 6.42초 후 종료 | 100 MB → 13.42초, 200 MB → 26.30초 후 종료 |
| [CPU](docs/cpu.md) | 상한 100%에서 32.50초 후 종료 | 20%에서 160.01초 동안 냉각과 작업 반복 |
| [교착](docs/deadlock.md) | 멀티스레드에서 두 워커가 서로 대기 | 같은 CPU·메모리 조건의 단일 모드에서 A·B·C 완료 |

관측을 마칠 때 수집기가 보낸 SIGTERM은 앱의 보호 종료와 구분했다. **160.01초는 관측한 시간**이며 실제 최대 생존 시간은 알 수 없다. [8회 실행별 조건과 종료 사유](evidence/runs.txt)

## 검증

### 메모리 누수는 한도를 올리면 해결될까

![세 워커의 실측 RSS와 보호 종료. 한도를 50, 100, 200 MB로 늘려도 매번 종료](evidence/rss.png)

[전체 CSV](evidence/samples.csv)에서 런처를 제외하고 워커 PID 2560·2613·5908의 표본 57개를 그렸다. 점은 RSS, 점선은 수집기가 기록한 종료 시점이다. 별도의 [관제 출력](evidence/memory.txt#L58-L113)에서도 PID 5908의 RSS가 46,920 → 98,128 → 149,336 → 200,544 KiB로 늘었다.

한도를 높여도 증가 추세가 이어졌다. `MemoryGuard`의 자체 종료 로그가 남았고 **커널 OOM-killer 개입은 확인되지 않았다.** 커널은 메모리 회수가 어려울 때 프로세스를 강제 종료해 공간을 확보할 수 있다. 반환값 −9만으로는 누가 신호를 보냈는지 알 수 없다. [판정 근거와 추가 확인 방법](docs/oom.md)

### CPU 피크는 누가 측정했나

- **앱** · 12:53:51 UTC에 PID 3910의 부하 지표가 54.03%에 도달했다. Watchdog가 SIGTERM을 보냈다.
- **운영체제** · 별도 재시험의 PID 6189는 `top`에서 0.0% → 30.0%였다. 앱의 자체 지표와 측정 구간이 다르다.
- **조치** · 1 vCPU에서 과점유한 프로세스를 중단하면 다른 서비스가 실행될 시간을 확보할 수 있지만 해당 요청은 끊길 수 있다. 이 실험에서는 상한을 낮춰 냉각을 유도했다. [CPU 로그와 top 표본](evidence/cpu.txt)

### 교착 상태에서 프로세스는 왜 살아 있을까

```text
Worker-1   A 보유 ──► B 요청 ──► Worker-2가 보유
Worker-2   B 보유 ──► A 요청 ──► Worker-1이 보유
```

12월 17일 PID 4549의 두 워커는 13.7초, 96.3초, 174.3초 모두 `futex_wait_queue`에 있었다. 세 시점의 RSS는 21,340 KiB, 워커 CPU 표시는 각각 0.0%였다. [락 획득과 대기 로그](evidence/deadlock.txt)

12월 22일에는 같은 설정으로 한 번 더 재현했다. PID 594에서 4초 간격으로 두 번 수집한 [커널 스택](evidence/kernel-stacks.txt)으로 대기 위치를 확인하고 앱 로그로 락 소유 관계를 확인했다. 추가 실험은 위 8회 통계에서 제외했다.

## 실행 방법

4-2의 경로와 권한, 4-3의 [관제 스크립트](https://github.com/xorua917/codyssey-linux-monitor/blob/main/bin/monitor.sh)가 설치된 격리 VM을 사용했다. 일반 앱과 장애 시험 앱은 TCP 15034를 공유하므로 동시에 실행하지 않는다. 제공 실행 파일과 키는 배포하지 않는다.

**교착 재현 조건** · `agent-admin`의 로그인 셸에서 실행한다. 실습에서는 별도 수집기가 관측 시간을 제한하고 종료 시 프로세스를 정리했다.

```bash
cd "$AGENT_HOME"
export AGENT_LOG_DIR=/var/log/agent-app
export MEMORY_LIMIT=384 CPU_MAX_OCCUPY=20 MULTI_THREAD_ENABLE=true
"$AGENT_HOME/agent-app-leak"
```

**다른 세션에서 수집** · 같은 실행 계정으로 다음 명령을 사용한다. 첫 줄의 `[PROCESS]`에 나온 워커 번호를 입력한다.

```bash
"$AGENT_HOME/bin/monitor.sh" --process agent-app-leak
read -rp "Worker PID > " PID
ps -L -p "$PID" -o pid,tid,stat,pcpu,rss,time,wchan:24,comm
top -b -d 0.10 -n 6 -p "$PID"
```

1. `[HEALTH CHECK]`에서 프로세스와 포트를 본다. `[RESOURCE MONITORING]`은 게스트 전체, `[PROCESS]`는 대상 PID의 RSS·생애 평균 CPU·상태다. `grep -F '[PROCESS]' evidence/memory.txt`로 추출해 실행별로 비교한다.
2. CSV는 별도로 약 0.7초 이상 간격으로 `/proc/PID/stat`에서 RSS(페이지 → KiB)와 구간 CPU(틱 차 ÷ 틱 주파수 ÷ 경과 시간)를 구했다. `top`은 짧은 구간, `ps`는 생애 평균으로 해석했다.
3. 약 4초 이상 간격으로 `ps -L`을 기록했다. 종료 후에는 [일반 앱과 cron 복구](https://github.com/xorua917/codyssey-linux-monitor/blob/main/evidence/restored.txt)를 확인했다.

## 대응 순서

**먼저 PID·포트와 마지막 완료 시각을 확인한다.** PID가 사라졌다면 종료 로그를 보존한다. 살아 있으면 RSS와 구간 CPU를 보고, 진행이 없는데 CPU도 낮다면 스레드 스택과 락 보유 순서를 대조한다.

| 우선순위와 조건 | 대응과 코드 개선안 |
| --- | --- |
| 1 · 호스트 메모리 고갈 임박 | 다른 서비스로 번지기 전에 누수 인스턴스를 격리한다. 작업 후 참조를 해제하고 캐시 크기를 제한한다. |
| 2 · 교착으로 작업 정지 | 스택 보존 후 단일 모드로 복구한다. 두 경로 모두 A → B 순서로 락을 얻고 시간 초과 시 보유 락을 푼다. |
| 3 · 제어 가능한 CPU 피크 | 동시 작업 수와 재시도 횟수를 제한한다. 냉각 후 지연과 처리량을 비교한다. |

위 순서는 호스트 전체가 위험할 때의 제안이다. 메모리 문제가 이미 격리됐고 모든 요청이 멈췄다면 교착을 먼저 푼다. 다음 시험은 1초 간격 자원 측정과 5초 간격 완료 수 점검을 병행하고 조건별 3회 이상 반복한다. [조기 경보 조건과 다음 실험 설계](docs/operations.md)

## 보너스 실험

**앱 작업 스케줄러는 라운드 로빈 패턴을 보였다.** A → B → C가 각각 40%에서 멈추고 같은 순서로 다시 80%까지 진행한 뒤 모두 완료됐다. 첫 순회의 작업 구간은 각각 약 104ms였다. 이 결과는 앱의 작업 분배에 대한 추론이며 커널의 스케줄링 정책은 별도로 봐야 한다.

[시각·실행 순서와 다른 알고리즘 비교](docs/scheduling.md) · [스케줄러 로그 원문](evidence/scheduler.txt)

<details>
<summary>보너스 검증 기록 펼치기</summary>

<!-- codyssey:bonus:start -->
| 보너스 과제 | 구현과 실행 | 검증과 상태 |
| --- | --- | --- |
| `G-001` 스케줄링 추론 | 중단과 재개 시각 대조 · scheduler.txt의 A·B·C 순서 확인 · [scheduling.md](docs/scheduling.md) | VERIFIED · 제공 바이너리 8회 출력·632개 자원 표본·스레드 대기와 순환 스케줄 · R-009 VERIFIED · `E-f3a4a67404064c949a27787b5e1a1b95` |
<!-- codyssey:bonus:end -->

</details>

---

[4-1 권한](https://github.com/xorua917/codyssey-linux-permissions)　·　[4-2 접속](https://github.com/xorua917/codyssey-linux-server-access)　·　[4-3 관제](https://github.com/xorua917/codyssey-linux-monitor)　·　**4-4 장애**
