---
title: "우리 집 인터넷 해결사 EP.04 — 2.4GHz vs 5GHz vs 6GHz, 뭘 골라야?"
date: 2026-12-08 08:15:00 +0900
categories: [Video Lectures, 우리 집 인터넷 해결사]
tags: [networking, lecture, hands-on]
description: 와이파이 이름 뒤 5G의 정체와 2.4GHz·5GHz·6GHz 중 고르는 기준, 와이파이 6·6E·7 표시 읽는 법을 정리한 약 4분 강의와 정리.
---

**와이파이 이름 뒤의 5G는 휴대폰 5G가 아니라 5GHz 주파수입니다. 가까우면 5GHz, 멀면 2.4GHz, 6GHz는 6E 이상 기기끼리 같은 방에서 쓰세요.** 우리 집 인터넷 해결사 네 번째 편이에요. 약 4분, 4개 챕터의 강의입니다.

> 소리를 켜고 보세요. 약 4분짜리 영상입니다.
{: .prompt-tip }

## 강의 보기

{% include embed/youtube.html id='p8UFyR0dZNM' %}

> 📺 **Peanut Radio AI** 유튜브 채널에서 보기: [채널](https://www.youtube.com/channel/UCvVodonuWF9nFdEJBGZ6vUg) · [우리 집 인터넷 해결사 재생목록](https://www.youtube.com/playlist?list=PLal6KLO_znWs) — 구독하면 새 강의를 먼저 받아 볼 수 있어요.
{: .prompt-info }

## 오늘의 질문

> 와이파이 목록에 우리 집 이름이 두 개, MyHome 과 MyHome 5G 로 떠요. 어느 쪽에 연결해야 할까요?

지난 3편에서는 속도 측정 결과를 읽고, 요금제 속도를 8로 나누는 법을 배웠어요. 이번에는 와이파이 이름이 둘로 보이는 이유와, 상황에 맞는 길을 고르는 법을 봅니다.

| 챕터 | 내용 |
|---|---|
| 1. 5G 와이파이는 휴대폰 5G가 아니에요 | 이름 뒤 5G는 5기가헤르츠 주파수 |
| 2. 멀리 가는 길, 빠른 길 | 2.4기가는 멀리, 5기가는 빠르게 |
| 3. 새로 생긴 전용도로, 6기가헤르츠 | 거의 빈 길, 대신 가까운 곳에서만 |
| 4. 와이파이 6, 6E, 7 표시 읽기 | 숫자가 클수록 새 세대 |
| 정리 · 퀴즈 · 집에서 해보기 | 우리 집 기기의 와이파이 세대 확인 |

## 1. 5G 와이파이는 휴대폰 5G가 아니에요

와이파이 이름 뒤에 붙은 5G는 5기가헤르츠라는 주파수입니다. 휴대폰 통신사의 5세대 이동통신과는 전혀 다른 거예요.

공유기는 보통 2.4기가와 5기가, 두 개의 길을 동시에 열어 둡니다. 그래서 같은 공유기인데 이름이 두 개로 보이는 거예요.

- **이름에 5G가 붙은 쪽**

  5기가 길입니다.

- **아무것도 안 붙은 쪽**

  보통 2.4기가 길이에요.

두 길을 하나의 이름으로 묶어 주는 공유기도 있어요. 그때는 기기가 알아서 길을 고릅니다.

<figure class="sketch">
<svg viewBox="0 0 720 220" role="img" aria-label="공유기 하나가 2.4기가 길과 5기가 길 두 개를 열고, 와이파이 목록에는 이름 두 개로 보인다. 이름 뒤 5G는 5기가헤르츠 주파수다">
  <defs>
    <marker id="home-ep04-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep04-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 공유기 한 대, 길 두 개, 이름 두 개</text>
  <rect x="10" y="70" width="150" height="80" rx="8" class="sk-box"/>
  <text x="85" y="104" text-anchor="middle" class="sk-label">공유기 한 대</text>
  <text x="85" y="126" text-anchor="middle" class="sk-sub">길을 두 개 열어 둠</text>
  <path d="M162,92 L268,60" class="sk-line" marker-end="url(#home-ep04-m1)"/>
  <path d="M162,128 L268,160" class="sk-line-accent" marker-end="url(#home-ep04-a1)"/>
  <rect x="270" y="34" width="190" height="52" rx="8" class="sk-box"/>
  <text x="365" y="58" text-anchor="middle" class="sk-label">2.4기가 길</text>
  <text x="365" y="76" text-anchor="middle" class="sk-sub">이름에 아무것도 안 붙음</text>
  <rect x="270" y="134" width="190" height="52" rx="8" class="sk-box-accent"/>
  <text x="365" y="158" text-anchor="middle" class="sk-label">5기가 길</text>
  <text x="365" y="176" text-anchor="middle" class="sk-sub">이름 뒤에 5G</text>
  <path d="M462,60 L508,60" class="sk-line" marker-end="url(#home-ep04-m1)"/>
  <path d="M462,160 L508,160" class="sk-line-accent" marker-end="url(#home-ep04-a1)"/>
  <rect x="510" y="34" width="200" height="52" rx="8" class="sk-box"/>
  <text x="610" y="66" text-anchor="middle" class="sk-mono">MyHome</text>
  <rect x="510" y="134" width="200" height="52" rx="8" class="sk-box-accent"/>
  <text x="610" y="166" text-anchor="middle" class="sk-mono">MyHome 5G</text>
</svg>
<figcaption>이름 뒤 5G는 통신사 5세대가 아니라 5기가헤르츠 길을 가리키는 표시다.</figcaption>
</figure>

## 2. 멀리 가는 길, 빠른 길

1편에서 본 두 갈래 길을 다시 꺼내 봅니다.

### 1. 2.4기가: 멀리 가는 길

멀리 가고 벽도 잘 통과하지만, 길이 좁아요. 이웃, 전자레인지와 같이 쓰니 붐빕니다. 느려도 멀리까지 끊기지 않고 가는 게 장점이에요.

### 2. 5기가: 빠른 길

길이 넓어서 빠르고 덜 붐빕니다. 대신 멀리 못 가고 벽에 약해요.

그래서 고르는 기준은 간단합니다. 공유기와 같은 방이나 옆방이면 5기가, 멀고 벽이 많은 방이면 2.4기가가 더 안정적일 수 있어요.

## 3. 새로 생긴 전용도로, 6기가헤르츠

최근에는 6기가헤르츠라는 세 번째 길이 생겼습니다. 거의 비어 있는 새 전용도로예요. 아직 이웃이 거의 안 쓰는 길이라 그만큼 덜 붐빕니다.

다만 조건이 있어요.

- **기기 조건**

  공유기와 기기가 둘 다 와이파이 6E 이상을 지원해야 쓸 수 있습니다.

- **거리 조건**

  5기가보다도 더 멀리 못 가요. 벽 하나만 지나도 신호가 확 약해집니다.

그래서 같은 방에서 아주 빠른 속도가 필요할 때 유리한 길입니다.

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="세 주파수 비교. 2.4기가는 멀리 가고 벽을 잘 통과하지만 붐빈다. 5기가는 빠르고 덜 붐비지만 멀리 못 간다. 6기가는 거의 비어 있지만 5기가보다 더 멀리 못 가고 6E 이상 기기가 필요하다">
  <defs>
    <marker id="home-ep04-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 멀리 갈수록 좁고 붐비고, 가까울수록 넓고 한적하다</text>
  <rect x="10" y="40" width="220" height="150" rx="8" class="sk-box"/>
  <text x="120" y="66" text-anchor="middle" class="sk-label">2.4GHz · 시골길</text>
  <text x="120" y="96" text-anchor="middle" class="sk-sub">멀리 가고 벽도 잘 통과</text>
  <text x="120" y="116" text-anchor="middle" class="sk-sub">길이 좁고 붐빔</text>
  <text x="120" y="136" text-anchor="middle" class="sk-sub">이웃·전자레인지와 같이 씀</text>
  <text x="120" y="172" text-anchor="middle" class="sk-mono">멀고 벽 많은 방</text>
  <rect x="250" y="40" width="220" height="150" rx="8" class="sk-box-accent"/>
  <text x="360" y="66" text-anchor="middle" class="sk-label">5GHz · 고속도로</text>
  <text x="360" y="96" text-anchor="middle" class="sk-sub">길이 넓어 빠르고 덜 붐빔</text>
  <text x="360" y="116" text-anchor="middle" class="sk-sub">멀리 못 가고 벽에 약함</text>
  <text x="360" y="172" text-anchor="middle" class="sk-mono">같은 방 · 옆방</text>
  <rect x="490" y="40" width="220" height="150" rx="8" class="sk-box"/>
  <text x="600" y="66" text-anchor="middle" class="sk-label">6GHz · 새 전용도로</text>
  <text x="600" y="96" text-anchor="middle" class="sk-sub">거의 비어 있음</text>
  <text x="600" y="116" text-anchor="middle" class="sk-sub">5기가보다 더 멀리 못 감</text>
  <text x="600" y="136" text-anchor="middle" class="sk-sub">6E 이상 기기끼리만</text>
  <text x="600" y="172" text-anchor="middle" class="sk-mono">공유기와 같은 방</text>
  <path d="M10,220 L710,220" class="sk-line" marker-end="url(#home-ep04-m2)"/>
  <text x="10" y="240" class="sk-sub">공유기에서 멀리</text>
  <text x="710" y="240" text-anchor="end" class="sk-sub">공유기에서 가까이</text>
</svg>
<figcaption>정답 하나가 있는 게 아니라, 방과 공유기 사이 거리에 맞춰 길을 고르는 문제다.</figcaption>
</figure>

## 4. 와이파이 6, 6E, 7 표시 읽기

공유기 상자에는 와이파이 6, 6E, 7 같은 숫자가 있습니다. 숫자가 클수록 새 세대예요.

- **와이파이 6**

  기기가 많을 때 덜 막혀요.

- **와이파이 6E**

  6기가 길이 추가됩니다.

- **와이파이 7**

  여러 길을 동시에 묶어 더 빨라요.

새 세대일수록 같은 집에서도 더 많은 기기가 편하게 쓸 수 있습니다. 다만 공유기를 바꿀 땐 우리 집 기기들이 지원하는지 먼저 확인하세요. 기기가 옛날 거면 새 공유기 효과가 줄어듭니다. 휴대폰 사양표에서 와이파이 6이나 802.11ax라는 글자를 찾아보면 돼요.

<figure class="sketch">
<svg viewBox="0 0 720 190" role="img" aria-label="와이파이 6은 기기가 많을 때 덜 막히고, 6E는 6기가 길이 추가되고, 7은 여러 길을 동시에 묶어 더 빠르다. 숫자가 클수록 새 세대이며 기기도 지원해야 효과가 난다">
  <defs>
    <marker id="home-ep04-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep04-a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 숫자가 클수록 새 세대 — 단, 기기도 따라와야 한다</text>
  <rect x="10" y="40" width="200" height="86" rx="8" class="sk-box"/>
  <text x="110" y="68" text-anchor="middle" class="sk-label">와이파이 6</text>
  <text x="110" y="90" text-anchor="middle" class="sk-sub">기기가 많을 때 덜 막힘</text>
  <text x="110" y="110" text-anchor="middle" class="sk-mono">802.11ax</text>
  <path d="M212,83 L248,83" class="sk-line-accent" marker-end="url(#home-ep04-a3)"/>
  <rect x="250" y="40" width="200" height="86" rx="8" class="sk-box"/>
  <text x="350" y="68" text-anchor="middle" class="sk-label">와이파이 6E</text>
  <text x="350" y="90" text-anchor="middle" class="sk-sub">6기가 길이 추가됨</text>
  <path d="M452,83 L488,83" class="sk-line-accent" marker-end="url(#home-ep04-a3)"/>
  <rect x="490" y="40" width="220" height="86" rx="8" class="sk-box-accent"/>
  <text x="600" y="68" text-anchor="middle" class="sk-label">와이파이 7</text>
  <text x="600" y="90" text-anchor="middle" class="sk-sub">여러 길을 동시에 묶어 더 빠름</text>
  <rect x="10" y="146" width="700" height="34" rx="8" class="sk-box-muted"/>
  <text x="360" y="168" text-anchor="middle" class="sk-sub">기기가 옛날 거면 새 공유기를 사도 효과가 줄어요 — 바꾸기 전에 기기 사양 먼저</text>
</svg>
<figcaption>공유기만 새것이면 반쪽이다 — 기기가 같은 세대를 지원해야 효과가 난다.</figcaption>
</figure>

## 한 줄 정리

> **가까우면 5GHz, 멀면 2.4GHz.** 6GHz는 6E 이상 기기끼리, 가까운 곳에서 빛납니다.
{: .prompt-info }

## 퀴즈

1. 와이파이 이름 뒤 '5G'의 뜻은? (5세대 이동통신 / 5GHz 주파수)
2. 벽 두 개 너머 먼 방에서 더 안정적인 쪽은? (2.4GHz / 6GHz)

<details markdown="1">
<summary>정답 보기</summary>

1. **5GHz 주파수** — 와이파이의 5G는 주파수 이름이에요.
2. **2.4GHz** — 가장 멀리, 벽을 잘 통과해요.

</details>

## 집에서 해보기: 우리 집 기기 와이파이 세대 확인

노트북의 와이파이 정보를 열어 보세요. 802.11ax라고 보이면 와이파이 6을 지원하는 겁니다.

1. **Windows**

   설정 → 네트워크 → Wi-Fi 속성 → 프로토콜

2. **Mac**

   Option 키를 누른 채 메뉴 막대의 와이파이 아이콘 클릭 → PHY 모드

> 802.11ax는 와이파이 6, 802.11be는 와이파이 7이에요.
{: .prompt-tip }

## 다음 편

- [우리 집 인터넷 해결사 EP.05 — 집이 넓을 때: 확장기 vs 메시 vs AP](/posts/home-ep05-mesh-extender-ap/)
  끝방까지 와이파이를 보내는 세 가지 방법을 비교해요.

- 시리즈 전체 목록: [우리 집 인터넷 해결사](/categories/우리-집-인터넷-해결사/)
