---
title: "Microsoft AI 월간 정리 — 2026년 11월"
date: 2027-01-02 08:53:00 +0900
categories: [IT News]
tags: [foundry, copilot-studio, ai-agent, github, microsoft-365]
description: Ignite가 있던 2026년 11월의 Foundry·Copilot Studio·M365·GitHub 에이전트 변화를 GA와 프리뷰로 나눠 정리했다.
---

> 이번 달 Microsoft 공식 업데이트 중 실무에 영향이 큰 것을 골라 공식 문서를 바탕으로 정리했다. 대상은 2026년 11월 발표분이고, 상태는 발표 시점 기준이다.
{: .prompt-info }

11월의 흐름은 하나로 요약된다. 에이전트를 만드는 기능보다 **통제하고, 측정하고, 비용을 보는 기능**이 앞으로 나왔다.

<figure class="sketch">
<svg viewBox="0 0 720 190" role="img" aria-label="2026년 11월 업데이트를 Foundry, Copilot Studio와 M365, GitHub 세 영역으로 나눈 지도">
  <text x="0" y="14" class="sk-title">① 11월 업데이트 지도</text>
  <rect x="8" y="36" width="228" height="140" rx="8" class="sk-box-accent"/>
  <text x="122" y="62" text-anchor="middle" class="sk-label">Microsoft Foundry</text>
  <text x="122" y="92" text-anchor="middle" class="sk-sub">송신 제어 · 음성 · 평가</text>
  <text x="122" y="116" text-anchor="middle" class="sk-sub">외부 에이전트 등록 · IQ</text>
  <text x="122" y="140" text-anchor="middle" class="sk-sub">모델 라우터 · 새 모델</text>
  <rect x="246" y="36" width="228" height="140" rx="8" class="sk-box"/>
  <text x="360" y="62" text-anchor="middle" class="sk-label">Copilot Studio · M365</text>
  <text x="360" y="92" text-anchor="middle" class="sk-sub">메모리 · 대화 harness</text>
  <text x="360" y="116" text-anchor="middle" class="sk-sub">Autopilot</text>
  <text x="360" y="140" text-anchor="middle" class="sk-sub">비용·가치 분석</text>
  <rect x="484" y="36" width="228" height="140" rx="8" class="sk-box"/>
  <text x="598" y="62" text-anchor="middle" class="sk-label">GitHub Copilot</text>
  <text x="598" y="92" text-anchor="middle" class="sk-sub">Slack·Teams</text>
  <text x="598" y="116" text-anchor="middle" class="sk-sub">브라우저 사용</text>
  <text x="598" y="140" text-anchor="middle" class="sk-sub">코드 리뷰 Adaptive</text>
</svg>
<figcaption>11월의 무게중심은 에이전트를 운영 가능한 상태로 만드는 쪽에 있었다.</figcaption>
</figure>

## Microsoft Foundry

### Hosted Agent 네트워크 송신 제어 (GA)

에이전트가 접속할 수 있는 대상을 송신 정책으로 제한한다. 정책은 에이전트 샌드박스 바깥에서 강제된다.

데이터 유출을 걱정해 에이전트 도입을 미뤄 온 보안·플랫폼 담당에게 중요하다.

Audit 모드로 실제 통신 대상을 먼저 파악한 뒤 Enforce로 바꾸는 순서가 안내돼 있다. 변환 규칙, 사설 CA 신뢰, Azure Policy 기반 송신 거버넌스는 아직 프리뷰다.

### Foundry Agent Service 음성 에이전트 (GA)

웹, Teams Phone, Twilio, Genesys, 네이티브 SIP에 연결되는 음성 에이전트 플랫폼이 GA가 됐다.

콜센터나 전화 안내를 에이전트로 바꾸려는 팀이 볼 항목이다.

GA는 플랫폼에 대한 것이고, 붙일 수 있는 모든 모델·아바타가 GA는 아니다. Microsoft Realtime Flash 1과 VASA-2 Photo Avatar는 프리뷰다. 한국어 품질과 리전은 따로 확인해야 한다.

### 인사이트와 멀티턴 평가 (GA)

여러 차례 주고받는 대화를 평가하고 인사이트를 뽑는 기능이 GA가 됐다. 인사이트는 LangGraph, LangChain, CrewAI로 만든 외부 에이전트도 다룬다.

데모는 잘 되는데 실사용에서 흔들리는 에이전트를 운영하는 팀에 해당한다.

사람 주석, 루브릭 평가기, Agent Optimizer 추가 기능은 프리뷰다.

### 외부 에이전트 등록 (GA)

Foundry 밖에서 돌아가는 에이전트를 등록해 함께 관찰한다.

여러 프레임워크와 호스팅을 섞어 쓰는 조직에 유용하다.

Foundry는 등록 메타데이터만 저장하고 에이전트를 호스팅하거나 호출하지 않는다. Application Insights를 연결한 프로젝트, `azure-ai-projects` 2.11.0 이상이 필요하고, 최상위 `invoke_agent` span에 `gen_ai.agent.id`가 있어야 한다.

### Foundry IQ 지식 소스 확장 (GA)

SharePoint 인덱싱 지식 소스, Azure SQL과 파일 업로드 지식 소스, 의미 기반 청킹과 이미지 설명이 GA가 됐다.

사내 문서와 DB를 에이전트 지식으로 연결하는 RAG 담당이 대상이다.

지식 그래프, Microsoft-Retriever-1, Fabric IQ·OneLake 권한 항목은 프리뷰다. Foundry IQ Serverless는 11월 발표 당시 12월 GA 예정으로만 안내됐다.

### 모델 라우터 "auto" (프리뷰)

모델 라우터를 따로 배포하지 않고 `model="auto"`로 지정하면 요청을 알아서 라우팅한다. 발표 기준 라우팅 풀은 7개 제공사의 45개 모델이다.

작업 난이도가 섞여 있는데 모델 하나로 버티던 개발팀이 시험해 볼 만하다.

모델 사용료에 라우터 수수료가 더해진다. 데이터 처리 요건이 있다면 어떤 모델로 갈 수 있는지 먼저 확인하자.

### Microsoft-Decision-1.1과 판정용 모델 (GA)

분류·판단에 특화한 Microsoft-Decision-1.1이 GA가 됐다. 이미지 입력을 받고, 가격은 Global Standard 기준 입력 100만 토큰당 0.042달러부터이며 출력 토큰이 포함된다.

에이전트의 분기 판단이나 대량 평가 비용이 부담인 팀에 해당한다. 배경은 [Decision models 프리뷰 정리](/posts/copilot-decision-models-preview/)에 적어 두었다.

평가기의 심판으로 Microsoft-Decision-1을 쓰는 기능은 별도로 프리뷰다. 설명 없이 확률만 돌려주고, `azure-ai-evaluation` 1.18.12 이상이 필요하며, 안전성·음성·이미지 평가기와 네트워크 격리 프로젝트는 지원하지 않는다.

### MAI-Image-2.7·2.7-Flash (프리뷰)

이미지 생성 모델 두 가지가 Foundry에 프리뷰로 올라왔다. 발표 기준 1024×1024 이미지 1,000장에 Flash는 약 10달러, 상위 모델은 약 35달러다.

마케팅 소재처럼 이미지를 대량 생성하는 서비스가 대상이다.

프리뷰이므로 운영 반영 전에 가격과 콘텐츠 정책을 다시 확인하자.

## Copilot Studio·M365 Copilot

### Copilot Studio 메모리와 대화 harness (GA)

Learn의 11월 목록에는 음성·채팅용 고객 대화 harness, Teams Phone 음성 통합, Microsoft Copilot harness 에이전트의 메모리, 자연어로 앱 만들기가 GA로 올라 있다.

고객 응대 에이전트를 만드는 Copilot Studio 제작자가 대상이다.

메모리는 순차 배포 중이라 리전에 따라 아직 프리뷰로 보일 수 있다. 무엇을 기억하고 어떻게 지우는지 개인정보 담당과 먼저 정하는 것이 좋다.

### Copilot Autopilot (프리뷰)

11월 17일 로드맵 기준으로 Frontier 대상 고객에게 Autopilot이 배포되기 시작했다.

M365 Copilot의 자율 실행 기능을 먼저 검토하려는 조직에 해당한다.

Frontier 프로그램 대상 여부를 확인하고, 에이전트가 접근할 수 있는 데이터 권한을 점검하자.

### Agent 365 Business Analytics (프리뷰)

AI 지출, 사용량, 가치를 한곳에서 보는 분석 기능이 Frontier 프리뷰로 로드맵에 올라왔다.

Copilot과 에이전트 투자 효과를 보고해야 하는 IT 관리자에게 필요하다.

프리뷰 지표는 바뀔 수 있으니 공식 비용 정산 자료를 대신하게 두지 말자.

## GitHub Copilot

### Slack·Teams의 @GitHub (GA)

11월 6일 GA가 됐다. 저장소 식별이 빨라졌고, 여기서 만든 이슈·PR에는 Slack·Teams 대화에서 생성됐다는 표시가 붙는다.

대화에서 바로 이슈를 만들고 작업을 맡기는 개발팀이 대상이다.

조직의 Slack·Teams 앱 승인 절차와, 채널 내용이 이슈로 옮겨 갈 때의 공개 범위를 확인하자.

### Copilot 브라우저 사용 (프리뷰)

Copilot이 브라우저를 조작한다. Copilot CLI, GitHub Copilot 앱, VS Code, JetBrains에서 쓸 수 있고 GitHub Copilot Chrome 확장이 필요하다.

웹 UI 확인까지 에이전트에 맡기려는 개발자에게 해당한다.

로그인한 브라우저를 에이전트가 만지는 것이므로 허용 범위를 먼저 정해야 한다.

### Copilot 코드 리뷰 Adaptive effort (프리뷰)

PR마다 Lite, Balanced, Max 중 하나를 고른다. 기본은 Balanced이고, 엔터프라이즈·조직·저장소에 정한 최대치는 넘지 않는다.

리뷰 품질과 사용량을 함께 관리하는 조직이 볼 항목이다.

이 기능은 12월에 GA가 됐다. 1월 14일 기본값 변경은 [Max·Adaptive GA 정리](/posts/copilot-code-review-adaptive-max-ga/)를 참고하자.

## 은퇴·마감 알림

- **2026년 12월 2일 적용**

  영향을 받는 공개 저장소에서 `pull_request_target` 워크플로가 기본 차단됐다. Policy insights를 확인하자.

- **2026년 12월 8일 (기한 지남)**

  GitHub 호스팅 러너의 Linux·Windows ARM32 작업 실행 종료가 이 날짜까지로 공지됐다.

- **2027년 2월 1일**

  GitHub OAuth·GitHub Apps의 리디렉션 URI에 `#` 조각이 있으면 거부된다.

- **2027년 2월**

  VS Code의 Local harness가 제거된다.

## 참고

- [Foundry Agent Service Ignite 2026](https://devblogs.microsoft.com/foundry/whats-new-in-foundry-agent-service-at-ignite-2026/)
- [Microsoft Foundry Ignite 2026](https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-ignite-2026/)
- [Copilot Studio 새로운 기능](https://learn.microsoft.com/en-us/microsoft-copilot-studio/whats-new)
- [Microsoft 365 Roadmap](https://www.microsoft.com/en-us/microsoft-365/roadmap)
- [GitHub in Slack·Teams GA](https://blog.github.com/changelog/2026-11-06-github-copilot-in-slack-and-teams-is-generally-available/)
- [Copilot 브라우저 사용](https://blog.github.com/changelog/2026-11-17-let-github-copilot-interact-with-your-browser/)
- [Copilot 코드 리뷰 11월 업데이트](https://blog.github.com/changelog/2026-11-17-copilot-code-review-adaptive-effort-secret-detection-and-more/)
- [pull_request_target 차단](https://blog.github.com/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/)
- [ARM32 러너 은퇴](https://blog.github.com/changelog/2026-11-12-actions-for-arm32-linux-windows-retirement/)
- [리디렉션 URI 조각 중단](https://blog.github.com/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps/)
- [VS Code Local harness 은퇴](https://blog.github.com/changelog/2026-11-16-vs-code-retires-the-local-harness-in-february-2027/)
