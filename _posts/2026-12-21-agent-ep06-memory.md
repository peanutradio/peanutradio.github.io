---
title: "AI 에이전트 기초 EP.06 — 기억하는 AI: 메모리와 컨텍스트"
date: 2026-12-21 08:15:00 +0900
categories: [Video Lectures, AI 에이전트 기초]
tags: [ai-agent, llm, lecture]
description: AI의 단기 기억(컨텍스트)과 장기 기억(메모리)의 차이, 기억시키면 안 되는 것까지 배우는 약 4분 강의와 정리.
---

**대화 창은 AI의 단기 기억이고, 따로 적어 두는 메모는 장기 기억입니다. 규칙과 선호는 기억시키고, 비밀번호 같은 정보는 절대 넣지 않습니다.** 매번 내 직업과 말투를 처음부터 설명하던 번거로움을 줄이는 방법을 정리했어요. 약 4분, 4개 챕터의 강의입니다.

> 소리를 켜고 보세요. 약 4분짜리 영상입니다.
{: .prompt-tip }

## 강의 보기

{% include embed/youtube.html id='6Vj9z2_FZto' %}

> 📺 **Peanut Radio AI** 유튜브 채널에서 보기: [채널](https://www.youtube.com/channel/UCvVodonuWF9nFdEJBGZ6vUg) · [AI 에이전트 기초 재생목록](https://www.youtube.com/playlist?list=PLG_THLRZxcfU) — 구독하면 새 강의를 먼저 받아 볼 수 있어요.
{: .prompt-info }

## 오늘의 질문

> 어제 다 설명했는데, 오늘 또 처음부터 설명해야 하나요?

아니요. AI에게도 기억을 만들어 줄 수 있습니다. 지난 5편에서는 AI와 도구를 잇는 USB-C, MCP를 배웠고, 이번 편은 AI가 나를 기억하게 만드는 이야기예요.

| 챕터 | 내용 |
|---|---|
| 1. 단기 기억 | 대화 창 안에서만 기억한다 |
| 2. 장기 기억 | 대화 밖에 따로 적어 두는 메모장 |
| 3. 실제 사례 | 주제별로 나눠 둔 AI 비서의 메모 |
| 4. 기억시키면 안 되는 것 | 비밀번호·카드 번호 같은 정보, 낡은 기억 지우기 |

## 1. 단기 기억: 대화 창 안에서만

3편에서 본 컨텍스트 창이 AI의 단기 기억입니다. 같은 대화 안에서는 앞 내용을 기억하지만, 새 대화를 열면 깨끗하게 잊어요.

앞의 대화가 지워진 게 아니라, 새 창에서는 보이지 않는 겁니다. 그래서 매번 내 직업, 내 회사, 내 말투를 다시 설명하게 돼요. 대화 창을 닫는 순간 그 안의 기억도 함께 사라지는 셈입니다.

<figure class="sketch">
<svg viewBox="0 0 720 210" role="img" aria-label="같은 대화 창 안에서는 앞 내용이 보이지만, 새 대화 창을 열면 앞의 대화가 보이지 않아 처음부터 다시 설명해야 한다">
  <defs>
    <marker id="agent-ep06-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 새 대화를 열면 앞 내용이 보이지 않는다</text>
  <rect x="10" y="44" width="300" height="140" rx="10" class="sk-box-accent"/>
  <text x="160" y="68" text-anchor="middle" class="sk-label">대화 창 A</text>
  <rect x="30" y="84" width="260" height="34" rx="8" class="sk-box"/>
  <text x="160" y="106" text-anchor="middle" class="sk-sub">내 직업·회사·말투를 설명함</text>
  <rect x="30" y="128" width="260" height="34" rx="8" class="sk-box"/>
  <text x="160" y="150" text-anchor="middle" class="sk-sub">같은 창 안에서는 계속 기억</text>
  <path d="M312,114 L408,114" class="sk-line" marker-end="url(#agent-ep06-m1)"/>
  <text x="360" y="104" text-anchor="middle" class="sk-sub">새 대화</text>
  <rect x="410" y="44" width="300" height="140" rx="10" class="sk-box-muted"/>
  <text x="560" y="68" text-anchor="middle" class="sk-label">대화 창 B</text>
  <text x="560" y="118" text-anchor="middle" class="sk-sub">앞 내용이 보이지 않아요</text>
  <text x="560" y="140" text-anchor="middle" class="sk-sub">그래서 처음부터 다시 설명</text>
</svg>
<figcaption>단기 기억은 대화 창 안에서만 이어진다 — 창이 바뀌면 처음부터다.</figcaption>
</figure>

## 2. 장기 기억: 따로 적어 두는 메모장

장기 기억은 대화 밖에 따로 적어 두는 메모장입니다. 이 메모는 사람이 직접 쓸 수도 있고, AI가 대화 중에 스스로 적어 둘 수도 있어요.

대화를 시작할 때 AI가 이 메모를 먼저 읽고 오기 때문에, 처음부터 나를 아는 상태로 시작합니다. 새 직원이 첫날 업무 노트를 먼저 읽고 오는 것과 비슷해요. 요즘 많은 AI 앱에 이런 메모리 기능이 들어 있고, 메모가 있으면 대화 창이 바뀌어도 나에 대한 기본 정보가 그대로 이어집니다.

<figure class="sketch">
<svg viewBox="0 0 720 220" role="img" aria-label="대화 밖의 메모장에 사람이나 AI가 내용을 적어 두고, 새 대화를 시작할 때 AI가 메모를 먼저 읽고 와서 처음부터 나를 아는 상태로 시작한다">
  <defs>
    <marker id="agent-ep06-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="agent-ep06-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 메모를 먼저 읽고 시작하면 처음부터 나를 안다</text>
  <rect x="10" y="40" width="170" height="52" rx="8" class="sk-box"/>
  <text x="95" y="62" text-anchor="middle" class="sk-label">내가 직접 적기</text>
  <text x="95" y="80" text-anchor="middle" class="sk-sub">사람이 쓰는 메모</text>
  <rect x="10" y="120" width="170" height="52" rx="8" class="sk-box"/>
  <text x="95" y="142" text-anchor="middle" class="sk-label">AI가 스스로 적기</text>
  <text x="95" y="160" text-anchor="middle" class="sk-sub">대화 중에 적어 둠</text>
  <path d="M182,66 L268,100" class="sk-line" marker-end="url(#agent-ep06-m2)"/>
  <path d="M182,146 L268,112" class="sk-line" marker-end="url(#agent-ep06-m2)"/>
  <rect x="270" y="70" width="170" height="72" rx="8" class="sk-box-accent"/>
  <text x="355" y="100" text-anchor="middle" class="sk-label">메모장</text>
  <text x="355" y="120" text-anchor="middle" class="sk-sub">대화 밖의 장기 기억</text>
  <path d="M442,106 L508,106" class="sk-line-accent" marker-end="url(#agent-ep06-a2)"/>
  <text x="475" y="98" text-anchor="middle" class="sk-sub">먼저 읽기</text>
  <rect x="510" y="70" width="200" height="72" rx="8" class="sk-box"/>
  <text x="610" y="100" text-anchor="middle" class="sk-label">새 대화의 AI</text>
  <text x="610" y="120" text-anchor="middle" class="sk-sub">처음부터 나를 아는 상태</text>
  <text x="360" y="204" text-anchor="middle" class="sk-sub">새 직원이 첫날 업무 노트를 읽고 오는 것과 같아요</text>
</svg>
<figcaption>장기 기억은 대화 밖에 있어서, 창이 바뀌어도 나에 대한 정보가 이어진다.</figcaption>
</figure>

## 3. 실제 사례: AI 비서의 메모

제 맥미니에서 일하는 AI 비서는 메모 파일을 주제별로 나눠 둡니다. 내 말투 규칙, 진행 중인 일, 자주 쓰는 사이트 같은 것들이에요. 주제별로 나뉘어 있으면 필요한 것만 골라 읽기도 쉽습니다.

예를 들면 이런 규칙이 들어 있어요.

- **"블로그 글은 결론부터 쓴다"**

  말투와 글 구성에 관한 규칙입니다.

- **"매도는 항상 승인받는다"**

  일을 하는 방식에 관한 규칙이에요.

규칙은 짧고 분명할수록 AI가 정확하게 지킵니다. 그래서 몇 주가 지나도 같은 실수를 반복하지 않아요. 메모가 정리돼 있을수록 비서가 일하는 방식도 한결같아집니다.

## 4. 기억시키면 안 되는 것

모든 걸 기억시키면 좋은 건 아닙니다. 기억해도 되는 것과, 절대 기억시키면 안 되는 것이 있어요.

비밀번호, 카드 번호, 주민등록번호 같은 정보는 메모에 넣지 마세요. 메모는 생각보다 여러 곳에서 읽히고, 다른 기기나 다른 앱과 함께 쓰일 수도 있기 때문입니다.

그리고 가끔 메모를 열어 보고 틀린 내용은 지워 주세요. 낡은 기억은 오히려 실수를 부릅니다. **기억은 많을수록 좋은 게 아니라, 정확할수록 좋습니다.**

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="메모에 넣어도 되는 것은 말투 규칙 같은 짧고 분명한 규칙과 선호이고, 비밀번호·카드 번호·주민등록번호는 넣으면 안 된다. 메모는 가끔 열어 틀린 내용을 지운다">
  <defs>
    <marker id="agent-ep06-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="agent-ep06-a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 메모에 넣을 것, 넣지 말 것</text>
  <rect x="10" y="40" width="300" height="110" rx="10" class="sk-box-accent"/>
  <text x="160" y="64" text-anchor="middle" class="sk-label">기억시키기</text>
  <text x="160" y="92" text-anchor="middle" class="sk-sub">말투 규칙 · 진행 중인 일</text>
  <text x="160" y="112" text-anchor="middle" class="sk-sub">자주 쓰는 사이트 · 답변 선호</text>
  <text x="160" y="134" text-anchor="middle" class="sk-sub">짧고 분명한 규칙일수록 좋아요</text>
  <rect x="410" y="40" width="300" height="110" rx="10" class="sk-box-muted"/>
  <text x="560" y="64" text-anchor="middle" class="sk-label">절대 넣지 않기</text>
  <text x="560" y="92" text-anchor="middle" class="sk-sub">비밀번호</text>
  <text x="560" y="112" text-anchor="middle" class="sk-sub">카드 번호</text>
  <text x="560" y="134" text-anchor="middle" class="sk-sub">주민등록번호</text>
  <rect x="160" y="178" width="400" height="38" rx="8" class="sk-box"/>
  <text x="360" y="202" text-anchor="middle" class="sk-label">가끔 열어 보고, 틀린 내용은 지우기</text>
  <path d="M160,152 L260,176" class="sk-line" marker-end="url(#agent-ep06-m3)"/>
  <path d="M560,152 L460,176" class="sk-line-accent" marker-end="url(#agent-ep06-a3)"/>
</svg>
<figcaption>기억은 많을수록 좋은 게 아니라, 정확할수록 좋다.</figcaption>
</figure>

## 한 줄 정리

> **대화 창 = 단기 기억, 메모 = 장기 기억.** 규칙은 기억시키고, **비밀번호는 절대 넣지 않습니다.**
{: .prompt-info }

## 퀴즈

1. 새 대화를 열면 사라지는 기억은? (단기 기억(컨텍스트) / 장기 기억(메모))
2. AI 메모리에 넣기 좋은 것은? (업무 말투 규칙 / 카드 번호)

<details markdown="1">
<summary>정답 보기</summary>

1. **단기 기억(컨텍스트)** — 대화 창 안에서만 기억해요.
2. **업무 말투 규칙** — 카드 번호 같은 민감 정보는 메모에 넣지 않아요.

</details>

## 집에서 해보기: 나만의 AI 자기소개 메모 쓰기

다섯 줄이면 충분합니다.

1. 내 역할, 자주 하는 일, 원하는 답변 형식, 피할 것을 다섯 줄로 적어 보세요.
2. 그 메모를 AI 앱의 메모리나 맞춤 설정 칸에 넣어 보세요.

> 다음 대화부터 답이 달라집니다. 비밀번호나 카드 번호는 넣지 마세요.
{: .prompt-tip }

## 다음 편

- [AI 에이전트 기초 EP.07 — 내 문서로 답하게 하기: RAG](/posts/agent-ep07-rag/)
  AI가 내 문서를 찾아보고 답하게 만드는 방법을 배웁니다.

- 시리즈 전체 목록: [AI 에이전트 기초](/categories/ai-에이전트-기초/)
