---
title: "Teams HTML 위젯 퍼블릭 프리뷰 — 에이전트 답변이 UI가 된다"
date: 2026-12-05 06:53:00 +0900
categories: [IT News]
tags: [ai-agent, mcp, microsoft-365, security]
description: Teams가 에이전트 답변을 HTML 위젯으로 그리는 기능을 퍼블릭 프리뷰로 열었다. MCP Apps 표준 기반이고, 보안 정책 선언이 핵심이다.
---

> 이 글은 Microsoft 365 Developer Blog의 "HTML widgets in Teams: give your agent a canvas, not just a reply"(2026-12-03, Luyao Wang)를 읽고 정리·재구성한 것입니다. 직접 실행해 본 기록이 아니라 발표 내용을 해석한 글입니다.
{: .prompt-info }

## 결론부터

Teams 에이전트가 텍스트나 Adaptive Card 대신 HTML·CSS·JavaScript로 만든 화면을 대화창 안에 직접 띄울 수 있게 됐습니다. 상태는 **퍼블릭 프리뷰**이고 GA 일정은 원문에 없습니다. 눈여겨볼 점은 두 가지입니다. 하나는 이 위젯이 독자 규격이 아니라 **MCP Apps 표준** 위에 올라갔다는 것이고, 다른 하나는 기본값이 "아무것도 외부에서 불러오지 않음"이라는 것입니다. 에이전트를 만드는 쪽에서는 UI 설계보다 **허용할 도메인 목록을 정하는 일**이 먼저 생깁니다.

## 무엇이 발표됐나

원문 기준으로 정리하면 이렇습니다.

- Teams 에이전트의 응답 형식은 기존 텍스트, Markdown, Adaptive Card에 더해 HTML 위젯이 추가됩니다.
- 위젯은 sandboxed frame에서 렌더링되고, 각 위젯은 자기 도메인에서 격리되어 돌아갑니다.
- 위젯이 Teams에 요청할 수 있는 동작은 다섯 가지입니다. 도구 호출(Call a tool), 메시지 전송(Send a message), 모델 컨텍스트 갱신(Update model context), 표시 모드 변경(Change display mode), 링크 열기(Open a link)입니다.
- 에이전트는 확장 Markdown 메시지 안에 `html-widget`으로 표시한 펜스 코드 블록을 넣어 위젯을 보냅니다. 블록 안은 JSON이고, 필수 필드는 `type`, `name`, `domain`, `html` 네 개입니다.
- 외부 리소스는 `securityPolicy`에서 `resourceDomains`(스크립트·스타일·이미지·글꼴)와 `connectDomains`(네트워크 호출)로 선언한 origin만 허용되고, 나머지는 차단됩니다.
- 다른 호스트용으로 만든 MCP App의 UI는 수정 없이 Teams에서 동작한다고 합니다.

원문의 데모는 공급망 상황판입니다. 제품 출시를 앞두고 지도에서 위험 지점을 보고, 재고 표를 필터링하고, 슬라이더로 재고 이동 시나리오를 돌린 뒤 한 번에 반영하는 흐름입니다. 위젯이 도구를 호출해 제자리에서 갱신되기 때문에 새 메시지가 쌓이지 않는다는 점이 강조됩니다.

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="Teams 대화 안의 HTML 위젯이 에이전트 도구와 외부 도메인과 연결되는 구조">
  <defs>
    <marker id="hw-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="hw-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 위젯은 샌드박스 안에서 Teams를 통해서만 움직인다</text>
  <rect x="8" y="50" width="190" height="90" rx="8" class="sk-box"/>
  <text x="103" y="82" text-anchor="middle" class="sk-label">에이전트</text>
  <text x="103" y="102" text-anchor="middle" class="sk-sub">html-widget 블록을 보냄</text>
  <text x="103" y="120" text-anchor="middle" class="sk-sub">도구 호출을 처리</text>
  <rect x="265" y="50" width="190" height="90" rx="8" class="sk-box-accent"/>
  <text x="360" y="82" text-anchor="middle" class="sk-label">Teams 위젯 프레임</text>
  <text x="360" y="102" text-anchor="middle" class="sk-sub">sandbox · 전용 도메인</text>
  <text x="360" y="120" text-anchor="middle" class="sk-mono">type / name / domain / html</text>
  <rect x="522" y="50" width="190" height="90" rx="8" class="sk-box-muted"/>
  <text x="617" y="82" text-anchor="middle" class="sk-label">외부 origin</text>
  <text x="617" y="102" text-anchor="middle" class="sk-sub">선언한 곳만 허용</text>
  <text x="617" y="120" text-anchor="middle" class="sk-mono">securityPolicy</text>
  <path d="M200,95 L262,95" class="sk-line" marker-end="url(#hw-m1)"/>
  <path d="M457,95 L519,95" class="sk-line-accent" marker-end="url(#hw-a2)"/>
  <text x="360" y="190" text-anchor="middle" class="sk-sub">위젯이 요청할 수 있는 것: 도구 호출 · 메시지 전송 · 컨텍스트 갱신 · 표시 모드 · 링크 열기</text>
  <text x="360" y="212" text-anchor="middle" class="sk-sub">선언하지 않은 origin은 차단</text>
</svg>
<figcaption>위젯의 자유도는 다섯 가지 요청과 선언한 도메인 목록 안에서만 열려 있다.</figcaption>
</figure>

## 내가 읽은 의미

### Adaptive Card의 빈자리를 채운다

Adaptive Card는 안전하지만 표현이 정해져 있습니다. 지도, 슬라이더, 실시간 갱신 표처럼 상호작용이 필요한 화면은 카드로 만들기 어려웠습니다. 위젯은 그 간극을 HTML로 메웁니다. 다만 카드가 사라진다는 뜻은 아닙니다. 원문도 위젯과 Markdown을 함께 쓰는 구성을 전제로 하고, 에이전트 텍스트가 위젯의 맥락을 잡아 주라고 권합니다. 단순 확인·승인은 지금처럼 카드가 더 가볍고, 데이터를 만지작거리는 작업에만 위젯이 맞다고 봅니다.

### MCP Apps 표준이라는 선택

기존에 다른 호스트용으로 만든 MCP App UI를 그대로 가져올 수 있다는 점이 실무에서 가장 크게 작용할 것 같습니다. MCP 서버 한 벌에 UI까지 얹어 두면 호스트마다 화면을 다시 만들 필요가 줄어듭니다. MCP 자체의 개념은 [MCP와 API](/posts/mcp-vs-api/)에서, Copilot Studio에 MCP 서버를 연결하는 방식은 [Copilot Studio에 MCP 서버 붙이기](/posts/copilot-studio-mcp-onboarding-wizard-guide/)에서 정리했습니다. 이번 발표는 그 연결 위에 "화면"이 올라가는 변화로 읽힙니다.

### 보안 모델은 가져가되 빈칸을 확인해야 한다

원문에는 `securityPolicy` JSON 예시와 도메인 값 예시가 없습니다. 이 필드가 페이로드 어디에 놓이는지도 해당 글만으로는 알 수 없습니다. 지원 클라이언트 목록, 크기·횟수 제한도 적혀 있지 않습니다. 저는 이 부분을 Learn 문서(send-html-widgets, serve-html-widgets)와 샘플 저장소에서 확인해야 할 항목으로 남겨 둡니다.

## 실무에서 달라지는 점

### 에이전트 개발자: 허용 도메인 목록을 설계 항목으로 올린다

위젯에서 지도 타일, 차트 라이브러리, 글꼴을 쓰려면 `resourceDomains`에, API를 부르려면 `connectDomains`에 origin을 적어야 합니다. CDN을 마음대로 섞어 쓰던 습관이 있으면 막힙니다. 설계 단계에서 "어떤 origin이 필요한가"를 목록으로 먼저 뽑아 두는 편이 낫습니다.

### M365·Teams 관리자: 프리뷰 단계의 사용 범위를 확인한다

원문은 지원 클라이언트와 테넌트 관리 설정을 다루지 않습니다. 조직에서 프리뷰 기능을 어떻게 제한하는지는 별도 정책이므로, 파일럿 대상 에이전트와 사용자 범위를 먼저 정하고 시작하는 것이 안전합니다. 운영 에이전트에 바로 붙이는 것은 권하지 않습니다.

### 보안 담당자: 위젯 안의 동작이 에이전트로 되돌아온다는 점을 본다

위젯의 도구 호출은 원래 MCP 서버로 전달되고, 사용자의 동작은 에이전트의 다음 턴 컨텍스트가 됩니다. 원문도 데이터 변경이나 워크플로 시작 같은 민감한 동작은 확인 절차를 두라고 권합니다. 버튼 한 번이 쓰기 작업으로 이어지는 화면이라면 승인 단계를 별도로 넣어야 합니다.

### 설계자: 두 가지 레이아웃을 모두 시험한다

원문은 메시지 말풍선 안과 채팅 캔버스(컴팩트 모드·모바일)를 모두 테스트하라고 합니다. 데스크톱에서만 확인하고 넘기면 모바일에서 깨질 수 있다는 뜻입니다.

### IT 강사: "텍스트 → 카드 → 위젯" 순서로 가르친다

에이전트 응답 형식이 세 단계로 늘었기 때문에, 교육에서는 어떤 상황에 어떤 형식을 쓸지 기준을 같이 보여 주는 편이 이해가 빠릅니다. 위젯은 퍼블릭 프리뷰이므로 "아직 정식 기능이 아니다"를 분명히 말해야 합니다.

## 정리

화면을 에이전트가 직접 그리게 된다는 점은 반갑지만, 지금은 프리뷰이고 원문에 비어 있는 부분이 분명합니다. 이 소식은 "곧 쓸 수 있다"보다 "표준 위에서 UI를 어디까지 열어 줄지 미리 정해 둘 때"로 읽는 것이 맞아 보입니다.

## 참고

- 원문: [HTML widgets in Teams: give your agent a canvas, not just a reply](https://devblogs.microsoft.com/microsoft365dev/html-widgets-in-teams-give-your-agent-a-canvas-not-just-a-reply/)
- [Send HTML widgets (Microsoft Learn)](https://learn.microsoft.com/en-us/microsoftteams/platform/html-widgets/send-html-widgets)
- [Serve MCP-generated HTML widgets (Microsoft Learn)](https://learn.microsoft.com/en-us/microsoftteams/platform/html-widgets/serve-html-widgets)
- [샘플: microsoft/teams.ts html-widgets](https://github.com/microsoft/teams.ts/tree/main/examples/html-widgets)
- [New capabilities for building digital teammates in Microsoft Teams](https://devblogs.microsoft.com/microsoft365dev/new-capabilities-for-building-digital-teammates-in-microsoft-teams/)
