---
title: "5분 신기술 — Microsoft AI 편 EP.02 — Computer Use — AI가 화면을 직접 누르는 법"
date: 2026-12-03 08:15:00 +0900
categories: [Video Lectures, 5분 신기술 — Microsoft AI 편]
tags: [ai-agent, copilot-studio, automation, lecture]
description: API가 없는 프로그램도 AI가 화면을 보고 직접 클릭·입력하는 컴퓨터 유즈의 원리, 쓸 때와 안 쓸 때, 안전장치를 정리한 약 5분 강의와 정리.
---

**API가 없는 오래된 프로그램도 AI가 화면을 보고 직접 누르고 입력해서 일할 수 있습니다. 대신 키보드와 마우스를 잡는 비서, 컴퓨터 유즈입니다.** 보고, 생각하고, 누르는 일을 되풀이하고, 늘 안전장치와 함께 씁니다. 이 글은 영상 내용을 정리하고 재구성한 것이고, 영상은 Microsoft 공식 문서를 바탕으로 만들었어요. 약 5분, 4개 챕터의 강의입니다.

> 소리를 켜고 보세요. 약 5분짜리 영상입니다.
{: .prompt-tip }

## 강의 보기

{% include embed/youtube.html id='xcm7ny9jFr0' %}

> 📺 **Peanut Radio AI** 유튜브 채널에서 보기: [채널](https://www.youtube.com/channel/UCvVodonuWF9nFdEJBGZ6vUg) · [5분 신기술 — Microsoft AI 편 재생목록](https://www.youtube.com/playlist?list=PLFoJHdd1go88) — 구독하면 새 강의를 먼저 받아 볼 수 있어요.
{: .prompt-info }

## 오늘의 질문

> API가 없는 오래된 프로그램도, AI가 대신 써 줄 수 있을까요?

답은 컴퓨터 유즈입니다. 지난 편에서는 늘어나는 에이전트를 한곳에서 관리하는 컨트롤 플레인을 봤고, 오늘은 그 에이전트가 화면을 직접 누르는 법을 봅니다.

| 챕터 | 시간 | 내용 |
|---|---|---|
| 오프닝 | 00:00 | 오늘의 질문 |
| 1. API가 없는 프로그램 | 00:24 | 전용 통로가 없는 프로그램의 빈자리를 채우는 기술 |
| 2. 보고, 생각하고, 누른다 | 01:05 | 화면 찍기 → 생각 → 클릭·입력의 반복, Copilot Studio와 Foundry |
| 3. API냐, 화면이냐 | 01:55 | API·커넥터가 먼저, RPA와는 화면이 바뀌는지로 구분 |
| 4. 안전장치 — 사람 확인, 격리, 권한 | 02:36 | 프롬프트 인젝션, 격리된 컴퓨터, 허용 목록, 사람 확인, 기록 |
| 정리 · 퀴즈 · 집에서 해보기 | 03:46 | 한 줄 정리와 숙제 |

## 1. API가 없는 프로그램

AI 에이전트가 다른 프로그램과 일할 때는 보통 API라는 전용 통로를 씁니다. 프로그램끼리 약속된 말로 바로 주고받는 길이에요.

그런데 회사에는 이런 통로가 없는 오래된 프로그램도 많습니다. 사람이 화면을 보고 마우스로 눌러야만 쓸 수 있는 프로그램들이죠. 컴퓨터 유즈는 바로 이 빈자리를 채우는 기술입니다.

비유하면 내 자리에 앉아 대신 키보드와 마우스를 잡는 비서예요. Microsoft 문서도 사람이 쓸 수 있는 앱이나 웹사이트라면 컴퓨터 유즈도 쓸 수 있다고 설명합니다.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="API가 있는 프로그램은 에이전트가 전용 통로로 바로 연결하고, API가 없는 오래된 프로그램은 에이전트가 화면을 보며 키보드와 마우스로 대신 조작한다">
  <defs>
    <marker id="msai-ep02-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="msai-ep02-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 통로가 있으면 API, 없으면 화면</text>
  <rect x="10" y="80" width="150" height="80" rx="8" class="sk-box"/>
  <text x="85" y="114" text-anchor="middle" class="sk-label">AI 에이전트</text>
  <text x="85" y="134" text-anchor="middle" class="sk-sub">일을 맡은 쪽</text>
  <path d="M162,98 L458,60" class="sk-line" marker-end="url(#msai-ep02-m1)"/>
  <text x="310" y="64" text-anchor="middle" class="sk-sub">API — 약속된 말로 바로</text>
  <rect x="460" y="36" width="250" height="52" rx="8" class="sk-box"/>
  <text x="585" y="60" text-anchor="middle" class="sk-label">API가 있는 프로그램</text>
  <text x="585" y="78" text-anchor="middle" class="sk-sub">전용 통로가 열려 있음</text>
  <path d="M162,142 L458,170" class="sk-line-accent" marker-end="url(#msai-ep02-a1)"/>
  <text x="310" y="176" text-anchor="middle" class="sk-sub">컴퓨터 유즈 — 화면 보고 클릭·입력</text>
  <rect x="460" y="144" width="250" height="52" rx="8" class="sk-box-accent"/>
  <text x="585" y="168" text-anchor="middle" class="sk-label">API가 없는 오래된 프로그램</text>
  <text x="585" y="186" text-anchor="middle" class="sk-sub">사람이 마우스로 눌러야 쓰는 화면</text>
</svg>
<figcaption>컴퓨터 유즈는 통로가 없는 프로그램을 사람처럼 화면으로 쓰게 해 주는 길이다.</figcaption>
</figure>

## 2. 보고, 생각하고, 누른다

컴퓨터 유즈는 세 단계를 계속 되풀이합니다.

### 1. 보기

화면을 찍어서 지금 상태를 봅니다.

### 2. 생각하기

무엇을 할지 정하고, 클릭하거나 글자를 입력합니다.

### 3. 누르기

다시 화면을 찍어서 잘 됐는지 확인합니다.

버튼 자리가 바뀌어도 화면을 보고 다시 찾으니, 바뀐 화면에 맞춰 움직여요.

Microsoft에서는 Copilot Studio에 이 기능이 도구로 들어 있습니다. 할 일을 말로 적어 주면 윈도우 컴퓨터에서 가상 마우스와 키보드로 일해요. 이 도구는 2026년 5월에 정식 출시(GA)됐습니다. 개발자용으로는 Foundry의 컴퓨터 유즈 도구도 있는데, 이쪽은 아직 프리뷰예요.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="컴퓨터 유즈는 화면을 찍어 보고, 무엇을 할지 생각해 클릭이나 입력을 하고, 다시 화면을 찍어 확인하는 세 단계를 되풀이한다">
  <defs>
    <marker id="msai-ep02-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="msai-ep02-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 보기 → 생각 → 누르기, 그리고 다시 보기</text>
  <rect x="10" y="60" width="190" height="80" rx="8" class="sk-box"/>
  <text x="105" y="94" text-anchor="middle" class="sk-label">보기</text>
  <text x="105" y="116" text-anchor="middle" class="sk-sub">화면을 찍어 지금 상태 확인</text>
  <path d="M202,100 L257,100" class="sk-line-accent" marker-end="url(#msai-ep02-a2)"/>
  <rect x="260" y="60" width="190" height="80" rx="8" class="sk-box-accent"/>
  <text x="355" y="94" text-anchor="middle" class="sk-label">생각하기</text>
  <text x="355" y="116" text-anchor="middle" class="sk-sub">무엇을 할지 정하기</text>
  <path d="M452,100 L507,100" class="sk-line-accent" marker-end="url(#msai-ep02-a2)"/>
  <rect x="510" y="60" width="200" height="80" rx="8" class="sk-box"/>
  <text x="610" y="94" text-anchor="middle" class="sk-label">누르기</text>
  <text x="610" y="116" text-anchor="middle" class="sk-sub">클릭하거나 글자 입력</text>
  <path d="M610,142 L610,190 L105,190 L105,142" class="sk-line" marker-end="url(#msai-ep02-m2)"/>
  <text x="358" y="182" text-anchor="middle" class="sk-sub">다시 화면을 찍어 잘 됐는지 확인 — 끝날 때까지 반복</text>
</svg>
<figcaption>매번 화면을 새로 보기 때문에, 버튼 자리가 바뀌어도 바뀐 화면에 맞춰 움직인다.</figcaption>
</figure>

## 3. API냐, 화면이냐

그럼 언제 써야 할까요? 문서는 API가 없을 때 특히 쓸모 있다고 설명합니다. API나 커넥터가 이미 있다면 그 길이 먼저예요. 게다가 컴퓨터 유즈는 한 단계마다 Copilot 크레딧이 듭니다.

예전부터 쓰던 RPA, 정해진 순서대로 누르는 자동화와도 비교해 볼게요.

- **RPA가 잘 맞는 경우**

  화면이 거의 안 바뀌고 규칙이 분명한 일입니다.

- **컴퓨터 유즈가 어울리는 경우**

  화면이 자주 바뀌거나, 보고 판단해야 하는 일입니다.

문서가 드는 예시는 데이터 입력, 송장 처리, 데이터 추출이에요.

## 4. 안전장치 — 사람 확인, 격리, 권한

화면을 직접 누르는 힘은 그만큼 조심해야 합니다. 애매한 지시나 화면 속 뜻밖의 내용 때문에 의도하지 않은 동작을 할 수 있거든요. 웹 페이지에 숨긴 지시로 AI를 속이는 공격을 프롬프트 인젝션이라고 부릅니다.

그래서 안전장치를 네 겹으로 둡니다.

### 1. 격리된 컴퓨터

컴퓨터 유즈 전용으로 격리된 컴퓨터에서 돌립니다.

### 2. 최소 권한과 허용 목록

권한은 꼭 필요한 만큼만 주고, 쓸 수 있는 사이트와 앱을 허용 목록으로 묶어요. 비서에게 회사 열쇠 꾸러미를 통째로 맡기지 않는 것과 같습니다.

### 3. 사람 확인

확인이 필요하면 지정한 검토자에게 메일을 보내고 기다립니다. 다만 문서는 이 확인 요청만 믿고 안심하지는 말라고 당부해요.

### 4. 기록

실행할 때마다 화면 기록과 판단 과정이 남아서 나중에 되짚어 볼 수 있습니다.

정리하면, 컴퓨터 유즈는 API가 없을 때 쓰는 손이고, 그 손은 늘 안전한 상자 안에서 움직여야 합니다.

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="컴퓨터 유즈 에이전트는 격리된 컴퓨터 안에서 허용 목록에 있는 사이트와 앱만 쓰고, 확인이 필요하면 검토자에게 메일을 보내 기다리며, 모든 실행은 화면 기록과 판단 과정으로 남는다">
  <defs>
    <marker id="msai-ep02-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="msai-ep02-a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 손은 안전한 상자 안에서 움직인다</text>
  <rect x="10" y="36" width="450" height="200" rx="10" class="sk-box-accent"/>
  <text x="235" y="58" text-anchor="middle" class="sk-label">① 격리된 컴퓨터 (컴퓨터 유즈 전용)</text>
  <rect x="26" y="76" width="200" height="64" rx="8" class="sk-box"/>
  <text x="126" y="102" text-anchor="middle" class="sk-label">컴퓨터 유즈</text>
  <text x="126" y="122" text-anchor="middle" class="sk-sub">보고 · 생각하고 · 누르기</text>
  <rect x="244" y="76" width="200" height="64" rx="8" class="sk-box"/>
  <text x="344" y="102" text-anchor="middle" class="sk-label">② 허용 목록</text>
  <text x="344" y="122" text-anchor="middle" class="sk-sub">꼭 필요한 사이트·앱만</text>
  <rect x="26" y="156" width="418" height="64" rx="8" class="sk-box"/>
  <text x="235" y="182" text-anchor="middle" class="sk-label">④ 기록</text>
  <text x="235" y="202" text-anchor="middle" class="sk-sub">화면 기록과 판단 과정이 남아 나중에 되짚어 볼 수 있음</text>
  <path d="M462,108 L518,108" class="sk-line-accent" marker-end="url(#msai-ep02-a3)"/>
  <text x="490" y="100" text-anchor="middle" class="sk-sub">확인 필요</text>
  <rect x="520" y="76" width="190" height="64" rx="8" class="sk-box"/>
  <text x="615" y="102" text-anchor="middle" class="sk-label">③ 지정한 검토자</text>
  <text x="615" y="122" text-anchor="middle" class="sk-sub">메일을 받고 확인</text>
  <rect x="520" y="156" width="190" height="64" rx="8" class="sk-box-muted"/>
  <text x="615" y="182" text-anchor="middle" class="sk-label">확인 요청만 믿지 말기</text>
  <text x="615" y="202" text-anchor="middle" class="sk-sub">문서의 당부</text>
</svg>
<figcaption>화면을 누르는 힘이 큰 만큼, 상자·권한·사람 확인·기록을 겹겹이 둬야 한다.</figcaption>
</figure>

## 한 줄 정리

> **컴퓨터 유즈 = 대신 키보드·마우스를 잡는 비서.** 보고, 생각하고, 누르고, 늘 안전장치와 함께 씁니다.
{: .prompt-info }

## 퀴즈

1. 컴퓨터 유즈가 일을 끝낼 때까지 되풀이하는 세 단계는? (보기 → 생각 → 누르기 / 저장 → 압축 → 전송)
2. 웹 페이지나 화면에 숨긴 지시로 AI를 속이는 공격은? (프롬프트 인젝션 / 에이전트 스프롤)

<details markdown="1">
<summary>정답 보기</summary>

1. **보기 → 생각 → 누르기** — 화면을 찍어 보고, 다음 할 일을 정하고, 클릭·입력한 뒤 다시 화면을 봐요.
2. **프롬프트 인젝션** — 그래서 격리된 컴퓨터, 최소 권한, 허용 목록이 필요해요.

</details>

## 집에서 해보기: 화면에서 반복하는 일 찾기

표 한 장에 세 칸이면 충분합니다.

1. 매일 화면에서 손으로 반복하는 일 하나를 적어 보세요.
2. 그 일에 API나 커넥터가 있는지 확인해 적어 보세요.
3. 사람 확인이 필요한 단계가 어디인지 표시해 보세요.

> API가 있으면 그 길이 먼저, 없을 때가 컴퓨터 유즈 차례예요.
{: .prompt-tip }

## 다음 편

- 5분 신기술 — Microsoft AI 편 EP.03 — 에이전트를 가두는 상자, ACA Sandboxes (발행 예정)
  AI가 만든 코드, 어디서 돌려야 안전할까?

- 시리즈 전체 목록: [5분 신기술 — Microsoft AI 편](/categories/5분-신기술-microsoft-ai-편/)
