---
title: "Foundry 프롬프트 에이전트 CI/CD — GitHub Actions 배포 순서"
date: 2026-12-28 06:53:00 +0900
categories: [Azure AI]
tags: [foundry, devops, github, ai-agent, identity]
description: Foundry 프롬프트 에이전트를 Git에 두고 GitHub Actions와 azd로 배포하는 순서, 버전 고정 판단, 권한 오류를 문서 기준으로 정리했습니다.
---

> 이 글은 Microsoft Foundry 블로그의 프롬프트 에이전트 CI/CD 글과 Microsoft Learn 문서를 읽고 정리·재구성한 것입니다. 명령어와 설정값은 문서 기준이며, `azd`의 프롬프트 에이전트 지원은 **프리뷰**라 바뀔 수 있습니다.
{: .prompt-info }

## 결론 3줄

- 에이전트 정의(`azure.yaml`)를 Git에 두고, `main`에 push하면 `azd deploy`로 새 버전이 만들어지게 할 수 있습니다.
- 엔드포인트의 기본값은 **항상 최신 버전**입니다. 운영 중인 에이전트라면 파이프라인을 붙이기 전에 버전부터 고정하세요.
- 워크플로의 초록색 체크는 "배포와 호출 명령이 오류 없이 끝났다"는 뜻일 뿐, 답변 품질을 확인한 것이 아닙니다.

## 먼저 구조부터

프롬프트 에이전트 정의에는 모델, 지시문, 도구가 들어갑니다. 저장된 버전은 수정할 수 없고, 프롬프트를 한 줄만 고쳐도 새 버전이 생깁니다. 에이전트의 엔드포인트 주소는 그대로입니다. 그래서 "새 버전 만들기"와 "사용자에게 내보내기"를 나눠서 관리할 수 있습니다.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="Git의 main 브랜치에 push하면 GitHub Actions가 OIDC로 로그인해 azd deploy로 새 에이전트 버전을 만들고, 고정된 엔드포인트는 검증한 버전을 계속 서비스하는 흐름">
  <defs>
    <marker id="fpc-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 배포와 공개를 분리한다</text>
  <rect x="8" y="50" width="150" height="56" rx="8" class="sk-box"/>
  <text x="83" y="74" text-anchor="middle" class="sk-label">Git main</text>
  <text x="83" y="93" text-anchor="middle" class="sk-mono">azure.yaml</text>
  <path d="M160,78 L204,78" class="sk-line" marker-end="url(#fpc-m)"/>
  <rect x="208" y="50" width="160" height="56" rx="8" class="sk-box"/>
  <text x="288" y="74" text-anchor="middle" class="sk-label">GitHub Actions</text>
  <text x="288" y="93" text-anchor="middle" class="sk-sub">OIDC 로그인</text>
  <path d="M370,78 L434,78" class="sk-line" marker-end="url(#fpc-m)"/>
  <text x="402" y="68" text-anchor="middle" class="sk-sub">deploy</text>
  <rect x="438" y="50" width="160" height="56" rx="8" class="sk-box-accent"/>
  <text x="518" y="74" text-anchor="middle" class="sk-label">새 버전 (후보)</text>
  <text x="518" y="93" text-anchor="middle" class="sk-sub">평가 대상</text>
  <rect x="208" y="160" width="160" height="56" rx="8" class="sk-box"/>
  <text x="288" y="184" text-anchor="middle" class="sk-label">사용자 요청</text>
  <text x="288" y="203" text-anchor="middle" class="sk-sub">에이전트 엔드포인트</text>
  <path d="M370,188 L434,188" class="sk-line-accent" marker-end="url(#fpc-m)"/>
  <rect x="438" y="160" width="160" height="56" rx="8" class="sk-box"/>
  <text x="518" y="184" text-anchor="middle" class="sk-label">고정한 버전</text>
  <text x="518" y="203" text-anchor="middle" class="sk-sub">검증 완료</text>
  <path d="M518,108 L518,156" class="sk-line" marker-end="url(#fpc-m)"/>
  <text x="530" y="136" class="sk-sub">통과하면 전환</text>
</svg>
<figcaption>버전을 고정해 두면 배포가 곧 공개가 되지 않습니다.</figcaption>
</figure>

## 준비물

- 기존 Foundry 프로젝트와 배포된 모델
- 내 PC에서 한 번 이상 배포한 `azd` 프롬프트 에이전트 프로젝트
- `azd` 1.37.0 이상
- `main` 브랜치가 있는 GitHub 저장소와 워크플로·변수 추가 권한
- GitHub OIDC 페더레이션 자격 증명을 가진 Microsoft Entra 앱(서비스 주체)

이 파이프라인은 Azure 리소스를 만들거나 컨테이너를 빌드하지 않습니다. 이미 있는 프로젝트에 정의만 배포합니다.

## 설정 순서

### 1. 운영 중이라면 버전부터 고정

Foundry 포털에서 에이전트를 열고 **Publish** 드롭다운을 펼친 뒤, 버전 선택기에서 신뢰하는 버전을 고릅니다. 기본값은 "항상 최신"이라, 고정하지 않으면 검사가 돌기 전에 새 버전이 트래픽을 받을 수 있습니다. 처음 연습할 때는 테스트용 에이전트를 쓰세요.

### 2. 에이전트 프로젝트를 저장소에 넣기

`azure.yaml`에 `host: azure.ai.agent`와 `kind: prompt`인 에이전트 서비스가 있는지 확인합니다. `host: azure.ai.project` 서비스가 에이전트의 `uses` 목록에 있어야 합니다.

프로젝트 폴더는 저장소 루트에 둡니다. `azure.yaml`, `.gitignore`, `azure.yaml`이 참조하는 폴더는 커밋하고, `.azure` 환경 폴더는 올리지 않습니다.

### 3. 신뢰 관계와 역할 설정

페더레이션 자격 증명 값은 다음과 같습니다.

- Issuer: `https://token.actions.githubusercontent.com`
- Audience: `api://AzureADTokenExchange`
- Subject: `repo:<owner>/<repository>:ref:refs/heads/main` 형식 (저장소에 따라 ID가 포함된 변경 불가 형식일 수 있음)

서비스 주체에는 프로젝트 범위의 **Foundry User** 역할을 줍니다. 예전 이름은 Azure AI User입니다. `Contributor`만으로는 데이터 평면 접근이 되지 않습니다.

### 4. 저장소 변수 6개 등록

**Settings > Secrets and variables > Actions > Variables**에 시크릿이 아닌 **변수**로 넣습니다.

- `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`
- `AZURE_LOCATION`: 프로젝트가 있는 지역
- `AZURE_AI_PROJECT_ID`: 프로젝트의 전체 리소스 ID (Foundry 포털 **Manage > Project details**)
- `FOUNDRY_PROJECT_ENDPOINT`: `https://<account>.services.ai.azure.com/api/projects/<project>`

모델 배포 이름은 `azure.yaml`에 있으므로 변수가 필요 없습니다.

### 5. 워크플로 추가

[공식 퀵스타트](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/set-up-cicd-prompt-agent)의 전체 YAML을 `.github/workflows/prompt-agent-cd.yml`로 저장합니다. 두 곳의 `your-agent-name`(작업 디렉터리, `AGENT_NAME`)을 바꾸세요. 아래는 핵심만 뽑은 조각이라 그대로는 실행되지 않습니다.

```yaml
permissions:
  contents: read
  id-token: write   # OIDC 로그인에 필요
# ...
- run: azd extension install microsoft.foundry --version 1.3.0 --force --no-prompt
# ... azd auth login, azd env 설정
- run: azd deploy --all --no-prompt
- run: |
    azd ai agent show "$AGENT_NAME" --no-prompt
    azd ai agent invoke "$AGENT_NAME" "Reply with a short greeting." \
      --new-conversation --timeout 120 --no-prompt >/dev/null
```

예시는 `azd` 1.40.1과 `microsoft.foundry` 확장 1.3.0으로 고정돼 있습니다. 직접 검증한 버전으로 맞추고, 올릴 때는 의도적으로 올리세요.

### 6. 실행 확인

`main`에 push하거나 **Actions > Prompt agent CI/CD > Run workflow**로 돌립니다. 마지막 로그에 `Deployment and CLI invocation completed successfully.`가 보이면 끝입니다. 러너의 `azd` 환경은 매번 새로 만들어지므로, 어떤 버전이 나갔는지는 Foundry 포털에서 확인합니다.

## 버전 운영 방식 고르기

| 상황 | 라우팅 | 배포 뒤 할 일 | 주의 |
|---|---|---|---|
| 혼자 쓰는 실험용 | 항상 최신(기본값) | 호출 확인 | 잘못된 지시문도 바로 반영 |
| 팀 검토용 | 특정 버전 고정 | 후보 버전을 시험하고 수동 전환 | 후보 버전 번호를 기록 |
| Teams·M365에 게시한 운영용 | 특정 버전 고정 | 회귀 평가 통과 후 전환 | 고정하지 않으면 새 버전이 채널에 바로 반영 |

평가를 돌릴 때는 `azure_ai_agent` 대상의 `version`에 후보 버전을 지정해야 합니다. 비워 두면 최신 버전이 평가됩니다. 사용자가 자주 하는 작업으로 "지시문을 지키는가", "맞는 도구를 부르는가"를 확인하는 것이 출발점입니다. 도구를 붙인 에이전트라면 [웹 검색 도구 고르는 법](/posts/foundry-agent-web-search-setup-guide/)도 함께 보세요.

## 실무에서 달라지는 점

### 프롬프트 수정이 코드 리뷰 대상이 됩니다

지시문 변경을 PR에서 보고, 누가 언제 바꿨는지 Git 이력으로 남길 수 있습니다. 대신 `main`에 합치는 순간 배포되므로 브랜치 보호를 먼저 켜야 합니다.

### 신원 관리 항목이 하나 늘어납니다

브랜치 기준 신뢰는 `main`에서 도는 **모든 워크플로**에 적용됩니다. 이 워크플로 전용이 아니므로 워크플로 파일 변경도 검토 대상으로 두세요.

### "고정"을 우회하는 경로를 점검해야 합니다

프로젝트의 Responses API를 `version` 없이 `agent_reference`로 부르는 앱은 고정 설정을 타지 않고 최신 버전을 받습니다. 그런 앱은 에이전트 엔드포인트로 보내거나 `version`을 지정하세요.

### 롤백은 삭제가 아닙니다

이전 버전으로 다시 고정하면 기본 경로는 돌아옵니다. 하지만 호출 권한이 있는 사용자는 다른 버전을 지정해 부를 수 있습니다. 자격 증명이나 민감한 지시가 들어간 버전은 삭제하고, 노출된 자격 증명은 교체해야 합니다.

### 비용은 호출할 때마다 생깁니다

워크플로의 확인 호출도 모델 토큰을 씁니다. 도구와 지식 연결은 추가 비용이 있을 수 있습니다. 프리뷰 사용을 조직 차원에서 제한하고 있다면 [Foundry 프리뷰 기능 막기](/posts/foundry-block-preview-features-guide/)의 정책과 충돌하지 않는지도 확인하세요.

## 자주 막히는 지점

### `Missing repository variable` 오류

값을 시크릿이나 환경 변수에 넣은 경우가 대표적입니다. **저장소 변수(Variables)**로 다시 등록합니다.

### 로그인 단계의 `AADSTS` 오류

페더레이션 자격 증명의 Subject가 저장소의 `refs/heads/main` 값과 다른지 확인합니다. `AADSTS53003`이라면 조건부 액세스 정책이 토큰 발급을 막은 것이므로 관리자에게 워크로드 ID 정책 검토를 요청합니다.

### 배포나 호출의 권한 오류

서비스 주체에 프로젝트의 **Foundry User** 역할이 있는지 봅니다. `Contributor`를 더 줘도 해결되지 않습니다.

### `Set up job`에서 실패

조직이 액션의 커밋 SHA 고정을 요구하는 경우입니다. `uses:`의 태그를 신뢰하는 릴리스의 전체 커밋 SHA로 바꿉니다.

### 성공했는데 결과가 이상함

워크플로는 응답 내용을 읽지 않고, 방금 배포한 버전이 호출됐다는 것도 증명하지 않습니다. `concurrency` 설정은 같은 그룹의 실행만 줄 세우며 다른 도구의 배포는 막지 못합니다. 특히 버전을 고정해 둔 상태라면 확인 호출이 어느 버전으로 갔는지 따로 확인하고, 후보 버전은 평가에서 `version`을 지정해 검증하세요.

## 참고

- [CI/CD for prompt agents in Microsoft Foundry (Foundry 블로그)](https://devblogs.microsoft.com/foundry/cicd-for-microsoft-foundry-prompt-agents/)
- [Quickstart: Set up CI/CD for Microsoft Foundry prompt agents (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/set-up-cicd-prompt-agent)
- [Configure and share your Microsoft Foundry agent (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-agent)
