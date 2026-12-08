# Cloudflare Tunnel로 Inbound 차단 및 DB 보안 연결 구성

<br />
<br />

* 개방되어 있는 Inbound 포트는 찔러보기 딱 좋다.

---

```
서버의 Inbound 포트를 외부에 열어두면
자동화 스캐너와 무차별 대입 공격의 대상이 된다.

따라서 통신 성격에 따라 경로를 분리해 노출을 최소화한다.

외부 사용자 -> 앱 서버 (HTTPS)
  Cloudflare Tunnel을 사용해 서버가 바깥(Outbound)으로 터널을 연다.
  (Cloudflare를 통해서 접속하기 때문에 자동으로 SSL 연결)
  공유기에서 80, 443 포트를 열지 않아도 되고 공인 IP가 유동적이어도 무관하다.

앱 서버 -> DB 서버 (TCP 5432)
  같은 내부망에서 고정 사설 IP로 직접 통신한다.
  외부 공인 IP 변경이나 터널 상태와 무관하다.

외부 관리자(DBeaver 등) -> DB 서버 (TCP 5432)
  지정된 자리의 공인 IP만 방화벽(UFW)과 PostgreSQL에서 허용하고
  SSL 암호화를 강제한다.
```

<br />
<br />
<br />
<br />

1. 전체 네트워크 구조

```
외부 사용자
  -> HTTPS (https://example.com)
  -> Cloudflare Tunnel (Outbound 연결, 공유기 80/443 개방 X)
  -> 앱 서버 (사설 IP 고정, ex 192.168.0.211)
  -> DB 서버 (내부망 사설 IP 직접 통신, 192.168.0.221:5432)

외부 관리자 / DBeaver
  -> TCP + SSL (<DB_SERVER_PUBLIC_IP>:5432)
  -> 공유기 5432 포트포워딩
  -> DB 서버 (192.168.0.221:5432, UFW + pg_hba.conf에서 <ADMIN_PUBLIC_IP>만 허용, 나머지 DROP)

* SSH(22)는 공유기 포트포워딩을 열지 않아 외부 접근을 차단한다.
```

<br />
<br />
<br />

2. Cloudflare DNS 설정

```
도메인 등록기관(가비아, 호스팅KR 등)에서 네임서버(NS)를 Cloudflare로 변경한다.

* 웹/앱 도메인 (example.com)
  -> Cloudflare Tunnel 연결 시 CNAME 레코드 자동 생성 (Proxied / 주황 구름)
```

<br />
<br />
<br />

3. 앱 서버 - Cloudflare Tunnel(cloudflared) 설치 및 연결

```
Cloudflare Zero Trust 대시보드에서 Tunnel을 생성하고 토큰을 발급받는다.
(Networks -> Tunnels -> Create a tunnel -> Cloudflared)

Public Hostname에 도메인(example.com)과 내부 앱 주소(ex http://localhost:3000)를 연결한다.
```

```zsh
# cloudflared 설치 (Ubuntu / Debian)
curl -L --output cloudflared.deb https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
sudo dpkg -i cloudflared.deb

# 발급받은 토큰으로 서비스 등록 및 자동 시작
sudo cloudflared service install <TUNNEL_TOKEN>

# 상태 확인
sudo systemctl status cloudflared
```

<br />
<br />
<br />

4. 공유기 포트포워딩 정리

```
기존 80, 443, 22 등 불필요한 포트포워딩 규칙을 모두 삭제한다.

외부 지정 자리에서 DBeaver로 DB에 직접 붙어야 하는 경우에만
5432 -> DB 서버 사설 IP(192.168.0.221):5432 포트포워딩 1개만 유지한다.

* 내부망에서만 DB를 관리한다면 5432 포트포워딩도 제거해 Inbound 0개를 유지한다.
```

<br />
<br />
<br />

5. DB 서버 - PostgreSQL 설정

```zsh
# postgresql.conf 편집
sudo vim /etc/postgresql/<PG_VERSION>/main/postgresql.conf
```

```vim
listen_addresses = '*'             # 외부/내부 TCP 수신 (UFW와 pg_hba.conf로 접근 통제)
ssl = on                           # TCP 위 SSL/TLS 암호화 활성화 (hostssl 사용 시 필수)
password_encryption = scram-sha-256
```

```zsh
sudo vim /etc/postgresql/<PG_VERSION>/main/pg_hba.conf
```

```vim
# TYPE  DATABASE  USER  ADDRESS                  METHOD

# 앱 서버 (같은 내부망 고정 사설 IP -> 일반 TCP)
host    all       all   192.168.0.211/32         scram-sha-256

# 외부 관리자 지정 자리 (인터넷 경유 -> 지정 공인 IP만 허용 + SSL 강제)
hostssl all       all   <ADMIN_PUBLIC_IP>/32     scram-sha-256
```

```
* pg_hba.conf는 위에서 아래로 먼저 일치하는 규칙이 적용되므로
  기존에 0.0.0.0/0 같이 넓게 열려 있는 규칙이 남아있지 않은지 확인한다.

* 기존 DB 계정이 md5 방식으로 비밀번호가 저장되어 있었다면
  scram-sha-256 적용 후 아래 쿼리로 비밀번호 해시를 한 번 갱신해야 한다.
  -> ALTER USER <DB_USER> WITH PASSWORD '<NEW_PASSWORD>';

* DBeaver 외부 접속 시 SSL 탭에서 Use SSL 체크 -> SSL mode: require 로 설정한다.
  (도메인/유료 인증서 없이 공인 IP 접속에서도 암호화 통신이 동작한다.)
```

```zsh
# 설정 적용
sudo systemctl restart postgresql
```

<br />
<br />
<br />

6. DB 서버 - UFW 방화벽 설정

```
pg_hba.conf만 설정하면 5432 포트가 열려 있음이 외부에 노출되므로
반드시 UFW에서 지정된 IP 외의 패킷을 원천 차단(DROP)한다.

* SSH로 작업 중이라면 ufw enable 전에 현재 접속 중인 관리 PC의 사설 IP를
  echo $SSH_CLIENT 로 먼저 확인해 정확히 등록해야 연결이 끊기지 않는다.
```

```zsh
# 현재 접속 중인 관리 PC의 사설 IP 확인
echo $SSH_CLIENT

# 기본 정책: Inbound 전부 차단, Outbound 허용
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 앱 서버(사설 IP) -> DB 5432 허용
sudo ufw allow from 192.168.0.211 to any port 5432 proto tcp

# 외부 관리자 지정 자리(공인 IP) -> DB 5432 허용
sudo ufw allow from <ADMIN_PUBLIC_IP> to any port 5432 proto tcp

# 같은 내부망 관리 PC(사설 IP) -> SSH 22 허용 (공유기에서 22번 포트포워딩을 열지 않아 외부 접근 불가)
sudo ufw allow from <LOCAL_ADMIN_PRIVATE_IP> to any port 22 proto tcp

# 적용 및 확인
sudo ufw enable
sudo ufw status verbose
```

<br />
<br />
<br />

7. 접속 검증 & IP 변경 시 관리

```
외부 지정 자리에서 DBeaver로 접속한 뒤 아래 쿼리로
실제 출발지 IP가 <ADMIN_PUBLIC_IP>로 찍히는지, SSL이 true인지 확인한다.
(공유기 NAT 설정에 따라 출발지 IP가 공유기 내부 IP로 바뀌지 않았는지 검증)
```

```sql
SELECT client_addr, ssl
FROM pg_stat_ssl
JOIN pg_stat_activity USING (pid)
WHERE client_addr IS NOT NULL;
```

```zsh
# 추후 외부 관리자 자리의 유동 공인 IP가 변경되었을 때
sudo ufw status numbered                                      # 기존 규칙 번호 확인
sudo ufw delete <기존_규칙_번호>                               # 이전 IP 규칙 삭제
sudo ufw allow from <NEW_ADMIN_PUBLIC_IP> to any port 5432 proto tcp

# pg_hba.conf의 <ADMIN_PUBLIC_IP>도 새 IP로 교체 후 반영
sudo systemctl reload postgresql
```
