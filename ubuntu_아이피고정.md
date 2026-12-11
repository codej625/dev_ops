# 우분투에서 아이피 고정

<br />
<br />

* 아이피를 왜 고정할까?

---

```
서버에서 아이피를 고정하는 이유는
네트워크 장비에서 특정 아이피 대역을 예약하고,
해당 아이피를 디바이스에서 사용하기 위함이다.

만약 사용하려는 아이피가 계속해서 변경된다면
제대로 된 서버 요청이 이루어지지 않는다.
```

<br />
<br />
<br />
<br />

1. 네트워크 인터페이스 & 게이트웨이 확인

```zsh
ip a # 인터페이스 이름 확인
ip route | grep default # 게이트웨이 확인
ls /etc/netplan/ # netplan 설정 파일 이름 확인
```

<br />
<br />
<br />

2. 네트워크 장비에서 IP 예약

```
아이피를 할당하는 네트워크 장비에서 MAC 주소 기반으로 특정 IP를 예약한다.
(예약하면 DHCP 서버가 해당 아이피를 다른 기기에 할당하지 않는다.)

예약 기능이 없다면, DHCP 할당 범위 밖의 IP를 골라 사용한다.

* MAC 주소 확인 -> ip a 출력의 link/ether 값
```

<br />
<br />
<br />

3. cloud-init 네트워크 관리 끄기

```
cloud-init이 설치된 이미지는 부팅할 때마다 /etc/netplan/50-cloud-init.yaml을
다시 생성해서 직접 설정한 고정 IP를 덮어쓸 수 있다.

netplan 폴더에 50-cloud-init.yaml이 있다면 먼저 cloud-init의 네트워크 관리를 끈다.
(00-installer-config.yaml만 있다면 이 단계는 건너뛴다.)

* 99는 적용 순서 번호이다. (cloud.cfg.d 안의 파일은 파일명 순서대로 읽히고, 99는 가장 마지막에 읽혀서 최종 적용)
```

```zsh
echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg

cat /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg # network: {config: disabled} 확인
```

<br />
<br />
<br />

4. Netplan 설정 파일 수정

```
* {ip}/24 에서 24는 서브넷 마스크 255.255.255.0를 말한다.

* 파일명은 1단계에서 확인한 이름을 사용한다. (설치 방식에 따라 00-installer-config.yaml)
```

```zsh
# 여기서는 nano 대신 vim 사용
sudo vim /etc/netplan/50-cloud-init.yaml
```

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0: # 사용하는 인터페이스 이름
      dhcp4: no # DHCP 끄기
      addresses:
        - 192.168.0.3/24 # 예약한 고정 IP
      routes:
        - to: default
          via: 192.168.0.1 # 게이트웨이 (공유기 IP)
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
```

```zsh
# "Permissions ... too open" 경고가 뜰 때
sudo chmod 600 /etc/netplan/50-cloud-init.yaml
```

<br />
<br />
<br />

5. 적용 & 확인

```zsh
# 설정이 틀리면 120초 후 자동 롤백 (SSH 접속 중일 때 안전)
sudo netplan try
# 접속이 유지되면 Enter로 확정

# inet 192.168.0.3/24 ... valid_lft forever 확인
ip a show eth0

# default via 192.168.0.1 ... proto static 확인
ip route
# 외부 통신 확인
ping -c 3 8.8.8.8
# DNS 확인
ping -c 3 google.com
```

```zsh
#재부팅 후에도 고정 IP가 유지되는지 확인한다.
sudo reboot
ip a show eth0
```
