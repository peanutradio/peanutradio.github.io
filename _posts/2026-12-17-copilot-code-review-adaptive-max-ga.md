---
title: "Copilot 코드 리뷰 Max·Adaptive GA — 1월 14일 기본값이 바뀐다"
date: 2026-12-17 06:53:00 +0900
categories: [IT News]
tags: [copilot, github, cost, security]
description: Copilot 코드 리뷰의 Adaptive·Max와 보안 스캔 3종이 GA가 됐다. 12월 31일까지 할인, 2027년 1월 14일 기본 리뷰 수준 변경이 핵심이다.
---

> 이 글은 GitHub Changelog의 "Copilot code review: Max, Adaptive, security scans generally available, new 30% off discount"(2026-12-15)를 읽고 정리·재구성한 것입니다. 수치와 날짜는 원문 기준이며, 직접 실행해 확인한 내용이 아닙니다.
{: .prompt-info }

## 결론부터

이번 발표에서 챙길 것은 두 날짜다. **12월 31일 23:59(PT)까지**는 Adaptive 수준의 *자동* 리뷰가 30% 할인되고, **2027년 1월 14일**부터는 아무 설정이 없으면 기본 리뷰 수준이 Balanced에서 Adaptive로 바뀐다. 기능 자체는 Adaptive·Max 리뷰 수준과 보안 스캔 3종(Secret Protection AI Scan, 의존성 취약점, 라이선스 준수)이 프리뷰를 끝내고 GA가 된 것이다.

기본값이 바뀐다는 건 "설정을 안 건드린 조직의 청구서가 어느 날 달라질 수 있다"는 뜻이라, 새 기능 소개보다 이쪽이 운영자에게 더 무겁다고 본다.

## 원문이 말하는 것

### 리뷰 수준 3단계와 Adaptive

리뷰 수준은 Lite, Balanced, Max다. Adaptive는 네 번째 수준이 아니라 PR마다 복잡도와 위험을 보고 이 셋 중 하나를 골라 주는 방식이다. 엔터프라이즈·조직·저장소에 설정한 최대 리뷰 수준보다 높게는 고르지 않고, 리뷰마다 어떤 수준이 선택됐는지 표시된다.

Max는 서로 다른 제공사의 모델로 독립적인 리뷰 패스를 돌리고 결과를 하나의 리뷰로 합친다. 리뷰 한 번당 평균 추정 비용은 Lite 약 $0.25, Balanced 약 $1.50, Max 약 $10이다(원문은 AI 크레딧 기준 추정치). 새 푸시에 대한 자동 리뷰도 그때마다 크레딧을 다시 쓴다.

<figure class="sketch">
<svg viewBox="0 0 720 240" role="img" aria-label="PR이 Adaptive를 거쳐 Lite, Balanced, Max 중 하나로 배정되고 최대 리뷰 수준이 상한을 막는 구조">
  <defs>
    <marker id="cra-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="cra-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① Adaptive는 수준을 고르는 라우터다</text>
  <rect x="8" y="80" width="120" height="60" rx="8" class="sk-box"/>
  <text x="68" y="106" text-anchor="middle" class="sk-label">PR 푸시</text>
  <text x="68" y="124" text-anchor="middle" class="sk-sub">자동 리뷰 켬</text>
  <rect x="190" y="80" width="140" height="60" rx="8" class="sk-box-accent"/>
  <text x="260" y="106" text-anchor="middle" class="sk-label">Adaptive</text>
  <text x="260" y="124" text-anchor="middle" class="sk-sub">복잡도·위험 판단</text>
  <rect x="420" y="36" width="130" height="44" rx="8" class="sk-box"/>
  <text x="485" y="62" text-anchor="middle" class="sk-label">Lite 약 $0.25</text>
  <rect x="420" y="98" width="130" height="44" rx="8" class="sk-box"/>
  <text x="485" y="124" text-anchor="middle" class="sk-label">Balanced 약 $1.50</text>
  <rect x="420" y="160" width="130" height="44" rx="8" class="sk-box-accent"/>
  <text x="485" y="186" text-anchor="middle" class="sk-label">Max 약 $10</text>
  <path d="M130,110 L188,110" class="sk-line" marker-end="url(#cra-m1)"/>
  <path d="M332,100 L418,60" class="sk-line" marker-end="url(#cra-m1)"/>
  <path d="M332,110 L418,120" class="sk-line" marker-end="url(#cra-m1)"/>
  <path d="M332,122 L418,178" class="sk-line-accent" marker-end="url(#cra-a2)"/>
  <rect x="590" y="150" width="122" height="64" rx="8" class="sk-box-muted"/>
  <text x="651" y="176" text-anchor="middle" class="sk-label">최대 리뷰 수준</text>
  <text x="651" y="194" text-anchor="middle" class="sk-sub">여기까지만 허용</text>
  <path d="M588,182 L552,182" class="sk-line" marker-end="url(#cra-m1)"/>
</svg>
<figcaption>Adaptive는 비용을 줄여 주는 기능이 아니라 비용을 PR 성격에 맞춰 흩뿌리는 기능이며, 상한은 최대 리뷰 수준 설정이 쥔다.</figcaption>
</figure>

### 보안 스캔 3종은 모두 기본이 꺼져 있다

Secret Protection AI Scan, 의존성 취약점(Dependency vulnerabilities), 라이선스 준수(License compliance)는 조직 또는 저장소 설정의 **Copilot → Code review**에서 켠다. 셋 다 기본값은 꺼짐이다.

- **Secret Protection AI Scan**

  PR이 추가한 줄에서 노출된 시크릿을 찾는다. 정규식 같은 결정적 방법으로 잡는 알려진 형식과, 형식이 없는 시크릿을 LLM과 전용 모델로 잡는 방식을 함께 쓴다. 스캔은 Secret Protection AI 크레딧을 소비한다.

- **의존성 취약점**

  PR이 패키지를 추가하거나 갱신하면 GitHub Advisory Database의 검토된 권고와 대조한다. 댓글에는 권고, 심각도, 있다면 처음 패치된 버전이 적힌다. 낮은 심각도는 보고하지 않는다.

- **라이선스 준수**

  패키지 라이선스를 내장된 "흔히 허용되는 오픈소스 라이선스" 목록과 비교해 벗어나면 댓글을 단다. 원문이 분명히 적은 한계가 있다. 이 스캔은 우리 엔터프라이즈의 라이선스 정책을 쓰지 않는다. 정책 집행이 목적이면 별도의 오픈소스 라이선스 준수 기능을 써야 한다.

### 할인의 조건

30% 할인은 12/15~12/31(PT)에 발송된 **Adaptive 수준의 자동 리뷰**에만 붙는다. 수동 리뷰와 Lite·Balanced·Max 자동 리뷰는 대상이 아니다. 자동 리뷰를 언제, 어떻게 켰는지는 상관없다.

## 이 블로그의 해석

### 할인은 Adaptive를 써 보라는 미끼가 아니라 전환 완충장치로 읽힌다

1월 14일에 기본값이 Adaptive로 바뀌므로, 그 전에 Adaptive를 한 번 돌려 보게 만드는 기간이 이번 할인이라는 게 내 해석이다. 원문이 이 의도를 밝힌 것은 아니고, 날짜가 이어진다는 사실에서 나온 추정이다.

### 비용 감각은 "평균"이 아니라 "분포"로 잡아야 한다

원문 추정치로 단순 비율만 계산하면 Max는 Lite의 40배, Balanced의 약 6.7배다. Adaptive가 어느 수준을 얼마나 자주 고르는지는 원문에 없다. 즉 Adaptive의 평균 단가는 이 글을 쓰는 시점에 알 수 없고, PR 성격(대형 리팩터링이 많은지, 문서·설정 변경이 많은지)에 따라 팀마다 다를 것이다. 앞서 정리한 [Copilot 코드 리뷰의 다중 리뷰어 구조와 비용·품질표](/posts/copilot-code-review-multi-reviewer-tiers/)가 Max 쪽 구조 설명이니 함께 보면 좋다.

### 보안 스캔은 코드 리뷰를 보안 게이트 후보로 올려놓는다

시크릿·취약 의존성·라이선스를 PR 시점에 한 화면에서 보게 되면, 별도 도구와 역할이 겹친다. 이 흐름은 [AI가 코드를 쓰는 시대, GitHub의 보안 점검 4단계](/posts/github-ai-code-security-layers/)에서 다룬 층 구조와 이어진다. 다만 이 스캔들은 "댓글로 알려 주는" 기능이지, 머지를 막는 정책 집행이 아니라는 점은 구분해야 한다(원문에 머지 차단 언급은 없다).

## 실무에서 달라지는 점

### 1. 1월 14일 전에 기본 리뷰 수준을 명시한다

저장소·조직·엔터프라이즈 설정에 리뷰 수준이 저장돼 있지 않으면 1월 14일부터 Adaptive가 기본이 된다. Balanced를 유지하려면 설정에서 Balanced를 직접 선택해야 한다. 담당은 조직 관리자이고, 기한은 1월 14일 전이다. 이전 리뷰의 수준을 따르는 경우도 기본값이 적용되지 않는다고 원문이 적고 있으니, "우리 조직에서 실제로 무엇이 기본이 되는지"를 한 번 확인해 두자.

### 2. 최대 리뷰 수준을 비용 상한 스위치로 쓴다

Adaptive는 설정된 최대 수준을 넘지 못한다. Max 비용이 부담되는 조직이라면 최대 리뷰 수준을 Balanced로 두고 Adaptive를 켜는 구성이 먼저 떠오른다. 이 구성이 실제 청구에 어떻게 반영되는지는 원문에 없어서, 도입 전 소수 저장소에서 사용량을 보고 정하는 순서를 권한다.

### 3. 프리뷰 때 저장한 설정이 소급 적용되는지 점검한다

원문 경고다. 프리뷰에서 저장한 Max·Adaptive·스캔 설정이 프리뷰를 꺼 둔 조직에도 이제 적용돼 AI 크레딧 사용이 늘 수 있다. 프리뷰를 꺼 뒀으니 안전하다고 생각했던 조직일수록 설정 화면을 열어 봐야 한다.

### 4. 보안 스캔은 하나씩, 켜는 이유를 붙여서 켠다

세 스캔은 모두 기본 꺼짐이고 크레딧을 추가로 쓴다. 한꺼번에 켜기보다, 이미 쓰는 도구와 겹치는지부터 본다. 특히 라이선스 준수는 내장 허용 목록 기준이라, 사내 라이선스 정책이 따로 있다면 이 스캔을 정책 검증으로 오해하면 안 된다. 강의나 사내 교육에서도 "이 스캔은 알려 주는 것이지 정책 집행이 아니다"를 분명히 짚어 두는 편이 낫다.

### 5. 할인은 12월 31일 PT 23:59가 기준임을 기억한다

한국 시간으로는 1월 1일 낮이 마감이다(PT 23:59는 KST 다음 날 16:59). 할인 기간에 Adaptive 자동 리뷰를 켜 보며 수준 선택 분포를 관찰해 두면, 1월 14일 기본값 전환 전에 비용 예측 자료가 생긴다. 다만 이 할인은 청구 요금의 일부 기간 효과이므로, 이 기간의 단가를 이후에도 그대로 가정하면 안 된다.

## 참고

- GitHub Changelog, "Copilot code review: Max, Adaptive, security scans generally available, new 30% off discount" (2026-12-15): <https://blog.github.com/changelog/2026-12-15-copilot-code-review-max-adaptive-security-scans-and-holiday-discount/>
- 할인 약관 (원문 링크): <https://gh.io/ccr-holiday-promotion-2026>
- 예상 사용량 (GitHub Docs): <https://docs.github.com/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review#estimated-consumption>
- 의존성·라이선스 스캔 설정 (GitHub Docs): <https://docs.github.com/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review>
- 오픈소스 라이선스 준수 (GitHub Docs): <https://docs.github.com/enterprise-cloud@latest/code-security/concepts/supply-chain-security/open-source-license-compliance>
- 관련 글: [Copilot 코드 리뷰는 왜 리뷰어를 여러 명 쓰나](/posts/copilot-code-review-multi-reviewer-tiers/), [GitHub의 보안 점검 4단계](/posts/github-ai-code-security-layers/)
