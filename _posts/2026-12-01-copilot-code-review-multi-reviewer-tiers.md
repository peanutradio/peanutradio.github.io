---
title: "Copilot 코드 리뷰는 왜 리뷰어를 여러 명 쓰나 — 3단계 비용·품질표"
date: 2026-12-01 06:53:00 +0900
categories: [IT News]
tags: [github, copilot, ai-agent, cost]
description: GitHub가 Copilot 코드 리뷰를 Lite·Balanced·Max 3단계로 나누며 공개한 구성과 수치를 정리하고, 어느 PR에 어느 단계를 쓸지 기준을 적었다.
---

> 이 글은 GitHub 블로그의 "More agents, fewer blind spots: inside GitHub Copilot code review"(2026-11-30)를 읽고 정리·재구성한 것입니다. 수치는 모두 원문이 밝힌 GitHub 자체 실험 결과이며, 제가 직접 돌려 본 값이 아닙니다.
{: .prompt-info }

## 결론부터

Copilot 코드 리뷰의 Lite·Balanced·Max는 "더 똑똑한 모델 하나"가 아니라 "여러 리뷰어를 병렬로 돌리고 결과를 합치는 구조"의 강도 차이입니다. GitHub가 공개한 온라인 실험에서 리뷰 한 건당 중앙값 비용은 $0.19, $1.18, $7.90으로 단계마다 약 6배씩 뛰고, 재현율(실제 문제를 찾아내는 비율)은 57%, 61%, 67%로 오릅니다. 비용은 6배씩 늘지만 재현율은 몇 %p씩만 오른다는 점이 이 글의 핵심입니다. 그래서 모든 PR에 Max를 거는 건 답이 아니고, PR의 성격에 따라 단계를 나눠 쓰는 쪽이 맞아 보입니다.

## 왜 리뷰어를 여러 명 쓰나

원문의 출발점은 단순한 확률입니다. 한 번 리뷰할 때 어떤 버그를 잡을 확률이 60%인 리뷰어가 있다면, 독립적으로 두 번 돌렸을 때 적어도 한 번은 잡을 확률이 84%, 세 번이면 94%입니다(1 − (1 − p)^n). 병렬로 돌리면 시간은 가장 느린 리뷰어를 기다리는 만큼만 늘고, 비용은 횟수만큼 늘어납니다.

같은 모델을 반복해서는 세 번째 이후로 효과가 줄어듭니다. 그래서 서로 다른 모델을 섞습니다. 원문은 ReviewBench(오프라인 벤치마크)에서 GPT-6.1 Sol과 Claude Opus 5.5를 섞은 구성이 PR당 평균 $3 예산에서 치명적 버그 검출률을 61.3%에서 66.2%로 끌어올렸다고 설명합니다. 다만 이 $3 수치는 벤치마크 예산 기준이고, 아래 세 단계의 실제 요금과는 다른 이야기입니다.

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="여러 리뷰어가 병렬로 지적을 내고 집계 단계에서 중복과 오탐을 걸러 최종 리뷰가 되는 흐름">
  <defs>
    <marker id="cr-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="cr-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 여러 리뷰어 → 집계 → 최종 리뷰</text>
  <rect x="8" y="100" width="110" height="52" rx="8" class="sk-box"/>
  <text x="63" y="124" text-anchor="middle" class="sk-label">Pull Request</text>
  <text x="63" y="142" text-anchor="middle" class="sk-sub">변경 내용</text>
  <rect x="200" y="36" width="150" height="40" rx="8" class="sk-box"/>
  <text x="275" y="61" text-anchor="middle" class="sk-label">리뷰어 A (모델 1)</text>
  <rect x="200" y="106" width="150" height="40" rx="8" class="sk-box"/>
  <text x="275" y="131" text-anchor="middle" class="sk-label">리뷰어 B (모델 2)</text>
  <rect x="200" y="176" width="150" height="40" rx="8" class="sk-box"/>
  <text x="275" y="201" text-anchor="middle" class="sk-label">리뷰어 C (모델 1)</text>
  <path d="M120,118 L196,58" class="sk-line" marker-end="url(#cr-m1)"/>
  <path d="M120,126 L196,126" class="sk-line" marker-end="url(#cr-m1)"/>
  <path d="M120,134 L196,196" class="sk-line" marker-end="url(#cr-m1)"/>
  <rect x="430" y="90" width="130" height="72" rx="8" class="sk-box-accent"/>
  <text x="495" y="118" text-anchor="middle" class="sk-label">집계</text>
  <text x="495" y="136" text-anchor="middle" class="sk-sub">Voting 또는</text>
  <text x="495" y="150" text-anchor="middle" class="sk-sub">Agentic</text>
  <path d="M352,58 L426,112" class="sk-line" marker-end="url(#cr-m1)"/>
  <path d="M352,126 L426,126" class="sk-line" marker-end="url(#cr-m1)"/>
  <path d="M352,196 L426,142" class="sk-line" marker-end="url(#cr-m1)"/>
  <rect x="610" y="100" width="100" height="52" rx="8" class="sk-box"/>
  <text x="660" y="124" text-anchor="middle" class="sk-label">최종 리뷰</text>
  <text x="660" y="142" text-anchor="middle" class="sk-sub">중복·오탐 제거</text>
  <path d="M562,126 L606,126" class="sk-line-accent" marker-end="url(#cr-a1)"/>
</svg>
<figcaption>품질은 리뷰어 수만이 아니라 "결과를 어떻게 합치느냐"에서도 갈린다.</figcaption>
</figure>

## 집계 방식 두 가지

리뷰어가 여럿이면 같은 지적이 중복되고 틀린 지적도 섞입니다. 이를 정리하는 방식이 둘입니다.

### Voting

중복 지적을 묶고 지적마다 득표를 센 다음, 기준 득표 수에 못 미치는 지적을 버립니다. LLM 호출이 중복 제거용 한 번씩이라 빠르고 쌉니다. 원문의 예시에서는 지적 3건(진짜 2, 가짜 1)에 대해 기준을 1표로 잡으면 오탐이 하나 남고(정밀도 67%), 3표로 올리면 진짜 버그 하나를 놓칩니다(재현율 50%). 2표가 가장 좋았지만 원문도 적정 기준은 PR마다 다를 수 있다고 적었습니다.

### Agentic aggregation

에이전트가 지적을 직접 검토하고, 의견이 갈리면 코드를 다시 읽어 반박 여부를 확인합니다. 예시에서는 한 리뷰어가 낸 "상품이 없으면 엔드포인트가 죽는다"는 지적을, 다른 파일에 이미 404 처리가 있다는 걸 확인해 걸러냅니다. 느리고 비싸지만 실험에서 더 품질 높은 지적을 냈다는 것이 원문 주장입니다.

## 세 단계 구성과 수치

| 구분 | Lite | Balanced | Max |
|---|---|---|---|
| 리뷰어 | GPT-5.6 Luna ×4 | GPT-6.1 Sol ×3 | GPT-6.1 Sol ×4, Claude Opus 5.5 ×2, GPT-6 Astra ×2 |
| 집계 | voting | agentic (GPT-6 Astra) | agentic (GPT-6.1 Sol) |
| 정밀도 / 재현율 | 69% / 57% | 75% / 61% | 73% / 67% |
| 비용 중앙값 (평균) | $0.19 ($0.27) | $1.18 ($1.50) | $7.90 ($9.27) |
| 시간 중앙값 | 약 4분 | 약 4분 | 약 12분 (90분위 20분) |
| 리뷰당 지적 수 | 1.24 | 1.14 | 2.01 |

출처는 모두 원문입니다. 측정 조건도 알아 둘 만합니다. Lite·Balanced는 9/16~10/7 사이 외부 포함 약 140만 건의 PR에서, Max는 10/2~10/7 사이 GitHub·Microsoft 내부 리뷰 3만 건에서 쟀습니다. 표본의 성격이 다르니 Max와 나머지를 같은 잣대로 직접 비교할 때는 조심해야 합니다. 정밀도·재현율도 사람이나 다른 에이전트가 지적한 것과 견주어 리뷰 시점에 추정한 값이고, 고정된 정답지에 대고 잰 값이 아닙니다.

눈에 띄는 점이 둘 있습니다. Balanced는 Lite보다 지적 수가 오히려 적은데(1.14 대 1.24) 개발자가 실제로 고친 비율은 높습니다. 치명적 지적 반영률이 Lite 59.9%, Balanced 70.0%, Max 76.3%입니다. 그리고 Balanced의 정밀도가 가장 높습니다. 모델을 많이 쓴다고 정밀도가 오르는 게 아니라, 재현율을 올리는 대가로 잡음이 조금 섞일 수 있다는 뜻으로 읽힙니다. 이건 제 해석입니다.

## 실무에서 달라지는 점

### 1. PR 종류별로 단계를 나눈다

원문도 잦은 반복 단계에는 Lite, 머지에 가까운 PR에는 Balanced나 Max를 권합니다. 팀 입장에서는 초안·실험 브랜치는 Lite, 릴리스 브랜치로 향하는 PR이나 인증·결제·권한을 건드린 PR은 상위 단계로 나누는 규칙을 문서로 만들어 두면 좋습니다. 설정 위치와 단계별 과금 단위는 이 글에 나와 있지 않으니, 도입 전에 GitHub 문서의 consumption 항목을 확인해야 합니다.

### 2. 비용 추정은 평균 기준으로 한다

중앙값 $7.90이어도 평균은 $9.27입니다. 큰 PR이 평균을 끌어올린다는 뜻이므로, 월 예산은 PR 건수 × 중앙값이 아니라 평균에 여유를 더해 잡는 편이 안전합니다. 단계 하나를 올릴 때마다 약 6배라는 원문의 목표 비용 설명도 같이 기억해 두세요.

### 3. 청구 주체를 먼저 정리한다

12/30부터 과금 기본값이 조직 청구로 바뀝니다([관련 글](/posts/copilot-code-review-billing-default-organization/)). Max처럼 건당 비용이 큰 단계를 켜기 전에 누가 비용을 내는지부터 정해 두는 게 순서입니다. 정책을 API로 일괄 관리하려는 팀은 [코드 리뷰 설정 API 글](/posts/copilot-code-review-api-management/)도 같이 보세요.

### 4. 리뷰 시간을 일정에 넣는다

Max는 중앙값 12분, 90분위 20분입니다. 머지 직전에 처음 돌리면 대기가 병목이 됩니다. PR을 리뷰 요청 상태로 일찍 올리는 습관, 또는 CI와 병행해서 돌리는 흐름을 교육 때 강조할 만합니다.

### 5. 강의에서는 "에이전트가 많다 = 정확하다"로 가르치지 않는다

이 글의 수치는 "독립적인 여러 시도 + 집계"가 확률을 올린다는 사례일 뿐, 에이전트를 늘리면 무조건 좋아진다는 근거가 아닙니다. 집계 방식과 비용 상한이 함께 설계되어야 한다는 점을 멀티 에이전트 설계 사례로 쓰기 좋습니다. Azure Repos에서 쓰는 팀은 [GA 점검표](/posts/azure-repos-copilot-code-review-ga/)와 단계 구성이 어떻게 대응되는지도 확인해야 합니다. 이 글만으로는 알 수 없습니다.

## 아직 확인되지 않은 것

- 이 글에는 GA·프리뷰 같은 제공 상태와 플랜별 사용 가능 여부가 없습니다. Max는 10/28 changelog에서 출시됐다는 링크만 있습니다.
- Lite의 voting 기준 득표 수와 설정 메뉴 경로, 단계 선택 방법은 적혀 있지 않습니다.
- 본문의 "치명적 검출률 +4.9%p"와 그래프 주석의 "4.70%p"가 서로 다릅니다. 이 글은 본문 수치를 썼습니다.
- PR 부분별로 리뷰 페르소나를 배정하는 동적 코드 리뷰는 지금 기능이 아니라 "working toward"로 적힌 방향성입니다.

저는 직접 실행해 보지 않았고, 위 내용은 원문과 그 안의 GitHub 실험 결과를 정리한 것입니다.

## 참고

- GitHub Blog, More agents, fewer blind spots: inside GitHub Copilot code review (2026-11-30): <https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/>
- GitHub Changelog, Copilot code review: Max와 approvals (2026-10-28): <https://github.blog/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals>
- ReviewBench: <https://review-bench.ai/>
- GitHub Docs, Copilot code review 예상 사용량: <https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review#estimated-consumption>
