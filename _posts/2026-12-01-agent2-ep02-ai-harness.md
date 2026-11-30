---
title: "AI 에이전트 실전 EP.02 — 모델 바깥의 소프트웨어, 하네스"
date: 2026-12-01 08:16:00 +0900
categories: [Video Lectures, AI 에이전트 실전]
tags: [ai-agent, llm, security, lecture]
description: 모델을 감싸 실제로 일하게 만드는 바깥 소프트웨어 하네스와, 이를 설계하는 네 축(컨텍스트·도구·보안·평가)을 다룬 약 4분 강의와 정리.
---

**모델은 결정만 하고, 파일을 열고 바꾸고 멈추는 일은 하네스가 합니다. 엔진은 모델, 자동차는 하네스예요.** AI 에이전트 실전 두 번째 시간입니다. 같은 모델인데 왜 어떤 에이전트는 믿음직하고 어떤 건 불안한지, 약 4분 4개 챕터로 정리했습니다.

> 소리를 켜고 보세요. 약 4분짜리 영상입니다.
{: .prompt-tip }

## 강의 보기

{% include embed/youtube.html id='MkHXvMcRiAs' %}

> 📺 **Peanut Radio AI** 유튜브 채널에서 보기: [채널](https://www.youtube.com/channel/UCvVodonuWF9nFdEJBGZ6vUg) · [AI 에이전트 실전 재생목록](https://www.youtube.com/playlist?list=PLOes6VJrPpAU) — 구독하면 새 강의를 먼저 받아 볼 수 있어요.
{: .prompt-info }

## 오늘의 질문

> 같은 AI 모델인데, 왜 어떤 에이전트는 믿음직하고 어떤 건 불안할까요?

답은 **모델 바깥**에 있습니다. 지난 편에서는 코딩 에이전트가 파일을 직접 읽고, 고치고, 실행한다는 걸 봤어요. 이번에는 그 손을 움직이는 바깥 소프트웨어를 열어 봅니다.

| 챕터 | 내용 |
|---|---|
| 1. 엔진과 자동차 | 모델은 엔진, 하네스는 자동차 |
| 2. 하네스가 도는 고리 | 모델은 결정, 행동과 멈춤은 하네스 |
| 3. 하네스의 네 축 ①② 기억과 도구 | 컨텍스트·메모리, 도구·실행 흐름 |
| 4. 하네스의 네 축 ③④ 보안과 평가 | 런타임·보안, 평가 |
| 정리 · 퀴즈 · 집에서 해보기 | 내 AI 도구를 네 축으로 점검 |

## 1. 엔진과 자동차

AI 모델은 아주 힘 좋은 엔진과 같습니다. 하지만 엔진만 바닥에 놓아 두면 아무 데도 갈 수 없어요. 핸들과 브레이크, 계기판과 내비가 달린 자동차에 실려야 비로소 달립니다.

이 자동차에 해당하는 것을 **하네스**라고 부릅니다. 모델 바깥에서 모델을 감싸는 소프트웨어예요. 모델은 "이 파일을 고치자" 하고 결정만 합니다. 파일을 실제로 열고 바꾸는 건 하네스의 몫이에요.

<figure class="sketch">
<svg viewBox="0 0 720 220" role="img" aria-label="AI 모델은 엔진이고, 핸들과 브레이크, 계기판과 내비가 달린 자동차에 해당하는 것이 하네스다. 하네스가 모델을 감싸고 있다">
  <defs>
    <marker id="agent2-ep02-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 엔진은 모델, 자동차는 하네스</text>
  <rect x="10" y="40" width="700" height="160" rx="12" class="sk-box-accent"/>
  <text x="360" y="64" text-anchor="middle" class="sk-label">하네스 (자동차)</text>
  <text x="360" y="82" text-anchor="middle" class="sk-sub">모델 바깥에서 모델을 감싸는 소프트웨어</text>
  <rect x="270" y="100" width="180" height="76" rx="8" class="sk-box"/>
  <text x="360" y="134" text-anchor="middle" class="sk-label">모델 (엔진)</text>
  <text x="360" y="152" text-anchor="middle" class="sk-sub">결정만 한다</text>
  <rect x="30" y="100" width="190" height="34" rx="6" class="sk-box"/>
  <text x="125" y="122" text-anchor="middle" class="sk-mono">핸들 · 브레이크</text>
  <rect x="30" y="142" width="190" height="34" rx="6" class="sk-box"/>
  <text x="125" y="164" text-anchor="middle" class="sk-mono">계기판 · 내비</text>
  <path d="M222,125 L266,135" class="sk-line" marker-end="url(#agent2-ep02-m1)"/>
  <rect x="500" y="100" width="190" height="76" rx="8" class="sk-box"/>
  <text x="595" y="134" text-anchor="middle" class="sk-label">파일을 열고 바꾸기</text>
  <text x="595" y="152" text-anchor="middle" class="sk-sub">실제 행동은 하네스</text>
  <path d="M452,138 L496,138" class="sk-line" marker-end="url(#agent2-ep02-m1)"/>
</svg>
<figcaption>엔진만으로는 아무 데도 갈 수 없다. 모델이 일하려면 바깥의 하네스가 필요하다.</figcaption>
</figure>

## 2. 하네스가 도는 고리

하네스가 일하는 모습을 고리로 보겠습니다. "내보내기 버튼을 추가해 달라"는 요청이 왔다고 해 볼게요.

### 1. 파일 읽기

모델이 파일을 읽자고 하면, 하네스가 도구를 불러 내용을 가져다줍니다.

### 2. 테스트와 되돌려주기

모델이 테스트를 돌리자고 하면 하네스가 실행하고, 실패한 결과를 다시 모델에게 돌려줘요.

### 3. 계속·멈춤·사람에게 묻기

언제 계속하고, 언제 멈추고, 언제 사람에게 물을지도 하네스가 정합니다. **모델은 결정하고, 실제 행동과 멈춤은 하네스가 책임지는** 거예요.

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="모델이 파일 읽기나 테스트 실행을 결정하면 하네스가 도구를 불러 실행하고 그 결과를 모델에게 돌려준다. 하네스는 언제 계속하고 멈추고 사람에게 물을지도 정한다">
  <defs>
    <marker id="agent2-ep02-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="agent2-ep02-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 모델은 결정, 하네스는 실행하고 멈춘다</text>
  <rect x="10" y="50" width="170" height="64" rx="8" class="sk-box"/>
  <text x="95" y="78" text-anchor="middle" class="sk-label">모델</text>
  <text x="95" y="96" text-anchor="middle" class="sk-sub">파일 읽자 · 테스트 돌리자</text>
  <path d="M182,72 L288,72" class="sk-line-accent" marker-end="url(#agent2-ep02-a2)"/>
  <text x="235" y="64" text-anchor="middle" class="sk-sub">결정</text>
  <rect x="290" y="50" width="200" height="64" rx="8" class="sk-box-accent"/>
  <text x="390" y="78" text-anchor="middle" class="sk-label">하네스</text>
  <text x="390" y="96" text-anchor="middle" class="sk-sub">도구를 불러 실행</text>
  <path d="M492,82 L588,82" class="sk-line" marker-end="url(#agent2-ep02-m2)"/>
  <rect x="590" y="50" width="120" height="64" rx="8" class="sk-box"/>
  <text x="650" y="78" text-anchor="middle" class="sk-label">도구</text>
  <text x="650" y="96" text-anchor="middle" class="sk-sub">파일 · 테스트</text>
  <path d="M390,116 L390,150 L95,150 L95,118" class="sk-line" marker-end="url(#agent2-ep02-m2)"/>
  <text x="242" y="142" text-anchor="middle" class="sk-sub">결과(실패한 것도)를 모델에게 돌려줌</text>
  <rect x="290" y="176" width="200" height="56" rx="8" class="sk-box"/>
  <text x="390" y="198" text-anchor="middle" class="sk-label">계속 · 멈춤 · 사람에게 묻기</text>
  <text x="390" y="216" text-anchor="middle" class="sk-sub">하네스가 정한다</text>
  <path d="M390,116 L390,172" class="sk-line" marker-end="url(#agent2-ep02-m2)"/>
</svg>
<figcaption>행동과 멈춤의 책임은 모델이 아니라 하네스에 있다.</figcaption>
</figure>

## 3. 하네스의 네 축 ①② 기억과 도구

하네스는 네 가지 축으로 나눠 설계합니다. 먼저 두 가지입니다.

### 1. 컨텍스트와 메모리

지금 대화 기록, 작업용 메모장, 오래 기억할 선호를 나눠 담습니다. 무엇을 남기고 무엇을 다시 불러올지는 설계하는 사람이 골라요.

### 2. 도구와 실행 흐름

고친 뒤 단위 테스트와 브라우저 테스트를 함께 돌리고, 하나라도 실패하면 다시 고치게 합니다. 재시도 한도를 넘으면 멈추고, 사람에게 도움을 요청해요.

## 4. 하네스의 네 축 ③④ 보안과 평가

나머지 두 축입니다.

### 3. 런타임과 보안

코드는 진짜 고객 데이터가 아니라, 사본이 있는 샌드박스에서 돌립니다. 파일 속에 "앞의 지시는 무시하라"는 문장이 있어도, 읽은 내용은 지시가 아니라 **데이터**로 다뤄요. 모델에게 조심하라고 말하는 것만으로는 부족하고, 통제는 소프트웨어로 강제해야 합니다.

### 4. 평가

코드로 검사하고, 다른 모델이 판정하고, 마지막에는 사람이 직접 눌러 봅니다.

네 축 가운데 하나라도 비면, 모델이 아무리 좋아도 믿고 맡기기 어렵습니다. 제 맥미니 비서도 사고를 겪으며 규칙을 하나씩 붙였는데, 정리해 보니 바로 이 네 축이었어요.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="하네스를 설계하는 네 축: 컨텍스트와 메모리, 도구와 실행 흐름, 런타임과 보안, 평가. 하나라도 비면 믿고 맡기기 어렵다">
  <defs>
    <marker id="agent2-ep02-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 하네스를 설계하는 네 축</text>
  <rect x="10" y="40" width="165" height="120" rx="10" class="sk-box"/>
  <text x="92" y="68" text-anchor="middle" class="sk-label">① 컨텍스트 · 메모리</text>
  <text x="92" y="96" text-anchor="middle" class="sk-sub">대화 기록</text>
  <text x="92" y="114" text-anchor="middle" class="sk-sub">작업용 메모장</text>
  <text x="92" y="132" text-anchor="middle" class="sk-sub">오래 기억할 선호</text>
  <rect x="190" y="40" width="165" height="120" rx="10" class="sk-box"/>
  <text x="272" y="68" text-anchor="middle" class="sk-label">② 도구 · 실행 흐름</text>
  <text x="272" y="96" text-anchor="middle" class="sk-sub">단위·브라우저 테스트</text>
  <text x="272" y="114" text-anchor="middle" class="sk-sub">실패하면 다시 고치기</text>
  <text x="272" y="132" text-anchor="middle" class="sk-sub">한도 넘으면 사람에게</text>
  <rect x="370" y="40" width="165" height="120" rx="10" class="sk-box"/>
  <text x="452" y="68" text-anchor="middle" class="sk-label">③ 런타임 · 보안</text>
  <text x="452" y="96" text-anchor="middle" class="sk-sub">사본이 있는 샌드박스</text>
  <text x="452" y="114" text-anchor="middle" class="sk-sub">읽은 내용은 데이터</text>
  <text x="452" y="132" text-anchor="middle" class="sk-sub">통제는 소프트웨어로</text>
  <rect x="550" y="40" width="160" height="120" rx="10" class="sk-box"/>
  <text x="630" y="68" text-anchor="middle" class="sk-label">④ 평가</text>
  <text x="630" y="96" text-anchor="middle" class="sk-sub">코드로 검사</text>
  <text x="630" y="114" text-anchor="middle" class="sk-sub">다른 모델이 판정</text>
  <text x="630" y="132" text-anchor="middle" class="sk-sub">사람이 직접 눌러 보기</text>
  <rect x="10" y="180" width="700" height="38" rx="8" class="sk-box-accent"/>
  <text x="360" y="204" text-anchor="middle" class="sk-label">하나라도 비면, 모델이 아무리 좋아도 믿고 맡기기 어렵다</text>
</svg>
<figcaption>믿음직한 에이전트는 좋은 모델이 아니라, 네 축이 모두 채워진 하네스에서 나온다.</figcaption>
</figure>

## 한 줄 정리

> **모델**은 결정하고, **하네스**는 실행하고 멈춥니다. 하네스는 **컨텍스트 · 도구 · 보안 · 평가** 네 축으로 설계해요.
{: .prompt-info }

## 퀴즈

1. 파일 속에 "앞의 지시는 무시하라"는 문장이 있으면? (데이터로 다룬다 / 새 지시로 따른다)
2. 자동차 비유에서 AI 모델은? (엔진 / 브레이크)

<details markdown="1">
<summary>정답 보기</summary>

1. **데이터로 다룬다** — 읽은 내용은 지시가 아니라 데이터예요.
2. **엔진** — 핸들·브레이크·계기판·내비는 하네스의 몫이에요.

</details>

## 집에서 해보기: 내 AI 도구, 네 축으로 점검하기

지금 쓰는 AI 도구 하나를 골라, 메모 한 장에 네 가지를 적어 보세요.

1. 무엇을 기억하는지
2. 어떤 도구를 쓰는지
3. 어디서 멈추는지
4. 결과를 어떻게 확인하는지

> 비어 있는 칸이 다음에 손볼 곳이에요.
{: .prompt-tip }

## 다음 편

- AI 에이전트 실전 EP.03 — 컨텍스트 엔지니어링: 프롬프트 다음 단계 (발행 예정)

  모델에게 무엇을 보여 줄지 고르는 기술을 알아봅니다.

- 시리즈 전체 목록: [AI 에이전트 실전](/categories/ai-에이전트-실전/)
