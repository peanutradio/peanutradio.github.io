---
title: "Copilot Studio 크레딧 비용 계산법 — 추정부터 한도 설정까지"
date: 2026-12-22 06:53:00 +0900
categories: [Copilot Studio]
tags: [copilot-studio, cost, governance]
description: Copilot Studio 크레딧 단가표로 월 소비량을 추정하고, 추론 모델 토큰 과금과 125% 차단, 에이전트별 월 한도까지 문서 기준으로 정리했다.
---

> 이 글은 Microsoft Learn 문서를 읽고 정리한 것입니다. 표준 하네스(standard harness)로 만든 에이전트 기준이고, 요율과 메뉴는 바뀔 수 있으니 적용 전에 아래 참고 문서를 확인하세요.
{: .prompt-info }

결론 3줄입니다.

- 크레딧은 "대화 1건"이 아니라 그 안에서 쓴 기능마다 붙습니다.
- 추론 모델을 쓰면 토큰 과금이 따로 더해져, 긴 지시문과 긴 대화가 비용을 키웁니다.
- 추정, 할당, 에이전트 월 한도 순서로 잡고, 에이전트 흐름은 한도 밖이라는 점을 따로 챙깁니다.

## 0단계. 내 에이전트가 어느 과금 체계인지 확인

아래 요율표는 표준 하네스 에이전트에 적용됩니다. Microsoft Copilot 하네스 에이전트는 과금 방식이 다릅니다. 직접 가져온 모델(Azure Foundry 모델 포함)도 별도 청구라서 이 표에 들어가지 않습니다.

## 1단계. 요율표에서 쓰는 기능 고르기

| 기능 | 요율 (Copilot 크레딧) | M365 Copilot 라이선스 사용자 |
|---|---|---|
| 클래식 답변 | 1 | 무과금 |
| 생성형 답변 | 2 | 무과금 |
| 에이전트 작업(action) | 5 | 무과금 |
| 테넌트 그래프 그라운딩 | 메시지당 10 | 무과금 |
| 에이전트 흐름 작업 | 100개당 13 | 무과금(조건 있음) |
| AI 도구 basic / standard | 응답 10건당 1 / 15 | 무과금 |
| AI 도구 premium | 1,000토큰당 10 | 무과금 |
| 콘텐츠 처리 | 페이지당 8 | 무과금 |

"무과금"에는 조건이 있습니다. 직원용 시나리오에서 M365 Copilot 라이선스 사용자의 인증된 신원으로 동작할 때입니다. 이벤트 트리거로 혼자 도는 자율 실행에서 시작한 에이전트 흐름은 사용자가 라이선스를 가져도 표준 요율로 차감됩니다. Computer-Using Agent도 포함 대상이 아닙니다. 공정 사용 한도도 붙습니다.

## 2단계. 월 소비량 추정

계산은 단순합니다.

**(대화당 기능별 횟수 × 요율의 합) × 하루 대화 수 × 일수**

문서의 고객 지원 예시는 대화당 클래식 답변 4회와 생성형 답변 2회, 하루 900명입니다. `[(4×1)+(2×2)] × 900 = 7,200` 크레딧입니다. 30일 내내 같다고 가정하면 216,000 크레딧입니다(30일 환산은 제가 곱한 값입니다).

라이선스가 섞이면 과금 대상만 셉니다. 영업 에이전트 예시는 M365 Copilot 사용자 50명과 비라이선스 사용자 100명인데, 계산에는 100명만 들어갑니다. `[(4×2)+(4×10)] × 100 = 4,800` 크레딧입니다. 눈여겨볼 점은 4,800 중 4,000이 테넌트 그래프 그라운딩이라는 것입니다. 이 기능은 에이전트별로 켜고 끌 수 있으니, 필요 없는 에이전트라면 끄는 것이 가장 큰 절감입니다.

여러 에이전트를 한 번에 잡을 때는 Microsoft의 [agent usage estimator](https://microsoft.github.io/copilot-studio-estimator/)를 씁니다. 문서는 추정치에 10~20% 여유를 두라고 권합니다. 견적이나 확정 금액으로 쓰는 도구는 아닙니다.

## 3단계. 추론 모델이면 토큰 과금 더하기

추론 모델이 에이전트를 조율하면 **기능 요율 + premium 토큰 과금(1,000토큰당 10)**이 됩니다. 과금되는 토큰은 이렇습니다.

| 토큰 종류 | 과금 |
|---|---|
| 입력, 출력(추론 토큰 포함) | 됨 |
| 캐시에 새로 쓰는 입력 | 됨 |
| 캐시에서 읽는 입력 | 안 됨 |

문서 예시에서는 후속 질문 하나에 모델을 두 번 호출해 14,100 토큰이 과금됩니다. 141 크레딧이고, 여기에 기능 요율이 더해집니다. 생성형 답변 1회만 붙는다고 가정하면 143 크레딧입니다. 같은 질문을 새 대화로 시작해 캐시가 덜 맞는 예시는 461 크레딧입니다. 클래식 답변 1 크레딧과 비교하면 자릿수가 다릅니다. 두 예시의 토큰 수는 설명용이라 실제 값은 지시문·지식·도구에 따라 달라집니다.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="메시지 하나의 비용이 기능 요율과 추론 모델 토큰 과금의 합으로 계산되는 구조">
  <defs>
    <marker id="csc-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 메시지 1건의 비용 구조</text>
  <rect x="8" y="42" width="250" height="60" rx="8" class="sk-box"/>
  <text x="133" y="68" text-anchor="middle" class="sk-label">기능 요율</text>
  <text x="133" y="88" text-anchor="middle" class="sk-sub">답변·작업·그라운딩</text>
  <rect x="8" y="132" width="250" height="60" rx="8" class="sk-box-accent"/>
  <text x="133" y="158" text-anchor="middle" class="sk-label">premium 토큰 과금</text>
  <text x="133" y="178" text-anchor="middle" class="sk-sub">추론 모델일 때만</text>
  <rect x="470" y="87" width="240" height="60" rx="8" class="sk-box"/>
  <text x="590" y="113" text-anchor="middle" class="sk-label">차감 크레딧</text>
  <text x="590" y="133" text-anchor="middle" class="sk-sub">두 값의 합</text>
  <path d="M260,72 L466,108" class="sk-line" marker-end="url(#csc-m)"/>
  <path d="M260,162 L466,126" class="sk-line-accent" marker-end="url(#csc-m)"/>
  <text x="270" y="196" class="sk-sub">지시문 길이 · 검색 결과 · 대화 길이에 비례</text>
</svg>
<figcaption>추론 모델을 켜는 순간 비용은 횟수가 아니라 토큰 양의 문제가 됩니다.</figcaption>
</figure>

줄이는 방법으로 문서가 드는 것은 네 가지입니다. 깊은 추론이 필요 없으면 비추론 모델을 쓰고, 지시문과 지식 소스를 좁히고, 주제가 바뀌면 새 대화를 시작하고, 관리자에게 에이전트 월 한도를 요청합니다.

## 4단계. 환경에 크레딧 할당

1. [Power Platform 관리 센터](https://admin.powerplatform.microsoft.com/)에 로그인합니다.
2. **Licensing** → **Products** 아래 **Copilot Studio** → **Summary** 탭을 엽니다.
3. **Prepaid capacity** 카드의 **Manage Capacity**, 또는 Copilot Studio 제목 아래 **Manage Copilot Credits**를 선택합니다.
4. 환경을 고르고 할당할 크레딧을 입력합니다.
5. **Capacity overages**에서 초과 시 동작을 정합니다. 테넌트 여유분에서 끌어오기, 또는 종량제(pay-as-you-go) 청구입니다.

## 5단계. 에이전트별 월 한도

1. 같은 **Summary** 탭에서 **Manage Agents**를 선택합니다.
2. 대상 에이전트에 월 한도를 입력합니다.
3. 한도에 가까워질 때 받는 **알림**과, 도달하면 에이전트를 끄는 **Hard stop**을 설정합니다.

한도는 즉시 적용되지 않습니다. 도달한 뒤에도 한동안 응답할 수 있으니 여유를 두고 낮게 잡으세요.

## 6단계. 실제 소비 확인

**Summary** 탭의 **Download report**에서 환경, 에이전트, 사용자 단위 보고서를 받습니다. 환경 보고서로 위치를 찾고 좁혀 갑니다. 상세 보고서에는 AI 기능, 채널, LLM 모델, 지식·도구 열이 있습니다. premium 행의 크레딧에 100을 곱하면 과금 토큰을 대략 역산할 수 있습니다. 다만 대화 1건 단위 사용량과 토큰 수 자체는 보고서에 없습니다.

## 어떤 구매 방식을 고를까

| 상황 | 검토할 방식 | 확인할 것 |
|---|---|---|
| 사용량을 예측하기 어려운 파일럿 | 종량제 | Azure 구독과 청구 정책 연결 |
| 월 사용량이 안정적 | 선불 크레딧 팩 | 남은 크레딧은 다음 달로 넘어가지 않음 |
| 1년 단위 선구매가 가능 | 선구매 플랜 | Azure Portal에서 구매 |
| 직원용이고 전원 M365 Copilot 보유 | 라이선스 포함 범위 | 자율 실행·흐름 트리거 조건 |

## 자주 막히는 지점

### 에이전트가 갑자기 "사용 한도 도달"로 멈춤

선불 용량 방식에서는 테넌트 소비가 선불 용량의 125%에 닿으면 차단이 시작되고, 진행 중인 대화도 멈춥니다. 환경에 종량제 초과 청구를 연결했다면 용량 소진만으로는 막히지 않습니다. 관리자가 끈 에이전트나 정지 설정된 월 한도에 걸린 에이전트는 그래도 막힙니다.

### 에이전트는 답하는데 흐름만 실패

에이전트 흐름은 따로 차단됩니다. 환경에 크레딧이 없으면 새 흐름 실행만 거부됩니다. 에이전트 월 한도도 흐름을 멈추지 않으므로, 흐름이 많은 에이전트는 환경 할당량까지 함께 관리해야 합니다.

### Monitor 화면과 보고서의 숫자가 다름

에이전트의 **Monitor** 화면은 과금 크레딧만 보여 줍니다. 무과금 크레딧까지 담은 관리 센터 보고서보다 작게 보일 수 있습니다. 종량제의 청구 금액은 Azure Cost Management에서 확인합니다.

### 라이선스가 있는데 차감됨

인증 없이 쓰는 에이전트이거나, 이벤트 트리거로 시작한 흐름인지 확인하세요. 로그인하지 않은 세션은 사용자 보고서에 ID가 모두 0인 값으로 나타날 수 있습니다. 인증 설정은 [사용자 인증 고르기](/posts/copilot-studio-user-authentication-guide/) 글에서 정리했습니다. 조율 방식에 따라 작업 호출 횟수가 달라지는 점은 [오케스트레이션 고르기](/posts/copilot-studio-generative-vs-classic-orchestration-guide/)를 참고하세요.

## 참고

- [Microsoft Learn — Billing rates and management](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-messages-management)
- [Microsoft Learn — Standard harness licensing](https://learn.microsoft.com/en-us/microsoft-copilot-studio/billing-licensing)
- [Microsoft Learn — Agent usage estimator](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agent-usage-estimator)
- [Microsoft Learn — Manage Copilot Credits and capacity](https://learn.microsoft.com/en-us/power-platform/admin/manage-copilot-studio-copilot-credits-capacity)
