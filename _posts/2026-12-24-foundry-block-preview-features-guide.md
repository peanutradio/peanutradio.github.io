---
title: "Foundry 프리뷰 기능 막기 — 태그·RBAC·Policy 고르기"
date: 2026-12-24 06:53:00 +0900
categories: [Azure AI]
tags: [foundry, azure, governance, security]
description: Microsoft Foundry 운영 환경에서 프리뷰 기능을 막는 태그, RBAC, Azure Policy의 차이와 적용 순서, 막히는 지점을 정리했습니다.
---

> 이 글은 Microsoft Foundry 블로그의 발표와 Microsoft Learn 문서를 읽고 정리·재구성한 것입니다. 메뉴와 명령은 문서 기준입니다.
{: .prompt-info }

## 결론 3줄

- 프리뷰 **API 호출**까지 막으려면 Foundry 리소스에 `DISABLE_PREVIEW_FEATURES=true` 태그를 붙입니다
- 비슷한 이름의 `AZML_DISABLE_PREVIEW_FEATURE`는 포털에서 **숨기기만** 합니다
- 프리뷰 **모델 배포**는 태그로 안 막힙니다. Azure Policy를 따로 할당해야 합니다

"운영에서는 GA 기능만 쓴다"는 규칙은 말로 정하기 쉽지만, 포털에서 버튼을 숨겨도 SDK와 REST 호출은 그대로 나갑니다. 그래서 무엇을 막고 싶은지부터 나눠야 합니다.

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="포털 화면, 프로젝트 API 호출, 모델 배포를 각각 다른 통제 수단이 담당하는 구조">
  <defs>
    <marker id="fbpf-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 막는 대상마다 수단이 다르다</text>
  <rect x="8" y="42" width="270" height="52" rx="8" class="sk-box-muted"/>
  <text x="143" y="65" text-anchor="middle" class="sk-mono">AZML_DISABLE_PREVIEW_FEATURE</text>
  <text x="143" y="83" text-anchor="middle" class="sk-sub">포털 표시 숨김</text>
  <rect x="8" y="114" width="270" height="52" rx="8" class="sk-box-accent"/>
  <text x="143" y="137" text-anchor="middle" class="sk-mono">DISABLE_PREVIEW_FEATURES</text>
  <text x="143" y="155" text-anchor="middle" class="sk-sub">프로젝트 API 차단 + 포털 숨김</text>
  <rect x="8" y="186" width="270" height="52" rx="8" class="sk-box"/>
  <text x="143" y="209" text-anchor="middle" class="sk-label">Azure Policy</text>
  <text x="143" y="227" text-anchor="middle" class="sk-sub">배포 시점 검사</text>
  <path d="M280,68 L436,68" class="sk-line" marker-end="url(#fbpf-m1)"/>
  <path d="M280,140 L436,140" class="sk-line-accent" marker-end="url(#fbpf-m1)"/>
  <path d="M280,212 L436,212" class="sk-line" marker-end="url(#fbpf-m1)"/>
  <rect x="440" y="42" width="272" height="52" rx="8" class="sk-box"/>
  <text x="576" y="73" text-anchor="middle" class="sk-label">사람이 보는 화면</text>
  <rect x="440" y="114" width="272" height="52" rx="8" class="sk-box"/>
  <text x="576" y="145" text-anchor="middle" class="sk-label">SDK·REST의 프리뷰 호출</text>
  <rect x="440" y="186" width="272" height="52" rx="8" class="sk-box"/>
  <text x="576" y="217" text-anchor="middle" class="sk-label">프리뷰 모델 배포</text>
</svg>
<figcaption>태그 하나로 "프리뷰 전부 차단"이 되는 것은 아닙니다.</figcaption>
</figure>

## 판단표

| 막고 싶은 것 | 수단 | 적용 범위 | 주의 |
|---|---|---|---|
| 포털의 프리뷰 표시 | `AZML_DISABLE_PREVIEW_FEATURE=true` | 구독·리소스 그룹·Foundry 리소스 | API는 그대로 호출됨 |
| 프로젝트 API의 프리뷰 호출 | `DISABLE_PREVIEW_FEATURES=true` | Foundry 리소스(계정) | 상속 태그는 API 차단에 안 먹힘 |
| 특정 사용자의 특정 기능 | 사용자 지정 RBAC 역할 | 역할 할당 범위 | 다른 역할이 권한을 주면 뚫림 |
| 프리뷰 모델 배포 | 기본 제공 Azure Policy | 관리 그룹·구독·리소스 그룹 | 배포 시점에 평가 |

## 단계별 순서

### 1. 지금 나가는 호출에 프리뷰 신호가 있는지 확인

프로젝트 API 게이트웨이는 아래 둘 중 하나면 요청을 막습니다.

- `api-version` 값에 `preview`가 들어 있음
- `Foundry-Features` 헤더에 `Preview`로 끝나는 값이 있음

기능별 예외는 없습니다. GA 기능을 부르는 호출이라도 위 신호가 있으면 막힙니다. 그래서 앱 코드, 배치 작업, SDK가 보내는 API 버전과 헤더를 먼저 살펴야 합니다.

### 2. 비운영 리소스에 태그 붙이기

1. Azure Portal에서 Foundry **계정 리소스**(`Microsoft.CognitiveServices/accounts`, kind `AIServices`)를 엽니다. 프로젝트가 아닙니다
2. **Tags**를 선택합니다
3. 키 `DISABLE_PREVIEW_FEATURES`, 값 `true`를 추가하고 **Apply**를 누릅니다

태그를 바꾸려면 Contributor 같은 리소스 쓰기 권한이 필요합니다. 이 태그는 해당 계정의 모든 프로젝트에 적용됩니다.

### 3. 차단이 되는지 두 번 확인

태그가 붙은 계정의 프로젝트에 요청 두 개를 보냅니다.

- 프리뷰 요청: HTTP `403`과 오류 코드 `PreviewFeaturesDisabled`가 와야 합니다
- GA 요청: 평소의 권한 검사를 거쳐 정상 처리돼야 합니다

둘 다 확인해야 의미가 있습니다. 403만 보고 끝내면 권한 오류와 헷갈릴 수 있습니다. 되돌릴 때는 태그를 지우고 Apply를 누릅니다.

### 4. 프리뷰 모델 배포 막기

1. Azure Portal에서 **Policy**를 엽니다
2. **Authoring > Definitions**에서 `Foundry model deployments should meet eligibility requirements`를 검색합니다
3. **Assign**을 누르고 **Basics**에서 범위와 할당 이름을 정합니다
4. **Parameters**에서 **Only show parameters that need input or review**를 해제합니다
5. **Effect**를 고르고 **Deny Preview Models**를 `true`로 바꿉니다
6. **Review + create** 후 **Create**

`Deny Preview Models`와 `Only Allow Direct From Azure`는 **둘 다 기본값이 `false`**라서, 그대로 할당하면 아무것도 제한하지 않습니다. 처음에는 Effect를 `Audit`으로 두고 영향을 본 뒤 `Deny`로 바꾸는 것을 문서도 권합니다. 할당에는 Owner 또는 Resource Policy Contributor 권한이 필요합니다.

CLI로는 파라미터 파일을 만든 뒤 할당합니다.

```json
{
  "effect": { "value": "Audit" },
  "denyPreviewModels": { "value": true }
}
```

```bash
az policy definition list \
  --query "[?displayName=='Foundry model deployments should meet eligibility requirements'].{name:name, id:id}" \
  --output table

az policy assignment create \
  --name "foundry-model-eligibility" \
  --scope "/subscriptions/<subscription-id>" \
  --policy "<policy-definition-id>" \
  --params @params.json
```

배포 유형까지 함께 정해야 한다면 [Foundry 모델 배포 유형 고르는 법](/posts/foundry-deployment-types-selection-guide/)을 이어서 보세요.

### 5. 특정 사람만 제한해야 하면 RBAC

사용자 지정 역할의 `notDataActions`에서 해당 기능 경로를 뺍니다. 예를 들어 Agent Service는 `Microsoft.CognitiveServices/accounts/AIServices/agents/*`입니다. **Access control (IAM) > Add > Add custom role**의 JSON 탭에서 만듭니다.

다만 이 경로에는 GA와 프리뷰 구분이 보이지 않습니다. 제 해석으로는 "프리뷰만 차단"이 아니라 **그 기능의 데이터 작업 자체를 빼는** 방법이므로, 운영 중인 에이전트까지 멈추지 않는지 확인해야 합니다.

## 자주 막히는 지점

### 태그를 붙였는데 API가 그대로 호출됨

구독이나 리소스 그룹에 붙였거나, 상속된 태그를 믿은 경우를 먼저 의심하세요. `DISABLE_PREVIEW_FEATURES`의 API 차단은 Foundry 계정 리소스에 직접 붙여야 합니다. 태그 이름이 `AZML_`로 시작하는 쪽은 아닌지도 확인합니다.

### 태그를 붙였는데 Azure OpenAI 프리뷰 호출은 성공함

정상입니다. 차단은 Foundry **프로젝트 엔드포인트**에만 적용됩니다. Azure OpenAI·Speech·Language의 계정 엔드포인트, 모델 배포 API를 포함한 ARM 관리 API, Azure AI Search 같은 외부 리소스의 프리뷰 API는 대상이 아닙니다. 프리뷰 지표도 계속 보입니다.

### 잘 돌던 GA 작업이 403이 됨

클라이언트가 `preview`가 들어간 `api-version`이나 프리뷰 헤더를 보내고 있을 가능성이 큽니다. 예전에 샘플 코드를 복사해 둔 경우를 점검하세요.

### Policy를 할당했는데 바로 적용되지 않음

새 할당은 최소 15분이 걸리고, 규정 준수 결과가 화면에 나타나기까지는 보통 24시간까지 걸릴 수 있습니다. 문서는 배포 시점 평가를 설명할 뿐 **기존 배포가 어떻게 되는지는 분명히 적지 않았습니다.** 기존 프리뷰 모델 배포는 목록을 따로 확인하세요.

## 도입 전 점검표

- 비운영 리소스에서 프리뷰·GA 요청을 모두 시험했는가
- 앱과 파이프라인의 API 버전·헤더를 확인했는가
- 프로젝트 API 밖의 프리뷰 사용처를 따로 적어 두었는가
- 태그를 누가 지울 수 있는지 확인했는가

마지막 항목은 제 의견입니다. 태그는 쓰기 권한이 있으면 지울 수 있습니다. 태그 차단은 실수를 막는 장치로 보고, 강제가 필요하면 권한 관리와 변경 기록 점검을 함께 두는 것이 안전합니다.

## 참고

- [Disable preview features on the Foundry project API](https://devblogs.microsoft.com/foundry/disable-preview-features-on-the-foundry-project-api/)
- [Disable preview features in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/how-to/disable-preview-features)
- [Model deployment policy](https://learn.microsoft.com/en-us/azure/foundry/how-to/model-deployment-policy)
