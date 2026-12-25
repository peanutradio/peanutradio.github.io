---
title: "Azure Functions Hosted Skills 프리뷰 — 마크다운이 분기를 맡는다"
date: 2026-12-26 06:51:00 +0900
categories: [IT News]
tags: [azure, ai-agent, mcp, foundry, automation]
description: 마크다운 파일로 스킬을 정의하고 LLM이 이벤트 내용에 맞는 MCP 도구를 고르는 Azure Functions 프리뷰 기능과 운영 전 확인할 점.
---

> 이 글은 Microsoft for Developers 블로그의 [Azure Functions Hosted Skills 소개 글](https://developer.microsoft.com/blog/azure-functions-hosted-skills/)(2026-12-21)과 그 글의 샘플 저장소를 읽고 정리·재구성한 것입니다.
{: .prompt-info }

## 결론 먼저

- **Azure Functions Hosted Skills가 프리뷰로 소개됐습니다.** 마크다운 파일에 지시를 적어 스킬을 정의하고, Functions 런타임과 모델이 이벤트를 처리합니다.
- 바뀌는 핵심은 **분기 위치**입니다. 코드의 `if`/`switch`가 하던 "어느 함수를 부를까"를 LLM이 입력의 뜻을 보고 정합니다.
- 돈이 오가는 처리라면 **정책 검사, 권한 확인, 중복 실행 방지는 여전히 내 코드의 몫**입니다. 원문도 이 점을 분명히 적었습니다.

## 무엇이 나왔나

원문의 작성자는 Matt Soucoup입니다. 소개된 구조는 단순합니다. 트리거가 이벤트를 받으면, 마크다운에 적힌 지시를 읽은 모델이 필요한 도구를 호출합니다. 원문은 모델을 직접 고를 수 있다고 설명하고, Flex Consumption 플랜에서는 0으로 스케일되는 점을 언급합니다.

예시는 두 가지입니다.

- **날씨 스킬**: HTTP 트리거로 도시를 받아, 내장 `web_request` 도구로 예보를 가져온 뒤 답합니다.
- **고객 문의 분류 스킬**: 배송이 자주 말썽인 쇼핑몰이 배경입니다. 큐에 문의가 들어오면 환불, 반품, 교환, 상급자 이관 가운데 맞는 MCP 도구를 고릅니다.

두 번째 스킬의 머리말(front matter)에는 이름과 설명 외에 `trigger`(유형 `queue_trigger`, 큐 이름 `support-tickets`, 연결 `AzureWebJobsStorage`)와 `mcp: true`가 들어갑니다. 본문에는 "메시지를 끝까지 읽고, 고객이 원하는 것에 맞는 도구를 고르고, 도구 결과를 근거로 답하고, 두 가지로 읽히거나 확인이 실패하면 이관하라"는 취지의 지시가 적혀 있습니다.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="큐 메시지가 마크다운 지시를 읽은 LLM을 거쳐 MCP 도구로 분기되는 흐름">
  <defs>
    <marker id="afhs-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 분기를 누가 정하나</text>
  <rect x="8" y="90" width="150" height="56" rx="8" class="sk-box"/>
  <text x="83" y="114" text-anchor="middle" class="sk-label">큐 메시지</text>
  <text x="83" y="132" text-anchor="middle" class="sk-mono">support-tickets</text>
  <rect x="220" y="80" width="200" height="76" rx="8" class="sk-box-accent"/>
  <text x="320" y="108" text-anchor="middle" class="sk-label">LLM + 마크다운 지시</text>
  <text x="320" y="128" text-anchor="middle" class="sk-sub">뜻을 읽고 도구 선택</text>
  <text x="320" y="144" text-anchor="middle" class="sk-sub">애매하면 이관</text>
  <rect x="500" y="36" width="212" height="44" rx="8" class="sk-box"/>
  <text x="606" y="63" text-anchor="middle" class="sk-mono">process_return</text>
  <rect x="500" y="96" width="212" height="44" rx="8" class="sk-box"/>
  <text x="606" y="123" text-anchor="middle" class="sk-mono">process_shipping_refund</text>
  <rect x="500" y="156" width="212" height="44" rx="8" class="sk-box"/>
  <text x="606" y="183" text-anchor="middle" class="sk-mono">escalate_ticket</text>
  <path d="M158,118 L216,118" class="sk-line" marker-end="url(#afhs-m1)"/>
  <path d="M420,110 L496,60" class="sk-line" marker-end="url(#afhs-m1)"/>
  <path d="M420,118 L496,118" class="sk-line-accent" marker-end="url(#afhs-m1)"/>
  <path d="M420,126 L496,176" class="sk-line" marker-end="url(#afhs-m1)"/>
  <text x="606" y="220" text-anchor="middle" class="sk-sub">검증·권한·중복 방지는 도구 코드 안에서</text>
</svg>
<figcaption>LLM은 고르기만 하고, 실행해도 되는지는 도구 코드가 판정해야 합니다.</figcaption>
</figure>

## 내 해석: 편해지는 것과 옮겨 가는 것

문의 분류처럼 **표현이 제각각인 입력**은 규칙 코드로 쓰기 어렵습니다. "상자가 안 왔어요"와 "상자는 왔는데 돌려보낼게요"는 단어가 비슷해도 처리가 다릅니다. 원문 예시도 거의 같은 두 메시지가 배송비 환불과 반품으로 갈리는 모습을 보여 줍니다. 여기서는 도구를 쉬운 말로 설명해 두는 것이 곧 라우팅 규칙이 됩니다.

대신 테스트 대상이 바뀝니다. 코드 분기는 같은 입력에 같은 결과를 내지만, 모델 분기는 지시문 한 줄이나 모델 교체로 결과가 달라질 수 있습니다. 그래서 배포 전에 대표 문의와 기대 도구를 짝지은 평가 목록이 필요하다고 봅니다. 함수 코드가 그대로여도 도구 설명을 고쳤다면 다시 돌려야 합니다.

선택 기준을 나누면 이렇습니다.

| 상황 | 어울리는 방식 |
|---|---|
| 입력에 유형 필드가 이미 있다 | 일반 Functions 코드 |
| 자유 문장이고 갈래가 몇 개로 정해져 있다 | Hosted Skills 검토 |
| 잘못 고르면 되돌릴 수 없다 | 모델은 제안만, 실행은 사람 승인 |

큐 트리거를 쓴다면 재시도도 함께 봐야 합니다. Storage 큐 트리거는 처리에 실패하면 [첫 시도를 포함해 최대 5번 시도한 뒤 `<큐이름>-poison` 큐로 보냅니다](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-trigger). 환불 도구가 성공한 뒤 다음 단계에서 실패하면 같은 문의가 다시 처리될 수 있습니다. 원문이 "DB를 바꾸는 작업은 다시 실행해도 안전해야 한다"고 강조한 이유가 여기에 있습니다. 게다가 재시도 때 모델이 처음과 다른 도구를 고를 가능성도 염두에 둬야 합니다.

## 실무에서 달라지는 점

- **개발·운영 담당: 도입 전에 도구마다 멱등 키를 정합니다.**

  예를 들어 `ticket_id`와 작업 종류를 묶어 이미 처리했는지 확인한 뒤 실행합니다. poison 큐를 감시하는 경보도 같이 만듭니다.

- **보안 담당: 모델이 부를 수 있는 범위를 좁힙니다.**

  고객 문의는 외부인이 쓰는 글이라 지시를 끼워 넣을 수 있습니다. 도구 쪽에서 금액 한도와 주문 소유자를 검사해야 합니다. 원문과 저장소 문서에서는 MCP 엔드포인트나 `web_request`의 운영 환경 인증 방법을 찾지 못했습니다. 샘플 앱은 `agents.config.yaml`에서 `web_request` 대상을 날씨 API로 제한해 둡니다.

- **비용 담당: 함수 요금만 계산하면 안 됩니다.**

  이벤트마다 모델 호출이 생깁니다. 원문에는 가격과 지원 리전이 없으니, 예상 메시지 수에 메시지당 토큰을 곱해 따로 잡아 둬야 합니다.

- **도입 검토자: 프리뷰라는 점을 결재 문서에 적습니다.**

  GA 일정과 프리뷰 조건은 원문에 없습니다. 지원 언어와 모델 목록, 제한 사항도 따로 정리돼 있지 않습니다. 샘플은 함수 앱이 Python, MCP 서버가 .NET이고 Foundry 배포를 모델로 씁니다.

- **강사: "에이전트 = 챗봇"이라는 인식을 바로잡는 예로 씁니다.**

  대화창 없이 큐 이벤트로 움직이는 에이전트입니다. 교육에서는 "모델이 고른다"와 "코드가 허락한다"를 나눠 설명하면 이해가 빠릅니다.

## 샘플을 돌려 보기 전에

[샘플 저장소](https://github.com/codemillmatt/the-squish-azure-functions-hosted-skills)(MIT)의 문서가 요구하는 도구는 Azure CLI, Azure Functions Core Tools v4, Node.js와 npm(Azurite), uv(Python 3.13), .NET 10 SDK입니다. 로컬에서 실행해도 LLM 접근 권한은 필요합니다. 저장소는 큐 메시지를 넣을 때 캔버스의 "Invoke Trigger" 버튼 대신 Azure CLI를 쓰라고 안내합니다. 샘플의 쇼핑몰 서버는 동작을 로그로 남길 뿐 실제 환불은 하지 않습니다.

도구를 묶어 모델의 판단 지점을 줄이는 흐름은 [Programmatic tool calling 글](/posts/copilot-programmatic-tool-calling-preview/)과, MCP 자체가 낯설다면 [MCP 입문 글](/posts/agent-ep05-mcp/)과 이어서 읽으면 좋습니다.

## 참고

- [Azure Functions Hosted Skills, Meet The Squish — Microsoft for Developers](https://developer.microsoft.com/blog/azure-functions-hosted-skills/)
- [the-squish-azure-functions-hosted-skills 샘플 저장소](https://github.com/codemillmatt/the-squish-azure-functions-hosted-skills)
- [Azure Queue storage trigger for Azure Functions — Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-trigger)
