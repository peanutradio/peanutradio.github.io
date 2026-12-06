---
title: "AI가 코드를 쓰는 시대, GitHub의 보안 점검 4단계 정리"
date: 2026-12-07 06:53:00 +0900
categories: [IT News]
tags: [github, security, copilot, ai-agent]
description: GitHub가 12월 2일 글에서 정리한 AI 코드 보안 점검 4단계(로컬 리뷰, PR 검사, 기본 브랜치 스캔, Deep Scan)와 도입 전 확인할 점을 정리했다.
---

> 이 글은 GitHub Blog의 "How do you build securely when AI is writing more of the code?"(2026-12-02, Pierre Tempel)를 읽고 정리·재구성한 것이다. 원문에 없는 해석과 실무 관점은 따로 표시했다.
{: .prompt-info }

## 결론부터

원문의 요지는 "초록색 체크 하나로 코드베이스가 안전하다고 말할 수 없으니, 단계마다 다른 검사를 겹쳐 쓰라"는 것이다. GitHub는 점검 시점을 네 단계로 나눴다. PR을 열기 전, PR 안, PR에 들어오지 않은 기존 코드, 릴리스 직전이다. 새 기능이 하나 나왔다기보다 이미 있던 기능에 순서를 붙여 보여 준 글이다. 다만 그 순서가 운영 기준을 세울 때 그대로 쓸 만하다.

## 원문이 말하는 4단계

### 1. 로컬 보안 리뷰 — PR 열기 전

에이전트가 "끝났다"고 보고하고 테스트도 통과했지만, 검색어를 SQL에 그대로 이어 붙인 코드가 남아 있는 상황이 원문의 예시다. 이때 Copilot 앱, Copilot CLI, VS Code의 Copilot Chat에서 `/security-review`를 실행하라고 한다. 작업 중인 변경분만 보고 우선순위가 매겨진 지적과 수정 제안을 돌려준다. 저장소 전체 감사가 아니며, 이 명령이 코드를 직접 고치지는 않는다고 원문은 설명한다.

### 2. PR 검사 — CodeQL과 AI Scanning

PR 단계에서는 CodeQL이 기본 축이다. 코드로 데이터베이스를 만들어 쿼리를 돌리는 방식이고, 기본 쿼리 묶음은 오탐을 줄이는 쪽(높은 정밀도)으로 설계돼 있다고 한다. 여기에 AI Scanning이 보완으로 붙는다. 에이전트가 저장소를 돌아다니며 코드 동작을 추론하므로, CodeQL이 지원하지 않는 언어(원문 예시는 PHP)나 비즈니스 로직 결함도 볼 수 있다는 설명이다.

### 3. Standard AI Scan — 건드리지 않은 코드

PR 검사는 바뀐 코드만 본다. 몇 달, 몇 년 전에 들어간 코드는 새 공격 기법이 나와도 PR에 걸리지 않는다. 그래서 쓰기 권한이 있으면 기본 브랜치에 Standard AI Scan을 돌릴 수 있다. 여러 모델이 있으면 함께 쓰는 자체 하네스로, 시간 예산 안에서 에이전트가 살펴볼 파일과 함수를 고른다. 결과는 CodeQL 알림과 같은 백로그에 올라오고, CodeQL이 이미 잡은 항목은 중복으로 숨긴다. 알림은 담당자 지정, 이슈 연결, 보안 캠페인 편입, 자동 수정(autofix)으로 이어진다.

### 4. Deep Scan — 릴리스·감사 직전

더 깊게 보는 검사다. Microsoft의 코드명 MDASH 기반이고 **현재 프라이빗 프리뷰**다. 원문은 릴리스 테스트나 감사 같은 상황을 대상으로 든다.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="코드 변경이 PR 전, PR, 기본 브랜치, 릴리스 직전의 네 단계 검사를 지나 하나의 알림 백로그로 모이는 흐름도">
  <defs>
    <marker id="gsec-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="gsec-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 점검 시점별 4단계와 하나의 백로그</text>
  <rect x="8" y="44" width="160" height="64" rx="8" class="sk-box"/>
  <text x="88" y="70" text-anchor="middle" class="sk-label">로컬 보안 리뷰</text>
  <text x="88" y="90" text-anchor="middle" class="sk-mono">/security-review</text>
  <rect x="188" y="44" width="160" height="64" rx="8" class="sk-box"/>
  <text x="268" y="70" text-anchor="middle" class="sk-label">PR 검사</text>
  <text x="268" y="90" text-anchor="middle" class="sk-sub">CodeQL + AI Scanning</text>
  <rect x="368" y="44" width="160" height="64" rx="8" class="sk-box"/>
  <text x="448" y="70" text-anchor="middle" class="sk-label">기본 브랜치 스캔</text>
  <text x="448" y="90" text-anchor="middle" class="sk-sub">Standard AI Scan</text>
  <rect x="548" y="44" width="164" height="64" rx="8" class="sk-box-muted"/>
  <text x="630" y="70" text-anchor="middle" class="sk-label">Deep Scan</text>
  <text x="630" y="90" text-anchor="middle" class="sk-sub">프라이빗 프리뷰</text>
  <path d="M170,76 L186,76" class="sk-line" marker-end="url(#gsec-m1)"/>
  <path d="M350,76 L366,76" class="sk-line" marker-end="url(#gsec-m1)"/>
  <path d="M530,76 L546,76" class="sk-line" marker-end="url(#gsec-m1)"/>
  <path d="M268,110 L268,160 L360,160" class="sk-line-accent" marker-end="url(#gsec-a2)"/>
  <path d="M448,110 L448,150" class="sk-line-accent" marker-end="url(#gsec-a2)"/>
  <path d="M630,110 L630,160 L536,160" class="sk-line-accent" marker-end="url(#gsec-a2)"/>
  <rect x="362" y="150" width="172" height="56" rx="8" class="sk-box-accent"/>
  <text x="448" y="174" text-anchor="middle" class="sk-label">코드 스캐닝 백로그</text>
  <text x="448" y="193" text-anchor="middle" class="sk-sub">담당자·이슈·캠페인·autofix</text>
</svg>
<figcaption>검사는 시점이 다르지만 결과는 한 백로그에서 관리한다는 것이 이 구조의 핵심이다.</figcaption>
</figure>

## 숫자와 그 한계

원문에서 수치는 하나다. 2026년 1~10월에 GitHub가 탐지한 취약점이 2억 건을 넘었고 전년 대비 100% 늘었다는 것이다. 출처는 GitHub의 내부 데이터라고만 적혀 있어 외부에서 검증할 방법이 없다. 이 글의 논지를 받쳐 주는 배경 수치 정도로 읽고, 우리 조직의 위험도를 판단하는 근거로는 쓰지 않는 편이 낫다. 탐지 건수가 늘었다는 것이 실제 위험이 늘었다는 뜻인지, 탐지 범위(AI 스캔 도입 등)가 넓어진 결과인지도 원문만으로는 알 수 없다.

## 내 해석

이 글에서 흥미로운 대목은 기능 목록이 아니라 "누가 어느 시점에 책임지는가"가 암묵적으로 나뉜다는 점이다. 1단계는 개발자 개인의 습관이고, 2단계는 저장소 정책이며, 3~4단계는 보안 담당자의 운영 영역이다. 에이전트가 코드를 대량으로 만들수록 사람이 줄 단위로 읽을 수 없으므로 자동 검사를 앞단에 두는 방향은 자연스럽다. 한편 이 글은 GitHub 자사 제품 안내이기도 하다. 단계마다 GitHub 기능이 하나씩 대응하도록 짜여 있어서, 다른 도구와 비교한 내용은 없다. 도입 판단은 별도로 해야 한다.

이전에 정리한 [Copilot 코드 리뷰의 다중 리뷰어 구조](/posts/copilot-code-review-multi-reviewer-tiers/)가 "리뷰 품질"의 이야기였다면, 이 글은 "보안 검사 층"의 이야기다. 둘 다 한 번의 검사로 끝내지 않고 겹쳐 쓴다는 점에서 같은 방향이다. Azure DevOps 쪽의 비슷한 흐름은 [Agentic Autofix 프리뷰](/posts/azure-devops-agentic-autofix-public-preview/) 글에 있다.

## 실무에서 달라지는 점

### 1. 개발자 교육에 "PR 열기 전 한 번"을 넣는다

`/security-review`는 변경분만 보고 코드를 고치지 않는다. 그래서 "에이전트가 끝났다고 한 뒤, PR 전에 한 번 돌린다"를 팀 체크리스트에 넣기 쉽다. 강의에서는 이 명령이 전체 감사가 아니라는 점을 분명히 말해야 한다. 이미 있는 코드의 문제는 여기서 나오지 않는다.

### 2. 보안 담당자는 CodeQL이 못 보는 언어부터 확인한다

원문의 AI Scanning 가치는 CodeQL 비지원 언어에서 가장 크다. 우리 저장소 중 PHP처럼 CodeQL이 다루지 않는 언어가 얼마나 되는지 목록부터 만들면 우선순위가 보인다. 지원 언어의 최신 범위는 원문이 아니라 공식 문서에서 확인해야 한다.

### 3. 기본 브랜치 스캔은 쓰기 권한 기준으로 운영 범위를 정한다

Standard AI Scan은 쓰기 권한이 있으면 실행할 수 있다고 했다. 누구나 돌릴 수 있게 둘지, 보안팀만 돌리게 할지는 조직이 정해야 한다. 결과가 기존 CodeQL 백로그에 섞여 들어오므로 알림 담당자 지정과 처리 기한 규칙을 먼저 두지 않으면 백로그가 불어난다. 과금·사용량 영향은 원문에 없으니 도입 전에 요금 문서나 계정 담당자에게 따로 확인해야 한다.

### 4. Deep Scan은 계획에 넣되 약속하지 않는다

프라이빗 프리뷰이므로 일반 공개 일정도, 신청 조건도 원문에는 없다. 릴리스 감사 일정이 있는 팀은 "나오면 쓴다" 정도로만 메모하고, 현재 절차에는 1~3단계로 대응한다.

### 5. "초록 체크 = 안전" 표현을 사내 문서에서 걷어낸다

원문이 직접 짚는 부분이다. 보고서나 PR 템플릿에 "보안 검사 통과"라고 쓰는 곳이 있다면 어느 단계 검사를 통과했는지 적도록 바꾸는 편이 정확하다.

## 참고

- GitHub Blog, "How do you build securely when AI is writing more of the code?" (2026-12-02): https://blog.github.com/security/application-security/how-do-you-build-securely-when-ai-is-writing-more-of-the-code/
- 원문이 링크한 GitHub Docs: AI 기반 보안 탐지 https://docs.github.com/en/enterprise-cloud@latest/code-security/concepts/code-scanning/ai-powered-security-detections
- 원문이 링크한 GitHub Docs: 저장소용 AI Scan https://docs.github.com/en/enterprise-cloud@latest/code-security/concepts/code-scanning/ai-scan-for-repositories
- 원문이 링크한 GitHub Docs: 앱 세션의 security-review https://docs.github.com/en/copilot/how-tos/github-copilot-app/agent-sessions#using-security-review-in-app-sessions
- 원문이 링크한 GitHub Blog, Deep Scan 관련 글: https://github.blog/open-source/maintainers/maintainers-dont-need-more-ai-bug-reports-they-need-fixes/
