---
title: "Agent Framework 멀티에이전트 워크플로 — 엣지 4종·패턴 5종·Foundry 호스팅"
date: 2026-12-21 11:55:00 +0900
categories: [Azure AI]
tags: [ai-agent, foundry, azure]
description: 에이전트 하나로 부족할 때 Microsoft Agent Framework 워크플로로 여러 에이전트를 묶는 법. 실행기·엣지·오케스트레이션 패턴 5종과 Foundry 호스팅을 그림과 파이썬 코드로 정리했다.
---

> 이 글은 Microsoft Reactor 세션 「Building Multi-Agent Workflows with Microsoft Foundry & Microsoft Agent Framework」(2026-12-09, 약 70분) 자막 전문을 읽고 정리·재구성한 것입니다. 코드는 영상 화면을 옮긴 게 아니라 **Microsoft Learn의 Agent Framework 공식 예제 API에 맞춰 다시 쓴 뼈대**이고, 제가 직접 실행해 본 코드는 아닙니다.
{: .prompt-info }

## 결론 3줄

- 에이전트 하나는 스스로 도구를 골라 일하지만, **도구가 너무 많아지면 품질이 떨어진다.** 그때 길을 정해 주는 게 워크플로다.
- 워크플로는 **실행기(박스)와 엣지(선)로 그린 그래프**다. 엣지는 직접·조건·스위치·팬아웃/팬인, 정해진 패턴은 순차·동시·핸드오프·그룹채팅·마젠틱 5가지다.
- 만든 워크플로는 **에이전트 하나처럼 Foundry에 호스팅**하면 권한·가드레일·추적·평가를 그대로 얻는다.

발표자가 처음부터 끝까지 강조한 원칙은 하나였다. **함수로 되면 함수, 모델 한 번이면 모델, 그래도 안 될 때 에이전트, 그것도 부족할 때 워크플로.** 에이전트를 늘릴수록 조율 비용·지연·토큰 비용이 같이 늘어나기 때문이다.

## 1. 에이전트 하나로 부족해지는 순간

에이전트는 모델이 다음 할 일을 스스로 정하는 구조다. 지시문과 도구를 주면 "생각 → 도구 실행 → 결과 확인"을 반복하고, 결과가 이상하면 스스로 고친다. 주문 조회 → 환불 규정 확인 → 환불 처리 같은 일은 에이전트 하나로 충분하다.

문제는 일이 커질 때다. 발표자는 스타트업 비유를 들었다. 창업 초기엔 혼자 재무·구매·영업을 다 하지만 회사가 커지면 사람을 뽑는다. 에이전트도 도구를 계속 붙이면 점점 헷갈리고 믿기 어려워진다. 이때 **사람이 정한 길(워크플로)** 위에 전문 에이전트 여러 명을 세운다.

<figure class="sketch">
<svg viewBox="0 0 720 300" role="img" aria-label="왼쪽은 에이전트 하나가 생각-실행-관찰을 반복하는 루프, 오른쪽은 신규 입사자 온보딩 워크플로로 함수와 전문 에이전트 세 개가 순서대로 연결된 그래프">
  <defs>
    <marker id="maf-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/></marker>
    <marker id="maf-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/></marker>
  </defs>
  <text x="0" y="16" class="sk-title">① 에이전트 하나 vs 워크플로</text>
  <rect x="10" y="40" width="250" height="240" rx="10" class="sk-box-muted"/>
  <text x="135" y="62" text-anchor="middle" class="sk-label">에이전트 하나 = 스스로 판단</text>
  <rect x="80" y="80" width="110" height="40" rx="8" class="sk-box"/>
  <text x="135" y="105" text-anchor="middle" class="sk-label">생각 (모델)</text>
  <rect x="150" y="150" width="100" height="40" rx="8" class="sk-box"/>
  <text x="200" y="175" text-anchor="middle" class="sk-label">도구 실행</text>
  <rect x="20" y="150" width="100" height="40" rx="8" class="sk-box"/>
  <text x="70" y="175" text-anchor="middle" class="sk-label">결과 관찰</text>
  <path d="M170,120 L195,148" class="sk-line" marker-end="url(#maf-m1)"/>
  <path d="M150,170 L122,170" class="sk-line" marker-end="url(#maf-m1)"/>
  <path d="M75,148 L100,122" class="sk-line" marker-end="url(#maf-m1)"/>
  <text x="135" y="220" text-anchor="middle" class="sk-sub">도구가 4개면 알아서 골라 씀 · 스스로 고침</text>
  <text x="135" y="240" text-anchor="middle" class="sk-sub">도구가 너무 많아지면 → 헷갈리고 품질 하락</text>
  <text x="135" y="264" text-anchor="middle" class="sk-mono">자유롭지만 매번 결과가 다를 수 있다</text>
  <rect x="280" y="40" width="430" height="240" rx="10" class="sk-box-accent"/>
  <text x="495" y="62" text-anchor="middle" class="sk-label">워크플로 = 사람이 길을 정함 (신규 입사자 온보딩 예)</text>
  <rect x="295" y="140" width="80" height="44" rx="8" class="sk-box"/>
  <text x="335" y="160" text-anchor="middle" class="sk-label">함수</text>
  <text x="335" y="176" text-anchor="middle" class="sk-sub">서류 확인</text>
  <rect x="410" y="80" width="110" height="40" rx="8" class="sk-box"/>
  <text x="465" y="105" text-anchor="middle" class="sk-label">IT 세팅 에이전트</text>
  <rect x="410" y="142" width="110" height="40" rx="8" class="sk-box"/>
  <text x="465" y="167" text-anchor="middle" class="sk-label">HR 규정 에이전트</text>
  <rect x="410" y="204" width="110" height="40" rx="8" class="sk-box"/>
  <text x="465" y="229" text-anchor="middle" class="sk-label">복리후생 에이전트</text>
  <rect x="560" y="140" width="135" height="44" rx="8" class="sk-box"/>
  <text x="627" y="160" text-anchor="middle" class="sk-label">함수</text>
  <text x="627" y="176" text-anchor="middle" class="sk-sub">환영 메일 발송</text>
  <path d="M375,155 L408,104" class="sk-line-accent" marker-end="url(#maf-a1)"/>
  <path d="M375,162 L408,162" class="sk-line-accent" marker-end="url(#maf-a1)"/>
  <path d="M375,170 L408,222" class="sk-line-accent" marker-end="url(#maf-a1)"/>
  <path d="M520,100 L558,152" class="sk-line" marker-end="url(#maf-m1)"/>
  <path d="M520,162 L558,162" class="sk-line" marker-end="url(#maf-m1)"/>
  <path d="M520,224 L558,172" class="sk-line" marker-end="url(#maf-m1)"/>
  <text x="495" y="266" text-anchor="middle" class="sk-sub">에이전트마다 일 하나 · 규칙은 평범한 코드 · 흐름은 오케스트레이션이</text>
</svg>
<figcaption>도구가 늘어 에이전트가 흔들리기 시작하면, 일을 쪼개 전문 에이전트에 맡기고 길은 코드로 고정한다.</figcaption>
</figure>

대신 공짜는 아니다. 에이전트가 늘면 서로 메시지를 주고받는 **지연**, 조율 **오버헤드**, 에이전트마다 붙는 **모델 비용**이 늘어난다. 그래서 "에이전트는 비용값을 할 때만 추가한다".

## 2. 워크플로를 이루는 4가지 — 실행기·엣지·이벤트·상태

Microsoft Agent Framework는 .NET·Python·Go를 지원하는 오픈소스 툴킷이다. 워크플로를 만드는 방법은 두 가지인데, 평범한 파이썬 if·반복문으로 쓰는 **함수형**과 박스와 선으로 그리는 **그래프(WorkflowBuilder)** 다. 세션은 그래프 쪽을 다뤘고, 그래프는 정해진 경로·병렬 작업에 강하다.

- **실행기(Executor)**

  그림의 박스 하나. 평범한 함수일 수도, 에이전트일 수도 있다.

- **엣지(Edge)**

  박스를 잇는 선. 앞 실행기의 결과를 다음 실행기로 넘긴다.

- **이벤트(Event)**

  워크플로 안에서 지금 무슨 일이 일어나는지 알려 준다. 어느 에이전트가 말하고 있는지 추적할 때 쓴다.

- **상태(State)**

  워크플로가 도는 동안 데이터를 안전하게 들고 있는다.

발표자가 반복한 팁이 있다. **함수로 할 수 있는 단계는 에이전트로 만들지 말 것.** 입력 검사나 계산까지 에이전트에 맡기면 토큰만 버린다.

### 엣지 4종 — HR 온보딩 예시로 보기

<figure class="sketch">
<svg viewBox="0 0 720 330" role="img" aria-label="신규 입사자 온보딩 워크플로에서 직접 엣지, 팬아웃, 팬인, 사람 승인, 스위치 케이스로 정규직·계약직·인턴 팩이 갈리는 흐름">
  <defs>
    <marker id="maf-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/></marker>
    <marker id="maf-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/></marker>
  </defs>
  <text x="0" y="16" class="sk-title">② 엣지 4종: 직접 · 팬아웃/팬인 · 조건 · 스위치</text>
  <rect x="5" y="130" width="85" height="50" rx="8" class="sk-box"/>
  <text x="47" y="152" text-anchor="middle" class="sk-label">함수</text>
  <text x="47" y="168" text-anchor="middle" class="sk-sub">입사 정보</text>
  <rect x="110" y="130" width="85" height="50" rx="8" class="sk-box"/>
  <text x="152" y="152" text-anchor="middle" class="sk-label">함수</text>
  <text x="152" y="168" text-anchor="middle" class="sk-sub">규정 점검</text>
  <path d="M90,155 L108,155" class="sk-line" marker-end="url(#maf-m2)"/>
  <text x="99" y="122" text-anchor="middle" class="sk-mono">직접</text>
  <rect x="235" y="55" width="120" height="44" rx="8" class="sk-box-accent"/>
  <text x="295" y="74" text-anchor="middle" class="sk-label">에이전트</text>
  <text x="295" y="90" text-anchor="middle" class="sk-sub">30·60·90일 계획</text>
  <rect x="235" y="133" width="120" height="44" rx="8" class="sk-box"/>
  <text x="295" y="152" text-anchor="middle" class="sk-label">함수</text>
  <text x="295" y="168" text-anchor="middle" class="sk-sub">Entra 계정 생성</text>
  <rect x="235" y="211" width="120" height="44" rx="8" class="sk-box-accent"/>
  <text x="295" y="230" text-anchor="middle" class="sk-label">에이전트</text>
  <text x="295" y="246" text-anchor="middle" class="sk-sub">규정 위반 항목 검토</text>
  <path d="M195,150 L233,80" class="sk-line-accent" marker-end="url(#maf-a2)"/>
  <path d="M195,155 L233,155" class="sk-line-accent" marker-end="url(#maf-a2)"/>
  <path d="M195,160 L233,230" class="sk-line-accent" marker-end="url(#maf-a2)"/>
  <text x="212" y="205" text-anchor="middle" class="sk-mono">팬아웃</text>
  <rect x="395" y="130" width="90" height="50" rx="8" class="sk-box"/>
  <text x="440" y="152" text-anchor="middle" class="sk-label">사람 승인</text>
  <text x="440" y="168" text-anchor="middle" class="sk-sub">계획 확인</text>
  <path d="M355,80 L393,148" class="sk-line" marker-end="url(#maf-m2)"/>
  <path d="M355,155 L393,155" class="sk-line" marker-end="url(#maf-m2)"/>
  <path d="M355,230 L393,162" class="sk-line" marker-end="url(#maf-m2)"/>
  <text x="378" y="205" text-anchor="middle" class="sk-mono">팬인</text>
  <rect x="530" y="55" width="100" height="40" rx="8" class="sk-box"/>
  <text x="580" y="80" text-anchor="middle" class="sk-label">정규직 팩</text>
  <rect x="530" y="135" width="100" height="40" rx="8" class="sk-box"/>
  <text x="580" y="160" text-anchor="middle" class="sk-label">계약직 팩</text>
  <rect x="530" y="215" width="100" height="40" rx="8" class="sk-box"/>
  <text x="580" y="240" text-anchor="middle" class="sk-label">인턴 팩</text>
  <path d="M485,150 L528,76" class="sk-line" marker-end="url(#maf-m2)"/>
  <path d="M485,155 L528,155" class="sk-line" marker-end="url(#maf-m2)"/>
  <path d="M485,160 L528,234" class="sk-line" marker-end="url(#maf-m2)"/>
  <text x="508" y="205" text-anchor="middle" class="sk-mono">스위치</text>
  <rect x="638" y="120" width="80" height="70" rx="8" class="sk-box-accent"/>
  <text x="678" y="150" text-anchor="middle" class="sk-label">복리후생</text>
  <text x="678" y="168" text-anchor="middle" class="sk-sub">Q&amp;A 에이전트</text>
  <path d="M630,75 L650,118" class="sk-line" marker-end="url(#maf-m2)"/>
  <path d="M630,155 L636,155" class="sk-line" marker-end="url(#maf-m2)"/>
  <path d="M630,235 L650,192" class="sk-line" marker-end="url(#maf-m2)"/>
  <text x="360" y="292" text-anchor="middle" class="sk-sub">갈래가 2개면 조건(condition) 엣지, 3개 이상이면 스위치 케이스, 여러 개로 동시에 보내면 팬아웃, 다시 모으면 팬인</text>
  <text x="360" y="314" text-anchor="middle" class="sk-sub">노란 박스 = 에이전트, 흰 박스 = 함수 — 함수로 되는 단계는 함수로</text>
</svg>
<figcaption>워크플로의 대부분은 함수이고, 판단이 필요한 몇 칸만 에이전트다. 선의 종류가 흐름을 결정한다.</figcaption>
</figure>

코드로 옮기면 이렇다. 공식 문서의 엣지 API 그대로다.

```python
from agent_framework import WorkflowBuilder, Case, Default

builder = WorkflowBuilder(start_executor=collect_details)

# ① 직접 엣지: 앞 → 뒤
builder.add_edge(collect_details, compliance_check)

# ② 팬아웃: 하나 → 여럿 동시에
builder.add_fan_out_edges(compliance_check, [plan_agent, provision_account, review_agent])

# ③ 팬인: 여럿 → 하나로 모으기 (받는 쪽은 결과 목록을 받는다)
builder.add_fan_in_edges([plan_agent, provision_account, review_agent], human_approval)

# ④ 스위치 케이스: 하나 → 조건에 맞는 딱 하나
builder.add_switch_case_edge_group(
    human_approval,
    [
        Case(condition=lambda r: r.hire_type == "employee", target=employee_pack),
        Case(condition=lambda r: r.hire_type == "contractor", target=contractor_pack),
        Default(target=intern_pack),
    ],
)

workflow = builder.build()
```

## 3. 정해진 오케스트레이션 패턴 5가지

위처럼 처음부터 그리지 않고, 자주 쓰는 모양을 빌더로 바로 만들 수도 있다. `agent_framework.orchestrations` 패키지를 추가로 설치해야 한다.

<figure class="sketch">
<svg viewBox="0 0 720 360" role="img" aria-label="순차, 동시, 핸드오프, 그룹채팅, 마젠틱 다섯 가지 오케스트레이션 패턴을 작은 그림으로 비교">
  <defs>
    <marker id="maf-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/></marker>
    <marker id="maf-a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/></marker>
  </defs>
  <text x="0" y="16" class="sk-title">③ 오케스트레이션 패턴 5종</text>
  <rect x="5" y="30" width="230" height="150" rx="10" class="sk-box-muted"/>
  <text x="120" y="50" text-anchor="middle" class="sk-label">순차 Sequential</text>
  <rect x="20" y="80" width="50" height="34" rx="6" class="sk-box"/><text x="45" y="102" text-anchor="middle" class="sk-label">A</text>
  <rect x="95" y="80" width="50" height="34" rx="6" class="sk-box"/><text x="120" y="102" text-anchor="middle" class="sk-label">B</text>
  <rect x="170" y="80" width="50" height="34" rx="6" class="sk-box"/><text x="195" y="102" text-anchor="middle" class="sk-label">C</text>
  <path d="M70,97 L93,97" class="sk-line" marker-end="url(#maf-m3)"/>
  <path d="M145,97 L168,97" class="sk-line" marker-end="url(#maf-m3)"/>
  <text x="120" y="142" text-anchor="middle" class="sk-sub">초안 → 편집 → 규정 검토</text>
  <text x="120" y="160" text-anchor="middle" class="sk-sub">순서가 예측 가능한 파이프라인</text>
  <rect x="245" y="30" width="230" height="150" rx="10" class="sk-box-muted"/>
  <text x="360" y="50" text-anchor="middle" class="sk-label">동시 Concurrent</text>
  <rect x="260" y="85" width="44" height="30" rx="6" class="sk-box"/><text x="282" y="105" text-anchor="middle" class="sk-sub">입력</text>
  <rect x="335" y="60" width="50" height="26" rx="6" class="sk-box"/><text x="360" y="78" text-anchor="middle" class="sk-sub">법무</text>
  <rect x="335" y="90" width="50" height="26" rx="6" class="sk-box"/><text x="360" y="108" text-anchor="middle" class="sk-sub">재무</text>
  <rect x="335" y="120" width="50" height="26" rx="6" class="sk-box"/><text x="360" y="138" text-anchor="middle" class="sk-sub">기술</text>
  <rect x="415" y="85" width="50" height="30" rx="6" class="sk-box-accent"/><text x="440" y="105" text-anchor="middle" class="sk-sub">종합</text>
  <path d="M304,95 L333,74" class="sk-line" marker-end="url(#maf-m3)"/><path d="M304,100 L333,103" class="sk-line" marker-end="url(#maf-m3)"/><path d="M304,105 L333,132" class="sk-line" marker-end="url(#maf-m3)"/>
  <path d="M385,74 L413,95" class="sk-line" marker-end="url(#maf-m3)"/><path d="M385,103 L413,100" class="sk-line" marker-end="url(#maf-m3)"/><path d="M385,132 L413,106" class="sk-line" marker-end="url(#maf-m3)"/>
  <text x="360" y="166" text-anchor="middle" class="sk-sub">제안서 하나를 세 관점에서 동시에</text>
  <rect x="485" y="30" width="230" height="150" rx="10" class="sk-box-muted"/>
  <text x="600" y="50" text-anchor="middle" class="sk-label">핸드오프 Handoff</text>
  <rect x="575" y="62" width="50" height="30" rx="6" class="sk-box"/><text x="600" y="82" text-anchor="middle" class="sk-label">A</text>
  <rect x="510" y="122" width="50" height="30" rx="6" class="sk-box"/><text x="535" y="142" text-anchor="middle" class="sk-label">B</text>
  <rect x="640" y="122" width="50" height="30" rx="6" class="sk-box"/><text x="665" y="142" text-anchor="middle" class="sk-label">C</text>
  <path d="M585,92 L548,120" class="sk-line-accent" marker-start="url(#maf-a3)" marker-end="url(#maf-a3)"/>
  <path d="M615,92 L652,120" class="sk-line-accent" marker-start="url(#maf-a3)" marker-end="url(#maf-a3)"/>
  <path d="M560,137 L638,137" class="sk-line-accent" marker-start="url(#maf-a3)" marker-end="url(#maf-a3)"/>
  <text x="600" y="170" text-anchor="middle" class="sk-sub">각자 판단해 넘김 = "민주주의"</text>
  <rect x="120" y="195" width="230" height="155" rx="10" class="sk-box-muted"/>
  <text x="235" y="215" text-anchor="middle" class="sk-label">그룹채팅 Group Chat</text>
  <rect x="195" y="228" width="80" height="32" rx="6" class="sk-box-accent"/><text x="235" y="249" text-anchor="middle" class="sk-sub">매니저</text>
  <rect x="140" y="290" width="50" height="30" rx="6" class="sk-box"/><text x="165" y="310" text-anchor="middle" class="sk-label">A</text>
  <rect x="210" y="290" width="50" height="30" rx="6" class="sk-box"/><text x="235" y="310" text-anchor="middle" class="sk-label">B</text>
  <rect x="280" y="290" width="50" height="30" rx="6" class="sk-box"/><text x="305" y="310" text-anchor="middle" class="sk-label">C</text>
  <path d="M215,260 L172,288" class="sk-line" marker-start="url(#maf-m3)" marker-end="url(#maf-m3)"/>
  <path d="M235,260 L235,288" class="sk-line" marker-start="url(#maf-m3)" marker-end="url(#maf-m3)"/>
  <path d="M255,260 L298,288" class="sk-line" marker-start="url(#maf-m3)" marker-end="url(#maf-m3)"/>
  <text x="235" y="338" text-anchor="middle" class="sk-sub">매니저만 다음 차례 결정 = "독재"</text>
  <rect x="370" y="195" width="230" height="155" rx="10" class="sk-box-muted"/>
  <text x="485" y="215" text-anchor="middle" class="sk-label">마젠틱 Magentic</text>
  <rect x="425" y="228" width="120" height="32" rx="6" class="sk-box-accent"/><text x="485" y="249" text-anchor="middle" class="sk-sub">매니저: 계획+위임</text>
  <rect x="390" y="290" width="60" height="30" rx="6" class="sk-box"/><text x="420" y="310" text-anchor="middle" class="sk-sub">조사</text>
  <rect x="460" y="290" width="60" height="30" rx="6" class="sk-box"/><text x="490" y="310" text-anchor="middle" class="sk-sub">코딩</text>
  <rect x="530" y="290" width="60" height="30" rx="6" class="sk-box"/><text x="560" y="310" text-anchor="middle" class="sk-sub">검증</text>
  <path d="M460,260 L425,288" class="sk-line" marker-end="url(#maf-m3)"/>
  <path d="M485,260 L488,288" class="sk-line" marker-end="url(#maf-m3)"/>
  <path d="M510,260 L555,288" class="sk-line" marker-end="url(#maf-m3)"/>
  <text x="485" y="338" text-anchor="middle" class="sk-sub">그룹채팅에 계획 단계가 붙은 형태</text>
</svg>
<figcaption>핸드오프는 에이전트끼리 알아서 넘기고, 그룹채팅·마젠틱은 매니저 하나가 차례를 정한다. 통제가 필요할수록 아래쪽 패턴이 맞다.</figcaption>
</figure>

각 패턴은 빌더 한 줄로 만들어진다. 아래는 Learn 예제를 모아 붙인 것이다. 에이전트는 Foundry 프로젝트에 배포한 모델로 만든다.

```python
import os
from azure.identity import AzureCliCredential
from agent_framework.foundry import FoundryChatClient
from agent_framework.orchestrations import (
    SequentialBuilder, ConcurrentBuilder, HandoffBuilder, GroupChatBuilder,
)

client = FoundryChatClient(
    project_endpoint=os.environ["FOUNDRY_PROJECT_ENDPOINT"],  # 키는 .env에, 코드에 넣지 않는다
    model=os.environ["FOUNDRY_MODEL"],
    credential=AzureCliCredential(),
)

writer   = client.as_agent(name="Writer",   instructions="슬로건을 쓴다.")
legal    = client.as_agent(name="Legal",    instructions="법적 문제를 검토한다.")
formatter = client.as_agent(name="Format",  instructions="레트로 스타일로 다듬는다.")

# 순차: Writer → Legal → Format
seq = SequentialBuilder(participants=[writer, legal, formatter]).build()

# 동시: 세 명이 같은 입력을 병렬로
con = ConcurrentBuilder(participants=[writer, legal, formatter]).build()

# 핸드오프: 누가 누구에게 넘길 수 있는지 규칙까지
triage, status, schedule, coach = ...  # 각각 client.as_agent(...)
handoff = (
    HandoffBuilder(name="candidate_support", participants=[triage, status, schedule, coach])
    .with_start_agent(triage)
    .add_handoff(triage, [status, schedule, coach])
    .add_handoff(status, [schedule, triage])
    .build()
)

# 그룹채팅: 매니저(오케스트레이터 에이전트)가 차례를 정하고, 최대 턴으로 토큰 폭주를 막는다
manager = client.as_agent(name="Orchestrator", instructions="매처→회의론자→옹호자 순으로 2번씩 돌리고 채용 매니저로 끝낸다.")
group = GroupChatBuilder(
    participants=[matcher, skeptic, advocate, hiring_manager],
    orchestrator_agent=manager,
    termination_condition=lambda msgs: sum(1 for m in msgs if m.role == "assistant") >= 12,
).build()
```

> 그룹채팅에서 최대 턴을 꼭 걸라는 말이 인상적이었다. 발표자는 12턴으로 막았다. 100으로 두면 에이전트끼리 계속 떠들면서 토큰만 쓴다.
{: .prompt-warning }

## 4. 데모 — 이력서 적합도 워크플로

세션의 첫 데모가 가장 실무적이었다. 이력서와 채용 공고를 넣으면 적합도를 점수로 내고, 40점 이상일 때만 부족한 역량을 채울 Microsoft Learn 강의를 추천한다. 정해진 패턴이 아니라 팬아웃·팬인·조건 엣지를 섞어서 WorkflowBuilder로 직접 그렸다.

<figure class="sketch">
<svg viewBox="0 0 720 300" role="img" aria-label="입력 검사 함수, 분할 함수, 세 에이전트 팬아웃, 매칭 에이전트 팬인, 점수 40 기준 조건 엣지로 갭 분석 에이전트 또는 종료로 갈리는 이력서 적합도 워크플로">
  <defs>
    <marker id="maf-m4" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/></marker>
    <marker id="maf-a4" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/></marker>
  </defs>
  <text x="0" y="16" class="sk-title">④ 데모 1: 이력서 × 공고 적합도</text>
  <rect x="5" y="120" width="80" height="50" rx="8" class="sk-box"/>
  <text x="45" y="141" text-anchor="middle" class="sk-label">입력 검사</text>
  <text x="45" y="158" text-anchor="middle" class="sk-sub">함수</text>
  <text x="45" y="200" text-anchor="middle" class="sk-sub">없으면 바로 종료</text>
  <rect x="105" y="120" width="70" height="50" rx="8" class="sk-box"/>
  <text x="140" y="141" text-anchor="middle" class="sk-label">분할</text>
  <text x="140" y="158" text-anchor="middle" class="sk-sub">함수</text>
  <path d="M85,145 L103,145" class="sk-line" marker-end="url(#maf-m4)"/>
  <rect x="210" y="50" width="120" height="40" rx="8" class="sk-box-accent"/>
  <text x="270" y="75" text-anchor="middle" class="sk-label">이력서 파서</text>
  <rect x="210" y="125" width="120" height="40" rx="8" class="sk-box-accent"/>
  <text x="270" y="150" text-anchor="middle" class="sk-label">공고 분석</text>
  <rect x="210" y="200" width="120" height="40" rx="8" class="sk-box-accent"/>
  <text x="270" y="225" text-anchor="middle" class="sk-label">전이 가능 역량</text>
  <path d="M175,140 L208,72" class="sk-line-accent" marker-end="url(#maf-a4)"/>
  <path d="M175,145 L208,145" class="sk-line-accent" marker-end="url(#maf-a4)"/>
  <path d="M175,150 L208,218" class="sk-line-accent" marker-end="url(#maf-a4)"/>
  <rect x="365" y="118" width="110" height="54" rx="8" class="sk-box-accent"/>
  <text x="420" y="140" text-anchor="middle" class="sk-label">매칭 에이전트</text>
  <text x="420" y="158" text-anchor="middle" class="sk-mono">JSON {score}</text>
  <path d="M330,70 L363,135" class="sk-line" marker-end="url(#maf-m4)"/>
  <path d="M330,145 L363,145" class="sk-line" marker-end="url(#maf-m4)"/>
  <path d="M330,220 L363,155" class="sk-line" marker-end="url(#maf-m4)"/>
  <rect x="530" y="60" width="180" height="56" rx="8" class="sk-box-accent"/>
  <text x="620" y="82" text-anchor="middle" class="sk-label">갭 분석 에이전트</text>
  <text x="620" y="100" text-anchor="middle" class="sk-sub">도구: Microsoft Learn 검색</text>
  <rect x="530" y="180" width="180" height="50" rx="8" class="sk-box-muted"/>
  <text x="620" y="202" text-anchor="middle" class="sk-label">종료 (함수)</text>
  <text x="620" y="220" text-anchor="middle" class="sk-sub">"이번 직무와 맞지 않음"</text>
  <path d="M475,135 L528,92" class="sk-line-accent" marker-end="url(#maf-a4)"/>
  <path d="M475,155 L528,200" class="sk-line" marker-end="url(#maf-m4)"/>
  <text x="488" y="118" text-anchor="middle" class="sk-mono">≥ 40</text>
  <text x="488" y="188" text-anchor="middle" class="sk-mono">&lt; 40</text>
  <text x="360" y="282" text-anchor="middle" class="sk-sub">데모 결과: 클라우드 엔지니어 69점 → 갭 분석까지 / 파티시에 지원자 → 낮은 점수로 바로 종료</text>
</svg>
<figcaption>점수 판정처럼 규칙이 분명한 갈림길은 에이전트가 아니라 조건 엣지가 맡는다. 그래서 낮은 점수면 비싼 갭 분석을 아예 돌리지 않는다.</figcaption>
</figure>

여기서 두 가지가 좋았다.

- **입력 검사를 맨 앞에 둔 것**

  이력서나 공고가 빠졌으면 에이전트를 한 번도 부르지 않고 끝낸다. 데모에서도 공고 없이 넣자 바로 "공고를 찾을 수 없음"으로 끝났다.

- **매칭 에이전트가 JSON으로 점수를 내게 한 것**

  조건 엣지가 숫자를 읽으려면 응답 형식이 정해져 있어야 한다. 그래서 구조화 출력(fit report)을 정의해 뒀다.

뼈대는 이렇게 생겼다. 함수 실행기는 `@executor`, 팬인은 결과 목록(`list[AgentExecutorResponse]`)을 받는다.

```python
from agent_framework import AgentExecutorResponse, WorkflowBuilder, WorkflowContext, executor
import json

@executor(id="validate")
async def validate(text: str, ctx: WorkflowContext) -> None:
    if "RESUME:" not in text or "JD:" not in text:          # 단순 규칙은 함수로
        await ctx.yield_output("이력서와 채용 공고를 모두 넣어 주세요.")
        return
    await ctx.send_message(text)

@executor(id="to_score")
async def to_score(results: list[AgentExecutorResponse], ctx: WorkflowContext) -> None:
    # 팬인: 세 에이전트 결과를 모아 매칭 에이전트에 넘길 한 덩어리로
    merged = "\n\n".join(r.agent_response.text for r in results)
    await ctx.send_message(merged)

@executor(id="read_score")
async def read_score(resp: AgentExecutorResponse, ctx: WorkflowContext) -> None:
    report = json.loads(resp.agent_response.text)            # {"score": 69, ...}
    await ctx.send_message(report)

@executor(id="not_fit")
async def not_fit(report: dict, ctx: WorkflowContext) -> None:
    await ctx.yield_output(f"적합도 {report['score']}점 — 이번 직무와는 거리가 있어요.")

workflow = (
    WorkflowBuilder(start_executor=validate)
    .add_fan_out_edges(validate, [resume_parser, jd_analyzer, transferable_skills])
    .add_fan_in_edges([resume_parser, jd_analyzer, transferable_skills], to_score)
    .add_edge(to_score, matcher)
    .add_edge(matcher, read_score)
    .add_edge(read_score, gap_analyzer, condition=lambda r: r["score"] >= 40)
    .add_edge(read_score, not_fit,      condition=lambda r: r["score"] < 40)
    .build()
)
```

나머지 두 데모는 같은 채용 시나리오에 패턴만 바꾼 것이었다. 그룹채팅 데모는 매처·회의론자(점수를 깎는 쪽)·옹호자(올리는 쪽)가 매니저 지휘로 두 번씩 돌고 채용 매니저가 최종 점수를 낸다. 핸드오프 데모는 지원자 상담 창구로, 안내 에이전트가 지원 현황·면접 일정·코칭 에이전트로 넘기고 대화 중에 "면접 잡을래요" 하면 일정 에이전트로 곧장 옮겨 간다.

## 5. Foundry에 올리기 — 호스티드 에이전트

Foundry 포털에서 만드는 에이전트는 **프롬프트 에이전트**, 내 코드(Agent Framework든 LangChain이든)를 컨테이너로 올리는 게 **호스티드 에이전트**다. 워크플로는 후자로 올린다. 세션에서 보여 준 순서는 이랬다.

### 1단계. Foundry 리소스와 모델 배포

Azure 포털에서 Foundry 리소스를 만들고(발표자는 Australia East), Foundry 포털 모델 메뉴에서 모델을 배포한다. 배포 유형은 처리 위치와 과금 방식의 조합이다.

| 배포 유형 | 처리 위치 | 과금 |
|---|---|---|
| Global Standard | 전 세계 어느 리전이든 | 쓴 만큼 |
| Data Zone Standard | 미국·유럽 같은 데이터 존 안 | 쓴 만큼 |
| Regional | 배포한 리전 하나 | 쓴 만큼 |
| Provisioned | 위와 같음 | 용량 예약(묶음 할인) |

분당 토큰 한도와 콘텐츠 가드레일(폭력·자해·성적 내용 차단)도 여기서 정한다.

### 2단계. VS Code Foundry Toolkit으로 템플릿 만들기

VS Code에 Foundry Toolkit을 깔고 프로젝트에 연결한 뒤, 명령 팔레트에서 새 호스티드 에이전트 → **멀티에이전트 워크플로 템플릿**을 고른다. 템플릿에는 `azure.yaml`(배포 설정), `.env`(프로젝트 엔드포인트), `main.py`(워크플로 코드)가 들어 있다. 발표자는 템플릿 그대로 먼저 배포해 보고, 잘 되면 `main.py`만 바꾸는 순서를 권했다.

### 3단계. 로컬 실행 → 원클릭 배포

`uv sync`로 환경을 만들고 실행·디버그로 플레이그라운드에서 돌려 본 뒤, 배포 버튼 하나로 컨테이너 이미지를 빌드해 올린다. 그러면 Foundry 쪽에서 **역할 기반 접근 제어, 사설 네트워크, 가드레일, 추적·모니터링·평가**를 받는다.

> 데모 중 배포한 에이전트가 500 오류를 냈는데, 원인은 코드가 아니라 테넌트의 에이전트 보안 설정이었다. 새 에이전트 ID마다 별도 승인을 받게 해 둔 탓이다. 회사 테넌트에서 해 볼 때는 이 승인 절차부터 확인하는 게 좋겠다.
{: .prompt-tip }

## 6. 언제 무엇을 쓸까

세션 마지막의 결정표를 내 말로 줄이면 이렇다.

| 상황 | 쓸 것 |
|---|---|
| 정해진 규칙·계산·API 호출 하나 | 함수 |
| 자연어를 넣고 답 하나 받기 | 모델 호출 |
| 도구 몇 개를 골라 써야 끝나는 일 | 에이전트 하나 |
| 갈림길·반복 가능성·감사 기록이 필요 | 워크플로 |
| 여러 전문가가 한꺼번에 봐야 함 | 동시(Concurrent) |
| 대화 흐름 따라 담당이 바뀜 | 핸드오프 |
| 토론·검토로 결론을 다듬음 | 그룹채팅 / 마젠틱 |

## 써보고 든 생각

제가 회사에서 만드는 에이전트도 처음엔 하나로 시작했다가 도구가 열 개를 넘으면서 엉뚱한 도구를 고르는 일이 늘었습니다. 이 세션을 보고 정리된 건, **나눌지 말지의 기준이 "에이전트가 몇 개냐"가 아니라 "규칙으로 정할 수 있는 갈림길이 있느냐"** 라는 점입니다. 점수 40 같은 기준은 프롬프트에 써 두는 것보다 조건 엣지로 빼는 게 훨씬 안정적이고, 토큰도 아낍니다.

또 하나, 발표자가 코드 대부분을 GitHub Copilot에 Learn 문서를 가리키게 해서 만들었다고 솔직히 말한 부분이 좋았습니다. 이 프레임워크는 버전이 빨리 바뀌니(2026년에도 오케스트레이션 API가 한 번 크게 정리됐습니다) 블로그 코드보다 **Learn 문서를 기준으로 생성하는 습관**이 더 중요해 보입니다.

에이전트 기초 개념은 [AI 에이전트 기초 EP.05 — MCP](/posts/agent-ep05-mcp/), 호스티드 에이전트 소식은 [Foundry 호스티드 에이전트 — 동시 세션·이그레스](/posts/foundry-hosted-agents-ignite-2026-egress-sessions/)에 정리해 두었습니다.

## 참고

- 영상: [Building Multi-Agent Workflows with Microsoft Foundry & Microsoft Agent Framework — Microsoft Reactor (YouTube)](https://www.youtube.com/watch?v=te_Fnm5JCUc) — 이 글은 이 세션 자막 전문을 정리·재구성한 것입니다
- [Microsoft Agent Framework — 워크플로 엣지 (Microsoft Learn)](https://learn.microsoft.com/agent-framework/concepts/workflows/edges?pivots=programming-language-python)
- [Microsoft Agent Framework — 워크플로 빌드와 실행 (Microsoft Learn)](https://learn.microsoft.com/agent-framework/concepts/workflows/builder-and-execution?pivots=programming-language-python)
- [Microsoft Agent Framework — 동시 오케스트레이션 (Microsoft Learn)](https://learn.microsoft.com/agent-framework/workflows/orchestrations/concurrent?pivots=programming-language-python)
- [Microsoft Agent Framework — 핸드오프 오케스트레이션 (Microsoft Learn)](https://learn.microsoft.com/agent-framework/workflows/orchestrations/handoff?pivots=programming-language-python)
- [Microsoft Agent Framework — 그룹채팅 오케스트레이션 (Microsoft Learn)](https://learn.microsoft.com/agent-framework/workflows/orchestrations/group-chat?pivots=programming-language-python)
- [Microsoft Agent Framework — 워크플로를 에이전트로 (Microsoft Learn)](https://learn.microsoft.com/agent-framework/workflows/as-agents?pivots=programming-language-python)
- [Microsoft Agent Framework — Python 2026 주요 변경 사항 (Microsoft Learn)](https://learn.microsoft.com/agent-framework/support/upgrade/python-2026-significant-changes)
