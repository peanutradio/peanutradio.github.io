---
title: "우리 집 인터넷 해결사 EP.06 — 우리 집 공유기 보안 점검"
date: 2026-12-10 08:15:00 +0900
categories: [Video Lectures, 우리 집 인터넷 해결사]
tags: [networking, security, lecture]
description: 관리자 비밀번호, 와이파이 암호 방식, WPS, 펌웨어, 손님용 와이파이까지 공유기 보안 다섯 가지를 점검하는 약 4분 강의와 정리.
---

**공유기에는 비밀번호가 두 개 있고, 설정 화면의 관리자 비밀번호가 admin처럼 쉬우면 집 와이파이에 붙은 누구나 설정을 바꿀 수 있습니다.** 관리자 비밀번호, 와이파이 암호 방식, WPS, 펌웨어, 손님용 와이파이까지 다섯 가지 점검표를 정리했어요. 약 4분, 4개 챕터의 강의입니다.

> 소리를 켜고 보세요. 약 4분짜리 영상입니다.
{: .prompt-tip }

## 강의 보기

{% include embed/youtube.html id='MfiMNjQdLVY' %}

> 📺 **Peanut Radio AI** 유튜브 채널에서 보기: [채널](https://www.youtube.com/channel/UCvVodonuWF9nFdEJBGZ6vUg) · [우리 집 인터넷 해결사 재생목록](https://www.youtube.com/playlist?list=PLal6KLO_znWs) — 구독하면 새 강의를 먼저 받아 볼 수 있어요.
{: .prompt-info }

## 오늘의 질문

> 우리 집 공유기, 남이 몰래 설정을 바꿀 수 있을까요?

기본 비밀번호 그대로라면 가능합니다. 지난 5편에서는 넓은 집 끝방까지 와이파이를 보내는 확장기, 메시, AP를 비교했어요. 이번에는 그 공유기를 안전하게 지키는 법입니다.

| 챕터 | 내용 |
|---|---|
| 1. 관리자 비밀번호부터 | 와이파이 비밀번호와 관리자 비밀번호는 따로 |
| 2. 와이파이 암호 방식: WPA2 이상 | WPA3 우선, 안 되면 WPA2 |
| 3. WPS 끄기, 펌웨어 업데이트 | 안 쓰는 기능은 끄고, 운영체제는 최신으로 |
| 4. 손님용 와이파이 따로 쓰기 | 손님과 스마트 기기는 게스트 쪽으로 |

## 1. 관리자 비밀번호부터

공유기에는 비밀번호가 두 개 있습니다. 와이파이에 접속할 때 쓰는 비밀번호, 그리고 설정 화면에 들어갈 때 쓰는 관리자 비밀번호예요.

관리자 비밀번호가 처음 그대로이거나 admin 같은 쉬운 값이면, 집 와이파이에 붙은 누구나 설정을 바꿀 수 있습니다. 그래서 관리자 비밀번호는 와이파이 비밀번호와 다르게 따로 정해 두는 게 좋아요.

2편에서 들어가 본 관리자 페이지에서 길고 나만 아는 비밀번호로 바꿔 주세요. 바꾼 뒤에는 잊지 않게 안전한 곳에 적어 두세요.

<figure class="sketch">
<svg viewBox="0 0 720 220" role="img" aria-label="공유기에는 와이파이 접속 비밀번호와 설정 화면 관리자 비밀번호 두 개가 있고, 관리자 비밀번호가 쉬우면 와이파이에 붙은 누구나 설정을 바꿀 수 있다">
  <defs>
    <marker id="home-ep06-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep06-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 공유기의 비밀번호는 두 개</text>
  <rect x="10" y="70" width="150" height="80" rx="8" class="sk-box"/>
  <text x="85" y="102" text-anchor="middle" class="sk-label">와이파이에 붙은 사람</text>
  <text x="85" y="124" text-anchor="middle" class="sk-sub">가족, 손님, 누구든</text>
  <rect x="270" y="36" width="210" height="60" rx="8" class="sk-box"/>
  <text x="375" y="62" text-anchor="middle" class="sk-label">와이파이 비밀번호</text>
  <text x="375" y="80" text-anchor="middle" class="sk-sub">인터넷에 접속할 때</text>
  <rect x="270" y="124" width="210" height="60" rx="8" class="sk-box-accent"/>
  <text x="375" y="150" text-anchor="middle" class="sk-label">관리자 비밀번호</text>
  <text x="375" y="168" text-anchor="middle" class="sk-sub">설정 화면에 들어갈 때</text>
  <path d="M162,96 L266,70" class="sk-line" marker-end="url(#home-ep06-m1)"/>
  <path d="M162,126 L266,150" class="sk-line-accent" marker-end="url(#home-ep06-a1)"/>
  <rect x="520" y="124" width="190" height="60" rx="8" class="sk-box-muted"/>
  <text x="615" y="150" text-anchor="middle" class="sk-label">admin 그대로?</text>
  <text x="615" y="168" text-anchor="middle" class="sk-sub">누구나 설정을 바꿀 수 있어요</text>
  <path d="M482,154 L516,154" class="sk-line" marker-end="url(#home-ep06-m1)"/>
</svg>
<figcaption>접속 비밀번호만 신경 쓰면 안 된다 — 설정 화면의 관리자 비밀번호를 따로, 길게 정해야 한다.</figcaption>
</figure>

## 2. 와이파이 암호 방식: WPA2 이상

와이파이 설정에는 보안 방식이 있습니다. WPA2나 WPA3로 되어 있는지 확인하세요. WEP이나 '없음'이라고 되어 있다면 대문을 열어 둔 것과 같아요.

WPA3를 고를 수 있다면 WPA3를, 오래된 기기가 연결이 안 되면 WPA2를 쓰면 됩니다. 와이파이 비밀번호도 전화번호나 생일처럼 짐작하기 쉬운 숫자는 피하세요.

## 3. WPS 끄기, 펌웨어 업데이트

관리자 페이지에는 챙길 스위치가 몇 개 더 있습니다.

- **WPS 끄기**

  WPS는 버튼 하나로 연결해 주는 편리한 기능인데, 약점이 알려져 있어요. 쓰지 않는다면 꺼 두는 게 안전합니다.

- **펌웨어 업데이트**

  펌웨어는 공유기의 운영체제입니다. 보안 구멍을 막는 업데이트가 나오니, 자동 업데이트를 켜 두거나 가끔 확인하세요. 업데이트 메뉴는 보통 관리자 페이지의 시스템이나 관리 항목에 있습니다.

- **원격 관리 끄기**

  바깥에서 공유기 설정에 들어오는 원격 관리 기능도, 안 쓴다면 꺼 두세요.

세 개 모두 관리자 페이지에서 스위치 하나로 바꿀 수 있어요.

## 4. 손님용 와이파이 따로 쓰기

손님이 오면 우리 집 비밀번호를 알려 주는 대신, 게스트 와이파이를 켜서 그걸 알려 주세요. 게스트 와이파이는 인터넷만 되고, 우리 집 컴퓨터나 프린터에는 접근할 수 없게 나뉘어 있습니다.

스마트 전구나 로봇청소기 같은 기기도 게스트 쪽에 두면, 혹시 뚫려도 피해가 집 안으로 번지지 않아요. 손님용과 기기용 와이파이를 나눠 두면 비밀번호를 바꿀 때도 훨씬 편합니다.

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="공유기가 우리 집 와이파이와 게스트 와이파이로 나뉜다. 우리 집 와이파이에는 컴퓨터와 프린터가 있고, 게스트 와이파이에는 손님 휴대폰과 스마트 전구, 로봇청소기가 있으며 게스트에서 집 안 기기로는 접근할 수 없다">
  <defs>
    <marker id="home-ep06-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep06-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 게스트 와이파이는 집 안 기기와 분리</text>
  <rect x="10" y="90" width="130" height="70" rx="8" class="sk-box-accent"/>
  <text x="75" y="120" text-anchor="middle" class="sk-label">공유기</text>
  <text x="75" y="140" text-anchor="middle" class="sk-sub">와이파이를 둘로</text>
  <path d="M142,112 L218,70" class="sk-line-accent" marker-end="url(#home-ep06-a2)"/>
  <path d="M142,138 L218,180" class="sk-line" marker-end="url(#home-ep06-m2)"/>
  <rect x="220" y="34" width="250" height="76" rx="8" class="sk-box"/>
  <text x="345" y="60" text-anchor="middle" class="sk-label">우리 집 와이파이</text>
  <text x="345" y="82" text-anchor="middle" class="sk-sub">컴퓨터 · 프린터</text>
  <rect x="220" y="140" width="250" height="76" rx="8" class="sk-box"/>
  <text x="345" y="166" text-anchor="middle" class="sk-label">게스트 와이파이</text>
  <text x="345" y="188" text-anchor="middle" class="sk-sub">손님 · 스마트 전구 · 로봇청소기</text>
  <path d="M345,138 L345,112" class="sk-line" marker-end="url(#home-ep06-m2)"/>
  <rect x="510" y="110" width="200" height="50" rx="8" class="sk-box-muted"/>
  <text x="610" y="132" text-anchor="middle" class="sk-label">집 안 기기 접근 막힘</text>
  <text x="610" y="150" text-anchor="middle" class="sk-sub">인터넷만 쓸 수 있어요</text>
  <path d="M472,178 L560,164" class="sk-line" marker-end="url(#home-ep06-m2)"/>
</svg>
<figcaption>손님과 스마트 기기를 게스트 쪽에 두면, 혹시 뚫려도 피해가 집 안으로 번지지 않는다.</figcaption>
</figure>

오늘 다섯 가지만 해 둬도 우리 집 공유기는 훨씬 단단해집니다.

<figure class="sketch">
<svg viewBox="0 0 720 270" role="img" aria-label="공유기 보안 점검표: 관리자 비밀번호 바꾸기, 와이파이 보안 방식 WPA2 이상, WPS 끄기, 펌웨어 업데이트, 손님용 게스트 와이파이 쓰기">
  <text x="0" y="14" class="sk-title">③ 공유기 보안 점검표</text>
  <rect x="10" y="30" width="700" height="38" rx="8" class="sk-box-accent"/>
  <text x="28" y="54" class="sk-label">1  관리자 비밀번호 바꾸기</text>
  <text x="690" y="54" text-anchor="end" class="sk-sub">와이파이 비밀번호와 다르게</text>
  <rect x="10" y="76" width="700" height="38" rx="8" class="sk-box"/>
  <text x="28" y="100" class="sk-label">2  보안 방식 WPA2 이상</text>
  <text x="690" y="100" text-anchor="end" class="sk-sub">WEP·없음은 대문을 열어 둔 것</text>
  <rect x="10" y="122" width="700" height="38" rx="8" class="sk-box"/>
  <text x="28" y="146" class="sk-label">3  WPS 끄기</text>
  <text x="690" y="146" text-anchor="end" class="sk-sub">원격 관리도 안 쓰면 끄기</text>
  <rect x="10" y="168" width="700" height="38" rx="8" class="sk-box"/>
  <text x="28" y="192" class="sk-label">4  펌웨어 업데이트</text>
  <text x="690" y="192" text-anchor="end" class="sk-sub">자동 업데이트 켜거나 가끔 확인</text>
  <rect x="10" y="214" width="700" height="38" rx="8" class="sk-box"/>
  <text x="28" y="238" class="sk-label">5  손님은 게스트 와이파이</text>
  <text x="690" y="238" text-anchor="end" class="sk-sub">스마트 기기도 게스트 쪽에</text>
</svg>
<figcaption>다섯 가지 모두 관리자 페이지에서 바꿀 수 있고, 하나씩 확인하면 5분이면 된다.</figcaption>
</figure>

## 한 줄 정리

> **관리자 비밀번호 바꾸기, WPA2 이상, WPS와 원격 관리 끄기, 그리고 손님은 게스트 와이파이로.**
{: .prompt-info }

## 퀴즈

1. 더 안전한 와이파이 보안 방식은? (WEP / WPA3)
2. 손님에게 알려 주기 좋은 것은? (우리 집 와이파이 비밀번호 / 게스트 와이파이)

<details markdown="1">
<summary>정답 보기</summary>

1. **WPA3** — WEP은 오래된 방식이라 쉽게 뚫려요.
2. **게스트 와이파이** — 게스트는 집 안 기기와 분리돼 있어요.

</details>

## 집에서 해보기: 공유기 보안 5분 점검

브라우저 주소창에 공유기 스티커에 적힌 주소(예: 192.168.0.1)를 넣어 관리자 페이지에 들어가세요. Windows와 Mac 모두 같습니다.

1. 관리자 비밀번호를 확인하고, 쉬운 값이면 바꿔 보세요.
2. 와이파이 보안 방식이 WPA2 이상인지 보세요.
3. WPS를 꺼 보세요.
4. 펌웨어 업데이트가 있는지 확인해 보세요.
5. 게스트 와이파이를 켜 보세요.

> 이 순서대로 확인하면 5분이면 충분합니다.
{: .prompt-tip }

## 다음 편

- [우리 집 인터넷 해결사 EP.07 — 게임 핑·랙 줄이는 법](/posts/home-ep07-ping-lag/)
  속도는 빠른데 왜 게임은 끊길까? 핑과 랙을 줄이는 법을 알아봐요.

- 시리즈 전체 목록: [우리 집 인터넷 해결사](/categories/우리-집-인터넷-해결사/)
