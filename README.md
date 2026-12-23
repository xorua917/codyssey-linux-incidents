![코디세이 Linux 실습 4-4 · 프로세스 장애 분석](docs/cover.svg)

# 4-4 · 장애 분석

> **최종 제출 링크** (공개 GitHub 저장소 · `main`) · <https://github.com/xorua917/codyssey-linux-incidents>

**포트는 열려 있었지만 작업은 약 164초 동안 멈췄다.** 메모리와 CPU 시험에서는 앱이 스스로 종료됐다. Debian 13에서 `agent-app-leak`을 8회 실행해 **프로세스 표본 632개**를 앱·관제 로그와 대조했다.

<!-- codyssey:toc:start -->
[장애별 비교](#장애별-비교) · [검증](#검증) · [실행 방법](#실행-방법) · [대응 순서](#대응-순서) · [보너스 실험](#보너스-실험)
<!-- codyssey:toc:end -->

## 장애별 비교

**제출물은 GitHub Issue 형식의 장애 분석 보고서 3건이다.** 첫 열에서 보고서를 열면 재현 조건, 원본 로그, 원인과 조치 결과를 확인할 수 있다.

| 보고서 | Before | After |
| --- | --- | --- |
| [메모리 누수](docs/oom.md) | 50 MB<br>6.42초 후 종료 | 100 MB → 13.42초<br>200 MB → 26.30초 |
| [CPU 피크](docs/cpu.md) | 상한 100%<br>32.50초 후 종료 | 상한 20%<br>160.01초간 동작 |
| [교착 상태](docs/deadlock.md) | 멀티스레드<br>두 워커 상호 대기 | 단일 모드<br>A·B·C 완료 |

Before와 After는 설정을 비교하는 순서다. 실제로는 CPU 상한 20%의 단일 모드를 먼저 실행했다. **160.01초는 수집기가 관측을 끝낸 시점**이며 앱은 그때까지 동작했다. 교착 시험에서는 메모리 384 MB와 CPU 상한 20%를 고정하고 `MULTI_THREAD_ENABLE`만 바꿨다.

[8회 실행별 조건과 종료 사유](evidence/runs.txt) · [전체 측정값 CSV](evidence/samples.csv) · [장애 진단과 복구 순서](docs/operations.md)

## 검증

### 메모리 누수는 한도를 올리면 해결될까

![세 워커의 실측 RSS와 보호 종료. 한도를 50, 100, 200 MB로 늘려도 매번 종료](evidence/rss.png)

[전체 CSV](evidence/samples.csv)에서 런처를 제외하고 워커 PID 2560·2613·5908의 표본 57개를 그렸다. 점은 RSS, 점선은 수집기가 기록한 종료 시점이다. 별도의 [관제 출력](evidence/memory.txt#L58-L113)에서도 PID 5908의 RSS가 46,920 → 98,128 → 149,336 → 200,544 KiB로 늘었다.

한도를 높여도 증가 추세가 이어졌다. `MemoryGuard`의 자체 종료 로그가 남았고 **커널 OOM-killer 개입은 확인되지 않았다.** 커널은 메모리 회수가 어려울 때 프로세스를 강제 종료해 공간을 확보할 수 있다. 반환값 −9만으로는 누가 신호를 보냈는지 알 수 없다. [판정 근거와 추가 확인 방법](docs/oom.md)

### CPU 피크는 누가 측정했나

| 측정 주체 | 12월 17일 UTC · 워커 PID | 확인한 값 |
| --- | --- | --- |
| [앱의 부하 지표](evidence/cpu.txt#L14-L16) | 12:53:51 · 3910 | 54.03%에서 Watchdog가 SIGTERM을 보냈다. |
| [Linux `top`](evidence/cpu.txt#L77-L94) | 12:59:28 → 12:59:40 · 6189 | 재시험에서 구간 CPU 사용률이 0.0% → 30.0%로 올랐다. |

두 값은 실행과 측정 방식이 다르다. 상한을 20%로 낮춘 조건에서는 앱이 부하를 줄였다가 작업을 재개했다. [상한별 결과와 사용자 영향](docs/cpu.md)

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

**관제와 추출** · `[HEALTH CHECK]`는 프로세스와 포트를, `[RESOURCE MONITORING]`은 게스트 전체 사용률을 보여 준다. `[PROCESS]` 행에서 워커 PID, RSS와 생애 평균 CPU를 읽는다.

```bash
# 실습 VM의 다른 세션에서 같은 계정으로 현재 상태 확인
"$AGENT_HOME/bin/monitor.sh" --process agent-app-leak

# 저장소 루트에서 기존 메모리 시험의 프로세스 표본만 추출
grep -F '[PROCESS]' evidence/memory.txt
```

**실행 중인 워커 점검** · 현재 관제 출력에서 확인한 PID를 입력한다.

```bash
read -rp "Worker PID > " PID
ps -L -p "$PID" -o pid,tid,stat,pcpu,rss,time,wchan:24,comm
top -b -d 0.10 -n 6 -p "$PID"
```

| 도구 | 옵션과 측정 범위 | 판단할 때 볼 값 |
| --- | --- | --- |
| `ps` | `-L`은 스레드별 표시, `-o`는 출력 열 선택 | `pcpu`는 생애 평균이다. TID별 대기 위치와 누적 CPU 시간을 함께 본다. |
| `top` | `-b`는 텍스트 출력, `-d 0.10`은 갱신 간격(초), `-n 6`은 6회 출력 | 두 번째 갱신부터 짧은 구간의 CPU 변화를 본다. [실제 재시험](evidence/cpu.txt#L77-L94)은 최대 700회로 설정했다. |

CSV는 약 0.7초 이상 간격으로 `/proc/PID/stat`에서 RSS(페이지 → KiB)와 구간 CPU(틱 차 ÷ 틱 주파수 ÷ 경과 시간)를 구했다. `ps -L`은 약 4초 이상 간격으로 기록했다. 종료 후 [일반 앱과 cron 복구](https://github.com/xorua917/codyssey-linux-monitor/blob/main/evidence/restored.txt)를 확인했다.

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
| `G-001` 스케줄링 추론 | 중단과 재개 시각 대조 · scheduler.txt의 A·B·C 순서 확인 · [scheduling.md](docs/scheduling.md) | VERIFIED · 제공 바이너리 8회 출력·632개 자원 표본·스레드 대기와 순환 스케줄 · R-009 VERIFIED · `E-e59d1e2e8f5c4489906de6589ced3cb2` |
<!-- codyssey:bonus:end -->

</details>

---

[4-1 권한](https://github.com/xorua917/codyssey-linux-permissions)　·　[4-2 접속](https://github.com/xorua917/codyssey-linux-server-access)　·　[4-3 관제](https://github.com/xorua917/codyssey-linux-monitor)　·　**4-4 장애**
