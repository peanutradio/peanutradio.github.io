---
title: "AI 에이전트 기초 EP.01 — AI 에이전트란?"
date: 2026-12-14 08:15:00 +0900
categories: [Video Lectures, AI 에이전트 기초]
tags: [ai-agent, llm, lecture]
description: 챗봇과 AI 에이전트의 차이, 두뇌·손·기억 세 부품, 생각→행동→관찰 고리, 사람이 눌러야 할 버튼을 배우는 약 4분 강의와 정리.
---

**챗봇은 대답하고, 에이전트는 일합니다.** 에이전트는 두뇌·손·기억 세 부품으로 이루어지고, 생각 → 행동 → 관찰의 고리를 돌며 일해요. 그리고 송금·삭제·발송 같은 중요한 버튼은 사람이 마지막에 누릅니다. 약 4분, 4개 챕터의 강의예요.

> 소리를 켜고 보세요. 약 4분짜리 영상입니다.
{: .prompt-tip }

## 강의 보기

{% include embed/youtube.html id='hVfiqgDm5gE' %}

> 📺 **Peanut Radio AI** 유튜브 채널에서 보기: [채널](https://www.youtube.com/channel/UCvVodonuWF9nFdEJBGZ6vUg) · [AI 에이전트 기초 재생목록](https://www.youtube.com/playlist?list=PLG_THLRZxcfU) — 구독하면 새 강의를 먼저 받아 볼 수 있어요.
{: .prompt-info }

## 오늘의 질문

> 챗봇과 요즘 말하는 AI 에이전트, 뭐가 다를까요?

한 줄로 말하면, 챗봇은 대답을 하고 에이전트는 일을 합니다. 맥미니에서 실제로 일하는 AI 비서 이야기도 함께 곁들일게요.

| 시간 | 챕터 | 내용 |
|---|---|---|
| 00:00 | 오프닝 · 오늘의 질문 | 챗봇은 대답, 에이전트는 일 |
| 00:32 | 1. 챗봇은 대답하고, 에이전트는 일해요 | 우산 알림 예시로 비교 |
| 00:53 | 2. 에이전트의 세 가지 부품 | 두뇌, 손, 기억 |
| 01:30 | 3. 생각 → 행동 → 관찰 | 목표를 이룰 때까지 도는 고리 |
| 02:02 | 4. 일을 하니까, 조심할 것도 생겨요 | 최소 권한과 사람의 승인 |
| 02:43 | 정리 · 퀴즈 · 집에서 해보기 | 나만의 에이전트 설계도 |

## 1. 챗봇은 대답하고, 에이전트는 일해요

"내일 비 오면 우산 챙기라고 알려 줘." 챗봇에게 이렇게 말하면, 날씨 앱을 확인해 보라고 알려 줍니다.

에이전트는 다르게 움직여요. 직접 날씨를 조회하고, 비 소식이 있으면 내일 아침 알림을 맞춰 놓습니다. 그리고 다음 날 아침에 "오늘 우산 챙기세요"라고 알려 줘요.

질문에 답하는 비서와, 일을 맡기면 끝까지 해 오는 비서의 차이입니다.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="같은 부탁에 챗봇은 날씨 앱을 확인해 보라고 말해 주는 데서 끝나고, 에이전트는 날씨를 조회하고 아침 알림을 맞춘 뒤 우산 챙기라고 알려 준다">
  <defs>
    <marker id="agent-ep01-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="agent-ep01-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 같은 부탁, 다른 결과</text>
  <rect x="10" y="80" width="150" height="70" rx="8" class="sk-box"/>
  <text x="85" y="108" text-anchor="middle" class="sk-label">내 부탁</text>
  <text x="85" y="128" text-anchor="middle" class="sk-sub">비 오면 우산 알려 줘</text>
  <path d="M162,100 L250,60" class="sk-line" marker-end="url(#agent-ep01-m1)"/>
  <path d="M162,130 L250,170" class="sk-line-accent" marker-end="url(#agent-ep01-a1)"/>
  <rect x="252" y="32" width="200" height="56" rx="8" class="sk-box-muted"/>
  <text x="352" y="56" text-anchor="middle" class="sk-label">챗봇</text>
  <text x="352" y="74" text-anchor="middle" class="sk-sub">날씨 앱 확인해 보세요</text>
  <rect x="252" y="142" width="200" height="56" rx="8" class="sk-box-accent"/>
  <text x="352" y="166" text-anchor="middle" class="sk-label">에이전트</text>
  <text x="352" y="184" text-anchor="middle" class="sk-sub">직접 날씨 조회</text>
  <path d="M454,170 L494,170" class="sk-line-accent" marker-end="url(#agent-ep01-a1)"/>
  <rect x="496" y="142" width="214" height="56" rx="8" class="sk-box-accent"/>
  <text x="603" y="166" text-anchor="middle" class="sk-label">아침 알림 맞춤</text>
  <text x="603" y="184" text-anchor="middle" class="sk-sub">"오늘 우산 챙기세요"</text>
</svg>
<figcaption>챗봇은 말해 주는 데서 끝나고, 에이전트는 일을 끝까지 해 온다.</figcaption>
</figure>

## 2. 에이전트의 세 가지 부품: 두뇌, 손, 기억

부품 세 개를 하나씩 붙여 볼게요.

### 1. 두뇌

LLM, 즉 거대 언어 모델입니다. 상황을 이해하고 다음에 뭘 할지 정해요.

### 2. 손

도구예요. 검색, 날씨 조회, 메일 쓰기, 파일 저장처럼 AI가 바깥세상에 손을 뻗는 통로입니다.

### 3. 기억

지난 대화나 사용자의 규칙을 적어 둔 메모예요. 그래서 매번 처음부터 설명하지 않아도 됩니다.

세 가지가 모여야 에이전트입니다. 두뇌만 있으면 똑똑한 챗봇일 뿐이에요.

<figure class="sketch">
<svg viewBox="0 0 720 210" role="img" aria-label="에이전트는 상황을 이해하고 정하는 두뇌(LLM), 바깥세상에 손을 뻗는 도구인 손, 지난 대화와 규칙을 적어 둔 기억 세 부품으로 이루어진다. 두뇌만 있으면 똑똑한 챗봇이다">
  <text x="0" y="14" class="sk-title">② 두뇌 + 손 + 기억 = 에이전트</text>
  <rect x="10" y="36" width="700" height="164" rx="10" class="sk-box-accent"/>
  <text x="360" y="58" text-anchor="middle" class="sk-label">에이전트</text>
  <rect x="26" y="74" width="212" height="110" rx="8" class="sk-box"/>
  <text x="132" y="104" text-anchor="middle" class="sk-label">두뇌</text>
  <text x="132" y="126" text-anchor="middle" class="sk-mono">LLM</text>
  <text x="132" y="150" text-anchor="middle" class="sk-sub">상황을 이해하고</text>
  <text x="132" y="166" text-anchor="middle" class="sk-sub">다음에 할 일을 정함</text>
  <rect x="254" y="74" width="212" height="110" rx="8" class="sk-box"/>
  <text x="360" y="104" text-anchor="middle" class="sk-label">손</text>
  <text x="360" y="126" text-anchor="middle" class="sk-mono">도구</text>
  <text x="360" y="150" text-anchor="middle" class="sk-sub">검색·날씨 조회·메일 쓰기</text>
  <text x="360" y="166" text-anchor="middle" class="sk-sub">파일 저장</text>
  <rect x="482" y="74" width="212" height="110" rx="8" class="sk-box"/>
  <text x="588" y="104" text-anchor="middle" class="sk-label">기억</text>
  <text x="588" y="126" text-anchor="middle" class="sk-mono">메모</text>
  <text x="588" y="150" text-anchor="middle" class="sk-sub">지난 대화와</text>
  <text x="588" y="166" text-anchor="middle" class="sk-sub">사용자의 규칙</text>
</svg>
<figcaption>두뇌만으로는 똑똑한 챗봇일 뿐 — 손과 기억이 붙어야 일하는 에이전트가 된다.</figcaption>
</figure>

## 3. 생각 → 행동 → 관찰, 이 고리를 돌아요

에이전트는 한 번에 끝내지 않고 고리를 돕니다. 우산 예시로 따라가 볼게요.

- **생각**

  "날씨부터 봐야겠다."

- **행동**

  날씨 도구를 불러요.

- **관찰**

  "강수확률 70퍼센트네."

그리고 다시 생각합니다. "그럼 알림을 맞추자." 목표를 이룰 때까지 이 고리를 반복해요.

제 맥미니에서도 이런 AI 비서가 매일 아침 뉴스를 모아 요약해서 보내 줍니다. 똑같은 고리를 도는 거예요.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="생각, 행동, 관찰 세 단계가 이어지고 관찰에서 다시 생각으로 돌아가는 고리. 목표를 이룰 때까지 반복한다">
  <defs>
    <marker id="agent-ep01-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="agent-ep01-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 목표를 이룰 때까지 도는 고리</text>
  <rect x="10" y="50" width="190" height="80" rx="8" class="sk-box"/>
  <text x="105" y="84" text-anchor="middle" class="sk-label">생각</text>
  <text x="105" y="106" text-anchor="middle" class="sk-sub">날씨부터 봐야겠다</text>
  <path d="M202,90 L264,90" class="sk-line-accent" marker-end="url(#agent-ep01-a2)"/>
  <rect x="266" y="50" width="190" height="80" rx="8" class="sk-box"/>
  <text x="361" y="84" text-anchor="middle" class="sk-label">행동</text>
  <text x="361" y="106" text-anchor="middle" class="sk-sub">날씨 도구를 부른다</text>
  <path d="M458,90 L520,90" class="sk-line-accent" marker-end="url(#agent-ep01-a2)"/>
  <rect x="522" y="50" width="190" height="80" rx="8" class="sk-box"/>
  <text x="617" y="84" text-anchor="middle" class="sk-label">관찰</text>
  <text x="617" y="106" text-anchor="middle" class="sk-sub">강수확률 70퍼센트네</text>
  <path d="M617,132 L617,180 L105,180 L105,134" class="sk-line" marker-end="url(#agent-ep01-m2)"/>
  <text x="361" y="172" text-anchor="middle" class="sk-sub">다시 생각 — 그럼 알림을 맞추자</text>
  <text x="361" y="212" text-anchor="middle" class="sk-sub">목표를 이룰 때까지 반복</text>
</svg>
<figcaption>에이전트는 한 번에 끝내지 않고, 보고 판단하기를 되풀이하며 목표에 다가간다.</figcaption>
</figure>

## 4. 일을 하니까, 조심할 것도 생겨요

손이 있다는 건 실수도 실제로 일어난다는 뜻입니다. 잘못된 메일이 정말 나가 버릴 수 있어요. 그래서 좋은 에이전트에는 안전장치가 두 개 있습니다.

### 1. 꼭 필요한 권한만 주기

열쇠 꾸러미를 통째로 주지 말고, 지금 일에 필요한 열쇠 하나만 건네는 거예요.

### 2. 중요한 일은 사람이 마지막에 승인하기

송금, 삭제, 발송 같은 버튼은 사람이 누릅니다. 이게 에이전트를 쓰는 첫 번째 원칙이에요.

에이전트가 준비까지 다 해 두면, 사람은 확인하고 승인만 누르면 됩니다.

## 한 줄 정리

> **챗봇은 대답하고, 에이전트는 일해요.** 부품은 두뇌·손·기억, 움직이는 방식은 생각 → 행동 → 관찰의 고리, 그리고 중요한 버튼은 사람이 누릅니다.
{: .prompt-info }

## 퀴즈

1. 에이전트가 날씨를 조회하는 건 세 부품 중 무엇일까요? (두뇌 / 손(도구))
2. 송금·삭제·발송 버튼은 누가 눌러야 할까요? (에이전트가 알아서 / 사람이 마지막에)

<details markdown="1">
<summary>정답 보기</summary>

1. **손(도구)** — 바깥세상에 손을 뻗는 통로가 도구예요. 두뇌는 "날씨부터 보자"고 정하는 쪽입니다.
2. **사람이 마지막에** — 돌이킬 수 없는 일은 사람이 승인하는 게 에이전트 사용의 첫 번째 원칙이에요.

</details>

## 집에서 해보기: 나만의 에이전트 설계도 그리기

종이 한 장에 세 칸이면 충분합니다.

1. 내가 매일 반복하는 일 하나를 적어 보세요.
2. 그 일을 생각, 행동, 관찰 세 칸으로 쪼개 보세요.

> 예) 아침 뉴스 확인 → 사이트 열기 → 제목 훑기 → 요약하기. 이렇게 쪼갠 종이가 바로 나만의 에이전트 설계도예요.
{: .prompt-tip }

## 다음 편

- [AI 에이전트 기초 EP.02 — 프롬프트 기본기 4가지](/posts/agent-ep02-prompt-basics/)
  AI에게 일을 잘 시키는 말투를 배워요.

- 시리즈 전체 목록: [AI 에이전트 기초](/categories/ai-에이전트-기초/)
