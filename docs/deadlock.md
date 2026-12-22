# [Bug] PID와 포트가 살아 있으나 두 워커가 서로의 락을 기다림

## 1. 현상

CPU 상한 100%로 시작한 멀티스레드 시험에서는 Watchdog가 먼저 발동했다. 원인을 분리하려고 메모리 상한 384MB와 CPU 상한 20%를 고정한 뒤 멀티스레드 설정 하나만 바꿔 비교했다.

## 2. 증거

2026-12-17 UTC · 원 실험 PID 4549 · `MULTI_THREAD_ENABLE=true`

```text
2026-12-17 12:55:42,262 [INFO] [AgentWorker][Worker-Thread-1] WAITING for [Socket_Pool_B]... (Status: BLOCKED)
2026-12-17 12:55:42,262 [INFO] [AgentWorker][Worker-Thread-2] WAITING for [Shared_Memory_A]... (Status: BLOCKED)
```

이 두 줄 뒤로 앱 로그가 추가되지 않았다. PID 4549와 두 워커 TID 4590·4591은 시작 후 13.7초, 96.3초, 174.3초 모두 `ps -L`에 남았다. 세 표본에서 RSS는 21,340 KiB, 두 워커의 CPU는 0.0%, 대기 채널은 `futex_wait_queue`였다. 171.3초 시점에도 관제는 PID와 15034 리슨을 확인했다. [락 획득·대기 로그와 스레드 표본](../evidence/deadlock.txt)

## 3. 원인 분석

첫 워커는 A를 쥔 채 B를 요청했고, 둘째는 B를 쥔 채 A를 요청했다. 각 자원은 한 번에 한 워커만 소유하고 보유자가 놓아야 다음 워커가 획득할 수 있다. 이 상태에서 양쪽이 기존 자원을 유지해 원형 대기가 만들어졌다. 대기 채널만으로 락의 이름을 알 수는 없으므로, 실제 보유 순서와 요청 대상을 앱 로그에서 대조했다.

### 추가 재현 · 보유 순서와 커널 스택

2026-12-22 UTC · PID 594 · 메모리 384MB, CPU 20%, 멀티스레드 활성. [앱 로그·ps -L·스택 2회 원문](../evidence/kernel-stacks.txt)

```text
19:39:24.481  Worker-1이 A(Shared_Memory_A) 획득
19:39:24.488  Worker-2가 B(Socket_Pool_B) 획득
19:39:26.495  Worker-2 → A 대기 → 보유자 Worker-1
19:39:26.496  Worker-1 → B 대기 → 보유자 Worker-2
                 Worker-1 → B → Worker-2 → A → Worker-1
```

19:39:27과 19:39:31에 `ps -L`과 `/proc/594/task/<TID>/stack`을 함께 읽었다. TID 672·673 모두 두 번씩 `do_futex → futex_wait → __futex_wait → futex_wait_queue`에 머물렀고 RSS는 21,784 KiB였다. 50.02초에 수집기가 관측을 끝냈다.

[커널 스택](https://man7.org/linux/man-pages/man5/proc_pid_stack.5.html)은 잠든 위치를 보여 준다. 메인 TID 594도 같은 대기 경로여서 이 정보만으로 교착을 단정하거나 각 TID와 Worker 번호를 연결할 수 없다. 두 락의 의존 관계는 앱의 획득·대기 로그로 확인했다.

## 4. 조치와 검증

| `MULTI_THREAD_ENABLE` | 관측 결과 |
|---|---|
| Before `true` | 양쪽 BLOCKED 이후 약 164초 동안 진행 로그 없음. 프로세스는 175.02초 관측 종료 시까지 생존. |
| After `false` | 동일한 메모리·CPU 설정에서 A·B·C 작업이 완료되고 이후에도 힙·부하·냉각 로그가 이어짐. 160.01초에 관측 종료. |

단일 모드가 이 실행의 순환 대기를 피했다. 동시 처리를 유지하려면 두 경로가 A와 B를 같은 순서로 획득하도록 바꾼 뒤 작업 완료 건수도 점검해야 한다.
