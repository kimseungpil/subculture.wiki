# 리눅스 실무 커맨드 및 서버·JVM 트러블슈팅 가이드

## 1. 리눅스 실무 필수 커맨드

리눅스 실무에서 가장 자주 쓰는 커맨드는 **접속·탐색, 파일·로그 처리, 프로세스·서비스 관리, 디스크·네트워크 점검**으로 묶어서 익히는 편이 빠릅니다.

### 1.1 접속 및 위치 확인
* `ssh 사용자@호스트` : 원격 서버 접속
* `hostname` / `whoami` : 현재 서버 이름과 로그인 계정 확인(운영/검증 서버 혼동 방지)
* `pwd` : 현재 작업 디렉터리 경로 출력
* `cd 경로` : 디렉터리 이동(`cd /var/log`, `cd -`로 직전 경로 복귀)
* `ls -la` : 숨김 파일·권한·소유자·수정 시각 포함 목록 출력
* `exit` : 세션 종료

### 1.2 파일·텍스트·로그 다루기
* `less 파일명` : 긴 파일을 스크롤하며 읽기(`/ERROR`로 검색, `q`로 종료)
* `tail -n 100 -f 앱.log` : 로그 끝부분 확인 및 실시간 추적(로테이션 대응은 `-F`)
* `grep -rn "ERROR" ./` : 하위 디렉터리까지 패턴 검색(`-i` 대소문자 무시, `-v` 제외 활용)
* `find /var/log -name "*.log" -mtime -1` : 조건별 파일 검색(크기 `+100M`, 수정일 등)
* `cp -r` / `mv` / `rm -rf` : 복사, 이동·이름 변경, 재귀 삭제(`rm -rf`는 경로 확인 필수)

### 1.3 권한 및 소유자
* `chmod 644 파일` / `chmod 755 스크립트.sh` : 권한 변경(`chmod -R 777` 남용 주의)
* `chown 사용자:그룹 파일` : 소유자·그룹 변경

### 1.4 프로세스·서비스·리소스 모니터링
* `ps -ef` / `ps aux` : 실행 중 프로세스 목록 확인(`| grep` 조합)
* `top` / `htop` : CPU·메모리 점유율 실시간 확인
* `free -h` / `uptime` : 메모리 사용량과 부하 평균(Load Average) 확인
* `kill PID` / `pkill -f 패턴` : 시그널 전송(`kill -9`는 최후 수단으로 검토)
* `systemctl status 서비스명` : `systemd` 서비스 상태 확인 및 제어
* `nohup 명령 > app.log 2>&1 &` : 터미널 종료 후에도 백그라운드 실행 유지

### 1.5 디스크 및 네트워크
* `df -h` : 파일시스템 전체·사용·여유 용량 확인
* `du -sh *` : 현재 경로 하위 디렉터리별 용량 집계
* `ss -tulnp` : 리스닝 포트 및 점유 프로세스 확인(`netstat` 대체)
* `ping` / `curl -I` / `nslookup` : 도달성, HTTP 헤더, DNS 조회 확인

---

## 2. 서버 트러블슈팅 기본 흐름

서버 트러블슈팅은 **증상 파악(부하·리소스) → 원인 좁히기(프로세스·디스크·네트워크) → 로그·커널 이벤트 대조** 순서로 명령어를 밟아가면 불필요한 추측을 줄일 수 있습니다.

### 2.1 첫 1분: 전체 부하와 병목 위치 확인
* `uptime` : 1분·5분·15분 부하 평균(Load Average)을 CPU 코어 수(`nproc`)와 비교해 과부하 추세 파악
* `vmstat 1 5` : 1초 간격 5회 출력으로 실행 대기 큐(`r`), 디스크 I/O 대기(`b`, `wa`), 스왑 입출력(`si`, `so`) 확인
* `free -h` : 실제 여유 메모리(`available`)와 스왑 사용량 확인(`free` 수치만 보고 부족으로 오판하지 않도록 주의)
* `top -H -p PID` : 특정 프로세스 안에서 CPU를 과도하게 쓰는 개별 스레드 ID(TID) 식별

### 2.2 디스크 용량·아이노드·I/O 지연
* `df -h` / `df -i` : 블록 용량 부족뿐 아니라 작은 파일 과다로 인한 아이노드(inode) 고갈 여부까지 함께 점검
* `du -xhd 1 /` : 다른 마운트 지점을 제외(`-x`)하고 루트 하위 1단계 디렉터리별 용량 집계
* `lsof +L1` : 파일은 삭제됐지만 프로세스가 여전히 열고 있어 디스크 용량이 반환되지 않는 파일 찾기
* `iostat -xz 1 3` : 디스크별 응답 지연(`await`), 대기 큐(`aqu-sz`), 사용률(`%util`) 확인(`sysstat` 패키지 필요)

### 2.3 네트워크·포트·연결 상태
* `ss -tulnp` : 리스닝 포트와 실제 바인딩된 프로세스·PID 확인
* `ss -s` : TCP 소켓 상태 요약(`TIME-WAIT`, `CLOSE-WAIT` 급증 여부로 커넥션 누수·종료 지연 파악)
* `ss -tanp state close-wait` : 앱이 소켓을 닫지 못해 쌓인 `CLOSE-WAIT` 연결과 담당 프로세스 추적
* `curl -sv --connect-timeout 3 http://대상:포트/헬스체크` : DNS 해석, TCP 연결, TLS 핸드셰이크, HTTP 응답까지 단계별 지연 확인
* `tcpdump -ni any port 8080 -c 50` : 방화벽이나 앱 앞단에서 패킷이 실제로 오가는지 50개만 캡처해 검증

### 2.4 서비스·로그·커널(OOM 등) 단서 확인
* `systemctl --failed` : 현재 실패 상태로 멈춘 `systemd` 유닛 목록 즉시 확인
* `journalctl -u 서비스명 --since "30 min ago" -p err..emerg` : 최근 30분 내 해당 서비스의 에러 이상 로그만 필터링
* `dmesg -T | grep -iE "oom|killed process|i/o error|reset"` : 커널 타임스탬프 기준으로 OOM Killer 강제 종료나 디스크·NIC 오류 흔적 확인
* `strace -ff -T -p PID -e trace=network,file` : 프로세스가 멈춘 듯 보일 때 어떤 시스템 콜에서 시간을 쓰는지 추적(운영 환경에서는 오버헤드가 커서 짧게만 사용)

### 2.5 증상별 바로 대입할 조합

| 증상 | 먼저 볼 명령어 | 핵심 체크 포인트 |
| --- | --- | --- |
| CPU 100% 급등 | `top -H -p PID` → `vmstat 1` | 사용자 영역(`us`)인지 커널(`sy`)인지 구분 |
| 응답이 느린데 CPU 여유 | `vmstat 1` → `iostat -xz 1` | `wa`·`b` 증가나 외부 호출 타임아웃 여부 |
| 용량 100%인데 큰 파일 안 보임 | `du -xhd 1` → `lsof +L1` | 삭제된 로그를 붙잡고 있는 프로세스 재기동 검토 |
| 간헐적 연결 실패·타임아웃 | `ss -s` → `curl -sv` | `CLOSE-WAIT` 누적, 포트 고갈, DNS 지연 |

---

## 3. 장애 시나리오별 점검 순서

세 가지 장애는 모두 **증상 확정 → 원인 프로세스·자원 특정 → 안전한 복구 및 재발 방지 확인** 순서로 밟으면 운영 환경에서 2차 장애 없이 정리할 수 있습니다.

### 3.1 OOM(Out Of Memory) 강제 종료
프로세스가 갑자기 사라지거나 `systemctl status`에 `killed` / `status=9/KILL` 흔적이 남을 때 진행합니다.

1. **커널·cgroup 종료 기록 확인**
   * `dmesg -T | grep -iE "oom|killed process|out of memory"` : 종료 시각, `oom_score`, `anon-rss`(실제 물리 메모리 점유량), 종료된 PID·프로세스명 확인
   * `journalctl -k --since "1 hour ago" | grep -iE "oom|killed"` : `dmesg` 링 버퍼가 덮어쓰였을 때 저널 로그에서 조회
   * 컨테이너나 `systemd` 메모리 상한(`MemoryMax`)에 걸린 경우 호스트 전체 메모리가 남아도 개별 cgroup OOM이 발생하므로 `systemctl status 서비스명`의 `Memory:` 항목과 `journalctl -u 서비스명`을 함께 확인
2. **현재 메모리 압박과 점유 상위 파악**
   * `free -h` : `available` 여유분과 `Swap` 사용량 확인
   * `ps -eo pid,ppid,comm,%mem,rss --sort=-rss | head -n 15` : 실제 물리 메모리(`RSS`, KB 단위)를 많이 쓰는 상위 프로세스 확인
   * `cat /proc/pressure/memory` : 커널 PSI(Pressure Stall Information)가 켜진 환경에서 최근 10초·60초·300초 메모리 대기 비율(`some`/`full`) 점검
3. **복구 및 재발 방지 체크**
   * 재기동 전 힙 상한(예: JVM `-Xmx`)과 컨테이너/`systemd` `MemoryMax` 사이에 네이티브 메모리·스레드 스택·페이지 캐시 여유가 있는지 확인
   * 급한 복구 후에는 종료 직전 애플리케이션 로그의 요청 폭주·대용량 조회·배치 동시 실행 여부를 대조

### 3.2 디스크 풀(용량 또는 아이노드 고갈)
로그 기록 실패, DB 쓰기 중단, 임시 파일 생성 오류가 날 때 진행합니다.

1. **블록 용량 고갈인지 아이노드 고갈인지 분리**
   * `df -hT` : `Use%`가 100%인 마운트 지점과 파일시스템 종류 확인
   * `df -i` : `Use%`가 정상인데 쓰기가 실패한다면 `IUse%`가 100%인지 확인(세션·캐시·메일 큐 등 작은 파일 폭증 신호)
2. **점유 위치 좁히기**
   * 블록 고갈 시: `du -xhd 1 /대상경로 | sort -hr | head -n 15`로 다른 마운트를 제외(`-x`)하고 가장 큰 디렉터리부터 단계적으로 내려감
   * `du` 합계가 `df` 사용량보다 훨씬 작을 때: `lsof +L1`로 삭제됐지만 프로세스가 파일 디스크립터를 붙잡고 있는 파일(`(deleted)`)과 해당 PID 확인
   * 아이노드 고갈 시: `find /대상경로 -xdev -maxdepth 2 -type d -exec sh -c 'printf "%s " "$1"; ls -f "$1" | wc -l' _ {} \; | sort -k2 -nr | head -n 10`으로 파일 개수가 비정상적으로 많은 디렉터리 식별
3. **안전한 공간 확보**
   * 열려 있는 로그 파일은 `rm` 대신 `truncate -s 0 /경로/앱.log`로 크기를 비워 프로세스 재기동 없이 즉시 블록을 회수
   * `lsof +L1`에 잡힌 삭제 파일은 담당 프로세스를 정상 재기동하거나 reload해야 용량이 반환됨
   * 임시로 5~10% 여유를 확보한 뒤 `logrotate -d /etc/logrotate.conf`로 로테이션 설정 누락 여부를 점검

### 3.3 포트·소켓 고갈
외부 API 호출 실패, `Cannot assign requested address`, `Too many open files`, 간헐적 타임아웃이 날 때 진행합니다.

1. **소켓 상태 분포 확인**
   * `ss -s` : 전체 TCP 소켓 수와 `estab`, `timewait`, `orphaned` 규모 확인
   * `ss -tan | awk 'NR>1 {c[$1]++} END {for (s in c) print s, c[s]}' | sort -k2 -nr` : `TIME-WAIT`, `CLOSE-WAIT`, `SYN-SENT` 등 상태별 개수 집계
2. **병목 유형별 원인 추적**
   * **`TIME-WAIT` 급증 (아웃바운드 임시 포트 고갈 의심)**
     * `sysctl net.ipv4.ip_local_port_range` : 사용 가능한 임시 포트 범위 확인
     * `ss -tan state time-wait | awk '{print $4}' | sort | uniq -c | sort -nr | head -n 10` : 어느 대상 `IP:포트`로 연결을 매번 새로 열고 닫는지 확인(HTTP Keep-Alive·커넥션 풀 미적용 신호)
   * **`CLOSE-WAIT` 급증 (애플리케이션 소켓 미종료 누수)**
     * `ss -tanp state close-wait | head -n 20` : 상대방이 FIN을 보냈는데도 앱이 `close()`를 호출하지 않아 쌓인 PID 확인
   * **파일 디스크립터(FD) 한도 도달 (`Too many open files`)**
     * `ls /proc/PID/fd | wc -l`과 `grep "open files" /proc/PID/limits`를 비교해 현재 사용량과 프로세스 `Soft`/`Hard` 상한 대조
3. **복구 및 완화 체크**
   * `TIME-WAIT` 누수는 커널 파라미터를 무리하게 바꾸기보다 클라이언트 커넥션 풀·Keep-Alive 재사용을 우선 적용하고, 필요 시 `net.ipv4.ip_local_port_range` 확장 검토
   * `CLOSE-WAIT` 누적은 커널 설정으로 풀리지 않으므로 해당 프로세스의 예외 처리·타임아웃 누락 지점을 점검한 뒤 프로세스를 재기동해 정리

---

## 4. JVM·웹 서버 프로세스 연계 분석

JVM과 앞단 웹 서버(Nginx·Apache 등)를 함께 쓰는 환경에서는 **OS 스레드 ID(10진수 `TID`/`LWP`)를 16진수(`0x...`)로 바꿔 JVM 스레드 덤프의 `nid`와 대조**하고, 동시에 웹 서버 요청·소켓 정보와 시간을 맞추면 어느 코드 줄이 CPU나 응답 지연을 붙잡고 있는지 바로 찾을 수 있습니다.

### 4.1 부하가 몰린 JVM 프로세스와 OS 스레드 ID(TID) 찾기
1. **JVM PID 확인**
   * `jcmd -l` 또는 `ps -ef | grep java`로 대상 프로세스 ID(`PID`)를 확인합니다.
   * 컨테이너나 최소 이미지라 `jcmd`가 없다면 `ps -eo pid,pcpu,pmem,args --sort=-pcpu | head -n 10`으로 찾습니다.
2. **CPU를 많이 쓰는 상위 OS 스레드 추출**
   * `ps -L -p PID -o pid,tid,pcpu,stat,comm --sort=-pcpu | head -n 15`
   * `-L` 옵션이 스레드 단위 목록을 보여줍니다. 여기서 `tid`(일부 도구에서는 `LWP`)가 OS가 부여한 10진수 스레드 ID입니다.
   * 순간 스파이크 대신 누적·실시간 추이를 보려면 `top -H -b -n 2 -d 1 -p PID | head -n 25`를 사용합니다.

### 4.2 10진수 TID를 16진수 `nid`로 변환하기
JVM 스레드 덤프 헤더의 `nid=` 값은 **접두사 `0x`가 붙은 소문자 16진수**로 기록됩니다.

* 단일 변환: `printf "0x%x\n" 12345` → `0x3039`
* 상위 5개 스레드를 한 번에 16진수로 변환해 확인:

```bash
ps -L -p PID -o tid=,pcpu=,comm= --sort=-pcpu | head -n 5 | \
  awk '{printf "tid=%s nid=0x%x cpu=%s%% comm=%s\n", $1, $1, $2, $3}'
```

### 4.3 스레드 덤프 채취 및 `nid` 대조
일시적인 멈춤과 지속적인 병목을 구분하려면 **3~5초 간격으로 2~3회 연속** 덤프를 뜨는 것이 안전합니다.

1. **덤프 파일 저장**
   * 권장(JDK 8+): `for i in 1 2 3; do jcmd PID Thread.print > /tmp/tdump_${i}.txt; sleep 3; done`
   * `jcmd` 대신 `jstack -l PID > /tmp/tdump.txt`를 써도 되며(`-l`은 락 정보 포함), JDK 도구가 없는 JRE 환경이라면 `kill -3 PID`로 표준 출력(보통 `catalina.out` 또는 `journalctl`)에 덤프를 남깁니다.
   * `jcmd`/`jstack`은 **JVM 프로세스와 같은 OS 사용자**(`sudo -u tomcat ...` 등)로 실행해야 연결 실패를 피할 수 있습니다.
2. **변환한 `nid`로 해당 스레드 스택 바로 보기**
   * `grep -n -A 35 "nid=0x3039 " /tmp/tdump_1.txt` (뒤에 공백을 붙이면 `0x30391` 같은 오탐을 줄입니다.)
   * 3회 덤프(`tdump_1`~`3`)에서 **같은 `nid`가 동일한 메서드 줄에 계속 머물러 있다면** 실제 병목 지점입니다.

### 4.4 스레드 상태별 해석 기준

| 덤프 상태 | 흔한 원인 | 먼저 볼 단서 |
| --- | --- | --- |
| `RUNNABLE` (애플리케이션 코드) | 무한 루프, 정규식 백트래킹, 대량 직렬화·파싱 | 3회 덤프에서 같은 라인 반복 여부 |
| `RUNNABLE` (`GC task`, `G1`, `C2 Compiler`) | 힙 부족으로 인한 GC 폭주 또는 기동 직후 JIT 컴파일 | `jstat -gcutil PID 1000 5`로 Full GC 빈도 확인 |
| `RUNNABLE` (소켓·DB `read`/`socketRead0`) | 외부 API·DB 응답 지연(CPU는 낮고 응답만 느림) | 타임아웃 설정 값과 대상 DB/API 상태 대조 |
| `BLOCKED (on object monitor)` | `synchronized` 임계 구역 경합 | `- waiting to lock <주소>`를 쥔 `- locked <주소>` 스레드 추적 |
| `WAITING` / `TIMED_WAITING` (`parking`) | 스레드 풀·DB 커넥션 풀 고갈 대기 | 풀 최대 크기와 반납 누락(예외·긴 트랜잭션) 확인 |

### 4.5 앞단 웹 서버(Nginx·Apache)와 요청·소켓 연결하기
1. **동일 시각대의 느린 요청 추출**
   * Nginx `access.log`에 `$request_time`(전체 처리 시간)과 `$upstream_response_time`(WAS 응답 대기 시간)이 남아 있다면, `$upstream_response_time`이 큰 요청과 덤프 시각을 대조합니다.
   * `$request_time`만 크고 `$upstream_response_time`이 작다면 JVM이 아니라 클라이언트 업로드 지연이나 웹 서버 버퍼링 구간입니다.
2. **웹 서버 워커와 JVM 간 실제 연결 확인**
   * `ss -tanp | grep -E ":8080\b"`로 웹 서버(`nginx`/`httpd`)의 임시 포트와 JVM(`java`)의 수신 포트(`8080` 등) 쌍을 확인합니다.
   * `CLOSE-WAIT`가 JVM 쪽에 쌓여 있으면 앱이 연결을 닫지 못한 것이고, 웹 서버 쪽에서 `upstream timed out`이 찍히면 웹 서버 `proxy_read_timeout`보다 JVM 처리 시간이 길어진 상태입니다.

---

## 5. 자동 대조 원라이너 (`TID` 추출 → `0x` 변환 → `jcmd` 덤프 매칭)

`PID`와 실행 계정만 맞추면 상위 CPU 스레드 추출, `0x` 16진수 변환, `jcmd` 덤프 매칭을 한 번에 출력할 수 있습니다. 임시 파일은 종료 시 자동으로 지워지도록 묶어 운영 서버에 흔적이 남지 않게 구성했습니다.

### 5.1 즉시 실행용 자동 대조 원라이너 (`ps -L` 기준)
`PID=12345`와 상위 개수(`TOP_N=5`), 출력할 스택 줄 수(`LINES=30`)만 바꿔 실행합니다. JVM이 `tomcat` 등 별도 계정으로 떠 있다면 `jcmd` 앞에 `sudo -u tomcat`을 붙이면 됩니다.

```bash
PID=12345 TOP_N=5 LINES=30 sh -c '
  dump=$(mktemp /tmp/jcmd_tdump.XXXXXX) || exit 1
  trap "rm -f \"$dump\"" EXIT
  jcmd "$PID" Thread.print > "$dump" || exit 1
  ps -L -p "$PID" -o tid=,pcpu=,stat=,comm= --sort=-pcpu | head -n "$TOP_N" |
  while read -r tid cpu stat comm; do
    nid=$(printf "0x%x" "$tid")
    printf "\n===== TID=%s | NID=%s | CPU=%s%% | STAT=%s | COMM=%s =====\n" "$tid" "$nid" "$cpu" "$stat" "$comm"
    awk -v target="nid=$nid " -v max="$LINES" "
      index(\$0, target) { found=1; count=0 }
      found { print; count++; if (count >= max || (count > 1 && \$0 == \"\")) exit }
    " "$dump"
  done
'
```
* **`index($0, "nid=0x... ")` 매칭**: 뒤에 공백을 붙여 `nid=0x303`이 `nid=0x3039`에 잘못 걸리는 오탐을 막습니다.
* **빈 줄에서 자동 중단**: 지정한 `LINES`보다 스택이 짧으면 다음 스레드 헤더로 넘어가지 않고 빈 줄에서 깔끔하게 끊어집니다.
* **`ps -L`의 `%CPU` 특성**: `ps`의 `%CPU`는 스레드 생성 이후 **누적 평균**입니다. 오래 떠 있던 JVM에서 방금 튄 스파이크를 잡을 때는 아래 5.2 방식을 쓰는 편이 정확합니다.

### 5.2 순간 스파이크용 (`top` 2회 샘플링 연동)
`top -H -b -n 2 -d 1`의 첫 번째 프레임은 부팅·생성 이후 평균이고, **두 번째 프레임이 직전 1초간의 실제 CPU 사용률**입니다.

```bash
PID=12345 TOP_N=5 LINES=30 sh -c '
  dump=$(mktemp /tmp/jcmd_tdump.XXXXXX) || exit 1
  trap "rm -f \"$dump\"" EXIT
  tids=$(top -H -b -n 2 -d 1 -p "$PID" | awk "
    /^top - / { frame++ }
    frame == 2 && \$1 ~ /^[0-9]+$/ { print \$1, \$9 }
  " | sort -k2 -nr | head -n "$TOP_N")
  jcmd "$PID" Thread.print > "$dump" || exit 1
  printf "%s\n" "$tids" | while read -r tid cpu; do
    [ -n "$tid" ] || continue
    nid=$(printf "0x%x" "$tid")
    printf "\n===== TID=%s | NID=%s | 1s_CPU=%s%% =====\n" "$tid" "$nid" "$cpu"
    awk -v target="nid=$nid " -v max="$LINES" "
      index(\$0, target) { found=1; count=0 }
      found { print; count++; if (count >= max || (count > 1 && \$0 == \"\")) exit }
    " "$dump"
  done
'
```
* `top` 2번째 샘플 직후에 `jcmd`를 호출하므로, 1초 동안 CPU를 태운 스레드와 덤프 시점이 최대한 가깝게 맞물립니다.
* 로케일에 따라 `top` 컬럼 위치가 달라질 수 있으므로, 값이 어긋나면 `LC_ALL=C top -H -b -n 2 -d 1 -p "$PID"`처럼 `LC_ALL=C`를 붙여 실행하세요.

### 5.3 실행 시 자주 걸리는 함정과 대처
* **`com.sun.tools.attach.AttachNotSupportedException` / 권한 오류**: 현재 로그인 계정이 JVM 실행 계정과 다를 때 발생합니다. `ps -o user= -p "$PID"`로 소유자를 확인한 뒤 `sudo -u <계정> jcmd "$PID" Thread.print` 형태로 맞춥니다.
* **출력에 `NID` 헤더만 나오고 스택이 비어 있음**: 1초 사이에 해당 단기 스레드가 종료되었거나, `jcmd`가 출력하는 형식에서 `nid=` 뒤에 공백 대신 줄바꿈·다른 구분자가 붙은 경우입니다. 이럴 때는 `grep -n -A 25 "nid=$nid\b" "$dump"`로 직접 확인합니다.
* **컨테이너 내부 PID와 호스트 PID 불일치**: 호스트에서 `ps -L`로 얻은 `TID`와 컨테이너 안의 `jcmd`가 찍는 `nid`는 PID 네임스페이스가 다르면 값이 어긋날 수 있습니다. 가능하면 `docker exec -u <계정> <컨테이너> ...`처럼 **JVM과 같은 컨테이너 내부**에서 실행하세요.
