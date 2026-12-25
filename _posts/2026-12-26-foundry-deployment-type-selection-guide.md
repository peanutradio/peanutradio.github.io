---
title: "Foundry 모델 배포 유형 고르기 — Global·Data Zone·PTU"
date: 2026-12-26 06:53:00 +0900
categories: [Azure AI]
tags: [foundry, azure, cost, governance]
description: Foundry 모델 배포 유형 9가지를 처리 위치·과금·지연 기준으로 고르고, CLI 배포와 429 대응, 정책 제한까지 문서 기준으로 정리.
---

> 이 글은 Microsoft Learn 문서를 읽고 도입 순서에 맞게 정리·재구성한 것입니다. 지원 모델과 수치는 바뀔 수 있으니 적용 전에 원문을 확인하세요.
{: .prompt-info }

## 결론 3줄

- 제약이 없다면 **Global Standard**에서 시작합니다. 문서도 대부분의 작업에 이 유형을 먼저 권합니다.
- 추론 처리 위치에 제한이 있으면 **Data Zone** 또는 지역(geography) 유형으로, 지연 편차가 문제면 **Provisioned(PTU)**로 갑니다.
- 급하지 않은 대량 작업은 **Batch**로 분리합니다. Global Batch는 Global Standard보다 50% 저렴하고 목표 처리 시간은 24시간입니다.

## 고르기 전에 알아 둘 구분

"데이터가 어디에 있나"는 둘로 나눠 봐야 합니다. 문서에 따르면 **저장 데이터(at rest)는 모든 유형에서 지정한 Azure 지리(geography)에 남습니다.** 달라지는 것은 **추론 처리 위치**입니다.

- **Global**: 어느 Azure 리전에서든 처리될 수 있습니다.
- **Data Zone**: Microsoft가 정한 데이터 존(US, EU, APAC) 안에서 처리합니다.
- **Standard·Regional Provisioned**: 지정한 지리 안에서 처리하되, 운영상 그 안의 리전 사이를 오갈 수 있습니다.

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="처리 위치와 처리량 요구에 따라 배포 유형을 고르는 판단 순서">
  <defs>
    <marker id="fdt-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 두 가지를 차례로 묻는다</text>
  <rect x="8" y="50" width="330" height="52" rx="8" class="sk-box-accent"/>
  <text x="173" y="74" text-anchor="middle" class="sk-label">질문 1. 어디서 처리해도 되나?</text>
  <text x="173" y="92" text-anchor="middle" class="sk-sub">Global · Data Zone · 지리</text>
  <rect x="382" y="50" width="330" height="52" rx="8" class="sk-box-accent"/>
  <text x="547" y="74" text-anchor="middle" class="sk-label">질문 2. 언제까지 답이 필요한가?</text>
  <text x="547" y="92" text-anchor="middle" class="sk-sub">실시간 · 일정한 지연 · 나중</text>
  <path d="M338,76 L378,76" class="sk-line" marker-end="url(#fdt-m1)"/>
  <rect x="8" y="160" width="220" height="60" rx="8" class="sk-box"/>
  <text x="118" y="185" text-anchor="middle" class="sk-label">Standard 계열</text>
  <text x="118" y="204" text-anchor="middle" class="sk-sub">토큰당 과금, 실시간</text>
  <rect x="250" y="160" width="220" height="60" rx="8" class="sk-box"/>
  <text x="360" y="185" text-anchor="middle" class="sk-label">Provisioned 계열</text>
  <text x="360" y="204" text-anchor="middle" class="sk-sub">PTU 시간 과금</text>
  <rect x="492" y="160" width="220" height="60" rx="8" class="sk-box"/>
  <text x="602" y="185" text-anchor="middle" class="sk-label">Batch 계열</text>
  <text x="602" y="204" text-anchor="middle" class="sk-sub">할인, 비동기</text>
  <path d="M520,102 L130,156" class="sk-line" marker-end="url(#fdt-m1)"/>
  <path d="M547,102 L375,156" class="sk-line" marker-end="url(#fdt-m1)"/>
  <path d="M575,102 L602,156" class="sk-line" marker-end="url(#fdt-m1)"/>
</svg>
<figcaption>배포 유형은 모델 성능이 아니라 처리 위치와 응답 시한으로 고릅니다.</figcaption>
</figure>

## 판단표

| 배포 유형 | `sku-name` | 추론 처리 | 과금 | 고를 때 |
|---|---|---|---|---|
| Global Standard | `GlobalStandard` | 모든 Azure 리전 | 토큰당 | 기본 출발점, 기본 할당량이 가장 큼 |
| Data Zone Standard | `DataZoneStandard` | 데이터 존 안 | 토큰당 | 처리 범위를 존으로 제한 |
| Standard | `Standard` | 지리 안 | 토큰당 | 처리 지리를 고정 |
| Global Provisioned | `GlobalProvisionedManaged` | 모든 Azure 리전 | PTU | 일정한 지연과 처리량 |
| Data Zone Provisioned | `DataZoneProvisionedManaged` | 데이터 존 안 | PTU | 존 제한 + 예약 처리량 |
| Regional Provisioned | `ProvisionedManaged` | 지리 안 | PTU | 지리 고정 + 예약 처리량 |
| Global Batch | `GlobalBatch` | 모든 Azure 리전 | 50% 할인 | 대량 비동기 작업 |
| Data Zone Batch | `DataZoneBatch` | 데이터 존 안 | 50% 할인 | 존 안의 비동기 작업 |
| Developer | `DeveloperTier` | 모든 Azure 리전 | 토큰당 | 파인튜닝 모델 평가 전용 |

Developer는 24시간 뒤 삭제되고 SLA와 데이터 상주 보장이 없으므로 운영에 쓰면 안 됩니다. Standard 계열은 최선 노력(best-effort) 서비스라 지연 SLA가 없습니다. 모든 모델이 모든 유형을 지원하지도 않습니다.

## 단계별 순서

1. **처리 위치 요건을 먼저 확정합니다.**

   보안·법무 담당에게 "저장 위치"와 "추론 처리 위치"를 따로 물어봅니다.

2. **모델과 리전의 지원 여부를 확인합니다.**

   배포 유형 문서가 안내하는 모델 목록(Foundry Models sold by Azure)에서 확인합니다. 새 유형은 Global, Data Zone, 지리 기반 순서로 제공됩니다.

3. **할당량을 확인합니다.**

   새 Foundry 포털의 **Manage > Quota**에서 **Token per minute**와 **Provisioned throughput unit** 탭을 봅니다. 할당량은 구독 안에서 리전·모델·배포 유형별로 따로 잡힙니다. 조회만 하려면 구독 범위의 **Cognitive Services Usages Reader** 역할이 필요합니다.

4. **배포를 만듭니다.**

   아래는 문서의 Azure CLI 형식에서 `sku-name`만 Global Standard로 바꾼 것입니다. 꺾쇠 값은 환경에 맞게 채웁니다.

   ```bash
   az cognitiveservices account deployment create \
     --name <리소스이름> \
     --resource-group <리소스그룹> \
     --deployment-name <배포이름> \
     --model-name <모델이름> \
     --model-version "<모델버전>" \
     --model-format OpenAI \
     --sku-capacity "1" \
     --sku-name "GlobalStandard"
   ```

   포털에서 만드는 순서는 클래식 포털 기준 문서로만 확인했습니다. **New Foundry** 토글을 끄고 **View all resources**에서 리소스를 고른 뒤, **Deployments**(업그레이드한 리소스는 **Models + endpoints**) > **+ Deploy model** > **Deploy base model** > 모델 선택 후 **Confirm** > 배포 이름과 유형 지정 > **Deploy** 순서입니다.

5. **응답 헤더로 한도를 관찰합니다.**

   `x-ratelimit-remaining-tokens`, `x-ratelimit-remaining-requests`를 로그에 남깁니다.

6. **허용하지 않을 유형은 Azure Policy로 막습니다.**

   문서의 조건식은 배포의 `sku.name`을 검사합니다. 문서 예시에는 `then` 블록이 없어서, 아래에는 일반적인 `deny` 효과를 덧붙였습니다.

   ```json
   {
     "mode": "All",
     "policyRule": {
       "if": {
         "allOf": [
           { "field": "type", "equals": "Microsoft.CognitiveServices/accounts/deployments" },
           { "field": "Microsoft.CognitiveServices/accounts/deployments/sku.name", "equals": "GlobalStandard" }
         ]
       },
       "then": { "effect": "deny" }
     }
   }
   ```

   Global 유형을 전부 막으려면 `GlobalStandard` 하나로는 부족합니다. `GlobalProvisionedManaged`, `GlobalBatch`, `DeveloperTier`도 함께 검토해야 합니다.

## PTU로 넘어가기 전에 계산할 것

Provisioned는 사용한 토큰이 아니라 **배포한 PTU 수 × 시간**으로 과금됩니다. 문서 기준으로 **일시 중지가 없고, 배포를 삭제해야 과금이 멈춥니다.** 15분만 존재해도 시간 요금의 1/4이 청구됩니다. 1개월·1년 예약으로 단가를 낮출 수 있지만, 예약이 용량을 보장하지는 않습니다. 그래서 문서는 배포를 먼저 만들고 예약을 사라고 안내합니다. PTU 할당량이 있어도 실제 용량이 없을 수 있다는 점도 일정에 반영해야 합니다.

넘치는 요청은 spillover 설정으로 같은 Foundry 리소스의 Standard 배포에 보낼 수 있습니다. Azure OpenAI 배포가 대상이며 Azure DeepSeek, Meta Llama는 지원하지 않습니다.

## 자주 막히는 지점

### 1. 할당량이 남아 보이는데 429가 난다

분당 요청 한도는 1초나 10초 같은 짧은 구간으로도 평가됩니다. 문서 예시로는 600 RPM 배포에 1초 동안 10건을 넘기면 제한이 걸립니다. 실패한 요청도 분당 한도에 포함되므로 바로 재시도하지 말고 `retry-after-ms` 값을 따릅니다. 값이 없으면 지터를 넣은 지수 백오프를 씁니다.

### 2. SDK와 재시도 라이브러리가 겹친다

Python `openai` v1 클라이언트는 기본으로 2번 재시도합니다. tenacity 같은 것을 덧붙인다면 `max_retries=0`으로 두어 중복 재시도를 막습니다.

### 3. 같은 429라도 원인이 다르다

"Rate limit is exceeded"는 TPM을 올리거나 배포 간에 재배분합니다. "System is experiencing high demand"는 용량 쪽 문제라 재시도하고, 계속되면 PTU를 검토합니다. Standard에서는 유효 한도가 일시적으로 낮아지기도 하는데, `x-ratelimit-limit-tokens`가 설정한 TPM과 다른지 비교하면 알 수 있습니다.

### 4. CLI 문서의 유형 목록이 짧다

생성 문서는 `--sku-name` 값으로 `Standard`, `GlobalBatch`, `GlobalStandard`, `ProvisionedManaged`만 적고 있습니다. Data Zone 계열 값은 배포 유형 문서의 표에 있습니다. 두 문서를 함께 보세요.

### 5. Batch가 24시간 안에 끝난다고 가정한다

24시간은 목표이지 실시간 SLA가 아닙니다. 완료 창은 `24h`로만 지정할 수 있습니다. 마감이 있는 업무라면 지연될 때의 대안을 정해 두세요. 입력 JSONL의 모든 줄은 같은 배포 이름을 `model`에 써야 하고 `custom_id`는 중복되면 안 됩니다.

## 함께 보면 좋은 글

프리뷰 기능까지 통제해야 한다면 [Foundry 프리뷰 기능 막기](/posts/foundry-block-preview-features-guide/)를 이어서 보세요.

## 참고

- [Deployment types for Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types)
- [Manage quota](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/quota)
- [Create and deploy a resource (classic)](https://learn.microsoft.com/en-us/azure/foundry-classic/openai/how-to/create-resource)
- [Provisioned throughput](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput)
- [Provisioned throughput billing](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput-billing)
- [Global batch](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/batch)
