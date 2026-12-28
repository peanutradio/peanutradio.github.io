---
title: "GitHub 사내 DNS 재설계 — 존 전송을 버리고 Blob으로 복제"
date: 2026-12-29 06:53:00 +0900
categories: [IT News]
tags: [networking, azure, devops, observability, github]
description: GitHub이 3종 DNS 서버를 PowerDNS로 통합하고 존 전송 대신 Azure Blob Storage 복제를 택했다. 사내 DNS 운영자가 가져갈 점을 정리했다.
---

> 이 글은 GitHub 블로그의 「Re-architecting GitHub's DNS」(2026년 12월 28일, Fabian Aguilar Gomez)를 읽고 정리·재구성한 것이다. 직접 구축해 본 기록은 아니다.
{: .prompt-info }

결론부터 말하면 이 글의 핵심은 "PowerDNS가 좋다"가 아니다. **이름 풀이 한 번이 거치는 시스템 수를 줄였고, 바꾸기 전에 실제 질의로 새 시스템을 검증했다**는 데 있다. 규모가 작은 사내 DNS에도 그대로 물어볼 수 있는 두 가지다.

## 무엇이 문제였나

GitHub의 기존 내부 DNS는 조회 한 건이 세 시스템에 걸칠 수 있었다.

- **Unbound** — 재귀 조회와 캐시
- **NSD** — 중간 권한 네임서버
- **PowerDNS** — 원본 존 데이터를 가진 숨은 프라이머리

어느 하나가 특별히 나쁜 게 아니라 **넘겨주는 구간**이 문제였다고 한다. 조회가 실패하면 캐시, 중간 서버, 원본, 동기화 경로가 모두 용의자였다. 어떤 존이 최신인지 볼 수 없었다는 점도 적혀 있다.

새 구조의 이름은 Excelsior다. 재귀는 PowerDNS Recursor, 권한 응답은 PowerDNS Authoritative Server가 맡고, 트래픽 관리에는 dnsdist를 쓴다. 배포 단위당 필요한 장비도 1대로 줄였다고 한다.

<figure class="sketch">
<svg viewBox="0 0 720 270" role="img" aria-label="기존 구조는 Unbound, NSD, PowerDNS 세 시스템을 차례로 거치고, 새 구조는 한 호스트 안에서 dnsdist, Recursor, Authoritative Server가 처리한다">
  <defs>
    <marker id="ghdns-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 조회 경로: 이전과 이후</text>
  <text x="8" y="44" class="sk-sub">이전 — 역할마다 따로 운영</text>
  <rect x="8" y="56" width="180" height="56" rx="8" class="sk-box-muted"/>
  <text x="98" y="80" text-anchor="middle" class="sk-label">Unbound</text>
  <text x="98" y="99" text-anchor="middle" class="sk-sub">재귀·캐시</text>
  <rect x="270" y="56" width="180" height="56" rx="8" class="sk-box-muted"/>
  <text x="360" y="80" text-anchor="middle" class="sk-label">NSD</text>
  <text x="360" y="99" text-anchor="middle" class="sk-sub">중간 권한 서버</text>
  <rect x="532" y="56" width="180" height="56" rx="8" class="sk-box-muted"/>
  <text x="622" y="80" text-anchor="middle" class="sk-label">PowerDNS</text>
  <text x="622" y="99" text-anchor="middle" class="sk-sub">숨은 프라이머리</text>
  <path d="M190,84 L268,84" class="sk-line" marker-end="url(#ghdns-m1)"/>
  <path d="M452,84 L530,84" class="sk-line" marker-end="url(#ghdns-m1)"/>
  <text x="8" y="150" class="sk-sub">이후 — 호스트마다 같은 구성</text>
  <rect x="8" y="162" width="704" height="96" rx="10" class="sk-box-accent"/>
  <rect x="28" y="182" width="180" height="56" rx="8" class="sk-box"/>
  <text x="118" y="206" text-anchor="middle" class="sk-label">dnsdist</text>
  <text x="118" y="225" text-anchor="middle" class="sk-sub">트래픽 관리</text>
  <rect x="270" y="182" width="180" height="56" rx="8" class="sk-box"/>
  <text x="360" y="206" text-anchor="middle" class="sk-label">Recursor</text>
  <text x="360" y="225" text-anchor="middle" class="sk-sub">재귀·캐시</text>
  <rect x="512" y="182" width="180" height="56" rx="8" class="sk-box"/>
  <text x="602" y="206" text-anchor="middle" class="sk-label">Authoritative</text>
  <text x="602" y="225" text-anchor="middle" class="sk-sub">로컬 LMDB로 응답</text>
  <path d="M210,210 L268,210" class="sk-line" marker-end="url(#ghdns-m1)"/>
  <path d="M452,210 L510,210" class="sk-line" marker-end="url(#ghdns-m1)"/>
</svg>
<figcaption>단순화의 이득은 서버 대수보다, 장애 때 의심해야 할 구간이 줄어드는 데 있다.</figcaption>
</figure>

## 존 전송 대신 저장소 복제

DNS 복제의 정석은 AXFR(전체)·IXFR(증분) 존 전송이다. GitHub은 이걸 기반으로 삼지 않았다. 전송 권한, 알림, 시리얼 번호 조율이 필요하고 프라이머리·세컨더리 위계가 그대로 남기 때문이다.

대신 PowerDNS의 오픈소스 도구 **Lightning Stream**을 골랐다. 각 호스트의 LMDB 데이터베이스 변경분을 공유 객체 저장소에 스냅샷으로 올리면, 다른 호스트가 가져와 병합한다. 여러 곳에서 쓸 수 있는 구조이고, 최종적 일관성(eventual consistency)으로 수렴한다. 원래 S3 호환 저장소용이어서, GitHub이 Azure Blob Storage 백엔드를 만들어 업스트림에 기여했다.

중요한 점은 **Blob Storage가 질의 경로에 없다**는 것이다. 호스트는 로컬 DB로 응답하므로 저장소가 잠시 끊겨도 조회는 계속된다.

복제만으로는 끝나지 않는다. Recursor도 어떤 존을 로컬 권한 서버로 보내야 하는지 알아야 한다. 그래서 **Zone Updater**라는 서비스를 만들었다. 권한 서버의 REST API를 조회해 존이 늘거나 줄면 Recursor의 forward-zones 설정을 고쳐 쓴다.

<figure class="sketch">
<svg viewBox="0 0 720 270" role="img" aria-label="두 DNS 호스트가 Azure Blob Storage에 스냅샷을 올리고 가져와 병합하며, 클라이언트 질의는 저장소를 거치지 않고 호스트가 직접 응답한다">
  <defs>
    <marker id="ghdns-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 복제 경로와 질의 경로의 분리</text>
  <rect x="260" y="40" width="200" height="60" rx="8" class="sk-box-accent"/>
  <text x="360" y="66" text-anchor="middle" class="sk-label">Azure Blob Storage</text>
  <text x="360" y="85" text-anchor="middle" class="sk-sub">스냅샷 조율 지점</text>
  <rect x="40" y="140" width="200" height="60" rx="8" class="sk-box"/>
  <text x="140" y="166" text-anchor="middle" class="sk-label">DNS 호스트 A</text>
  <text x="140" y="185" text-anchor="middle" class="sk-sub">로컬 LMDB</text>
  <rect x="480" y="140" width="200" height="60" rx="8" class="sk-box"/>
  <text x="580" y="166" text-anchor="middle" class="sk-label">DNS 호스트 B</text>
  <text x="580" y="185" text-anchor="middle" class="sk-sub">로컬 LMDB</text>
  <path d="M140,138 L258,80" class="sk-line" marker-start="url(#ghdns-m2)" marker-end="url(#ghdns-m2)"/>
  <path d="M580,138 L462,80" class="sk-line" marker-start="url(#ghdns-m2)" marker-end="url(#ghdns-m2)"/>
  <text x="360" y="128" text-anchor="middle" class="sk-sub">Lightning Stream</text>
  <rect x="260" y="212" width="200" height="44" rx="8" class="sk-box"/>
  <text x="360" y="239" text-anchor="middle" class="sk-label">클라이언트</text>
  <path d="M258,232 L150,202" class="sk-line-accent" marker-end="url(#ghdns-m2)"/>
  <path d="M462,232 L570,202" class="sk-line-accent" marker-end="url(#ghdns-m2)"/>
</svg>
<figcaption>저장소는 상태를 맞추는 곳일 뿐이고, 응답 가능 여부는 각 호스트가 스스로 책임진다.</figcaption>
</figure>

## 전환 검증: 응답을 돌려주지 않는 복제 질의

내가 가장 가져오고 싶은 부분이다. GitHub은 전환 전에 dnstap을 이용해 실제 질의를 복제해 새 스택에도 보냈다. 사용자에게는 기존 스택의 응답만 나가고, 새 스택의 응답은 돌려주지 않았다.

이렇게 두 경로의 응답 차이, 지연, 자원 사용량을 실제 부하에서 비교한 뒤에 운영으로 넘겼다. 테스트용 질의 몇 개로는 오래된 레코드나 특정 시스템만 찾는 이름을 놓치기 쉽다. 실제 질의를 쓰면 그 빈틈이 드러난다.

## 실무에서 달라지는 점

GitHub 내부 인프라 이야기라 당장 바꿔야 하는 설정이나 라이선스·요금 변화는 없다. 대신 다음 DNS 작업 전에 점검할 거리가 된다. 아래는 원문을 바탕으로 한 내 해석이다.

### 1. 조회 경로를 한 장으로 그려 둔다

사내 DNS 담당자라면 지금 할 수 있다. PC → 사내 DNS → 조건부 전달자 → Azure 쪽 리졸버 → 프라이빗 DNS 영역처럼, 이름 하나가 거치는 구간을 적고 구간마다 담당자와 로그 위치를 붙인다. M365·Azure 혼합 환경의 "접속이 안 돼요"는 이 그림이 없으면 추측으로 흐른다. 프록시·VPN 구간은 [네트워크 입문 Day 8](/posts/network-basics-day08-proxy-vpn-m365/)에서 다뤘다.

### 2. DNS를 옮기기 전에 응답 비교부터 한다

서버 교체나 Azure 이전 계획이 있다면 전환 일정에 병행 검증 기간을 넣는다. 질의 복제를 구성하기 어렵다면, 쿼리 로그에서 자주 찾는 이름을 뽑아 양쪽에 같은 질문을 던지는 것부터 시작할 수 있다.

```powershell
# 기존 서버와 새 서버의 응답을 나란히 확인 (주소와 이름은 예시)
Resolve-DnsName app.contoso.internal -Server 10.0.0.10
Resolve-DnsName app.contoso.internal -Server 10.0.0.20
```

다만 이 방식은 응답 내용만 본다. 실제 부하에서의 지연은 따로 측정해야 한다.

### 3. 복제 저장소는 DNS 서버만큼 잠근다

원문에 따르면 DNSSEC 키도 데이터베이스와 함께 복제된다. 같은 구조를 검토한다면 Blob 컨테이너에 접근할 수 있는 계정은 키와 존 데이터에 닿을 수 있다고 보고, RBAC 범위와 네트워크 접근 제한, 접근 로그를 먼저 설계해야 한다.

### 4. "조회는 된다"와 "변경이 반영된다"를 따로 감시한다

저장소가 끊겨도 응답이 계속되는 것은 장점이다. 반대로 말하면 조회 모니터링만으로는 복제가 멈춘 것을 늦게 알 수 있다. 호스트별 레코드가 언제 같아지는지를 별도 지표로 둘 필요가 있다. 최종적 일관성이므로, 긴급 레코드 변경 뒤에는 각 호스트에서 확인하는 절차도 넣는 게 안전하다.

### 5. 교육할 때는 재귀와 권한을 먼저 구분시킨다

강의에서는 "DNS 서버"를 하나로 뭉뚱그리기 쉽다. 이 사례는 대신 찾아 주고 캐시하는 역할(재귀)과 원본을 가지고 답하는 역할(권한)을 나눠 설명하기 좋은 소재다. 한 호스트에 함께 올려도 역할은 그대로라는 점이 Zone Updater에서 드러난다.

## 그대로 따라 하기 전에

원문에는 버전 번호, 설정 파일, 도입 뒤 장애가 얼마나 줄었는지 같은 정량 결과가 본문 글로 제시돼 있지 않다. 설계 방향을 배우는 자료이지 구축 가이드는 아니다.

또 여러 역할을 한 제품군, 한 장비에 모으면 구성은 단순해지지만 그 장비나 제품의 결함이 한 번에 영향을 준다. 호스트를 여러 대 두고 업그레이드를 나눠 하는 계획이 함께 있어야 한다.

증상에서 원인 구간을 좁히는 순서가 필요하다면 [네트워크 입문 Day 10](/posts/network-basics-day10-troubleshoot-copilot/)을 이어 읽으면 된다.

## 참고

- [Re-architecting GitHub's DNS: Building a simpler, more resilient stack — The GitHub Blog](https://blog.github.com/engineering/architecture-optimization/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/)
