---
title: "Copilot 커넥터 17종 추가 — Azure DevOps 연결 전 볼 것"
date: 2026-12-04 06:51:00 +0900
categories: [IT News]
tags: [copilot, mcp, github, devops]
description: GitHub Copilot에 Azure DevOps·Trello·Cypress 등 17개 서비스가 검증된 MCP 커넥터(프리뷰)로 추가됐다. 연결 경로와 관리자 정책, 도입 전 확인점을 정리했다.
---

> 이 글은 GitHub Changelog의 "Connect Azure DevOps, Trello, Cypress, and more to Copilot"(2026-12-03) 발표를 읽고 정리·재구성한 것입니다. 원문 링크는 맨 아래 '참고'에 있습니다.
{: .prompt-info }

## 결론부터

GitHub Copilot에 연결할 수 있는 서비스가 17개 늘었습니다. 상태는 **public preview**이고 모든 Copilot 플랜에서 쓸 수 있습니다. 눈여겨볼 것은 **Azure DevOps**입니다. Azure Boards 작업 항목을 Copilot에 읽히고 구현까지 시키는 흐름이 공식 예시로 제시됐습니다. 다만 Business·Enterprise 조직은 관리자가 정책을 켜야 하고, MCP 허용 목록을 항목별로 관리하는 조직은 목록에 새 커넥터를 직접 넣어야 합니다. 개인 계정에서는 바로 되는데 회사 계정에서는 안 보이는 일이 생길 수 있다는 뜻입니다.

## 무엇이 발표됐나

GitHub는 커넥터를 "GitHub가 검증한 MCP 서버"로 설명합니다. 이미 Slack, Figma, Sentry 등 30개 넘는 서비스가 연결 가능했고, 이번에 아래 17개가 더해졌습니다. 원문의 서비스별 설명을 기준으로 용도를 묶어 보았습니다.

| 용도 | 서비스 |
|---|---|
| 작업 관리 | Azure DevOps(작업 항목·보드·저장소·파이프라인), Trello, Todoist |
| 테스트·보안 | Cypress(Cloud 테스트 결과·실패), BrowserStack, Semgrep(코드 보안 스캔) |
| 데이터·검색 | ClickHouse, PlanetScale, Algolia, Sanity |
| 회의·노트 | Fathom, Fireflies, Granola, Evernote |
| 비즈니스 | Attio(CRM), Klaviyo, Plaid |

원문이 든 사용 예는 두 가지입니다. Azure DevOps 작업 항목을 Copilot에게 구현시키는 것, 그리고 Cypress Cloud에서 테스트가 실패한 이유를 찾아 같은 세션에서 코드를 고치게 하는 것입니다. 한 번 연결하면 Copilot 전반에서 쓸 수 있다고 합니다.

연결 경로는 기존 커넥터와 같습니다.

- Copilot 앱: Customize에서 서비스별 Connect
- Copilot CLI: `/mcp` 실행 → Connectors 탭 → Connect
- VS Code: Agents 창 → Customizations
- github.com: Copilot customization 페이지(github.com/copilot/customize)에서 선택

<figure class="sketch">
<svg viewBox="0 0 720 220" role="img" aria-label="Copilot에서 검증된 MCP 커넥터를 거쳐 Azure DevOps 등 외부 서비스로 가는 흐름과 관리자 정책 관문">
  <defs>
    <marker id="cc-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="cc-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 커넥터가 열리기까지의 관문</text>
  <rect x="8" y="60" width="150" height="60" rx="8" class="sk-box"/>
  <text x="83" y="86" text-anchor="middle" class="sk-label">Copilot</text>
  <text x="83" y="104" text-anchor="middle" class="sk-sub">앱·CLI·VS Code</text>
  <rect x="200" y="60" width="150" height="60" rx="8" class="sk-box-accent"/>
  <text x="275" y="86" text-anchor="middle" class="sk-label">관리자 정책</text>
  <text x="275" y="104" text-anchor="middle" class="sk-sub">Editor preview features</text>
  <rect x="392" y="60" width="150" height="60" rx="8" class="sk-box-accent"/>
  <text x="467" y="86" text-anchor="middle" class="sk-label">MCP 허용 목록</text>
  <text x="467" y="104" text-anchor="middle" class="sk-sub">항목별이면 추가 필요</text>
  <rect x="584" y="60" width="128" height="60" rx="8" class="sk-box"/>
  <text x="648" y="86" text-anchor="middle" class="sk-label">검증된 커넥터</text>
  <text x="648" y="104" text-anchor="middle" class="sk-sub">Azure DevOps 등</text>
  <path d="M160,90 L198,90" class="sk-line" marker-end="url(#cc-m1)"/>
  <path d="M352,90 L390,90" class="sk-line-accent" marker-end="url(#cc-a2)"/>
  <path d="M544,90 L582,90" class="sk-line" marker-end="url(#cc-m1)"/>
  <text x="360" y="170" text-anchor="middle" class="sk-sub">서비스별 추가 조건: Azure DevOps = Entra ID 계정, Cypress = Cloud MCP 통합 활성화</text>
</svg>
<figcaption>개인 계정에는 없던 관문이 조직 계정에는 두 겹으로 놓여 있다.</figcaption>
</figure>

## 실무에서 달라지는 점

### 1. Copilot Business·Enterprise 관리자

커넥터가 미리보기라서 **Editor preview features** 정책이 꺼져 있으면 사용자 화면에 새 서비스가 나타나지 않을 수 있습니다. 구성원이 "문서에는 있는데 내 화면에는 없다"고 묻는다면 이 정책부터 확인할 일입니다. 켜기 전에는 미리보기 기능 전체가 함께 열린다는 점을 감안해야 합니다. 원문 기준으로는 이 정책이 요구된다는 사실까지만 확인했고, 정책이 어떤 다른 기능을 같이 여는지는 별도로 점검해야 합니다.

### 2. 엔터프라이즈 MCP 허용 목록 운영자

허용 목록에 커넥터를 와일드카드가 아니라 하나씩 적어 둔 조직은 새 17개를 직접 추가해야 합니다. 보안 팀이 "검증된 서버만"이라는 원칙으로 개별 등록을 선택했다면, 이번 발표는 검토 대상 17건이 한꺼번에 생긴 것입니다. GitHub가 검증했다는 설명이 있어도 내부 보안 기준의 승인까지 대신해 주지는 않으므로, 서비스별로 어떤 권한 범위(읽기/쓰기)를 허용할지 정리해 두는 편이 안전합니다. Semgrep, Plaid, ClickHouse처럼 코드·금융·데이터에 닿는 서비스는 우선순위를 높게 잡아야 합니다.

### 3. Azure DevOps를 쓰는 개발팀

Azure DevOps 커넥터는 작업 항목, 보드, 저장소, 파이프라인을 다룹니다. 쓰려면 Microsoft Entra ID 계정이 필요합니다. 온프레미스 Azure DevOps Server나 Entra에 연동되지 않은 조직이라면 대상이 아닐 수 있으니, 도입 전에 조직이 Entra 기반인지부터 봐야 합니다. 이전에 정리한 [Azure DevOps 원격 MCP 서버 연결](/posts/azure-devops-remote-mcp-server-setup-guide/) 방식과의 관계(커넥터가 같은 서버를 감싼 것인지, 별개 경로인지)는 원문에 나와 있지 않아서 확인되지 않았습니다. 두 경로를 함께 켤 때는 인증 주체와 권한이 중복되지 않는지 따로 봐야 합니다. Copilot 앱 쪽 연동은 [Azure DevOps 팀의 11월 19일](/posts/azure-devops-copilot-app-preview-and-elm-ga/) 글에서 다뤘습니다.

### 4. 테스트·QA를 맡은 팀

Cypress는 Cypress Cloud 관리자가 Cloud MCP 통합을 켜야 합니다. 즉 개발자 개인이 아니라 Cypress Cloud 조직 관리자에게 요청해야 하는 항목입니다. "테스트 실패 원인을 찾고 코드까지 고친다"는 예시는 매력적이지만, 에이전트가 고친 코드가 어떤 리뷰 절차를 거쳐 병합되는지는 팀 규칙으로 따로 정해야 합니다.

### 5. 교육할 때 강조할 점

수강생에게는 "커넥터 = 외부 서비스에 대한 읽기·쓰기 통로"라는 점을 먼저 말해 줄 만합니다. 회의록 서비스(Fireflies, Fathom, Granola)나 노트(Evernote)는 개인 정보가 섞이기 쉬워서, 어떤 데이터를 에이전트 세션에 올려도 되는지 기준을 먼저 세우는 편이 좋습니다. 프리뷰이므로 동작·요금·정책이 바뀔 수 있다는 점도 함께 알려야 합니다.

## 읽을 때 조심할 것

- 원문은 **public preview**입니다. 운영 업무의 필수 경로로 삼기에는 이릅니다.
- 한국 리전이나 데이터 주권 관련 설명은 원문에 없습니다. 개별 서비스의 데이터가 어디로 흘러가는지는 서비스별 약관과 문서를 봐야 합니다.
- 기존 30여 개와 이번 17개의 권한 모델이 같은지는 원문에서 확인되지 않았습니다.
- 서비스 요약은 원문의 한 줄 설명 수준이라, 실제로 어디까지 읽고 쓰는지는 [지원 커넥터 목록](https://docs.github.com/copilot/reference/supported-connectors)에서 확인해야 합니다.

## 판단표 — 지금 켤까

| 상황 | 권고 |
|---|---|
| 개인·소규모, Entra 계정 있음, Azure DevOps 사용 | 시험 연결할 만함 |
| Business/Enterprise, 허용 목록 와일드카드 | 정책만 켜면 열리므로 범위를 먼저 정리 |
| Business/Enterprise, 허용 목록 개별 등록 | 서비스별 검토 후 필요한 것만 추가 |
| 금융·고객 데이터 서비스(Plaid, Klaviyo, Attio) | 보안 검토 끝나기 전에는 보류 |

## 참고

- GitHub Changelog, Connect Azure DevOps, Trello, Cypress, and more to Copilot (2026-12-03): https://blog.github.com/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot/
- Copilot customization 페이지: https://github.com/copilot/customize
- Copilot connectors 문서: https://docs.github.com/copilot/concepts/customizations/copilot-connectors
- 엔터프라이즈 허용 목록 설정: https://docs.github.com/enterprise-cloud@latest/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-enterprise-allowlist
- 지원 커넥터 목록: https://docs.github.com/copilot/reference/supported-connectors
- 이전 글: [Azure DevOps 원격 MCP 서버 연결](/posts/azure-devops-remote-mcp-server-setup-guide/), [Azure DevOps 팀의 11월 19일](/posts/azure-devops-copilot-app-preview-and-elm-ga/)
