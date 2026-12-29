---
title: "Copilot Studio 이벤트 트리거 설정 — 게시 후 활성화까지"
date: 2026-12-30 06:53:00 +0900
categories: [Copilot Studio]
tags: [copilot-studio, automation, identity, cost, governance]
description: Copilot harness 에이전트에 이벤트 트리거를 붙여 테스트, 게시, 활성화하는 순서와 standard harness와의 차이, 비용 점검법을 정리했습니다.
---

> 이 글은 Microsoft Learn의 Copilot Studio 트리거·공유·과금 문서를 읽고 정리·재구성한 것입니다. 메뉴 이름과 동작은 2026-12-30에 확인한 문서 기준이며, 제가 직접 실행해 검증한 내용은 아닙니다.
{: .prompt-info }

## 결론 3줄

1. 트리거를 붙이고 게시하는 것으로 끝이 아닙니다. Copilot harness의 자율 에이전트는 게시 뒤에 **활성화** 단계가 하나 더 있습니다.
2. 새 트리거의 `Runs in` 기본값은 **Same session**입니다. 메일처럼 서로 무관한 이벤트라면 **New chat each run**으로 바꿔야 합니다.
3. 만들고 테스트하는 동안에도 Copilot Credits가 나갑니다. 트리거를 켜기 전에 에이전트별 월 한도부터 정합니다.

[자동 실행의 개념과 스케줄 설계](/posts/agent-ep08-schedule-trigger/)를 먼저 읽었다면, 이 글은 그 개념을 Copilot Studio 화면에 옮기는 순서입니다.

## 먼저 확인: 어느 harness인가

이 글의 순서는 **Microsoft Copilot harness**로 만든 에이전트에만 해당합니다. standard harness에도 이벤트 트리거가 있지만 화면과 인증 방식이 다릅니다.

| 판단 항목 | Microsoft Copilot harness | standard harness |
|---|---|---|
| 추가 위치 | **Triggers** | 에이전트 **Overview** → **Triggers** → **Add trigger** |
| 대화 채널 | 별도 Channels 페이지 없음. 채널도 트리거로 추가 | 채널을 계속 사용 |
| 트리거 인증 | 나만 활성화하거나, 받은 사람이 자기 자격 증명으로 실행(공유는 프리뷰) | 만든 사람의 자격 증명만 가능 |
| 게시 뒤 할 일 | 활성화 필요(프리뷰) | 게시하면 트리거에 자동 반응 |
| 과금 시작 | 만들기 시작할 때부터 | 게시한 뒤부터 |
| 전제 조건 | 지시문과 도구 준비 | 생성형 오케스트레이션 켜기 |

상태 표기도 구분해야 합니다. What's new 문서는 2026년 10월 항목에서 이 트리거를 **프리뷰**로 소개했습니다. 트리거 추가 문서 자체에는 GA 표기가 없습니다. 게시 후 활성화와 자율 에이전트 공유 문서에는 프리뷰라고 적혀 있습니다. 운영 업무에 쓰기 전에 이 점을 먼저 공유해야 합니다.

<figure class="sketch">
<svg viewBox="0 0 720 210" role="img" aria-label="도구와 지시문 준비, 트리거 추가, 테스트, 게시, 활성화의 다섯 단계 흐름">
  <defs>
    <marker id="cset-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 켜지기까지의 다섯 단계</text>
  <rect x="4" y="60" width="120" height="60" rx="8" class="sk-box"/>
  <text x="64" y="86" text-anchor="middle" class="sk-label">준비</text>
  <text x="64" y="104" text-anchor="middle" class="sk-sub">도구·지시문</text>
  <path d="M126,90 L150,90" class="sk-line" marker-end="url(#cset-a1)"/>
  <rect x="152" y="60" width="120" height="60" rx="8" class="sk-box"/>
  <text x="212" y="86" text-anchor="middle" class="sk-label">트리거 추가</text>
  <text x="212" y="104" text-anchor="middle" class="sk-sub">연결·Runs in</text>
  <path d="M274,90 L298,90" class="sk-line" marker-end="url(#cset-a1)"/>
  <rect x="300" y="60" width="120" height="60" rx="8" class="sk-box"/>
  <text x="360" y="86" text-anchor="middle" class="sk-label">테스트</text>
  <text x="360" y="104" text-anchor="middle" class="sk-sub">Start listening</text>
  <path d="M422,90 L446,90" class="sk-line" marker-end="url(#cset-a1)"/>
  <rect x="448" y="60" width="120" height="60" rx="8" class="sk-box"/>
  <text x="508" y="86" text-anchor="middle" class="sk-label">게시</text>
  <text x="508" y="104" text-anchor="middle" class="sk-sub">Publish</text>
  <path d="M570,90 L594,90" class="sk-line-accent" marker-end="url(#cset-a1)"/>
  <rect x="596" y="60" width="120" height="60" rx="8" class="sk-box-accent"/>
  <text x="656" y="86" text-anchor="middle" class="sk-label">활성화</text>
  <text x="656" y="104" text-anchor="middle" class="sk-sub">나 또는 공유</text>
  <text x="360" y="165" text-anchor="middle" class="sk-sub">트리거·지시문·도구를 바꾸면 다시 게시합니다</text>
</svg>
<figcaption>게시는 마지막 단계가 아닙니다. 활성화까지 해야 자동 실행이 시작됩니다.</figcaption>
</figure>

## 문서 기준 설정 순서

### 1. 도구와 지시문을 먼저 만든다

트리거는 이벤트 정보를 에이전트에 보낼 뿐입니다. 무엇을 할지는 지시문과 도구가 정합니다. 필요한 도구를 추가하고, 이벤트 내용을 어떻게 처리할지와 언제 어떤 도구를 쓸지를 지시문에 적습니다.

### 2. 트리거를 고른다

에이전트를 열고 **Triggers**를 선택한 뒤 트리거를 고릅니다. 이벤트 트리거에는 **Recurrence**, **Office 365 Outlook**, **OneDrive for Business**, **OneNote (Business)**, **SharePoint**가 있습니다.

처음이라면 연결이 필요 없는 **Recurrence**로 흐름을 익히는 편이 단순합니다.

### 3. 연결과 옵션을 채운다

- **연결**

  초록색 체크가 보이면 정상입니다. 없으면 계정을 고른 뒤 다른 계정을 선택하거나 새 연결을 만듭니다.

- **트리거별 추가 지시**

  선택 사항입니다. 트리거가 여러 개이고 처리 방식이 다르면 적어 두는 것이 좋습니다.

- **Trigger options**

  어떤 조건에서 에이전트를 부를지 정합니다. 공유할 계획이면 항목별 **Editable by user**도 정합니다. 세부값은 **Advanced parameters**에 있습니다.

### 4. Runs in을 정한다

| 값 | 동작 | 맞는 업무 |
|---|---|---|
| **New chat each run** | 실행마다 새 대화. 이전 실행의 문맥 없음 | 새 메일을 한 건씩 처리하는 업무 |
| **Same session** (기본값) | 같은 트리거의 대화를 이어감 | 이전 결과를 이어받는 누적 작업 |

이 변경은 게시해야 적용됩니다. New chat each run으로 바꿨다가 Same session으로 되돌리면, 예전 대화를 잇지 않고 새 대화가 시작됩니다. 설정을 마치면 **Add trigger**를 선택합니다.

### 5. 테스트한다

**Build** 탭에서 트리거를 선택하거나 **Preview** 탭을 열고 플라스크 모양 테스트 버튼을 누릅니다.

- 처음이라면 **Start listening**을 선택하고, 조건에 맞는 이벤트를 실제로 만듭니다. 메일을 보내거나 SharePoint 항목을 만드는 식입니다.
- 이후에는 **Test with previous trigger events** 목록에서 지난 이벤트를 골라 다시 시험합니다.

### 6. 게시하고 활성화한다

**Publish**를 선택합니다. 성공 창에서 실행 방식을 고릅니다.

- **Activate for myself**: 만든 사람만 자기 자격 증명으로 실행합니다. **Agent management**에서 에이전트를 켭니다.
- **Share with others**: 다른 사용자가 자기 자격 증명으로 실행합니다.

### 7. 공유한다면 (프리뷰)

트리거와 도구를 사용자 인증으로 구성합니다. 툴바의 **Share**에서 대상을 **Can use**로 지정하고, **Copy sharing link** → **Copy link to set up**으로 링크를 복사해 보냅니다. 받는 사람에게는 공유 알림이 가지 않으므로 링크를 직접 전달해야 합니다.

## 켜기 전에 비용 한도부터

Copilot harness 에이전트는 만들기, 테스트, 평가, 실행이 모두 크레딧을 씁니다. 관리 문서는 이 사용량이 Microsoft 365 Copilot 라이선스에 포함되지 않는다고 명시합니다. 공유한 경우에도 받은 사람의 사용량은 에이전트가 있는 환경에 청구됩니다.

에이전트별 한도는 Power Platform 관리 센터에서 설정합니다.

1. **Licensing** → **Copilot Studio**
2. **Manage Agents**에서 에이전트 선택 → **Set limit**
3. 월 크레딧 한도와 알림 기준 입력
4. 한도에 닿으면 멈추게 하려면 **Stop usage** 켜기
5. **Save**

종량제 환경의 Azure 예산과 알림은 통지만 하고 사용을 멈추지 않습니다. 추정 방법은 [크레딧 비용 계산법](/posts/copilot-studio-credit-cost-estimate-guide/)에 따로 정리했습니다.

## 자주 막히는 지점

### 1. 게시했는데 실행되지 않는다

게시 전에는 자동 실행이 되지 않고, 게시 뒤에도 활성화가 필요합니다. **Agent management**에서 켜졌는지 확인합니다. 에이전트 이름 아래 링크로도 들어갈 수 있습니다.

### 2. 공유받은 사람에게서만 안 돈다

받은 사람은 자격 증명이 필요한 트리거, 도구, 워크플로를 모두 연결해야 합니다. 하나라도 빠지면 실행되지 않습니다. 도구로 쓰는 워크플로가 만든 사람 전용 자격 증명을 쓰면 자율 에이전트에서는 지원되지 않습니다.

### 3. 이전 건의 내용이 섞인다

`Runs in`이 기본값 **Same session**인지 확인합니다. 건별 처리 업무라면 **New chat each run**으로 바꾸고 다시 게시합니다.

### 4. 고쳤는데 예전처럼 동작한다

트리거, 지시문, 도구를 바꾼 뒤에는 다시 게시해야 합니다. 공유 중이라면 사용자가 관리 페이지에서 변경을 수락하거나 새 연결을 추가해야 할 수 있습니다.

### 5. 게시나 공유가 차단된다

환경에 **Sharing agents with embedded maker credentials**가 **Safe sharing enforced**로 설정돼 있을 수 있습니다. 만든 사람의 자격 증명을 쓰는 연결이 있으면 게시나 공유가 막힙니다. 데이터 정책에 의한 차단과는 별개이므로 오류 문구를 관리자와 함께 확인합니다.

## 실무에서 달라지는 점

### 1. 관리자는 환경 설정부터 본다

**Manage** → **Environments** → 환경 선택 → **Settings** → **Features**에서 만든 사람 자격 증명 공유 설정을 확인합니다. 바로 차단하기 부담스럽다면 **All sharing allowed**로 경고를 먼저 보며 영향 범위를 파악할 수 있습니다. 이 설정은 이미 공유한 에이전트를 소급해 해제하지 않습니다.

### 2. 라이선스와 예산을 따로 설명한다

"Copilot 라이선스가 있으니 무료"라고 안내하면 안 됩니다. 환경에 크레딧이 배정됐는지, 테넌트 여유분을 끌어 쓰는지(**Draw from the available capacity in my tenant**)를 시범 운영 전에 확인합니다.

### 3. 외부 입력이 행동을 부른다는 점을 점검한다

메일 트리거는 밖에서 온 내용이 에이전트 지시의 재료가 됩니다. 처음에는 조회와 초안 작성 도구만 붙이고, 발송·삭제처럼 되돌리기 어려운 동작은 사람 확인 뒤로 미루는 구성을 권합니다. 트리거 조건도 특정 폴더나 사이트처럼 좁게 잡습니다.

### 4. 교육에서는 "게시 ≠ 켜짐"과 "끄는 법"을 함께 가르친다

공유받은 사용자는 관리 페이지의 **Enabled** 토글로 트리거를 일시 중지하고, **Activity** 탭에서 실패한 실행을 볼 수 있습니다. 관리 페이지 주소를 즐겨찾기에 넣게 하는 것까지가 배포 절차입니다. 게시 채널 쪽 설명은 [게시·채널 연결 가이드](/posts/copilot-studio-publish-channels-guide/)와 함께 보되, 그 글의 채널 방식과 이번 트리거 방식은 harness가 다르면 화면이 다르다고 알려 주세요.

## 참고

- [Add triggers to an agent (Microsoft Copilot)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-add-event-trigger)
- [What's new in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/whats-new)
- [Publish an agent (Microsoft Copilot)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/publication-publish-agent)
- [Share agents with other users and makers](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-share-agent)
- [Set up a shared autonomous agent (preview)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/end-user-manage-shared-agent)
- [Overview of usage-based billing](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/billing-credit-overview)
- [Manage costs for agents powered by the Microsoft Copilot harness](https://learn.microsoft.com/en-us/power-platform/admin/manage-usage-microsoft-copilot-harness)
- [Configure sharing agents with embedded maker credentials](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-sharing-agents-embedded-maker-credentials)
- [Event triggers overview (standard harness)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-triggers-about)
- [Add an event trigger (standard harness)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-trigger-event)
