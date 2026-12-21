---
title: "Claude Opus 5.6·Sonnet 5.6 출시 — 가격 동결과 우회 규칙"
date: 2026-12-22 06:51:00 +0900
categories: [IT News]
tags: [claude, llm, cost]
description: Claude Opus 5.6과 Sonnet 5.6이 이전 모델과 같은 가격으로 나왔다. thinking 상시 적용, 분류기 우회, 데이터 보존 조건까지 도입 전에 볼 것을 정리했다.
---

> 이 글은 Anthropic의 2026년 12월 21일 발표 [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)을 읽고 정리·재구성한 것입니다. 성능 수치는 모두 Anthropic이 공개한 값이고, 따로 검증하지 않았습니다.
{: .prompt-info }

결론부터 적습니다.

- 토큰 단가는 그대로이고 성능은 올랐습니다. 다만 작업당 비용은 같다고 볼 수 없습니다.
- API에서 thinking을 끄던 코드는 고쳐야 합니다. 끄는 요청은 오류가 납니다.
- 특정 분야 요청은 분류기가 잡아 이전 모델로 넘깁니다. 모델 이름만 보고 품질을 가정하면 안 됩니다.

## 무엇이 나왔나

| 항목 | Opus 5.6 | Sonnet 5.6 |
|---|---|---|
| 모델 ID | `claude-opus-5-6` | `claude-sonnet-5-6` |
| 입력 / 출력 (100만 토큰당) | $4 / $20 | $2 / $10 |
| Terminal-Bench 4.1 | 73.0% | 67.9% |
| FrontierCode 2.0 Main (Xhigh) | 57.6% | 52.1% |

두 모델 모두 직전 모델과 가격이 같고, Sonnet 5.6의 토큰 단가는 Opus 5.6의 절반입니다. 발표일부터 AWS, Google Cloud, Microsoft Foundry를 포함한 모든 플랫폼에서 쓸 수 있습니다. claude.ai 무료 플랜의 기본 모델도 Sonnet 5.6이 됐습니다.

Anthropic은 Opus 5.6이 자료를 더 깊이 읽고 결과를 더 꼼꼼히 확인하며, 특히 시각·공간 인식이 좋아졌다고 설명합니다. Sonnet 5.6은 반복 업무의 정확도를 내세웁니다. 외부 테스터가 540페이지 분량의 회사 문서를 감사하게 했더니, 심어 둔 오류의 94%를 찾았다고 합니다. Sonnet 5.5는 65%였습니다.

## 표를 볼 때 걸러 읽을 부분

모든 항목에서 앞서는 것은 아닙니다. 발표에 실린 표를 그대로 보면 이렇습니다.

- 업무 자동화 지표인 AutomationBench 1.5에서는 Gemini 4 Neon이 71.0%로 Opus 5.6(63.0%)보다 높습니다.
- Terminal-Bench 4.1에서 Sonnet 5.6(67.9%)은 Sonnet 5.5(68.8%)보다 조금 낮습니다.
- 점수는 별도 표기가 없으면 각 모델의 최고 effort 설정 기준입니다.

그래서 "5.6이 더 좋다"를 "우리 작업에서도 더 좋다"로 바로 옮기기는 어렵습니다. 자주 시키는 작업 몇 개를 골라 두 버전에 같은 입력을 넣고 비교하는 것이 가장 빠릅니다.

비용도 마찬가지입니다. 단가는 같지만 Sonnet 5.6은 코딩할 때 더 많은 도구를 컨텍스트에 끌어와서, Claude Code 기본 설정에서 비용이 약 10% 더 든다고 Anthropic이 직접 밝혔습니다. 반대로 effort를 Low로 낮추면 비용을 줄이면서도 Sonnet 5.5보다 나은 결과가 나온다고 합니다. 이제 비용은 모델 선택만이 아니라 effort 설정까지 묶어서 정해야 합니다.

<figure class="sketch">
<svg viewBox="0 0 720 320" role="img" aria-label="Claude 5.6 모델에 들어온 요청이 분류기를 거쳐 그대로 처리되거나 이전 모델로 넘어가는 흐름">
  <defs>
    <marker id="cos-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 요청이 이전 모델로 넘어가는 경로</text>
  <rect x="8" y="130" width="130" height="52" rx="8" class="sk-box"/>
  <text x="73" y="161" text-anchor="middle" class="sk-label">요청</text>
  <rect x="190" y="130" width="140" height="52" rx="8" class="sk-box-accent"/>
  <text x="260" y="153" text-anchor="middle" class="sk-label">분류기</text>
  <text x="260" y="171" text-anchor="middle" class="sk-sub">분야 판정</text>
  <path d="M140,156 L186,156" class="sk-line" marker-end="url(#cos-m)"/>
  <rect x="420" y="36" width="290" height="50" rx="8" class="sk-box"/>
  <text x="565" y="58" text-anchor="middle" class="sk-label">해당 없음: 5.6이 처리</text>
  <text x="565" y="76" text-anchor="middle" class="sk-sub">일반 코딩·문서 작업</text>
  <rect x="420" y="102" width="290" height="50" rx="8" class="sk-box-muted"/>
  <text x="565" y="124" text-anchor="middle" class="sk-label">생물학</text>
  <text x="565" y="142" text-anchor="middle" class="sk-sub">Opus 5.6→Opus 5 / Sonnet 5.6→Sonnet 5.5</text>
  <rect x="420" y="168" width="290" height="50" rx="8" class="sk-box-muted"/>
  <text x="565" y="190" text-anchor="middle" class="sk-label">암호학·일부 수학</text>
  <text x="565" y="208" text-anchor="middle" class="sk-sub">Opus 5.5 / Sonnet 5.5</text>
  <rect x="420" y="234" width="290" height="50" rx="8" class="sk-box-muted"/>
  <text x="565" y="256" text-anchor="middle" class="sk-label">LLM 사전학습 연구 (Opus 5.6만)</text>
  <text x="565" y="274" text-anchor="middle" class="sk-sub">Opus 5.5</text>
  <path d="M332,150 L416,62" class="sk-line" marker-end="url(#cos-m)"/>
  <path d="M332,153 L416,127" class="sk-line" marker-end="url(#cos-m)"/>
  <path d="M332,159 L416,192" class="sk-line" marker-end="url(#cos-m)"/>
  <path d="M332,162 L416,258" class="sk-line" marker-end="url(#cos-m)"/>
  <text x="8" y="308" class="sk-sub">사이버보안도 이전 모델들과 같은 분류기가 적용된다.</text>
</svg>
<figcaption>같은 모델 이름으로 호출해도 분야에 따라 실제로 답하는 모델은 달라질 수 있습니다.</figcaption>
</figure>

## 안전장치는 넓고 보수적이다

Anthropic은 생물학, 사이버보안, 암호학, LLM 사전학습 연구에 안전장치를 걸었습니다. 대부분은 차단이 아니라 이전 모델로 우회합니다. 앱에서는 자동으로 적용되고 알림이 뜨며, API에서는 개발자가 켜야 이 우회가 동작합니다.

범위가 생각보다 넓습니다. 암호학 쪽 분류기는 암호학, 정수론, 계산복잡도, 양자 알고리즘 연구 대부분과 대수기하·조합론 일부에서 작동한다고 합니다. Anthropic도 지금은 보수적이라 정당한 작업이 막힐 수 있다고 인정합니다. 사전학습 분류기는 일반 코딩, 전통적 머신러닝, 파인튜닝을 막으려는 것이 아니라고 설명합니다. 비중은 전체 세션의 0.1% 미만으로 추정합니다.

## 실무에서 달라지는 점

### 1. API 코드의 thinking 설정부터 확인

두 모델은 thinking이 항상 켜져 있고, 끄는 요청은 오류를 돌려줍니다. 모델 ID만 바꿔 배포하면 그 자리에서 실패할 수 있습니다. Sonnet 5.5를 thinking 없이 쓰던 곳이라면 Anthropic 권장대로 effort를 Low로 두고 `max_tokens`를 늘린 뒤 시험하세요. 응답 시간도 함께 재야 합니다.

### 2. 비용은 "작업당"으로 다시 측정

토큰 단가표만 보면 예산이 그대로일 것 같지만, 도구 호출과 effort에 따라 작업당 토큰이 달라집니다. 전환 전후에 같은 작업의 입력·출력 토큰을 기록해 비교하세요. 대량 반복 작업은 Sonnet, 긴 추론이 필요한 작업만 Opus로 나누는 방식이 출발점이 됩니다. 작업마다 모델을 고르는 구조는 [Copilot Fusion 정리 글](/posts/copilot-fusion-ga-model-routing/)과 같이 보면 좋습니다.

### 3. 응답한 모델을 로그에 남기기

우회가 일어나면 품질과 동작이 달라질 수 있습니다. 보안·수학·연구 성격의 업무에 쓴다면 요청한 모델과 실제 응답한 모델을 함께 기록해 두세요. "어제와 답이 다르다"는 문의를 받았을 때 가장 먼저 볼 값입니다. 방어 목적의 보안 업무는 Cyber Verification Program, 생명과학 연구는 Life Sciences Verification Program에 조직 차원에서 신청하는 길이 있습니다.

### 4. 데이터 보존 조건 확인

Opus 5.6은 기업 고객에게 Zero Data Retention(ZDR)이 제공되지만, 셀프서비스 Claude Platform 고객에게는 30일 보존이 적용됩니다. 보존 금지 계약이 있는 조직은 어느 경로로 쓰는지 먼저 확인해야 합니다. 클라우드 플랫폼을 거치는 경우의 조건은 해당 플랫폼과 계약 내용을 따로 보세요.

### 5. 교육에서는 "모델 이름"보다 "설정과 확인"

사용자 교육이라면 새 모델의 점수보다 두 가지를 강조하는 편이 낫습니다. effort를 높인다고 항상 이득은 아니라는 것, 그리고 안내 알림이 뜨면 다른 모델이 답하고 있다는 것입니다.

## 연휴 한도 확대

적격 Pro, Max, Ultra, Team, 시트 기반 Enterprise 플랜은 12월 21일부터 1월 3일 오후 4시(태평양 시간)까지 사용 한도가 최대 2배입니다. 한국 시간으로는 1월 4일 오전 9시까지입니다. 12월 21일 오전 10시(태평양 시간) 전에 만든 계정이나 조직에는 자동 적용됩니다. 이 기간의 사용량을 평소 용량 산정 기준으로 삼지 않도록 주의하세요.

같은 시기에 나온 경쟁 모델의 흐름은 [GPT-6.3 Astra 정리 글](/posts/openai-gpt-6-3-astra-persistent-mode/)에서 이어 볼 수 있습니다.

## 참고

- [Anthropic — Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
