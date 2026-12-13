---
title: "우리 집 인터넷 해결사 EP.10 — 인터넷이 안 될 때 점검 순서"
date: 2026-12-13 19:15:00 +0900
categories: [Video Lectures, 우리 집 인터넷 해결사]
tags: [networking, lecture, hands-on]
description: 기기 → 공유기 → 모뎀 → 통신사 순서로 범위를 좁히고 ping으로 끊긴 곳을 찾는 약 4분 강의와 정리, 시리즈 마지막 편입니다.
---

**인터넷이 안 될 때는 한 대인지 전부인지 먼저 보고, 불빛과 30초 재시작, ping으로 범위를 좁힌 다음, 고객센터에는 확인한 내용을 그대로 말하세요.** 우리 집 인터넷 해결사 시리즈의 마지막 편이에요. 약 4분, 4개 챕터의 강의입니다.

> 소리를 켜고 보세요. 약 4분짜리 영상입니다.
{: .prompt-tip }

## 강의 보기

{% include embed/youtube.html id='uvtT3wpsn2k' %}

> 📺 **Peanut Radio AI** 유튜브 채널에서 보기: [채널](https://www.youtube.com/channel/UCvVodonuWF9nFdEJBGZ6vUg) · [우리 집 인터넷 해결사 재생목록](https://www.youtube.com/playlist?list=PLal6KLO_znWs) — 구독하면 새 강의를 먼저 받아 볼 수 있어요.
{: .prompt-info }

## 오늘의 질문

> 인터넷이 갑자기 안 돼요. 공유기를 끄고 켜는 것 말고, 무엇부터 봐야 할까요?

지난 9편에서는 카페와 호텔에서 공용 와이파이를 안전하게 쓰는 습관을 배웠어요. 오늘은 순서대로 범위를 좁혀 가는 점검법입니다.

| 챕터 | 내용 |
|---|---|
| 1. 한 대만인가, 전부인가 (00:21) | 안 되는 게 내 기기 한 대뿐인지 먼저 묻기 |
| 2. 공유기와 모뎀: 불빛과 30초 (00:55) | 불빛 확인, 전원 뽑고 30초, 모뎀 먼저 켜기 |
| 3. ping으로 어디서 끊겼는지 찾기 (01:33) | 공유기 → 8.8.8.8 → 사이트 이름 순서로 확인 |
| 4. 고객센터에 정확히 말하기 (02:20) | 확인한 내용을 그대로 전달하기 |

## 1. 한 대만인가, 전부인가

가장 먼저 물어볼 질문은 이것입니다. 안 되는 게 내 기기 한 대뿐인가요, 집 안 모든 기기인가요?

- **한 대만 안 될 때**

  그 기기의 문제예요. 와이파이를 껐다 켜거나, 저장된 네트워크를 지우고 다시 연결해 보세요. 휴대폰이라면 비행기 모드를 잠깐 켰다 끄는 것도 방법입니다.

- **모든 기기가 안 될 때**

  공유기나 그 바깥쪽 문제입니다. 다음 단계로 가요.

이 질문 하나로 찾아볼 범위가 절반으로 줄어듭니다.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="안 되는 것이 한 대뿐이면 그 기기의 문제로 와이파이 껐다 켜기, 저장된 네트워크 지우고 다시 연결, 비행기 모드 껐다 켜기를 하고, 모든 기기가 안 되면 공유기나 그 바깥 문제이므로 다음 단계로 간다">
  <defs>
    <marker id="home-ep10-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep10-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 첫 질문 — 한 대인가, 전부인가</text>
  <rect x="10" y="78" width="170" height="70" rx="8" class="sk-box-accent"/>
  <text x="95" y="108" text-anchor="middle" class="sk-label">안 되는 게</text>
  <text x="95" y="128" text-anchor="middle" class="sk-label">몇 대인가?</text>
  <path d="M182,100 L268,60" class="sk-line" marker-end="url(#home-ep10-m1)"/>
  <text x="212" y="66" text-anchor="middle" class="sk-sub">한 대</text>
  <path d="M182,126 L268,170" class="sk-line-accent" marker-end="url(#home-ep10-a1)"/>
  <text x="212" y="168" text-anchor="middle" class="sk-sub">전부</text>
  <rect x="270" y="32" width="440" height="64" rx="8" class="sk-box"/>
  <text x="490" y="58" text-anchor="middle" class="sk-label">그 기기의 문제</text>
  <text x="490" y="78" text-anchor="middle" class="sk-sub">와이파이 껐다 켜기 · 네트워크 지우고 재연결 · 비행기 모드</text>
  <rect x="270" y="136" width="440" height="64" rx="8" class="sk-box-accent"/>
  <text x="490" y="162" text-anchor="middle" class="sk-label">공유기나 그 바깥 문제</text>
  <text x="490" y="182" text-anchor="middle" class="sk-sub">다음 단계로</text>
</svg>
<figcaption>질문 하나로 의심할 범위가 기기냐, 공유기 이후냐로 절반이 된다.</figcaption>
</figure>

## 2. 공유기와 모뎀: 불빛과 30초

공유기와 통신사 모뎀의 불빛부터 봅니다. 평소와 다르게 빨간불이거나 꺼진 불이 있다면 그쪽이 의심돼요. 평소 불빛을 휴대폰으로 한 장 찍어 두면 비교하기 쉽습니다.

재시작은 이 순서로 하세요.

### 1. 전원을 뽑고 30초 기다리기

공유기와 모뎀 전원을 모두 뽑고 30초를 셉니다.

### 2. 모뎀 먼저 켜기

불이 다 들어올 때까지 기다립니다.

### 3. 그다음 공유기 켜기

모뎀이 바깥 길을 먼저 연결해야, 공유기가 그 길을 나눠 줄 수 있기 때문이에요.

랜선이 헐거워지지 않았는지도 꼭 눌러서 확인하세요. 의외로 이게 원인인 경우가 많습니다.

## 3. ping으로 어디서 끊겼는지 찾기

ping은 명령 창에 ping과 주소를 치면, 그 주소까지 신호가 다녀오는지 알려 줍니다. 이걸로 길을 따라가 볼 수 있어요.

- **ping 192.168.0.1 (공유기 주소 예시)**

  이게 되면 집 안 연결은 정상입니다.

- **ping 8.8.8.8**

  이게 안 되면 집 밖, 통신사 쪽에서 끊긴 것입니다.

- **8.8.8.8은 되는데 사이트 이름으로만 안 될 때**

  네트워크 기초에서 배운 DNS 문제예요. 사이트 이름을 숫자 주소로 바꿔 주는 전화번호부가 고장 난 셈입니다. 이럴 땐 공유기 재시작으로 해결되는 경우가 많아요.

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="내 기기에서 공유기, 통신사 바깥, 사이트 이름 순으로 ping을 보낸다. 공유기 ping이 되면 집 안은 정상, 8.8.8.8이 안 되면 통신사 쪽 문제, 8.8.8.8은 되는데 사이트 이름만 안 되면 DNS 문제다">
  <defs>
    <marker id="home-ep10-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep10-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② ping으로 길을 따라가며 끊긴 곳 찾기</text>
  <rect x="10" y="50" width="130" height="64" rx="8" class="sk-box"/>
  <text x="75" y="78" text-anchor="middle" class="sk-label">내 기기</text>
  <text x="75" y="98" text-anchor="middle" class="sk-sub">명령 창</text>
  <path d="M142,82 L198,82" class="sk-line-accent" marker-end="url(#home-ep10-a2)"/>
  <rect x="200" y="50" width="150" height="64" rx="8" class="sk-box"/>
  <text x="275" y="76" text-anchor="middle" class="sk-label">공유기</text>
  <text x="275" y="98" text-anchor="middle" class="sk-mono">192.168.0.1</text>
  <path d="M352,82 L408,82" class="sk-line-accent" marker-end="url(#home-ep10-a2)"/>
  <rect x="410" y="50" width="130" height="64" rx="8" class="sk-box"/>
  <text x="475" y="76" text-anchor="middle" class="sk-label">집 밖</text>
  <text x="475" y="98" text-anchor="middle" class="sk-mono">8.8.8.8</text>
  <path d="M542,82 L588,82" class="sk-line-accent" marker-end="url(#home-ep10-a2)"/>
  <rect x="590" y="50" width="120" height="64" rx="8" class="sk-box"/>
  <text x="650" y="76" text-anchor="middle" class="sk-label">사이트 이름</text>
  <text x="650" y="98" text-anchor="middle" class="sk-sub">DNS</text>
  <rect x="200" y="140" width="150" height="46" rx="8" class="sk-box-accent"/>
  <text x="275" y="160" text-anchor="middle" class="sk-label">되면 집 안 정상</text>
  <text x="275" y="177" text-anchor="middle" class="sk-sub">다음 칸으로</text>
  <rect x="410" y="140" width="130" height="46" rx="8" class="sk-box-muted"/>
  <text x="475" y="160" text-anchor="middle" class="sk-label">안 되면</text>
  <text x="475" y="177" text-anchor="middle" class="sk-sub">통신사 쪽 끊김</text>
  <rect x="590" y="140" width="120" height="46" rx="8" class="sk-box-muted"/>
  <text x="650" y="160" text-anchor="middle" class="sk-label">여기만 안 되면</text>
  <text x="650" y="177" text-anchor="middle" class="sk-sub">DNS 문제</text>
  <text x="0" y="226" class="sk-sub">DNS는 사이트 이름을 숫자 주소로 바꿔 주는 전화번호부 — 공유기 재시작으로 풀리는 경우가 많다.</text>
</svg>
<figcaption>ping을 안쪽에서 바깥쪽으로 한 칸씩 보내면, 처음 막히는 곳이 문제의 위치다.</figcaption>
</figure>

## 4. 고객센터에 정확히 말하기

여기까지 해도 안 되면 그때 통신사 고객센터에 전화합니다. 오늘 확인한 걸 그대로 말하면 훨씬 빨라요. 예를 들면 이렇게요.

> 모든 기기가 안 되고, 모뎀 불이 빨간색이고, 재시작해도 같고, 공유기까지는 핑이 되는데 바깥으로는 안 돼요.

상담원이 같은 걸 다시 묻지 않아도 되니, 통화도 짧아집니다.

<figure class="sketch">
<svg viewBox="0 0 720 210" role="img" aria-label="점검 순서는 한 대인지 전부인지, 불빛과 30초 재시작, ping으로 범위 좁히기이고, 마지막으로 확인한 내용을 그대로 고객센터에 말한다">
  <defs>
    <marker id="home-ep10-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep10-a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 고객센터 전화 전 5분 점검 순서</text>
  <rect x="10" y="60" width="150" height="70" rx="8" class="sk-box"/>
  <text x="85" y="88" text-anchor="middle" class="sk-label">한 대? 전부?</text>
  <text x="85" y="108" text-anchor="middle" class="sk-sub">범위 절반으로</text>
  <path d="M162,95 L188,95" class="sk-line" marker-end="url(#home-ep10-m3)"/>
  <rect x="190" y="60" width="150" height="70" rx="8" class="sk-box"/>
  <text x="265" y="88" text-anchor="middle" class="sk-label">불빛 · 30초</text>
  <text x="265" y="108" text-anchor="middle" class="sk-sub">모뎀 먼저 켜기</text>
  <path d="M342,95 L368,95" class="sk-line" marker-end="url(#home-ep10-m3)"/>
  <rect x="370" y="60" width="150" height="70" rx="8" class="sk-box"/>
  <text x="445" y="88" text-anchor="middle" class="sk-label">ping</text>
  <text x="445" y="108" text-anchor="middle" class="sk-sub">끊긴 곳 찾기</text>
  <path d="M522,95 L548,95" class="sk-line-accent" marker-end="url(#home-ep10-a3)"/>
  <rect x="550" y="60" width="160" height="70" rx="8" class="sk-box-accent"/>
  <text x="630" y="88" text-anchor="middle" class="sk-label">고객센터</text>
  <text x="630" y="108" text-anchor="middle" class="sk-sub">확인한 내용 그대로</text>
  <rect x="10" y="156" width="700" height="34" rx="8" class="sk-box-muted"/>
  <text x="360" y="178" text-anchor="middle" class="sk-sub">전화는 맨 마지막 — 확인한 걸 말하면 상담원이 같은 걸 다시 묻지 않아요</text>
</svg>
<figcaption>전화기를 들기 전에 범위를 좁혀 두면 통화가 짧아진다.</figcaption>
</figure>

이 시리즈에서는 와이파이 속도부터 공유기 자리, 보안, 게임, 공용 와이파이, 그리고 오늘의 점검 순서까지 함께 봤어요. 열 편을 함께해 주셔서 감사합니다. 이제 웬만한 문제는 직접 해결할 수 있어요.

## 한 줄 정리

> **한 대? 전부?** → 불빛·30초 재시작 → **ping**으로 범위 좁히기 → 고객센터
{: .prompt-info }

## 퀴즈

1. 공유기 ping은 되는데 8.8.8.8 ping이 안 되면? (내 기기 문제 / 집 밖 통신사 쪽 문제)
2. 재시작할 때 먼저 켜는 것은? (모뎀 / 공유기)

<details markdown="1">
<summary>정답 보기</summary>

1. **집 밖 통신사 쪽 문제** — 집 안 길은 멀쩡하고 바깥 길이 막힌 거예요.
2. **모뎀** — 바깥과 연결되는 모뎀이 준비된 뒤 공유기를 켜요.

</details>

## 집에서 해보기: 우리 집 인터넷 비상 카드 만들기

명령 창(터미널)에서 차례로 해 보세요. Windows와 Mac 모두 같습니다.

1. `ping 192.168.0.1`
2. `ping 8.8.8.8`
3. `nslookup naver.com`

그리고 공유기 주소, 통신사 고객센터 번호, 오늘 배운 점검 순서를 종이에 적어서 공유기 옆에 붙여 두세요.

> 평소 모뎀과 공유기의 불빛을 휴대폰으로 한 장 찍어 두면, 문제가 생겼을 때 비교하기 쉬워요.
{: .prompt-tip }

## 다음 편

- 우리 집 인터넷 해결사 EP.11 — 다음 시리즈 예고 (발행 예정)
  다음 시리즈에서도 생활 속 IT를 하나씩 풀어 볼게요.

- 시리즈 전체 목록: [우리 집 인터넷 해결사](/categories/우리-집-인터넷-해결사/)
