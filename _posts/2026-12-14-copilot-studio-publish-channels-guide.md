---
title: "Copilot Studio 에이전트 게시·채널 연결 — 순서와 인증, 막히는 곳"
date: 2026-12-14 06:53:00 +0900
categories: [Copilot Studio]
tags: [copilot-studio, identity, governance]
description: Copilot Studio 에이전트를 게시하고 채널을 붙이는 문서 기준 순서, 인증 옵션 고르는 기준, 채널별 표현 차이와 자주 막히는 지점을 정리한다.
---

> 이 글은 Microsoft Learn "Key concepts - Publish and deploy your agent"(최종 업데이트 2026-10-16 표기) 문서를 읽고 정리·재구성한 것이다. 메뉴 경로와 설정 이름은 해당 문서에서 확인된 것만 적었다.
{: .prompt-info }

## 결론 3줄

- 채널은 **한 번 게시한 뒤에** 붙인다. 게시는 에이전트에 연결된 모든 채널에 한꺼번에 적용된다.
- 인증은 기본값(**Authenticate with Microsoft**)이 Teams·Power Apps·Microsoft Copilot에 맞춰져 있다. 그 밖의 채널에서 인증이 필요하면 **Authenticate manually**를 고르고, **No authentication**은 사용자 자격으로 도구를 쓰는 에이전트에는 맞지 않는다.
- 게시 직후 "안 바뀐다"는 문의는 대부분 **세션이 아직 끝나지 않아서**다. 새 세션을 시작해야 최신 내용이 반영된다.

## 전체 흐름

<figure class="sketch">
<svg viewBox="0 0 720 200" role="img" aria-label="인증 설정, 게시, 채널 추가, 테스트의 네 단계 흐름">
  <defs>
    <marker id="pc-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 게시와 채널 연결의 순서</text>
  <rect x="8" y="50" width="150" height="70" rx="8" class="sk-box"/>
  <text x="83" y="80" text-anchor="middle" class="sk-label">1. 인증 선택</text>
  <text x="83" y="100" text-anchor="middle" class="sk-sub">기본: Microsoft</text>
  <rect x="190" y="50" width="150" height="70" rx="8" class="sk-box-accent"/>
  <text x="265" y="80" text-anchor="middle" class="sk-label">2. 게시</text>
  <text x="265" y="100" text-anchor="middle" class="sk-sub">Publish 두 번</text>
  <rect x="372" y="50" width="150" height="70" rx="8" class="sk-box"/>
  <text x="447" y="80" text-anchor="middle" class="sk-label">3. 채널 추가</text>
  <text x="447" y="100" text-anchor="middle" class="sk-sub">상단 메뉴 Channels</text>
  <rect x="554" y="50" width="150" height="70" rx="8" class="sk-box"/>
  <text x="629" y="80" text-anchor="middle" class="sk-label">4. 테스트</text>
  <text x="629" y="100" text-anchor="middle" class="sk-sub">게시 후 확인</text>
  <path d="M160,85 L188,85" class="sk-line" marker-end="url(#pc-m1)"/>
  <path d="M342,85 L370,85" class="sk-line" marker-end="url(#pc-m1)"/>
  <path d="M524,85 L552,85" class="sk-line" marker-end="url(#pc-m1)"/>
  <text x="8" y="170" class="sk-sub">채널이 회색이면: 데이터 정책 또는 인증 구성에 막힌 것</text>
</svg>
<figcaption>채널 연결은 게시가 먼저이고, 막힌 채널은 정책이나 인증 구성에서 이유를 찾는다.</figcaption>
</figure>

## 단계별 순서 (문서 기준)

### 1. 인증 옵션 정하기

에이전트는 기본적으로 **Authenticate with Microsoft**가 켜져 있다. 이 옵션이면 Teams, Power Apps, Microsoft Copilot에서 수동 설정 없이 Microsoft Entra ID 인증을 쓴다. 다른 채널을 쓰면서도 인증을 유지해야 한다면 **Authenticate manually**를 쓴다.

**No authentication**은 링크를 가진 누구나 대화할 수 있게 한다. 문서는 사내용이나 특정 사용자용이라면 인증을 적용하고 보안·거버넌스 통제를 함께 두라고 경고한다. 또 이 옵션에서는 사용자 자격으로 동작하는 도구를 쓸 수 없다. 인증 방식 자체의 선택 기준은 [Copilot Studio 사용자 인증 3종 정리](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configuration-end-user-authentication) 문서를 따로 보는 편이 좋다.

### 2. 게시하기

1. 에이전트를 편집 중인 상태에서 **Publish**를 선택한다.
2. 다시 **Publish**를 선택해 확인한다. 몇 분이 걸릴 수 있다.

게시하지 않은 변경은 사용자에게 가지 않는다.

### 3. 채널 추가하기

1. 에이전트를 한 번 이상 게시한다.
2. 상단 메뉴에서 **Channels**를 선택한다.
3. 목록에서 원하는 채널을 선택하고, 채널별 설정 문서를 따른다.

문서가 나열하는 채널은 Teams와 Microsoft Copilot, SharePoint, WhatsApp, Demo Website, Custom Website, Mobile App, Facebook, 그리고 Azure Bot Service 채널(Cortana, Slack, Telegram, Twilio, Line, Kik, GroupMe, Direct Line Speech, Email)이다. 채널별 인증 요구사항은 이 문서에 없으므로, 각 채널의 개별 설정 문서에서 확인해야 한다.

### 4. 테스트하기

- 게시 후 **Open the agent in Teams**로 본인 Teams에 설치해 확인한다. 이후 **Publish** 페이지의 **Make the agent available to others**로 공유한다.
- **No authentication** 또는 **Authenticate manually**일 때는 **Demo website** 링크로 미리 만든 웹사이트를 열 수 있다. 이 사이트는 팀·이해관계자 시연용이고 프로덕션 용도가 아니므로 고객에게 공유하지 않는다.
- **Test agent** 패널은 빌드 중 오류를 찾는 용도다.
- 설정이 끝나기 전에 Teams나 Microsoft Copilot에 넓게 배포하지 않는다.

### 5. 변경이 반영되는 시점 알기

최신 게시 내용은 새 세션이 시작되어야 보인다. 대부분의 채널은 비활동 30분 후 세션이 끝난다. Teams와 Omnichannel for Customer Service처럼 대화가 이어지는 채널에서는 현재 세션에서 `start over`를 입력해 초기화한다. 그렇지 않으면 게시 후 최대 1시간 정도 걸릴 수 있다고 문서는 안내한다.

## 인증 옵션 판단표

| 옵션 | 문서상 특징 | 맞는 경우 | 주의 |
|---|---|---|---|
| Authenticate with Microsoft | 기본값. Teams·Power Apps·Microsoft Copilot에서 Entra ID 인증 자동 사용 | 사내 직원 대상 | 다른 채널은 별도 구성이 필요하다 |
| Authenticate manually | 다른 채널에서도 인증을 요구 | 웹·기타 채널에서 로그인이 필요한 경우 | 채널별 설정 문서 확인 |
| No authentication | 링크가 있으면 누구나 대화 | 공개 안내용 | 사용자 자격 도구 사용 불가, 보안 경고 |

## 채널별 표현 차이 (문서의 비교표 일부)

| 경험 | Website | Teams·Microsoft Copilot | Facebook |
|---|---|---|---|
| 고객 만족도 설문 | Adaptive card | 텍스트만 | 텍스트만 |
| 선택지 버튼 | 지원 | 최대 6개(hero card) | 최대 13개 |
| Markdown | 지원 | 부분 지원 | 부분 지원 |
| 환영 메시지 | 지원 | 지원 | 미지원 |

같은 에이전트라도 채널에 따라 표현이 달라진다. 선택지를 7개 이상 만든 토픽은 Teams에서 6개까지만 보일 수 있으므로 채널을 정한 뒤 토픽 설계를 맞춘다.

## 자주 막히는 지점

### 채널이 회색으로 비활성화되어 있다

문서에 따르면 데이터 정책이나 인증 구성에 막힌 채널은 선택할 수 없다. 채널 옆 정보 아이콘에서 이유를 볼 수 있고, 다른 채널을 쓰거나 구성을 바꾸거나 관리자에게 문의한다. 관리자는 Power Platform 관리 센터의 **Agent access channels**로 채널을 제어할 수 있다. 이 기능은 연결된 문서 제목에 프리뷰로 표시되어 있으므로 화면이 바뀔 수 있다.

### 게시했는데 예전 답변이 나온다

세션이 이어지고 있어서다. 위 5번처럼 새 세션을 시작하거나 Teams에서 `start over`를 입력해 본다. 그래도 안 되면 최대 1시간을 기다려 본다.

### 첨부 파일을 올리면 텍스트만 처리한다고 답한다

문서의 알려진 제한이다. 사용자가 첨부를 보내거나 올릴 수 없고, 시도하면 에이전트가 텍스트만 처리한다고 답한다. Direct Line API나 Teams처럼 채널이 첨부를 지원해도 마찬가지다. 첨부를 처리하는 Azure Bot Service 스킬로 메시지를 보내는 경우에는 지원될 수 있다.

### 게시 오류가 난다

문서가 제시하는 순서는 세 가지다. 에이전트 설정, 인증 옵션, 채널 구성이 맞는지 확인하고, 토픽·플로우·커넥터·데이터 원본 같은 의존 요소가 준비되어 있는지 본 뒤, **Publish** 페이지의 게시 상태에서 오류 코드와 메시지를 읽는다.

### Teams에서 만족도 설문이 카드가 아니다

Teams의 고객 만족도 설문은 Adaptive card가 아니라 텍스트다. 웹에서 본 화면을 기준으로 Teams 시나리오를 약속하지 않는다.

## 도입 전 확인할 것

- 사내용 에이전트인데 No authentication으로 게시한 상태는 아닌가
- 사용자 자격으로 도구를 쓰는 에이전트에 인증을 건너뛰지 않았는가
- 대상 채널의 선택지 개수·Markdown·설문 표현이 설계와 맞는가
- 첨부 파일 처리가 필요한 시나리오를 텍스트 전용 한계와 대조했는가
- 데이터 정책과 Agent access channels 때문에 막히는 채널이 있는가

외부 도구를 연결하는 에이전트라면 [MCP 서버 연결 방식과 인증 고르는 법](/posts/copilot-studio-mcp-onboarding-wizard-guide/)도 함께 보면 좋다.

## 참고

- Microsoft Learn, Key concepts - Publish and deploy your agent: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-fundamentals-publish-channels>
- Microsoft Learn, 사용자 인증 구성: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/configuration-end-user-authentication>
- 이 블로그, [Copilot Studio에 MCP 서버 붙이기](/posts/copilot-studio-mcp-onboarding-wizard-guide/)
