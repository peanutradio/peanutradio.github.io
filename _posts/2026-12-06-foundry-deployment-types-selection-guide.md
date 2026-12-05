---
title: "Foundry 모델 배포 유형 고르는 법 — Global·Data Zone·Standard·PTU"
date: 2026-12-06 06:53:00 +0900
categories: [Azure AI]
tags: [foundry, azure, cost, governance]
description: Microsoft Foundry 모델 배포 유형 9가지를 데이터 처리 위치와 과금 방식 기준으로 비교하고, 고르는 순서와 막히는 지점을 문서 기준으로 정리한다.
---

> 이 글은 Microsoft Learn의 Foundry 모델 배포 유형(Deployment types) 문서를 읽고 정리·재구성한 것이다. 문서 메타데이터 기준 갱신일은 2026-08이며, 가격과 지원 모델은 바뀔 수 있다.
{: .prompt-info }

## 결론 3줄

- 배포 유형은 **① 데이터가 어디서 처리되는가(Global / Data Zone / 지역) ② 어떻게 과금되는가(토큰 / 예약 PTU / 배치)** 두 축의 조합이다. 두 축을 따로 정하면 고르기가 쉬워진다.
- 규정상 제약이 없다면 기본은 Global Standard다. 문서가 "가장 높은 기본 쿼터"라고 설명하는 유형이다. 데이터 위치 요건이 있으면 Data Zone, 처리 위치를 지역 안으로 묶어야 하면 Standard를 본다.
- 응답 시간 변동을 줄여야 하면 Provisioned(PTU), 실시간이 필요 없는 대량 작업이면 Batch(문서 기준 50% 할인)다.

## 먼저 두 축으로 나누기

<figure class="sketch">
<svg viewBox="0 0 720 280" role="img" aria-label="배포 유형을 처리 위치 세 단계와 과금 방식 세 가지로 나눈 격자">
  <defs>
    <marker id="fd-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 처리 위치 × 과금 방식</text>
  <text x="250" y="48" text-anchor="middle" class="sk-label">토큰 과금</text>
  <text x="440" y="48" text-anchor="middle" class="sk-label">예약 PTU</text>
  <text x="630" y="48" text-anchor="middle" class="sk-label">배치(50% 할인)</text>
  <text x="8" y="92" class="sk-label">Global</text>
  <text x="8" y="106" class="sk-sub">어느 리전이든</text>
  <text x="8" y="167" class="sk-label">Data Zone</text>
  <text x="8" y="181" class="sk-sub">US / EU / APAC 안</text>
  <text x="8" y="242" class="sk-label">지역(Geography)</text>
  <text x="8" y="256" class="sk-sub">지정 지리 안</text>
  <rect x="160" y="64" width="180" height="52" rx="8" class="sk-box-accent"/>
  <text x="250" y="95" text-anchor="middle" class="sk-mono">GlobalStandard</text>
  <rect x="350" y="64" width="180" height="52" rx="8" class="sk-box"/>
  <text x="440" y="95" text-anchor="middle" class="sk-mono">GlobalProvisionedManaged</text>
  <rect x="540" y="64" width="170" height="52" rx="8" class="sk-box"/>
  <text x="625" y="95" text-anchor="middle" class="sk-mono">GlobalBatch</text>
  <rect x="160" y="138" width="180" height="52" rx="8" class="sk-box"/>
  <text x="250" y="169" text-anchor="middle" class="sk-mono">DataZoneStandard</text>
  <rect x="350" y="138" width="180" height="52" rx="8" class="sk-box"/>
  <text x="440" y="169" text-anchor="middle" class="sk-mono">DataZoneProvisionedManaged</text>
  <rect x="540" y="138" width="170" height="52" rx="8" class="sk-box"/>
  <text x="625" y="169" text-anchor="middle" class="sk-mono">DataZoneBatch</text>
  <rect x="160" y="212" width="180" height="52" rx="8" class="sk-box"/>
  <text x="250" y="243" text-anchor="middle" class="sk-mono">Standard</text>
  <rect x="350" y="212" width="180" height="52" rx="8" class="sk-box"/>
  <text x="440" y="243" text-anchor="middle" class="sk-mono">ProvisionedManaged</text>
  <rect x="540" y="212" width="170" height="52" rx="8" class="sk-box-muted"/>
  <text x="625" y="243" text-anchor="middle" class="sk-sub">해당 유형 없음</text>
</svg>
<figcaption>유형 이름은 외울 필요 없이 "처리 위치"와 "과금 방식" 칸의 교차점으로 찾으면 된다.</figcaption>
</figure>

위 격자에서 지역 + 배치 칸이 비어 있는 것은 문서의 유형 목록에 그런 유형이 없기 때문이다. 별도로 `DeveloperTier`가 있는데, 파인튜닝 모델 평가 전용이고 배포 수명이 24시간으로 고정이며 SLA와 데이터 상주 보장이 없다. 운영용 선택지가 아니다.

## 단계별 순서

문서 기준으로 고르는 순서를 이렇게 잡을 수 있다.

1. **데이터 처리 위치 요건을 먼저 확인한다.** 문서상 저장 데이터(at rest)는 모든 유형에서 지정한 Azure 지리 안에 남는다. 다른 것은 추론 처리 위치다. Global은 "어느 Azure 리전에서든 처리될 수 있고", Data Zone은 해당 데이터 존 안에서만, Standard는 지정 지리 안에서(운영상 지역 간 이동 가능) 처리된다.
2. **요건이 없으면 Global Standard로 시작한다.** 새 모델이 Global 유형에 먼저 나오고 지역 기반 유형은 가장 늦으며 출시일 보장이 없다는 점도 문서에 있다.
3. **트래픽 모양을 본다.** 낮거나 중간이고 들쭉날쭉하면 토큰 과금, 꾸준히 높고 지연 변동을 줄여야 하면 PTU다.
4. **즉시 응답이 필요 없는 작업은 배치로 뺀다.** 배치는 별도 큐 토큰 쿼터를 쓰므로 온라인 워크로드를 방해하지 않는다고 문서가 설명한다. 목표 처리 시간은 24시간이지만 더 걸릴 수 있다.
5. **배포할 때 유형을 지정한다.** 배포 대화상자에 "배포 유형 선택 상자"가 있고 기본이 Global Standard라는 것까지만 문서에서 확인된다. 포털 메뉴 경로나 CLI 명령은 이 문서에 없으니 사용하는 도구의 문서에서 따로 확인하자. 템플릿·API로 배포한다면 `sku.name`에 위 격자의 코드 값을 넣는 형태다.
6. **쿼터와 모델 지원을 확인한다.** 모든 모델이 모든 유형을 지원하지는 않는다. 모델별 가용 유형은 "Foundry Models sold by Azure" 문서에서 본다.

## 비교표

| 유형 | `sku.name` | 처리 위치 | 과금 | 적합한 경우 |
|---|---|---|---|---|
| Global Standard | `GlobalStandard` | 모든 Azure 리전 | 토큰 | 일반 워크로드, 가장 높은 쿼터 |
| Global Provisioned | `GlobalProvisionedManaged` | 모든 Azure 리전 | 예약 PTU | 꾸준한 고처리량 |
| Global Batch | `GlobalBatch` | 모든 Azure 리전 | 50% 할인 | 대량 비동기 작업 |
| Data Zone Standard | `DataZoneStandard` | 데이터 존 내 | 토큰 | US/EU/APAC 데이터 존 요건 |
| Data Zone Provisioned | `DataZoneProvisionedManaged` | 데이터 존 내 | 예약 PTU | 데이터 존 + 안정 처리량 |
| Data Zone Batch | `DataZoneBatch` | 데이터 존 내 | 50% 할인 | 데이터 존 + 대량 작업 |
| Standard | `Standard` | 지정 지리 내 | 토큰 | 지리 요건, 소~중 규모 |
| Regional Provisioned | `ProvisionedManaged` | 지정 지리 내 | 예약 PTU | 지리 요건 + 안정 처리량 |
| Developer | `DeveloperTier` | 모든 리전 | 토큰 | 파인튜닝 모델 평가만 |

## 자주 막히는 지점

### Quota exceeded가 나온다

문서의 문제 해결 표에서 이 오류는 구독의 분당 토큰(TPM) 한도 도달이 원인이다. 해결책으로 Azure 포털에서 쿼터 증설을 요청하거나 다른 리전을 쓰라고 안내한다. 쿼터는 모델·유형별로 따로 잡히니, 유형을 바꾸면 쿼터가 달라진다는 점도 같이 확인하자.

### Global인데 "우리 데이터는 어디서 처리되나"를 묻는 감사 질문

Global은 추론이 어느 리전에서든 일어날 수 있다. 저장 데이터는 지정 지리에 남지만 처리 위치는 다르다. 감사나 계약상 처리 위치가 문제라면 Data Zone 이하로 내려가야 한다. Data Zone도 Microsoft가 사전 통지 없이 존에 리전을 추가할 수 있다고 문서에 적혀 있으니 계약 문구를 대조해 두자.

### 기본 선택이 Global Standard라서 정책 위반이 된다

배포 대화상자의 기본값이 Global Standard이므로 처리 위치를 제한하는 조직에서는 무심코 배포하기 쉽다. 문서에는 `Microsoft.CognitiveServices/accounts/deployments/sku.name`이 `GlobalStandard`이면 배포를 거부하는 Azure Policy 예시가 있다. 이런 정책으로 막아 두는 방식을 검토할 만하다.

### 트래픽이 많은데 응답 편차가 크다

Global Standard와 Data Zone Standard는 꾸준히 큰 볼륨이면 지연 변동이 커질 수 있다고 문서가 말한다(임계값은 모델별이고 쿼터 문서에 있다). 또 주 리전에 장애가 나면 처음 그 리전으로 라우팅된 트래픽이 모두 영향받는다고도 한다. 변동이 문제라면 PTU가 후보다. 다만 PTU는 모델·버전마다 필요한 양과 최소 단위가 다르니 용량 산정이 선행돼야 한다.

### 배치가 24시간 안에 안 끝난다

배치는 실시간 SLA가 없고 24시간은 목표일 뿐이다. 다음 날 아침 보고서처럼 마감이 걸린 작업에 쓴다면 여유를 두어야 한다.

## 정리

처리 위치는 규정이 정하고, 과금 방식은 트래픽이 정한다. 이 순서를 지키면 9개 이름 중에서 대부분 한두 개로 좁혀진다. 에이전트가 모델을 호출하는 구조를 설계한다면 [Entra 에이전트 ID 운영 가이드](/posts/entra-agent-identity-admin-guide/)처럼 접근 통제 글과 함께, 호출 비용은 [AI Search 하이브리드 검색 설정](/posts/ai-search-hybrid-query-guide/) 같은 검색 쪽 비용과 합쳐 보면 좋다.

## 참고

- Microsoft Learn, Deployment types for Microsoft Foundry Models: <https://learn.microsoft.com/en-us/azure/ai-foundry/foundry-models/concepts/deployment-types>
