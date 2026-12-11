# 윈도우 자동 재부팅 끄기 (업데이트는 유지, 재부팅은 수동)

<br />
<br />

* 윈도우는 왜 자동으로 재부팅 될까?

---

```
왜 재부팅되는가

Windows 업데이트는 다운로드 -> 설치 -> 재부팅 순서로 진행된다.

커널이나 시스템 파일처럼 사용 중인 파일은 실행 중에 교체할 수 없어서,
재부팅을 해야 설치가 완료된다.

Windows는 기본값이 "업데이트 설치 후 강제 재부팅"이라 Hyper-V 운영 환경에서는 치명적이다.
(사용 시간(Active Hours) 밖의 유휴 시간에 알아서 재부팅한다.)

밑에는 업데이트는 자유롭게 하지만 재부팅은 수동으로 하는 설정 방법이다.
```

<br />
<br />
<br />
<br />

1. 호스트 (윈도우 11) 설정

```
아래 설정 후 업데이트를 설치하면 자동 재부팅 없이 대기한다.

로그온 상태여야 위 정책이 적용된다. (잠금, 화면 꺼짐, 절전은 괜찮음)

단, 대형 기능 업데이트는 이 정책을 우회할 수 있어 100% 보장은 아니다.
```

```powershell
$p = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU"
New-Item -Path $p -Force | Out-Null
Set-ItemProperty $p -Name NoAutoRebootWithLoggedOnUsers -Value 1 -Type DWord
gpupdate /force
```

<br />
<br />
<br />

2. VM

```
VM 강제 종료되면 DB가 메모리에 모아둔 최근 데이터가 유실되거나 파일이 깨질 수 있다.

현대 DB는 로그(WAL)로 대부분 스스로 복구하지만,
정상 종료(ShutDown)로 두면 이런 위험이 거의 없어진다. (보험)
```

```powershell
# 모든 VM에 적용 -> 호스트 재부팅 시, VM을 정상 종료하도록 설정
Get-VM | Set-VM -AutomaticStopAction ShutDown
# 그 종료 신호가 VM에 전달되도록 통합 서비스 켜기
Get-VM | Enable-VMIntegrationService -Name "Shutdown"

# 설정이 바뀌었는지 확인
Get-VM | Select-Object Name, AutomaticStopAction
```
