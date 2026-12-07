---
title: "Copilot Fusion GA — 매 턴 모델을 고르는 코딩 에이전트 구조"
date: 2026-12-08 06:51:00 +0900
categories: [IT News]
tags: [github, copilot, ai-agent, cost]
description: GitHub가 Copilot Fusion을 모든 Copilot 플랜에서 GA했다. 턴마다 모델·워크플로·추론 강도를 고르는 구조와 비용 수치, 도입 전 점검할 점을 정리했다.
---

> 이 글은 GitHub 블로그의 "Copilot Fusion: #1 among coding agents, at one-third the cost"(2026-12-07)를 읽고 정리·재구성한 것이다. 수치는 모두 원문이 밝힌 주장이며, 직접 실행해 확인한 값이 아니다.
{: .prompt-info }

## 결론부터

- Copilot Fusion은 모든 Copilot 플랜에서 GA됐다. 모델 선택기에서 고르고 효율 수준(Standard·High·Max)만 정하면 된다.
- 핵심은 "가장 센 모델 하나"가 아니라 **턴마다 모델·워크플로·추론 강도를 바꾸는 라우팅**이다. 대부분의 턴은 단일 모델이 처리한다.
- 비용은 사용한 모델의 표준 요율로 청구되고, 2026-12-31까지 유료 플랜은 모델 비용 30% 할인이다. 벤치마크의 비용 수치는 정가 API 기준이라 구독 사용자의 체감과 다를 수 있다.

## 무엇이 GA됐나

원문에 따르면 Copilot Fusion은 연구 프리뷰였던 Project HydraFusion에서 나왔다. 사용 방법은 Copilot 클라이언트를 업데이트하고, 모델 선택기에서 Copilot Fusion을 고른 뒤 효율 수준을 정하는 것이다. 수준별 권장 용도는 이렇게 안내된다.

- Standard: 일상적인 수정, 질문, 빠른 버그 수정
- High: 대부분의 기능 개발과 디버깅
- Max: 대규모 리팩터링, 마이그레이션, 어려운 터미널 작업 같은 긴 다단계 작업

수준을 고르면 그 안에서 모델 조합이 고정되는 것이 아니라, 수준이 **허용하는 계획의 범위**가 정해진다. Standard는 효율적인 계획 몇 개, High는 중간, Max는 150개 이상의 계획과 가장 강한 모델·가장 높은 추론 강도까지 열어 둔다고 한다. 원문은 가능한 계획 조합이 수만 가지라고 설명하지만, 각 수준에 어떤 모델이 들어가는지는 밝히지 않는다.

## 세 가지 워크플로

<figure class="sketch">
<svg viewBox="0 0 720 300" role="img" aria-label="Single, Cascade, Critique 세 워크플로의 흐름">
  <defs>
    <marker id="fu-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 턴마다 고르는 세 워크플로</text>

  <text x="8" y="52" class="sk-label">Single</text>
  <rect x="120" y="34" width="150" height="40" rx="8" class="sk-box-accent"/>
  <text x="195" y="58" text-anchor="middle" class="sk-label">모델 1개가 처리</text>
  <text x="300" y="58" class="sk-sub">대부분의 턴은 여기서 끝</text>

  <text x="8" y="132" class="sk-label">Cascade</text>
  <rect x="120" y="108" width="130" height="44" rx="8" class="sk-box"/>
  <text x="185" y="134" text-anchor="middle" class="sk-label">효율 모델 시도</text>
  <path d="M252,130 L288,130" class="sk-line" marker-end="url(#fu-m1)"/>
  <rect x="290" y="108" width="130" height="44" rx="8" class="sk-box"/>
  <text x="355" y="128" text-anchor="middle" class="sk-label">읽기 전용 judge</text>
  <text x="355" y="144" text-anchor="middle" class="sk-sub">1~5점</text>
  <path d="M422,130 L458,130" class="sk-line" marker-end="url(#fu-m1)"/>
  <rect x="460" y="108" width="150" height="44" rx="8" class="sk-box-muted"/>
  <text x="535" y="128" text-anchor="middle" class="sk-label">3점 미만이면</text>
  <text x="535" y="144" text-anchor="middle" class="sk-sub">강한 모델이 수정</text>

  <text x="8" y="232" class="sk-label">Critique</text>
  <rect x="120" y="204" width="110" height="44" rx="8" class="sk-box"/>
  <text x="175" y="230" text-anchor="middle" class="sk-label">모델이 초안</text>
  <path d="M232,226 L268,226" class="sk-line" marker-end="url(#fu-m1)"/>
  <rect x="270" y="204" width="170" height="44" rx="8" class="sk-box"/>
  <text x="355" y="224" text-anchor="middle" class="sk-label">다른 계열 critic ≤3</text>
  <text x="355" y="240" text-anchor="middle" class="sk-sub">초안 검토</text>
  <path d="M442,226 L478,226" class="sk-line" marker-end="url(#fu-m1)"/>
  <rect x="480" y="204" width="130" height="44" rx="8" class="sk-box-accent"/>
  <text x="545" y="230" text-anchor="middle" class="sk-label">원 모델이 수정</text>
</svg>
<figcaption>비싼 협업(Cascade·Critique)은 예외이고, 기본값은 모델 하나다.</figcaption>
</figure>

Cascade는 효율 모델이 먼저 시도하고, 읽기 전용 judge가 1~5점으로 채점한다. 3점 이상이면 그대로 수용하고, 미만이면 더 강한 모델이 고친다. Critique는 한 모델이 초안을 쓰면 서로 다른 모델 계열의 critic이 최대 3개까지 검토하고, 원래 모델이 반영해 고친다. 라우팅은 턴의 요구사항을 점수화한 뒤 순서가 정해진 결정표를 따라 계획을 고르며, 이 표는 버전이 붙은 파일로 시작 시 검증된다고 한다. 모델 상태가 나쁘면 실패 대신 건강한 단일 모델로 대체한다는 설명도 있다.

## 수치를 읽는 법

원문이 제시한 수치는 Artificial Analysis Coding Agent Index v2.1(2026-12-04 평가)에 근거한다.

| 에이전트 | 지수 | 작업당 비용 | 토큰 | 시간 |
|---|---|---|---|---|
| Copilot Fusion Max | 60 | $4.13 | 7.7M | 30분 |
| Claude Code + Claude Opus 5.5(max) | 58 | $12.61 | 15.9M | 66분 |

Fusion Max는 17개 에이전트 중 1위이고, Opus 5.5(max) 조합 대비 비용 67% 감소, 토큰 약 절반, 시간 절반 이하라고 한다. Terminal-Bench 4.1에서는 71.2%로 1위, 총 평가 비용은 $2.0k로 비교 대상의 $4.7k·$16.5k보다 낮다는 주장이다.

여기서 조심할 부분은 세 가지다. 첫째, 1위와 2위의 지수 차이는 1점(60 대 59)이라 순위보다 **비용과 시간 차이**가 더 의미 있다. 둘째, 벤치마크 대상은 GitHub Copilot CLI의 Fusion Max이고, Standard·High의 절대 수치는 원문에 없다. 셋째, 비용은 정가 API 기준이며 할인과 구독 플랜은 제외돼 있어 Copilot 구독자가 실제로 내는 돈과 다르다.

원문이 스스로 밝힌 한계도 있다. 다턴 대화형 작업에서는 어떤 워크플로도 최적 단일 모델을 넘지 못했고, 강점은 길고 검증 가능한 터미널 작업이라고 한다. 대부분의 턴이 Single로 끝나는 이유도 이것이다.

## 설계에서 눈여겨볼 캐시

에이전트를 직접 만드는 사람에게는 이 부분이 가장 참고가 된다. 공급자는 캐시 읽기를 신규 입력의 약 1/10 가격으로 청구하는데, 모델을 자주 바꾸면 프롬프트 캐시가 깨진다. 원문에 따르면 초기 텔레메트리에서 같은 모델 계열의 턴 중 첫 요청부터 캐시를 완전히 맞힌 비율이 약 10건 중 1건이었고, 그 모델을 단독으로 돌릴 때는 10건 중 9건 가까이였다. 그래서 기본값으로 루트 모델을 유지하게 했고, 온라인 실험에서 루트 모델이 바뀌는 턴이 52%에서 37%로 줄었다. Fusion Max의 캐시 적중률은 95%로, 상위 5개 에이전트 중 최고와 같은 수준이라고 한다.

요약하면 "모델을 똑똑하게 섞는다"보다 "섞을수록 캐시 비용이 늘어나니 바꿀 때만 바꾼다"가 설계의 중심이다. 이 관점은 [Copilot 코드 리뷰의 멀티 리뷰어 구조](/posts/copilot-code-review-multi-reviewer-tiers/)에서 본 "리뷰어를 늘릴수록 비용이 올라가는 단계표"와 같은 계열이고, 모델 바깥의 제어 소프트웨어라는 점에서 [하네스 이야기](/posts/agent2-ep02-ai-harness/)와도 이어진다.

## 실무에서 달라지는 점

### 1. 조직 관리자: 모델 허용 목록이 곧 Fusion의 범위다

원문은 관리자가 Fusion이 쓸 수 있는 모델을 통제하고 기본값으로 지정할 수 있다고 한다. 외부 모델 사용을 제한해 둔 조직이라면 Fusion을 켜기 전에 허용 목록을 먼저 확인해야 한다. 목록이 좁으면 Cascade·Critique가 쓸 모델 조합도 좁아지므로 결과 품질 기대치도 같이 조정해야 한다. 세부 정책은 원문이 링크한 docs.github.com의 Copilot Fusion 문서에서 확인할 부분이다.

### 2. 비용 담당자: 모델별 청구와 12/31 할인 종료

사용한 각 모델이 표준 요율로 청구된다. 유료 플랜의 30% 할인은 12월 31일까지라, 1월 이후 비용은 할인 없이 계산해야 한다. 벤치마크의 "1/3 비용"을 예산 근거로 쓰기보다, 시범 기간에 같은 작업 몇 건을 기존 모델과 Fusion으로 돌려 사용량 지표를 비교하는 방식이 안전하다. 사용량 지표를 보는 방법은 [Copilot 사용량 API 글](/posts/copilot-usage-metrics-user-pull-request-activity/)을 참고하면 된다.

### 3. 개발팀 리드: 효율 수준을 작업 유형에 매핑해 둘 것

Max를 기본값으로 두면 짧은 수정에도 150개 이상의 계획이 열려 있어 비용이 예측하기 어려워진다. 원문의 권장대로 일상 수정은 Standard, 기능 개발은 High, 긴 마이그레이션·터미널 작업만 Max로 나누는 팀 규칙을 문서화하는 편이 낫다. 대화형으로 자주 되묻는 작업이 많은 팀이라면, 원문이 인정한 한계상 단일 모델과 차이가 작을 수 있다는 점도 감안한다.

### 4. 강사·교육 담당: "가장 좋은 모델"이라는 설명을 바꿀 때

교육 자료에서 모델을 하나 정해 가르치던 방식은 이제 설명이 부족하다. 모델 선택이 사람의 일이 아니라 라우터의 일이 되는 흐름, 그리고 그 라우터가 비용·캐시·품질을 동시에 최적화한다는 개념을 같이 가르치는 편이 낫다. 에이전트 설계 수업이라면 "judge 점수 3점 기준" 같은 수용 임계값을 직접 정해 보게 하는 예제로 쓸 수 있다.

### 5. 에이전트 제작자: 캐시 적중률을 지표로 넣을 것

자체 멀티 모델 에이전트를 만든다면 정확도와 토큰 수만 볼 것이 아니라, 모델 전환 비율과 캐시 적중률을 함께 기록해야 한다. 원문의 52%→37% 사례는 라우팅 정책이 비용에 얼마나 직접 영향을 주는지 보여 준다.

## 확인해야 할 것

원문은 Standard·High의 구체적 모델 구성과 단가를 공개하지 않았고, 한계 섹션도 따로 두지 않았다. 도입 결정 전에 docs.github.com의 Copilot Fusion 문서와 조직 정책 화면을 확인하자. 이 글은 원문을 정리한 것이라 직접 실행해 본 결과는 포함하지 않는다.

## 참고

- GitHub Blog, "Copilot Fusion: #1 among coding agents, at one-third the cost" (2026-12-07): https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/
- GitHub Docs, Copilot Fusion (원문이 링크한 문서, 이 글에서는 읽지 않음): https://docs.github.com/copilot/concepts/models/copilot-fusion
- 이전 글: [Copilot 코드 리뷰는 왜 리뷰어를 여러 명 쓰나](/posts/copilot-code-review-multi-reviewer-tiers/)
- 이전 글: [Copilot 사용량 API에 사용자별 PR 지표 추가](/posts/copilot-usage-metrics-user-pull-request-activity/)
