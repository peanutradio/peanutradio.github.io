---
title: "GitHub의 현대화 방법론 — '낡았다'는 이유로 다시 쓰지 않는다"
date: 2026-11-30 06:51:00 +0900
categories: [IT News]
tags: [github, copilot, devops]
description: GitHub 블로그가 11월 25일 공개한 현대화 방법과 doc-and-modernize 스킬을 정리하고, 사내 레거시 앱에 적용할 때 확인할 점을 짚었다.
---

> 이 글은 GitHub 블로그의 "How to choose the next safe step in application modernization"(2026-11-25)을 읽고 정리·재구성한 것이다. 사례의 수치와 결과는 모두 원문 저자가 보고한 내용이다.
{: .prompt-info }

## 결론 먼저

- 원문의 핵심은 "오래된 코드"가 재작성의 근거가 되지 못한다는 것이다. 근거는 증거여야 한다.
- 순서는 유지 → 업그레이드 → 교체 → 감싸기 → 재작성이다. 앞 단계로 해결되는지 먼저 확인하고, 안 될 때만 다음으로 넘어간다.
- 이 절차를 Copilot 에이전트 스킬(`doc-and-modernize`)로 만들어 공개 저장소에 올렸다. 다만 이 스킬은 절차이지 정책이 아니다. 승인할 런타임과 위험 허용 범위는 조직이 정해야 한다.

## 원문이 말하는 것

작성자는 GitHub의 솔루션 엔지니어다. 공개 앱 네 개(PiggyMetrics, BrowserQuest, DOOM, ADempiere)에 같은 방법을 적용해 보고, 그 절차를 스킬로 옮겼다고 한다. 원문이 제시한 흐름은 네 단계로 읽힌다.

### 1. 목표를 고르기 전에 증거부터 모은다

매니페스트와 락파일, 진입점, 검증된 빌드·테스트·실행 명령, 컨테이너와 CI에 박힌 런타임 버전, 외부 계약(API, DB 동작, 파일 형식, 사용자 워크플로), 지원이 끝난 의존성을 목록으로 만든다. 각 항목은 문서로 확인됨, 추정, 미검증으로 표시하고, 서로 어긋나는 정보(예: 두 파일이 다른 Java 버전을 가리킴)는 추측하지 말고 모름으로 기록한다. 이 목록은 변경을 제안하기 전에 앱 소유자와 같이 검토한다.

### 2. 구성 요소마다 가장 덜 파괴적인 처방을 고른다

먼저 그 기능이 아직 필요한지 묻는다. 그다음 유지, 업그레이드, 교체, 감싸기, 재작성 순으로 내려간다. 원문은 이 순서가 노력이나 위험의 순위가 아니라 판단 순서라고 선을 긋는다. 재작성으로 올라가려면 패치 버전이 없는 알려진 취약점, 필요한 런타임에서 동작하지 않는 의존성, 설계가 맞추지 못하는 신뢰성 목표 같은 증거가 있어야 한다.

### 3. 시간을 정해 두고 실제로 돌려 본다

의존성 설치, 빌드, 구동, 의미 있는 테스트 1개 실행까지를 시간 상자 안에서 해 본다. 옛 앱이 감당할 비용으로 돌아가면 동작을 먼저 기록한 뒤 업그레이드한다. 돌아가지 않으면 가장 얇은 워크플로 하나를 새 기술로 먼저 만들어 증명하고 넓힌다. 후자에서 레거시 테스트 전체를 요구하면 순환 논리가 된다는 지적이 눈에 띈다.

### 4. 도달한 보호 수준을 말로 적는다

원문은 L0(회귀 안전망 없음)부터 L4(lint·단위·동작·E2E를 묶은 CI 게이트)까지 5단계를 쓴다. L4도 모든 동작이 맞다는 증명은 아니라고 못 박는다.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="현대화 처방 순서: 유지, 업그레이드, 교체, 감싸기, 재작성">
  <defs>
    <marker id="gm-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 처방은 이 순서로, 증거가 있을 때만 내려간다</text>
  <rect x="8" y="50" width="120" height="56" rx="8" class="sk-box-accent"/>
  <text x="68" y="75" text-anchor="middle" class="sk-label">유지</text>
  <text x="68" y="94" text-anchor="middle" class="sk-sub">필요 여부 확인</text>
  <rect x="150" y="50" width="120" height="56" rx="8" class="sk-box"/>
  <text x="210" y="75" text-anchor="middle" class="sk-label">업그레이드</text>
  <text x="210" y="94" text-anchor="middle" class="sk-sub">지원 버전으로</text>
  <rect x="292" y="50" width="120" height="56" rx="8" class="sk-box"/>
  <text x="352" y="75" text-anchor="middle" class="sk-label">교체</text>
  <text x="352" y="94" text-anchor="middle" class="sk-sub">의존성만 바꿈</text>
  <rect x="434" y="50" width="120" height="56" rx="8" class="sk-box"/>
  <text x="494" y="75" text-anchor="middle" class="sk-label">감싸기</text>
  <text x="494" y="94" text-anchor="middle" class="sk-sub">인터페이스 고정</text>
  <rect x="576" y="50" width="136" height="56" rx="8" class="sk-box-muted"/>
  <text x="644" y="75" text-anchor="middle" class="sk-label">재작성</text>
  <text x="644" y="94" text-anchor="middle" class="sk-sub">마지막 수단</text>
  <path d="M130,78 L148,78" class="sk-line" marker-end="url(#gm-m1)"/>
  <path d="M272,78 L290,78" class="sk-line" marker-end="url(#gm-m1)"/>
  <path d="M414,78 L432,78" class="sk-line" marker-end="url(#gm-m1)"/>
  <path d="M556,78 L574,78" class="sk-line" marker-end="url(#gm-m1)"/>
  <rect x="8" y="150" width="704" height="50" rx="8" class="sk-box"/>
  <text x="360" y="172" text-anchor="middle" class="sk-label">내려가는 조건: 패치 없는 취약점 · 필요 런타임에서 실패하는 의존성 · 설계가 못 맞추는 목표</text>
  <text x="360" y="190" text-anchor="middle" class="sk-sub">"코드가 오래됐다"는 조건이 아니다</text>
</svg>
<figcaption>재작성은 증거가 쌓인 뒤의 마지막 칸이지, 출발점이 아니다.</figcaption>
</figure>

## 사례에서 건질 것

원문 사례 가운데 이 글에서는 둘만 본다.

PiggyMetrics는 Java 8과 Spring Boot 2.0.3 기반이다. 원문이 기록한 사전 점검에서 `config` 모듈 컴파일은 성공했지만, `account-service` 테스트는 14개 중 5개 통과, 9개 오류였다. 오류 원인은 내장 MongoDB 바이너리 다운로드가 HTTP 403을 돌려준 데다 고정된 바이너리가 Apple Silicon 호스트에서 돌지 않는 것이었다고 한다. 그래서 먼저 Testcontainers로 바꿔 기존 스택에서 초록 기준선을 만들고, 그 기준선을 GitHub Actions에 올린 뒤 Java 21과 Spring Boot 3.3으로 올렸다. 원문은 이 버전이 실험 조건일 뿐 추천이 아니라고 적었고, 이 글도 그대로 전한다.

ADempiere는 대형 Java ERP다. 원문은 "30 merged modernization pull requests"와 "102,587.72 reconstructed Copilot credits"를 제시하면서 후자가 달러 비용이 아니라고 밝혔다. 작성자는 개념 증명 질문에 답이 나온 지점에서 멈췄고, 나머지는 제품 투자 결정의 몫이라고 했다.

## 실무에서 달라지는 점

### 레거시 앱 담당자: 제안서 앞에 증거 목록을 둔다

"노후 시스템이라 재구축"이라는 문장 대신, 검증된 빌드 명령과 런타임 고정 위치, EOL 의존성 목록을 먼저 만들어 보자. 원문 기준으로 이 목록이 처방 선택의 입력이다. 확인되지 않은 항목은 미검증으로 남기는 것이 규칙이다.

### 팀 리드: 시간 상자를 예산 항목으로 넣는다

실현 가능성 점검은 시간을 정해 두고 끝내는 작업이다. 이 점검이 끝나기 전에는 일정과 인력을 확정하지 않는 쪽이 원문의 논리와 맞는다.

### 보안·품질 담당: 보호 수준 용어를 합의한다

L0~L4처럼 현재 안전망의 수준을 같은 말로 부르면 "테스트가 있다"는 모호한 보고가 줄어든다. 다만 L4도 정확성의 증명은 아니라는 단서를 같이 가져가야 한다.

### 플랫폼 운영자: 스킬을 쓰려면 승인 기준부터 정한다

원문은 승인된 런타임과 프레임워크, 위험 허용 범위, 변경 통제 요건, 기대 결과로 쓸 수 있는 레거시 산출물, 최종 승인자는 조직이 제공해야 한다고 쓴다. 스킬을 켜기 전에 이 목록이 문서로 있는지 보자. 스킬 파일 구조와 위치는 [SKILL.md 첫 스킬 만들기](/posts/agent-skills-skill-md-setup-guide/)에서 정리했다. 원문은 스킬 호출 명령과 산출물 형식을 따로 설명하지 않았고, `gh skill` 명령은 공개 프리뷰라고만 적었다.

### 교육할 때: "오래됨 ≠ 재작성 사유"를 강조한다

수강생이 가장 먼저 꺼내는 말이 "다시 만들자"다. 처방 순서표와 PiggyMetrics의 기준선 먼저 방식을 같이 보여주면 설득이 쉽다.

## 읽을 때 주의할 점

사례는 작성자 본인의 공개 저장소에서 진행된 것이고, 보고된 수치는 원문 자체 보고다. DOOM 사례는 현대화된 엔진의 출력을 고정한 것이라 당시 바이너리와의 동등성은 증명하지 않는다고 원문이 밝혔다. 사내 시스템에서 같은 결과가 나온다는 근거는 없다.

## 참고

- [How to choose the next safe step in application modernization — GitHub Blog (2026-11-25)](https://github.blog/ai-and-ml/github-copilot/how-to-choose-the-next-safe-step-in-application-modernization/)
- [doc-and-modernize 스킬 폴더 — github/awesome-copilot](https://github.com/github/awesome-copilot/tree/main/skills/doc-and-modernize)
- [About agent skills — GitHub Docs](https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/agents/about-agent-skills)
