# [Bug] 힙 증가 후 MemoryGuard가 프로세스를 종료함

## 1. 현상

일반 계정으로 실행한 서비스가 준비 완료 후 메모리를 일정량씩 늘리다가 갑자기 종료됐다. CPU 상한 100%, 멀티스레드 해제를 고정하고 `MEMORY_LIMIT`만 50·100·200MB로 바꿨다.

## 2. 증거

![메모리 한도 세 조건의 워커별 RSS 증가와 종료 시각](../evidence/rss.png)

[CSV](../evidence/samples.csv)에서 실행명과 워커 PID가 모두 일치하는 8·16·33개 표본을 골랐다. 가로축은 `seconds`, 세로축은 `rss_KiB / 1024`다. 점선은 [수집기의 elapsed_s](../evidence/runs.txt)이며 마지막 RSS 표본과 종료 사이를 추정하지 않았다.

| MEMORY_LIMIT | 워커 PID | 한도 도달 UTC (2026-12-17) | 실행 시작 → 종료 | 앱의 비교 | 반환 코드 |
|---|---:|---|---:|---|---:|
| Before 50MB | 2560 | 12:50:24.066 | 6.42초 | `50MB >= 50MB` | −9 |
| After 100MB | 2613 | 12:50:38.295 | 13.42초 | `100MB >= 100MB` | −9 |
| After 200MB | 5908 | 12:58:53.447 | 26.30초 | `200MB >= 200MB` | −9 |

200MB 실행에서 **같은 워커 PID 5908**의 관제 RSS가 46,920 → 98,128 → 149,336 → 200,544 KiB로 증가했다. 아래 두 줄은 100MB 시험에서 종료 과정에서 앱이 남긴 것이다.

```text
2026-12-17 12:50:38,295 [CRITICAL] [MemoryGuard] Memory limit exceeded (100MB >= 100MB) / (Recommend Over 256MB)
>>> [SYSTEM] SELF-TERMINATED (Memory Limit Exceeded) <<<
```

[세 실행의 힙 로그와 monitor.sh 측정값](../evidence/memory.txt) · [RSS 전체 표본](../evidence/samples.csv)

## 3. 원인 분석

앱은 약 25MB씩 힙을 축적했다. 증가하는 RSS는 실제 상주 메모리도 증가했음을 보여 준다. 앱이 자기 한도 도달과 자체 종료를 기록했고 수집기가 SIGKILL에 해당하는 −9를 받았다. 이 사례의 종료 주체를 판단한 근거는 MemoryGuard 로그다. 소스 내부의 개별 참조 보유 위치는 이 관측만으로 특정할 수 없다.

### OOM 판정 · 누가 종료했나

[Linux OOM-killer](https://docs.kernel.org/admin-guide/mm/concepts.html#oom-killer)는 메모리를 회수해도 할당을 만족시키기 어려울 때 프로세스를 선택해 강제 종료하고 메모리를 확보한다. 시스템 전체 또는 메모리 한도를 둔 cgroup 안에서 발생할 수 있다. 커널이 선택한 대상은 누수의 원인과 다를 수도 있다.

여기서는 12:58:53.448 UTC에 `MemoryGuard`가 `Self-terminating process 5908`을 기록했다. **앱의 OOM 예방 정책에 따른 강제 종료를 관측했고, 커널 OOM 발생은 미확인이다.** −9는 신호를 보여 줄 뿐 발신자를 알려 주지 않는다. 다음에는 같은 시각의 커널 로그에서 `Out of memory`와 `Killed process`의 PID를 대조하고 cgroup v2라면 `memory.events`의 `oom_kill` 증가도 함께 보존한다.

## 4. 조치와 검증

상한을 50MB에서 200MB로 올리자 서비스가 약 20초 더 살았지만 같은 보호 종료가 반복됐다. 실제 서비스라면 보유 데이터의 수명과 캐시 해제 조건을 점검하고, 수정 후 같은 입력에서 RSS가 평탄해지는지 장시간 측정해야 한다.
