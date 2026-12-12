---
title: "Copilot Decision models 프리뷰 — 에이전트의 '분기 판단'을 전용 모델에"
date: 2026-12-13 06:53:00 +0900
categories: [IT News]
tags: [copilot, github, ai-agent, llm]
description: GitHub Copilot SDK와 CLI에서 예/아니오·객관식·점수 판단을 확률과 함께 돌려주는 Decision models가 퍼블릭 프리뷰로 나왔다. 무엇이 달라지는지 정리한다.
---

> 이 글은 GitHub Changelog의 "Decision models in GitHub Copilot"(2026-12-12) 발표를 읽고 정리·재구성한 것이다. 원문에 없는 해석은 따로 표시했다.
{: .prompt-info }

## 결론부터

GitHub가 Copilot SDK와 CLI에서 쓰는 **Decision models**를 퍼블릭 프리뷰로 열었다. 에이전트가 워크플로 중간에 "이 이슈는 에스컬레이션이 필요한가", "어느 도구로 갈까", "이 출력은 몇 점인가" 같은 짧은 판단을 할 때, 채팅 한 턴을 통째로 쓰지 않고 구조화된 질문 하나에 확률이 붙은 답을 한 번에 받는 방식이다.

내가 보는 핵심은 모델 성능이 아니라 **판단을 호출 가능한 부품으로 분리했다**는 점이다. 아직 프리뷰이고 가격·쿼터는 공개되지 않았으니, 지금은 "이런 부품이 생겼다"를 알아 두고 설계에 넣을지 판단하는 단계다.

## 원문이 말하는 것

원문 내용은 짧다. 확인된 사실만 적는다.

### 무엇인가

예/아니오, 객관식, 점수 매기기 같은 구조화된 질문에 답하는 모델이다. 한 번의 패스로 각 답에 대한 확률을 돌려준다고 한다.

### 어떻게 쓰나

SDK에서는 `decisions.ask` RPC로 공유 컨텍스트 하나를 두고 **한 요청에 최대 32개** 질문을 던진다. 쓸 수 있는 모델은 `models.list`로 찾는다. 원문에 이름이 나오는 모델은 `gpt-6-luna-decisions`와 `microsoft-decision-1-1` 두 가지다.

CLI나 워크플로에서는 `copilot -p`에 `--decision` 옵션(불리언 또는 객관식)을 붙여 헤드리스로 호출한다. 파이프로 넘긴 표준 입력이 공유 컨텍스트가 되고, 출력은 간결한 텍스트 또는 JSONL이다.

### 상태와 범위

모든 Copilot 플랜에서 퍼블릭 프리뷰이고, 프로그램·헤드리스 용도에 한한다. 대화형 모델 선택기에는 나타나지 않는다.

### 원문에 없는 것

가격, 프리미엄 요청 등 쿼터 소모 여부, 속도 제한, 최소 SDK·CLI 버전, `--decision`의 정확한 값 형식과 JSONL 스키마, 정식 출시 일정은 적혀 있지 않다. 코드 예제도 없다.

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="일반 채팅 모델 호출과 Decision model 호출의 입출력 형태 비교">
  <defs>
    <marker id="dm-m1" viewBox="0 0 10 10" refX="9" refY="5"
            markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="dm-a2" viewBox="0 0 10 10" refX="9" refY="5"
            markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 같은 분기 판단, 두 가지 호출 방식</text>

  <rect x="8" y="40" width="150" height="56" rx="8" class="sk-box-muted"/>
  <text x="83" y="64" text-anchor="middle" class="sk-label">로그·PR 요약</text>
  <text x="83" y="82" text-anchor="middle" class="sk-sub">입력 컨텍스트</text>
  <path d="M160,68 L215,68" class="sk-line" marker-end="url(#dm-m1)"/>
  <rect x="218" y="40" width="170" height="56" rx="8" class="sk-box-muted"/>
  <text x="303" y="64" text-anchor="middle" class="sk-label">일반 채팅 모델</text>
  <text x="303" y="82" text-anchor="middle" class="sk-sub">문장으로 답함</text>
  <path d="M390,68 L445,68" class="sk-line" marker-end="url(#dm-m1)"/>
  <rect x="448" y="40" width="264" height="56" rx="8" class="sk-box-muted"/>
  <text x="580" y="64" text-anchor="middle" class="sk-label">자유 서술 → 코드가 해석</text>
  <text x="580" y="82" text-anchor="middle" class="sk-sub">파싱·재시도가 필요할 수 있음</text>

  <rect x="8" y="150" width="150" height="56" rx="8" class="sk-box"/>
  <text x="83" y="174" text-anchor="middle" class="sk-label">같은 컨텍스트</text>
  <text x="83" y="192" text-anchor="middle" class="sk-sub">stdin 또는 공유 컨텍스트</text>
  <path d="M160,178 L215,178" class="sk-line-accent" marker-end="url(#dm-a2)"/>
  <rect x="218" y="150" width="170" height="56" rx="8" class="sk-box-accent"/>
  <text x="303" y="174" text-anchor="middle" class="sk-label">Decision model</text>
  <text x="303" y="192" text-anchor="middle" class="sk-mono">decisions.ask</text>
  <path d="M390,178 L445,178" class="sk-line-accent" marker-end="url(#dm-a2)"/>
  <rect x="448" y="150" width="264" height="56" rx="8" class="sk-box-accent"/>
  <text x="580" y="174" text-anchor="middle" class="sk-label">답 + 답별 확률 (최대 32문항)</text>
  <text x="580" y="192" text-anchor="middle" class="sk-sub">텍스트 또는 JSONL</text>
</svg>
<figcaption>분기 판단은 "문장"이 아니라 "선택지와 확률"로 받는 편이 다음 단계 코드에 붙이기 쉽다는 것이 이 기능의 전제다.</figcaption>
</figure>

## 여기서부터는 내 해석

### 왜 따로 모델을 두었을까

에이전트가 하는 일을 쪼개 보면 "글을 쓰는 일"보다 "갈림길에서 고르는 일"이 훨씬 자주 나온다. 이 이슈를 담당자에게 보낼지, 이 PR이 보안 검토 대상인지, 이 답변이 기준을 통과하는지 같은 판단이다. 이걸 매번 채팅 모델에 맡기면 응답 형식이 흔들리고, 사람이 읽기 좋은 문장을 코드가 다시 해석해야 한다. 선택지와 확률로 받으면 임계값을 코드로 정할 수 있다. 앞서 정리한 [Copilot Fusion](/posts/copilot-fusion-ga-model-routing/)이 매 턴 어떤 모델을 쓸지 고르는 구조였다면, 이번 것은 **흐름이 어느 쪽으로 갈지 고르는 부분**을 떼어 낸 셈이다. 도구 호출을 묶는 방향의 [Programmatic tool calling](/posts/copilot-programmatic-tool-calling-preview/) 프리뷰와도 같은 줄기, 즉 에이전트를 "대화"에서 "프로그램에 가까운 것"으로 옮기는 흐름으로 읽힌다.

### 확률은 보장이 아니다

확률이 붙어 있다고 정답률이 그 수치와 같다는 뜻은 아니다. 원문도 보정(calibration) 수준이나 평가 결과는 밝히지 않았다. 자동 처리의 기준선(예: 0.9 이상이면 자동, 아니면 사람에게)은 **내 데이터로 측정해서** 정해야 한다. 이 부분은 원문이 말한 것이 아니라 일반적인 분류기 운용 원칙에 따른 나의 의견이다.

## 실무에서 달라지는 점

### 1. 에이전트·자동화를 만드는 개발자

분기 로직을 지금 정규식이나 "YES/NO로만 답하라"는 프롬프트로 처리하고 있다면 대체 후보가 생겼다. 다만 프리뷰이므로 운영 경로 대신 **기존 방식과 나란히 돌려 결과를 비교하는 섀도 운영**부터가 안전하다. `--decision` 옵션의 정확한 문법은 원문에 없으니, 적용 전에 SDK 문서(github.com/microsoft/copilot-sdk)와 `copilot -p --help`로 확인해야 한다.

### 2. 사내 Copilot 관리자

원문에는 모든 플랜에서 프리뷰라고만 되어 있다. 조직 정책에서 프리뷰 기능이나 모델을 막아 두었다면 켜지는 경로가 어떻게 되는지는 **문서로 확인된 바가 없다**. 도입 전 조직 설정에서 프리뷰 모델 항목을 점검하고, 가격과 쿼터 소모 방식이 공지되기 전까지는 대량 호출 자동화에 연결하지 않는 편이 낫다. 지난 코드 리뷰 과금 변경처럼 청구 기준이 나중에 정해지는 사례가 있었다.

### 3. CI·운영 스크립트 담당자

표준 입력을 컨텍스트로 받는 구조라 로그, 변경 요약, 티켓 본문을 파이프로 넘기는 형태가 자연스럽다. 이때 **민감 정보가 컨텍스트에 섞이지 않게** 입력을 먼저 걸러야 한다. 헤드리스 호출은 사람이 화면을 보며 확인하지 않으므로, 실패했을 때 어떻게 처리할지(재시도, 기본값, 사람에게 넘김)를 스크립트에 먼저 정해 두어야 한다.

### 4. IT 강사

에이전트 설계 교육에서 "모델이 판단한다"를 뭉뚱그리지 말고 **생성(글쓰기)과 결정(고르기)을 구분**해 가르칠 좋은 소재다. 수강생에게는 확률 출력이 곧 정확도가 아니라는 점, 임계값은 직접 측정해 정한다는 점을 강조하면 된다. 다만 나는 이 기능을 직접 실행해 보지 않았으므로 교육 자료에 쓰려면 실제 출력 형태를 먼저 확인해야 한다.

### 5. 모델 선택 기준

원문에는 두 모델의 차이, 성능, 비용이 없다. `models.list`로 어떤 모델이 보이는지부터 확인하고, 계정마다 목록이 다를 수 있다는 점도 염두에 둔다. 모델명을 코드에 고정하기보다 설정값으로 빼 두면 프리뷰 기간의 변경에 덜 흔들릴 것이다.

## 정리

Decision models는 "에이전트가 갈림길에서 고르는 일"을 전용 부품으로 분리하려는 시도다. 지금 확인되는 것은 호출 방식(`decisions.ask`, `copilot -p --decision`), 32문항 제한, 프로그램·헤드리스 전용이라는 범위까지다. 가격·쿼터·정확도는 공개되지 않았다. 도입 판단은 이 값들이 나온 뒤로 미루고, 그 전에는 작은 분류 작업에서 기존 방식과 비교해 보는 정도가 적당하다고 본다.

## 참고

- [Decision models in GitHub Copilot — GitHub Changelog (2026-12-12)](https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/)
- [Copilot SDK 문서 — github.com/microsoft/copilot-sdk](https://github.com/microsoft/copilot-sdk)
- 이전 글: [Copilot Fusion GA — 매 턴 모델을 고르는 코딩 에이전트 구조](/posts/copilot-fusion-ga-model-routing/)
- 이전 글: [Copilot Programmatic tool calling — 도구 호출을 JS로 묶는 프리뷰](/posts/copilot-programmatic-tool-calling-preview/)
