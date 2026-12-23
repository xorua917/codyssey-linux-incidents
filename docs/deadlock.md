# [Bug] 교착 상태 · PID와 포트가 살아 있으나 두 워커가 서로의 락을 기다림

## 1. Description (현상 설명)

CPU 상한 100%로 시작한 멀티스레드 시험에서는 Watchdog가 먼저 발동했다. 교착을 분리해 관찰하려고 [두 실행](../evidence/runs.txt#L21-L31)에서 `MEMORY_LIMIT=384`, `CPU_MAX_OCCUPY=20`을 고정하고 **`MULTI_THREAD_ENABLE`만 true와 false로 비교했다.**

## 2. Evidence & Logs (증거 자료)

**2026-12-17 12:55:42.262 UTC · PID 4549** · 멀티스레드 실행에서 두 워커 모두 BLOCKED 상태로 들어갔다.

```text
2026-12-17 12:55:42,262 [INFO] [AgentWorker][Worker-Thread-1] WAITING for [Socket_Pool_B]... (Status: BLOCKED)
2026-12-17 12:55:42,262 [INFO] [AgentWorker][Worker-Thread-2] WAITING for [Shared_Memory_A]... (Status: BLOCKED)
```

이 두 줄 뒤로 앱 로그가 추가되지 않았다. [171.3초의 관제 결과](../evidence/deadlock.txt#L29-L35)에서는 PID와 TCP 15034 리슨이 모두 정상이었다.

| 경과 시간 · `ps -L` 원문 | PID 4549 RSS | TID 4590 CPU | TID 4591 CPU |
|---|---:|---:|---:|
| [13.7초](../evidence/deadlock.txt#L12-L16) | 21,340 KiB | 0.0% | 0.0% |
| [96.3초](../evidence/deadlock.txt#L17-L21) | 21,340 KiB | 0.0% | 0.0% |
| [174.3초](../evidence/deadlock.txt#L22-L26) | 21,340 KiB | 0.0% | 0.0% |

세 시점 모두 두 워커의 대기 채널이 `futex_wait_queue`였다. 표의 CPU는 워커별 생애 평균이다. RSS는 같은 프로세스의 값이므로 한 번만 적었다.

## 3. Root Cause Analysis (원인 분석)

**순환 대기** · `Worker-1 → B → Worker-2 → A → Worker-1`

[앱 로그](../evidence/deadlock.txt#L5-L10)에서 첫 워커는 A를 쥔 채 B를 요청했고, 둘째는 B를 쥔 채 A를 요청했다. 각 자원은 한 번에 한 워커만 소유할 수 있다. 두 워커 모두 다음 락을 얻기 전까지 기존 락을 놓지 않아 어느 쪽도 진행하지 못했다.

### 추가 재현 · 보유 순서와 커널 스택

2026-12-22 UTC · PID 594 · 메모리 384MB, CPU 20%, 멀티스레드 활성. [앱 로그·ps -L·스택 2회 원문](../evidence/kernel-stacks.txt)

| 관측 대상 | 획득·첫 관측 | 대기·두 번째 관측 |
|---|---|---|
| [앱 Worker-1](../evidence/kernel-stacks.txt#L3-L6) | 19:39:24.481 · A 획득 | 19:39:26.496 · B 요청 → Worker-2 보유 |
| [앱 Worker-2](../evidence/kernel-stacks.txt#L3-L6) | 19:39:24.488 · B 획득 | 19:39:26.495 · A 요청 → Worker-1 보유 |
| 커널 TID 672 | [19:39:27 · futex 대기](../evidence/kernel-stacks.txt#L21-L28) | [19:39:31 · 같은 위치](../evidence/kernel-stacks.txt#L51-L58) |
| 커널 TID 673 | [19:39:27 · futex 대기](../evidence/kernel-stacks.txt#L29-L36) | [19:39:31 · 같은 위치](../evidence/kernel-stacks.txt#L59-L66) |

두 번 읽은 `/proc/594/task/<TID>/stack`에서 TID 672·673 모두 `do_futex → futex_wait → __futex_wait → futex_wait_queue`에 머물렀고 RSS는 21,784 KiB였다. 50.02초에 수집기가 관측을 끝냈다.

[커널 스택](https://man7.org/linux/man-pages/man5/proc_pid_stack.5.html)은 잠든 위치를 보여 준다. 메인 TID 594도 같은 대기 경로여서 이 정보만으로 교착을 단정하거나 각 TID와 Worker 번호를 연결할 수 없다. 두 락의 의존 관계는 앱의 획득·대기 로그로 확인했다.

## 4. Workaround & Verification (조치 및 검증)

| `MULTI_THREAD_ENABLE` | 관측 결과 |
|---|---|
| Before `true` | 양쪽 BLOCKED 이후 약 164초 동안 진행 로그 없음. 프로세스는 175.02초 관측 종료 시까지 생존. |
| After `false` | 동일한 메모리·CPU 설정에서 [A·B·C 작업 완료](../evidence/scheduler.txt#L22-L25) 후에도 힙·부하·냉각 로그가 이어짐. 160.01초에 관측 종료. |

단일 모드가 이 실행의 순환 대기를 피했다. 동시 처리를 유지하려면 두 경로가 A와 B를 같은 순서로 획득하도록 바꾼 뒤 작업 완료 건수도 점검해야 한다.
