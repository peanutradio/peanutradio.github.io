---
title: "우리 집 인터넷 해결사 EP.05 — 집이 넓을 때: 확장기 vs 메시 vs AP"
date: 2026-12-09 08:15:00 +0900
categories: [Video Lectures, 우리 집 인터넷 해결사]
tags: [networking, lecture, hands-on]
description: 끝방까지 와이파이가 안 닿을 때 쓰는 확장기·메시·유선 AP의 원리와 장단점, 우리 집에 맞는 선택 기준을 정리한 약 4분 강의와 정리.
---

**싸고 간단한 건 확장기, 넓은 집은 메시, 벽에 랜선 단자가 있다면 유선 AP가 가장 확실합니다.** 와이파이가 안 닿는 방을 해결하는 세 가지 방법을 비교한 우리 집 인터넷 해결사 다섯 번째 편이에요. 약 4분, 4개 챕터의 강의입니다.

> 소리를 켜고 보세요. 약 4분짜리 영상입니다.
{: .prompt-tip }

## 강의 보기

{% include embed/youtube.html id='Djsys3YYtU8' %}

> 📺 **Peanut Radio AI** 유튜브 채널에서 보기: [채널](https://www.youtube.com/channel/UCvVodonuWF9nFdEJBGZ6vUg) · [우리 집 인터넷 해결사 재생목록](https://www.youtube.com/playlist?list=PLal6KLO_znWs) — 구독하면 새 강의를 먼저 받아 볼 수 있어요.
{: .prompt-info }

## 오늘의 질문

> 안방 끝에서는 와이파이가 한 칸입니다. 공유기를 하나 더 사면 해결될까요?

방법에 따라 달라요. 지난 4편에서는 2.4, 5, 6기가헤르츠의 차이와 와이파이 세대 표시를 배웠습니다. 이번에는 그 와이파이를 끝방까지 보내는 방법을 골라 볼게요.

| 챕터 | 내용 |
|---|---|
| 1. 와이파이 확장기 | 중간에서 신호를 받아 다시 뿌려 주는 친구 |
| 2. 메시 와이파이 | 공유기 여러 대가 한 팀으로 움직이기 |
| 3. 유선 AP | 랜선으로 이어서 속도 손해 없애기 |
| 4. 우리 집엔 뭐가 맞을까 | 집 모양과 예산에 따른 선택 기준 |

## 1. 와이파이 확장기: 말 전달해 주는 친구

확장기는 중간에서 공유기 신호를 받아 다시 뿌려 줍니다. 멀리 있는 친구에게 말을 전달해 주는 친구 같아요. 와이파이가 닿는 거리를 늘려 주는 가장 간단한 방법입니다.

- **좋은 점**

  값이 싸고 설치가 쉽습니다.

- **아쉬운 점**

  받으면서 동시에 보내야 해서 속도가 많이 줄 수 있어요. 받는 일과 보내는 일을 한 길로 번갈아 하니까, 몫이 절반쯤으로 줄어듭니다.

- **놓는 자리**

  공유기와 끝방의 딱 중간, 신호가 아직 괜찮은 자리에 둬야 효과가 있어요.

<figure class="sketch">
<svg viewBox="0 0 720 200" role="img" aria-label="공유기의 신호를 확장기가 받아서 다시 끝방으로 보낸다. 받기와 보내기를 같은 길로 번갈아 하므로 속도가 줄어든다">
  <defs>
    <marker id="home-ep05-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep05-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 확장기는 받고 다시 보낸다</text>
  <rect x="10" y="60" width="150" height="70" rx="8" class="sk-box"/>
  <text x="85" y="92" text-anchor="middle" class="sk-label">공유기</text>
  <text x="85" y="112" text-anchor="middle" class="sk-sub">신호의 출발점</text>
  <path d="M162,95 L268,95" class="sk-line" marker-end="url(#home-ep05-m1)"/>
  <text x="215" y="86" text-anchor="middle" class="sk-sub">받기</text>
  <rect x="270" y="50" width="180" height="90" rx="8" class="sk-box-accent"/>
  <text x="360" y="86" text-anchor="middle" class="sk-label">확장기</text>
  <text x="360" y="106" text-anchor="middle" class="sk-sub">받기·보내기를 번갈아</text>
  <text x="360" y="124" text-anchor="middle" class="sk-sub">중간 자리에 놓기</text>
  <path d="M452,95 L558,95" class="sk-line-accent" marker-end="url(#home-ep05-a1)"/>
  <text x="505" y="86" text-anchor="middle" class="sk-sub">보내기</text>
  <rect x="560" y="60" width="150" height="70" rx="8" class="sk-box"/>
  <text x="635" y="92" text-anchor="middle" class="sk-label">끝방</text>
  <text x="635" y="112" text-anchor="middle" class="sk-sub">속도는 절반쯤</text>
  <rect x="270" y="156" width="180" height="30" rx="8" class="sk-box-muted"/>
  <text x="360" y="176" text-anchor="middle" class="sk-sub">한 길을 나눠 쓰는 값</text>
</svg>
<figcaption>확장기는 거리를 늘려 주는 대신, 한 길을 나눠 쓰느라 속도를 내놓는다.</figcaption>
</figure>

## 2. 메시 와이파이: 한 팀으로 움직이는 공유기들

메시는 공유기 여러 대가 한 팀처럼 움직입니다. 와이파이 이름도 하나라서, 집 안을 걸어 다녀도 알아서 가까운 기기로 넘겨 줘요. 방을 옮길 때마다 와이파이를 다시 고를 필요가 없습니다.

- **전용 길이 있는 제품**

  기기끼리 따로 쓰는 전용 길이 있어서 속도 손해가 적어요.

- **전용 길이 없는 제품**

  확장기처럼 받기와 보내기를 나눠 써서 조금 느려질 수 있습니다.

값은 확장기보다 비싸지만, 넓은 집이나 복층에서 가장 편한 방법이에요.

## 3. 유선 AP: 가장 확실한 방법

방마다 벽에 랜선 단자가 있다면, 그 방에 무선 AP를 하나 더 두는 게 가장 확실합니다. 공유기와 AP 사이를 랜선이 이어 주니까 중간에서 속도가 줄지 않아요. 그래서 끝방에서도 공유기 옆과 거의 같은 속도가 나옵니다.

메시 제품도 랜선으로 이어 주면 같은 효과가 나요. 이것을 **유선 백홀**이라고 합니다. 새로 짓는 집이라면 방마다 랜선 단자를 미리 만들어 두는 것도 좋은 방법이에요.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="세 방법 비교. 확장기는 값이 싸고 설치가 쉽지만 속도가 줄 수 있고, 메시는 이름이 하나라 자동으로 넘겨 주며 넓은 집에 편하고, 유선 AP는 랜선으로 이어서 속도가 거의 줄지 않는다">
  <defs>
    <marker id="home-ep05-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 세 방법, 한눈에 비교</text>
  <rect x="10" y="36" width="220" height="170" rx="8" class="sk-box"/>
  <text x="120" y="64" text-anchor="middle" class="sk-label">확장기</text>
  <text x="120" y="96" text-anchor="middle" class="sk-sub">값이 싸고 설치가 쉬움</text>
  <text x="120" y="118" text-anchor="middle" class="sk-sub">받기·보내기를 나눠서</text>
  <text x="120" y="140" text-anchor="middle" class="sk-sub">속도가 많이 줄 수 있음</text>
  <text x="120" y="180" text-anchor="middle" class="sk-mono">끝방 하나만 약할 때</text>
  <rect x="250" y="36" width="220" height="170" rx="8" class="sk-box-accent"/>
  <text x="360" y="64" text-anchor="middle" class="sk-label">메시</text>
  <text x="360" y="96" text-anchor="middle" class="sk-sub">와이파이 이름이 하나</text>
  <text x="360" y="118" text-anchor="middle" class="sk-sub">걸어 다녀도 알아서 넘김</text>
  <text x="360" y="140" text-anchor="middle" class="sk-sub">확장기보다 비쌈</text>
  <text x="360" y="180" text-anchor="middle" class="sk-mono">넓은 집 · 복층</text>
  <rect x="490" y="36" width="220" height="170" rx="8" class="sk-box"/>
  <text x="600" y="64" text-anchor="middle" class="sk-label">유선 AP</text>
  <text x="600" y="96" text-anchor="middle" class="sk-sub">랜선으로 이어 줌</text>
  <text x="600" y="118" text-anchor="middle" class="sk-sub">중간에서 속도가 안 줄어듦</text>
  <text x="600" y="140" text-anchor="middle" class="sk-sub">단자가 있어야 함</text>
  <text x="600" y="180" text-anchor="middle" class="sk-mono">벽에 랜선 단자</text>
</svg>
<figcaption>정답은 하나가 아니라, 집 모양과 예산에 맞는 칸이 하나씩 있다.</figcaption>
</figure>

## 4. 우리 집엔 뭐가 맞을까

상황별로 고르면 이렇게 됩니다.

- **끝방 하나만 약하고 예산이 적다면**

  확장기가 맞아요.

- **넓은 집이나 2층이라면**

  메시가 좋습니다.

- **벽에 랜선 단자가 있다면**

  AP나, 랜선으로 이어 주는 메시가 좋아요.

사기 전에 해 볼 일이 두 가지 있습니다. 먼저 2편에서 배운 방법대로 공유기 자리부터 옮겨 보세요. 그것만으로 해결되는 집도 많습니다. 그리고 통신사 공유기라면 통신사 메시 상품이 있는지 먼저 물어보세요. 가장 싼 방법부터 하나씩 시도해 보는 게 좋습니다.

<figure class="sketch">
<svg viewBox="0 0 720 200" role="img" aria-label="공유기 자리를 먼저 옮겨 보고, 그래도 약하면 집 상황에 따라 확장기, 메시, 유선 AP 중에서 고른다">
  <defs>
    <marker id="home-ep05-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep05-a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 사기 전에, 싼 방법부터</text>
  <rect x="10" y="66" width="170" height="64" rx="8" class="sk-box-accent"/>
  <text x="95" y="94" text-anchor="middle" class="sk-label">공유기 자리 옮기기</text>
  <text x="95" y="114" text-anchor="middle" class="sk-sub">2편 방법 · 먼저 해 보기</text>
  <path d="M182,98 L238,98" class="sk-line-accent" marker-end="url(#home-ep05-a3)"/>
  <text x="210" y="88" text-anchor="middle" class="sk-sub">그래도 약하면</text>
  <rect x="240" y="34" width="200" height="40" rx="8" class="sk-box"/>
  <text x="340" y="59" text-anchor="middle" class="sk-label">끝방 하나·예산 적음</text>
  <rect x="240" y="80" width="200" height="40" rx="8" class="sk-box"/>
  <text x="340" y="105" text-anchor="middle" class="sk-label">넓은 집·2층</text>
  <rect x="240" y="126" width="200" height="40" rx="8" class="sk-box"/>
  <text x="340" y="151" text-anchor="middle" class="sk-label">벽에 랜선 단자</text>
  <path d="M442,54 L518,54" class="sk-line" marker-end="url(#home-ep05-m3)"/>
  <path d="M442,100 L518,100" class="sk-line" marker-end="url(#home-ep05-m3)"/>
  <path d="M442,146 L518,146" class="sk-line" marker-end="url(#home-ep05-m3)"/>
  <rect x="520" y="34" width="190" height="40" rx="8" class="sk-box"/>
  <text x="615" y="59" text-anchor="middle" class="sk-label">확장기</text>
  <rect x="520" y="80" width="190" height="40" rx="8" class="sk-box"/>
  <text x="615" y="105" text-anchor="middle" class="sk-label">메시</text>
  <rect x="520" y="126" width="190" height="40" rx="8" class="sk-box"/>
  <text x="615" y="151" text-anchor="middle" class="sk-label">AP 또는 유선 메시</text>
</svg>
<figcaption>장비를 사기 전에 자리부터 옮기고, 그다음에 집 모양에 맞춰 고른다.</figcaption>
</figure>

## 한 줄 정리

> **싸고 간단한 건 확장기, 넓은 집은 메시, 랜선 단자가 있다면 AP가 가장 확실합니다.**
{: .prompt-info }

## 퀴즈

1. 받으면서 다시 보내느라 속도가 줄기 쉬운 것은? (확장기 / 유선 AP)
2. 메시 와이파이의 장점은? (이름이 하나라 자동으로 넘겨 줌 / 랜선이 꼭 필요함)

<details markdown="1">
<summary>정답 보기</summary>

1. **확장기** — 같은 길을 받기와 보내기로 나눠 쓰기 때문이에요.
2. **이름이 하나라 자동으로 넘겨 줌** — 집 안을 다녀도 끊김 없이 이어 줘요.

</details>

## 집에서 해보기: 우리 집 와이파이 음영 지도 그리기

휴대폰이나 컴퓨터 브라우저에서 fast.com을 열고, 방마다 속도를 재 보세요. Windows와 Mac 모두 같은 방법이에요.

1. 집 평면도를 간단히 그려 보세요.
2. 방마다 속도를 재서 그림 위에 적어 보세요.

> 숫자가 확 떨어지는 방이 확장기나 메시가 필요한 곳입니다. 가장 낮은 방이 해결할 곳이에요.
{: .prompt-tip }

## 다음 편

- [우리 집 인터넷 해결사 EP.06 — 우리 집 공유기 보안 점검](/posts/home-ep06-router-security/)
  관리자 비밀번호, 아직 admin인가요? 비밀번호부터 바꿔 볼게요.

- 시리즈 전체 목록: [우리 집 인터넷 해결사](/categories/우리-집-인터넷-해결사/)
