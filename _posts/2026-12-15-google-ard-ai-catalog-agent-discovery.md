---
title: "Google ARD·AI Catalog 공개 — 에이전트를 찾은 뒤 믿는 방법"
date: 2026-12-15 06:53:00 +0900
categories: [IT News]
tags: [ai-agent, mcp, security, governance]
description: Google이 MCP 서버·A2A 에이전트를 찾고 검증한 뒤 호출하는 개방형 디스커버리 스택 ARD와 AI Catalog를 소개했다. 구조와 운영자가 볼 점을 정리한다.
---

> 이 글은 Google Developers 블로그의 "Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog"(2026-12-14)를 읽고 정리·재구성한 것입니다. 글에 없는 해석은 따로 표시했습니다.
{: .prompt-info }

## 결론부터

Google은 에이전트가 MCP 서버나 다른 에이전트를 **찾는 단계(디스커버리)** 와 **믿는 단계(검증)** 를 하나의 개방형 스택으로 묶자고 제안했다. 이름은 AI Catalog와 ARD(Agentic Resource Discovery)다. 발표에서 상태가 명시된 것은 SAP Agent Gateway 통합 하나뿐이다. 이 통합은 "provisioned SAP products를 가진 고객에게 GA"라고 한다. ARD와 AI Catalog 자체에는 GA나 프리뷰 표기가 없다.

나는 이 글의 가치가 신제품보다 **"호출 전에 무엇을 확인해야 하는가"라는 체크리스트**에 있다고 본다. MCP 서버 URL을 설정 파일에 박아 두는 방식이 어디까지 버티는지 따져 보는 계기가 된다.

## 원문이 말하는 것

### 두 개의 명세

AI Catalog는 각 도메인이 `/.well-known/ai-catalog.json` 에 기계가 읽을 수 있는 목록을 공개하는 방식이다. ARD는 그 위에 얹힌다. `/.well-known/ard.json` 으로 검색용 매니페스트를 공개하고, 클라이언트는 ARD 파인더에 `POST /search` 를 보내 필요한 자원을 찾는다. 파인더끼리 서로 검색을 넘기는 연합(federated referral)도 지원한다고 한다.

### 찾는 대상 네 가지

색인 대상은 Agent Plugins, Agent Skills, MCP 서버·클라이언트, A2A 에이전트다. MCP는 서버 카드(MCP Server Card)로 설명되고, A2A는 Agent Card에 식별자와 서명된 신뢰 매니페스트가 묶인다. 식별자는 `urn:air:<publisher>:...` 형태다.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="에이전트가 필요를 말하면 ARD 파인더가 후보를 찾고, 검증 후 게이트웨이를 거쳐 호출하는 흐름">
  <defs>
    <marker id="ard-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="ard-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 찾기 → 믿기 → 부르기</text>
  <rect x="8" y="60" width="120" height="60" rx="8" class="sk-box"/>
  <text x="68" y="86" text-anchor="middle" class="sk-label">에이전트</text>
  <text x="68" y="104" text-anchor="middle" class="sk-sub">필요한 기능 질의</text>
  <rect x="168" y="60" width="130" height="60" rx="8" class="sk-box"/>
  <text x="233" y="86" text-anchor="middle" class="sk-label">ARD 파인더</text>
  <text x="233" y="104" text-anchor="middle" class="sk-mono">POST /search</text>
  <rect x="338" y="60" width="150" height="60" rx="8" class="sk-box-accent"/>
  <text x="413" y="86" text-anchor="middle" class="sk-label">신뢰 검증 4종</text>
  <text x="413" y="104" text-anchor="middle" class="sk-sub">신원·서명·인증·정책</text>
  <rect x="528" y="60" width="130" height="60" rx="8" class="sk-box"/>
  <text x="593" y="86" text-anchor="middle" class="sk-label">게이트웨이</text>
  <text x="593" y="104" text-anchor="middle" class="sk-sub">DLP·허용목록·감사</text>
  <path d="M130,90 L166,90" class="sk-line" marker-end="url(#ard-m1)"/>
  <path d="M300,90 L336,90" class="sk-line" marker-end="url(#ard-m1)"/>
  <path d="M490,90 L526,90" class="sk-line-accent" marker-end="url(#ard-a2)"/>
  <rect x="528" y="160" width="130" height="50" rx="8" class="sk-box-muted"/>
  <text x="593" y="182" text-anchor="middle" class="sk-label">MCP / A2A</text>
  <text x="593" y="198" text-anchor="middle" class="sk-sub">실제 호출 대상</text>
  <path d="M593,122 L593,158" class="sk-line" marker-end="url(#ard-m1)"/>
</svg>
<figcaption>찾는 일은 검색으로 끝나지 않고, 호출 직전의 검증과 게이트웨이까지 이어져야 한다는 구조다.</figcaption>
</figure>

### 호출 전에 확인할 네 가지

원문은 자율 에이전트가 외부 환불·배송 기능을 부르기 전에 플랫폼이 네 가지를 확인해야 한다고 쓴다.

- **신원과 네임스페이스 소유**

  발행자가 해당 URN 네임스페이스를 실제로 통제하는지 본다. DNS, SPIFFE/SPIRE, W3C DID, Agent Name Service 같은 수단이 언급된다.

- **암호학적 출처**

  항목이 `trustManifest`(RFC 8785 정규화와 분리 JWS 서명)로 봉인됐거나 OCI 아티팩트로 서명됐는지 본다.

- **메타데이터와 실행 인증의 분리**

  능력 카드는 공개로 읽게 하고, OAuth·mTLS·결제 토큰 같은 실행 인증은 호출 시점에 따로 요구한다.

- **엔터프라이즈 게이트웨이의 정책 집행**

  교차 도메인 질의와 외부 호출은 DLP, 속도 제한, 허용목록, 감사 로그를 거친다.

### 참여 업체와 공개 파인더

원문은 AWS, Microsoft·GitHub, Cisco, Snowflake, Hugging Face, GoDaddy 등이 참여한다고 적는다. GitHub는 GitHub Agent Finder를 냈고, GitHub Copilot과 VS Code는 Agent Plugins를 기본 지원한다고 한다. 이 내용은 모두 Google 글의 서술이며 제3자 검증은 없다. 연구 논문(SSRN)은 MIT Media Lab, Cisco Outshift, Google의 공동 작업이다.

## 내가 읽은 포인트

### 검색 결과는 신뢰가 아니다

원문 소제목이 "신뢰 없는 디스커버리는 공격 표면일 뿐"이라는 취지다. 디스커버리가 쉬워질수록 가짜 서버가 검색 결과에 섞여 들어올 여지도 커진다. 그래서 4가지 확인이 선택이 아니라 한 묶음으로 설계됐다.

### 다만 서명은 옵션이다

원문 예시에서 `trustManifest` 같은 서명 요소는 "optional"이다. 규격이 검증 수단을 제공한다고 해서 모든 항목이 서명돼 있다는 뜻은 아니다. 서명이 없는 항목을 어떻게 다룰지는 쓰는 쪽의 정책이다. 이 부분은 원문이 정하지 않았다.

### 이전 글과의 연결

[A2A Agent .NET 릴리스 후보](/posts/a2a-agent-dotnet-release-candidate-allowedhosts/) 글에서 다룬 `allowedHosts` 필수화는 "어디로 나갈 수 있는가"를 **클라이언트 쪽에서 제한**하는 장치였다. ARD는 같은 문제를 **발견과 신원 쪽에서** 다룬다. 두 장치는 서로 대체하지 않고 겹쳐 쓰는 층이라는 것이 내 해석이다. 에이전트가 늘어나는 환경의 거버넌스 문제는 [AI 플랫폼 글](/posts/ai-platform-agent-governance-2027/)에서도 다뤘다.

## 실무에서 달라지는 점

### 지금 당장 바꿀 것은 없다

ARD와 AI Catalog는 상태 표기가 없고 Internet-Draft 단계 항목도 섞여 있다. 운영 중인 Copilot Studio나 Foundry 에이전트 설정이 이 발표로 바뀌지는 않는다. 아직은 **방향을 읽는 자료**로 보는 편이 맞다.

### 에이전트 연결 목록부터 정리

MCP 서버 URL과 A2A Agent Card를 누가 어디에 등록했는지 한 장으로 정리해 둘 시점이다. 나중에 디스커버리 계층이 들어오더라도 "무엇을 허용하고 있는가"를 모르면 정책을 세울 수 없다. 조직 내부 서버 목록을 우선 관리 대상으로 잡는다.

### 외부 서버를 붙일 때의 확인 항목으로 쓰기

신원, 서명, 실행 인증, 게이트웨이 경유 네 가지는 지금도 도입 심사 질문으로 쓸 수 있다. 예컨대 외부 MCP 서버를 추가하려는 요청이 오면, 발행자 도메인 소유 확인과 호출 인증 방식, 아웃바운드 허용목록 등록 여부를 먼저 묻는 식이다.

### 공개 파인더의 결과를 그대로 신뢰하지 않기

원문은 GitHub Agent Finder, Hugging Face, Cisco 등의 공개 파인더 엔드포인트를 나열한다. 이들은 편리하지만 업타임이나 SLA 언급은 없다. 사내 에이전트가 공개 파인더를 쓰게 한다면 사내 게이트웨이를 거치게 하고, 결과를 자동 호출로 연결하지 않는 쪽이 안전하다고 본다. 이 판단은 내 의견이다.

### 교육할 때 강조할 점

수강생에게는 "MCP로 연결하면 끝"이 아니라 **연결 이후의 신뢰 문제**가 남는다고 알려 주는 게 좋다. 도구 설명 자체가 모델의 입력이 되는 만큼, 어디서 온 설명인지가 보안 문제와 이어진다는 흐름으로 설명하면 이해가 빠르다.

## 한계

- 수치로 검증된 성과는 원문에 거의 없다. 채택 규모나 벤치마크는 제시되지 않았다.
- 참여 업체의 지원 범위는 Google 글의 서술이다. 각 사 공식 발표와 맞춰 봐야 한다.
- 나는 논문과 개별 파인더 엔드포인트를 직접 열어 보지 않았다.

## 참고

- [Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog — Google Developers Blog (2026-12-14)](https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/)
- [A2A Agent .NET 릴리스 후보 — allowedHosts 필수화가 깨뜨리는 것](/posts/a2a-agent-dotnet-release-candidate-allowedhosts/)
- [에이전트는 늘어나는데 관리는 비어 있다](/posts/ai-platform-agent-governance-2027/)
