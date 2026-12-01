---
title: "Agent Framework Durable Task GA — 에이전트 상태를 어디에 둘까"
date: 2026-12-02 06:51:00 +0900
categories: [IT News]
tags: [ai-agent, azure, observability]
description: Microsoft Agent Framework의 Durable Task 확장이 GA됐다. 중복 실행 방지, 히스토리 소유자, 상태 한도, 롤링 업그레이드 설계를 운영자 관점에서 읽는다.
---

> 이 글은 Microsoft Agent Framework 개발자 블로그의 12월 1일자 글(Tamir Dresher 작성)을 읽고 정리·재구성한 것입니다. 원문 링크는 맨 아래 '참고'에 있습니다. 직접 배포해 확인한 내용이 아니라 원문 기준입니다.
{: .prompt-info }

## 결론부터

Agent Framework의 Durable Task 확장이 .NET과 Python 모두 GA가 됐다. 원문의 핵심은 "에이전트를 오래 돌리려면 대화 기록만 저장해서는 부족하고, 실행 제어 정보와 대화 기록을 분리해야 한다"는 것이다. 설계 결정이 다섯 개 나오는데, 운영자에게 가장 중요한 건 두 가지다. 같은 요청이 두 번 실행되지 않게 막는 방식, 그리고 상태가 1 MiB 한도에 닿을 때 무엇이 지워지는가다.

패키지 이름은 .NET이 `Microsoft.Agents.AI.DurableTask`와 `Microsoft.Agents.AI.Hosting.AzureFunctions`, Python이 `agent-framework-durabletask`와 `agent-framework-azurefunctions`다. 백엔드는 Azure Durable Task Scheduler(DTS)로 명시돼 있다. 11월에 정리한 [Agent Framework PyPI 사고 공지](/posts/agent-framework-pypi-credential-stealer-notice/)와는 별개의 글이다.

## 원문이 말하는 다섯 가지 결정

### 1. 실행 제어와 대화 기록을 분리한다 (스키마 2.0.0)

프리뷰 시절에는 모든 것이 `conversationHistory` 배열 하나에 들어 있었다. 중복 요청 판별도 이 배열을 `correlationId`로 훑어서 했다. 그러면 1 MiB 한도 때문에 오래된 메시지를 지우는 순간, 그 요청이 끝났다는 증거도 같이 사라진다.

스키마 2.0.0은 이를 나눈다. 영구적인 `completionReceipts`(성공·실패 결과와 완료 시각), 호출자에게 보여 줄 결과를 잠깐 두는 `terminalResults`, 기록을 누가 소유하는지 봉인한 `historyBinding`, 세션 연속 상태 `session`, 그리고 모델 컨텍스트용 `conversationHistory`다. 결과 페이로드는 기본 60초(`ResultRetentionPeriod = TimeSpan.FromSeconds(60)`) 뒤 만료되지만 영수증은 남는다. 그래서 이미 끝난 요청이 재시도로 다시 실행되는 일이 구조적으로 막힌다. 만료 뒤 재시도하면 모델을 다시 부르지 않고 `DurableAgentResultUnavailableException`이 난다.

다만 원문도 한계를 적는다. 도구가 크래시 직전에 티켓을 만들었다면, 그 부작용의 중복 방지는 도구 쪽에서 따로 해야 한다.

### 2. 세션마다 기록 소유자를 하나로 정한다

대화 기록은 엔티티 안, 외부 저장소(Redis·Cosmos DB·SQL·JSON 파일), 서비스 관리형 스레드, 외부 런타임 중 어딘가에 있을 수 있다. 첫 턴에서 소유자를 판별해 `historyBinding`에 봉인하고, 이후 설정이 바뀌어 맞지 않으면 모델을 호출하기 전에 실패시킨다. 조용히 빈 기록으로 이어가서 맥락을 잃는 사고를 막으려는 설계다.

### 3. TTL, 압축, 보존을 서로 다른 손잡이로 둔다

세 가지는 막는 대상이 다르다.

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="엔티티 TTL, 모델 컨텍스트 압축, 내구 기록 보존 세 가지 제어가 각각 무엇을 한정하는지 보여주는 도식">
  <defs>
    <marker id="adt-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 상태를 줄이는 세 개의 손잡이</text>
  <rect x="8" y="40" width="220" height="90" rx="8" class="sk-box"/>
  <text x="118" y="68" text-anchor="middle" class="sk-label">엔티티 TTL</text>
  <text x="118" y="88" text-anchor="middle" class="sk-sub">한정 대상: 유휴 세션 수</text>
  <text x="118" y="106" text-anchor="middle" class="sk-sub">효과: 엔티티 통째로 삭제</text>
  <rect x="250" y="40" width="220" height="90" rx="8" class="sk-box"/>
  <text x="360" y="68" text-anchor="middle" class="sk-label">모델 컨텍스트 압축</text>
  <text x="360" y="88" text-anchor="middle" class="sk-sub">한정 대상: LLM에 보내는 토큰</text>
  <text x="360" y="106" text-anchor="middle" class="sk-sub">효과: 입력 파이프라인에서 요약·필터</text>
  <rect x="492" y="40" width="220" height="90" rx="8" class="sk-box-accent"/>
  <text x="602" y="68" text-anchor="middle" class="sk-label">내구 기록 보존</text>
  <text x="602" y="88" text-anchor="middle" class="sk-sub">한정 대상: 엔티티 직렬화 크기</text>
  <text x="602" y="106" text-anchor="middle" class="sk-sub">효과: 85% 도달 시 70%까지 삭제</text>
  <path d="M602,132 L602,170" class="sk-line-accent" marker-end="url(#adt-m1)"/>
  <rect x="402" y="172" width="310" height="56" rx="8" class="sk-box-muted"/>
  <text x="557" y="196" text-anchor="middle" class="sk-label">영수증·바인딩·세션은 유지</text>
  <text x="557" y="214" text-anchor="middle" class="sk-sub">conversationHistory만 오래된 순으로 제거</text>
</svg>
<figcaption>같은 "줄이기"라도 세션 수, 토큰, 저장 바이트는 서로 다른 문제라서 손잡이도 따로 있다.</figcaption>
</figure>

보존 모드(`HistoryRetentionMode.Auto`)의 기준은 메시지 개수가 아니라 직렬화한 바이트다. 원문은 200 KiB짜리 도구 결과 하나가 짧은 메시지 500개보다 무겁다는 이유를 든다. 기본값은 `MaxStateBytes = 1_048_576`, 높은 워터마크 0.85, 낮은 워터마크 0.70이다. 85%를 넘으면 70%까지 오래된 교환 묶음부터 지우고, 도구 호출과 결과는 짝을 깨지 않고 같이 지운다. system 메시지와 가장 최근 교환은 보호된다. 세션 TTL은 예시 코드에서 24시간(`timeToLive: TimeSpan.FromHours(24)`)으로 나온다.

### 4. 롤링 업그레이드는 엔티티 이름에 버전을 붙여서

배포 중에는 v1과 v2 워커가 같은 Task Hub에 공존한다. 둘이 같은 엔티티 이름을 받으면 v1 워커가 2.0.0 상태를 읽다가 죽을 수 있다. 그래서 새 세션은 `dafx-v2-{agent}`라는 이름을 쓰고, DTS의 작업 항목 필터링(Azure Functions에서는 `host.json`의 `"workItemFilteringEnabled": true`)으로 v2 신호를 v2 워커에만 보낸다. 기본값(`ProcessLegacyEntities = false`)에서는 기존 세션이 v1에 남고, v1 워커가 빠진 뒤 `ProcessLegacyEntities = true`로 바꾸면 기존 세션이 다음 메시지에서 2.0.0으로 변환된다. 별도의 오프라인 마이그레이션 스크립트는 없다고 원문이 밝힌다.

### 5. DTS 대시보드에서 보이는 것

v1과 v2 엔티티가 논리적 에이전트 이름으로 묶여 보인다. 기록이 엔티티 안에 있으면 토큰 사용량과 도구 호출이 보이고, 외부 기록을 쓰면 `conversationHistory`가 비어 있어 대시보드에 "No conversation history"가 나온다. 이 부분은 모르고 보면 장애로 오해하기 쉽다.

## 실무에서 달라지는 점

### 운영 중인 프리뷰 세션이 있는 팀

프리뷰 스키마 1.0.0~1.2.0 세션이 남아 있다면 GA 배포 전에 롤링 순서를 정해야 한다. 먼저 기본값으로 v2 워커를 올려 공존시키고, v1 워커가 모두 빠진 것을 확인한 뒤 `ProcessLegacyEntities`를 켜는 2단계다. 배포 파이프라인이 두 단계를 분리해서 돌릴 수 있는지 확인할 항목이다.

### Azure Functions로 호스팅하는 팀

`host.json`의 `workItemFilteringEnabled`가 빠지면 버전 분리의 전제가 깨진다. 설정 파일 템플릿에 들어 있는지 점검하자. 이 값이 왜 필요한지는 원문이 설명하지만, 값이 빠졌을 때 구체적으로 어떤 증상이 나오는지는 원문에 없으니 단정하지 않는다.

### 도구에 부작용이 있는 에이전트 설계자

티켓 생성, 메일 발송, 결제처럼 바깥에 흔적을 남기는 도구는 엔티티의 중복 방지에 기대면 안 된다. 도구 안에서 멱등 키를 직접 확인하는 규칙을 코드 리뷰 체크리스트에 넣는 것이 좋다. 강의에서도 "워크플로가 안전하다"와 "도구가 안전하다"를 구분해서 가르칠 만하다.

### 대화 기록을 외부 저장소에 두는 팀

기록 소유자를 외부로 정하면 대시보드에 기록이 안 보인다. 감사나 디버깅이 대시보드에 의존한다면 외부 저장소 쪽 조회 수단을 미리 준비해야 한다. 또 세션 중간에 기록 저장 방식을 바꾸면 의도적으로 실패하므로, 설정 변경은 새 세션부터 적용하는 운영 규칙이 필요하다.

### 비용·용량을 보는 운영자

한도가 1 MiB(1,048,576바이트)라는 점, 보존이 바이트 기준이라는 점을 모니터링 항목으로 잡자. 도구 결과가 큰 에이전트는 메시지 수가 적어도 먼저 한도에 닿는다. Python은 선택적으로 Azure Blob 페이로드 오프로딩(`pip install "agent-framework-durabletask[azure-blob-payloads]"`)을 쓸 수 있다고 원문에 나온다.

## 읽을 때 주의할 점

원문은 설계 의도를 설명하는 글이라 성능 수치나 장애 사례는 없다. 위 값들은 모두 기본값 또는 예시 코드의 값이고, 사내 환경에서의 적정값은 별도로 검증해야 한다. 이 글을 쓰면서 직접 실행해 본 것은 없다.

## 참고

- [Engineering Durable AI Agents for Production: Design Decisions Behind GA — Agent Framework Blog (2026-12-01)](https://devblogs.microsoft.com/agent-framework/engineering-durable-ai-agents-for-production-design-decisions-behind-ga/)
- [Durable extension 문서 — Microsoft Learn](https://learn.microsoft.com/en-us/agent-framework/hosting/durable-extension) (원문이 링크한 문서)
- [Agent Framework PyPI 사고 공지 정리 — 이 블로그](/posts/agent-framework-pypi-credential-stealer-notice/)
