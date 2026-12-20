---
title: "AI 에이전트 기초 EP.04 — AI에게 손을 달아 주기: 도구 사용"
date: 2026-12-19 08:15:00 +0900
categories: [Video Lectures, AI 에이전트 기초]
tags: [ai-agent, llm, automation, lecture]
description: AI가 검색·계산·메일 같은 도구를 쓰는 원리와 도구 설명서, 결과를 확인하는 습관까지 정리한 약 4분 강의와 정리.
---

**도구는 에이전트의 손입니다. AI는 부탁하고, 프로그램이 실행하고, 결과는 꼭 확인합니다.** AI가 말만 하던 단계를 넘어 직접 움직이는 원리를 다룹니다. 약 4분, 4개 챕터의 강의예요.

> 소리를 켜고 보세요. 약 4분짜리 영상입니다.
{: .prompt-tip }

## 강의 보기

{% include embed/youtube.html id='IRzqRJRRDFw' %}

> 📺 **Peanut Radio AI** 유튜브 채널에서 보기: [채널](https://www.youtube.com/channel/UCvVodonuWF9nFdEJBGZ6vUg) · [AI 에이전트 기초 재생목록](https://www.youtube.com/playlist?list=PLG_THLRZxcfU) — 구독하면 새 강의를 먼저 받아 볼 수 있어요.
{: .prompt-info }

## 오늘의 질문

> AI는 어떻게 오늘 날씨를 알까요?

AI가 배운 글에는 오늘 날씨가 없는데 말이에요. 답은 **도구**입니다. 지난 3편에서는 LLM이 다음 단어를 맞히는 기계이고, 그래서 환각이 생긴다는 걸 배웠어요. 오늘은 그 빈틈을 메우는 방법입니다.

| 챕터 | 내용 |
|---|---|
| 1. 두뇌만으로는 부족해요 | 배운 글만 아는 LLM, 그 빈틈을 메우는 도구 |
| 2. 도구 설명서 | 이름, 하는 일, 넣을 값을 적은 설명서 |
| 3. AI는 부탁하고, 프로그램이 실행해요 | 실제 실행은 옆의 프로그램이 한다 |
| 4. 결과를 확인하는 습관 | 결과를 그대로 믿지 않고, 마지막엔 사람이 승인 |

## 1. 두뇌만으로는 부족해요

LLM은 배운 시점까지의 글만 알고, 직접 계산하거나 인터넷을 볼 수는 없습니다. 그래서 오늘 날씨, 지금 주가, 우리 회사 일정은 혼자서는 모릅니다.

억지로 물어보면 그럴듯하게 지어낼 수도 있어요. 3편에서 본 환각이 그런 경우입니다.

이 빈틈을 메워 주는 게 도구예요. 1편에서 말한 에이전트의 손입니다. 손이 없으면, 아무리 똑똑해도 바깥세상의 새 정보는 알 수 없어요.

<figure class="sketch">
<svg viewBox="0 0 720 200" role="img" aria-label="두뇌만 있는 AI는 오늘 날씨나 주가 같은 바깥 정보를 알 수 없고, 도구라는 손을 달면 바깥세상에 닿을 수 있다">
  <defs>
    <marker id="agent-ep04-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="agent-ep04-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 두뇌에 손을 달면 바깥세상에 닿는다</text>
  <rect x="10" y="60" width="170" height="80" rx="8" class="sk-box"/>
  <text x="95" y="92" text-anchor="middle" class="sk-label">두뇌 (LLM)</text>
  <text x="95" y="114" text-anchor="middle" class="sk-sub">배운 시점까지의 글만 앎</text>
  <path d="M182,100 L270,100" class="sk-line" marker-end="url(#agent-ep04-m1)"/>
  <rect x="272" y="60" width="150" height="80" rx="8" class="sk-box-accent"/>
  <text x="347" y="92" text-anchor="middle" class="sk-label">도구 = 손</text>
  <text x="347" y="114" text-anchor="middle" class="sk-sub">검색 · 계산 · 메일</text>
  <path d="M424,100 L512,100" class="sk-line-accent" marker-end="url(#agent-ep04-a1)"/>
  <rect x="514" y="36" width="196" height="40" rx="8" class="sk-box"/>
  <text x="612" y="61" text-anchor="middle" class="sk-label">오늘 날씨</text>
  <rect x="514" y="82" width="196" height="40" rx="8" class="sk-box"/>
  <text x="612" y="107" text-anchor="middle" class="sk-label">지금 주가</text>
  <rect x="514" y="128" width="196" height="40" rx="8" class="sk-box"/>
  <text x="612" y="153" text-anchor="middle" class="sk-label">우리 회사 일정</text>
</svg>
<figcaption>아무리 똑똑한 두뇌도 손이 없으면 바깥세상의 새 정보는 알 수 없다.</figcaption>
</figure>

## 2. 도구 설명서

AI에게 도구를 쥐여 줄 때는 설명서를 같이 줍니다. 담기는 내용은 세 가지예요.

- **도구 이름**

  어떤 도구인지 부르는 이름입니다.

- **하는 일**

  이 도구가 무엇을 하는지 적습니다.

- **넣어야 할 값**

  쓰려면 무엇을 넣어야 하는지 적어요.

예를 들면 이런 식이에요. 날씨 조회 도구, 도시 이름을 넣으면 내일 강수확률을 알려 줌.

AI는 이 설명서만 보고 언제 이 도구가 필요한지 판단합니다. 그래서 설명서를 잘 쓸수록 AI가 언제 어떤 도구를 써야 할지 잘 골라요. 설명서가 애매하면 엉뚱한 도구를 고르거나, 필요한 값을 빼먹기 쉽습니다.

## 3. AI는 부탁하고, 프로그램이 실행해요

중요한 점이 있습니다. **AI가 직접 도구를 실행하는 게 아니에요.**

AI가 "날씨 조회 도구를, 서울로 써 줘"라고 부탁하면, 옆의 프로그램이 실제로 실행하고 결과를 AI에게 돌려줍니다. 서버에 연결하고 버튼을 누르는 건 전부 프로그램 쪽 일이에요.

AI는 그 결과를 읽고 다음 행동을 정합니다. 1편의 생각, 행동, 관찰 고리가 바로 이거예요. 필요하면 이 고리를 몇 번이고 돌면서 도구를 여러 개 이어 씁니다.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="AI가 날씨 조회 도구를 서울로 써 달라고 부탁하면 옆의 프로그램이 실제로 실행해 결과를 돌려주고, AI는 결과를 읽고 다음 행동을 정한다">
  <defs>
    <marker id="agent-ep04-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="agent-ep04-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② AI는 부탁하고, 프로그램이 실행한다</text>
  <rect x="10" y="60" width="190" height="100" rx="8" class="sk-box"/>
  <text x="105" y="94" text-anchor="middle" class="sk-label">AI</text>
  <text x="105" y="116" text-anchor="middle" class="sk-sub">결과를 읽고</text>
  <text x="105" y="134" text-anchor="middle" class="sk-sub">다음 행동을 정함</text>
  <path d="M202,88 L308,88" class="sk-line-accent" marker-end="url(#agent-ep04-a2)"/>
  <text x="255" y="78" text-anchor="middle" class="sk-sub">부탁</text>
  <path d="M308,134 L202,134" class="sk-line" marker-end="url(#agent-ep04-m2)"/>
  <text x="255" y="152" text-anchor="middle" class="sk-sub">결과</text>
  <rect x="310" y="60" width="190" height="100" rx="8" class="sk-box-accent"/>
  <text x="405" y="94" text-anchor="middle" class="sk-label">옆의 프로그램</text>
  <text x="405" y="116" text-anchor="middle" class="sk-sub">서버에 연결하고</text>
  <text x="405" y="134" text-anchor="middle" class="sk-sub">실제로 실행함</text>
  <path d="M502,110 L588,110" class="sk-line" marker-end="url(#agent-ep04-m2)"/>
  <rect x="590" y="72" width="120" height="76" rx="8" class="sk-box"/>
  <text x="650" y="106" text-anchor="middle" class="sk-label">날씨 조회</text>
  <text x="650" y="126" text-anchor="middle" class="sk-sub">서울</text>
  <rect x="10" y="184" width="700" height="34" rx="8" class="sk-box-muted"/>
  <text x="360" y="206" text-anchor="middle" class="sk-sub">필요하면 이 고리를 몇 번이고 돌며 도구를 여러 개 이어 쓴다</text>
</svg>
<figcaption>AI는 말로 요청만 하고, 실제로 손을 움직이는 건 프로그램이다.</figcaption>
</figure>

## 4. 결과를 확인하는 습관

도구를 쓰면 환각이 줄지만, 도구 결과가 틀리거나 비어 있을 수도 있습니다. 그래서 결과를 그대로 믿지 않고 한 번 더 살펴보는 단계가 필요해요.

좋은 에이전트는 결과가 이상하면 다시 확인하거나, 모르겠다고 말하게 만듭니다. 예를 들어 날씨 결과가 비어 있으면 지어내지 말고 다시 조회하게 하는 거예요.

그리고 메일 보내기처럼 실제로 일이 벌어지는 도구는, 1편에서 말한 대로 **사람이 마지막에 승인**합니다. 도구가 많아질수록 이 승인 단계가 더 중요해져요.

<figure class="sketch">
<svg viewBox="0 0 720 200" role="img" aria-label="도구 결과가 비어 있거나 이상하면 다시 조회하거나 모른다고 말하고, 메일 보내기처럼 실제로 일이 벌어지는 도구는 사람이 마지막에 승인한다">
  <defs>
    <marker id="agent-ep04-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="agent-ep04-a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 도구 결과는 한 번 더 살펴본다</text>
  <rect x="10" y="70" width="150" height="64" rx="8" class="sk-box"/>
  <text x="85" y="98" text-anchor="middle" class="sk-label">도구 결과</text>
  <text x="85" y="118" text-anchor="middle" class="sk-sub">틀리거나 빌 수 있음</text>
  <path d="M162,102 L218,102" class="sk-line" marker-end="url(#agent-ep04-m3)"/>
  <rect x="220" y="70" width="150" height="64" rx="8" class="sk-box-accent"/>
  <text x="295" y="98" text-anchor="middle" class="sk-label">확인 단계</text>
  <text x="295" y="118" text-anchor="middle" class="sk-sub">이상하면 다시 확인</text>
  <path d="M372,102 L428,102" class="sk-line-accent" marker-end="url(#agent-ep04-a3)"/>
  <rect x="430" y="36" width="280" height="40" rx="8" class="sk-box"/>
  <text x="570" y="61" text-anchor="middle" class="sk-label">비었으면 다시 조회, 모르면 모른다고</text>
  <rect x="430" y="92" width="280" height="40" rx="8" class="sk-box"/>
  <text x="570" y="117" text-anchor="middle" class="sk-label">메일 보내기 → 사람이 마지막에 승인</text>
  <rect x="10" y="150" width="700" height="34" rx="8" class="sk-box-muted"/>
  <text x="360" y="172" text-anchor="middle" class="sk-sub">도구가 많아질수록 승인 단계가 더 중요해진다</text>
</svg>
<figcaption>도구를 쓴다고 끝이 아니다 — 결과를 확인하고, 실제로 일이 벌어지는 건 사람이 승인한다.</figcaption>
</figure>

## 한 줄 정리

> **도구 = 에이전트의 손.** AI는 **부탁**, 프로그램이 **실행**, 결과는 **확인**.
{: .prompt-info }

## 퀴즈

1. 도구를 실제로 실행하는 쪽은? (AI 모델 / 옆의 프로그램)
2. AI가 언제 어떤 도구를 쓸지 고르는 데 도움이 되는 것은? (도구 설명서 / 큰 글씨)

<details markdown="1">
<summary>정답 보기</summary>

1. **옆의 프로그램** — AI는 요청만 하고 실행은 프로그램이 해요.
2. **도구 설명서** — 이름·설명·입력값이 분명할수록 잘 골라요.

</details>

## 집에서 해보기: 내 업무용 도구 설명서 써 보기

메모장 한 장이면 충분합니다.

1. 내 업무에서 AI에게 맡기고 싶은 도구 세 개를 골라 보세요.
2. 도구마다 이름, 하는 일, 넣을 값, 돌려줄 값 네 칸을 적어 보세요.

> 예) '재고 조회 — 품목 코드를 넣으면 현재 수량을 돌려줌'. 세 개만 써 보세요.
{: .prompt-tip }

## 다음 편

- [AI 에이전트 기초 EP.05 — MCP란? AI의 USB-C](/posts/agent-ep05-mcp/)
  도구를 한 번만 만들면 여러 AI에서 쓸 수 있게 해 주는 표준, MCP를 알아봅니다.

- 시리즈 전체 목록: [AI 에이전트 기초](/categories/ai-에이전트-기초/)
