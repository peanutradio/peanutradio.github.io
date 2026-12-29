---
title: "A2A Agent .NET 릴리스 후보 — allowedHosts 필수화가 깨뜨리는 것"
date: 2026-12-09 06:53:00 +0900
categories: [IT News]
tags: [ai-agent, security, github]
description: Microsoft Agent Framework의 .NET A2A 클라이언트가 릴리스 후보가 됐다. allowedHosts 필수화와 https 기본값이 기존 코드에 주는 영향을 정리한다.
---

> 이 글은 Microsoft Agent Framework 블로그의 "A2A Agent for .NET Reaches Release Candidate"(2026-12-08, Sergey Menshykh)를 읽고 정리·재구성한 것이다. 원문에 없는 해석은 내 판단이며, 직접 실행해 확인한 내용이 아니다.
{: .prompt-info }

## 결론부터

.NET용 A2A 클라이언트 패키지 `Microsoft.Agents.AI.A2A`가 릴리스 후보(RC)가 됐다. 원문은 API가 기능적으로 완성됐고 GA 전까지 큰 변경은 예상하지 않는다고 밝힌다. 남은 변경은 보안 수정 같은 제한적인 수정이라고 한다.

실무에서 눈여겨볼 것은 기능 추가보다 **기본값이 안전한 쪽으로 바뀐 점**이다. `GetAIAgentAsync`와 `AsAIAgent`가 이제 `allowedHosts`를 필수로 받는다. 프리뷰 때 만든 코드는 이 인자를 추가하기 전에는 컴파일되지 않는다고 보는 게 맞다. 그리고 에이전트 카드는 https로만 가져오며, http를 쓰려면 `AllowAgentCardHostsInsecureHttp` 옵션을 따로 켜야 한다. 원문은 이 옵션 이름만 언급하고 코드 형태는 보여주지 않으므로, 사용법은 공식 Learn 문서나 샘플에서 확인해야 한다.

## A2A와 이번 RC가 가리키는 범위

A2A는 에이전트끼리 서로를 찾고 일을 맡기는 통신 규약이다. 각 에이전트는 `/.well-known/agent-card.json` 경로에 "나는 누구고 무슨 기술(skill)을 가졌다"는 카드를 공개한다. 호출하는 쪽은 이 카드를 읽고 상대를 호출한다.

범위를 정확히 구분해 둘 필요가 있다.

- **RC인 것**: 호출하는 쪽(클라이언트) 패키지 `Microsoft.Agents.AI.A2A`
- **아직 프리뷰인 것**: 호스팅 쪽 `Microsoft.Agents.AI.Hosting.A2A`, `Microsoft.Agents.AI.Hosting.A2A.AspNetCore`

즉 "남의 A2A 에이전트를 부르는 코드"는 GA를 바라볼 수 있게 됐지만, "내 에이전트를 A2A 서버로 공개하는 코드"는 아직 바뀔 수 있다. 제목만 보고 둘 다 안정화된 것으로 읽으면 안 된다.

설치는 원문 기준으로 `dotnet add package Microsoft.Agents.AI.A2A --prerelease`다. RC 단계라 `--prerelease`가 필요하다.

## 원문이 정리한 사용 패턴

원문은 에이전트를 만드는 방법 세 가지와 활용 패턴 네 가지를 보여준다.

### 에이전트를 만드는 세 가지 길

- `A2ACardResolver`로 카드를 가져온 뒤 `GetAIAgentAsync(allowedHosts)`를 호출한다.
- 중앙 레지스트리에서 받은 카드를 `AgentCard.AsAIAgent(allowedHosts)`로 변환한다.
- 엔드포인트를 이미 알면 `new A2AClient(uri)`에 `.AsAIAgent()`를 붙인다.

### 활용 패턴 네 가지

- **위임**: 원격 에이전트를 `AsAIFunction()`으로 도구로 바꿔 메인 에이전트에 붙인다.
- **스킬 단위 노출**: 카드에 광고된 스킬을 각각 별도 도구로 쓴다.
- **다중 턴**: `CreateSessionAsync()`로 세션을 만들어 `RunAsync`에 재사용한다. 세션은 직렬화·복원이 가능하다고 한다.
- **긴 작업**: `AgentRunOptions`의 `AllowBackgroundResponses = true`로 요청하고, `ContinuationToken`이 null이 될 때까지 폴링한다.

프리뷰 대비 변경점으로는 선택적 `A2AAgentOptions`로 Id·Name·Description을 한 번에 넘기는 방식(지정하지 않으면 카드 값 사용), 확장 메서드가 구체 타입 `A2AAgent`를 반환하는 것, 원격 에이전트가 붙인 작업 상태 메시지가 응답에 나타나는 것, 선택 패키지 `A2A.Grpc`로 gRPC 바인딩을 `PreferredBindings`에서 고를 수 있는 것이 있다.

<figure class="sketch">
<svg viewBox="0 0 720 260" role="img" aria-label="호출 에이전트가 에이전트 카드를 가져올 때 allowedHosts와 https 조건을 통과해야만 원격 에이전트에 연결되는 흐름">
  <defs>
    <marker id="a2a-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="a2a-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① RC의 연결 조건 — 카드가 가리키는 곳이 허용 목록 안인가</text>
  <rect x="8" y="70" width="150" height="56" rx="8" class="sk-box"/>
  <text x="83" y="94" text-anchor="middle" class="sk-label">호출 에이전트</text>
  <text x="83" y="112" text-anchor="middle" class="sk-sub">.NET 앱</text>
  <rect x="215" y="70" width="170" height="56" rx="8" class="sk-box-accent"/>
  <text x="300" y="94" text-anchor="middle" class="sk-label">검사</text>
  <text x="300" y="112" text-anchor="middle" class="sk-sub">https · allowedHosts</text>
  <rect x="440" y="70" width="150" height="56" rx="8" class="sk-box"/>
  <text x="515" y="94" text-anchor="middle" class="sk-label">원격 A2A 에이전트</text>
  <text x="515" y="112" text-anchor="middle" class="sk-sub">허용된 호스트</text>
  <rect x="215" y="180" width="170" height="52" rx="8" class="sk-box-muted"/>
  <text x="300" y="203" text-anchor="middle" class="sk-label">목록 밖 호스트</text>
  <text x="300" y="221" text-anchor="middle" class="sk-sub">연결하지 않음</text>
  <path d="M160,98 L212,98" class="sk-line" marker-end="url(#a2a-m1)"/>
  <path d="M387,98 L437,98" class="sk-line-accent" marker-end="url(#a2a-a1)"/>
  <path d="M300,128 L300,177" class="sk-line" marker-end="url(#a2a-m1)"/>
</svg>
<figcaption>카드가 어디를 가리키든, 앱 코드에 적어 둔 호스트가 아니면 연결 자체가 일어나지 않는다.</figcaption>
</figure>

## 왜 allowedHosts를 필수로 만들었나

원문의 설명은 이렇다. 에이전트 카드가 잘못 구성됐거나 변조되더라도, 요청이나 자격 증명이 엉뚱한 서버로 흘러가지 않게 하려는 것이다.

내가 이해한 위협 모델은 이렇다. 카드는 외부에서 받아 오는 데이터이고, 거기에 적힌 엔드포인트로 호출이 나간다. 카드의 주소를 그대로 믿으면 카드를 바꿔치기한 쪽이 호출 대상을 정하게 된다. 호출 때 인증 토큰이 함께 나간다면 토큰까지 따라간다. 신뢰의 기준을 "받아 온 데이터"에서 "내 앱 코드에 적은 목록"으로 옮긴 셈이다. 이런 방식은 서버 측 요청 위조(SSRF) 방어에서 흔히 쓰는 허용 목록과 같은 발상이다.

다만 이 목록이 모든 걸 막아 주지는 않는다. 허용된 호스트 자체가 침해되면 목록은 도움이 안 되고, 카드 내용이 거짓이어도 호스트만 맞으면 통과한다. 호스트 신뢰 문제는 남는다. 같은 맥락에서 패키지 자체가 오염되는 사고는 [Agent Framework PyPI 사고](/posts/agent-framework-pypi-credential-stealer-notice/) 글에서 정리한 적이 있다. 두 가지는 층이 다르다. 허용 목록은 "어디로 보내나"를, 패키지 검증은 "무엇을 설치하나"를 지킨다.

## 실무에서 달라지는 점

### 프리뷰 버전 코드를 가진 개발자: 업그레이드 시 컴파일 오류부터

프리뷰 패키지로 A2A 클라이언트를 만든 프로젝트는 RC로 올리는 순간 `GetAIAgentAsync`·`AsAIAgent` 호출부에서 `allowedHosts` 누락 오류가 날 것으로 예상한다. 올리기 전에 호출부가 몇 곳인지 검색해 두면 작업량을 가늠할 수 있다. 허용 목록은 설정 파일이나 환경 변수에서 읽게 하되, 사용자 입력이나 원격 카드 값에서 채우면 안 된다. 그러면 필수화한 의미가 사라진다.

### 사내망 http 에이전트를 쓰는 운영자: 옵션을 켜기 전에 TLS부터

개발·사내 환경에서 http로 띄운 에이전트는 `AllowAgentCardHostsInsecureHttp`를 켜야 연결된다. 옵션 이름이 "insecure"인 데는 이유가 있다. 사내망이어도 토큰이 평문으로 오가는 구간이 생기므로, 운영 환경에서는 사내 인증서로라도 https를 쓰고 이 옵션은 개발 환경에만 두는 쪽이 낫다. 옵션의 정확한 코드 형태는 원문에 없으니 Learn 문서를 확인한다.

### 에이전트를 서버로 공개하려는 팀: 호스팅 패키지는 아직 프리뷰

내 에이전트를 A2A로 노출하는 `Hosting.A2A` 계열은 프리뷰다. 클라이언트가 RC라고 해서 서버까지 운영 투입 기준을 통과한 것으로 보면 안 된다. 서버 쪽은 변경 가능성을 감안해 버전을 고정하고, 업데이트 시 변경 내역을 확인하는 절차를 두는 것을 권한다.

### 긴 작업을 맡기는 설계: 폴링을 전제로 타임아웃 정하기

`AllowBackgroundResponses`와 `ContinuationToken` 패턴은 오래 걸리는 작업을 요청-폴링으로 처리한다. 호출하는 앱이 폴링 주기, 최대 대기 시간, 중간에 앱이 재시작됐을 때 토큰을 어디에 보관할지를 정해야 한다. 상태를 어디에 둘지는 [Durable Task GA 글](/posts/agent-framework-durable-task-ga/)에서 다룬 고민과 이어진다.

### 교육할 때: "카드를 믿지 말고 목록을 믿는다"를 한 줄로

A2A를 강의에서 소개한다면 에이전트 카드의 구조만 설명하고 끝내기 쉽다. 이번 변경은 "외부에서 받은 메타데이터는 신뢰 경계 밖"이라는 원칙을 예제 코드의 필수 인자로 만들었다. 같은 원칙은 MCP 서버를 붙일 때도 적용된다. 연결 방식과 인증 선택은 [Copilot Studio MCP 서버 연결 가이드](/posts/copilot-studio-mcp-onboarding-wizard-guide/)에서 정리했다. 교육 자료에서는 `allowedHosts`를 일부러 빼 보고 오류를 확인하는 단계를 넣을 만하다.

## 아직 확인되지 않은 것

- GA 시점은 원문에 없다. "큰 변경은 예상하지 않는다"는 표현뿐이다.
- `AllowAgentCardHostsInsecureHttp`의 사용 코드는 원문에 나오지 않는다.
- 이 글의 업그레이드 영향은 원문의 breaking change 설명을 바탕으로 한 추정이며, 실제 프로젝트에서 빌드해 확인한 결과가 아니다.

## 참고

- 원문: [A2A Agent for .NET Reaches Release Candidate](https://devblogs.microsoft.com/agent-framework/a2a-agent-for-net-reaches-release-candidate/) (Microsoft Agent Framework 블로그, 2026-12-08)
- [Learn: Agent to Agent 제공자(C#)](https://learn.microsoft.com/en-us/agent-framework/agents/providers/agent-to-agent?pivots=programming-language-csharp)
- [Learn: A2A 호스팅](https://learn.microsoft.com/en-us/agent-framework/hosting/agent-to-agent)
- [A2A 샘플 저장소](https://github.com/microsoft/agent-framework/tree/main/dotnet/samples/02-agents/A2A)
- [NuGet: Microsoft.Agents.AI.A2A](https://www.nuget.org/packages/Microsoft.Agents.AI.A2A)
- [A2A 프로토콜](https://a2a-protocol.org/latest/)
