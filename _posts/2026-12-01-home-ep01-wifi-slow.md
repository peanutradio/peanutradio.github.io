---
title: "우리 집 인터넷 해결사 EP.01 — 와이파이가 느린 진짜 이유"
date: 2026-12-01 19:16:00 +0900
categories: [Video Lectures, 우리 집 인터넷 해결사]
tags: [networking, lecture, hands-on]
description: 요금은 500메가인데 와이파이는 왜 느릴까, 거리·벽, 주파수, 이웃 간섭, 동시 접속, 공유기까지 다섯 가지 원인을 정리한 약 4분 강의와 정리.
---

**와이파이가 느린 이유는 하나가 아닙니다. 거리와 벽, 주파수 선택, 이웃 간섭, 동시 접속, 그리고 공유기 성능, 다섯 가지를 하나씩 의심해 보세요.** 집에서 겪는 인터넷 문제를 직접 해결해 보는 시리즈의 첫 시간입니다. 약 4분, 4개 챕터의 강의예요.

> 소리를 켜고 보세요. 약 4분짜리 영상입니다.
{: .prompt-tip }

## 강의 보기

{% include embed/youtube.html id='Vw2ZgmhY73I' %}

> 📺 **Peanut Radio AI** 유튜브 채널에서 보기: [채널](https://www.youtube.com/channel/UCvVodonuWF9nFdEJBGZ6vUg) · [우리 집 인터넷 해결사 재생목록](https://www.youtube.com/playlist?list=PLal6KLO_znWs) — 구독하면 새 강의를 먼저 받아 볼 수 있어요.
{: .prompt-info }

## 오늘의 질문

> 인터넷 요금은 500메가인데, 와이파이는 왜 이렇게 느릴까요?

범인은 하나가 아닙니다. 다섯 명의 용의자를 차례로 만나 봅니다.

| 챕터 | 내용 |
|---|---|
| 1. 거리와 벽 (00:22) | 전파는 멀어질수록, 벽을 지날수록 약해져요 |
| 2. 2.4GHz와 5GHz (00:57) | 멀리 가는 길과 빠른 길 |
| 3. 이웃 간섭과 동시 접속 (01:29) | 같은 하늘길을 나눠 쓰니 길이 막혀요 |
| 4. 요금제 속도와 공유기 (02:16) | 요금제 숫자와 공유기 성능, 진짜 원인 찾는 법 |

## 1. 거리와 벽: 전파는 벽을 만나면 약해져요

와이파이는 공유기에서 퍼져 나가는 전파입니다. 라디오처럼요. 전파는 멀어질수록, 벽을 지날수록 약해지는데, 특히 콘크리트 벽, 철문, 물이 가득한 어항이 큰 장애물이에요.

공유기 옆은 네 칸, 벽 하나 너머는 두 칸, 가장 먼 방은 한 칸입니다. 신호가 약해지면 기기는 실수 없이 받으려고 일부러 천천히 주고받아요. 그래서 느려집니다. 첫 번째 범인은 거리와 벽입니다.

<figure class="sketch">
<svg viewBox="0 0 720 200" role="img" aria-label="공유기 옆은 신호 네 칸, 벽 하나 너머는 두 칸, 가장 먼 방은 한 칸으로 신호가 약해진다">
  <defs>
    <marker id="home-ep01-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep01-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 멀어지고 벽을 지날수록 신호가 약해진다</text>
  <rect x="10" y="60" width="150" height="80" rx="8" class="sk-box-accent"/>
  <text x="85" y="92" text-anchor="middle" class="sk-label">공유기 옆</text>
  <text x="85" y="114" text-anchor="middle" class="sk-sub">신호 네 칸</text>
  <path d="M164,100 L254,100" class="sk-line-accent" marker-end="url(#home-ep01-a1)"/>
  <rect x="256" y="60" width="16" height="80" rx="3" class="sk-box-muted"/>
  <text x="264" y="156" text-anchor="middle" class="sk-sub">벽</text>
  <path d="M276,100 L316,100" class="sk-line" marker-end="url(#home-ep01-m1)"/>
  <rect x="320" y="60" width="150" height="80" rx="8" class="sk-box"/>
  <text x="395" y="92" text-anchor="middle" class="sk-label">벽 하나 너머</text>
  <text x="395" y="114" text-anchor="middle" class="sk-sub">신호 두 칸</text>
  <path d="M474,100 L546,100" class="sk-line" marker-end="url(#home-ep01-m1)"/>
  <rect x="550" y="60" width="150" height="80" rx="8" class="sk-box-muted"/>
  <text x="625" y="92" text-anchor="middle" class="sk-label">가장 먼 방</text>
  <text x="625" y="114" text-anchor="middle" class="sk-sub">신호 한 칸</text>
</svg>
<figcaption>신호가 약해지면 기기가 일부러 천천히 주고받는다 — 느림의 첫 범인은 거리와 벽이다.</figcaption>
</figure>

## 2. 2.4GHz와 5GHz: 멀리 가는 길과 빠른 길

요즘 공유기는 길이 두 개입니다. 2.4기가헤르츠와 5기가헤르츠예요.

- **2.4GHz는 시골길**

  멀리까지, 벽 너머까지 가지만 느립니다.

- **5GHz는 고속도로**

  빠르지만 멀리 못 가고 벽에 약합니다.

공유기 가까이에서는 5기가, 먼 방에서는 2.4기가를 쓰세요. 와이파이 이름에 5G가 붙은 걸 고르면 됩니다. 두 번째 범인은 주파수 선택입니다.

<figure class="sketch">
<svg viewBox="0 0 720 190" role="img" aria-label="2.4GHz는 멀리 가고 벽 너머까지 가지만 느린 시골길, 5GHz는 빠르지만 멀리 못 가고 벽에 약한 고속도로">
  <defs>
    <marker id="home-ep01-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep01-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 길이 두 개 — 가까우면 5GHz, 멀면 2.4GHz</text>
  <rect x="10" y="44" width="230" height="110" rx="8" class="sk-box"/>
  <text x="125" y="72" text-anchor="middle" class="sk-label">공유기</text>
  <text x="125" y="94" text-anchor="middle" class="sk-sub">길이 두 개를 열어 둠</text>
  <path d="M242,74 L318,74" class="sk-line-accent" marker-end="url(#home-ep01-a2)"/>
  <path d="M242,124 L318,124" class="sk-line" marker-end="url(#home-ep01-m2)"/>
  <rect x="320" y="44" width="390" height="46" rx="8" class="sk-box-accent"/>
  <text x="515" y="64" text-anchor="middle" class="sk-label"><tspan class="sk-mono">5GHz</tspan> · 고속도로</text>
  <text x="515" y="82" text-anchor="middle" class="sk-sub">빠르지만 멀리 못 가고 벽에 약해요</text>
  <rect x="320" y="104" width="390" height="46" rx="8" class="sk-box"/>
  <text x="515" y="124" text-anchor="middle" class="sk-label"><tspan class="sk-mono">2.4GHz</tspan> · 시골길</text>
  <text x="515" y="142" text-anchor="middle" class="sk-sub">멀리, 벽 너머까지 가지만 느려요</text>
</svg>
<figcaption>빠른 길과 멀리 가는 길은 다르다 — 거리에 맞는 길을 골라야 한다.</figcaption>
</figure>

## 3. 이웃 간섭과 동시 접속: 길이 막혀요

아파트에서 와이파이 목록을 열면 이웃 공유기가 수십 개 보이죠. 모두 같은 하늘길을 나눠 씁니다. 2.4기가는 전자레인지, 블루투스와도 길을 같이 써요. 전자레인지를 돌리면 와이파이가 끊기는 이유입니다. 전자레인지를 돌릴 땐 5기가로 바꾸면 훨씬 덜 끊깁니다. 세 번째 범인은 이웃 간섭입니다.

우리 집 안에서도 나눠 씁니다. 폰, 노트북, TV, 태블릿이 한꺼번에 영상을 보면 한 대에 돌아가는 몫이 줄어들어요. 네 대가 같이 보면 한 대 몫은 4분의 1로 줄어듭니다. 네 번째 범인은 동시 접속입니다.

## 4. 요금제 속도와 공유기

500메가 요금제는 집 앞까지 들어오는 길이 최대 500메가라는 뜻입니다. 와이파이를 거치면 좋은 조건에서도 절반 정도 나오는 경우가 흔해요. 공유기가 오래됐다면 공유기가 병목일 수도 있습니다. 다섯 번째 범인은 공유기 성능입니다. 이제 다섯 명을 다 만났어요.

진짜 원인을 찾으려면 랜선으로 한 번, 와이파이로 한 번 재 보세요.

<figure class="sketch">
<svg viewBox="0 0 720 210" role="img" aria-label="랜선으로 한 번, 와이파이로 한 번 속도를 재서, 둘 다 느리면 통신사, 와이파이만 느리면 우리 집 문제로 판단한다">
  <defs>
    <marker id="home-ep01-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep01-a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 랜선과 와이파이, 두 번 재면 범인 구역이 보인다</text>
  <rect x="10" y="70" width="190" height="70" rx="8" class="sk-box"/>
  <text x="105" y="98" text-anchor="middle" class="sk-label">속도 재기</text>
  <text x="105" y="120" text-anchor="middle" class="sk-sub">랜선 한 번 · 와이파이 한 번</text>
  <path d="M202,90 L288,60" class="sk-line" marker-end="url(#home-ep01-m3)"/>
  <path d="M202,120 L288,150" class="sk-line-accent" marker-end="url(#home-ep01-a3)"/>
  <rect x="290" y="34" width="420" height="52" rx="8" class="sk-box"/>
  <text x="500" y="56" text-anchor="middle" class="sk-label">둘 다 느리다 → 통신사</text>
  <text x="500" y="75" text-anchor="middle" class="sk-sub">집까지 들어오는 길부터 느린 것</text>
  <rect x="290" y="124" width="420" height="52" rx="8" class="sk-box-accent"/>
  <text x="500" y="146" text-anchor="middle" class="sk-label">와이파이만 느리다 → 우리 집 문제</text>
  <text x="500" y="165" text-anchor="middle" class="sk-sub">다섯 용의자를 하나씩 의심해 보기</text>
</svg>
<figcaption>랜선은 빠른데 와이파이만 느리다면, 범인은 우리 집 안에 있다.</figcaption>
</figure>

## 한 줄 정리

> **거리·벽, 주파수, 이웃 간섭, 동시 접속, 공유기 — 이 다섯을 하나씩 의심하세요.** 와이파이가 느린 이유는 하나가 아닙니다.
{: .prompt-info }

## 퀴즈

1. 공유기와 같은 방에서 영상을 볼 때 더 빠른 쪽은? (2.4GHz / 5GHz)
2. 랜선은 빠른데 와이파이만 느리다면? (통신사 문제 / 우리 집 와이파이 문제)

<details markdown="1">
<summary>정답 보기</summary>

1. **5GHz** — 가까우면 고속도로인 5GHz가 빨라요. 멀리 갈수록 2.4GHz가 유리해요.
2. **우리 집 와이파이 문제** — 랜선이 빠르면 집까지 들어오는 길은 멀쩡해요. 와이파이 구간을 의심하세요.

</details>

## 집에서 해보기: 우리 집 와이파이 속도 지도 만들기

휴대폰이나 컴퓨터 브라우저 주소창에 `fast.com`을 입력하세요.

1. 공유기 옆에서 속도를 재 보세요.
2. 가장 먼 방과 화장실에서도 재 보세요.

> 숫자가 얼마나 차이 나는지가 오늘의 단서예요. 차이가 크면 거리와 벽이 범인입니다.
{: .prompt-tip }

## 다음 편

- [우리 집 인터넷 해결사 EP.02 — 공유기 자리만 바꿔도 빨라진다](/posts/home-ep02-router-placement/)
  돈 한 푼 안 들이고 속도를 올리는 첫 번째 방법, 공유기 자리 찾기를 해 봅니다.

- 시리즈 전체 목록: [우리 집 인터넷 해결사](/categories/우리-집-인터넷-해결사/)
