# 리눅스(Bash) ↔ PowerShell 1:1 대응 치트시트

리눅스(Bash)는 **텍스트 스트림**을 자르고 이어 붙이는 방식이고, PowerShell은 **구조화된 객체(속성·메서드)**를 파이프라인(`|`)으로 넘기는 방식이라는 점만 기억하면 아래 1:1 대응표로 바로 전환할 수 있습니다.

## 1. 파일·디렉터리·아카이브

| 작업 | Linux (Bash) | PowerShell |
| :--- | :--- | :--- |
| 현재 경로 | `pwd` | `Get-Location` |
| 목록 조회 | `ls -la` | `Get-ChildItem -Force` |
| 재귀 검색 | `find /var/log -name "*.log"` | `Get-ChildItem C:\Logs -Filter *.log -Recurse` |
| 폴더 생성 | `mkdir -p a/b/c` | `New-Item -ItemType Directory -Path a\b\c -Force` |
| 복사 | `cp -r src/ dst/` | `Copy-Item src\* dst\ -Recurse -Force` |
| 이동·이름 변경 | `mv old new` | `Move-Item old new` |
| 강제 삭제 | `rm -rf temp/` | `Remove-Item temp -Recurse -Force` |
| 심볼릭 링크 | `ln -s /target /link` | `New-Item -ItemType SymbolicLink -Path link -Target target` |
| 압축 해제 | `unzip app.zip -d dst/` | `Expand-Archive app.zip -DestinationPath dst -Force` |
| 해시 검증 | `sha256sum app.zip` | `Get-FileHash app.zip -Algorithm SHA256` |

## 2. 텍스트·로그·데이터 가공

| 작업 | Linux (Bash) | PowerShell |
| :--- | :--- | :--- |
| 파일 전체 출력 | `cat app.conf` | `Get-Content app.conf -Raw` |
| 앞/뒤 N줄 | `head -n 20` / `tail -n 20` | `Get-Content f -TotalCount 20` / `-Tail 20` |
| 실시간 로그 추적 | `tail -f app.log` | `Get-Content app.log -Tail 20 -Wait` |
| 패턴 검색 | `grep -rn "ERROR" logs/` | `Get-ChildItem logs -Recurse \| Select-String "ERROR"` |
| 치환 | `sed 's/old/new/g' f` | `(Get-Content f -Raw) -replace 'old','new'` |
| 필드 추출 | `awk '{print $1,$3}'` | `Select-Object Col1, Col3` |
| 정렬·중복 집계 | `sort \| uniq -c \| sort -nr` | `Group-Object \| Sort-Object Count -Descending` |
| 줄 수 세기 | `wc -l app.log` | `(Get-Content app.log).Count` |
| JSON 파싱 | `jq '.status' res.json` | `(Get-Content res.json -Raw \| ConvertFrom-Json).status` |

## 3. 네트워크·방화벽·HTTP

| 작업 | Linux (Bash) | PowerShell |
| :--- | :--- | :--- |
| IP 조회 | `ip addr show` | `Get-NetIPAddress -AddressFamily IPv4` |
| 라우팅 테이블 | `ip route show` | `Get-NetRoute -AddressFamily IPv4` |
| 리스닝 포트 | `ss -tulnp` | `Get-NetTCPConnection -State Listen` |
| ICMP 핑 | `ping -c 4 8.8.8.8` | `Test-Connection 8.8.8.8 -Count 4` |
| TCP 포트 점검 | `nc -zv host 443` | `Test-NetConnection host -Port 443` |
| DNS 조회 | `dig example.com A` | `Resolve-DnsName example.com -Type A` |
| 파일 다운로드 | `curl -LO https://example.com` | `Invoke-WebRequest https://example.com -OutFile a.zip` |
| REST API(JSON) | `curl -s https://example.com` | `Invoke-RestMethod https://example.com` |
| 방화벽 규칙 조회 | `nft list ruleset` | `Get-NetFirewallRule -Enabled True` |

## 4. 프로세스·서비스·시스템·이벤트 로그

| 작업 | Linux (Bash) | PowerShell |
| :--- | :--- | :--- |
| 프로세스 목록 | `ps aux` | `Get-Process` |
| 프로세스 강제 종료 | `kill -9 1234` | `Stop-Process -Id 1234 -Force` |
| 서비스 상태 | `systemctl status nginx` | `Get-Service nginx` |
| 서비스 재시작 | `systemctl restart nginx` | `Restart-Service nginx` |
| 부팅 자동 시작 | `systemctl enable nginx` | `Set-Service nginx -StartupType Automatic` |
| 디스크 여유 공간 | `df -h` | `Get-PSDrive -PSProvider FileSystem` |
| 시스템 오류 로그 | `journalctl -p err -n 20` | `Get-WinEvent -FilterHashtable @{LogName='System';Level=2} -MaxEvents 20` |
| 원격 명령 실행 | `ssh srv01 "hostname"` | `Invoke-Command -ComputerName srv01 { hostname }` |

## 5. 셸 문법·환경 변수·자동화

| 작업 | Linux (Bash) | PowerShell |
| :--- | :--- | :--- |
| 환경 변수 조회 | `echo $PATH` | `$env:PATH` |
| 환경 변수 지정 | `export APP_ENV=prod` | `$env:APP_ENV = "prod"` |
| 오류 시 즉시 중단 | `set -e` | `$ErrorActionPreference = "Stop"` |
| 비교 연산자 | `-eq`, `-ne`, `-gt`, `-lt` | `-eq`, `-ne`, `-gt`, `-lt` |
| 파이프 현재 항목 | `xargs -I{} cmd {}` | `ForEach-Object { cmd $_ }` |
| 조건 필터링 | `awk '$3 > 100'` | `Where-Object { $_.CPU -gt 100 }` |
| 실행 시뮬레이션 | 명령별 `--dry-run` | 공통 파라미터 `-WhatIf` |
| 명령어 검색 | `man -k keyword` | `Get-Command *keyword*` |

## 전환 시 주의점

* **별칭(Alias) 주의:** PowerShell의 `ls`, `cat`, `cp`, `mv`, `rm`, `curl` 등은 내장 별칭이라 리눅스 옵션(`ls -la`, `rm -rf`, `curl -LO`)을 그대로 붙이면 오류가 납니다. 스크립트에서는 정식 `Verb-Noun` 이름을 쓰는 편이 안전합니다.
* **문자열 대소문자:** Bash·리눅스 도구는 기본적으로 대소문자를 구분하지만, PowerShell의 `-eq`, `-replace`, `Select-String`은 기본적으로 구분하지 않습니다. 구분이 필요하면 `-ceq`, `-creplace`, `-CaseSensitive`를 붙입니다.
