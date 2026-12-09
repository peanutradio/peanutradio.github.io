---
title: "Agent Framework 선언형 워크플로 — 허용 호스트 목록과 MCP 세션 변경"
date: 2026-12-10 06:51:00 +0900
categories: [IT News]
tags: [ai-agent, mcp, security, devops]
description: Agent Framework .NET 1.29.0부터 선언형 워크플로의 HTTP·MCP 호출에 허용 호스트 목록이 필수가 되고, MCP 세션은 호출마다 새로 만들어집니다.
---

> 이 글은 Microsoft Agent Framework 개발 블로그의 "Upgrade your declarative workflows for safer, more reliable outbound requests"(2026-12-08, Vincent Biret)를 읽고 정리·재구성한 것입니다. 코드 전문은 원문과 링크된 샘플에 있습니다.
{: .prompt-info }

## 결론부터

Agent Framework로 선언형(YAML) 워크플로를 돌리는 팀은 .NET 1.29.0으로 올리기 전에 **허용 호스트 목록**을 준비해야 합니다. 목록이 비어 있으면 워크플로의 외부 HTTP·MCP 요청이 전부 막힙니다. 두 번째로, 기본 MCP 핸들러는 **호출마다 새 세션**을 열고 닫으므로, 이전 호출이 만든 리소스를 "현재 리소스"로 기억하던 워크플로는 ID를 직접 넘기도록 고쳐야 합니다.

버전은 원문 기준으로 .NET 1.28.0과 Python 1.25.0이 HTTP·MCP 호출 방식을 바꾸고, .NET 1.29.0이 허용 호스트 필수화와 MCP 핸들러 생성자 변경을 더합니다. 원문에 GA·프리뷰 표기는 없습니다.

## 무엇이 바뀌었나

원문이 정리한 핸들러별 변경을 한 장으로 줄이면 아래와 같습니다.

<figure class="sketch">
<svg viewBox="0 0 720 280" role="img" aria-label="선언형 워크플로의 외부 요청이 허용 호스트 검사를 거쳐 나가는 흐름">
  <defs>
    <marker id="afw-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="afw-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 외부 요청이 나가기 전에 거치는 문</text>
  <rect x="8" y="60" width="150" height="56" rx="8" class="sk-box"/>
  <text x="83" y="84" text-anchor="middle" class="sk-label">선언형 워크플로</text>
  <text x="83" y="102" text-anchor="middle" class="sk-sub">HTTP·MCP 단계</text>
  <rect x="220" y="60" width="200" height="56" rx="8" class="sk-box-accent"/>
  <text x="320" y="84" text-anchor="middle" class="sk-label">허용 호스트 검사</text>
  <text x="320" y="102" text-anchor="middle" class="sk-sub">host[:port], 포트 생략=443</text>
  <rect x="482" y="60" width="150" height="56" rx="8" class="sk-box"/>
  <text x="557" y="84" text-anchor="middle" class="sk-label">외부 API·MCP 서버</text>
  <text x="557" y="102" text-anchor="middle" class="sk-sub">예: api.github.com</text>
  <path d="M160,88 L218,88" class="sk-line" marker-end="url(#afw-m1)"/>
  <path d="M422,88 L480,88" class="sk-line-accent" marker-end="url(#afw-a2)"/>
  <rect x="220" y="170" width="200" height="52" rx="8" class="sk-box-muted"/>
  <text x="320" y="194" text-anchor="middle" class="sk-label">목록에 없으면 차단</text>
  <text x="320" y="212" text-anchor="middle" class="sk-sub">빈 목록 = 전부 차단</text>
  <path d="M320,118 L320,168" class="sk-line" marker-end="url(#afw-m1)"/>
  <text x="332" y="148" class="sk-sub">리디렉션 목적지도 검사</text>
</svg>
<figcaption>요청은 항상 앱이 정한 허용 목록을 통과해야 나가고, 목록은 워크플로 입력이 아니라 애플리케이션이 쥔다.</figcaption>
</figure>

### 허용 호스트 목록의 규칙

원문에 적힌 규칙은 이렇습니다. 항목은 호스트 이름에 선택적으로 포트를 붙인 형태이고, 전체 URL이나 와일드카드는 쓰지 못합니다. 서브도메인은 하나씩 따로 적어야 합니다. 포트를 생략하면 443입니다.

여기서 놓치기 쉬운 점이 두 가지 있습니다. 첫째, 443 항목은 HTTPS를 강제하지 않습니다. 원문은 `api.example.com` 항목이 `http://api.example.com:443`도 통과시킨다고 설명합니다. 평문 80포트를 쓰려면 `:80`을 명시해야 합니다. 둘째, 이 목록은 사설 IP 대역을 막지 않고 DNS·프록시·네트워크 통제를 대체하지도 않습니다. 사내 API도 목록에 넣을 수 있다는 뜻이므로, 이 기능은 방화벽이 아니라 **애플리케이션 계층의 마지막 확인**으로 보는 편이 맞습니다.

### .NET HTTP 핸들러

1.28.0에서 `DefaultHttpRequestHandler`는 허용 호스트 배열, 서비스 공급자의 `IHttpMessageHandlerFactory`, 이름 있는 클라이언트(원문 예시는 `WorkflowHttp`)를 받는 형태가 됩니다. 기본 전송 핸들러는 자동 리디렉션과 쿠키를 꺼야 하고(`AllowAutoRedirect = false`, `UseCookies = false`), 둘 중 하나라도 켜져 있으면 워크플로 핸들러가 구성을 거부합니다. 베어러 토큰을 `HttpClient.DefaultRequestHeaders`에 넣어 넘기던 방식은 제거되었고, 대신 `DelegatingHandler`에서 스킴·호스트·포트를 확인한 뒤 요청마다 토큰을 붙입니다.

### .NET MCP 핸들러와 Python

.NET은 1.28.0에서 `DefaultMcpToolHandler(IHttpClientFactory, string)` 형태였다가, 1.29.0에서 이 두 인자 생성자가 제거되고 허용 호스트·메시지 핸들러 팩토리·구성 이름을 받는 생성자로 바뀝니다. 호스트 검사는 도구 호출과 `tools/list` 탐색 둘 다에 적용됩니다. MCP 응답의 리디렉션은 허용된 호스트로 가더라도 따라가지 않으므로, 최종 엔드포인트를 워크플로에 직접 적어야 합니다.

Python은 `DefaultMCPToolHandler()`를 `async with` 없이 만들고 `aclose()` 호출을 지웁니다. `cache_max_size`는 deprecated이며 무시됩니다. 연결·설정 실패는 이제 도구 출력이 아니라 워크플로 액션 실패로 처리됩니다. 원격 도구가 돌려준 오류는 그대로 `MCPToolResult(is_error=True)`로 나옵니다.

## 호출마다 새 MCP 세션 — 이 변경이 더 조용히 깨진다

허용 호스트는 막히면 바로 눈에 띕니다. 세션 변경은 다릅니다. 원문에 따르면 두 언어 모두 기본 핸들러가 `tools/list`를 포함한 **호출마다 새 세션**을 만들고 호출이 끝나기 전에 닫습니다. 서버가 세션 안에 "방금 만든 초안"을 들고 있고 다음 호출이 `update_current_resource` 같은 이름으로 그것을 고치던 구조라면, 새 세션에서는 대상이 없습니다.

원문이 제시하는 이행 방식은 만들기 호출의 결과에서 리소스 ID를 꺼내 워크플로 변수에 저장하고, 이후 호출에 `resource_id`로 넘기는 것입니다. 이때 서버는 새 세션에서도 ID로 리소스를 찾되 **권한은 다시 확인**해야 합니다. ID를 안다는 사실이 권한은 아니라는 점을 원문이 따로 강조합니다. 세션 상태에 의존하는 서버라면 커스텀 `MCPToolHandler`(Python)나 `IMcpToolHandler`(.NET)를 쓰라고 안내합니다. 새 세션은 호출마다 설정·탐색 비용이 늘어난다는 점도 원문에 적혀 있습니다.

## 실무에서 달라지는 점

### 1. .NET 운영자는 1.29.0 전에 호스트 인벤토리부터

워크플로 YAML에 흩어진 URL과 MCP 엔드포인트의 호스트·포트를 먼저 모으세요. 목록은 애플리케이션 코드에서 정하므로 YAML만 보고는 빠진 곳을 알 수 없습니다. 패키지 버전을 고정(pin)해 두었다면 업그레이드 시점을 정하고, 올리기 전 스테이징에서 "목록 비움 → 전체 차단"이 실제로 일어나는지 확인할 항목으로 잡으면 좋습니다.

### 2. 토큰 처리 코드는 보안 검토 대상이다

`DefaultRequestHeaders`에 토큰을 두던 코드는 더 이상 동작하지 않으니 `DelegatingHandler`로 옮기게 됩니다. 이 핸들러가 스킴·호스트·포트를 확인한 뒤에만 토큰을 붙이는지가 핵심입니다. 리디렉션을 타고 다른 호스트로 토큰이 새는 사고를 막는 자리이므로, 코드 리뷰 체크리스트에 한 줄 넣을 만합니다.

### 3. 허용 목록을 방화벽으로 착각하지 않는다

사설 IP를 막지 않고, 443이 HTTPS를 강제하지도 않습니다. 사내 인프라 담당자는 이 목록을 프록시·이그레스 통제 위에 얹는 **추가 계층**으로 설명해야 합니다. 조직 보안 문서에 "워크플로 허용 호스트 = 네트워크 통제"라고 적어 두었다면 고쳐야 할 문장입니다.

### 4. MCP 서버를 직접 운영하는 팀은 ID 기반 조회와 권한 재확인

호출 단위 세션이 기본이 되면 서버가 "ID로 조회 + 호출자 권한 검사"를 지원해야 합니다. 세션 메모리에 기대는 도구는 이 기회에 `resource_id` 인자를 받도록 바꾸는 편이 낫습니다. 앞서 정리한 [A2A Agent .NET 릴리스 후보 — allowedHosts 필수화](/posts/a2a-agent-dotnet-release-candidate-allowedhosts/)와 같은 흐름이라, 에이전트가 밖으로 나가는 모든 길에 "허용 목록 + 호출별 인증"이 기본값이 되어 가는 추세로 읽힙니다.

### 5. 교육할 때는 '실패 방식'을 구분해서 가르친다

허용 호스트 위반은 요청이 막히는 즉시 보이는 실패이고, 세션 변경은 도구가 "대상 없음"을 돌려주는 논리 오류로 나타날 수 있습니다. Python에서는 연결 실패가 이제 워크플로 실패가 된다는 점(이전에는 도구 출력으로 흡수)도 같이 알려 줘야 합니다. 수강생에게는 두 변경을 "차단형"과 "상태 상실형"으로 나눠 점검표를 주면 이해가 빠릅니다.

## 한계와 확인할 것

이 글은 원문 한 편을 기준으로 정리했고, 링크된 샘플·README·PR은 확인하지 못했습니다. Python 쪽 허용 호스트 필수화 버전과 타임아웃 값은 원문에 나오지 않습니다. 적용 전에는 사용 중인 패키지의 릴리스 노트와 샘플을 직접 대조하세요. 원문이 말하는 타임아웃 관련 사항은, 워크플로 요청에 양수 타임아웃을 지정하면 리디렉션과 본문 읽기까지 포함해 적용되고 클라이언트 기본 100초가 그것을 줄이지 않는다는 점입니다.

## 참고

- [Upgrade your declarative workflows for safer, more reliable outbound requests — Agent Framework 블로그](https://devblogs.microsoft.com/agent-framework/upgrade-your-declarative-workflows-for-safer-more-reliable-outbound-requests/)
- [.NET 샘플: InvokeHttpRequest](https://github.com/microsoft/agent-framework/tree/main/dotnet/samples/03-workflows/Declarative/InvokeHttpRequest)
- [.NET 샘플: InvokeMcpTool](https://github.com/microsoft/agent-framework/tree/main/dotnet/samples/03-workflows/Declarative/InvokeMcpTool)
- [Python 샘플: invoke_mcp_tool](https://github.com/microsoft/agent-framework/tree/main/python/samples/03-workflows/declarative/invoke_mcp_tool)
- [Agent Framework 이슈 트래커](https://github.com/microsoft/agent-framework/issues)
