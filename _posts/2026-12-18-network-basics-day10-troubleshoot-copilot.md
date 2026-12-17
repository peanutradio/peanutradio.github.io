---
title: "네트워크 입문 Day 10 — \"Copilot이 안 돼요\" 순서대로 좁히기"
date: 2026-12-18 08:10:00 +0900
categories: [Study Notes, 네트워크 입문]
tags: [networking, microsoft-365, hands-on]
description: 네트워크 입문 공부 노트 마지막 날. "Copilot이 안 돼요" 한 문장을 범위·서비스 상태 확인부터 시작해 연결·IP → 게이트웨이 → DNS → 443 → 프록시 → 로그인·라이선스의 6단계로 아래에서 위로 좁힌다. Day 1~9에서 쓴 명령을 하나의 체크리스트로 묶고, 네트워크는 정상인데 안 되는 흔한 경우까지 정리한다.
---

[Day 1](/posts/network-basics-day01-path-to-cloud/)은 이 문의로 시작했다. **"Copilot이 안 돼요."**
그때는 이 한마디 뒤에 PC, 사내망, 인터넷, 인증, 클라우드 서비스가 길게 이어져 있다는 것만 알았다. 열흘 동안 그 길을 한 칸씩 공부했으니, 오늘은 마지막으로 그 칸들을 **순서가 있는 체크리스트**로 묶는다.

오늘 Day 10의 결론은 두 줄이다.

- 명령을 치기 전에 **범위(나만? 다 같이?)와 서비스 상태**부터 본다. 그다음 **연결·IP → 게이트웨이 → DNS → 443 → 프록시 → 로그인·라이선스** 순서로, 아래에서 위로 **처음 막히는 칸**을 찾는다
- 다섯 칸이 모두 정상이어도 끝이 아니다. **라이선스·설정, 조건부 액세스, 요약할 원본 데이터**가 남아 있다


---

## 영상으로 보기

이 글의 내용과 실습을 영상으로도 정리했다. (네트워크 실습 랩 Day 10)

{% include embed/youtube.html id='ck57GtGjaMw' %}

같은 주제의 쇼츠 2편은 이어서 이틀 동안 하나씩 공개된다.

---

## 1. 명령보다 먼저 — 범위와 서비스 상태

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="진단 시작 순서 — 문의를 받으면 먼저 영향 범위를 묻고, 관리 센터 서비스 상태를 확인한 뒤, 알려진 장애가 없으면 6단계 체크리스트로 넘어간다">
  <defs>
    <marker id="nd10-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="nd10-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 좁히기 전에 두 가지</text>

  <rect x="10" y="40" width="150" height="64" rx="8" class="sk-box"/>
  <text x="85" y="68" text-anchor="middle" class="sk-label">"Copilot이 안 돼요"</text>
  <text x="85" y="88" text-anchor="middle" class="sk-sub">문의 접수</text>
  <path d="M162,72 L204,72" class="sk-line" marker-end="url(#nd10-m1)"/>

  <rect x="210" y="40" width="210" height="64" rx="8" class="sk-box"/>
  <text x="315" y="64" text-anchor="middle" class="sk-label">영향 범위</text>
  <text x="315" y="82" text-anchor="middle" class="sk-sub">한 명? 여럿? 전체?</text>
  <text x="315" y="96" text-anchor="middle" class="sk-sub">사내망·재택 · 앱 하나·전부</text>
  <path d="M422,72 L464,72" class="sk-line" marker-end="url(#nd10-m1)"/>

  <rect x="470" y="40" width="240" height="64" rx="8" class="sk-box-accent"/>
  <text x="590" y="64" text-anchor="middle" class="sk-label">서비스 상태</text>
  <text x="590" y="82" text-anchor="middle" class="sk-sub">관리 센터 → 상태 → 서비스 상태</text>
  <text x="590" y="96" text-anchor="middle" class="sk-sub">로그인 안 되면 status.cloud.microsoft</text>

  <path d="M590,106 L590,150" class="sk-line" marker-end="url(#nd10-m1)"/>
  <rect x="470" y="156" width="240" height="56" rx="8" class="sk-box-muted"/>
  <text x="590" y="180" text-anchor="middle" class="sk-label">알려진 장애 있음</text>
  <text x="590" y="198" text-anchor="middle" class="sk-sub">안내하고 복구 소식을 기다린다</text>

  <path d="M468,184 L330,184" class="sk-line-accent" marker-end="url(#nd10-a1)"/>
  <text x="400" y="176" text-anchor="middle" class="sk-sub">장애 없음</text>
  <rect x="10" y="156" width="314" height="56" rx="8" class="sk-box-accent"/>
  <text x="167" y="180" text-anchor="middle" class="sk-label">6단계 체크리스트로</text>
  <text x="167" y="198" text-anchor="middle" class="sk-sub">아래에서 위로, 처음 막히는 칸 찾기</text>
  <text x="360" y="240" text-anchor="middle" class="sk-sub">한 명이면 그 PC·계정부터, 여럿이면 공통 구간(사내망·프록시·정책)부터</text>
</svg>
<figcaption>Microsoft 쪽에 알려진 장애가 있으면 서비스 상태에 먼저 올라온다. 그걸 확인하기 전에 PC를 붙잡고 있을 필요는 없다.</figcaption>
</figure>

### 서비스 상태와 메시지 센터

- **서비스 상태(Service health)**

  Microsoft 365 관리 센터 **상태 → 서비스 상태**에서 서비스마다 현재 상태와 진행 중인 인시던트·권고(advisory)를 본다. 문제를 겪을 때 지원에 연락하거나 직접 문제를 파기 전에, 이미 알려진 문제인지 먼저 확인하라고 문서가 권한다. 관리 센터에 로그인조차 안 되면 `status.cloud.microsoft`에서 확인한다.

- **인시던트와 권고의 차이**

  권고는 일부 사용자에게 영향이 있지만 서비스는 쓸 수 있는 상태이고, 인시던트는 서비스나 주요 기능을 쓸 수 없는 심각한 상태다.

- **메시지 센터(Message center)**

  계획된 유지 보수는 서비스 상태에 나오지 않는다. 앞으로 바뀔 내용은 메시지 센터에서 **Plan for change** 분류로 확인한다. "어제부터 Copilot 화면이 달라졌어요" 같은 문의는 장애가 아니라 예정된 변경일 수 있다.

> 서비스 상태 페이지는 관리자 역할(예: 서비스 지원 관리자, 헬프데스크 관리자)이 있어야 볼 수 있다. 일반 사용자라면 관리자에게 확인을 부탁한다.
{: .prompt-info }

---

## 2. 6단계 체크리스트 — 아래에서 위로

<figure class="sketch">
<svg viewBox="0 0 720 330" role="img" aria-label="6단계 체크리스트 — 아래부터 연결과 IP, 게이트웨이, DNS, 443 포트, HTTPS와 프록시, 로그인과 라이선스가 쌓이고 각 칸을 확인하는 명령과 Day가 옆에 적혀 있다">
  <defs>
    <marker id="nd10-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 처음 막히는 칸이 범인</text>
  <path d="M24,312 L24,40" class="sk-line-accent" marker-end="url(#nd10-a2)"/>
  <text x="40" y="320" class="sk-sub">아래에서 위로</text>

  <rect x="50" y="34" width="330" height="40" rx="8" class="sk-box-accent"/>
  <text x="64" y="59" class="sk-label">⑥ 로그인 · 토큰 · 라이선스</text>
  <text x="400" y="53" class="sk-sub">mysignins · copilot missing 진단 · 서비스 상태</text>
  <text x="400" y="69" class="sk-sub">Day 7 · 9</text>

  <rect x="50" y="80" width="330" height="40" rx="8" class="sk-box"/>
  <text x="64" y="105" class="sk-label">⑤ HTTPS · 프록시 · WSS</text>
  <text x="400" y="99" class="sk-sub">netsh winhttp show proxy · Copilot 연결 테스트</text>
  <text x="400" y="115" class="sk-sub">Day 5 · 8</text>

  <rect x="50" y="126" width="330" height="40" rx="8" class="sk-box"/>
  <text x="64" y="151" class="sk-label">④ TCP 443 연결</text>
  <text x="400" y="145" class="sk-sub">Test-NetConnection 이름 -Port 443</text>
  <text x="400" y="161" class="sk-sub">Day 4</text>

  <rect x="50" y="172" width="330" height="40" rx="8" class="sk-box"/>
  <text x="64" y="197" class="sk-label">③ DNS 이름 풀이</text>
  <text x="400" y="191" class="sk-sub">Resolve-DnsName · ipconfig /flushdns</text>
  <text x="400" y="207" class="sk-sub">Day 3</text>

  <rect x="50" y="218" width="330" height="40" rx="8" class="sk-box"/>
  <text x="64" y="243" class="sk-label">② 게이트웨이까지</text>
  <text x="400" y="237" class="sk-sub">ping 게이트웨이 주소</text>
  <text x="400" y="253" class="sk-sub">Day 1</text>

  <rect x="50" y="264" width="330" height="40" rx="8" class="sk-box-muted"/>
  <text x="64" y="289" class="sk-label">① 연결 · IP</text>
  <text x="400" y="283" class="sk-sub">Get-NetAdapter · ipconfig (169.254면 멈춤)</text>
  <text x="400" y="299" class="sk-sub">Day 1 · 2</text>
</svg>
<figcaption>위 칸은 아래 칸이 되어야만 의미가 있다. 아래에서 처음 실패한 칸에서 멈추고 그 칸을 판다.</figcaption>
</figure>

| 단계 | 확인할 것 | 명령·화면 | 실패하면 의심할 곳 |
|---|---|---|---|
| ① 연결·IP | 어댑터가 Up이고 주소가 정상인가 | `Get-NetAdapter`, `ipconfig` | 169.254 → DHCP·Wi-Fi·랜선 (Day 2) |
| ② 게이트웨이 | 사내망 첫 칸까지 닿는가 | `ping 192.168.10.1` | 공유기·스위치·무선 연결 (Day 1) |
| ③ DNS | 이름이 IP로 풀리는가 | `Resolve-DnsName copilot.cloud.microsoft` | DNS 서버·캐시·hosts (Day 3) |
| ④ 443 | TCP 443 연결이 되는가 | `Test-NetConnection ... -Port 443` | 방화벽·경로·VPN (Day 4·8) |
| ⑤ HTTPS·프록시 | 프록시·TLS 검사·WSS가 막지 않는가 | `netsh winhttp show proxy`, Copilot 연결 테스트 | 프록시 허용 목록·TLS 검사 (Day 5·8) |
| ⑥ 로그인·라이선스 | 토큰이 나오고 기능이 할당됐는가 | `mysignins.microsoft.com`, 관리자 진단·서비스 상태 | 조건부 액세스·라이선스·설정 (Day 7·9) |

---

## 3. 실습 — 6단계를 내 PC에서 한 번에

모든 결과의 주소와 이름은 설명용 예시 값이다.

### 실습 1. ① 연결과 IP

```powershell
ipconfig
```

```text
무선 LAN 어댑터 Wi-Fi:
   IPv4 주소 . . . . . . . . . : 192.168.10.57
   서브넷 마스크 . . . . . . . : 255.255.255.0
   기본 게이트웨이 . . . . . . : 192.168.10.1
```

`169.254`로 시작하지 않으면 통과다. 기본 게이트웨이 주소는 다음 칸에서 쓴다. 어댑터 자체가 의심스러우면 Day 1의 `Get-NetAdapter`로 Status가 Up인지 먼저 본다.

### 실습 2. ② 게이트웨이까지

```powershell
ping 192.168.10.1
```

```text
192.168.10.1의 응답: 바이트=32 시간=2ms TTL=64
...
    패킷: 보냄 = 4, 받음 = 4, 손실 = 0 (0% 손실)
```

네 번 다 돌아오면 사내망 첫 칸까지 정상이다. 외부 주소에 대한 ping 실패만으로 장애라고 단정하지 않는다(Day 1).

### 실습 3. ③ 이름 풀기

```powershell
Resolve-DnsName copilot.cloud.microsoft
```

```text
Name                     Type  TTL  IPAddress
----                     ----  ---  ---------
copilot.cloud.microsoft  A     60   198.51.100.20
```

IP가 나오면 통과다. 실제 결과에는 CNAME 줄이 먼저 보일 수 있다. 실패하거나 엉뚱한 주소가 나오면 `ipconfig /flushdns`로 캐시를 비우고 다시 본다(Day 3).

### 실습 4. ④ 443번 문

```powershell
Test-NetConnection copilot.cloud.microsoft -Port 443
```

```text
ComputerName     : copilot.cloud.microsoft
RemoteAddress    : 198.51.100.20
RemotePort       : 443
SourceAddress    : 192.168.10.57
TcpTestSucceeded : True
```

`False`면 방화벽이나 경로 문제다. 재택이라면 VPN을 켰을 때와 껐을 때를 비교해 본다(Day 4·8).

### 실습 5. ⑤ 프록시

```powershell
netsh winhttp show proxy
```

```text
현재 WinHTTP 프록시 설정:

    직접 액세스(프록시 서버 없음).
```

이 명령은 **WinHTTP**(시스템 서비스 쪽) 프록시만 보여 준다. 브라우저와 Microsoft 365 앱이 쓰는 프록시 설정은 따로 있을 수 있으니 Day 8에서 본 설정 화면도 함께 확인한다. 프록시나 보안 장비가 있다면 Copilot 요구 사항 문서대로 `*.cloud.microsoft` 전체가 허용되어 있는지, WSS가 끝까지 통하는지, TLS 검사가 연결에 끼어들지 않는지 네트워크 담당자와 확인하고, [Copilot 연결 테스트](https://connectivity.m365.cloud.microsoft/copilot)도 돌려 본다.

### 실습 6. ⑥ 로그인·라이선스·서비스

- **사용자**: `mysignins.microsoft.com`에서 내 로그인 기록을 보고 실패한 로그인이 있는지 확인한다
- **관리자**: Microsoft Entra 관리 센터 **로그인 로그**에서 해당 사용자의 실패 기록을 찾아 오류 코드와 **조건부 액세스** 탭 결과를 본다
- **관리자**: Microsoft 365 관리 센터 **지원 → 도움말 및 지원**에 `copilot missing`을 입력해 Copilot 서비스 플랜 진단을 돌린다
- **관리자**: 서비스 상태에서 Copilot 관련 항목을 한 번 더 본다

> 로그인 로그와 진단 도구는 관리자 권한이 필요하다. 회사 환경이라면 사용자 정보가 담긴 화면을 캡처해 외부에 공유하지 않는다.
{: .prompt-warning }

---

## 4. 흔한 경우 — 네트워크는 정상인데 안 된다

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="네트워크는 정상인데 Copilot이 안 되는 세 가지 경우 — 라이선스와 설정 때문에 기능이 안 보이는 경우, 조건부 액세스로 토큰이 안 나오는 경우, 요약할 회의 기록이 없는 경우">
  <defs>
    <marker id="nd10-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ ①~⑤ 모두 정상인데 안 된다면</text>
  <rect x="10" y="90" width="180" height="64" rx="8" class="sk-box-accent"/>
  <text x="100" y="118" text-anchor="middle" class="sk-label">네트워크 정상</text>
  <text x="100" y="138" text-anchor="middle" class="sk-sub">443 True · 프록시 OK</text>

  <path d="M192,110 L262,58" class="sk-line" marker-end="url(#nd10-m3)"/>
  <path d="M192,122 L262,122" class="sk-line" marker-end="url(#nd10-m3)"/>
  <path d="M192,134 L262,186" class="sk-line" marker-end="url(#nd10-m3)"/>

  <rect x="270" y="30" width="440" height="56" rx="8" class="sk-box"/>
  <text x="284" y="54" class="sk-label">라이선스 · 설정</text>
  <text x="284" y="74" class="sk-sub">경험은 라이선스·테넌트 설정에 따라 다름 · 연결된 경험 꺼짐 → 기능 안 보임</text>
  <rect x="270" y="94" width="440" height="56" rx="8" class="sk-box"/>
  <text x="284" y="118" class="sk-label">조건부 액세스 · 토큰</text>
  <text x="284" y="138" class="sk-sub">정책에 막혀 토큰이 안 나옴 → 로그인 로그의 조건부 액세스 탭</text>
  <rect x="270" y="158" width="440" height="56" rx="8" class="sk-box"/>
  <text x="284" y="182" class="sk-label">요약할 원본 데이터</text>
  <text x="284" y="202" class="sk-sub">회의 기록·녹음이 없으면 회의가 끝난 뒤 내용을 참고할 수 없음</text>
</svg>
<figcaption>네트워크 정상은 끝이 아니라 다음 칸으로 넘어가라는 신호다.</figcaption>
</figure>

### 세 가지를 차례로 본다

- **라이선스·설정**

  Copilot 경험은 사용자의 라이선스와 테넌트 설정에 따라 다르다. 옆자리 동료에게는 있는 기능이 나에게 없다면 라이선스부터 의심한다. 내용을 분석하는 연결된 경험(connected experiences)이 꺼져 있어도 Word·Excel·PowerPoint·Outlook·OneNote에서 Copilot 기능이 보이지 않는다(Day 9).

- **조건부 액세스·토큰**

  로그인 자체가 정책에 막히면 토큰이 나오지 않는다. 예를 들어 규정을 준수하는 장치에서만 접속하도록 정책이 걸려 있으면, 관리되지 않는 PC에서는 로그인이 중단된다. 로그인 로그의 **조건부 액세스** 탭에서 어떤 정책이 막았는지 보인다(Day 7).

- **요약할 원본이 없음**

  Teams 회의가 끝난 뒤 Copilot이 회의 내용을 참고하려면 **기록(transcription)이나 녹음**이 설정되어 있어야 한다. 기록이 없는 회의를 "요약해 줘"라고 하면 네트워크·인증·라이선스가 다 정상이어도 Copilot이 쓸 재료가 없다.

---

## 5. 오늘의 용어

| 약어·용어 | 풀네임 | 한 줄 뜻 |
|---|---|---|
| 서비스 상태 | Service health | Microsoft 365 서비스별 현재 상태·인시던트·권고를 보는 관리 센터 화면 |
| 메시지 센터 | Message center | 예정된 변경(Plan for change)과 공지를 보는 관리 센터 화면 |
| 인시던트 | Incident | 서비스나 주요 기능을 쓸 수 없는 심각한 문제 |
| 권고 | Advisory | 일부 사용자에게 영향이 있지만 서비스는 쓸 수 있는 문제 |
| CA | Conditional Access | 조건(사용자·장치·위치 등)에 따라 로그인을 허용·차단하는 Entra ID 정책 |
| WinHTTP | Windows HTTP Services | 시스템 서비스가 HTTP 요청에 쓰는 Windows API. `netsh winhttp`로 프록시를 본다 |

---

## 6. 스스로 점검

<details>
<summary>Q1. 부서 전체가 동시에 "Copilot이 안 돼요"라고 한다. 가장 먼저 무엇을 볼까?</summary>
<p>여러 사람이 동시에 겪는다면 개인 PC보다 공통 구간이다. 먼저 관리 센터 서비스 상태에서 알려진 장애가 있는지 보고, 없으면 그 부서가 공유하는 사내망·프록시·정책 쪽을 6단계 순서로 좁힌다.</p>
</details>

<details>
<summary>Q2. Resolve-DnsName은 성공하는데 Test-NetConnection -Port 443이 False다. 어느 칸의 문제일까?</summary>
<p>④ 443 칸이다. 이름은 풀렸지만 TCP 연결이 안 되는 것이므로 방화벽, 경로, VPN 설정을 의심한다.</p>
</details>

<details>
<summary>Q3. ①~⑤가 모두 정상이고 로그인도 성공했는데, Teams에서 "지난주 회의 요약해 줘"만 안 된다. 무엇을 확인할까?</summary>
<p>그 회의에 기록(transcription)이나 녹음이 있었는지, 그리고 사용자에게 해당 Copilot 기능이 라이선스로 할당되어 있는지 확인한다. 둘 다 네트워크 밖의 문제다.</p>
</details>

---

## 7. 10일을 마치며

Day 1에서 "Copilot이 안 돼요"를 들었을 때는 어디부터 봐야 할지 몰랐다. 지금은 순서가 있다.

| Day | 배운 것 | 진단에서 쓰는 곳 |
|---|---|---|
| 1·2 | 길 위의 장비, IP·DHCP·NAT | ① 연결·IP, ② 게이트웨이 |
| 3 | DNS | ③ 이름 풀이 |
| 4 | TCP·UDP와 포트 | ④ 443 |
| 5 | HTTP·HTTPS | ⑤ 암호화 연결·상태 코드 |
| 6 | API·JSON·Graph | Copilot이 자료를 찾는 통로 |
| 7 | Entra ID·토큰 | ⑥ 로그인·조건부 액세스 |
| 8 | 프록시·VPN | ⑤ 프록시, ④ 재택 경로 |
| 9 | Copilot 처리 과정 | ⑥ 라이선스·권한·데이터 |

새 명령을 더 외우는 것보다, **아래에서 위로 한 칸씩 확인하는 습관**이 이 시리즈에서 얻은 가장 큰 도구다.

---

## 같이 보기

- [Day 1 — 내 PC의 요청은 어떤 길로 클라우드까지 가나](/posts/network-basics-day01-path-to-cloud/)
- [Day 3 — 이름이 주소로 바뀌는 순간: DNS](/posts/network-basics-day03-dns/)
- [Day 4 — 몇 번 문으로 들어가나: TCP·UDP와 포트](/posts/network-basics-day04-tcp-udp-ports/)
- [Day 9 — Copilot에 질문 하나가 처리되는 길](/posts/network-basics-day09-copilot-request/)
- [네트워크 기초 EP.07 포트](/posts/network-ep07-port/)

---

## 참고

- [How to check Microsoft 365 service health — Microsoft Learn](https://learn.microsoft.com/microsoft-365/enterprise/view-service-health) (서비스 상태, 인시던트·권고, status.cloud.microsoft, 메시지 센터의 Plan for change)
- [Microsoft Copilot requirements — Microsoft Learn](https://learn.microsoft.com/copilot/microsoft-365/microsoft-365-copilot-requirements) (라이선스, `*.cloud.microsoft`, WSS, 연결 테스트, Teams 회의 기록·녹음)
- [Microsoft Copilot service plan diagnostic tool — Microsoft Learn](https://learn.microsoft.com/copilot/implement/copilot-service-diagnostic-tool) (`copilot missing` 진단)
- [Data, Privacy, and Security for Microsoft Copilot — Microsoft Learn](https://learn.microsoft.com/copilot/microsoft-365/microsoft-365-copilot-privacy) (연결된 경험과 Copilot 기능)
- [How to troubleshoot Microsoft Entra sign-in errors — Microsoft Learn](https://learn.microsoft.com/entra/identity/monitoring-health/howto-troubleshoot-sign-in-errors) (로그인 로그, mysignins)
- [Troubleshoot sign-in problems with Conditional Access — Microsoft Learn](https://learn.microsoft.com/entra/identity/conditional-access/troubleshoot-conditional-access)
- [Test-NetConnection — Microsoft Learn](https://learn.microsoft.com/powershell/module/nettcpip/test-netconnection)
- [Resolve-DnsName — Microsoft Learn](https://learn.microsoft.com/powershell/module/dnsclient/resolve-dnsname)
- [netsh winhttp — Microsoft Learn](https://learn.microsoft.com/windows-server/administration/windows-commands/netsh-winhttp)
- [ipconfig — Microsoft Learn](https://learn.microsoft.com/windows-server/administration/windows-commands/ipconfig)
