---
title: "Copilot Programmatic tool calling — 도구 호출을 JS로 묶는 프리뷰"
date: 2026-12-11 06:53:00 +0900
categories: [IT News]
tags: [copilot, ai-agent, github, cost]
description: GitHub Copilot CLI·앱·SDK에 프로그램형 도구 호출이 퍼블릭 프리뷰로 들어왔다. 기본값은 꺼짐이며, 켜는 경로와 도입 전 확인할 점을 정리했다.
---

> 이 글은 GitHub Changelog의 "Programmatic tool calling in GitHub Copilot"(2026-12-10) 발표를 읽고 정리·재구성한 것입니다. 직접 실행해 본 기록은 아니고, 원문에 적힌 내용과 그에 대한 제 해석을 구분해서 썼습니다.
{: .prompt-info }

## 결론부터

Copilot이 도구를 한 번 부를 때마다 모델로 돌아오지 않고, 모델이 짧은 JavaScript 프로그램을 써서 여러 도구 호출을 한 번에 묶어 실행하는 기능이 퍼블릭 프리뷰로 나왔습니다. 대상은 Copilot CLI, Copilot 앱, Copilot SDK 세 곳이고 모든 Copilot 플랜에서 쓸 수 있습니다. 다만 프리뷰 기간에는 **기본값이 꺼짐**입니다. 자동으로 달라지는 것은 없고, 켜는 사람만 영향을 받습니다.

제가 보는 이 소식의 핵심은 속도나 비용 숫자가 아닙니다. "도구 호출의 중간 결과를 모델 컨텍스트에 쌓지 않는다"는 설계 방향이 제품 기능으로 들어왔다는 점입니다. 에이전트를 직접 만드는 사람이라면 한 번쯤 부딪히는 문제를 Copilot 쪽에서 런타임 기능으로 풀었습니다.

## 원문이 말하는 것

원문 내용은 짧습니다. 정리하면 이렇습니다.

- 모델이 짧은 JavaScript 프로그램을 작성하고, Copilot이 `run_program` 도구로 실행합니다.
- 프로그램은 의존적인 호출 연결, 항목 반복, 큰 출력 필터링을 하고 최종 결과만 돌려줍니다.
- 원문은 기대 효과를 모델 왕복 감소로 인한 빠른 다단계 작업, 컨텍스트 창의 잡음 감소, 예측 가능한 워크플로의 토큰 비용 절감이라고 설명합니다.
- 프로그램은 Copilot 런타임에 내장된 제한된 JavaScript 환경에서 로컬로 돌아갑니다. Copilot의 기존 도구 외에는 파일시스템, 네트워크, 셸에 직접 접근하지 못합니다.
- 프로그램 자체와 프로그램이 부르는 모든 도구 호출은 기존 권한 프롬프트, 훅, 샌드박스 설정을 그대로 거칩니다.

원문은 속도나 토큰이 얼마나 줄어드는지 수치를 주지 않습니다. 그래서 이 글에서도 "몇 퍼센트 빨라진다" 같은 말은 하지 않습니다.

## 켜는 방법

| 환경 | 최소 버전 | 켜는 위치 |
|---|---|---|
| Copilot CLI | v1.0.123 이상 | `/settings programmaticToolCalling on` 실행 후 CLI 재시작 (또는 `/settings`의 Behavior에서 토글) |
| Copilot 앱 | v1.7.0 이상 | Settings → Experimental → Programmatic tool calling (새 세션부터 적용) |
| Copilot SDK | v2.0.11 이상 | 세션 옵션 `tools.programmaticToolCalling.enabled`를 `true`로 |

Business와 Enterprise 플랜은 조직의 기존 Copilot 정책을 따른다고 원문에 적혀 있습니다. 개인이 켜고 싶어도 조직 정책에 막힐 수 있다는 뜻으로 읽습니다.

<figure class="sketch">
<svg viewBox="0 0 720 330" role="img" aria-label="기존 방식은 도구 호출마다 모델을 왕복하고, 프로그램형 호출은 한 번의 프로그램 실행으로 묶어 최종 결과만 모델로 돌려주는 비교 그림">
  <defs>
    <marker id="ptc-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="ptc-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 도구 호출 방식 비교 (개념 스케치)</text>

  <text x="8" y="50" class="sk-label">기존: 호출마다 모델 왕복</text>
  <rect x="8" y="64" width="110" height="48" rx="8" class="sk-box"/>
  <text x="63" y="92" text-anchor="middle" class="sk-label">모델</text>
  <rect x="190" y="64" width="110" height="48" rx="8" class="sk-box-muted"/>
  <text x="245" y="92" text-anchor="middle" class="sk-label">도구 A</text>
  <rect x="372" y="64" width="110" height="48" rx="8" class="sk-box-muted"/>
  <text x="427" y="92" text-anchor="middle" class="sk-label">도구 B</text>
  <rect x="554" y="64" width="110" height="48" rx="8" class="sk-box-muted"/>
  <text x="609" y="92" text-anchor="middle" class="sk-label">도구 C</text>
  <path d="M120,88 L188,88" class="sk-line" marker-end="url(#ptc-m1)"/>
  <path d="M302,88 L370,88" class="sk-line" marker-end="url(#ptc-m1)"/>
  <path d="M484,88 L552,88" class="sk-line" marker-end="url(#ptc-m1)"/>
  <text x="360" y="140" text-anchor="middle" class="sk-sub">결과가 나올 때마다 모델로 돌아가 컨텍스트에 쌓인다</text>

  <text x="8" y="196" class="sk-label">프리뷰: 프로그램 한 번으로 묶기</text>
  <rect x="8" y="210" width="110" height="48" rx="8" class="sk-box"/>
  <text x="63" y="238" text-anchor="middle" class="sk-label">모델</text>
  <rect x="190" y="210" width="292" height="48" rx="8" class="sk-box-accent"/>
  <text x="336" y="232" text-anchor="middle" class="sk-mono">run_program</text>
  <text x="336" y="249" text-anchor="middle" class="sk-sub">A → B → C, 반복·필터링은 안에서</text>
  <rect x="554" y="210" width="110" height="48" rx="8" class="sk-box"/>
  <text x="609" y="238" text-anchor="middle" class="sk-label">최종 결과</text>
  <path d="M120,234 L188,234" class="sk-line-accent" marker-end="url(#ptc-m2)"/>
  <path d="M484,234 L552,234" class="sk-line-accent" marker-end="url(#ptc-m2)"/>
  <text x="360" y="296" text-anchor="middle" class="sk-sub">각 도구 호출은 여전히 권한 프롬프트·훅·샌드박스를 거친다</text>
</svg>
<figcaption>왕복 횟수를 줄이는 대신, 중간 결과를 컨텍스트가 아니라 프로그램 안에서 처리한다.</figcaption>
</figure>

## 제 해석: 이게 왜 에이전트 설계 이야기인가

이전에 [Copilot Fusion 글](/posts/copilot-fusion-ga-model-routing/)에서는 매 턴마다 어떤 모델을 쓸지를 런타임이 고르는 구조를 다뤘고, [AI 하네스 글](/posts/agent2-ep02-ai-harness/)에서는 모델 바깥의 소프트웨어가 에이전트 품질을 좌우한다는 이야기를 정리했습니다. 이번 기능도 같은 계열입니다. 모델의 능력을 더 키우는 것이 아니라, 모델이 일하는 방식을 하네스 쪽에서 바꿔 줍니다.

도구 호출이 많은 작업을 떠올려 보면 이해가 쉽습니다. 파일 수십 개를 하나씩 열어 조건에 맞는 것만 추리는 작업이라면, 기존 방식에서는 열 때마다 결과가 모델 컨텍스트에 들어갑니다. 대부분은 버려질 내용인데도 컨텍스트는 이미 채워졌습니다. 프로그램형 호출에서는 반복과 조건 판단을 코드가 하고, 모델은 추려진 결과만 봅니다. 이 설명은 원문이 말한 "반복, 출력 필터링, 최종 결과만 반환"을 제가 예시로 풀어 쓴 것입니다.

다른 한편으로 새로 생기는 질문도 있습니다. 모델이 쓴 프로그램을 누가 검토하는가입니다. 원문은 프로그램 자체도 권한 프롬프트를 거친다고 밝힙니다. 그렇다면 승인 화면에서 사용자가 보는 단위가 "도구 호출 하나"에서 "프로그램 하나"로 바뀔 수 있습니다. 실제 화면이 어떻게 보이는지는 원문에 없어서 확인하지 못했습니다. 프리뷰를 써 보는 분은 이 부분을 먼저 확인하시길 권합니다.

## 실무에서 달라지는 점

### 1. 켜기 전에 버전부터 확인하기

CLI는 v1.0.123, 앱은 v1.7.0, SDK는 v2.0.11 이상이어야 합니다. 사내에서 Copilot CLI 버전을 고정해 배포하고 있다면 이번 기능은 업데이트 전까지 보이지 않습니다. 운영자는 현재 배포 버전을 먼저 확인하는 것이 순서입니다.

### 2. 조직 정책과 프리뷰 기능의 관계 확인

Business·Enterprise는 조직의 기존 Copilot 정책을 따른다고만 적혀 있고, 이 기능만 따로 끄는 관리자 설정이 있는지는 원문에 나오지 않습니다. 프리뷰·실험 기능을 사내에서 어떻게 다루는지 정책이 이미 있다면 그 기준에 맞춰 허용 여부를 정하고, 없다면 이번 기회에 "기본 꺼짐 상태의 프리뷰 기능을 개인이 켜도 되는가"를 정해 두는 편이 좋습니다.

### 3. 보안 검토는 "기존 통제가 그대로 적용된다"는 주장을 기준으로

원문이 밝힌 안전장치는 세 가지입니다. 제한된 JS 환경, 기존 도구 외 직접 접근 불가, 모든 호출이 기존 권한·훅·샌드박스를 통과. 보안 담당자라면 이 세 가지가 사내 환경에서 실제로 성립하는지 확인하는 것이 검토의 출발점입니다. 특히 사내 훅을 쓰고 있다면, 프로그램 안에서 부르는 도구 호출에도 훅이 도는지 시험해 볼 항목으로 남겨 둘 만합니다.

### 4. 비용 효과는 측정 전에는 가정으로만 두기

원문은 "예측 가능한 워크플로에서 토큰 비용이 낮아진다"고 했을 뿐 수치는 없습니다. 도입 효과를 보고하려면 같은 작업을 켠 상태와 끈 상태로 돌려 도구 호출 횟수와 결과를 비교해 보는 방식이 가장 단순합니다. 그 전에는 보고서에 절감률을 적지 않는 것이 안전합니다.

### 5. 교육할 때는 "에이전트 설계 개념"으로 쓰기

강의에서 다룬다면 기능 설정 방법보다 "도구 결과를 모델에 다 넣을 필요가 있는가"라는 질문을 던지는 용도로 쓰기 좋습니다. 직접 에이전트를 만드는 수강생에게는 컨텍스트를 아끼는 설계의 사례가 되고, 프리뷰라는 점과 기본값이 꺼짐이라는 점도 같이 알려 주어야 합니다.

## 아직 모르는 것

- 원문은 어떤 작업에서 얼마나 이득인지 수치를 주지 않습니다.
- 프로그램 승인 화면의 모습과, 프로그램 실행이 실패했을 때 모델이 어떻게 복구하는지는 적혀 있지 않습니다.
- 프리뷰가 언제 정식 출시(GA)될지는 발표되지 않았습니다.

저는 이 기능을 직접 실행해 보지 않았습니다. 그래서 동작과 효과는 원문이 말한 범위까지만 적었습니다. 써 본 뒤에 확인된 내용은 별도 글로 남기겠습니다.

## 참고

- [Programmatic tool calling in GitHub Copilot — GitHub Changelog (2026-12-10)](https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/)
- [Copilot Fusion GA — 매 턴 모델을 고르는 코딩 에이전트 구조](/posts/copilot-fusion-ga-model-routing/)
- [AI 에이전트 실전 EP.02 — 모델 바깥의 소프트웨어, 하네스](/posts/agent2-ep02-ai-harness/)
