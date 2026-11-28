---
title: "네트워크 입문 Day 3 — 이름이 주소로 바뀌는 순간: DNS"
date: 2026-11-29 08:10:00 +0900
categories: [Study Notes, 네트워크 입문]
tags: [networking, microsoft-365, hands-on]
description: 네트워크 입문 공부 노트 셋째 날. learn.microsoft.com 같은 이름이 IP 주소로 바뀌는 순서(캐시 → hosts → DNS 서버), A·AAAA·CNAME 레코드, M365 주소의 CNAME 사슬을 그림으로 잡고 Resolve-DnsName·nslookup·DNS 캐시 명령으로 확인한다.
---

[Day 2](/posts/network-basics-day02-dhcp-nat/)에서 DHCP가 IP 주소와 함께 **DNS 서버 주소**(`192.168.10.1`)도 나눠 준다는 걸 봤다.
그런데 브라우저 주소창에는 IP를 넣지 않는다. `learn.microsoft.com`처럼 이름을 넣는다.
그럼 이 이름은 언제, 누가 IP 주소로 바꿔 줄까? "사이트가 나만 안 열려요" 같은 문의가 이 단계에서 꽤 자주 생긴다.

오늘 Day 3의 결론은 두 줄이다.

- PC는 이름을 받으면 **내 PC 캐시(hosts 파일 내용 포함) → DNS 서버** 순서로 찾는다. DNS 서버가 모르면 루트부터 차례로 **대신 물어서** 답을 가져오고, PC는 그 답을 **TTL 동안 기억**한다
- 답의 한 줄은 레코드다. **A = IPv4, AAAA = IPv6, CNAME = 다른 이름(별명)**. M365 주소 중에는 CNAME을 여러 번 거쳐 IP에 닿는 것이 있고, 그 중간 이름과 IP는 바뀔 수 있다


---

## 영상으로 보기

이 글의 내용과 실습을 영상으로도 정리했다. (네트워크 실습 랩 Day 3)

{% include embed/youtube.html id='w_F1iA677l0' %}

같은 주제의 쇼츠 2편은 이어서 이틀 동안 하나씩 공개된다.

---

## 1. 이름 하나를 묻는 순서 — 캐시, hosts, DNS 서버

DNS(Domain Name System)는 사람이 기억하기 쉬운 이름을 컴퓨터가 쓰는 IP 주소로 바꿔 주는 체계다.
Windows에서는 DNS Client 서비스가 이 일을 맡는다. 순서는 이렇다.

<figure class="sketch">
<svg viewBox="0 0 720 300" role="img" aria-label="DNS 조회 순서 — 내 PC가 캐시를 먼저 보고, 없으면 DNS 서버에 묻는다. DNS 서버는 루트 서버, .com 서버, 권한 서버에 차례로 물어 답을 받아 PC에 돌려준다">
  <defs>
    <marker id="nd3-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="nd3-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 이름 하나를 묻는 순서</text>

  <rect x="10" y="108" width="160" height="72" rx="8" class="sk-box"/>
  <text x="90" y="136" text-anchor="middle" class="sk-label">내 PC</text>
  <text x="90" y="158" text-anchor="middle" class="sk-sub">먼저 캐시·hosts 확인</text>

  <rect x="262" y="108" width="170" height="72" rx="8" class="sk-box-accent"/>
  <text x="347" y="136" text-anchor="middle" class="sk-label">DNS 서버</text>
  <text x="347" y="158" text-anchor="middle" class="sk-sub">192.168.10.1</text>

  <path d="M172,130 L256,130" class="sk-line" marker-end="url(#nd3-m1)"/>
  <text x="214" y="122" text-anchor="middle" class="sk-sub">① 질문</text>
  <path d="M258,160 L176,160" class="sk-line-accent" marker-end="url(#nd3-a1)"/>
  <text x="216" y="196" text-anchor="middle" class="sk-sub">⑤ 답 + TTL</text>

  <rect x="540" y="34" width="176" height="56" rx="8" class="sk-box"/>
  <text x="628" y="58" text-anchor="middle" class="sk-label">루트 서버 ( . )</text>
  <text x="628" y="78" text-anchor="middle" class="sk-sub">".com은 저기"</text>
  <rect x="540" y="120" width="176" height="56" rx="8" class="sk-box"/>
  <text x="628" y="144" text-anchor="middle" class="sk-label">.com 서버</text>
  <text x="628" y="164" text-anchor="middle" class="sk-sub">"microsoft.com은 저기"</text>
  <rect x="540" y="206" width="176" height="56" rx="8" class="sk-box-accent"/>
  <text x="628" y="230" text-anchor="middle" class="sk-label">권한 서버</text>
  <text x="628" y="250" text-anchor="middle" class="sk-sub">그 이름 담당 · 진짜 답</text>

  <path d="M434,122 L534,66" class="sk-line" marker-end="url(#nd3-m1)"/>
  <text x="474" y="84" text-anchor="middle" class="sk-sub">②</text>
  <path d="M434,144 L534,148" class="sk-line" marker-end="url(#nd3-m1)"/>
  <text x="484" y="138" text-anchor="middle" class="sk-sub">③</text>
  <path d="M434,166 L534,230" class="sk-line" marker-end="url(#nd3-m1)"/>
  <text x="474" y="214" text-anchor="middle" class="sk-sub">④</text>

  <text x="360" y="290" text-anchor="middle" class="sk-sub">②~④는 DNS 서버가 대신 묻는 과정(재귀 질의) · PC 캐시에 답이 있으면 ①에서 끝난다</text>
</svg>
<figcaption>PC는 한 번 묻고, 여러 번 묻는 수고는 DNS 서버가 맡는다.</figcaption>
</figure>

### 기억할 세 가지

- **캐시와 TTL**

  받은 답에는 TTL(Time To Live, 초 단위)이 붙어 온다. PC는 그 시간 동안 답을 캐시에 기억하고, 같은 이름은 서버에 다시 묻지 않는다. "이름이 존재하지 않음" 같은 실패 답도 캐시에 남는다.

- **hosts 파일**

  `C:\Windows\System32\drivers\etc\hosts`에 `IP 이름`을 적어 두면 DNS 서버보다 먼저 쓰인다. 이 내용은 DNS Client 서비스가 시작될 때 캐시에 미리 올라간다. 테스트용으로 적어 둔 줄을 잊고 남겨 두면, 나만 엉뚱한 곳으로 가는 원인이 된다.

- **권한 있는 답 vs 권한 없는 답**

  그 이름을 직접 맡은 서버(권한 서버)가 준 답이 "권한 있는 답"이다. 중간 DNS 서버가 기억해 둔 답을 돌려주면 `nslookup`에 **권한 없는 응답**이라고 나오는데, 오류가 아니다.

> "사이트가 나만 안 열려요"라면 서버 고장부터 의심하지 말고 **이름이 지금 어떤 IP로 바뀌는지**부터 본다. `Resolve-DnsName`으로 답을 확인하고, 옛 주소면 캐시를 비운다.
{: .prompt-tip }

---

## 2. 레코드 종류와 M365의 CNAME 사슬

DNS 서버가 돌려주는 답의 한 줄을 **레코드(resource record)**라고 한다. 오늘은 세 가지만 잡는다.

| 레코드 | 하는 일 | 예시(설명용) |
|---|---|---|
| A | 이름 → IPv4 주소 | `www.example.com` → `198.51.100.20` |
| AAAA | 이름 → IPv6 주소 | 콜론(`:`)이 들어간 긴 주소 |
| CNAME | 이름 → **다른 이름**(별명) | `learn.microsoft.com` → `edge.example.com` |

CNAME은 IP를 주지 않는다. 별명을 따라가다 보면 결국 끝에서 A나 AAAA 레코드가 나와야 IP를 얻는다.

<figure class="sketch">
<svg viewBox="0 0 720 220" role="img" aria-label="CNAME 사슬 — outlook.office.com을 물으면 별명 1, 별명 2를 거쳐 마지막 A 레코드에서 IP 주소가 나온다">
  <defs>
    <marker id="nd3-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="nd3-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② M365 이름은 별명을 거쳐 IP로</text>

  <rect x="4" y="60" width="150" height="64" rx="8" class="sk-box"/>
  <text x="79" y="88" text-anchor="middle" class="sk-label">outlook.office.com</text>
  <text x="79" y="108" text-anchor="middle" class="sk-sub">사용자가 쓰는 이름</text>
  <rect x="194" y="60" width="140" height="64" rx="8" class="sk-box-muted"/>
  <text x="264" y="88" text-anchor="middle" class="sk-label">별명 ①</text>
  <text x="264" y="108" text-anchor="middle" class="sk-sub">중간 이름</text>
  <rect x="374" y="60" width="140" height="64" rx="8" class="sk-box-muted"/>
  <text x="444" y="88" text-anchor="middle" class="sk-label">별명 ②</text>
  <text x="444" y="108" text-anchor="middle" class="sk-sub">중간 이름</text>
  <rect x="554" y="60" width="162" height="64" rx="8" class="sk-box-accent"/>
  <text x="635" y="88" text-anchor="middle" class="sk-label">IP 주소</text>
  <text x="635" y="108" text-anchor="middle" class="sk-sub">198.51.100.20</text>

  <path d="M156,92 L188,92" class="sk-line" marker-end="url(#nd3-m2)"/>
  <text x="174" y="80" text-anchor="middle" class="sk-sub">CNAME</text>
  <path d="M336,92 L368,92" class="sk-line" marker-end="url(#nd3-m2)"/>
  <text x="354" y="80" text-anchor="middle" class="sk-sub">CNAME</text>
  <path d="M516,92 L548,92" class="sk-line-accent" marker-end="url(#nd3-a2)"/>
  <text x="534" y="80" text-anchor="middle" class="sk-sub">A</text>

  <path d="M194,140 L514,140" class="sk-line" stroke-dasharray="4 4"/>
  <text x="354" y="162" text-anchor="middle" class="sk-sub">중간 이름은 공개 목록에 없고 언제든 바뀔 수 있다</text>
  <text x="635" y="162" text-anchor="middle" class="sk-sub">가까운·여유 있는 서버</text>
  <text x="360" y="204" text-anchor="middle" class="sk-sub">별명 이름·IP는 설명용 예시 값이다</text>
</svg>
<figcaption>사슬은 부하 분산, CDN, 장애 대응에 쓰인다. 그래서 IP를 외워 두면 안 된다.</figcaption>
</figure>

### 같이 알아 둘 것

- **M365는 이름(도메인) 기준으로 허용한다**

  Microsoft 365 문서는 중간 CNAME 레코드를 공개하지 않고, 언제든 바뀔 수 있다고 적어 둔다. 방화벽·프록시 허용 목록은 중간 이름이나 그때 받은 IP가 아니라, Microsoft가 공개한 도메인·IP 목록(엔드포인트 목록)을 기준으로 잡는다.

- **DNS 서버가 출구와 가까워야 하는 이유**

  M365는 DNS 답을 받은 위치를 보고 가까운 입구(front door)로 사용자를 보낸다. 재택인데 DNS만 멀리 있는 본사 서버를 쓰면, 엉뚱하게 먼 입구로 연결될 수 있다.

- **없는 이름을 물으면**

  `Resolve-DnsName nosuch.example.com`처럼 없는 이름을 물으면 빨간 글씨로 "DNS 이름이 존재하지 않습니다"가 나온다(NXDOMAIN). 사용자가 주소를 잘못 입력했을 때 보는 증상이다.

---

## 3. 오늘의 용어

| 약어 | 풀네임 | 한 줄 뜻 |
|---|---|---|
| DNS | Domain Name System | 이름을 IP 주소로 바꿔 주는 체계 |
| FQDN | Fully Qualified Domain Name | `learn.microsoft.com`처럼 끝까지 다 쓴 이름 |
| TTL | Time To Live | 답을 캐시에 기억하는 시간(초) |
| A / AAAA | Address / IPv6 Address | 이름 → IPv4 / IPv6 주소 |
| CNAME | Canonical Name | 이름 → 다른 이름(별명) |
| NXDOMAIN | Non-Existent Domain | 그런 이름은 없다는 답 |

---

## 4. 실습 — 이름이 어떤 IP로 바뀌는지 확인하기

<figure class="sketch">
<svg viewBox="0 0 720 210" role="img" aria-label="실습 명령이 보는 곳 — displaydns와 Get-DnsClientCache, flushdns는 내 PC 캐시, nslookup은 DNS 서버에 바로 묻고, Resolve-DnsName은 브라우저와 같은 순서로 캐시와 hosts를 거쳐 DNS 서버에 묻는다">
  <defs>
    <marker id="nd3-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 명령마다 보는 곳</text>
  <rect x="10" y="40" width="190" height="60" rx="8" class="sk-box"/>
  <text x="105" y="66" text-anchor="middle" class="sk-label">내 PC 캐시</text>
  <text x="105" y="86" text-anchor="middle" class="sk-sub">기억한 답 + hosts</text>
  <path d="M202,70 L266,70" class="sk-line" marker-end="url(#nd3-m3)"/>
  <rect x="272" y="40" width="190" height="60" rx="8" class="sk-box-accent"/>
  <text x="367" y="66" text-anchor="middle" class="sk-label">DNS 서버</text>
  <text x="367" y="86" text-anchor="middle" class="sk-sub">192.168.10.1</text>
  <path d="M464,70 L528,70" class="sk-line" marker-end="url(#nd3-m3)"/>
  <rect x="534" y="40" width="180" height="60" rx="8" class="sk-box"/>
  <text x="624" y="66" text-anchor="middle" class="sk-label">루트·권한 서버</text>
  <text x="624" y="86" text-anchor="middle" class="sk-sub">인터넷 쪽</text>
  <text x="105" y="128" text-anchor="middle" class="sk-sub">ipconfig /displaydns</text>
  <text x="105" y="146" text-anchor="middle" class="sk-sub">Get-DnsClientCache</text>
  <text x="105" y="164" text-anchor="middle" class="sk-sub">/flushdns · Clear-DnsClientCache</text>
  <text x="367" y="128" text-anchor="middle" class="sk-sub">nslookup</text>
  <text x="367" y="146" text-anchor="middle" class="sk-sub">(캐시·hosts 건너뛰고 바로)</text>
  <path d="M20,182 L454,182" class="sk-line-accent"/>
  <text x="237" y="200" text-anchor="middle" class="sk-sub">Resolve-DnsName — 브라우저와 같은 순서로 캐시 → hosts → 서버</text>
</svg>
</figure>

### 실습 1. 이름으로 IP 찾기 (Resolve-DnsName)

```powershell
Resolve-DnsName learn.microsoft.com
```

```text
Name                           Type   TTL   Section    NameHost
----                           ----   ---   -------    --------
learn.microsoft.com            CNAME  3600  Answer     edge.example.com

Name       : edge.example.com
QueryType  : A
TTL        : 60
Section    : Answer
IP4Address : 198.51.100.20
```

- **Type CNAME** = `learn.microsoft.com`은 다른 이름의 별명이다
- **QueryType A · IP4Address** = 사슬 끝에서 찾은 최종 IPv4 주소
- **TTL** = 이 답을 기억할 초. 실제 값과 중간 이름은 PC·시간마다 다르게 나온다

특정 레코드만 보고 싶으면 `-Type`을 붙인다. 예: `Resolve-DnsName www.example.com -Type AAAA`

### 실습 2. 서버에게 직접 묻기 (nslookup)

```powershell
nslookup www.example.com
```

```text
서버:    UnKnown
Address:  192.168.10.1

권한 없는 응답:
이름:    www.example.com
Address:  198.51.100.20
```

- 위쪽 `Address`는 **물어본 DNS 서버**, 아래쪽 `Address`가 **답**이다
- **권한 없는 응답** = 담당 서버가 아니라 중간 서버의 기억에서 온 답. 정상이다
- 서버 이름이 `UnKnown`인 건 DNS 서버 주소를 이름으로 거꾸로 찾는 기록(PTR)이 없어서다. 조회 결과와는 상관없다

> `nslookup`은 Windows의 이름 확인 과정을 쓰지 않고 DNS 서버에 바로 묻는다. 그래서 **PC 캐시와 hosts 파일을 건너뛴다**. 브라우저가 실제로 받는 답과 비교하려면 `Resolve-DnsName`을 쓴다.
{: .prompt-info }

### 실습 3. PC가 기억한 답 보기 (ipconfig /displaydns)

```powershell
ipconfig /displaydns
```

```text
Windows IP 구성

    www.example.com
    ----------------------------------------
    데이터 이름 . . . . . : www.example.com
    데이터 유형 . . . . . : 1
    TTL(Time To Live) . : 287
    데이터 길이 . . . . . : 4
    섹션 . . . . . . . : 응답
    A(호스트) 레코드 . . : 198.51.100.20
```

- **데이터 유형** 숫자: `1` = A, `5` = CNAME, `28` = AAAA
- **TTL** = 남은 초. 0이 되면 다음 요청 때 서버에 다시 묻는다

### 실습 4. PowerShell로 캐시를 표로 보기 (Get-DnsClientCache)

```powershell
Get-DnsClientCache | Select Entry, Type, TimeToLive, Data
```

```text
Entry               Type TimeToLive Data
-----               ---- ---------- ----
www.example.com        1        280 198.51.100.20
learn.microsoft.com    5       3395 edge.example.com
edge.example.com       1         52 198.51.100.20
```

`displaydns`와 같은 내용이다. `Select`로 칸을 고르면 유형이 숫자로 보인다(1 = A, 5 = CNAME). CNAME 줄 다음에 그 별명이 가리키는 이름의 A 줄이 따로 있다.

### 실습 5. 캐시 비우기 (ipconfig /flushdns · Clear-DnsClientCache)

```powershell
ipconfig /flushdns
```

```text
Windows IP 구성

DNS 확인자 캐시를 플러시했습니다.
```

PowerShell 명령 `Clear-DnsClientCache`도 같은 일을 한다(출력 없음). 비운 뒤 `Get-DnsClientCache`를 다시 치면 목록이 거의 비어 있다.
비운 직후 사이트를 다시 열면 PC가 DNS 서버에 새로 묻는다.

> 권한 오류가 나면 PowerShell을 **관리자 권한**으로 다시 연다. 캐시를 비워도 PC 쪽 기억만 지워진다. 중간 DNS 서버가 옛 답을 들고 있으면 그 TTL이 끝날 때까지는 같은 답이 올 수 있다.
{: .prompt-warning }

---

## 5. 스스로 점검

<details>
<summary>Q1. "사이트가 나만 안 열려요" — DNS 쪽에서 확인할 순서는?</summary>
<p><code>Resolve-DnsName 이름</code>으로 지금 받는 IP 확인 → 옛 주소면 <code>ipconfig /flushdns</code> → 다시 확인. <code>nslookup</code>만 맞게 나오면 hosts 파일에 남은 줄이 있는지 본다.</p>
</details>

<details>
<summary>Q2. TTL이 3600이면 어떤 의미일까?</summary>
<p>이 답을 3600초(1시간) 동안 캐시에 기억한다는 뜻이다. 그동안 같은 이름은 서버에 다시 묻지 않는다.</p>
</details>

<details>
<summary>Q3. DNS 레코드를 바꿨는데 일부 사용자만 예전 서버로 간다면 왜일까?</summary>
<p>그 사용자의 PC나 중간 DNS 서버가 바꾸기 전 답을 TTL 동안 기억하고 있어서다. TTL이 지나거나 캐시를 비우면 새 답을 받는다.</p>
</details>

다음 Day 4에서는 IP 주소 뒤에 붙는 문 번호, 포트와 TCP·UDP를 정리한다.

---

## 같이 보기

- [Day 2 — IP는 어떻게 받아 올까: DHCP와 NAT](/posts/network-basics-day02-dhcp-nat/)
- [Day 1 — 내 PC의 요청은 어떤 길로 클라우드까지 가나](/posts/network-basics-day01-path-to-cloud/)
- [네트워크 기초 EP.04 DNS](/posts/network-ep04-dns/)

---

## 참고

- [DNS queries and lookups — Microsoft Learn](https://learn.microsoft.com/windows-server/networking/dns/queries-lookups) (캐시·hosts 미리 올림, TTL, 재귀·루트 힌트)
- [Troubleshoot DNS client name resolution issues — Microsoft Learn](https://learn.microsoft.com/troubleshoot/windows-client/networking/troubleshoot-dns-client-resolution-issues) (캐시 → hosts → DNS 서버 순서, hosts 경로)
- [Troubleshooting DNS clients — Microsoft Learn](https://learn.microsoft.com/windows-server/networking/dns/troubleshoot/troubleshoot-dns-client) (실패 답 캐시, flushdns)
- [Troubleshoot Azure DNS — General DNS troubleshooting tools — Microsoft Learn](https://learn.microsoft.com/troubleshoot/azure/dns/troubleshoot-dns#general-dns-troubleshooting-tools) (nslookup은 캐시·hosts를 건너뜀)
- [Managing Microsoft 365 endpoints — FAQ — Microsoft Learn](https://learn.microsoft.com/microsoft-365/enterprise/managing-office-365-endpoints#microsoft-365-network-endpoints-faq) (CNAME 사슬, 중간 레코드는 바뀔 수 있음)
- [Microsoft 365 network connectivity principles — Microsoft Learn](https://learn.microsoft.com/microsoft-365/enterprise/microsoft-365-network-connectivity-principles) (DNS를 출구 가까이)
- [Resolve-DnsName — Microsoft Learn](https://learn.microsoft.com/powershell/module/dnsclient/resolve-dnsname)
- [Get-DnsClientCache](https://learn.microsoft.com/powershell/module/dnsclient/get-dnsclientcache) · [Clear-DnsClientCache](https://learn.microsoft.com/powershell/module/dnsclient/clear-dnsclientcache) — Microsoft Learn
- [MSFT_DNSClientCache class — Microsoft Learn](https://learn.microsoft.com/windows/win32/fwp/wmi/dnsclientcimprov/msft-dnsclientcache) (유형 번호 1 = A, 5 = CNAME, 28 = AAAA)
- [ipconfig — Microsoft Learn](https://learn.microsoft.com/windows-server/administration/windows-commands/ipconfig) (/displaydns, /flushdns)
- [RFC 1034 — Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
