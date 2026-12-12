---
title: "우리 집 인터넷 해결사 EP.08 — 기기가 20대 넘을 때 생기는 일"
date: 2026-12-12 08:15:00 +0900
categories: [Video Lectures, 우리 집 인터넷 해결사]
tags: [networking, lecture, hands-on]
description: DHCP가 집 안 주소를 나눠 주는 방식과 IP 충돌, 주소 예약(고정 IP), IoT 기기 정리법을 배우는 약 4분 강의와 정리.
---

**집 안 주소는 DHCP가 빌려주고, 프린터처럼 주소가 바뀌면 곤란한 기기는 주소 예약을 해 두고, IoT 기기는 따로 모아 두면 됩니다.** 기기가 스무 대를 넘긴 우리 집 네트워크를 가볍게 만드는 방법이에요. 약 4분, 4개 챕터의 강의입니다.

> 소리를 켜고 보세요. 약 4분짜리 영상입니다.
{: .prompt-tip }

## 강의 보기

{% include embed/youtube.html id='ZL2QGgDKeyY' %}

> 📺 **Peanut Radio AI** 유튜브 채널에서 보기: [채널](https://www.youtube.com/channel/UCvVodonuWF9nFdEJBGZ6vUg) · [우리 집 인터넷 해결사 재생목록](https://www.youtube.com/playlist?list=PLal6KLO_znWs) — 구독하면 새 강의를 먼저 받아 볼 수 있어요.
{: .prompt-info }

## 오늘의 질문

> 우리 집에 인터넷에 연결된 기기는 몇 대일까요?

세어 보면 생각보다 훨씬 많습니다. 지난 7편에서는 게임 핑과 랙을 줄이는 다섯 가지 방법을 배웠어요. 이번에는 기기가 많아질 때 생기는 일을 봅니다.

| 챕터 | 내용 |
|---|---|
| 1. 생각보다 많은 우리 집 기기 | 스무 대가 금방 넘고, 모두 공유기 하나에 매달려 있다 |
| 2. DHCP: 주소를 나눠 주는 안내 데스크 | 공유기가 집 안 주소를 하나씩 빌려준다 |
| 3. IP 충돌과 주소 예약 | 같은 번호를 두 기기가 쓰면 끊긴다, 중요한 기기는 예약 |
| 4. IoT 기기 정리하기 | 2.4기가만 쓰는 기기는 따로 모으고, 안 쓰는 기기는 지우기 |

## 1. 생각보다 많은 우리 집 기기

휴대폰, 노트북, TV, 셋톱박스, 스마트 스피커, 전구, 로봇청소기, 보일러 조절기까지. 금방 스무 대가 넘어요.

하나하나는 조금씩 쓰지만, 모두 같은 공유기 하나에 매달려 있습니다. 기기마다 쓰는 양은 적어도 공유기가 챙겨야 할 손님 수가 늘어나는 거예요.

오래된 공유기는 동시에 붙을 수 있는 기기 수가 적어서, 기기가 많아지면 버벅이기 시작합니다.

## 2. DHCP: 주소를 나눠 주는 안내 데스크

기기가 와이파이에 붙으면 공유기가 집 안 주소를 하나씩 빌려줍니다. 이 일을 하는 기능이 DHCP예요. 기기 이름표 대신, 집 안에서만 쓰는 번호를 붙여 주는 셈입니다.

호텔 안내 데스크가 방 번호를 배정해 주는 것과 같습니다. 체크아웃하면 그 방은 다른 손님에게 가요. 그래서 같은 기기라도 다음 날 주소가 바뀔 수 있습니다.

<figure class="sketch">
<svg viewBox="0 0 720 220" role="img" aria-label="기기들이 와이파이에 붙으면 공유기의 DHCP가 안내 데스크처럼 집 안 주소를 하나씩 빌려준다">
  <defs>
    <marker id="home-ep08-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep08-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① DHCP = 주소를 빌려주는 안내 데스크</text>
  <rect x="10" y="40" width="150" height="40" rx="8" class="sk-box"/>
  <text x="85" y="65" text-anchor="middle" class="sk-label">휴대폰</text>
  <rect x="10" y="90" width="150" height="40" rx="8" class="sk-box"/>
  <text x="85" y="115" text-anchor="middle" class="sk-label">TV</text>
  <rect x="10" y="140" width="150" height="40" rx="8" class="sk-box"/>
  <text x="85" y="165" text-anchor="middle" class="sk-label">스마트 전구</text>
  <path d="M162,100 L268,100" class="sk-line" marker-end="url(#home-ep08-m1)"/>
  <text x="215" y="92" text-anchor="middle" class="sk-sub">와이파이 접속</text>
  <rect x="270" y="60" width="200" height="100" rx="10" class="sk-box-accent"/>
  <text x="370" y="96" text-anchor="middle" class="sk-label">공유기</text>
  <text x="370" y="118" text-anchor="middle" class="sk-mono">DHCP</text>
  <text x="370" y="140" text-anchor="middle" class="sk-sub">안내 데스크</text>
  <path d="M472,110 L558,110" class="sk-line-accent" marker-end="url(#home-ep08-a1)"/>
  <text x="515" y="102" text-anchor="middle" class="sk-sub">번호 배정</text>
  <rect x="560" y="60" width="150" height="100" rx="8" class="sk-box"/>
  <text x="635" y="96" text-anchor="middle" class="sk-label">집 안 주소</text>
  <text x="635" y="118" text-anchor="middle" class="sk-sub">빌려주는 방 번호</text>
  <text x="635" y="138" text-anchor="middle" class="sk-sub">내일은 바뀔 수도</text>
</svg>
<figcaption>집 안 주소는 내 것이 아니라 공유기에게 빌린 방 번호다.</figcaption>
</figure>

## 3. IP 충돌과 주소 예약

누군가 기기에 주소를 직접 적어 넣었는데, 그 주소를 안내 데스크가 다른 기기에도 주면 두 기기가 같은 방 번호를 갖게 됩니다. 이것이 IP 충돌이에요.

그러면 둘 중 하나, 또는 둘 다 인터넷이 끊깁니다. 같은 집 안에서 같은 번호를 두 기기가 쓸 수는 없어요.

프린터나 NAS처럼 주소가 바뀌면 곤란한 기기는 공유기에서 주소 예약을 해 주세요. 그 기기에 늘 같은 번호를 주는 기능입니다. 주소 예약은 보통 관리자 페이지의 DHCP 설정 메뉴에 있어요.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="두 기기가 같은 주소를 가지면 IP 충돌로 인터넷이 끊기고, 주소 예약을 하면 프린터에 늘 같은 번호가 간다">
  <defs>
    <marker id="home-ep08-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep08-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 같은 번호 두 개는 충돌, 예약하면 늘 같은 번호</text>
  <rect x="10" y="40" width="330" height="170" rx="10" class="sk-box-muted"/>
  <text x="175" y="62" text-anchor="middle" class="sk-label">IP 충돌</text>
  <rect x="30" y="80" width="120" height="50" rx="8" class="sk-box"/>
  <text x="90" y="110" text-anchor="middle" class="sk-label">직접 적은 기기</text>
  <rect x="200" y="80" width="120" height="50" rx="8" class="sk-box"/>
  <text x="260" y="110" text-anchor="middle" class="sk-label">새로 받은 기기</text>
  <path d="M90,132 L175,162" class="sk-line" marker-end="url(#home-ep08-m2)"/>
  <path d="M260,132 L175,162" class="sk-line" marker-end="url(#home-ep08-m2)"/>
  <text x="175" y="186" text-anchor="middle" class="sk-sub">같은 방 번호 → 인터넷 끊김</text>
  <rect x="380" y="40" width="330" height="170" rx="10" class="sk-box-accent"/>
  <text x="545" y="62" text-anchor="middle" class="sk-label">주소 예약</text>
  <rect x="400" y="80" width="120" height="50" rx="8" class="sk-box"/>
  <text x="460" y="110" text-anchor="middle" class="sk-label">프린터·NAS</text>
  <rect x="570" y="80" width="120" height="50" rx="8" class="sk-box"/>
  <text x="630" y="110" text-anchor="middle" class="sk-label">공유기 DHCP</text>
  <path d="M568,105 L522,105" class="sk-line-accent" marker-end="url(#home-ep08-a2)"/>
  <text x="545" y="165" text-anchor="middle" class="sk-sub">늘 같은 번호를 받는다</text>
</svg>
<figcaption>번호를 손으로 적어 넣지 말고, 공유기에 예약해 두면 충돌이 없다.</figcaption>
</figure>

## 4. IoT 기기 정리하기

스마트 전구나 플러그 같은 IoT 기기는 대부분 2.4기가만 지원합니다. 처음 연결할 때 5기가에서 안 보이는 이유예요. 그래서 처음 연결할 때만 잠깐 5기가를 꺼 두는 방법을 쓰기도 합니다.

이런 기기는 6편에서 본 게스트 와이파이나 별도 이름의 와이파이로 모아 두면 관리도 보안도 쉬워요.

그리고 안 쓰는 기기는 공유기 연결 목록에서 지워 주세요. 기기 수가 줄면 공유기도 숨을 돌립니다. 연결 목록을 가끔 정리하는 것만으로도 우리 집 네트워크가 한결 가벼워져요.

## 한 줄 정리

> **주소는 DHCP가 빌려주고, 중요한 기기는 주소 예약, IoT는 따로 모아 두세요.**
{: .prompt-info }

## 퀴즈

1. 집 안 기기에 주소를 자동으로 빌려주는 기능은? (DHCP / DNS)
2. 스마트 전구가 주로 쓰는 와이파이는? (2.4GHz / 6GHz)

<details markdown="1">
<summary>정답 보기</summary>

1. **DHCP** — DNS는 이름을 주소로 바꾸는 전화번호부였죠.
2. **2.4GHz** — 멀리 가고 전기를 적게 써서 IoT가 주로 써요.

</details>

## 집에서 해보기: 우리 집 연결 기기 세어 보기

브라우저에서 공유기 관리자 페이지를 열어 보세요. Windows와 Mac 모두 같습니다.

1. 공유기 관리자 페이지 → 연결된 기기(DHCP 목록)를 열어 몇 대인지 세어 보세요.
2. 모르는 기기가 있다면 하나씩 찾아보세요.

> 이름이 낯선 기기가 있다면 하나씩 꺼 보면서 정체를 확인하세요.
{: .prompt-tip }

## 다음 편

- [우리 집 인터넷 해결사 EP.09 — 카페·호텔 와이파이, 안전하게 쓰기](/posts/home-ep09-public-wifi/)
  이름만 같은 가짜 와이파이를 피하는 법을 알아봐요.

- 시리즈 전체 목록: [우리 집 인터넷 해결사](/categories/우리-집-인터넷-해결사/)
