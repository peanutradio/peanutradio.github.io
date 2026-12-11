---
title: "네트워크 입문 Day 8 — 회사망에서 M365로: 프록시와 VPN"
date: 2026-12-11 18:00:00 +0900
categories: [Study Notes, 네트워크 입문]
tags: [networking, microsoft-365, hands-on]
description: 네트워크 입문 공부 노트 여덟째 날. 프록시가 하는 일과 Windows의 프록시 설정 두 군데, Microsoft 365 네트워크 연결 원칙(가까운 출구·헤어핀 피하기·검사 우회), 재택 VPN의 분할 터널을 그림으로 잡고 netsh·tracert·연결 테스트 도구로 확인한다.
---

[Day 7](/posts/network-basics-day07-entra-token/)까지 해서 요청 하나가 주소를 받고(DHCP), 이름을 찾고(DNS), 토큰을 들고 Microsoft 365에 닿는 과정을 봤다.
그런데 회사에서는 그 길 중간에 장비가 하나 더 끼어 있는 경우가 많다. **프록시**다. 재택이라면 **VPN**이 끼어든다.
"사무실에서는 멀쩡한데 재택에서 VPN만 켜면 Teams가 끊겨요"라는 문의의 답이 바로 이 둘에 있다.

오늘 Day 8의 결론은 두 줄이다.

- 프록시는 내 요청을 **대신 들고 나가 주는 중간 창구**다. Windows에는 프록시 설정이 **두 군데**(Windows 프록시 · WinHTTP) 있어서 둘 다 봐야 한다
- Microsoft 365는 **가까운 출구로, 돌아가지 않고(헤어핀 없이), 핵심 트래픽은 프록시·TLS 검사·VPN을 우회**하는 것이 Microsoft의 연결 원칙이다. 재택 VPN에서는 이것을 **분할 터널**로 푼다


---

## 영상으로 보기

이 글의 내용과 실습을 영상으로도 정리했다. (네트워크 실습 랩 Day 8)

{% include embed/youtube.html id='2g7eoo7qrec' %}

같은 주제의 쇼츠 2편은 이어서 이틀 동안 하나씩 공개된다.

---

## 1. 프록시 — 대신 나가 주는 창구

<figure class="sketch">
<svg viewBox="0 0 720 240" role="img" aria-label="프록시 — 사내 PC의 요청이 게이트웨이를 지나 프록시에 먼저 닿고, 프록시가 대신 인터넷으로 나가 Microsoft 365의 응답을 받아 온다. 프록시는 그 사이에 기록, 차단, 검사를 한다">
  <defs>
    <marker id="nd8-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="nd8-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 프록시가 끼어 있는 길</text>

  <rect x="4" y="30" width="430" height="120" rx="10" class="sk-box-muted"/>
  <text x="16" y="48" class="sk-sub">사내망</text>
  <rect x="16" y="62" width="120" height="58" rx="8" class="sk-box"/>
  <text x="76" y="86" text-anchor="middle" class="sk-label">내 PC</text>
  <text x="76" y="104" text-anchor="middle" class="sk-sub">192.168.10.57</text>
  <path d="M138,91 L162,91" class="sk-line" marker-end="url(#nd8-m1)"/>
  <rect x="166" y="62" width="110" height="58" rx="8" class="sk-box"/>
  <text x="221" y="86" text-anchor="middle" class="sk-label">게이트웨이</text>
  <text x="221" y="104" text-anchor="middle" class="sk-sub">192.168.10.1</text>
  <path d="M278,91 L302,91" class="sk-line" marker-end="url(#nd8-m1)"/>
  <rect x="306" y="62" width="120" height="58" rx="8" class="sk-box-accent"/>
  <text x="366" y="86" text-anchor="middle" class="sk-label">프록시</text>
  <text x="366" y="104" text-anchor="middle" class="sk-sub">proxy.contoso.com</text>
  <path d="M428,91 L472,91" class="sk-line-accent" marker-end="url(#nd8-a1)"/>
  <text x="450" y="80" text-anchor="middle" class="sk-sub">대신</text>
  <rect x="476" y="62" width="100" height="58" rx="8" class="sk-box"/>
  <text x="526" y="86" text-anchor="middle" class="sk-label">인터넷</text>
  <text x="526" y="104" text-anchor="middle" class="sk-sub">203.0.113.9</text>
  <path d="M578,91 L602,91" class="sk-line" marker-end="url(#nd8-m1)"/>
  <rect x="606" y="62" width="110" height="58" rx="8" class="sk-box"/>
  <text x="661" y="86" text-anchor="middle" class="sk-label">Microsoft 365</text>
  <text x="661" y="104" text-anchor="middle" class="sk-sub">198.51.100.20</text>

  <path d="M366,122 L366,164" class="sk-line" stroke-dasharray="4 4"/>
  <rect x="196" y="168" width="340" height="56" rx="8" class="sk-box"/>
  <text x="366" y="191" text-anchor="middle" class="sk-label">프록시가 그 사이에 하는 일</text>
  <text x="366" y="211" text-anchor="middle" class="sk-sub">접속 기록 · 위험 사이트 차단 · (설정에 따라) TLS 검사</text>
</svg>
<figcaption>회사가 프록시를 두는 이유는 관리와 보안이다. 대신 모든 요청이 이 한 지점을 지나간다.</figcaption>
</figure>

### Windows의 프록시 설정은 두 군데

| 어디 | 누가 쓰나 | 확인하는 곳 |
|---|---|---|
| Windows 프록시 (사용자 설정) | 브라우저와 대부분의 앱 | 설정 → 네트워크 및 인터넷 → 프록시 |
| WinHTTP 프록시 (시스템 설정) | Windows 업데이트 같은 서비스·백그라운드 작업 | `netsh winhttp show proxy` |

Microsoft 문서에도 WinHTTP의 프록시 설정은 Internet Explorer(지금의 Windows 프록시) 설정과 **별개**라고 적혀 있다. 그래서 "브라우저는 되는데 업데이트만 안 돼요" 같은 일이 생긴다.

Windows 프록시 화면에는 세 가지 방식이 있다.

- **자동으로 설정 검색**

  네트워크에서 프록시 설정 파일(PAC)의 위치를 스스로 찾는다. 이 방식을 WPAD라고 부른다.

- **설정 스크립트 사용**

  PAC 파일 주소를 직접 적는다. PAC는 "이 주소는 프록시로, 저 주소는 바로"를 정하는 규칙 파일이다. 회사는 이걸로 Microsoft 365 주소만 프록시를 건너뛰게 만들 수 있다.

- **수동 프록시 설정**

  `proxy.contoso.com:8080`처럼 프록시 주소와 포트를 직접 적는다.

---

## 2. Microsoft 365 연결 원칙 — 가까이, 돌아가지 않고, 검사 없이

Microsoft 365의 입구(서비스 프런트 도어)는 전 세계 수백 곳에 흩어져 있다. 데이터가 어느 나라에 저장돼 있든, 사용자는 **자기와 가장 가까운 입구**로 들어가는 게 빠르다. 그래서 Microsoft는 연결 원칙을 이렇게 정리한다.

1. **M365 트래픽을 구분한다** — Microsoft가 공개하는 주소 목록으로 일반 인터넷 트래픽과 나눈다
2. **가까운 곳에서 나간다 (Local Egress)** — 사용자 위치 가까이에서 인터넷으로 나가고, DNS 조회도 그 근처에서 한다
3. **헤어핀을 피한다** — 본사·보안 장비·다른 지점을 거쳐 돌아 나가지 않는다
4. **프록시·검사 장비 우회를 검토한다** — 프록시, TLS 검사, 패킷 검사를 M365 핵심 트래픽에는 걸지 않는다

<figure class="sketch">
<svg viewBox="0 0 720 260" role="img" aria-label="헤어핀과 로컬 이그레스 비교 — 위는 지사 PC의 요청이 멀리 있는 본사 프록시를 거쳐 먼 접속 지점으로 나가는 헤어핀, 아래는 지사 가까운 출구에서 바로 가까운 Microsoft 365 접속 지점으로 나가는 로컬 이그레스">
  <defs>
    <marker id="nd8-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="nd8-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 헤어핀 vs 가까운 출구</text>

  <text x="4" y="42" class="sk-sub">헤어핀 — 본사를 거쳐서 나감</text>
  <rect x="4" y="52" width="130" height="56" rx="8" class="sk-box"/>
  <text x="69" y="76" text-anchor="middle" class="sk-label">지사 · 재택 PC</text>
  <text x="69" y="94" text-anchor="middle" class="sk-sub">사용자 위치</text>
  <path d="M136,80 L256,80" class="sk-line" marker-end="url(#nd8-m2)"/>
  <text x="196" y="72" text-anchor="middle" class="sk-sub">먼 길 (WAN·VPN)</text>
  <rect x="260" y="52" width="170" height="56" rx="8" class="sk-box-muted"/>
  <text x="345" y="76" text-anchor="middle" class="sk-label">본사 프록시 · 검사</text>
  <text x="345" y="94" text-anchor="middle" class="sk-sub">여기서 대기 · 지연</text>
  <path d="M432,80 L566,80" class="sk-line" marker-end="url(#nd8-m2)"/>
  <rect x="570" y="52" width="146" height="56" rx="8" class="sk-box-muted"/>
  <text x="643" y="76" text-anchor="middle" class="sk-label">M365 접속 지점</text>
  <text x="643" y="94" text-anchor="middle" class="sk-sub">본사 근처 (나와는 멂)</text>

  <path d="M4,132 L716,132" class="sk-line" stroke-dasharray="3 5"/>

  <text x="4" y="160" class="sk-sub">로컬 이그레스 — 가까운 곳에서 바로 나감</text>
  <rect x="4" y="170" width="130" height="56" rx="8" class="sk-box"/>
  <text x="69" y="194" text-anchor="middle" class="sk-label">지사 · 재택 PC</text>
  <text x="69" y="212" text-anchor="middle" class="sk-sub">사용자 위치</text>
  <path d="M136,198 L256,198" class="sk-line-accent" marker-end="url(#nd8-a2)"/>
  <rect x="260" y="170" width="170" height="56" rx="8" class="sk-box-accent"/>
  <text x="345" y="194" text-anchor="middle" class="sk-label">가까운 출구</text>
  <text x="345" y="212" text-anchor="middle" class="sk-sub">지사 회선 · 집 인터넷</text>
  <path d="M432,198 L566,198" class="sk-line-accent" marker-end="url(#nd8-a2)"/>
  <rect x="570" y="170" width="146" height="56" rx="8" class="sk-box-accent"/>
  <text x="643" y="194" text-anchor="middle" class="sk-label">M365 접속 지점</text>
  <text x="643" y="212" text-anchor="middle" class="sk-sub">내 근처</text>
  <text x="360" y="252" text-anchor="middle" class="sk-sub">거리가 곧 지연이다. 실시간 통화는 이 차이를 바로 느낀다</text>
</svg>
<figcaption>헤어핀은 머리핀처럼 멀리 갔다가 꺾여 돌아 나오는 길이다.</figcaption>
</figure>

### M365 주소는 세 등급

Microsoft는 Microsoft 365 주소(엔드포인트)를 세 범주로 나눠 공개한다. 공식 문서 "Microsoft 365 URLs and IP address ranges"의 Category 열에서 볼 수 있다.

| 범주 | 성격 | 권장 처리 |
|---|---|---|
| **Optimize** | 가장 민감. Exchange Online, SharePoint, Teams 미디어 등. M365 트래픽 양의 약 70~80% | 직접 연결, 프록시·TLS 검사 우회, VPN 밖으로(분할 터널) |
| **Allow** | 덜 민감하지만 필요한 주소 | 직접 연결 권장, TLS 검사·프록시 인증은 피함 |
| **Default** | 일반 인터넷 트래픽처럼 다뤄도 되는 주소 | 기존 정책 그대로 |

Teams 통화·회의의 음성·영상·화면 공유는 **ID 11, Optimize (Required)** 이고 **UDP 3478, 3479, 3480, 3481** 번 포트를 쓴다. Day 4에서 본 UDP가 여기서 나온다. 주소 목록은 자주 바뀌어서, 관리자는 Microsoft 365 IP 주소·URL 웹 서비스로 최신 목록을 받아 장비에 반영한다.

---

## 3. 재택 VPN — 전체 터널 vs 분할 터널

<figure class="sketch">
<svg viewBox="0 0 720 270" role="img" aria-label="VPN 전체 터널과 분할 터널 — 전체 터널은 Teams를 포함한 모든 트래픽이 VPN을 타고 회사를 거쳐 Microsoft 365로 가고, 분할 터널은 Optimize 범주인 Teams, Exchange, SharePoint만 집 인터넷에서 바로 Microsoft 365로 가고 나머지는 VPN으로 회사에 간다">
  <defs>
    <marker id="nd8-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="nd8-a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 재택 VPN — 전체 터널 vs 분할 터널</text>

  <rect x="4" y="30" width="346" height="214" rx="10" class="sk-box-muted"/>
  <text x="18" y="50" class="sk-sub">전체 터널 — 모든 길이 회사로</text>
  <rect x="18" y="64" width="100" height="50" rx="8" class="sk-box"/>
  <text x="68" y="94" text-anchor="middle" class="sk-label">재택 PC</text>
  <path d="M120,89 L222,89" class="sk-line" stroke-dasharray="6 4" marker-end="url(#nd8-m3)"/>
  <text x="170" y="80" text-anchor="middle" class="sk-sub">VPN 터널</text>
  <rect x="226" y="64" width="110" height="50" rx="8" class="sk-box"/>
  <text x="281" y="86" text-anchor="middle" class="sk-label">회사</text>
  <text x="281" y="104" text-anchor="middle" class="sk-sub">10.30.0.1 · 검사</text>
  <path d="M281,116 L281,160" class="sk-line" marker-end="url(#nd8-m3)"/>
  <rect x="206" y="164" width="150" height="50" rx="8" class="sk-box"/>
  <text x="281" y="186" text-anchor="middle" class="sk-label">Microsoft 365</text>
  <text x="281" y="204" text-anchor="middle" class="sk-sub">회사 출구 기준 접속 지점</text>
  <text x="18" y="160" class="sk-label">Teams 통화도</text>
  <text x="18" y="180" class="sk-label">회사를 거침</text>
  <text x="18" y="204" class="sk-sub">→ 헤어핀 · 지연 · 끊김</text>

  <rect x="370" y="30" width="346" height="214" rx="10" class="sk-box-accent"/>
  <text x="384" y="50" class="sk-sub">분할 터널 (Split Tunnel) — M365 핵심만 바로</text>
  <rect x="384" y="64" width="100" height="50" rx="8" class="sk-box"/>
  <text x="434" y="94" text-anchor="middle" class="sk-label">재택 PC</text>
  <path d="M486,89 L588,89" class="sk-line" stroke-dasharray="6 4" marker-end="url(#nd8-m3)"/>
  <text x="537" y="80" text-anchor="middle" class="sk-sub">VPN 터널</text>
  <rect x="592" y="64" width="110" height="50" rx="8" class="sk-box"/>
  <text x="647" y="86" text-anchor="middle" class="sk-label">회사</text>
  <text x="647" y="104" text-anchor="middle" class="sk-sub">사내 시스템 · 나머지</text>
  <path d="M434,116 L434,160" class="sk-line-accent" marker-end="url(#nd8-a3)"/>
  <text x="444" y="144" class="sk-sub">집 인터넷으로 바로</text>
  <rect x="384" y="164" width="200" height="50" rx="8" class="sk-box-accent"/>
  <text x="484" y="186" text-anchor="middle" class="sk-label">Microsoft 365 (Optimize)</text>
  <text x="484" y="204" text-anchor="middle" class="sk-sub">Teams · Exchange · SharePoint</text>
  <text x="543" y="234" text-anchor="middle" class="sk-sub">가까운 접속 지점으로 직행</text>
  <text x="360" y="264" text-anchor="middle" class="sk-sub">분할 터널은 VPN 제품 설정으로 만든다 — 사용자가 직접 바꾸는 것이 아니다</text>
</svg>
<figcaption>분할 터널이어도 사내 시스템과 나머지 인터넷은 여전히 VPN을 탄다.</figcaption>
</figure>

Microsoft는 재택 사용자의 **Teams, SharePoint, Exchange Online(Optimize 범주)** 트래픽을 VPN 분할 터널로 보내라고 권장한다. Teams 네트워크 준비 문서는 VPN을 우회해야 하는 이유를 이렇게 든다.

- VPN은 보통 실시간 음성·영상을 염두에 두고 설계되지 않았다
- 일부 VPN은 Teams에 필요한 UDP를 지원하지 않는다
- 이미 암호화된 미디어 위에 암호화가 한 겹 더 붙는다
- VPN 장비를 거치는 헤어핀 때문에, 사용자와 먼 접속 지점으로 연결될 수 있다

---

## 4. 오늘의 용어

| 약어 | 풀네임 | 한 줄 뜻 |
|---|---|---|
| Proxy | Proxy server | 요청을 대신 들고 나가는 중간 서버 |
| PAC | Proxy Auto-Configuration | 주소마다 프록시를 쓸지 정하는 규칙 파일 |
| WPAD | Web Proxy Auto-Discovery | PAC 파일 위치를 자동으로 찾는 방식 |
| WinHTTP | Windows HTTP Services | Windows 서비스가 쓰는 HTTP 통신 구성 요소 (프록시 설정 별도) |
| TLS 검사 | TLS Inspection (SSL Inspection) | 프록시가 암호화된 통로를 풀어 내용을 검사하는 것 |
| Local Egress | — | 사용자 가까운 곳에서 인터넷으로 나가기 |
| VPN | Virtual Private Network | 인터넷 위에 회사까지 이어지는 암호화 터널 |
| Split Tunnel | — | 일부 트래픽은 VPN 밖으로 바로 보내는 구성 |

---

## 5. 실습 — 내 PC의 프록시와 M365까지의 길 확인하기

### 실습 1. WinHTTP 프록시 확인

```powershell
netsh winhttp show proxy
```

```text
현재 WinHTTP 프록시 설정:

    직접 액세스(프록시 서버 없음).
```

- **직접 액세스** = 서비스용(WinHTTP) 프록시가 없다. 서비스는 바로 인터넷으로 나간다
- 회사 PC라면 여기에 프록시 서버 주소와 바이패스(건너뛸 주소) 목록이 대신 찍혀 있을 수 있다

> 최신 Windows 문서에서는 `show proxy`를 지원 중단(deprecated)으로 표시하고 `netsh winhttp show advproxy`를 권한다. 내 PC에서 두 명령의 결과가 다르면 둘 다 기록해 둔다. 설정을 바꾸는 `set`·`reset` 명령은 관리자 영역이니 실습에서는 보기만 한다.
{: .prompt-info }

### 실습 2. Windows 프록시 화면 확인

**설정 → 네트워크 및 인터넷 → 프록시**를 열고 세 가지를 기록한다.

1. **자동으로 설정 검색** — 켬/끔
2. **설정 스크립트 사용** — 켜져 있다면 스크립트(PAC) 주소
3. **수동 프록시 설정** — 켜져 있다면 `주소:포트`

실습 1(WinHTTP)과 실습 2(Windows 프록시)는 서로 다른 설정이라, 결과가 달라도 이상한 게 아니다.

### 실습 3. Teams 미디어 주소까지 길 따라가기 (재택 + VPN 켠 상태)

```powershell
tracert -d worldaz.tr.teams.microsoft.com
```

분할 터널이 잘 동작할 때의 예:

```text
  1     2 ms     1 ms     2 ms  192.168.10.1
  2     9 ms     8 ms     9 ms  203.0.113.1
  3    11 ms    10 ms    12 ms  198.51.100.20

추적을 완료했습니다.
```

전체 터널일 때의 예:

```text
  1    38 ms    37 ms    39 ms  10.30.0.1
  2    41 ms    40 ms    42 ms  203.0.113.9
  3    52 ms    51 ms    53 ms  198.51.100.20
```

- **1번 줄이 집 공유기 주소** = Teams 트래픽이 VPN 밖으로 바로 나간다 (분할 터널)
- **1번 줄이 `10.30`처럼 회사 안쪽 주소** = VPN 터널을 타고 회사로 갔다가 나간다 (전체 터널 · 헤어핀)
- 중간에 `*`가 찍혀도 다음 줄이 이어지면 괜찮다 (Day 1 참고). 주소·지연 값은 모두 설명용 예시다

### 실습 4. Microsoft 365 네트워크 연결 테스트

1. 브라우저로 `https://connectivity.m365.cloud.microsoft`를 연다 (예전 주소 `connectivity.office.com`으로 안내된 문서도 있다)
2. 위치를 허용하거나 도시를 입력하고 **테스트 실행**
3. 브라우저 테스트가 끝나면 고급 테스트 프로그램(exe)을 내려받아 실행한다. 프록시·VPN·Teams 항목은 이 프로그램이 채운다
4. 세부 정보 탭에서 아래 항목을 읽는다

| 항목 | 이렇게 보이면 양호 |
|---|---|
| 네트워크 출구 위치 · 거리 | 내 위치와 가깝다. 800km(500마일)를 넘으면 경고 |
| 프록시 서버 정보 | Optimize 트래픽에 프록시가 없거나, 있어도 가깝다 |
| VPN · VPN 분할 터널 | VPN이 없거나, Optimize 경로가 VPN 밖으로 빠져 있다 |
| Teams 미디어 연결 (UDP) | 연결됨. 패킷 손실 1% 미만, 지연 100ms 미만, 지터 30ms 미만 |

같은 테스트를 **VPN 켜고 / 끄고**, 또는 **사내망 / 휴대폰 핫스팟**에서 한 번씩 돌려 표로 비교하면, 그 차이가 곧 회사망 구성의 영향이다.

---

## 6. 흔한 실수 — "M365도 TLS 검사하면 더 안전하겠지?"

보안을 위해 모든 HTTPS 트래픽을 프록시에서 풀어 검사(TLS 검사)하는 회사가 많다. 하지만 Microsoft는 **Optimize와 Allow 범주에는 TLS 검사와 프록시 인증을 하지 말라**고 안내한다. 지연이 커지고, 연결 오류와 인증서 오류의 원인이 된다.
연결 테스트 도구도 Optimize·Allow 주소에서 Microsoft 인증서가 아닌 다른 인증서가 보이면 "중간 장비가 가로채고 있다"고 경고한다.

> M365 트래픽의 보안은 네트워크 검사 대신 **MFA, 조건부 액세스(Day 7), 데이터 손실 방지(DLP)** 같은 서비스 쪽 기능으로 채우는 것이 Microsoft의 권장 방향이다.
{: .prompt-tip }

---

## 7. 스스로 점검

<details>
<summary>Q1. 브라우저로는 인터넷이 잘 되는데 Windows 업데이트만 실패한다. 프록시 쪽에서 무엇을 먼저 볼까?</summary>
<p>WinHTTP 프록시(<code>netsh winhttp show proxy</code>)다. 브라우저는 Windows 프록시 설정을, 업데이트 같은 서비스는 WinHTTP 설정을 쓰기 때문에 둘이 다를 수 있다.</p>
</details>

<details>
<summary>Q2. Teams 미디어(UDP 3478~3481)는 Optimize · Allow · Default 중 어디에 속할까?</summary>
<p>Optimize(ID 11, Required)다. 그래서 프록시·TLS 검사를 거치지 않고, 재택에서는 VPN 분할 터널로 바로 보내는 것이 권장이다.</p>
</details>

<details>
<summary>Q3. 재택 사용자가 전체 터널 VPN을 쓰면 Teams 통화 품질이 왜 나빠질 수 있을까?</summary>
<p>통화 데이터가 VPN 터널을 타고 회사로 갔다가 회사 출구로 나가는 헤어핀이 생기기 때문이다. 거리와 검사 대기만큼 지연이 늘고, VPN이 UDP를 잘 다루지 못하면 끊김까지 생긴다.</p>
</details>

다음 Day 9에서는 Copilot에 질문 하나를 던졌을 때, 그 요청이 어떤 단계를 거쳐 처리되는지 따라가 본다.

---

## 같이 보기

- [Day 7 — 들어갈 자격: Entra ID 로그인과 토큰](/posts/network-basics-day07-entra-token/)
- [네트워크 기초 EP.06 라우터](/posts/network-ep06-router/)
- [네트워크 기초 EP.08 TCP와 UDP](/posts/network-ep08-tcp-udp/)
- [네트워크 기초 EP.11 HTTPS](/posts/network-ep11-https/)

---

## 참고

- [Microsoft 365 network connectivity principles — Microsoft Learn](https://learn.microsoft.com/microsoft-365/enterprise/microsoft-365-network-connectivity-principles) (로컬 이그레스, 헤어핀, 프록시·검사 우회, 분산 프런트 도어)
- [Microsoft 365 URLs and IP address ranges — Microsoft Learn](https://learn.microsoft.com/microsoft-365/enterprise/urls-and-ip-address-ranges) (Teams ID 11 OptimizeRequired, UDP 3478~3481)
- [Microsoft 365 IP Address and URL web service — Microsoft Learn](https://learn.microsoft.com/microsoft-365/enterprise/microsoft-365-ip-web-service) (Optimize·Allow·Default 범주)
- [Managing Microsoft 365 endpoints — Microsoft Learn](https://learn.microsoft.com/microsoft-365/enterprise/managing-office-365-endpoints) (PAC 파일, Optimize·Allow에 TLS 검사·프록시 인증 피하기)
- [Overview: VPN split tunneling for Microsoft 365 — Microsoft Learn](https://learn.microsoft.com/microsoft-365/enterprise/microsoft-365-vpn-split-tunnel) · [Implementing VPN split tunneling](https://learn.microsoft.com/microsoft-365/enterprise/microsoft-365-vpn-implement-split-tunnel) (Optimize 약 70~80%)
- [Securing Teams media traffic for VPN split tunneling — Microsoft Learn](https://learn.microsoft.com/microsoft-365/enterprise/microsoft-365-vpn-securing-teams) (tracert로 경로 확인)
- [Prepare your organization's network for Microsoft Teams — Microsoft Learn](https://learn.microsoft.com/microsoftteams/prepare-network) (VPN을 우회해야 하는 이유)
- [Microsoft 365 network connectivity test tool — Microsoft Learn](https://learn.microsoft.com/microsoft-365/enterprise/office-365-network-mac-perf-onboarding-tool) (800km 기준, 프록시·VPN·Teams 항목과 기준값)
- [netsh winhttp — Microsoft Learn](https://learn.microsoft.com/windows-server/administration/windows-commands/netsh-winhttp) · [Netsh.exe commands (WinHTTP)](https://learn.microsoft.com/windows/win32/winhttp/netsh-exe-commands) (show proxy · show advproxy)
- [ProxyCfg.exe proxy configuration tool — Microsoft Learn](https://learn.microsoft.com/windows/win32/winhttp/proxycfg-exe--a-proxy-configuration-tool) (WinHTTP 프록시는 IE 프록시 설정과 별개)
