---
title: "네트워크 입문 Day 4 — 몇 번 문으로 들어가나: TCP·UDP와 포트"
date: 2026-11-30 18:00:00 +0900
categories: [Study Notes, 네트워크 입문]
tags: [networking, microsoft-365, hands-on]
description: 네트워크 입문 공부 노트 넷째 날. IP 주소 뒤에 붙는 문 번호(포트)와 자주 보는 번호(53·80·443·3389), 확인하고 보내는 TCP와 바로 보내는 UDP, Teams 통화가 UDP를 쓰는 이유를 그림으로 잡고 Test-NetConnection·netstat·Get-NetTCPConnection으로 확인한다.
---

[Day 3](/posts/network-basics-day03-dns/)에서 DNS가 `learn.microsoft.com`을 IP 주소로 바꿔 주는 걸 봤다.
그런데 IP 주소만으로는 아직 부족하다. 서버 한 대 안에서도 웹, 메일, 원격 접속 같은 서비스가 동시에 돌아가기 때문이다.
그럼 내 요청은 그 서버의 **어느 문**으로 들어갈까? "ping은 안 되는데 사이트는 열려요" 같은 헷갈리는 상황도 이 문(포트)을 알면 풀린다.

오늘 Day 4의 결론은 두 줄이다.

- IP가 건물 주소라면 **포트는 문 번호**다. Microsoft 365·Copilot·대부분의 웹은 **TCP 443**으로 들어간다. 문이 열렸는지는 ping이 아니라 **`Test-NetConnection -Port`**로 확인한다
- **TCP는 세 번 인사(3-way handshake)하고 확인하며** 보내고, **UDP는 확인 없이 바로** 보낸다. 늦게 온 소리가 쓸모없는 Teams 음성·영상은 **UDP 3478~3481**을 먼저 쓴다


---

## 영상으로 보기

이 글의 내용과 실습을 영상으로도 정리했다. (네트워크 실습 랩 Day 4)

{% include embed/youtube.html id='gtUL7BXHIgQ' %}

같은 주제의 쇼츠 2편은 이어서 이틀 동안 하나씩 공개된다.

---

## 1. IP는 건물, 포트는 문 번호

포트는 한 컴퓨터 안에서 서비스를 구분하는 번호(0~65535)다. 연결 하나는 **내 IP:내 포트 ↔ 상대 IP:상대 포트** 한 쌍으로 정해진다.

<figure class="sketch">
<svg viewBox="0 0 720 280" role="img" aria-label="포트는 문 번호 — 내 PC의 임시 포트 52144에서 서버 198.51.100.20의 443번 문으로 연결된다. 서버에는 53 DNS, 80 HTTP, 443 HTTPS, 3389 원격 데스크톱 문이 있다">
  <defs>
    <marker id="nd4-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="nd4-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① IP = 건물 주소, 포트 = 문 번호</text>

  <rect x="10" y="110" width="170" height="70" rx="8" class="sk-box"/>
  <text x="95" y="138" text-anchor="middle" class="sk-label">내 PC</text>
  <text x="95" y="160" text-anchor="middle" class="sk-sub">192.168.10.57:52144</text>
  <text x="95" y="200" text-anchor="middle" class="sk-sub">내 쪽 문은 임시 번호</text>

  <rect x="400" y="34" width="316" height="226" rx="10" class="sk-box-muted"/>
  <text x="414" y="54" class="sk-sub">서버 건물 · 198.51.100.20</text>
  <rect x="420" y="66" width="276" height="40" rx="6" class="sk-box"/>
  <text x="436" y="91" class="sk-label">53 · DNS</text>
  <text x="684" y="91" text-anchor="end" class="sk-sub">이름 → 주소</text>
  <rect x="420" y="114" width="276" height="40" rx="6" class="sk-box"/>
  <text x="436" y="139" class="sk-label">80 · HTTP</text>
  <text x="684" y="139" text-anchor="end" class="sk-sub">암호화 없는 웹</text>
  <rect x="420" y="162" width="276" height="40" rx="6" class="sk-box-accent"/>
  <text x="436" y="187" class="sk-label">443 · HTTPS</text>
  <text x="684" y="187" text-anchor="end" class="sk-sub">M365 · Copilot</text>
  <rect x="420" y="210" width="276" height="40" rx="6" class="sk-box"/>
  <text x="436" y="235" class="sk-label">3389 · RDP</text>
  <text x="684" y="235" text-anchor="end" class="sk-sub">원격 데스크톱</text>

  <path d="M182,150 L300,150 L300,182 L414,182" class="sk-line-accent" fill="none" marker-end="url(#nd4-a1)"/>
  <text x="300" y="138" text-anchor="middle" class="sk-sub">198.51.100.20:443</text>
</svg>
<figcaption>한 서버에 문이 여러 개 있고, 한 문에는 한 서비스가 기다린다.</figcaption>
</figure>

| 포트 | 프로토콜 | 쓰임 |
|---|---|---|
| 53 | UDP·TCP | DNS (Day 3) |
| 80 | TCP | HTTP — 암호화 없는 웹 |
| 443 | TCP | HTTPS — M365, Copilot, 대부분의 웹 |
| 3389 | TCP·UDP | 원격 데스크톱(RDP) |
| 3478~3481 | UDP | Teams 음성·영상·화면 공유 |

### 기억할 세 가지

- **내 쪽 포트는 임시 번호**

  서버 쪽 문 번호(443)는 정해져 있지만, 내 PC 쪽 번호는 연결할 때마다 운영체제가 남는 번호를 골라 쓴다. `netstat`에서 `192.168.10.57:52144`처럼 보이는 게 그 번호다.

- **한 문에는 한 서비스**

  한 포트에서 손님을 기다리는(LISTEN) 프로그램은 한 번에 하나다. 그래서 문 번호로 서비스를 가리킬 수 있다.

- **방화벽은 문 단위로 연다**

  방화벽 규칙은 대개 "어느 주소의 몇 번 포트를 TCP/UDP로 허용"처럼 쓴다. 443은 열려 있는데 3478(UDP)은 막혀 있는 일이 흔한 이유다.

---

## 2. TCP는 확인하고, UDP는 바로 보낸다

<figure class="sketch">
<svg viewBox="0 0 720 300" role="img" aria-label="TCP와 UDP 비교 — TCP는 SYN, SYN-ACK, ACK 세 번 인사 뒤에 데이터를 보낸다. UDP는 인사 없이 음성 조각을 바로 보내고, 하나가 빠져도 계속 보낸다">
  <defs>
    <marker id="nd4-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="nd4-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② TCP는 인사 먼저, UDP는 바로</text>

  <text x="170" y="42" text-anchor="middle" class="sk-label">TCP · 웹, M365 (443)</text>
  <rect x="10" y="56" width="90" height="34" rx="6" class="sk-box"/>
  <text x="55" y="78" text-anchor="middle" class="sk-label">PC</text>
  <rect x="240" y="56" width="90" height="34" rx="6" class="sk-box"/>
  <text x="285" y="78" text-anchor="middle" class="sk-label">서버</text>
  <path d="M55,92 L55,282" class="sk-line" stroke-dasharray="4 4"/>
  <path d="M285,92 L285,282" class="sk-line" stroke-dasharray="4 4"/>
  <path d="M58,118 L278,134" class="sk-line" marker-end="url(#nd4-m2)"/>
  <text x="170" y="114" text-anchor="middle" class="sk-sub">① SYN "연결해도 될까요?"</text>
  <path d="M282,160 L62,176" class="sk-line" marker-end="url(#nd4-m2)"/>
  <text x="170" y="156" text-anchor="middle" class="sk-sub">② SYN-ACK "좋아요"</text>
  <path d="M58,202 L278,218" class="sk-line" marker-end="url(#nd4-m2)"/>
  <text x="170" y="198" text-anchor="middle" class="sk-sub">③ ACK "확인"</text>
  <path d="M58,248 L278,264" class="sk-line-accent" marker-end="url(#nd4-a2)"/>
  <text x="170" y="244" text-anchor="middle" class="sk-sub">그다음 데이터 · 빠지면 다시 보냄</text>

  <path d="M360,30 L360,290" class="sk-line" stroke-dasharray="2 6"/>

  <text x="545" y="42" text-anchor="middle" class="sk-label">UDP · Teams 음성·영상</text>
  <rect x="390" y="56" width="90" height="34" rx="6" class="sk-box"/>
  <text x="435" y="78" text-anchor="middle" class="sk-label">PC</text>
  <rect x="610" y="56" width="106" height="34" rx="6" class="sk-box-accent"/>
  <text x="663" y="78" text-anchor="middle" class="sk-label">Teams</text>
  <path d="M435,92 L435,282" class="sk-line" stroke-dasharray="4 4"/>
  <path d="M663,92 L663,282" class="sk-line" stroke-dasharray="4 4"/>
  <path d="M438,124 L656,124" class="sk-line-accent" marker-end="url(#nd4-a2)"/>
  <text x="545" y="116" text-anchor="middle" class="sk-sub">음성 조각 1</text>
  <path d="M438,164 L540,164" class="sk-line-accent"/>
  <text x="552" y="170" class="sk-label">✕</text>
  <text x="600" y="156" text-anchor="middle" class="sk-sub">조각 2 빠짐</text>
  <path d="M438,204 L656,204" class="sk-line-accent" marker-end="url(#nd4-a2)"/>
  <text x="545" y="196" text-anchor="middle" class="sk-sub">음성 조각 3 · 그냥 계속</text>
  <text x="545" y="250" text-anchor="middle" class="sk-sub">인사도, 다시 보내기도 없다</text>
  <text x="545" y="270" text-anchor="middle" class="sk-sub">대신 빠르고, 늦은 조각을 기다리지 않는다</text>
</svg>
<figcaption>TCP는 전화(받은 걸 확인하고 대화), UDP는 문자(확인 없이 바로)에 가깝다.</figcaption>
</figure>

| | TCP | UDP |
|---|---|---|
| 시작 | 3-way handshake (SYN → SYN-ACK → ACK) | 인사 없음 |
| 빠진 조각 | 다시 보냄, 순서 맞춤 | 그냥 넘어감 |
| 장점 | 정확함 | 빠름, 지연이 적음 |
| M365에서 | 웹·메일·Copilot (443) | Teams 음성·영상 (3478~3481) |

### 같이 알아 둘 것

- **Teams 통화는 UDP가 먼저, TCP 443은 마지막 수단**

  Teams 미디어는 UDP 3478~3481을 우선 쓴다. 이 포트가 막히면 TCP 443(HTTPS)으로 돌아가 통화는 이어지지만, Microsoft 문서도 품질이 나빠질 수 있다고 적어 둔다. 늦게 다시 보낸 소리 조각은 이미 쓸모가 없어서, TCP의 "다시 보내기"가 오히려 끊김과 지연을 만든다.

- **재택에서 Teams 품질만 나쁠 때**

  웹과 메일(TCP 443)은 멀쩡한데 통화만 끊긴다면, 집 공유기나 VPN·보안 프로그램이 UDP 3478~3481을 막고 있는지 의심해 본다.

- **`Test-NetConnection -Port`는 TCP만 시험한다**

  이 명령은 TCP 연결을 시도해서 결과를 알려 준다. UDP 3478이 열렸는지는 이 명령으로 확인할 수 없다.

---

## 3. 오늘의 용어

| 약어 | 풀네임 | 한 줄 뜻 |
|---|---|---|
| TCP | Transmission Control Protocol | 연결을 확인하고 순서·재전송을 보장 |
| UDP | User Datagram Protocol | 확인 없이 바로 보내는 방식 |
| SYN · ACK | Synchronize · Acknowledgment | 연결 요청 · 받았다는 확인 |
| ICMP | Internet Control Message Protocol | ping이 쓰는 방식, 포트가 없다 |
| PID | Process ID | 연결을 연 프로그램의 번호 |
| RDP | Remote Desktop Protocol | 원격 데스크톱 (3389) |

---

## 4. 실습 — 문이 열렸는지, 누가 연결 중인지 확인하기

<figure class="sketch">
<svg viewBox="0 0 720 210" role="img" aria-label="ping과 Test-NetConnection의 차이 — ping(ICMP)은 중간 방화벽에서 막혀도, TCP 443 연결은 지나가서 서버의 443번 문에 닿을 수 있다">
  <defs>
    <marker id="nd4-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="nd4-a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ ping과 포트 확인은 다른 길</text>
  <rect x="10" y="60" width="150" height="80" rx="8" class="sk-box"/>
  <text x="85" y="96" text-anchor="middle" class="sk-label">내 PC</text>
  <text x="85" y="116" text-anchor="middle" class="sk-sub">192.168.10.57</text>
  <rect x="330" y="40" width="60" height="120" rx="6" class="sk-box-muted"/>
  <text x="360" y="178" text-anchor="middle" class="sk-sub">방화벽</text>
  <rect x="560" y="60" width="156" height="80" rx="8" class="sk-box-accent"/>
  <text x="638" y="96" text-anchor="middle" class="sk-label">서버 :443</text>
  <text x="638" y="116" text-anchor="middle" class="sk-sub">198.51.100.20</text>
  <path d="M162,80 L322,80" class="sk-line" marker-end="url(#nd4-m3)"/>
  <text x="242" y="70" text-anchor="middle" class="sk-sub">ping (ICMP)</text>
  <text x="344" y="86" class="sk-label">✕</text>
  <path d="M162,124 L552,124" class="sk-line-accent" marker-end="url(#nd4-a3)"/>
  <text x="470" y="114" text-anchor="middle" class="sk-sub">TCP 443 ✓</text>
  <text x="360" y="202" text-anchor="middle" class="sk-sub">ping 실패 ≠ 접속 불가 · 문 확인은 Test-NetConnection -Port</text>
</svg>
</figure>

### 실습 1. 443번 문이 열렸는지 확인 (Test-NetConnection)

```powershell
Test-NetConnection learn.microsoft.com -Port 443
```

```text
ComputerName     : learn.microsoft.com
RemoteAddress    : 198.51.100.20
RemotePort       : 443
InterfaceAlias   : Wi-Fi
SourceAddress    : 192.168.10.57
TcpTestSucceeded : True
```

- **RemoteAddress** = Day 3의 DNS가 찾아 준 IP
- **RemotePort** = 방금 두드린 문 번호
- **TcpTestSucceeded : True** = 그 문까지 TCP 연결 성공

### 실습 2. 닫힌 문과 비교하기

```powershell
Test-NetConnection learn.microsoft.com -Port 8080
```

```text
경고: TCP connect to (198.51.100.20 : 8080) failed
경고: Ping to 198.51.100.20 failed with status: TimedOut

ComputerName           : learn.microsoft.com
RemoteAddress          : 198.51.100.20
RemotePort             : 8080
InterfaceAlias         : Wi-Fi
SourceAddress          : 192.168.10.57
PingSucceeded          : False
PingReplyDetails (RTT) : 0 ms
TcpTestSucceeded       : False
```

- 결과가 바로 나오지 않고 한참 기다린다. 그 자체가 "대답 없음"이라는 단서다
- 연결에 실패하면 ping 결과 줄(`PingSucceeded`)도 함께 나온다
- **TcpTestSucceeded : False** = 문이 닫혔거나 중간 방화벽이 막고 있다. 포트 번호가 맞는지부터 본다

### 실습 3. 지금 누가 443으로 연결 중인가 (netstat · Get-Process)

```powershell
netstat -ano | findstr :443
```

```text
  TCP    192.168.10.57:52144    198.51.100.20:443      ESTABLISHED     14820
  TCP    192.168.10.57:52190    198.51.100.20:443      ESTABLISHED     9932
```

```powershell
Get-Process -Id 14820, 9932 | Select Id, ProcessName
```

```text
   Id ProcessName
   -- -----------
14820 ms-teams
 9932 msedge
```

- **로컬 주소 끝 숫자**(52144) = 내 쪽 임시 포트, **외부 주소 끝 :443** = HTTPS
- **ESTABLISHED** = 연결 중, **맨 끝 숫자** = 그 연결을 연 프로그램의 PID
- PID로 `Get-Process`를 찾으면 프로그램 이름이 나온다. 작업 관리자의 세부 정보 탭에서도 PID로 찾을 수 있다

### 실습 4. 같은 표를 PowerShell로 (Get-NetTCPConnection)

```powershell
Get-NetTCPConnection -State Established -RemotePort 443
```

```text
LocalAddress    LocalPort RemoteAddress   RemotePort State       AppliedSetting OwningProcess
------------    --------- -------------   ---------- -----       -------------- -------------
192.168.10.57   52190     198.51.100.20   443        Established Internet       9932
192.168.10.57   52144     198.51.100.20   443        Established Internet       14820
```

`netstat -ano`와 같은 정보다. `State`가 상태, `OwningProcess`가 PID에 해당한다. `-State Established`, `-RemotePort 443`처럼 조건으로 걸러 볼 수 있어서 결과가 길 때 편하다.

> 회사 PC에서 포트를 직접 열거나 방화벽 규칙을 바꾸는 건 하지 않는다. 오늘 실습은 모두 **보기만** 하는 명령이다.
{: .prompt-warning }

---

## 5. 스스로 점검

<details>
<summary>Q1. "ping은 되는데 사이트가 안 열려요" — 포트 관점에서 무엇을 확인할까?</summary>
<p>ping은 ICMP라 포트를 쓰지 않는다. <code>Test-NetConnection 사이트 -Port 443</code>으로 443번 문까지 TCP 연결이 되는지 본다. False면 중간 방화벽·프록시에서 443이 막혔는지 확인한다.</p>
</details>

<details>
<summary>Q2. Teams 통화는 왜 TCP가 아니라 UDP를 먼저 쓸까?</summary>
<p>실시간 음성·영상은 늦게 도착한 조각이 쓸모없다. TCP처럼 빠진 조각을 기다렸다 다시 보내면 오히려 끊기고 늦어진다. 그래서 확인 없이 바로 보내는 UDP가 유리하다.</p>
</details>

<details>
<summary>Q3. UDP 3478~3481이 막힌 재택 환경에서 Teams 통화는 어떻게 될까?</summary>
<p>TCP 443으로 돌아가 통화는 이어진다. 다만 소리가 끊기거나 늦어지는 등 품질이 떨어질 수 있다.</p>
</details>

다음 Day 5에서는 443번 문 안에서 브라우저와 서버가 실제로 주고받는 대화, HTTP와 HTTPS를 정리한다.

---

## 같이 보기

- [Day 3 — 이름이 주소로 바뀌는 순간: DNS](/posts/network-basics-day03-dns/)
- [네트워크 기초 EP.07 포트](/posts/network-ep07-port/)
- [네트워크 기초 EP.08 TCP와 UDP](/posts/network-ep08-tcp-udp/)
- [네트워크 기초 EP.09 TCP 연결](/posts/network-ep09-tcp-connection/)

---

## 참고

- [Service overview and network port requirements for Windows — Microsoft Learn](https://learn.microsoft.com/troubleshoot/windows-server/networking/service-overview-and-network-port-requirements) (DNS 53, RDP 3389, 한 포트에 한 프로세스)
- [Ports used by Remote Desktop Services — Microsoft Learn](https://learn.microsoft.com/troubleshoot/windows-server/remote/ports-used-by-rds) (TCP·UDP 3389, TCP 443)
- [Explanation of the three-way handshake via TCP/IP — Microsoft Learn](https://learn.microsoft.com/troubleshoot/windows-server/networking/three-way-handshake-via-tcpip)
- [Prepare your organization's network for Microsoft Teams — Microsoft Learn](https://learn.microsoft.com/microsoftteams/prepare-network) (Teams 미디어는 UDP 3478–3481 우선)
- [Microsoft Teams call flows — Microsoft Learn](https://learn.microsoft.com/microsoftteams/microsoft-teams-online-call-flows) (실시간 미디어는 UDP, TCP·HTTP는 품질이 나쁜 마지막 수단)
- [Microsoft 365 URLs and IP address ranges — Microsoft Learn](https://learn.microsoft.com/microsoft-365/enterprise/urls-and-ip-address-ranges) (Teams UDP 3478–3481, TCP 443·80)
- [ping — Microsoft Learn](https://learn.microsoft.com/windows-server/administration/windows-commands/ping) (ICMP Echo)
- [Test-NetConnection — Microsoft Learn](https://learn.microsoft.com/powershell/module/nettcpip/test-netconnection) (TcpTestSucceeded)
- [netstat — Microsoft Learn](https://learn.microsoft.com/windows-server/administration/windows-commands/netstat) (-a -n -o, PID)
- [Get-NetTCPConnection — Microsoft Learn](https://learn.microsoft.com/powershell/module/nettcpip/get-nettcpconnection)
- [RFC 9293 — Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293) · [RFC 768 — User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
