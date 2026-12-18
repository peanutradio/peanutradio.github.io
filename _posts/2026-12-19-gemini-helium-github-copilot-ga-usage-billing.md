---
title: "Gemini Helium Copilot GA — 사용량 과금 전용, 연간 구독은 제외"
date: 2026-12-19 06:53:00 +0900
categories: [IT News]
tags: [copilot, github, cost, llm]
description: GitHub Copilot에 Gemini Helium이 정식 출시됐다. 사용량 기반 과금 플랜에서만 쓸 수 있고, 프리미엄 요청을 쓰는 연간 구독에는 포함되지 않는다.
---

> 이 글은 GitHub Changelog의 "Gemini Helium in GitHub Copilot"(2026-12-18) 발표를 읽고 정리·재구성한 것입니다. 원문에 없는 해석은 제 의견으로 구분해 적었습니다.
{: .prompt-info }

## 결론부터

Gemini Helium이 GitHub Copilot에서 정식 출시(GA)됐습니다. 원문은 이 모델을 "도구 호출이 이어지는 작업"을 처리하는 에이전트 코딩용으로 소개합니다. 이번 소식에서 모델 성능 못지않게 중요한 건 **과금 조건**입니다.

- 사용량 기반 과금(usage-based billing)을 쓰는 플랜에서만 제공됩니다.
- 프리미엄 요청(premium requests)을 쓰는 연간 구독에는 포함되지 않습니다.
- 가격은 제공사 list price 기준으로 청구됩니다.

원문에는 달러 단위의 가격이 없습니다. 그래서 이 글에도 금액은 적지 않습니다. 정확한 단가는 원문이 연결한 "Models and pricing for GitHub Copilot" 문서에서 확인해야 합니다.

## 원문이 밝힌 내용

### 제공 대상

Copilot Pro, Pro+, Max, Business, Enterprise 플랜이 대상입니다. 단, 모두 사용량 기반 과금을 쓰는 경우입니다. 같은 플랜 이름이라도 연간 구독이고 프리미엄 요청 방식이 남아 있다면 이 모델이 안 보일 수 있습니다.

### 제공 표면

모델 선택기에서 고를 수 있는 곳은 VS Code, Visual Studio, Copilot CLI, Copilot 클라우드 에이전트, GitHub Copilot 앱, github.com, GitHub Mobile(iOS·Android), JetBrains, Xcode, Eclipse, Copilot SDK입니다. 원문은 그중 Copilot 앱, CLI, VS Code에서 써 보라고 안내합니다.

### 출시 방식과 관리

출시는 점진적입니다. 원문은 "아직 안 보이면 나중에 다시 확인하라"고 합니다. Business·Enterprise 관리자는 Copilot 정책 설정에서 접근을 제어할 수 있습니다. 원문에는 이런 문장도 있습니다. 기본 모델 활성화(default model enablement) 아래에서는, 관리자가 전역 기본값을 끄지 않았거나 이 모델을 명시적으로 막지 않았다면 새 모델이 자동으로 켜집니다.

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="Gemini Helium을 쓸 수 있는 조건: 사용량 기반 과금 플랜이면 모델 선택기에 나타나고, 프리미엄 요청을 쓰는 연간 구독이면 포함되지 않는다">
  <defs>
    <marker id="gh-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="gh-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① Gemini Helium이 내 모델 선택기에 뜨는 조건</text>
  <rect x="8" y="90" width="150" height="56" rx="8" class="sk-box"/>
  <text x="83" y="114" text-anchor="middle" class="sk-label">우리 조직 플랜</text>
  <text x="83" y="132" text-anchor="middle" class="sk-sub">과금 방식 확인</text>
  <rect x="250" y="40" width="200" height="56" rx="8" class="sk-box-accent"/>
  <text x="350" y="64" text-anchor="middle" class="sk-label">사용량 기반 과금</text>
  <text x="350" y="82" text-anchor="middle" class="sk-sub">Pro·Pro+·Max·Business·Enterprise</text>
  <rect x="250" y="150" width="200" height="56" rx="8" class="sk-box-muted"/>
  <text x="350" y="174" text-anchor="middle" class="sk-label">프리미엄 요청 연간 구독</text>
  <text x="350" y="192" text-anchor="middle" class="sk-sub">이 모델은 포함 안 됨</text>
  <rect x="540" y="40" width="170" height="56" rx="8" class="sk-box-accent"/>
  <text x="625" y="64" text-anchor="middle" class="sk-label">모델 선택기에 표시</text>
  <text x="625" y="82" text-anchor="middle" class="sk-sub">점진 출시 · 정책으로 제어</text>
  <path d="M160,106 L246,70" class="sk-line-accent" marker-end="url(#gh-a1)"/>
  <path d="M160,130 L246,176" class="sk-line" marker-end="url(#gh-m1)"/>
  <path d="M452,68 L536,68" class="sk-line-accent" marker-end="url(#gh-a1)"/>
</svg>
<figcaption>모델이 GA라고 해서 모두에게 열리는 게 아니라, 과금 방식이 먼저 갈린다.</figcaption>
</figure>

## 이 소식을 읽는 제 시각

여기서부터는 원문에 없는 해석입니다.

### 모델 소식인데 읽는 순서는 과금이 먼저

보통 새 모델 소식은 벤치마크부터 읽게 됩니다. 이번 changelog에는 성능 수치가 없습니다. 있는 건 어느 플랜에서, 어떤 과금으로, 어디에서 쓰는가입니다. 팀 단위로 보면 "좋은 모델이 나왔다"보다 "우리 구독 방식에서 쓸 수 있나"가 먼저 걸리는 질문이 됩니다.

### 에이전트 코딩은 호출 횟수가 곧 비용

원문이 이 모델의 용도로 꼽은 "연속된 도구 호출"은 한 번의 요청이 내부에서 여러 번 모델을 부르는 작업 방식입니다. 사용량 기반 과금에서는 이 호출들이 모두 사용량으로 잡힙니다. 정확히 어떻게 계량되는지는 원문에 없으므로 단정하지 않겠습니다. 다만 같은 질문이라도 채팅 한 번과 에이전트가 파일을 읽고 고치고 테스트를 돌리는 작업은 소비량이 다를 수 있다는 점은 짚어 둘 만합니다. 모델이 매 턴 라우팅되는 구조는 [Copilot Fusion GA 정리](/posts/copilot-fusion-ga-model-routing/)에서, 에이전트 분기 판단을 전용 모델에 맡기는 시도는 [Decision models 프리뷰](/posts/copilot-decision-models-preview/)에서 다뤘습니다. 모델 선택지가 늘수록 "어느 단계에 어떤 모델을 쓸까"가 비용과 직결됩니다.

### 점진 출시와 자동 활성화는 서로 다른 문제

"아직 안 보임"과 "관리자가 몰랐는데 켜져 있음"은 다른 사건입니다. 전자는 시간이 지나면 해결됩니다. 후자는 기본 모델 활성화 설정을 어떻게 뒀느냐에 달려 있습니다.

## 실무에서 달라지는 점

### 관리자: 기본 모델 활성화 설정부터 확인

Business·Enterprise를 운영한다면 Copilot 정책 설정에서 전역 기본값이 켜져 있는지 봅니다. 원문 기준으로 켜져 있고 이 모델을 따로 막지 않았다면 새 모델은 자동으로 활성화됩니다. 사용량 기반 과금이라면 사용자가 선택하는 순간부터 비용이 생길 수 있으므로, 쓰게 할지 말지를 출시 전에 정해 두는 편이 안전합니다.

### 구독 담당자: 우리 플랜이 어느 과금 방식인지 구분

Pro·Business 같은 플랜 이름만으로는 부족합니다. 원문은 프리미엄 요청을 쓰는 연간 구독에는 포함되지 않는다고 못 박았습니다. 사용자가 "다른 사람은 보이는데 나는 안 보인다"고 문의하면, 점진 출시와 구독 방식 두 가지를 순서대로 확인하게 됩니다.

### 개발자: 표면이 많으니 한 곳에서 먼저 써 본다

표면이 11곳이라 환경마다 선택기 위치가 다릅니다. 도입 평가는 CLI나 VS Code처럼 원문이 먼저 안내한 곳 한두 군데에서 시작하고, 팀 표준을 정한 뒤에 JetBrains·Xcode 등으로 넓히는 편이 혼선이 적을 겁니다.

### 교육·내부 안내: 모델 이름보다 확인 방법을 가르치기

모델은 계속 바뀝니다. 교육에서는 특정 모델 이름보다 "공식 모델·가격 문서에서 플랜별 가용 여부와 과금 단위를 확인하는 습관"을 강조하는 편이 오래 갑니다. 이번 사례처럼 GA 문구 뒤에 과금 조건이 숨어 있기 때문입니다.

### 비용 보고: 금액은 문서에서 직접 확인

원문에 가격 숫자가 없으므로 내부 보고서에 단가를 쓰려면 반드시 공식 가격 문서를 기준으로 삼아야 합니다. 이 글의 내용만으로 예산을 짜지 않길 권합니다.

## 아직 확인되지 않은 것

- 원문에는 Gemini Helium의 성능 수치, 컨텍스트 길이, 구체적인 단가가 없습니다.
- 모델 이름으로 보면 Google 계열로 짐작되지만, 이 changelog 본문은 제공사를 명시하지 않고 "제공사 list price"라고만 씁니다.
- 직접 써 보지 않았습니다. 이 글은 발표 내용의 정리입니다.

## 참고

- [Gemini Helium in GitHub Copilot — GitHub Changelog (2026-12-18)](https://blog.github.com/changelog/2026-12-18-gemini-helium-in-github-copilot/)
- [Models and pricing for GitHub Copilot](https://docs.github.com/copilot/reference/copilot-billing/models-and-pricing)
- [Manage policies for Copilot (organization)](https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/manage-policies)
- [Supported AI models in GitHub Copilot](https://docs.github.com/copilot/reference/ai-models/supported-models)
- 이어 읽기: [Copilot Fusion GA — 매 턴 모델을 고르는 코딩 에이전트 구조](/posts/copilot-fusion-ga-model-routing/), [Copilot Decision models 프리뷰](/posts/copilot-decision-models-preview/)
