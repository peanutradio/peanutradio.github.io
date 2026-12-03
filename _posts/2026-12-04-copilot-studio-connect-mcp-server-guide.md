---
title: "Copilot Studio에 MCP 서버 붙이기 — 방식·인증 고르는 법"
date: 2026-12-04 06:53:00 +0900
categories: [Copilot Studio]
tags: [copilot-studio, mcp, security, governance]
description: Copilot Studio 에이전트에 기존 MCP 서버를 연결하는 두 방식(마법사·사용자 지정 커넥터)과 인증 유형 고르는 기준, 문서 기준 순서와 막히는 지점을 정리했다.
---

> 이 글은 Microsoft Learn의 "Connect your agent to an existing Model Context Protocol (MCP) server"(2026-11-20 갱신 기준) 문서를 읽고 정리·재구성한 것입니다. 메뉴 이름과 값은 문서에 적힌 그대로만 썼고, 제가 따라 해 본 기록이 아닙니다.
{: .prompt-info }

## 결론 3줄

- 이미 운영 중인 MCP 서버를 붙일 때는 문서가 권장하는 **MCP 온보딩 마법사**가 기본 선택입니다. OpenAPI 파일이 필요한 사용자 지정 커넥터는 마법사로 안 되는 사정이 있을 때 씁니다.
- 인증은 서버가 지원하는 것에 따라 **None / API key / OAuth 2.0(Dynamic discovery·Dynamic·Manual)** 중에서 정해지고, 서버가 DCR 탐색을 지원하면 Dynamic discovery가 가장 단순합니다.
- 전송 방식은 **Streamable**만 지원합니다. SSE 서버는 2025년 8월 이후 지원되지 않으니 먼저 서버를 확인해야 합니다.

## 시작 전에 확인할 것

문서 기준 선행 조건은 세 가지입니다.

1. 연결할 기존 MCP 서버가 있을 것(없으면 새로 만드는 문서로 안내)
2. 서버를 신뢰할 수 있을 것 — 노출하는 도구와 리소스를 검토하고, 운영 주체를 확인하고, 서버 변경이 통제되는지 확인하라고 문서가 명시합니다
3. 사용자 지정 커넥터 방식이면 서버 API를 설명하는 OpenAPI 사양 YAML 파일

또 이 문서는 "표준 하니스(standard harness)로 동작하는 에이전트나 에이전트 플로우"에 대한 설명이라고 밝히고 있어, 어떤 하니스를 쓰는지도 확인 대상입니다. 하니스 개념은 [AI 에이전트 실전 EP.02](/posts/agent2-ep02-ai-harness/)에서 정리했습니다.

## 단계별 순서 (문서 기준)

### 1. 마법사로 서버 정보 입력

1. 에이전트의 **Tools** 페이지로 이동
2. **Add a tool** → **New tool**
3. **Create new** 영역에서 **Model Context Protocol** 선택 — 온보딩 마법사가 열립니다
4. **Server name**, **Server description**, **Server URL** 입력

설명은 짧고 분명하게 쓰라고 문서가 권합니다. 오케스트레이터가 실행 시점에 이 서버를 호출할지 판단하는 근거가 되기 때문입니다. 설명이 모호하면 엉뚱할 때 호출되거나 필요할 때 호출되지 않을 수 있습니다.

### 2. 인증 유형 선택

인증이 필요 없으면 None을 고르고 **Create**를 누른 뒤 연결 단계로 갑니다. 그 밖의 유형은 아래 표를 기준으로 고릅니다.

### 3. 연결 만들고 에이전트에 추가

**Add tool** 대화상자에서 **Create a new connection**(또는 기존 연결 사용)을 고르고 **Add to agent**를 선택합니다.

### 대안: 사용자 지정 커넥터

**Tools** → **Add a tool** → **New tool** → **Custom connector**를 고르면 Power Apps로 이동합니다. 거기서 **New custom connector** → **Import OpenAPI file**로 스키마를 가져오고 **Continue**로 마칩니다. 스트리머블 MCP를 알리는 부분은 문서의 샘플 YAML에서 `x-ms-agentic-protocol: mcp-streamable-1.0`, 경로 `/mcp`의 POST, `operationId: InvokeMCP`로 표현돼 있습니다. 이후 수정은 Power Apps 또는 Power Automate 포털의 **Custom connectors**에서 합니다.

<figure class="sketch">
<svg viewBox="0 0 720 260" role="img" aria-label="MCP 서버 연결 방식 선택 흐름: 마법사 우선, 안 되면 사용자 지정 커넥터">
  <defs>
    <marker id="cs-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="cs-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 연결 방식 고르기</text>
  <rect x="8" y="50" width="170" height="56" rx="8" class="sk-box"/>
  <text x="93" y="74" text-anchor="middle" class="sk-label">Streamable 서버?</text>
  <text x="93" y="92" text-anchor="middle" class="sk-sub">SSE면 지원 안 됨</text>
  <rect x="250" y="50" width="200" height="56" rx="8" class="sk-box-accent"/>
  <text x="350" y="74" text-anchor="middle" class="sk-label">MCP 온보딩 마법사</text>
  <text x="350" y="92" text-anchor="middle" class="sk-sub">문서 권장 · Tools 페이지</text>
  <rect x="250" y="150" width="200" height="56" rx="8" class="sk-box-muted"/>
  <text x="350" y="174" text-anchor="middle" class="sk-label">사용자 지정 커넥터</text>
  <text x="350" y="192" text-anchor="middle" class="sk-sub">OpenAPI YAML · Power Apps</text>
  <rect x="520" y="90" width="190" height="56" rx="8" class="sk-box"/>
  <text x="615" y="114" text-anchor="middle" class="sk-label">Add to agent</text>
  <text x="615" y="132" text-anchor="middle" class="sk-sub">데이터 정책이 함께 적용</text>
  <path d="M180,78 L248,78" class="sk-line-accent" marker-end="url(#cs-a2)"/>
  <path d="M93,108 L93,178 L248,178" class="sk-line" marker-end="url(#cs-m1)"/>
  <path d="M452,78 L518,110" class="sk-line" marker-end="url(#cs-m1)"/>
  <path d="M452,178 L518,128" class="sk-line" marker-end="url(#cs-m1)"/>
</svg>
<figcaption>마법사가 기본값이고, 사용자 지정 커넥터는 예외 경로다.</figcaption>
</figure>

## 비교표 — 인증 유형 고르는 기준

| 유형 | 언제 | 입력할 것(문서 기준) |
|---|---|---|
| None | 인증 없는 서버 | 없음 |
| API key | 사용자가 키를 제공하고 에이전트가 요청에 포함 | Type(Header 또는 Query), 헤더·쿼리 매개변수 이름 |
| OAuth 2.0 — Dynamic discovery | DCR과 탐색을 지원하는 서버. 가장 단순하다고 문서가 설명 | 추가 입력 없이 Create → Next |
| OAuth 2.0 — Dynamic | DCR은 지원하지만 탐색은 없는 서버 | Authorization URL, Token URL template |
| OAuth 2.0 — Manual | 수동 OAuth 설정이 필요한 서버 | Client ID, Client secret, Authorization URL, Token URL template, Refresh URL, Scopes(선택, 공백 구분) |

OAuth 2.0은 사용자가 자격 증명을 공유하지 않고 각자 인증·동의하는 방식이라 문서가 설명합니다. 사람별 권한을 구분해야 하는 업무 서버라면 API key보다 OAuth가 맞는 경우가 많겠지만, 서버가 지원하는 방식이 우선입니다.

## 자주 막히는 지점

### 1. SSE 서버를 붙이려는 경우

문서는 SSE가 폐기되어 Copilot Studio가 2025년 8월 이후 SSE를 MCP에 지원하지 않는다고 적고 있습니다. 서버 쪽 전송 방식이 Streamable HTTP인지 먼저 확인해야 합니다.

### 2. 콜백 URL을 ID 공급자에 등록하지 않은 경우

Dynamic·Manual 유형은 생성 후 콜백 URL이 표시될 수 있고, 문서는 이를 ID 공급자의 앱 등록에 복사하라고 합니다. 이 단계를 빼먹으면 이후 동의 단계에서 인증이 막힐 수 있습니다(막히는 증상 자체는 문서에 적혀 있지 않아 확인할 부분입니다).

### 3. 서버 설명이 너무 대충인 경우

설명은 오케스트레이터가 호출 여부를 판단할 때 쓰입니다. "내부 서버" 같은 설명보다 무엇을 할 수 있는 서버인지를 한두 문장으로 쓰는 편이 낫습니다.

### 4. 데이터 정책에 걸려 연결이 안 되는 경우

MCP 서버 접근은 Power Platform 커넥터에 기반하므로, 커넥터를 규제하는 데이터 정책이 서버와 도구에도 같은 방식으로 적용된다고 문서가 설명합니다. 환경 관리자가 해당 커넥터를 막아 두었다면 마법사 설정과 별개로 막힙니다. 환경 정책 담당자와 먼저 상의해야 합니다.

### 5. 도구 관리 방식이 이 문서에 없다

이 문서는 서버를 붙이는 데까지만 다루고, 연결 뒤 도구·리소스를 추가하고 관리하는 방법은 별도 문서(Add tools and resources from an MCP server to your agent)로 안내합니다. 연결에 성공해도 거기서 끝이 아닙니다.

## 도입 전 점검표

- 서버 운영 주체와 노출 도구 목록 검토 완료
- 전송 방식이 Streamable인지 확인
- 인증 방식 결정(사용자별 권한 필요 여부)
- 환경의 데이터 정책에서 해당 커넥터 허용 여부 확인
- 서버 변경이 통제되는지(버전·배포 절차) 확인 — 문서가 신뢰 조건으로 요구

문서에는 Microsoft Agent 365에 서버를 등록하는 경로(프리뷰)도 언급됩니다. 개발자가 Agent 365 CLI로 등록하고 관리자가 Microsoft 365 관리 센터에서 승인한 뒤 Entra 권한을 부여하면, 승인과 동의 후 Copilot Studio 환경에 나타나기까지 최대 30분이 걸릴 수 있다고 합니다. 프리뷰이므로 운영 표준으로 삼기 전에 별도 확인이 필요합니다. 앞서 다룬 [Copilot Studio 지식 소스 고르는 법](/posts/copilot-studio-knowledge-sources-guide/)처럼, 도구를 늘릴수록 에이전트가 무엇을 근거로 움직이는지 설명하는 일도 늘어납니다.

## 참고

- Connect your agent to an existing MCP server: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent
- Create a new MCP server: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-create-new-server
- Add tools and resources from an MCP server to your agent: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-components-to-agent
- Microsoft MCP server certification (preview): https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-certification
- MCP 전송 방식 개념: https://modelcontextprotocol.io/docs/concepts/transports
- 이전 글: [Copilot Studio 지식 소스 고르는 법](/posts/copilot-studio-knowledge-sources-guide/), [AI 에이전트 실전 EP.02](/posts/agent2-ep02-ai-harness/)
