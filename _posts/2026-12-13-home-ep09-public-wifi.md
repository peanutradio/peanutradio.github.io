---
title: "우리 집 인터넷 해결사 EP.09 — 카페·호텔 와이파이, 안전하게 쓰기"
date: 2026-12-13 08:15:00 +0900
categories: [Video Lectures, 우리 집 인터넷 해결사]
tags: [networking, security, lecture]
description: 이름만 같은 가짜 와이파이를 피하고, 자물쇠·자동 연결 끄기·핫스팟·VPN으로 공용 와이파이를 안전하게 쓰는 법을 정리한 약 4분 강의와 정리.
---

**와이파이 이름은 직원에게 확인하고, 주소창 자물쇠를 보고, 자동 연결은 끄고, 중요한 일은 핫스팟이나 VPN으로 하세요.** 카페나 호텔 와이파이를 안전하게 쓰는 다섯 가지 습관을 모았습니다. 약 4분, 4개 챕터의 강의예요.

> 소리를 켜고 보세요. 약 4분짜리 영상입니다.
{: .prompt-tip }

## 강의 보기

{% include embed/youtube.html id='r_MXvExeuug' %}

> 📺 **Peanut Radio AI** 유튜브 채널에서 보기: [채널](https://www.youtube.com/channel/UCvVodonuWF9nFdEJBGZ6vUg) · [우리 집 인터넷 해결사 재생목록](https://www.youtube.com/playlist?list=PLal6KLO_znWs) — 구독하면 새 강의를 먼저 받아 볼 수 있어요.
{: .prompt-info }

## 오늘의 질문

> 카페 와이파이 목록에 Cafe_Free가 두 개 있어요. 아무거나 눌러도 될까요?

안 됩니다. 이름이 같아도 하나는 가짜일 수 있어요. 지난 8편에서는 기기가 많아질 때 생기는 IP 충돌과 주소 예약을 배웠는데, 이번에는 집 밖으로 나가 공용 와이파이를 다룹니다.

| 챕터 | 내용 |
|---|---|
| 오프닝 (00:00) | 오늘의 질문 |
| 1. 공용 와이파이가 위험한 이유 (00:19) | 모르는 사람들과 한 방을 쓰는 것, 이름만 같은 가짜 와이파이 |
| 2. 자물쇠를 확인하세요: HTTPS (00:53) | 엽서와 잠긴 상자의 차이 |
| 3. 자동 연결 끄기와 저장된 와이파이 지우기 (01:31) | 휴대폰이 멋대로 붙지 않게 하기 |
| 4. 은행 일은 핫스팟이나 VPN으로 (02:07) | 중요한 일은 공용 와이파이를 피하기 |

## 1. 공용 와이파이가 위험한 이유

공용 와이파이는 모르는 사람들과 같은 방을 쓰는 것과 같습니다. 비밀번호가 없거나, 모두가 같은 비밀번호를 쓰니까요. 그래서 같은 와이파이에 있는 누군가가 오가는 신호를 엿보려 할 수 있어요. 같은 방에서 하는 말이 옆 사람에게 들릴 수 있는 것과 비슷합니다.

특히 위험한 건 진짜와 이름이 똑같은 가짜 와이파이예요. 연결하면 내 모든 신호가 가짜 공유기를 지나갑니다.

<figure class="sketch">
<svg viewBox="0 0 720 240" role="img" aria-label="휴대폰 앞에 이름이 같은 와이파이 Cafe_Free가 두 개 있다. 하나는 진짜 공유기로 이어져 인터넷으로 가고, 다른 하나는 가짜 공유기로 이어져 모든 신호가 그곳을 지나간다">
  <defs>
    <marker id="home-ep09-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep09-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 이름이 같아도 같은 와이파이가 아니다</text>
  <rect x="10" y="90" width="130" height="64" rx="8" class="sk-box"/>
  <text x="75" y="118" text-anchor="middle" class="sk-label">내 휴대폰</text>
  <text x="75" y="138" text-anchor="middle" class="sk-sub">어느 쪽을 누를까?</text>
  <path d="M142,108 L238,64" class="sk-line" marker-end="url(#home-ep09-m1)"/>
  <path d="M142,136 L238,180" class="sk-line-accent" marker-end="url(#home-ep09-a1)"/>
  <rect x="240" y="36" width="200" height="56" rx="8" class="sk-box"/>
  <text x="340" y="60" text-anchor="middle" class="sk-mono">Cafe_Free</text>
  <text x="340" y="80" text-anchor="middle" class="sk-sub">카페의 진짜 공유기</text>
  <rect x="240" y="152" width="200" height="56" rx="8" class="sk-box-accent"/>
  <text x="340" y="176" text-anchor="middle" class="sk-mono">Cafe_Free</text>
  <text x="340" y="196" text-anchor="middle" class="sk-sub">이름만 같은 가짜 공유기</text>
  <path d="M442,64 L538,64" class="sk-line" marker-end="url(#home-ep09-m1)"/>
  <rect x="540" y="36" width="170" height="56" rx="8" class="sk-box"/>
  <text x="625" y="68" text-anchor="middle" class="sk-label">인터넷</text>
  <text x="625" y="130" text-anchor="middle" class="sk-sub">가짜를 거치면 모든 신호가</text>
  <text x="625" y="148" text-anchor="middle" class="sk-sub">그 공유기를 지나갑니다</text>
  <path d="M442,180 L538,180" class="sk-line-accent" marker-end="url(#home-ep09-a1)"/>
  <rect x="540" y="160" width="170" height="40" rx="8" class="sk-box-muted"/>
  <text x="625" y="185" text-anchor="middle" class="sk-sub">신호가 엿보일 수 있음</text>
</svg>
<figcaption>와이파이는 이름이 아니라 누가 운영하는지가 중요하다 — 이름이 같아도 믿으면 안 된다.</figcaption>
</figure>

## 2. 자물쇠를 확인하세요: HTTPS

다행히 요즘 대부분의 사이트는 HTTPS로 내용을 암호화해요. 주소창의 자물쇠 표시가 그 증거입니다. 주소가 https로 시작하고 자물쇠가 보이면, 내용이 잠긴 채로 오가는 겁니다. 중간에서 엿봐도 내용은 알아볼 수 없어요.

편지를 잠긴 상자에 넣어 보내는 것과 엽서로 보내는 것의 차이라고 생각하면 쉽습니다.

반대로 주소창에 '주의 요함'이나 경고가 뜨면, 공용 와이파이에서는 로그인하지 마세요.

<figure class="sketch">
<svg viewBox="0 0 720 190" role="img" aria-label="자물쇠가 없는 연결은 누구나 읽을 수 있는 엽서처럼 오가고, 자물쇠가 있는 HTTPS 연결은 잠긴 상자에 담겨 중간에서 엿봐도 내용을 알 수 없다">
  <defs>
    <marker id="home-ep09-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep09-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 엽서 vs 잠긴 상자</text>
  <rect x="10" y="40" width="300" height="56" rx="8" class="sk-box-muted"/>
  <text x="160" y="64" text-anchor="middle" class="sk-label">엽서 — 자물쇠 없음</text>
  <text x="160" y="84" text-anchor="middle" class="sk-sub">중간에서 내용이 보일 수 있어요</text>
  <path d="M312,68 L408,68" class="sk-line" marker-end="url(#home-ep09-m2)"/>
  <rect x="410" y="40" width="300" height="56" rx="8" class="sk-box"/>
  <text x="560" y="64" text-anchor="middle" class="sk-label">경고가 뜨면 로그인하지 않기</text>
  <text x="560" y="84" text-anchor="middle" class="sk-sub">'주의 요함' 표시</text>
  <rect x="10" y="116" width="300" height="56" rx="8" class="sk-box-accent"/>
  <text x="160" y="140" text-anchor="middle" class="sk-label">잠긴 상자 — https + 자물쇠</text>
  <text x="160" y="160" text-anchor="middle" class="sk-sub">엿봐도 알아볼 수 없어요</text>
  <path d="M312,144 L408,144" class="sk-line-accent" marker-end="url(#home-ep09-a2)"/>
  <rect x="410" y="116" width="300" height="56" rx="8" class="sk-box"/>
  <text x="560" y="140" text-anchor="middle" class="sk-label">안심하고 이용</text>
  <text x="560" y="160" text-anchor="middle" class="sk-sub">주소창 자물쇠를 먼저 확인</text>
</svg>
<figcaption>주소창의 자물쇠는 내용이 잠긴 채 오간다는 표시다.</figcaption>
</figure>

## 3. 자동 연결 끄기와 저장된 와이파이 지우기

휴대폰은 전에 연결했던 이름을 보면 알아서 다시 붙어요. 가짜 와이파이는 이걸 노려 흔한 이름을 씁니다.

그래서 공용 와이파이는 쓰고 나면 '이 네트워크 저장 안 함'을 고르거나 자동 연결을 꺼 두세요. 그러면 다음에 같은 이름이 보여도 휴대폰이 멋대로 붙지 않습니다.

연결할 때는 매장 직원에게 정확한 와이파이 이름을 확인하는 게 가장 확실해요. 이름이 비슷한 와이파이가 여러 개라면, 고르기 전에 꼭 물어보세요.

## 4. 은행 일은 핫스팟이나 VPN으로

은행, 결제, 회사 메일처럼 중요한 일은 공용 와이파이 대신 내 휴대폰 데이터나 핫스팟을 쓰세요. 핫스팟은 데이터를 조금 쓰지만, 그만큼 마음이 편합니다.

VPN은 내 기기에서 목적지 근처까지 전용 터널을 만들어 줍니다. 터널 안을 지나가는 신호는 같은 카페 사람이 들여다볼 수 없어요. 회사에서 VPN을 주면 밖에서는 꼭 켜고 쓰세요.

다만 무료 VPN 앱 중에는 오히려 정보를 모으는 것도 있으니, 믿을 수 있는 곳의 것만 쓰세요.

<figure class="sketch">
<svg viewBox="0 0 720 200" role="img" aria-label="은행·결제·회사 메일 같은 중요한 일은 카페 공용 와이파이 대신 내 휴대폰 핫스팟이나 VPN 전용 터널을 통해 처리한다">
  <defs>
    <marker id="home-ep09-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep09-a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 중요한 일은 길을 바꾼다</text>
  <rect x="10" y="70" width="180" height="64" rx="8" class="sk-box"/>
  <text x="100" y="98" text-anchor="middle" class="sk-label">은행 · 결제 · 회사 메일</text>
  <text x="100" y="118" text-anchor="middle" class="sk-sub">중요한 일</text>
  <path d="M192,92 L268,52" class="sk-line" marker-end="url(#home-ep09-m3)"/>
  <rect x="270" y="30" width="220" height="44" rx="8" class="sk-box-muted"/>
  <text x="380" y="57" text-anchor="middle" class="sk-label">카페 공용 와이파이</text>
  <path d="M192,114 L268,150" class="sk-line-accent" marker-end="url(#home-ep09-a3)"/>
  <rect x="270" y="110" width="220" height="40" rx="8" class="sk-box-accent"/>
  <text x="380" y="135" text-anchor="middle" class="sk-label">내 휴대폰 핫스팟</text>
  <rect x="270" y="156" width="220" height="40" rx="8" class="sk-box-accent"/>
  <text x="380" y="181" text-anchor="middle" class="sk-label">VPN 전용 터널</text>
  <text x="600" y="57" text-anchor="middle" class="sk-sub">이 길은 피하기</text>
  <text x="600" y="150" text-anchor="middle" class="sk-sub">모르는 사람과</text>
  <text x="600" y="168" text-anchor="middle" class="sk-sub">같은 방을 쓰지 않아요</text>
</svg>
<figcaption>중요한 일일수록 모르는 사람과 같은 방을 쓰지 않는 길로 간다.</figcaption>
</figure>

## 한 줄 정리

> **이름 확인 · 자물쇠(HTTPS) · 자동 연결 끄기 · 중요한 일은 핫스팟·VPN.**
{: .prompt-info }

## 퀴즈

1. 내용이 암호화된 사이트의 표시는? (주소창 자물쇠 / 빠른 로딩 속도)
2. 카페에서 은행 앱을 쓸 때 더 안전한 것은? (카페 무료 와이파이 / 내 휴대폰 핫스팟)

<details markdown="1">
<summary>정답 보기</summary>

1. **주소창 자물쇠** — HTTPS 사이트는 자물쇠가 보여요.
2. **내 휴대폰 핫스팟** — 모르는 사람과 같은 방을 쓰지 않아요.

</details>

## 집에서 해보기: 휴대폰 저장된 와이파이 정리

휴대폰과 노트북에 저장된 와이파이 목록을 열고, 다시 안 갈 카페나 호텔 와이파이는 지워 주세요.

1. Windows
   설정 → 네트워크 및 인터넷 → Wi-Fi → 알려진 네트워크 관리

2. Mac
   시스템 설정 → Wi-Fi → 고급… → 알려진 네트워크 → … → 목록에서 제거

> 휴대폰도 설정 → 와이파이 → 저장된 네트워크에서 공용 와이파이를 지우세요.
{: .prompt-tip }

## 다음 편

- [우리 집 인터넷 해결사 EP.10 — 인터넷이 안 될 때 점검 순서](/posts/home-ep10-troubleshooting/)
  고객센터에 전화하기 전, 5분 안에 해 볼 점검 순서를 정리합니다.

- 시리즈 전체 목록: [우리 집 인터넷 해결사](/categories/우리-집-인터넷-해결사/)
