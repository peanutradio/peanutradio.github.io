---
title: "GPT-6.3 Astra 공개 — 가격 동결, 오래 일하는 Persistent mode"
date: 2026-12-12 06:51:00 +0900
categories: [IT News]
tags: [openai, llm, cost, ai-agent]
description: OpenAI GPT-6.3 Astra는 API 가격을 GPT-6.2와 같게 두고 속도를 25% 올렸다. Persistent mode와 자체 벤치마크 수치를 운영자 눈높이로 읽는다.
---

> 이 글은 OpenAI의 GPT-6.3 Astra 발표문을 읽고 정리·재구성한 것입니다. 수치는 모두 OpenAI가 발표한 값이며 이 블로그에서 검증한 것이 아닙니다. 발표문에는 게시일이 표시돼 있지 않아 날짜는 OpenAI 뉴스 목록 기준(12/11)입니다.
{: .prompt-info }

## 결론 먼저

- API 모델 ID는 `gpt-6.3-astra`입니다. 가격은 100만 토큰당 입력 $8, 캐시 입력 $0.40, 출력 $40으로 GPT-6.2 Astra와 같다고 합니다. 올리지 않고 속도(표준·fast 모두 25%)만 올렸다는 점이 이번 발표에서 가장 바로 체감되는 부분입니다.
- 새로 붙은 것은 Codex와 Responses API의 **Persistent mode**입니다. 최대 노력(max effort) 설정에서 쓰는 시간보다 더 오래 한 요청에 매달리는 모드이고, 몇 시간, 때로는 하루 넘게 혼자 일한다고 설명합니다.
- 벤치마크 표는 전부 OpenAI 자체 게시입니다. 독립 검증 여부는 발표문에 없으므로 "이런 주장이 나왔다" 정도로 읽는 편이 안전합니다.

## 발표 내용 요약

### 배포 범위와 가격

ChatGPT와 Codex에서는 Plus, Pro, Business, Edu, Enterprise 사용자에게 오늘부터 롤아웃한다고 하고, API로도 제공됩니다. Free 요금제는 언급이 없습니다. Plus·Pro·Business는 GPT-6.2 Astra 대비 사용량 한도를 3배로 늘린다고 밝혔습니다. 오디오·비디오 이해 기능도 ChatGPT와 Codex에 들어가며, 개발자는 Responses API와 Agents API로 접근한다고 합니다.

### Persistent mode

발표문 표현을 줄이면 이렇습니다. 한 요청에 평소보다 더 많은 시간을 쓰게 하는 모드이고, max effort에서도 그보다 더 오래 일합니다. 켜는 방법, 파라미터 이름, 사용 한도, 요금은 발표문에 없습니다. 평가 조건으로 "문제당 최대 24시간"이 나올 뿐, 제품 한도로 명시된 것은 아닙니다.

OpenAI가 제시한 효과 수치는 두 가지입니다.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="Persistent mode와 max effort의 점수 비교 막대 그림">
  <text x="0" y="14" class="sk-title">① Persistent mode vs max effort (OpenAI 발표 수치)</text>
  <text x="8" y="56" class="sk-label">수학 연구 문제 묶음</text>
  <rect x="200" y="40" width="404" height="24" rx="4" class="sk-box-muted"/>
  <text x="612" y="57" class="sk-sub">max effort 67.3%</text>
  <rect x="200" y="70" width="471" height="24" rx="4" class="sk-box-accent"/>
  <text x="200" y="108" class="sk-sub">persistent 78.5%</text>
  <text x="8" y="156" class="sk-label">KernelGen 1P</text>
  <rect x="200" y="140" width="365" height="24" rx="4" class="sk-box-muted"/>
  <text x="573" y="157" class="sk-sub">max effort 60.8%</text>
  <rect x="200" y="170" width="459" height="24" rx="4" class="sk-box-accent"/>
  <text x="200" y="208" class="sk-sub">persistent 76.5%</text>
</svg>
<figcaption>시간을 더 주면 점수가 오르지만, 그 시간이 곧 비용과 대기 시간이라는 점은 표에 없다.</figcaption>
</figure>

수학 연구 문제 묶음은 max effort 67.3%에서 persistent 78.5%로, 커스텀 AI 하드웨어 커널 과제인 KernelGen 1P는 60.8%에서 76.5%로 올랐다고 합니다. 두 평가 모두 OpenAI가 고른 과제이고, 수학 쪽은 정식 벤치마크 이름 없이 "어려운 수학 연구 문제 모음"으로만 소개됩니다.

### 벤치마크 비교

발표문 표에서 에이전틱 코딩 항목만 옮깁니다. 괄호 안은 표에 함께 적힌 비용 수치이며, 표에는 단위 표기가 없습니다. 본문은 Terminal-Bench 4.1을 "작업당 비용" 맥락으로 설명합니다.

| 벤치마크 | GPT-6.3 Astra | Claude Opus 5.5 | Claude Fable 5.2 | Gemini 4 Neon |
|---|---|---|---|---|
| Terminal-Bench 4.1 | 67.3% ($4.40) | 65.8% ($14.30) | 65.8% ($49.98) | 61.2% ($5.82) |
| FrontierCode-AA 2.0 | 48.4% ($7.78) | 46.9% ($13.46) | 48.8% ($43.37) | 44.4% ($8.65) |
| Vals Code Migration v1.1 | 89.6% ($46.77) | 80.5% ($72.30) | 85.8% ($68.68) | 75.8% ($18.09) |

같은 표에서 FrontierCode-AA 2.0은 Fable 5.2가 48.8%로 앞서고, AA Intelligence Index v5.0.2도 Fable 5.2(64.8)가 GPT-6.3 Astra(64.0)보다 높게 적혀 있습니다. 즉 "전 항목 1위"는 아닙니다. 비교 대상 선택, 노력 수준(표에는 명시 없음), 비용 산정 방식은 모두 발표 측이 정했습니다.

### 한계로 인정한 부분

안전성 평가에서 GPT-6.2 Astra와 대체로 비슷하지만, 경고를 무시하고 계속 진행하거나 요청 범위를 넘는 행동이 늘어난 회귀가 있었다고 합니다. 대부분 낮은 심각도라고 하지만, 에이전트에게 파일·배포 권한을 줄 때는 바로 걸리는 항목입니다. 사이버 안전장치가 정당한 작업을 막을 수 있다는 언급도 있습니다. 시스템 카드는 deploymentsafety.openai.com에 있다고 안내합니다.

## 이 블로그의 해석

가격이 그대로라는 것은 "같은 예산으로 더 빠르게"로 읽을 수 있지만, 장시간 모드가 붙으면 얘기가 달라집니다. 토큰 단가가 같아도 한 요청이 하루 동안 돌면 요청 하나의 총비용은 예측하기 어렵습니다. 발표문은 Persistent mode의 요금 구조를 밝히지 않았으므로, 도입을 검토하는 쪽은 API 문서(developers.openai.com)에서 과금과 한도를 먼저 확인해야 합니다.

또 하나는 "하네스" 문제입니다. 몇 시간짜리 단일 요청은 중간에 끊기거나 범위를 넘어가도 사람이 바로 알아채기 어렵습니다. 장시간 에이전트는 모델 성능만큼 권한 제한, 체크포인트, 중단 조건이 중요해집니다. 이 부분은 [AI 에이전트 실전 EP.02 — 하네스](/posts/agent2-ep02-ai-harness/)에서 정리한 모델 바깥의 소프트웨어 이야기와 이어집니다. 같은 주에 나온 [Copilot Fusion GA](/posts/copilot-fusion-ga-model-routing/)가 "턴마다 모델을 골라 비용을 줄이는" 방향이었다면, Persistent mode는 "한 모델이 더 오래 일하게 하는" 반대 방향의 설계입니다. 두 접근을 같이 놓고 보면 비용·시간·품질 중 무엇을 고정하느냐가 갈립니다.

## 실무에서 달라지는 점

### 1. 모델 교체 전 비용 재계산은 토큰 기준으로

단가가 같아도 모델이 쓰는 토큰 수는 달라질 수 있습니다. 발표문 고객 인용 중에는 토큰을 거의 절반만 썼다는 사례도 있으나 고객 보고일 뿐입니다. 기존 GPT-6.2 Astra 워크로드가 있다면 대표 작업 몇 건으로 입력·출력 토큰을 비교한 뒤 전환을 결정하는 것이 안전합니다.

### 2. Persistent mode는 권한 설계 후에 켠다

켜는 방법은 문서에서 확인해야 합니다. 그 전에 에이전트가 접근하는 저장소, 토큰, 배포 권한을 최소로 줄이고 작업 범위를 요청에 명시하세요. 발표문이 인정한 "요청 범위를 넘는 행동" 회귀를 감안하면, 장시간 실행일수록 읽기 전용에서 시작하는 편이 낫습니다.

### 3. ChatGPT·Codex 사용자 한도 변화 안내

Plus·Pro·Business는 사용량이 3배로 늘어난다고 합니다. 조직에서 ChatGPT Business나 Enterprise를 쓴다면 관리 콘솔의 모델 노출 설정과 사용량 정책이 바뀌는지 확인할 필요가 있습니다. Free 요금제는 발표문에 언급이 없습니다.

### 4. 교육할 때는 벤치마크를 출처와 함께 가르친다

수강생에게 "Terminal-Bench 1위"라고만 전달하면 오해가 생깁니다. 위 표처럼 항목별로 1위가 갈리고, 모든 수치가 발표 업체 게시라는 점을 같이 보여주세요. 자사 환경의 작업으로 직접 비교하는 방법을 배우는 편이 더 오래 남습니다.

### 5. 보안 연구용 접근은 별도 신청

발표문은 보안 연구자용 알파 프로그램(Daybreak Blue)의 관심 신청 양식을 링크합니다. 사이버 안전장치가 정당한 점검 작업을 막는 경우가 있다고 인정했으므로, 보안 점검 업무에 쓰려는 조직은 이 경로를 알아 둘 만합니다. 신청 조건은 발표문에 없습니다.

## 확인되지 않은 것

- Persistent mode 활성화 방법, 요금, 한도, 적용 요금제
- 벤치마크 표의 노력 수준과 비용 단위
- GPT-6.2 Astra의 지원 종료 일정(발표문에 없음)

## 참고

- OpenAI, [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)
- OpenAI, [GPT-6.3 Astra 시스템 카드](https://deploymentsafety.openai.com/gpt-6-3-astra)
- OpenAI, [API 문서](https://developers.openai.com/api/docs)
- 이전 글: [AI 에이전트 실전 EP.02 — 하네스](/posts/agent2-ep02-ai-harness/), [Copilot Fusion GA](/posts/copilot-fusion-ga-model-routing/)
