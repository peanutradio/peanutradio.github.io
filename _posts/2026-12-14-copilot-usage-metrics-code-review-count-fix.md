---
title: "Copilot 사용량 지표 보정 — 코드 리뷰가 클라우드 에이전트로 잡히던 문제"
date: 2026-12-14 06:51:00 +0900
categories: [IT News]
tags: [copilot, github, governance]
description: GitHub가 Copilot 사용량 리포트에서 코드 리뷰가 클라우드 에이전트 활동으로 집계되던 문제를 고쳤다. 12/10자부터 숫자가 줄어 보이는 이유와 1월 도입 단계 개편을 정리한다.
---

> 이 글은 GitHub Changelog의 "Improvements to GitHub Copilot usage reporting"(2026-12-11) 항목을 읽고 정리·재구성한 것이다. 해석과 운영 관점은 이 블로그의 것이다.
{: .prompt-info }

## 결론부터

- 12월 10일자 리포트부터 **클라우드 에이전트 사용자 수와 코드 리뷰 세션 수가 이전보다 낮게** 나올 수 있다. 실제 사용량이 줄어든 것이 아니라 **집계 방식이 바로잡힌 것**이다.
- 과금(요청 수, 토큰 합계, `ai_credits_used`)은 바뀌지 않는다고 원문이 밝힌다.
- 이전 날짜는 다시 계산하지 않는다. 그래서 **28일·주간·월간 합계에는 옛 집계와 새 집계가 섞인다.** 추세 비교는 28일이 지난 뒤가 깔끔하다.
- 1월에는 AI 도입 단계(adoption phase) 정의도 바뀐다. 새 기준 리포트는 `ai_adoption_phase.version`이 `v2`다.

대시보드 숫자로 팀의 Copilot 도입을 보고하는 사람이라면, 이번 주에 "왜 줄었냐"는 질문을 받을 가능성이 높다. 미리 설명 문장을 준비해 두는 편이 낫다.

<figure class="sketch">
<svg viewBox="0 0 720 280" role="img" aria-label="보정 전에는 코드 리뷰가 클라우드 에이전트 집계에 섞여 있었고, 보정 후에는 각각 따로 집계된다는 비교 그림">
  <defs>
    <marker id="cu-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="cu-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 12/10 전후, 같은 활동이 어디로 집계되나</text>

  <text x="8" y="48" class="sk-label">보정 전 (~12/09)</text>
  <rect x="8" y="60" width="150" height="48" rx="8" class="sk-box"/>
  <text x="83" y="89" text-anchor="middle" class="sk-label">코드 리뷰</text>
  <rect x="270" y="60" width="200" height="48" rx="8" class="sk-box-muted"/>
  <text x="370" y="80" text-anchor="middle" class="sk-label">클라우드 에이전트 집계</text>
  <text x="370" y="98" text-anchor="middle" class="sk-sub">리뷰 활동까지 섞여 부풀려짐</text>
  <path d="M160,84 L268,84" class="sk-line" marker-end="url(#cu-m1)"/>

  <text x="8" y="158" class="sk-label">보정 후 (12/10~)</text>
  <rect x="8" y="170" width="150" height="48" rx="8" class="sk-box"/>
  <text x="83" y="199" text-anchor="middle" class="sk-label">코드 리뷰</text>
  <rect x="270" y="170" width="200" height="48" rx="8" class="sk-box-accent"/>
  <text x="370" y="190" text-anchor="middle" class="sk-label">code_review 클라이언트</text>
  <text x="370" y="208" text-anchor="middle" class="sk-mono">session_count 리뷰당 1회</text>
  <path d="M160,194 L268,194" class="sk-line-accent" marker-end="url(#cu-a2)"/>

  <rect x="520" y="170" width="190" height="48" rx="8" class="sk-box"/>
  <text x="615" y="190" text-anchor="middle" class="sk-label">클라우드 에이전트 집계</text>
  <text x="615" y="208" text-anchor="middle" class="sk-sub">에이전트 사용만</text>
</svg>
<figcaption>숫자가 낮아진 것은 사용이 줄어서가 아니라, 섞여 있던 두 활동이 분리되었기 때문이다.</figcaption>
</figure>

## 무엇이 고쳐졌나

원문은 두 가지 수정을 설명한다.

### 1. 코드 리뷰가 클라우드 에이전트 활동에서 빠졌다

원문에 따르면 Copilot 코드 리뷰는 2026년 초중반에 Copilot 클라우드 에이전트와 같은 플랫폼으로 옮겨 갔고, 그 결과 코드 리뷰 활동이 클라우드 에이전트 사용으로도 함께 집계되고 있었다. 이제 클라우드 에이전트 활성 사용자 수, `used_copilot_cloud_agent`, 그리고 별칭인 `used_copilot_coding_agent`는 **클라우드 에이전트를 실제로 쓴 경우만** 센다.

### 2. 코드 리뷰 한 번은 세션 한 번

리뷰 하나가 내부적으로 여러 세션을 돌리는데, 지금까지는 그 세션이 각각 집계되었다. 이제는 리뷰 한 건이 `code_review` 클라이언트의 `session_count`에 한 번만 잡힌다.

### 세션 ID가 없는 요청

`session_count`는 이제 사용 가능한 세션 ID가 있어야 올라간다. 세션 ID가 없는 요청은 어느 클라이언트에서든 `session_count`에 들어가지 않는다. 다만 요청 수와 토큰 합계에는 그대로 포함된다. 즉 "요청은 있는데 세션은 적다"는 현상이 생길 수 있다.

## 원문이 말하지 않는 것, 그리고 읽을 때 주의할 점

원문 URL 슬러그에는 `ga`가 들어 있지만, 본문에는 GA나 프리뷰 같은 상태 표기가 없고 카테고리 태그는 "Improvement"뿐이다. 그래서 이 글에서도 "정식 출시"처럼 쓰지 않고 **지표 정의 보정**으로만 다룬다.

또 원문은 "실제 사용량은 그대로"라고 설명하지만, 각 조직에서 얼마나 줄어 보일지는 원문에 수치가 없다. 조직마다 코드 리뷰를 많이 쓰는 비중이 다르므로 감소 폭은 직접 확인해야 한다.

## 1월 AI 도입 단계 개편

원문은 1월에 도입 단계 정의가 바뀐다고 예고한다.

- 1단계(Code first)는 그대로다.
- 2단계(Agent use)는 클라우드 에이전트, 코드 리뷰, Copilot CLI 중 하나를 쓰는 경우다.
- 3단계(Agent first)는 Copilot 앱 또는 VS Code Agents 창을 쓰는 경우이며, 2단계 도구를 몇 개 쓰느냐가 아니라 어떤 도구를 쓰느냐로 판단한다.

새 기준으로 계산한 리포트는 `ai_adoption_phase.version`이 `v2`이고, 이전 날짜는 `v1`로 남는다. 또 이번 보정으로 클라우드 에이전트 활동이 28일 창에서 빠져나가면 일부 사용자의 단계가 실제 사용에 맞게 갱신될 수 있다. 원문은 이를 도입 하락이 아니라 더 정확한 귀속이라고 부른다.

## 실무에서 달라지는 점

### 1. 지금 대시보드를 운영 중인 관리자

12/10 이후 날짜에 클라우드 에이전트 수치가 꺾이는 지점이 생긴다. 주간 보고서나 임원 보고 자료에 "12/10 집계 방식 변경" 주석을 달아 두면 불필요한 해명을 줄일 수 있다. 원문이 이전 날짜를 재계산하지 않는다고 했으니, 과거 값을 수정하려 하지 말고 **경계선만 표시**하는 쪽이 안전하다.

### 2. 도입 KPI를 약정·성과 지표로 쓰는 팀

"클라우드 에이전트 활성 사용자 N명 달성" 같은 목표를 잡아 둔 곳은 분모·분자의 정의가 바뀐 셈이다. 목표를 재설정하거나, 12/10 이전·이후를 별도 기준선으로 나눠 비교하는 방안을 검토해야 한다. 28일 창이 완전히 새 집계로 채워지는 시점은 대략 1월 초로 볼 수 있다. 이는 원문의 "28일을 기다리라"는 안내에서 계산한 값이다.

### 3. 코드 리뷰 도입 효과를 따로 보고 싶은 팀

이제 `code_review` 클라이언트의 `session_count`가 리뷰 한 건당 1회로 잡히므로, 코드 리뷰와 클라우드 에이전트를 **서로 비교 가능한 단위**로 볼 수 있다. 앞서 정리한 [사용자별 PR 지표 글](/posts/copilot-usage-metrics-user-pull-request-activity/)과 함께 보면 "리뷰를 받는 PR 비율"과 "리뷰 세션 수"를 나란히 놓을 수 있다. 다만 두 지표의 필드 정의는 공식 필드 참조 문서로 한 번 더 확인할 것을 권한다.

### 4. 권한과 정책을 확인할 사람

이 리포트를 보려면 엔터프라이즈 소유자, 엔터프라이즈 결제 관리자, 조직 소유자, 또는 `View Copilot Metrics` 권한이 있는 커스텀 역할이 필요하고, Copilot usage metrics 정책이 켜져 있어야 한다. 보정 이후 숫자가 이상한데 아예 접근이 안 되는 담당자가 있다면 먼저 권한을 점검한다.

### 5. 교육·내부 설명 자료를 만드는 강사

"코드 리뷰도 에이전트 활동"이라는 문장을 교육 슬라이드에 넣었다면 지표 맥락에서는 조심해야 한다. 이번 변경으로 코드 리뷰는 지표상 별도 클라이언트로 분리되고, 1월부터 도입 단계 정의에서는 2단계(Agent use)에 속한다. **지표 이름과 단계 이름이 서로 다른 기준**이라는 점을 강조하면 혼선을 줄일 수 있다.

## 정리

숫자가 줄었다는 보고를 받으면 먼저 12/10 경계선과 세션 ID 조건부터 확인한다. 과금은 영향이 없고, 도입 단계 정의는 1월에 한 번 더 바뀐다. 에이전트 지표를 도입 성과의 근거로 쓰는 조직일수록 **정의가 바뀐 날짜를 기록해 두는 습관**이 필요하다.

## 참고

- GitHub Changelog, "Improvements to GitHub Copilot usage reporting" (2026-12-11): <https://blog.github.com/changelog/2026-12-11-two-fixes-to-copilot-usage-reporting-ga/>
- GitHub Docs, Copilot usage metrics API and export fields reference: <https://docs.github.com/copilot/reference/copilot-usage-metrics/metrics-api-fields>
- 이 블로그, [Copilot 사용량 API에 사용자별 PR 지표 추가](/posts/copilot-usage-metrics-user-pull-request-activity/)
