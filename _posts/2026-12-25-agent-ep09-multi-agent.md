---
title: "AI 에이전트 기초 EP.09 — AI 여러 명이 팀으로: 멀티 에이전트"
date: 2026-12-25 08:15:00 +0900
categories: [Video Lectures, AI 에이전트 기초]
tags: [ai-agent, llm, lecture]
description: 에이전트 하나 대신 여럿이 역할을 나누면 무엇이 좋아지고 무엇이 비싸지는지, 지휘자·전문가·검토자 구조를 배우는 약 4분 강의와 정리.
---

**AI 한 명에게 다 맡기는 것과 여러 명이 팀을 짜는 것, 어느 쪽이 나을지는 상황에 따라 다릅니다.** 큰일엔 지휘자·전문가·검토자로 나눈 팀을, 작은 일엔 한 명을 쓰면 돼요. 약 4분, 4개 챕터의 강의입니다.

> 소리를 켜고 보세요. 약 4분짜리 영상입니다.
{: .prompt-tip }

## 강의 보기

{% include embed/youtube.html id='tRh6rBcJdbI' %}

> 📺 **Peanut Radio AI** 유튜브 채널에서 보기: [채널](https://www.youtube.com/channel/UCvVodonuWF9nFdEJBGZ6vUg) · [AI 에이전트 기초 재생목록](https://www.youtube.com/playlist?list=PLG_THLRZxcfU) — 구독하면 새 강의를 먼저 받아 볼 수 있어요.
{: .prompt-info }

## 오늘의 질문

> AI 한 명에게 다 맡기는 것과, AI 여러 명이 팀을 짜는 것. 어느 쪽이 나을까요?

지난 8편에서는 스케줄과 트리거로 알아서 일하는 AI를 만드는 법을 배웠어요. 이번 편은 그 AI를 한 명이 아니라 팀으로 꾸리는 이야기입니다.

| 챕터 | 내용 |
|---|---|
| 1. 한 명이 다 하면 생기는 일 (00:23) | 책상이 꽉 차면 앞의 내용을 놓치고 실수도 못 찾는다 |
| 2. 지휘자와 전문가들 (00:59) | 지휘자가 일을 쪼개 나눠 주고 결과를 모은다 |
| 3. 검토자를 따로 두기 (01:32) | 쓴 사람과 검토하는 사람을 나눈다 |
| 4. 언제 쓰고, 언제 쓰지 말까 (02:11) | 비용과 시간이 늘어나니 큰일에만 팀을 꾸린다 |

## 1. 한 명이 다 하면 생기는 일

에이전트 하나에게 조사하고, 쓰고, 검토까지 맡기면 책상이 금방 꽉 찹니다. 3편에서 본 컨텍스트 창 이야기예요.

- **앞에서 본 내용을 놓쳐요**

  자료가 너무 많아지면 맨 아래 깔린 서류부터 점점 잊혀 갑니다.

- **자기 실수를 못 찾아요**

  자기가 쓴 글의 실수는 잘 못 찾아냅니다.

사람도 혼자 다 하면 지치듯, AI도 역할을 나누면 더 잘하는 경우가 있어요. 그래서 여러 AI가 팀을 짜는 방법, 멀티 에이전트가 나왔습니다.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="왼쪽은 조사, 작성, 검토를 모두 떠안아 책상이 꽉 찬 에이전트 한 명, 오른쪽은 조사 담당, 작성 담당, 검토 담당이 각자 자기 몫만 맡아 책상이 가벼운 팀">
  <defs>
    <marker id="agent-ep09-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="agent-ep09-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 한 명의 꽉 찬 책상 → 나눠 맡은 가벼운 책상</text>
  <rect x="10" y="44" width="220" height="150" rx="10" class="sk-box-muted"/>
  <text x="120" y="70" text-anchor="middle" class="sk-label">에이전트 한 명</text>
  <text x="120" y="108" text-anchor="middle" class="sk-sub">조사</text>
  <text x="120" y="128" text-anchor="middle" class="sk-sub">작성</text>
  <text x="120" y="148" text-anchor="middle" class="sk-sub">검토</text>
  <text x="120" y="176" text-anchor="middle" class="sk-sub">책상이 금방 꽉 참</text>
  <path d="M236,119 L292,119" class="sk-line-accent" marker-end="url(#agent-ep09-a1)"/>
  <text x="264" y="108" text-anchor="middle" class="sk-sub">나누기</text>
  <rect x="296" y="44" width="130" height="150" rx="10" class="sk-box"/>
  <text x="361" y="112" text-anchor="middle" class="sk-label">조사 담당</text>
  <text x="361" y="132" text-anchor="middle" class="sk-sub">자료 찾기만</text>
  <rect x="436" y="44" width="130" height="150" rx="10" class="sk-box"/>
  <text x="501" y="112" text-anchor="middle" class="sk-label">작성 담당</text>
  <text x="501" y="132" text-anchor="middle" class="sk-sub">글쓰기만</text>
  <rect x="576" y="44" width="130" height="150" rx="10" class="sk-box-accent"/>
  <text x="641" y="112" text-anchor="middle" class="sk-label">검토 담당</text>
  <text x="641" y="132" text-anchor="middle" class="sk-sub">점검만</text>
</svg>
<figcaption>역할을 나누면 각자 자기 몫만 보니까 책상이 가벼워진다.</figcaption>
</figure>

## 2. 지휘자와 전문가들

가장 흔한 구조는 지휘자 한 명과 전문가 여러 명입니다.

지휘자가 일을 쪼개서 조사 담당, 작성 담당에게 나눠 주고, 결과를 모아 정리해요. 오케스트라 지휘자가 악기를 직접 연주하지 않는 것과 같습니다. 지휘자는 전체 그림을 보고, 연주는 각 파트가 맡아요.

- **큰 조사가 빨라져요**

  전문가들은 동시에 일할 수 있습니다.

- **책상이 가벼워져요**

  각자 자기 몫만 보니까요.

## 3. 검토자를 따로 두기

특히 효과가 큰 것이 검토자입니다. 쓴 사람과 검토하는 사람을 나누는 거예요.

검토자는 '이 숫자 출처가 있나?', '요청한 형식이 맞나?'만 깐깐하게 봅니다. 자기가 쓴 글의 실수는 자기 눈에 잘 안 보이기 때문이에요.

제 AI 비서도 블로그 글을 올리기 전에, 따로 정한 점검표로 한 번 더 검사합니다. 점검표에 하나라도 걸리면 글은 올라가지 않고 다시 작성 단계로 돌아가요. 빨간 펜이 돌아오면 작성자가 고쳐서 다시 내는 거예요.

<figure class="sketch">
<svg viewBox="0 0 720 260" role="img" aria-label="지휘자가 일을 쪼개 조사 담당과 작성 담당에게 나눠 주고, 작성 결과는 검토자의 점검표를 거친다. 하나라도 걸리면 작성 단계로 돌아가고, 통과하면 지휘자가 모아 정리한다">
  <defs>
    <marker id="agent-ep09-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="agent-ep09-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 지휘자 + 전문가 + 검토자</text>
  <rect x="10" y="80" width="140" height="70" rx="8" class="sk-box-accent"/>
  <text x="80" y="108" text-anchor="middle" class="sk-label">지휘자</text>
  <text x="80" y="128" text-anchor="middle" class="sk-sub">쪼개고, 모으고, 정리</text>
  <rect x="220" y="36" width="150" height="56" rx="8" class="sk-box"/>
  <text x="295" y="60" text-anchor="middle" class="sk-label">조사 담당</text>
  <text x="295" y="78" text-anchor="middle" class="sk-sub">전문가</text>
  <rect x="220" y="138" width="150" height="56" rx="8" class="sk-box"/>
  <text x="295" y="162" text-anchor="middle" class="sk-label">작성 담당</text>
  <text x="295" y="180" text-anchor="middle" class="sk-sub">전문가</text>
  <path d="M152,100 L218,68" class="sk-line" marker-end="url(#agent-ep09-m2)"/>
  <path d="M152,130 L218,164" class="sk-line" marker-end="url(#agent-ep09-m2)"/>
  <path d="M296,94 L296,136" class="sk-line" marker-end="url(#agent-ep09-m2)"/>
  <rect x="470" y="138" width="150" height="56" rx="8" class="sk-box-accent"/>
  <text x="545" y="162" text-anchor="middle" class="sk-label">검토자</text>
  <text x="545" y="180" text-anchor="middle" class="sk-sub">출처? 형식?</text>
  <path d="M372,166 L468,166" class="sk-line-accent" marker-end="url(#agent-ep09-a2)"/>
  <path d="M545,196 L545,236 L295,236 L295,198" class="sk-line" marker-end="url(#agent-ep09-m2)"/>
  <text x="420" y="228" text-anchor="middle" class="sk-sub">걸리면 다시 작성</text>
  <path d="M545,136 L545,108 L152,108" class="sk-line-accent" marker-end="url(#agent-ep09-a2)"/>
  <text x="420" y="100" text-anchor="middle" class="sk-sub">통과하면 지휘자에게</text>
</svg>
<figcaption>쓴 사람과 보는 사람을 나누면, 점검표에 걸린 글은 올라가지 않고 되돌아간다.</figcaption>
</figure>

## 4. 언제 쓰고, 언제 쓰지 말까

멀티 에이전트는 공짜가 아닙니다. 에이전트가 늘어난 만큼 비용과 시간이 늘어요. 셋이 일하면 그만큼 더 많이 읽고 써야 하고, 같은 자료를 셋이 각자 읽으면 읽는 양도 세 배가 되는 셈입니다.

### 1. 팀이 어울리는 일

조사 범위가 넓거나, 정확도가 아주 중요한 일입니다.

### 2. 한 명이면 충분한 일

짧은 질문이나 간단한 요약입니다.

팀은 필요할 때만 꾸리는 거예요. 작은 일에는 한 명, 큰일에는 팀. 이것만 기억하시면 됩니다.

<figure class="sketch">
<svg viewBox="0 0 720 190" role="img" aria-label="짧은 질문이나 간단한 요약은 에이전트 한 명에게, 조사 범위가 넓거나 정확도가 아주 중요한 일은 팀에게 맡긴다. 팀은 비용과 시간이 더 든다">
  <defs>
    <marker id="agent-ep09-a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 작은 일엔 한 명, 큰일엔 팀</text>
  <rect x="10" y="44" width="200" height="110" rx="8" class="sk-box"/>
  <text x="110" y="76" text-anchor="middle" class="sk-label">짧은 질문</text>
  <text x="110" y="98" text-anchor="middle" class="sk-label">간단한 요약</text>
  <text x="110" y="128" text-anchor="middle" class="sk-sub">가볍게 끝나는 일</text>
  <path d="M212,99 L268,99" class="sk-line-accent" marker-end="url(#agent-ep09-a3)"/>
  <rect x="270" y="64" width="150" height="70" rx="8" class="sk-box-accent"/>
  <text x="345" y="94" text-anchor="middle" class="sk-label">한 명</text>
  <text x="345" y="114" text-anchor="middle" class="sk-sub">비용·시간 적게</text>
  <rect x="450" y="44" width="260" height="110" rx="8" class="sk-box-muted"/>
  <text x="580" y="76" text-anchor="middle" class="sk-label">팀 (지휘자·전문가·검토자)</text>
  <text x="580" y="102" text-anchor="middle" class="sk-sub">조사 범위가 넓은 일</text>
  <text x="580" y="120" text-anchor="middle" class="sk-sub">정확도가 아주 중요한 일</text>
  <text x="580" y="142" text-anchor="middle" class="sk-sub">대신 비용과 시간이 늘어요</text>
</svg>
<figcaption>팀은 공짜가 아니라서, 필요할 때만 꾸려야 한다.</figcaption>
</figure>

## 한 줄 정리

> **지휘자 + 전문가 + 검토자.** 큰일엔 팀, 작은 일엔 한 명.
{: .prompt-info }

## 퀴즈

1. 작성한 글의 실수를 잡는 데 효과적인 역할은? (검토자 / 작성자를 한 명 더)
2. 멀티 에이전트의 단점은? (비용과 시간이 늘어남 / 결과가 항상 짧아짐)

<details markdown="1">
<summary>정답 보기</summary>

1. **검토자** — 쓴 사람과 보는 사람을 나누면 실수가 잘 보여요.
2. **비용과 시간이 늘어남** — 에이전트 수만큼 비용이 들어요.

</details>

## 집에서 해보기: 내 업무를 팀으로 나눠 보기

내가 쓰는 보고서 하나를 골라, 누가 무엇을 맡을지 세 칸에 나눠 적어 보세요.

1. 지휘자
2. 전문가(조사/작성)
3. 검토자

> 보고서 하나를 예로, 누가 무엇을 맡을지 세 칸에 적어 보세요.
{: .prompt-tip }

## 다음 편

- [AI 에이전트 기초 EP.10 — AI 에이전트 안전하게 쓰기](/posts/agent-ep10-agent-safety/)
  마지막 10편에서는 AI 에이전트를 안전하게 쓰는 법, 특히 숨은 명령인 프롬프트 인젝션을 다룹니다.

- 시리즈 전체 목록: [AI 에이전트 기초](/categories/ai-에이전트-기초/)
