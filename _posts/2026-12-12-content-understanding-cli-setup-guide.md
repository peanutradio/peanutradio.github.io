---
title: "Content Understanding CLI 시작하기 — azd 설치부터 결과 저장까지"
date: 2026-12-12 06:53:00 +0900
categories: [Azure AI]
tags: [azure, foundry, automation]
description: azd 확장 azd ai cu로 문서를 분석하는 문서 기준 순서. 필요 권한, 출력 형식 고르는 기준, 자주 막히는 오류 7가지를 정리한다.
---

> 이 글은 Microsoft Learn의 Content Understanding CLI 퀵스타트(2026-10-30 갱신본)를 읽고 정리·재구성한 것입니다. 직접 실행한 기록이 아니라 문서 기준 순서이며, 명령어와 설정값은 문서에서 확인된 것만 적었습니다.
{: .prompt-info }

## 결론 3줄

- CLI는 `azd` 확장(`azure.ai.content-understanding`)이고 프리뷰입니다. 문서가 SLA가 없고 프로덕션 워크로드에는 권하지 않는다고 적고 있으니 검증·시연용으로 시작하세요.
- 성공 여부를 가르는 것은 명령어보다 **권한과 엔드포인트**입니다. Foundry 리소스의 엔드포인트(프로젝트 URL이 아님)와 Cognitive Services User 역할이 필요하고, Contributor만으로는 데이터 평면에 접근할 수 없다고 합니다.
- 첫 실행은 `prebuilt-layout` 분석기라서 언어·임베딩 모델 배포가 필요 없습니다. 다른 분석기로 넓힐 때만 모델 설정을 따로 봅니다.

## 단계별 순서

### 1. 사전 조건 확인

- Azure Developer CLI(`azd`) 1.37.0 이상
- Azure 구독, 지원 리전의 Microsoft Foundry 리소스
- 해당 리소스의 Cognitive Services User 역할(또는 동등한 데이터 평면 권한)

Python, 언어별 SDK, 초기화된 `azd` 프로젝트는 필요 없다고 문서에 나옵니다. 지원 리전 목록은 문서의 언어·리전 지원 페이지에서 확인합니다.

### 2. 확장 설치

```bash
azd version
azd ext install azure.ai.content-understanding
azd ai cu version
```

문서의 예시 출력은 `0.1.0-preview` 버전을 보여줍니다.

### 3. 로그인과 엔드포인트 지정

```bash
azd auth login
azd ai cu config set CU_ENDPOINT "<your-resource-endpoint>"
azd ai cu doctor
```

엔드포인트는 `https://<resource-name>.services.ai.azure.com/` 형태의 리소스 엔드포인트입니다. 인증은 `azd`를 통한 Microsoft Entra ID이며 API 키 인증은 지원되지 않는다고 합니다. `doctor`는 실제로 적용되는 설정과 그 출처를 보여 주므로, 이상하면 가장 먼저 실행합니다.

### 4. 첫 문서 분석

```bash
azd ai cu analyze invoice.pdf
```

기본 분석기가 설정돼 있지 않으면 `prebuilt-layout`을 씁니다. 파일이 업로드되고 요금이 발생할 수 있다고 문서가 경고합니다. 분석기를 바꾸려면 `--analyzer <analyzer-id>`(축약 `-a`)를 쓰거나, `azd ai cu config set CU_DEFAULT_ANALYZER "<analyzer-id>"`로 기본값을 저장합니다.

### 5. 결과 저장

```bash
azd ai cu analyze invoice.pdf --analyzer prebuilt-layout --output-file out.md
azd ai cu analyze invoice.pdf -a prebuilt-layout -o json --output-file out.json
```

파일 확장자만으로는 출력 형식이 정해지지 않으므로 JSON이 필요하면 `-o json`을 반드시 붙입니다.

<figure class="sketch">
<svg viewBox="0 0 720 150" role="img" aria-label="CLI 설치부터 결과 저장까지 5단계 흐름">
  <defs>
    <marker id="cu-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① azd ai cu 시작 흐름</text>
  <rect x="4" y="50" width="120" height="56" rx="8" class="sk-box"/>
  <text x="64" y="74" text-anchor="middle" class="sk-label">ext install</text>
  <text x="64" y="92" text-anchor="middle" class="sk-sub">azd 1.37.0+</text>
  <path d="M126,78 L146,78" class="sk-line" marker-end="url(#cu-m1)"/>
  <rect x="148" y="50" width="120" height="56" rx="8" class="sk-box"/>
  <text x="208" y="74" text-anchor="middle" class="sk-label">auth login</text>
  <text x="208" y="92" text-anchor="middle" class="sk-sub">Entra ID</text>
  <path d="M270,78 L290,78" class="sk-line" marker-end="url(#cu-m1)"/>
  <rect x="292" y="50" width="130" height="56" rx="8" class="sk-box"/>
  <text x="357" y="74" text-anchor="middle" class="sk-label">config + doctor</text>
  <text x="357" y="92" text-anchor="middle" class="sk-sub">CU_ENDPOINT</text>
  <path d="M424,78 L444,78" class="sk-line" marker-end="url(#cu-m1)"/>
  <rect x="446" y="50" width="120" height="56" rx="8" class="sk-box-accent"/>
  <text x="506" y="74" text-anchor="middle" class="sk-label">analyze</text>
  <text x="506" y="92" text-anchor="middle" class="sk-sub">prebuilt-layout</text>
  <path d="M568,78 L588,78" class="sk-line" marker-end="url(#cu-m1)"/>
  <rect x="590" y="50" width="120" height="56" rx="8" class="sk-box"/>
  <text x="650" y="74" text-anchor="middle" class="sk-label">출력 저장</text>
  <text x="650" y="92" text-anchor="middle" class="sk-sub">md / json</text>
</svg>
<figcaption>앞의 세 단계(설치·로그인·엔드포인트)가 끝나야 분석이 돌아가고, 막히는 곳도 대부분 거기다.</figcaption>
</figure>

## 판단표 — 출력 형식과 재실행 옵션

| 하고 싶은 일 | 선택 | 근거(문서 기준) |
|---|---|---|
| 사람이 읽을 본문만 필요 | 기본 출력 또는 `--output-file out.md` | YAML 머리말 + 문서 Markdown, 표는 HTML로 나올 수 있음 |
| 레이아웃·경고·사용량까지 후처리 | `-o json --output-file out.json` | 서비스 전체 응답, 본문은 `result.contents[0].markdown` |
| 같은 출력 파일이 이미 있고 비용을 아끼고 싶다 | `--on-existing skip` | 이전 결과를 유지하고 재분석하지 않음 |
| 분석기·문서를 바꿔 다시 돌려야 한다 | `--on-existing reanalyze` | 새 요청을 보내 결과를 교체, 매번 요금 발생 가능 |

기본 동작에서 결과 파일이 이미 있으면 오류가 나므로, 스크립트에 넣을 때는 새 파일명이나 위 옵션을 정해 두어야 합니다.

## 자주 막히는 지점

### 1. `azd ai cu`가 없다고 나온다

`azd`가 1.37.0 이상인지, 확장이 설치돼 있는지 확인합니다. 문서의 문제 해결 표 첫 항목입니다.

### 2. 인증·리소스 접근 오류

`azd auth login`을 다시 하고, 로그인한 계정에 데이터 평면 권한이 있는지 봅니다. Contributor 역할만으로는 부족하므로 Cognitive Services User를 부여해야 합니다.

### 3. "The CU endpoint must be a resource URL, not an operation URL"

프로젝트 URL이나 API 작업 URL을 넣은 경우입니다. 리소스 엔드포인트로 바꿉니다.

### 4. 엉뚱한 리소스로 요청이 간다

셸의 `CU_ENDPOINT` 환경 변수나 `azd` 환경 설정이 저장된 기본값을 덮어쓸 수 있습니다. `doctor`로 실제 적용 값과 출처를 확인하세요. `config unset`은 저장된 기본값만 지우고 셸 변수나 `azd` 프로젝트 환경 설정은 지우지 않습니다.

### 5. `doctor`가 생성형 모델 기본값이 없다고 경고한다

`prebuilt-layout`은 계속 쓸 수 있습니다. 다른 분석기를 쓰려면 문서가 링크한 GitHub의 모델 설정 안내(provisioning.md)를 따라야 합니다. 이 글에서는 그 내용을 확인하지 못했습니다.

### 6. 입력 경로를 찾을 수 없다

파일이 있는 디렉터리에서 실행하거나 올바른 경로를 따옴표로 감싸 전달합니다.

### 7. JSON으로 저장했는데 Markdown이 나온다

확장자만 `.json`으로 바꾸면 형식이 바뀌지 않습니다. `-o json`을 함께 지정합니다.

## 도입 전 확인할 것

- 프리뷰 확장이므로 운영 파이프라인에 넣기 전에 정식 SDK·REST 경로를 따로 검토합니다.
- 업로드되는 문서에 개인정보나 사내 기밀이 있는지, 리소스 리전이 정책에 맞는지 먼저 봅니다.
- 요금은 퀵스타트에 금액이 없습니다. 가격 페이지에서 확인하세요.
- 스키마 생성(`analyzer schema create` 등) 명령은 이 퀵스타트에 없고 GitHub의 usage.md에 있다고 안내돼 있어, 이 글에서는 다루지 않았습니다.

## 참고

- Microsoft Learn, [Use the Content Understanding CLI](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/quickstart/use-content-understanding-cli)
- Microsoft Learn, [Azure AI Content Understanding 문서 홈](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/)
- GitHub, [CLI 명령 레퍼런스(usage.md)](https://github.com/Azure/azure-dev/blob/main/cli/azd/extensions/azure.ai.content-understanding/docs/usage.md)
- GitHub, [모델 배포 설정(provisioning.md)](https://github.com/Azure/azure-dev/blob/main/cli/azd/extensions/azure.ai.content-understanding/docs/provisioning.md)
- 관련 소식: [Microsoft Foundry 블로그 — Document Intelligence와 Content Understanding 소식](https://devblogs.microsoft.com/foundry/trusted-agents-need-trusted-content-whats-new-in-azure-document-intelligence-and-content-understanding/)
