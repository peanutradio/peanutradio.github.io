---
title: "AI 에이전트 기초 EP.08 — 알아서 일하는 AI: 스케줄과 트리거"
date: 2026-12-23 19:15:00 +0900
categories: [Video Lectures, AI 에이전트 기초]
tags: [ai-agent, automation, llm, lecture]
description: 정해진 시간에 도는 스케줄, 사건에 반응하는 트리거, 기록과 실패 알림, 작게 시작하는 법을 배우는 약 4분 강의와 정리.
---

**AI는 부르지 않아도 일할 수 있습니다. 시간을 정해 주면 스케줄, 사건을 정해 주면 트리거예요. 기록을 남기고, 실패는 크게 알리게 만드세요.** 제 맥미니 AI 비서가 실제로 일하는 방식으로 풀어 본 AI 에이전트 기초 8편입니다. 약 4분, 4개 챕터의 강의예요.

> 소리를 켜고 보세요. 약 4분짜리 영상입니다.
{: .prompt-tip }

## 강의 보기

{% include embed/youtube.html id='KVPsYZ2NXGs' %}

> 📺 **Peanut Radio AI** 유튜브 채널에서 보기: [채널](https://www.youtube.com/channel/UCvVodonuWF9nFdEJBGZ6vUg) · [AI 에이전트 기초 재생목록](https://www.youtube.com/playlist?list=PLG_THLRZxcfU) — 구독하면 새 강의를 먼저 받아 볼 수 있어요.
{: .prompt-info }

## 오늘의 질문

> AI 비서가 내가 부르기 전에 먼저 일을 해 놓을 수 있을까요?

네, 시간과 사건을 정해 주면 됩니다. 지난 7편에서는 내 문서로 답하게 만드는 오픈북 시험, RAG를 배웠어요.

| 챕터 | 내용 |
|---|---|
| 1. 스케줄: 정해진 시간에 (00:20) | 알람시계처럼 시간을 맞춰 두기 |
| 2. 트리거: 무슨 일이 생기면 (00:56) | 메일·파일·가격 같은 사건이 방아쇠 |
| 3. 기록과 실패 알림 (01:30) | 무엇을 했는지 남기고, 실패는 크게 알리기 |
| 4. 처음 만들 때는 작게 (02:08) | 읽기부터 시작해 맡기는 일을 한 칸씩 늘리기 |
| 정리 · 퀴즈 · 집에서 해보기 (02:47) | 한 줄 정리와 자동화 후보 찾기 |

## 1. 스케줄: 정해진 시간에

첫 번째 방법은 스케줄입니다. 매일 아침 7시, 매주 월요일 9시처럼 시간을 정해 두는 거예요. 알람시계를 맞춰 두는 것과 같습니다.

제 맥미니 AI 비서는 매일 아침 7시에 IT 소식을 찾아 블로그 글을 쓰고, 저녁 7시 반에는 유튜브 쇼츠를 올립니다. 시간이 되면 AI가 스스로 깨어나 정해진 일을 시작해요. 저는 결과 알림만 받고, 일은 제가 자는 동안 끝나 있습니다.

## 2. 트리거: 무슨 일이 생기면

두 번째는 트리거입니다. 시간 대신 사건이 일을 시작시켜요. 메일이 오면, 폴더에 파일이 들어오면, 특정 가격에 도달하면. 이런 사건이 방아쇠가 됩니다.

사건이 없으면 조용히 기다리다가, 사건이 생기면 바로 움직여요. 예를 들어 제 비서는 지켜보던 종목이 정한 가격에 닿으면 알림을 보냅니다. 주문은 제가 승인할 때만 해요. 사건 알림과 실제 행동 사이에 사람의 확인이 한 번 들어가는 거죠.

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="스케줄은 정해진 시간이 되면 AI가 깨어나 일하고, 트리거는 메일 도착이나 파일 추가, 가격 도달 같은 사건이 생기면 AI가 일한다. 둘 다 결과는 알림으로 받는다">
  <defs>
    <marker id="agent-ep08-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="agent-ep08-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 일을 시작시키는 두 가지 신호</text>
  <rect x="10" y="44" width="200" height="64" rx="8" class="sk-box"/>
  <text x="110" y="72" text-anchor="middle" class="sk-label">스케줄</text>
  <text x="110" y="92" text-anchor="middle" class="sk-sub">매일 아침 7시, 매주 월요일 9시</text>
  <rect x="10" y="136" width="200" height="64" rx="8" class="sk-box"/>
  <text x="110" y="164" text-anchor="middle" class="sk-label">트리거</text>
  <text x="110" y="184" text-anchor="middle" class="sk-sub">메일 도착, 파일 추가, 가격 도달</text>
  <path d="M212,76 L298,106" class="sk-line-accent" marker-end="url(#agent-ep08-a1)"/>
  <path d="M212,168 L298,138" class="sk-line-accent" marker-end="url(#agent-ep08-a1)"/>
  <text x="255" y="212" text-anchor="middle" class="sk-sub">시간 또는 사건</text>
  <rect x="300" y="90" width="170" height="64" rx="8" class="sk-box-accent"/>
  <text x="385" y="118" text-anchor="middle" class="sk-label">AI가 깨어나 일함</text>
  <text x="385" y="138" text-anchor="middle" class="sk-sub">부르지 않아도</text>
  <path d="M472,122 L538,122" class="sk-line" marker-end="url(#agent-ep08-m1)"/>
  <rect x="540" y="90" width="170" height="64" rx="8" class="sk-box"/>
  <text x="625" y="118" text-anchor="middle" class="sk-label">나는 결과 알림만</text>
  <text x="625" y="138" text-anchor="middle" class="sk-sub">행동 전엔 내 확인</text>
</svg>
<figcaption>AI를 깨우는 신호는 시간이거나 사건이다 — 부르는 사람이 없어도 일이 시작된다.</figcaption>
</figure>

## 3. 기록과 실패 알림

알아서 일하는 AI에게 가장 중요한 건 무엇을 했는지 남기는 기록입니다. 기록이 있어야 무엇이 잘됐고 무엇이 잘못됐는지 되짚을 수 있어요.

그리고 실패했을 때는 반드시 알려 줘야 합니다. 실제로 제 비서는 로그인 토큰이 만료돼서 며칠 동안 블로그 저장에 실패한 적이 있어요. 실패 알림이 눈에 띄지 않아서 늦게 알았죠. 그 뒤로는 실패하면 맨 위에 큰 경고를 띄우게 바꿨습니다. 실패를 크게 알려 주는 것도 기록만큼 중요한 안전장치예요.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="AI가 일을 하면 무엇을 했는지 기록으로 남기고, 성공하면 결과 알림을, 실패하면 맨 위에 큰 경고를 띄워 사람에게 알린다">
  <defs>
    <marker id="agent-ep08-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="agent-ep08-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 기록은 남기고, 실패는 크게 알린다</text>
  <rect x="10" y="80" width="150" height="64" rx="8" class="sk-box"/>
  <text x="85" y="108" text-anchor="middle" class="sk-label">AI가 일함</text>
  <text x="85" y="128" text-anchor="middle" class="sk-sub">정해진 시간이나 사건에</text>
  <path d="M162,112 L238,112" class="sk-line" marker-end="url(#agent-ep08-m2)"/>
  <rect x="240" y="80" width="150" height="64" rx="8" class="sk-box"/>
  <text x="315" y="108" text-anchor="middle" class="sk-label">기록 남기기</text>
  <text x="315" y="128" text-anchor="middle" class="sk-sub">무엇을 했는지</text>
  <path d="M392,96 L468,66" class="sk-line" marker-end="url(#agent-ep08-m2)"/>
  <path d="M392,128 L468,158" class="sk-line-accent" marker-end="url(#agent-ep08-a2)"/>
  <rect x="470" y="36" width="240" height="56" rx="8" class="sk-box"/>
  <text x="590" y="60" text-anchor="middle" class="sk-label">성공 → 결과 알림</text>
  <text x="590" y="78" text-anchor="middle" class="sk-sub">나는 확인만</text>
  <rect x="470" y="130" width="240" height="56" rx="8" class="sk-box-accent"/>
  <text x="590" y="154" text-anchor="middle" class="sk-label">실패 → 맨 위에 큰 경고</text>
  <text x="590" y="172" text-anchor="middle" class="sk-sub">눈에 띄지 않으면 늦게 안다</text>
</svg>
<figcaption>알아서 일하는 AI일수록, 무엇을 했는지와 실패했다는 사실이 사람 눈에 먼저 띄어야 한다.</figcaption>
</figure>

## 4. 처음 만들 때는 작게

처음부터 큰일을 맡기지 마세요. 요약해서 알려 주기처럼 읽기만 하는 일부터 시작하는 게 좋습니다. 처음 며칠은 결과를 사람이 꼭 읽어 보세요.

결과를 며칠 지켜보고 믿을 만하면, 그때 쓰기나 보내기 같은 일을 하나씩 늘려요. 계단을 한 칸씩 오르듯 맡기는 일을 천천히 늘리는 겁니다. 돈이 나가거나 되돌릴 수 없는 일은 끝까지 사람이 승인하게 남겨 두세요. 알아서 일하는 AI도 마지막 버튼은 사람이 쥐고 있어야 해요.

<figure class="sketch">
<svg viewBox="0 0 720 240" role="img" aria-label="맡기는 일을 계단처럼 늘린다. 첫 칸은 읽기와 요약하기, 며칠 지켜보고 믿을 만하면 다음 칸은 쓰기와 보내기. 돈이 나가거나 되돌릴 수 없는 일은 끝까지 사람이 승인한다">
  <defs>
    <marker id="agent-ep08-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 맡기는 일은 계단처럼 한 칸씩</text>
  <rect x="10" y="150" width="200" height="70" rx="8" class="sk-box-accent"/>
  <text x="110" y="180" text-anchor="middle" class="sk-label">1칸 · 읽기, 요약하기</text>
  <text x="110" y="200" text-anchor="middle" class="sk-sub">처음 며칠은 내가 꼭 읽기</text>
  <path d="M212,185 L248,155" class="sk-line" marker-end="url(#agent-ep08-m3)"/>
  <rect x="250" y="100" width="200" height="70" rx="8" class="sk-box"/>
  <text x="350" y="130" text-anchor="middle" class="sk-label">2칸 · 쓰기, 보내기</text>
  <text x="350" y="150" text-anchor="middle" class="sk-sub">믿을 만할 때 하나씩 추가</text>
  <path d="M452,135 L488,105" class="sk-line" marker-end="url(#agent-ep08-m3)"/>
  <rect x="490" y="40" width="220" height="70" rx="8" class="sk-box-muted"/>
  <text x="600" y="70" text-anchor="middle" class="sk-label">돈·되돌릴 수 없는 일</text>
  <text x="600" y="90" text-anchor="middle" class="sk-sub">끝까지 사람이 승인</text>
</svg>
<figcaption>작은 일로 믿음을 쌓은 만큼만 맡기고, 마지막 버튼은 계속 사람이 쥔다.</figcaption>
</figure>

## 한 줄 정리

> **스케줄은 시간에, 트리거는 사건에 일합니다.** 기록을 남기고, 실패는 크게 알리게 만드세요.
{: .prompt-info }

## 퀴즈

1. "메일이 오면 요약해서 알려 줘"는 무엇에 해당할까요? (스케줄 / 트리거)
2. 처음 자동화할 때 맡기기 좋은 일은? (읽기·요약하기 / 송금하기)

<details markdown="1">
<summary>정답 보기</summary>

1. **트리거** — 사건(메일 도착)이 일을 시작시켜요.
2. **읽기·요약하기** — 되돌릴 수 있는 작은 일부터 시작해요.

</details>

## 집에서 해보기: 내 업무 자동화 후보 3개 찾기

메모장 한 장이면 충분합니다.

1. 매일이나 매주 반복하는 일 세 가지를 적어 보세요.
2. 각각 언제(시간 또는 사건), 무엇을, 결과는 어디로 받을지 한 줄씩 써 보세요.

> '매주 월요일 9시 · 지난주 메일 요약 · 메신저로'처럼 한 줄로 쓰면 됩니다. 그게 자동화 후보 목록이에요.
{: .prompt-tip }

## 다음 편

- [AI 에이전트 기초 EP.09 — AI 여러 명이 팀으로: 멀티 에이전트](/posts/agent-ep09-multi-agent/)
  조사·작성·검토를 나눠 맡는 AI 팀을 살펴볼게요.

- 시리즈 전체 목록: [AI 에이전트 기초](/categories/ai-에이전트-기초/)
