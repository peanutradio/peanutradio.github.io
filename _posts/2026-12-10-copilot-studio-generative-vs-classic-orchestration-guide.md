---
title: "Copilot Studio 오케스트레이션 고르기 — 생성형 vs 클래식 설정 가이드"
date: 2026-12-10 06:53:00 +0900
categories: [Copilot Studio]
tags: [copilot-studio, ai-agent, governance]
description: Copilot Studio 에이전트의 생성형·클래식 오케스트레이션 차이, 전환 메뉴 경로, 설명문 작성법, 알려진 제한을 문서 기준으로 정리했습니다.
---

> 이 글은 Microsoft Learn의 "Orchestrate agent behavior with generative AI"(Copilot Studio, 문서 갱신일 2026-11-10)를 읽고 정리·재구성한 것입니다. 화면 이름과 설정값은 이 문서에서 확인된 것만 적었고, 직접 실행해 본 기록은 아닙니다.
{: .prompt-info }

## 결론 3줄

- 새 에이전트는 기본이 생성형 오케스트레이션입니다. 주제(topic)를 **트리거 문구**가 아니라 **설명문**으로 고르므로, 설명문 품질이 곧 라우팅 품질입니다.
- 클래식은 "정해진 문구에 정해진 흐름"이 필요할 때 남겨 두는 선택지입니다. 질문 노드와 메시지 노드를 직접 짜야 합니다.
- 전환은 에이전트 **설정(Settings)** 한 곳에서 하지만, 기존 에이전트를 켜면 설명문이 자동 생성되므로 반드시 손봐야 합니다.

## 단계별 순서 (문서 기준)

### 1. 현재 방식 확인

문서에 따르면 이 기능은 "표준 하니스(standard harness)"로 동작하는 에이전트 또는 에이전트 플로에 적용됩니다. 사전 구성(prebuilt) 에이전트에서 만든 경우에는 그 에이전트의 구성이 방식을 정합니다. 또 관리자가 환경에서 생성형 오케스트레이션을 꺼 두면 그 환경의 에이전트는 클래식만 쓸 수 있습니다. 전환이 안 보이면 환경 설정부터 의심하세요.

### 2. 방식 전환

에이전트의 **Settings** 페이지 → **Generative AI** 섹션 → **Orchestration** → "Use generative AI orchestration for your agent's responses?"에서 **Yes**(생성형) 또는 **No**(클래식)를 고릅니다.

### 3. 주제 트리거 정리

생성형을 켜면 트리거 노드에서 **User says a phrase** 대신 **The agent chooses**가 쓰이고, 여기서 주제 설명을 추가·수정합니다. 클래식에서 넘어온 에이전트는 트리거 문구를 바탕으로 설명문이 자동 생성되는데, 문서는 이를 수정하라고 권합니다.

### 4. 설명문 다듬기

문서의 권고를 요약하면 다음과 같습니다.

- 한두 문장으로, 무엇을 하고 사용자에게 어떻게 도움이 되는지 쓴다. 능동태·현재형.
- 이름은 구체적이고 유일하게. 예: "Weather"보다 "Weather Forecast".
- 할 수 없는 것도 적어 겹침을 막는다. 예: "Current Weather"와 "Weather Forecast for Tomorrow".
- 전문 용어는 풀어 쓴다(예: earnings per share (EPS)). "This tool can answer questions" 같은 모호한 문장은 피한다.
- 데이터를 찾는 MCP 도구는 에이전트 지침에 대상 데이터와 필드를 명시한다. 범위가 넓으면 반복 검색으로 응답이 느려질 수 있다.

### 5. 중복 응답 막기

주제가 응답을 메시지가 아니라 출력 변수로 돌려줄 때는 "답변 완료 상태" 출력도 함께 돌려주라고 문서가 안내합니다. 오케스트레이터가 같은 요청에 두 번 답하는 것을 막기 위해서입니다. 계획을 중단하려면 **End all topics** 노드를 쓰고, **AI response generated**·**Plan complete** 트리거도 있습니다.

<figure class="sketch">
<svg viewBox="0 0 720 260" role="img" aria-label="클래식은 문구 매칭 후 단일 주제, 생성형은 설명문으로 여러 구성요소를 골라 순서대로 호출하는 비교">
  <defs>
    <marker id="cso-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="cso-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 같은 질문이 길을 찾는 두 가지 방식</text>
  <text x="0" y="48" class="sk-label">클래식</text>
  <rect x="80" y="30" width="130" height="40" rx="8" class="sk-box-muted"/>
  <text x="145" y="55" text-anchor="middle" class="sk-sub">사용자 질문</text>
  <rect x="270" y="30" width="170" height="40" rx="8" class="sk-box-muted"/>
  <text x="355" y="55" text-anchor="middle" class="sk-sub">트리거 문구 매칭</text>
  <rect x="500" y="30" width="190" height="40" rx="8" class="sk-box-muted"/>
  <text x="595" y="55" text-anchor="middle" class="sk-sub">주제 1개 (없으면 지식)</text>
  <path d="M212,50 L268,50" class="sk-line" marker-end="url(#cso-m1)"/>
  <path d="M442,50 L498,50" class="sk-line" marker-end="url(#cso-m1)"/>
  <text x="0" y="158" class="sk-label">생성형</text>
  <rect x="80" y="130" width="130" height="50" rx="8" class="sk-box"/>
  <text x="145" y="160" text-anchor="middle" class="sk-sub">사용자 질문</text>
  <rect x="270" y="130" width="170" height="50" rx="8" class="sk-box-accent"/>
  <text x="355" y="153" text-anchor="middle" class="sk-label">설명문으로 선택</text>
  <text x="355" y="170" text-anchor="middle" class="sk-sub">주제·도구·에이전트·지식</text>
  <rect x="500" y="130" width="190" height="50" rx="8" class="sk-box"/>
  <text x="595" y="153" text-anchor="middle" class="sk-label">부족한 입력 질문 생성</text>
  <text x="595" y="170" text-anchor="middle" class="sk-sub">순서대로 호출·응답 생성</text>
  <path d="M212,155 L268,155" class="sk-line" marker-end="url(#cso-m1)"/>
  <path d="M442,155 L498,155" class="sk-line-accent" marker-end="url(#cso-a2)"/>
  <text x="80" y="230" class="sk-sub">생성형: 여러 주제를 연결할 수 있음 (문서 예: 매장 운영시간 + 가까운 매장 찾기)</text>
</svg>
<figcaption>생성형에서는 라우팅의 근거가 트리거 문구에서 설명문으로 옮겨 가므로, 설명문이 곧 설정값이다.</figcaption>
</figure>

## 판단표 — 어떤 방식을 고를까

| 기준 | 생성형 | 클래식 |
|---|---|---|
| 주제 선택 | 주제의 목적 설명 | 트리거 문구 매칭 |
| 도구 호출 | 이름·설명으로 호출 가능 | 주제 안에서 명시적으로만 |
| 지식 검색 | 선제적으로 검색 가능 | 일치 주제가 없을 때의 대안, 또는 주제에서 호출 |
| 여러 구성요소 | 조합 가능 | 단일 주제 선택, 없으면 지식 |
| 누락 입력 | 질문 자동 생성 | 질문 노드를 직접 작성 |
| 응답 | 수집 정보로 자동 생성 | 메시지 노드 필요 |
| 하위·연결 에이전트 | 설명으로 선택 | 해당 없음 |
| 맞는 상황 | 요청이 다양하고 도구·지식이 여럿 | 문구와 흐름이 고정된 소수 시나리오 |

마지막 행은 위 문서 비교표를 바탕으로 한 이 글의 판단이며, 문서가 직접 권하는 문장은 아닙니다.

## 자주 막히는 지점

### 1. 전환 메뉴가 없거나 클래식만 된다

관리자가 환경에서 생성형 오케스트레이션을 꺼 둔 경우 그 환경에서는 클래식만 가능하다고 문서에 나옵니다. 에이전트 문제로 오해하기 쉬우니 환경 관리자에게 먼저 확인하세요.

### 2. 사용자 정의 엔터티를 입력 매개변수로 못 쓴다

도구와 주제는 사용자 정의 엔터티(닫힌 목록·정규식)를 입력 매개변수로 지원하지 않습니다. 문서의 대안은 질문 노드를 쓰는 것입니다.

### 3. 모호한 질문에서 "여러 주제 일치" 주제가 불리지 않는다

생성형 에이전트는 아직 **Multiple Topics Matched** 시스템 주제를 호출하지 않습니다. 문서는 테스트할 때 그 주제를 꺼 두라고 안내하며, 문제가 해결되면 자동으로 동작할 수 있다고 적습니다. 대신 설명문에 "무엇을 못 하는지"를 적어 겹침을 줄이세요.

### 4. 지식 검색에서 Conversational boosting이 안 쓰인다

생성형 오케스트레이션은 지식을 검색할 때 **Conversational boosting** 시스템 주제를 쓰지 않으며, 생성형 답변 노드의 클래식 데이터 소스(사용자 지정 포함)에도 같은 제한이 있습니다. 지식 소스 선택은 [지식 소스 고르는 법](/posts/copilot-studio-knowledge-sources-guide/)을 함께 보세요.

### 5. 응답이 느리거나 이전 대화를 잊는다

여러 차례 계획 때문에 응답이 느려질 수 있습니다. 문서의 완화책은 지침 수정, 처리량 큰 질문을 생성형 답변 노드로 우회, 다른 지원 모델 평가입니다. 대화 이력이 제한적이라 앞선 정보를 다시 물을 수 있고, 새 테스트 대화와 Teams 같은 장기 대화에서 응답이 다를 수 있습니다. 또 기본 **Reset Conversation** 주제는 전역 변수만 지우고 대화 이력은 지우지 않으므로, 플래너 이력을 비우려면 **Clear variable values** 노드의 **Conversation history for the current session** 옵션을 써야 합니다.

### 6. 링크가 일반 텍스트로 나온다

Word·PDF·웹 페이지 지식 소스의 하이퍼링크는 응답에서 일반 텍스트로 보입니다.

## 도입 전 점검표

- 환경에서 생성형 오케스트레이션이 허용되어 있는가
- 모든 주제·도구의 설명문이 한두 문장, 고유 이름, 한계 명시를 지켰는가
- 사용자 정의 엔터티가 필요한 입력은 질문 노드로 처리했는가
- Multiple Topics Matched 주제를 테스트 중 꺼 두었는가
- **Conversation Start** 주제에 AI 생성 내용 고지를 넣었는가(문서 권고)
- MCP 도구를 쓴다면 지침에 대상 데이터·필드를 적었는가. MCP 연결 자체는 [MCP 서버 붙이기](/posts/copilot-studio-mcp-onboarding-wizard-guide/)를 참고

문서의 해당 페이지에는 라이선스·과금 설명이 없습니다. 크레딧 소모나 모델 비용은 별도 문서에서 확인해야 합니다.

## 참고

- [Orchestrate agent behavior with generative AI — Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-generative-actions)
- [Generative mode guidance (문서 내 링크, 미확인)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/generative-mode-guidance)
- [Knowledge in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-copilot-studio)
- [Topic triggers](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-triggers)
