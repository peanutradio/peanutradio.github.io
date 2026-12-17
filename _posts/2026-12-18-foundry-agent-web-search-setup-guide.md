---
title: "Foundry 에이전트에 웹 검색 붙이기 — 직접 도구·툴박스·커스텀 검색 고르는 법"
date: 2026-12-18 06:53:00 +0900
categories: [Azure AI]
tags: [foundry, azure, ai-agent, governance]
description: Foundry 에이전트에 웹 검색을 붙이는 세 가지 경로의 차이, 문서 기준 설정 순서, 데이터 경계와 관리자 차단 방법을 정리했다.
---

> 이 글은 Microsoft Learn의 Foundry Agent Service 웹 검색 도구 문서(2026-12-16 갱신)와 Web IQ 소개 글을 읽고 정리·재구성한 것이다. 문서 일부는 요약본으로만 확인했으므로, 표시한 항목은 적용 전에 원문에서 다시 확인해야 한다.
{: .prompt-info }

## 결론 3줄

- 프롬프트 에이전트나 Responses API에 웹 검색을 직접 붙이면 Web IQ를 쓰고, 툴박스에 넣으면 문서상 아직 Grounding with Bing Search를 쓴다. 같은 "웹 검색"이어도 뒤의 서비스가 다르다.
- 도메인을 제한하고 싶으면 Bing Custom Search 경로로 가야 한다. 일반 도구에는 허용 도메인 목록 파라미터가 문서에 없다.
- 웹 검색 호출은 Azure 규정 경계 밖으로 데이터가 나갈 수 있다. 도입 전에 보낼 데이터 기준부터 정하고, 막아야 하면 구독 단위 차단 방법도 알아 둔다.

## 먼저 알아둘 것: 세 가지 경로

문서가 다루는 검색은 일반 웹 검색, 커스텀 검색(Grounding with Bing Custom Search), 이미지 검색(Web IQ) 세 가지다. 에이전트에 붙이는 위치에 따라 백엔드가 갈린다.

<figure class="sketch">
<svg viewBox="0 0 720 280" role="img" aria-label="Foundry 에이전트 웹 검색의 세 경로와 각 백엔드">
  <defs>
    <marker id="fws-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="fws-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 붙이는 위치에 따라 달라지는 백엔드</text>
  <rect x="8" y="110" width="150" height="56" rx="8" class="sk-box-accent"/>
  <text x="83" y="134" text-anchor="middle" class="sk-label">Foundry 에이전트</text>
  <text x="83" y="152" text-anchor="middle" class="sk-sub">모델 + 지침</text>

  <rect x="260" y="40" width="200" height="52" rx="8" class="sk-box-accent"/>
  <text x="360" y="63" text-anchor="middle" class="sk-label">직접 웹 검색 도구</text>
  <text x="360" y="81" text-anchor="middle" class="sk-mono">type: web_search</text>

  <rect x="260" y="114" width="200" height="52" rx="8" class="sk-box"/>
  <text x="360" y="137" text-anchor="middle" class="sk-label">툴박스(MCP)</text>
  <text x="360" y="155" text-anchor="middle" class="sk-sub">호스티드 에이전트용</text>

  <rect x="260" y="188" width="200" height="52" rx="8" class="sk-box"/>
  <text x="360" y="211" text-anchor="middle" class="sk-label">커스텀 검색</text>
  <text x="360" y="229" text-anchor="middle" class="sk-sub">도메인 제한이 필요할 때</text>

  <rect x="540" y="40" width="172" height="52" rx="8" class="sk-box-accent"/>
  <text x="626" y="70" text-anchor="middle" class="sk-label">Web IQ</text>

  <rect x="540" y="114" width="172" height="52" rx="8" class="sk-box-muted"/>
  <text x="626" y="137" text-anchor="middle" class="sk-label">Grounding with Bing</text>
  <text x="626" y="155" text-anchor="middle" class="sk-sub">문서상 툴박스 경로</text>

  <rect x="540" y="188" width="172" height="52" rx="8" class="sk-box-muted"/>
  <text x="626" y="211" text-anchor="middle" class="sk-label">Bing Custom Search</text>
  <text x="626" y="229" text-anchor="middle" class="sk-sub">공개·Bing 색인 결과만</text>

  <path d="M160,128 L256,70" class="sk-line-accent" marker-end="url(#fws-a1)"/>
  <path d="M160,138 L256,140" class="sk-line" marker-end="url(#fws-m1)"/>
  <path d="M160,150 L256,212" class="sk-line" marker-end="url(#fws-m1)"/>
  <path d="M462,66 L536,66" class="sk-line-accent" marker-end="url(#fws-a1)"/>
  <path d="M462,140 L536,140" class="sk-line" marker-end="url(#fws-m1)"/>
  <path d="M462,214 L536,214" class="sk-line" marker-end="url(#fws-m1)"/>
</svg>
<figcaption>"웹 검색을 켰다"는 말만으로는 어떤 서비스가 뒤에 있는지 알 수 없다. 붙이는 위치가 백엔드를 정한다.</figcaption>
</figure>

Web IQ 소개 글은 Web IQ가 Foundry Responses API의 웹 검색 도구를 구동하며 Grounding with Bing을 대체한다고 설명한다. Learn 문서는 툴박스 경로가 여전히 Bing 기반이라고 적는다. 두 글이 충돌하는 것처럼 보이지만 소개 글에 툴박스 언급이 없을 뿐이다. 어느 백엔드인지는 Learn 문서를 기준으로 삼는 편이 안전하다. 같은 시기에 나온 Web IQ 소식은 별도로 따라가면 된다.

## 단계별 순서 (문서 기준)

### 1. 사전 준비

문서가 요구하는 항목은 다음과 같다.

- 기본(basic) 또는 표준(standard) 에이전트 환경
- 프로젝트의 **Foundry User** 역할 (에이전트 생성·실행). 예전 이름은 Azure AI User였다
- 도메인 제한용 원격 도구 연결을 만들 사람은 **Foundry Project Manager** 역할
- `DefaultAzureCredential` 같은 Azure 자격 증명, 프로젝트 엔드포인트(`https://<리소스>.ai.azure.com/api/projects/<프로젝트>`), 모델 배포 이름

확인한 범위에서 이 문서에는 포털 메뉴 경로가 없다. 설정은 SDK·REST·`azd` 코드로만 안내한다. 따라서 포털 클릭 순서는 이 글에도 쓰지 않는다.

### 2. 직접 웹 검색 도구 붙이기

Python 예제는 `azure.ai.projects.models`의 `WebSearchTool`을 `PromptAgentDefinition`의 도구로 넣는다. 위치를 지정하려면 `WebSearchApproximateLocation`으로 국가·도시·지역을 준다. 문서 예제는 `project.agents.create_version(...)`으로 에이전트를 만들고, 응답을 만들 때 `tool_choice="required"`를 쓰며, 출처는 응답 주석 중 `url_citation`의 `url`로 읽는다. REST에서는 도구 타입이 `"type": "web_search"`다.

### 3. 호스티드 에이전트라면 툴박스

호스티드 에이전트는 `WebSearchToolboxTool`을 `project.toolboxes.create_version(...)`으로 툴박스에 담고, 툴박스의 MCP URL(`.../toolboxes/<이름>/versions/<버전>/mcp?api-version=v1`)로 연결한다. 프롬프트 에이전트에 툴박스를 붙이려면 `MCPTool`과 원격 도구 연결 ID가 필요하다. 원격 도구 연결은 `azd ai connection create`에 `--kind remote-tool`, `--auth-type user-entra-token`, `--audience https://ai.azure.com`을 주어 만든다. `user-entra-token`은 호출한 사용자의 신원을 그대로 넘긴다.

### 4. 도메인을 제한해야 하면 커스텀 검색

Bing Custom Search 연결은 `azure.yaml`에서 `kind: connection`, `category: GroundingWithBingCustomSearch`로 정의한다. 문서는 이 카테고리를 `azd ai connection create`가 지원하지 않는다고 적는다. 도메인은 도메인·도메인+경로·개별 페이지 단위로 줄 수 있고, 결과는 공개되어 Bing에 색인된 것만 나온다.

### 5. 검증하기

응답에 `url_citation`이 붙는지, 날짜가 필요한 질문에서 최신 정보가 나오는지를 확인한다. 검색이 호출되지 않으면 지침에 "최신 정보가 필요한 질문은 웹 검색을 쓰라"고 명시하는 것이 문서의 권장이다.

## 경로 고르는 판단표

| 상황 | 고를 경로 | 확인할 점 |
|---|---|---|
| 프롬프트 에이전트에 가볍게 웹 검색 | 직접 웹 검색 도구 | 백엔드는 Web IQ. 비용 조건은 Web IQ 가격표 기준 |
| 호스티드 에이전트, 도구를 중앙 관리 | 툴박스 | 문서상 Grounding with Bing. DPA 미적용 문구 확인 |
| 허용 도메인만 검색해야 함 | Bing Custom Search | `azure.yaml` 연결 정의, 이미지 검색 불가 |
| 깊은 조사(`o3-deep-research`) | 직접 도구 (`web_search_preview`) | 툴박스로 우회하지 말 것 |
| 이미지가 필요함 | Web IQ 이미지 검색 | 요약본 기준 `search_content_types` 설정, 원문 재확인 |

## 실무에서 달라지는 점

### 1. 컴플라이언스 담당자가 먼저 볼 것

문서는 웹 검색 사용 시 데이터가 Azure 규정 경계 밖으로 나가 Web IQ 이용약관과 Microsoft 개인정보 처리방침에 따라 처리될 수 있다고 적는다. 툴박스·커스텀 검색 경로(Grounding with Bing)에는 Microsoft 데이터 보호 부록(DPA)이 적용되지 않는다는 문구도 있다. 사내 문서나 고객 정보가 프롬프트에 섞이는 에이전트에는 웹 검색을 기본값으로 켜지 않는 편이 낫다.

### 2. 관리자는 차단 수단을 알아둔다

요약본 기준으로 구독 단위 차단은 `az feature register --name OpenAI.BlockedTools.web_search --namespace Microsoft.CognitiveServices`로 하고, 해제는 `az feature unregister`다. 구독 안의 모든 계정에 적용된다. 켜진 뒤에 요청이 실패한다는 문의가 오면 이 차단부터 의심하면 된다. 이 부분은 원문 확인이 필요하다.

### 3. 비용은 경로별로 다시 계산한다

Learn 문서는 Web IQ 연결 시 비용이 발생할 수 있다고만 하고 금액은 적지 않는다. Web IQ 소개 글의 목록 가격은 1,000건당 Auto $8, Auto Advanced $9, Web Search $7, Browse $1이다. 다만 이 가격 중 어느 것이 Foundry 웹 검색 도구 호출에 적용되는지는 확인되지 않았다. 도입 전에 Web IQ 가격 페이지로 대응 관계를 확인하고, 에이전트 한 번 응답에 검색이 몇 번 일어나는지 로그로 센 뒤에 예산을 잡는다.

### 4. 권한은 사람마다 나눈다

에이전트를 만드는 사람은 Foundry User면 충분하고, 도메인 제한용 원격 도구 연결을 만드는 사람은 Foundry Project Manager가 필요하다. Bing Custom Search 리소스의 Contributor 역할은 설정할 때만 쓰며 Entra PIM으로 필요한 시간에만 활성화하라는 안내가 있다. 역할을 한 사람에게 몰아주지 않는 것이 요점이다.

### 5. 교육할 때 강조할 점

수강생이 가장 자주 놓치는 것은 "검색을 켜 놨는데 왜 안 쓰지"다. 도구를 달아도 모델이 호출하지 않을 수 있으므로 지침에 명시해야 하고, 결과는 신뢰할 수 없는 외부 입력이라는 점을 함께 가르친다. 인용(`url_citation`)을 화면에 같이 보여주는 습관도 처음부터 잡는다. 모델 배포 방식을 고르는 기준은 [Foundry 배포 유형 가이드](/posts/foundry-deployment-types-selection-guide/)에서 다뤘다.

## 자주 막히는 지점

### 1. 검색이 호출되지 않고 인용도 없다

요약본의 문제 해결 표는 지침에 웹 검색 사용을 명시적으로 허용하라고 안내한다. 예제처럼 `tool_choice="required"`로 강제해 도구 연결 자체를 먼저 확인하는 방법도 있다.

### 2. 켠 뒤 요청이 실패한다

구독 단위로 웹 검색이 차단돼 있을 수 있다. 관리자에게 위 feature 등록 여부를 확인해 달라고 한다.

### 3. 401·403 오류

토큰을 새로 받고 프로젝트·에이전트 접근 권한을 확인한다. REST에서는 `az account get-access-token --scope "https://ai.azure.com/.default"`로 토큰을 받는다.

### 4. 도메인 제한이 안 걸린다

직접 웹 검색 도구에는 일반 허용 목록 파라미터가 문서에 없다. 제한이 필요하면 커스텀 검색 경로로 옮기고, 연결은 `azd ai connection create`가 아니라 `azure.yaml`로 정의한다.

### 5. 딥 리서치가 툴박스에서 안 돈다

`o3-deep-research`는 직접 Responses 웹 검색 도구(`web_search_preview`)가 필요하다. 툴박스로 돌리지 않는다.

### 6. 429와 오래된 결과

429는 지수 백오프로 재시도하고 요청 간격을 둔다. 결과가 오래됐다면 Bing 색인 주기 영향일 수 있으니 질문에 최신 정보를 요청한다고 적는다.

## 도입 전 점검표

- 어느 경로(직접·툴박스·커스텀)인지, 그 백엔드가 무엇인지 적어 두었는가
- 프롬프트에 사내·개인 정보가 들어갈 가능성을 검토했는가
- 지역·모델 지원 여부를 문서의 도구 모범 사례 페이지에서 확인했는가 (이 문서는 목록을 주지 않는다)
- 월 검색 건수 추정치와 Web IQ 가격표 대응을 마쳤는가
- 차단이 필요한 구독이 있는지 관리자와 합의했는가

## 참고

- [Foundry Agent Service — 웹 검색 도구 (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/ai-foundry/agents/how-to/tools/web-search)
- [What is Microsoft Web IQ? (Microsoft Web IQ 블로그)](https://devblogs.microsoft.com/webiq/what-is-microsoft-web-iq/)
- [Web IQ 가격 (Microsoft Learn)](https://learn.microsoft.com/web-iq/resources/pricing) — 소개 글에 링크된 페이지이며 직접 확인하지 못했다
