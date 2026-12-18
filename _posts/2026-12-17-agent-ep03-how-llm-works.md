---
title: "AI 에이전트 기초 EP.03 — LLM은 어떻게 말을 할까"
date: 2026-12-17 08:15:00 +0900
categories: [Video Lectures, AI 에이전트 기초]
tags: [llm, ai-agent, lecture]
description: LLM이 다음 단어를 맞히는 기계라는 것과 토큰, 컨텍스트 창, 환각이 생기는 이유를 정리한 약 4분 강의와 정리.
---

**LLM은 다음에 올 단어를 맞히는 기계입니다. 토큰으로 읽고, 책상 크기만큼만 기억하고, 그럴듯한 거짓말(환각)도 할 수 있어요.** AI 에이전트 기초 세 번째 시간입니다. 약 4분, 4개 챕터의 강의예요.

> 소리를 켜고 보세요. 약 4분짜리 영상입니다.
{: .prompt-tip }

## 강의 보기

{% include embed/youtube.html id='Ay9-NSw1wYI' %}

> 📺 **Peanut Radio AI** 유튜브 채널에서 보기: [채널](https://www.youtube.com/channel/UCvVodonuWF9nFdEJBGZ6vUg) · [AI 에이전트 기초 재생목록](https://www.youtube.com/playlist?list=PLG_THLRZxcfU) — 구독하면 새 강의를 먼저 받아 볼 수 있어요.
{: .prompt-info }

## 오늘의 질문

> AI는 정말 생각을 하고 말하는 걸까요?

사실 AI가 하는 일은 하나, 다음 단어 맞히기입니다. 지난 2편에서는 역할, 맥락, 형식, 예시로 프롬프트를 잘 쓰는 법을 배웠어요. 이번에는 그 프롬프트를 받은 LLM 안에서 무슨 일이 벌어지는지 봅니다.

| 챕터 | 내용 |
|---|---|
| 1. 다음 단어 맞히기 | 가장 그럴듯한 다음 말을 고르는 일의 반복 |
| 2. 토큰: AI가 글을 자르는 단위 | 글자도 단어도 아닌 조각, 그리고 요금 |
| 3. 컨텍스트 창: 한 번에 볼 수 있는 책상 크기 | 책상 밖으로 밀려난 앞부분은 잊는다 |
| 4. 환각: 그럴듯한 거짓말 | 모르는 것도 아는 것처럼, 그래서 확인 |

## 1. 다음 단어 맞히기

LLM은 거대 언어 모델의 줄임말입니다. "오늘 날씨가 참" 다음에 올 말은 뭘까요? 좋네요, 덥네요, 춥네요. 이렇게 가장 그럴듯한 다음 말을 고르는 게 LLM의 일이에요.

후보마다 점수가 있고, 대개 점수가 높은 말을 고르지만 가끔은 다른 말도 고릅니다. 엄청난 양의 글을 읽고 배웠기 때문에, 한 단어씩 고르는 걸 이어 가면 긴 문장과 글이 됩니다. 그래서 같은 질문에도 답이 조금씩 달라질 수 있어요.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="오늘 날씨가 참 다음에 올 후보로 좋네요, 덥네요, 춥네요가 있고 점수가 높은 말을 대개 고르며, 고른 말이 이어져 문장이 된다">
  <defs>
    <marker id="agent-ep03-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="agent-ep03-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 다음 말 후보에 점수를 매기고, 하나 고른다</text>
  <rect x="10" y="80" width="190" height="64" rx="8" class="sk-box"/>
  <text x="105" y="108" text-anchor="middle" class="sk-label">오늘 날씨가 참</text>
  <text x="105" y="128" text-anchor="middle" class="sk-sub">지금까지의 글</text>
  <path d="M202,112 L268,112" class="sk-line" marker-end="url(#agent-ep03-m1)"/>
  <rect x="270" y="36" width="200" height="40" rx="8" class="sk-box-accent"/>
  <text x="370" y="61" text-anchor="middle" class="sk-label">좋네요</text>
  <rect x="270" y="90" width="200" height="40" rx="8" class="sk-box"/>
  <text x="370" y="115" text-anchor="middle" class="sk-label">덥네요</text>
  <rect x="270" y="144" width="200" height="40" rx="8" class="sk-box"/>
  <text x="370" y="169" text-anchor="middle" class="sk-label">춥네요</text>
  <text x="370" y="208" text-anchor="middle" class="sk-sub">후보마다 점수가 있다</text>
  <path d="M472,112 L538,112" class="sk-line-accent" marker-end="url(#agent-ep03-a1)"/>
  <rect x="540" y="80" width="170" height="64" rx="8" class="sk-box-accent"/>
  <text x="625" y="108" text-anchor="middle" class="sk-label">하나 고르기</text>
  <text x="625" y="128" text-anchor="middle" class="sk-sub">대개 높은 점수, 가끔 다른 말</text>
</svg>
<figcaption>LLM이 쓰는 긴 글은, 가장 그럴듯한 다음 말 고르기를 이어 붙인 결과다.</figcaption>
</figure>

## 2. 토큰: AI가 글을 자르는 단위

AI는 글을 글자나 단어가 아니라 **토큰**이라는 조각으로 잘라서 읽습니다. 토큰은 단어 하나일 때도 있고, 단어의 한 조각일 때도 있어요.

한국어는 영어보다 같은 내용에 토큰이 더 많이 드는 편이에요. 같은 뜻이라도 한국어가 조각이 더 많아서, 같은 돈으로 읽을 수 있는 양이 조금 줄어요.

AI 서비스 요금과 길이 제한은 대부분 이 토큰 수로 계산됩니다. 긴 자료를 붙일수록 토큰이 늘고, 그만큼 비용도 늘어나요.

## 3. 컨텍스트 창: 한 번에 볼 수 있는 책상 크기

컨텍스트 창은 AI가 한 번에 펼쳐 볼 수 있는 **책상 크기**예요. 책상이 넓을수록 한 번에 더 많은 자료를 펼쳐 볼 수 있습니다.

대화가 너무 길어지거나 자료를 많이 붙이면, 책상 밖으로 밀려난 앞부분은 잊어버립니다. 그래서 아주 긴 대화 끝에 처음에 말한 조건을 놓치는 일이 생겨요. 긴 작업은 중요한 내용을 요약해서 다시 알려 주는 게 좋습니다.

<figure class="sketch">
<svg viewBox="0 0 720 210" role="img" aria-label="대화가 길어지면 앞부분은 책상 밖으로 밀려나 잊히고, 책상 위에 남은 최근 내용만 AI가 볼 수 있다. 중요한 내용은 요약해서 다시 알려 준다">
  <defs>
    <marker id="agent-ep03-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="agent-ep03-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 책상 밖으로 밀려난 앞부분은 잊는다</text>
  <rect x="10" y="50" width="200" height="80" rx="8" class="sk-box-muted"/>
  <text x="110" y="84" text-anchor="middle" class="sk-label">대화의 앞부분</text>
  <text x="110" y="106" text-anchor="middle" class="sk-sub">처음에 말한 조건</text>
  <rect x="230" y="36" width="480" height="110" rx="10" class="sk-box-accent"/>
  <text x="470" y="58" text-anchor="middle" class="sk-label">컨텍스트 창 = 책상</text>
  <rect x="246" y="74" width="214" height="56" rx="8" class="sk-box"/>
  <text x="353" y="106" text-anchor="middle" class="sk-label">최근 대화·붙인 자료</text>
  <rect x="476" y="74" width="218" height="56" rx="8" class="sk-box"/>
  <text x="585" y="106" text-anchor="middle" class="sk-label">요약해서 다시 알려 준 것</text>
  <path d="M212,90 L228,90" class="sk-line" marker-end="url(#agent-ep03-m2)"/>
  <text x="110" y="150" text-anchor="middle" class="sk-sub">밀려나서 잊힘</text>
  <rect x="230" y="166" width="480" height="34" rx="8" class="sk-box"/>
  <text x="470" y="188" text-anchor="middle" class="sk-sub">긴 작업은 중요한 내용을 요약해서 다시 알려 주기</text>
</svg>
<figcaption>AI의 기억은 책상 크기만큼이라, 중요한 조건은 다시 책상 위에 올려 줘야 한다.</figcaption>
</figure>

## 4. 환각: 그럴듯한 거짓말

LLM은 '사실'이 아니라 '그럴듯한 말'을 고릅니다. 그래서 모르는 것도 아는 것처럼 지어낼 수 있어요. 이걸 **환각**이라고 합니다. 말투가 자신 있다고 해서 사실이라는 뜻은 아니에요.

특히 숫자, 날짜, 사람 이름, 출처 링크는 꼭 원문으로 확인하세요. 확인할 땐 AI가 준 링크 말고, 직접 검색해서 원문을 찾는 게 안전해요.

이 약점을 메우는 방법이 4편의 도구 사용과 7편의 RAG입니다. 그전까지는 AI의 답을 초안으로 보고, 중요한 건 사람이 한 번 더 확인하는 게 좋습니다.

<figure class="sketch">
<svg viewBox="0 0 720 190" role="img" aria-label="AI의 답에 든 숫자, 날짜, 사람 이름, 출처 링크는 AI가 준 링크가 아니라 직접 검색한 원문으로 확인한 뒤에 쓴다">
  <defs>
    <marker id="agent-ep03-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="agent-ep03-a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ AI의 답은 초안, 원문으로 확인하고 쓴다</text>
  <rect x="10" y="50" width="200" height="90" rx="8" class="sk-box"/>
  <text x="110" y="80" text-anchor="middle" class="sk-label">AI의 답 = 초안</text>
  <text x="110" y="102" text-anchor="middle" class="sk-sub">숫자 · 날짜 · 이름</text>
  <text x="110" y="120" text-anchor="middle" class="sk-sub">출처 링크</text>
  <path d="M212,95 L278,95" class="sk-line-accent" marker-end="url(#agent-ep03-a3)"/>
  <rect x="280" y="50" width="220" height="90" rx="8" class="sk-box-accent"/>
  <text x="390" y="82" text-anchor="middle" class="sk-label">직접 검색해서 원문 확인</text>
  <text x="390" y="104" text-anchor="middle" class="sk-sub">AI가 준 링크 말고</text>
  <path d="M502,95 L568,95" class="sk-line" marker-end="url(#agent-ep03-m3)"/>
  <rect x="570" y="50" width="140" height="90" rx="8" class="sk-box"/>
  <text x="640" y="100" text-anchor="middle" class="sk-label">확인 후 사용</text>
</svg>
<figcaption>자신 있는 말투는 근거가 아니다 — 확인은 사람의 몫이다.</figcaption>
</figure>

## 한 줄 정리

> **LLM은 다음 단어를 맞히는 기계입니다.** 토큰으로 읽고, 책상 크기만큼 기억하고, 그럴듯한 거짓말을 할 수 있으니 꼭 확인하세요.
{: .prompt-info }

## 퀴즈

1. AI가 글을 잘라 읽는 단위는? (토큰 / 픽셀)
2. AI가 알려 준 통계 숫자, 어떻게 해야 할까요? (그대로 보고서에 쓴다 / 원문으로 확인한다)

<details markdown="1">
<summary>정답 보기</summary>

1. **토큰** — 요금과 길이 제한도 토큰으로 계산돼요.
2. **원문으로 확인한다** — 환각일 수 있으니 숫자·날짜·출처는 꼭 확인해요.

</details>

## 집에서 해보기: 환각 찾기 놀이

AI 앱 하나면 충분합니다.

1. 내가 잘 아는 분야에 대해 "○○○의 대표 논문 3개와 링크를 알려 줘"라고 물어보세요.
2. 답에 나온 링크를 하나씩 직접 열어 보고, 진짜가 몇 개인지 세어 보세요.

> 잘 아는 분야로 물어봐야 틀린 곳이 눈에 잘 보여요. 링크·숫자는 하나씩 직접 열어 확인해 보세요.
{: .prompt-tip }

## 다음 편

- [AI 에이전트 기초 EP.04 — AI에게 손을 달아 주기: 도구 사용](/posts/agent-ep04-tool-use/)
  말만 하던 AI가 직접 검색하고 계산합니다.

- 시리즈 전체 목록: [AI 에이전트 기초](/categories/ai-에이전트-기초/)
