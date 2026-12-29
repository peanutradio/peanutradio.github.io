---
title: "Copilot Studio 사용자 인증 고르기 — Microsoft 인증 vs 수동 설정"
date: 2026-12-16 06:53:00 +0900
categories: [Copilot Studio]
tags: [copilot-studio, identity, security, governance]
description: Copilot Studio 에이전트의 인증 3종(없음·Microsoft·수동)을 고르는 기준과 설정 순서, 게시 후 막히는 지점을 공식 문서 기준으로 정리했다.
---

> 이 글은 Microsoft Learn의 "Configure user authentication in Copilot Studio"(2026-10-22 갱신본)를 읽고 정리·재구성한 것이다. 메뉴 이름과 설정값은 해당 문서에서 확인된 것만 적었고, 직접 실행한 기록은 아니다.
{: .prompt-info }

## 결론 3줄

- Teams·SharePoint·Power Apps·Microsoft Copilot에만 배포한다면 **Authenticate with Microsoft** 하나로 끝난다. 별도 앱 등록이 필요 없다.
- 토큰(`User.AccessToken`)을 써야 하거나, 웹 같은 다른 채널에 인증을 걸어야 하면 **Authenticate manually**를 고른다.
- **No authentication**은 링크를 아는 사람 누구나 대화할 수 있다는 뜻이다. 사내용 에이전트에는 기본값으로 두지 않는 편이 안전하다.

앞서 [게시·채널 연결 순서](/posts/copilot-studio-publish-channels-guide/)를 다뤘는데, 거기서 막히는 원인 상당수가 인증 설정이다. 이번 글은 그 앞 단계인 "누가 들어올 수 있게 할 것인가"만 따로 정리한다.

## 단계별 순서 (문서 기준)

### 1. 인증 메뉴로 이동

에이전트를 열고 **Settings → Security → Authentication**으로 간다. 세 가지 옵션이 보이고, 하나를 골라 설정한 뒤 **Save**를 누른다.

### 2. 옵션 선택

- **No authentication**: 로그인 없이 공개 정보만 다루는 에이전트용이다.
- **Authenticate with Microsoft**: Teams, SharePoint, Power Apps, Microsoft Copilot에 Entra ID 인증이 자동으로 설정된다. Teams에서는 확장 스코프가 필요하지 않으면 로그인 프롬프트도 뜨지 않는다.
- **Authenticate manually**: Entra ID V2(연합 자격 증명·인증서·클라이언트 비밀), Entra ID, Generic OAuth 2 중에서 서비스 공급자를 고른다.

### 3. 수동 인증이라면 공급자 필드 채우기

문서에 나온 주요 필드는 Client ID, Client secret(인증서 방식이면 Client Certificate KeyVault URL), Tenant ID, Authorization URL template, Token URL template, Refresh URL template, Scopes, Scope list delimiter 등이다. 어떤 필드가 보이는지는 서비스 공급자에 따라 달라진다. SSO를 쓸 때만 **Token exchange URL**이 필수다.

> Scopes에는 꼭 필요한 것만 넣는다. 문서도 최소 권한 원칙을 따르라고 안내한다. 스코프에 공백이 필요한 공급자라면 구분자 필드에 쉼표(`,`)를 넣고 Scopes 필드에 공백을 쓴다. 구분자 필드 자체에는 공백을 넣을 수 없다.
{: .prompt-tip }

### 4. Require users to sign in 결정

수동 인증에서는 **Require users to sign in** 스위치가 생긴다. 끄면 로그인이 필요한 토픽을 만날 때까지 로그인을 요구하지 않는다. 켜면 "Require users to sign in"이라는 읽기 전용 시스템 토픽이 만들어지고, 로그인에 실패하면 **Escalate** 시스템 토픽으로 넘어간다.

### 5. 저장 후 반드시 게시

문서가 강조하는 부분이다. 인증 설정 변경은 **에이전트를 게시해야** 적용된다. 저장만 하고 끝내면 운영 중인 에이전트는 이전 설정 그대로다.

<figure class="sketch">
<svg viewBox="0 0 720 300" role="img" aria-label="인증 방식을 고르는 판단 흐름도. 배포 채널과 토큰 필요 여부에 따라 세 옵션 중 하나로 이어진다">
  <defs>
    <marker id="auth-m1" viewBox="0 0 10 10" refX="9" refY="5"
            markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 인증 방식 고르는 흐름</text>
  <rect x="8" y="50" width="190" height="56" rx="8" class="sk-box"/>
  <text x="103" y="75" text-anchor="middle" class="sk-label">공개 정보만 다루나?</text>
  <text x="103" y="94" text-anchor="middle" class="sk-sub">조직 사용자 통제 불필요</text>
  <rect x="520" y="50" width="190" height="56" rx="8" class="sk-box-muted"/>
  <text x="615" y="75" text-anchor="middle" class="sk-label">No authentication</text>
  <text x="615" y="94" text-anchor="middle" class="sk-sub">링크 있으면 누구나 대화</text>
  <path d="M200,78 L518,78" class="sk-line" marker-end="url(#auth-m1)"/>
  <text x="360" y="70" text-anchor="middle" class="sk-sub">예</text>
  <rect x="8" y="150" width="190" height="56" rx="8" class="sk-box"/>
  <text x="103" y="175" text-anchor="middle" class="sk-label">토큰·타 채널 필요?</text>
  <text x="103" y="194" text-anchor="middle" class="sk-sub">User.AccessToken, 웹 등</text>
  <path d="M103,108 L103,148" class="sk-line" marker-end="url(#auth-m1)"/>
  <text x="115" y="132" class="sk-sub">아니오</text>
  <rect x="520" y="150" width="190" height="56" rx="8" class="sk-box-accent"/>
  <text x="615" y="175" text-anchor="middle" class="sk-label">Authenticate manually</text>
  <text x="615" y="194" text-anchor="middle" class="sk-sub">공급자·스코프 직접 설정</text>
  <path d="M200,178 L518,178" class="sk-line-accent" marker-end="url(#auth-m1)"/>
  <text x="360" y="170" text-anchor="middle" class="sk-sub">예</text>
  <rect x="8" y="240" width="190" height="50" rx="8" class="sk-box-accent"/>
  <text x="103" y="261" text-anchor="middle" class="sk-label">Authenticate with Microsoft</text>
  <text x="103" y="278" text-anchor="middle" class="sk-sub">Teams·SharePoint 등 자동</text>
  <path d="M103,208 L103,238" class="sk-line-accent" marker-end="url(#auth-m1)"/>
  <text x="115" y="228" class="sk-sub">아니오</text>
</svg>
<figcaption>채널이 Microsoft 365 안에 머물고 토큰이 필요 없다면 가장 단순한 옵션이 정답이다.</figcaption>
</figure>

## 비교표

| 항목 | No authentication | Authenticate with Microsoft | Authenticate manually |
|---|---|---|---|
| 로그인 | 없음 | Entra ID 자동 | 공급자 직접 설정 |
| 접근 가능한 정보 | 공개 정보만 | 로그인 사용자 기준 | 로그인 사용자 기준 |
| `User.AccessToken` | 없음 | 사용 불가 | 사용 가능 |
| `User.IsLoggedIn` | 없음 | 웹 앱 플랜만 사용 가능, Teams 플랜은 불가 | 사용 가능 |
| 조직 사용자 통제(공유) | 불가, 링크만 있으면 대화 | 공유로 통제 가능 | Entra ID는 가능, Generic OAuth 2는 불가 |
| Teams + Microsoft 365 채널 | 비권장 | **권장(문서 지침)** | 별도 SSO 요건 확인 |
| 별도 앱 등록 | 불필요 | 불필요 | 필요(공급자 쪽 등록) |
| 사용 불가 조건 | 데이터 정책이 인증을 요구할 때 | Dynamics 365 Customer Service 연동 에이전트 | 관리자 컨트롤로 잠길 수 있음 |

## 실무에서 달라지는 점

### Teams용이면 앱 등록부터 하지 않는다

사내 Teams 에이전트라면 수동 인증으로 시작할 이유가 거의 없다. 문서가 내장 **Teams + Microsoft 365** 채널에는 Microsoft 인증을 쓰라고 명시한다. 앱 등록과 비밀 관리 부담을 지는 쪽은 토큰이 꼭 필요할 때뿐이다.

### 데이터 정책을 먼저 확인한다

Power Platform 관리 센터의 데이터 정책이 인증을 요구하면 **No authentication**은 선택 자체가 막히고, **Require users to sign in**도 끌 수 없다. 테넌트 관리자는 이 정책을 걸어 두었는지 알려 주고, 에이전트 제작자는 옵션이 회색이면 설정 오류가 아니라 정책 때문이라고 먼저 의심하면 된다.

### 인증을 바꾸면 토픽을 점검한다

수동에서 Microsoft 인증으로 바꾸면 `User.AccessToken` 참조가 **Unknown** 변수가 된다. Teams에서는 `User.IsLoggedIn`도 마찬가지다. 게시 전에 Topics 페이지에서 오류를 먼저 정리하는 순서가 필요하다. 교육할 때는 "옵션을 바꾸는 순간 토픽도 같이 손봐야 한다"는 점을 별도로 짚어 두는 편이 좋다.

### 도구 인증과 에이전트 인증은 연결돼 있다

사용자 자격 증명을 요구하도록 설정한 도구가 있으면 에이전트 수준 인증을 끄지 말라는 경고가 문서에 있다. 끄면 그 도구가 동작하지 않는다. 앞서 정리한 [MCP 서버 연결 글](/posts/copilot-studio-mcp-onboarding-wizard-guide/)처럼 도구를 붙인 에이전트라면 이 항목을 점검표에 넣어야 한다.

### 공유 설정만으로 통제된다고 믿지 않는다

공급자가 Generic OAuth 2이면 로그인한 사용자는 누구나 대화할 수 있고, 특정 조직 사용자만 공유로 제한할 수 없다. Share 화면에 "누구나 대화할 수 있다"는 안내가 뜨면 그 의미다. 접근 대상을 좁혀야 하는 업무용이라면 Entra ID 공급자를 선택하는 쪽이 문서 기준으로 맞다.

## 자주 막히는 지점

### 설정을 바꿨는데 반영이 안 된다

인증 설정은 게시한 뒤에 적용된다. Save만 눌렀다면 이전 설정이 그대로다. 인증을 바꿀 때는 변경 작업과 게시를 한 묶음으로 계획한다.

### Teams 게시가 막힌다

내장 Teams + Microsoft 365 채널에서 인증 설정이 채널을 막으면 에이전트 상태 문서의 **Blocked status** 항목을 확인하라고 문서가 안내한다. 이 채널에는 **Authenticate with Microsoft**가 전제라는 점을 먼저 본다.

### 변수가 Unknown으로 바뀐다

인증 옵션을 바꾸거나 끄면 인증 변수를 쓰던 토픽에 오류가 생긴다. 게시 전에 Topics 페이지에서 해당 변수를 수정해야 한다.

### 수동 인증 값이 어디서 오는지 모르겠다

Client ID와 비밀, Tenant ID는 공급자 쪽 앱 등록에서 가져온다. 다만 이 문서에는 앱 등록 절차, 리디렉션 URL 값, 필요한 API 권한이 없다. 해당 내용은 문서 안의 Entra ID 구성 링크(`configuration-authentication-azure-ad`)에서 따로 확인해야 한다.

### Power BI에 넣으려 한다

Microsoft 인증(Entra ID)을 쓰는 에이전트는 iframe 기반 시각적 개체로 Power BI 보고서에 포함할 수 없다고 문서에 적혀 있다. 보고서 임베딩이 계획에 있으면 설계 단계에서 걸러야 한다.

## 도입 전 점검표

- 배포 채널이 Microsoft 365 안에만 있는가
- `User.AccessToken`이 필요한 토픽이나 도구가 있는가
- 접근 대상을 공유로 제한해야 하는가
- 테넌트에 데이터 정책(인증 요구)이 걸려 있는가
- 인증 변경 후 게시 일정과 토픽 점검 담당이 정해져 있는가

## 참고

- [Configure user authentication in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configuration-end-user-authentication)
- [Configure authentication for Microsoft Entra ID](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configuration-authentication-azure-ad)
- [Configure SSO with Microsoft Entra ID for agents in Teams](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-sso-teams)
- [Configure data policies for agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention)
- [Agent status — Blocked status](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-agent-status#blocked-status)
