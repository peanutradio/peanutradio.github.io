---
title: "AI 에이전트 기초 EP.02 — 프롬프트 기본기 4가지"
date: 2026-12-16 08:15:00 +0900
categories: [Video Lectures, AI 에이전트 기초]
tags: [ai-agent, llm, lecture]
description: 역할·맥락·형식·예시 네 가지로 나쁜 프롬프트를 좋은 프롬프트로 바꾸는 법을 배우는 약 4분 강의와 정리.
---

**좋은 프롬프트에는 역할, 맥락, 형식, 예시가 들어 있습니다.** 같은 AI도 어떻게 부탁하느냐에 따라 결과가 달라져요. 이 네 칸을 채워서 나쁜 부탁을 좋은 부탁으로 바꿔 보는, 약 4분 강의입니다.

> 소리를 켜고 보세요. 약 4분짜리 영상입니다.
{: .prompt-tip }

## 강의 보기

{% include embed/youtube.html id='p4lQMaqjMSM' %}

> 📺 **Peanut Radio AI** 유튜브 채널에서 보기: [채널](https://www.youtube.com/channel/UCvVodonuWF9nFdEJBGZ6vUg) · [AI 에이전트 기초 재생목록](https://www.youtube.com/playlist?list=PLG_THLRZxcfU) — 구독하면 새 강의를 먼저 받아 볼 수 있어요.
{: .prompt-info }

## 오늘의 질문

> 똑같은 AI인데, 왜 누구는 쓸 만한 답을 받고 누구는 뻔한 답을 받을까요?

차이는 부탁하는 말에 있습니다. 지난 1편에서는 챗봇은 대답하고 에이전트는 일한다는 것, 그리고 두뇌·손·기억 세 부품을 배웠어요. 이번에는 그 두뇌에게 일을 잘 시키는 말투를 배웁니다.

| 챕터 | 내용 |
|---|---|
| 오프닝 | 오늘의 질문 |
| 1. 역할 | 누구로서 답할지 정해 주기 |
| 2. 맥락 | 배경을 알려 주기 |
| 3. 형식과 예시 | 원하는 모양 보여 주기 |
| 4. 나쁜 프롬프트를 좋은 프롬프트로 | 네 가지를 한꺼번에 채워 보기 |

<figure class="sketch">
<svg viewBox="0 0 720 200" role="img" aria-label="좋은 프롬프트는 역할, 맥락, 형식, 예시 네 칸으로 이루어지고, 이 네 칸이 채워지면 쓸 만한 답이 나온다">
  <defs>
    <marker id="agent-ep02-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 좋은 프롬프트 = 네 칸</text>
  <rect x="10" y="50" width="120" height="96" rx="8" class="sk-box"/>
  <text x="70" y="90" text-anchor="middle" class="sk-label">역할</text>
  <text x="70" y="112" text-anchor="middle" class="sk-sub">누구로서 답할지</text>
  <rect x="140" y="50" width="120" height="96" rx="8" class="sk-box"/>
  <text x="200" y="90" text-anchor="middle" class="sk-label">맥락</text>
  <text x="200" y="112" text-anchor="middle" class="sk-sub">배경과 이유</text>
  <rect x="270" y="50" width="120" height="96" rx="8" class="sk-box"/>
  <text x="330" y="90" text-anchor="middle" class="sk-label">형식</text>
  <text x="330" y="112" text-anchor="middle" class="sk-sub">원하는 모양</text>
  <rect x="400" y="50" width="120" height="96" rx="8" class="sk-box"/>
  <text x="460" y="90" text-anchor="middle" class="sk-label">예시</text>
  <text x="460" y="112" text-anchor="middle" class="sk-sub">좋은 샘플 하나</text>
  <path d="M524,98 L568,98" class="sk-line-accent" marker-end="url(#agent-ep02-a1)"/>
  <rect x="570" y="50" width="140" height="96" rx="8" class="sk-box-accent"/>
  <text x="640" y="90" text-anchor="middle" class="sk-label">쓸 만한 답</text>
  <text x="640" y="112" text-anchor="middle" class="sk-sub">처음부터</text>
</svg>
<figcaption>AI에게 일을 잘 시키는 비결은 거창한 기술이 아니라 네 칸을 채우는 습관이다.</figcaption>
</figure>

## 1. 역할: 누구로서 답할지 정해 주기

첫 번째 기본기는 역할입니다. "보고서 써 줘"보다 "너는 IT 팀장이야. 임원에게 올릴 보고서를 써 줘"가 훨씬 좋은 답을 끌어내요.

앞의 부탁만으로는 누구를 위한 보고서인지조차 알 수 없습니다. 역할을 주면 AI가 어떤 지식과 말투를 꺼낼지 범위가 좁혀지고, 같은 질문이라도 답의 수준이 달라져요.

## 2. 맥락: 배경을 알려 주기

두 번째는 맥락입니다. AI는 우리 회사 사정을 모릅니다. 그래서 이 세 가지를 알려 주세요.

- **누가 읽는지**

  읽는 사람에 따라 글의 깊이와 말투가 달라집니다.

- **왜 필요한지**

  목적을 알면 무엇을 앞에 둘지 판단할 수 있어요.

- **이미 무엇을 시도했는지**

  같은 답을 반복해서 받지 않게 됩니다.

배경을 몇 줄만 적어 줘도 엉뚱한 답이 확 줄어요. 신입 사원에게 일을 맡길 때 배경을 설명하는 것과 똑같습니다. 맥락이 많을수록 AI는 덜 추측하고 더 정확하게 답합니다.

## 3. 형식과 예시: 원하는 모양 보여 주기

### 형식

세 번째는 형식입니다. 표로, 세 줄로, 결론부터처럼 원하는 모양을 말해 주세요. 결론부터 써 달라고 하면 바쁜 사람이 읽기 쉬워집니다.

### 예시

네 번째는 예시예요. "이런 느낌으로"라며 좋은 예를 하나 보여 주면, AI가 그 결을 따라옵니다. 예시는 길 필요 없어요. 마음에 들었던 결과 하나면 충분합니다.

형식과 예시만 더해도 다시 고쳐 달라고 할 일이 크게 줄어요. 매주 반복하는 보고라면 형식을 한 번 정해 두고 계속 쓰면 편합니다.

## 4. 나쁜 프롬프트를 좋은 프롬프트로

직접 바꿔 볼게요. 먼저 나쁜 예입니다.

> 회의록 정리해 줘.

AI 입장에서는 누가, 왜, 어떤 모양으로 원하는지 하나도 알 수 없죠. 좋은 예는 이렇습니다.

> 너는 프로젝트 매니저야. 아래는 오늘 고객사 회의 녹취야. 결정 사항과 할 일을 담당자별 표로 정리해 줘. 지난주 회의록 형식을 참고해.

역할, 맥락, 형식, 예시. 네 가지가 다 들어 있죠? 이 네 칸만 채워도 처음부터 쓸 만한 답이 돌아옵니다. 처음엔 길어 보여도, 한 번 써 두면 다음엔 복사해서 고쳐 쓰면 돼요.

<figure class="sketch">
<svg viewBox="0 0 720 260" role="img" aria-label="나쁜 프롬프트 한 줄은 네 칸이 모두 비어 있고, 좋은 프롬프트는 역할은 프로젝트 매니저, 맥락은 오늘 고객사 회의 녹취, 형식은 담당자별 표, 예시는 지난주 회의록 형식으로 네 칸이 채워져 있다">
  <defs>
    <marker id="agent-ep02-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="agent-ep02-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 한 줄 부탁에 네 칸을 채우면</text>
  <rect x="10" y="80" width="170" height="80" rx="8" class="sk-box-muted"/>
  <text x="95" y="112" text-anchor="middle" class="sk-label">나쁜 예</text>
  <text x="95" y="134" text-anchor="middle" class="sk-sub">"회의록 정리해 줘."</text>
  <path d="M184,120 L238,120" class="sk-line-accent" marker-end="url(#agent-ep02-a2)"/>
  <text x="211" y="110" text-anchor="middle" class="sk-sub">채우기</text>
  <rect x="240" y="36" width="470" height="48" rx="8" class="sk-box"/>
  <text x="256" y="65" class="sk-label">역할</text>
  <text x="330" y="65" class="sk-sub">너는 프로젝트 매니저야.</text>
  <rect x="240" y="90" width="470" height="48" rx="8" class="sk-box"/>
  <text x="256" y="119" class="sk-label">맥락</text>
  <text x="330" y="119" class="sk-sub">아래는 오늘 고객사 회의 녹취야.</text>
  <rect x="240" y="144" width="470" height="48" rx="8" class="sk-box"/>
  <text x="256" y="173" class="sk-label">형식</text>
  <text x="330" y="173" class="sk-sub">결정 사항과 할 일을 담당자별 표로 정리해 줘.</text>
  <rect x="240" y="198" width="470" height="48" rx="8" class="sk-box-accent"/>
  <text x="256" y="227" class="sk-label">예시</text>
  <text x="330" y="227" class="sk-sub">지난주 회의록 형식을 참고해.</text>
</svg>
<figcaption>같은 일도 네 칸이 채워지면, AI가 추측할 여지가 사라진다.</figcaption>
</figure>

## 한 줄 정리

> **좋은 프롬프트 = 역할 + 맥락 + 형식 + 예시.**
{: .prompt-info }

## 퀴즈

1. "읽는 사람은 임원이고, 예산 승인용이야"는 무엇에 해당할까요? (맥락 / 형식)
2. "이런 느낌으로 써 줘"라며 샘플을 붙이는 것은? (역할 / 예시)

<details markdown="1">
<summary>정답 보기</summary>

1. **맥락** — 누가 왜 읽는지, 배경을 알려 주는 맥락이에요.
2. **예시** — 좋은 예를 보여 주면 AI가 그 결을 따라와요.

</details>

## 집에서 해보기: 내 프롬프트 하나 고쳐 보기

윈도우든 맥이든 상관없이, 메모장 한 장과 평소 쓰는 AI면 충분합니다.

1. 최근에 AI에게 한 부탁 하나를 골라 보세요.
2. 역할, 맥락, 형식, 예시 네 칸을 채워 다시 물어보세요.
3. 처음 받은 답과 새로 받은 답을 나란히 놓고 비교해 보세요.

> 답이 얼마나 달라지는지 직접 보는 것이 이 숙제의 핵심이에요.
{: .prompt-tip }

## 다음 편

- [AI 에이전트 기초 EP.03 — LLM은 어떻게 말을 할까](/posts/agent-ep03-how-llm-works/)
  AI의 두뇌, LLM이 어떻게 말을 만들어 내는지 들여다봅니다.

- 시리즈 전체 목록: [AI 에이전트 기초](/categories/ai-에이전트-기초/)
