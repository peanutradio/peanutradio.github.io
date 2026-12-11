---
title: "우리 집 인터넷 해결사 EP.07 — 게임 핑·랙 줄이는 법"
date: 2026-12-11 08:15:00 +0900
categories: [Video Lectures, 우리 집 인터넷 해결사]
tags: [networking, lecture, hands-on]
description: 속도는 빠른데 게임이 끊기는 이유와 핑·지터·패킷 손실, ping 명령으로 재는 법, 핑 줄이는 다섯 가지를 정리한 약 4분 강의와 정리.
---

**게임은 속도(차선 수)보다 핑(길의 길이)이 중요합니다. 랜선, 5기가, 다운로드 멈추기, QoS, 가까운 서버로 핑을 줄이세요.** 속도 측정은 500메가인데 게임이 순간이동하듯 끊기는 이유를 풀어 봅니다. 약 4분, 4개 챕터의 강의예요.

> 소리를 켜고 보세요. 약 4분짜리 영상입니다.
{: .prompt-tip }

## 강의 보기

{% include embed/youtube.html id='iQLph8HBQq8' %}

> 📺 **Peanut Radio AI** 유튜브 채널에서 보기: [채널](https://www.youtube.com/channel/UCvVodonuWF9nFdEJBGZ6vUg) · [우리 집 인터넷 해결사 재생목록](https://www.youtube.com/playlist?list=PLal6KLO_znWs) — 구독하면 새 강의를 먼저 받아 볼 수 있어요.
{: .prompt-info }

## 오늘의 질문

> 속도 측정은 500메가인데, 게임은 왜 순간이동하듯 끊길까요?

빠르기와 반응은 다른 이야기입니다. 지난 6편에서는 관리자 비밀번호부터 게스트 와이파이까지 공유기 보안을 점검했어요. 이번에는 끊김의 진짜 원인을 봅니다.

| 챕터 | 내용 |
|---|---|
| 1. 빠르기와 반응은 달라요 | 속도는 차선 수, 핑은 도로의 길이 |
| 2. 지터와 패킷 손실 | 들쭉날쭉한 핑, 중간에 사라지는 신호 |
| 3. 직접 재 보기: ping 명령 | 윈도우·맥에서 ping 8.8.8.8 |
| 4. 핑 줄이는 다섯 가지 | 랜선, 5기가, 다운로드 멈춤, QoS, 가까운 서버 |

## 1. 빠르기와 반응은 달라요

속도는 한 번에 얼마나 많이 보내느냐, 즉 도로의 차선 수입니다. 핑은 갔다 오는 데 걸리는 시간, 도로의 길이예요. 차선이 넓어도 길이 길면 도착까지 시간이 걸립니다.

게임은 큰 파일이 아니라 작은 신호를 아주 자주 주고받습니다. 그래서 차선보다 길이, 즉 핑이 중요해요. 보통 핑이 수십 밀리초 안쪽이면 쾌적하고, 백 밀리초를 넘으면 느껴지기 시작합니다. 게임 서버가 멀리 있으면 차선이 아무리 넓어도 왕복 시간은 줄지 않아요.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="속도는 도로의 차선 수, 핑은 도로의 길이다. 차선이 넓어도 길이 길면 왕복 시간이 길어진다">
  <defs>
    <marker id="home-ep07-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep07-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 속도는 차선 수, 핑은 길이</text>
  <rect x="10" y="60" width="130" height="70" rx="8" class="sk-box"/>
  <text x="75" y="90" text-anchor="middle" class="sk-label">내 컴퓨터</text>
  <text x="75" y="110" text-anchor="middle" class="sk-sub">게임 기기</text>
  <rect x="580" y="60" width="130" height="70" rx="8" class="sk-box"/>
  <text x="645" y="90" text-anchor="middle" class="sk-label">게임 서버</text>
  <text x="645" y="110" text-anchor="middle" class="sk-sub">멀수록 오래 걸림</text>
  <path d="M142,84 L578,84" class="sk-line-accent" marker-end="url(#home-ep07-a1)"/>
  <path d="M578,108 L142,108" class="sk-line" marker-end="url(#home-ep07-m1)"/>
  <text x="360" y="76" text-anchor="middle" class="sk-sub">갔다가</text>
  <text x="360" y="126" text-anchor="middle" class="sk-sub">돌아오는 시간 = 핑</text>
  <rect x="10" y="164" width="330" height="48" rx="8" class="sk-box-muted"/>
  <text x="175" y="184" text-anchor="middle" class="sk-label">속도 = 차선 수</text>
  <text x="175" y="202" text-anchor="middle" class="sk-sub">한 번에 얼마나 많이</text>
  <rect x="380" y="164" width="330" height="48" rx="8" class="sk-box-accent"/>
  <text x="545" y="184" text-anchor="middle" class="sk-label">핑 = 도로의 길이</text>
  <text x="545" y="202" text-anchor="middle" class="sk-sub">게임은 이쪽이 중요</text>
</svg>
<figcaption>게임에서는 차선을 넓히는 것보다 길을 짧게 만드는 것이 중요하다.</figcaption>
</figure>

## 2. 지터와 패킷 손실

핑이 들쭉날쭉한 것을 지터라고 합니다. 평균이 낮아도 갑자기 튀면 캐릭터가 순간이동해요. 평균은 20밀리초인데 가끔 100을 넘게 튀는 식입니다.

패킷 손실은 보낸 신호가 중간에 사라지는 것입니다. 1퍼센트만 잃어도 게임이 끊기는 느낌이 들어요. 와이파이는 간섭 때문에 지터와 손실이 생기기 쉽습니다.

그래서 평균 핑만 보지 말고, 숫자가 얼마나 고른지도 봐야 합니다.

## 3. 직접 재 보기: ping 명령

컴퓨터에서 직접 잴 수 있습니다.

- **윈도우**

  명령 창에 `ping 8.8.8.8 -t` 를 입력합니다.

- **맥**

  터미널에 `ping 8.8.8.8` 을 입력합니다.

8.8.8.8은 누구나 쓸 수 있는 공개 서버 주소라서 시험용으로 좋아요. `time` 뒤 숫자가 핑입니다. 숫자가 고르게 나오는지, 가끔 요청 시간 초과가 뜨는지 보세요. 끝낼 때는 컨트롤 C를 누르면 됩니다. 와이파이일 때와 랜선일 때를 각각 재 보면 차이가 바로 보여요.

<figure class="sketch">
<svg viewBox="0 0 720 210" role="img" aria-label="ping 결과에서 time 숫자가 고르면 안정적이고, 숫자가 튀거나 요청 시간 초과가 뜨면 지터나 패킷 손실을 의심한다">
  <defs>
    <marker id="home-ep07-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② ping 결과, 이렇게 읽는다</text>
  <rect x="10" y="40" width="200" height="64" rx="8" class="sk-box"/>
  <text x="110" y="66" text-anchor="middle" class="sk-mono">ping 8.8.8.8</text>
  <text x="110" y="88" text-anchor="middle" class="sk-sub">끝낼 때는 Ctrl+C</text>
  <path d="M212,72 L268,72" class="sk-line" marker-end="url(#home-ep07-m2)"/>
  <rect x="270" y="40" width="200" height="64" rx="8" class="sk-box-accent"/>
  <text x="370" y="66" text-anchor="middle" class="sk-label">time 뒤 숫자</text>
  <text x="370" y="88" text-anchor="middle" class="sk-sub">이것이 핑</text>
  <path d="M472,72 L508,72" class="sk-line" marker-end="url(#home-ep07-m2)"/>
  <rect x="510" y="40" width="200" height="64" rx="8" class="sk-box"/>
  <text x="610" y="66" text-anchor="middle" class="sk-label">숫자가 고른가?</text>
  <text x="610" y="88" text-anchor="middle" class="sk-sub">가끔 튀나, 시간 초과는?</text>
  <rect x="10" y="130" width="340" height="60" rx="8" class="sk-box"/>
  <text x="180" y="156" text-anchor="middle" class="sk-label">고르게 나온다</text>
  <text x="180" y="176" text-anchor="middle" class="sk-sub">연결이 안정적</text>
  <rect x="370" y="130" width="340" height="60" rx="8" class="sk-box-muted"/>
  <text x="540" y="156" text-anchor="middle" class="sk-label">튀거나 시간 초과가 뜬다</text>
  <text x="540" y="176" text-anchor="middle" class="sk-sub">지터·패킷 손실 의심</text>
</svg>
<figcaption>평균 숫자보다, 숫자가 얼마나 고른지가 끊김을 가른다.</figcaption>
</figure>

## 4. 핑 줄이는 다섯 가지

### 1. 랜선으로 연결하기

가능하면 랜선으로 연결하세요. 가장 효과가 큽니다.

### 2. 와이파이라면 공유기 가까이에서 5기가로

랜선이 어렵다면 공유기 가까이에서 5기가 와이파이를 쓰세요.

### 3. 다른 기기의 큰 다운로드 멈추기

게임하는 동안 다른 기기의 큰 다운로드나 업데이트를 멈춰 주세요.

### 4. 공유기 QoS 설정하기

공유기에 QoS 기능이 있다면 게임 기기를 우선으로 설정하세요. QoS는 공유기가 줄을 세워서 게임 신호를 먼저 보내 주는 기능입니다.

### 5. 가까운 지역 서버 고르기

게임 안에서 가까운 지역 서버를 고르세요. 거리가 멀면 핑은 줄일 수 없습니다.

다섯 가지 중 랜선 하나만 바꿔도 체감이 크게 달라집니다.

<figure class="sketch">
<svg viewBox="0 0 720 200" role="img" aria-label="핑을 줄이는 다섯 가지: 랜선 연결, 5기가 와이파이, 다운로드 멈추기, QoS 설정, 가까운 서버 선택. 이 중 랜선이 가장 효과가 크다">
  <text x="0" y="14" class="sk-title">③ 핑 줄이는 다섯 가지</text>
  <rect x="10" y="44" width="132" height="110" rx="8" class="sk-box-accent"/>
  <text x="76" y="80" text-anchor="middle" class="sk-label">① 랜선</text>
  <text x="76" y="104" text-anchor="middle" class="sk-sub">가장 효과가 큼</text>
  <text x="76" y="124" text-anchor="middle" class="sk-sub">간섭을 없앰</text>
  <rect x="150" y="44" width="132" height="110" rx="8" class="sk-box"/>
  <text x="216" y="80" text-anchor="middle" class="sk-label">② 5기가</text>
  <text x="216" y="104" text-anchor="middle" class="sk-sub">공유기 가까이에서</text>
  <rect x="290" y="44" width="132" height="110" rx="8" class="sk-box"/>
  <text x="356" y="80" text-anchor="middle" class="sk-label">③ 다운로드</text>
  <text x="356" y="104" text-anchor="middle" class="sk-sub">큰 다운로드·</text>
  <text x="356" y="122" text-anchor="middle" class="sk-sub">업데이트 멈춤</text>
  <rect x="430" y="44" width="132" height="110" rx="8" class="sk-box"/>
  <text x="496" y="80" text-anchor="middle" class="sk-label">④ QoS</text>
  <text x="496" y="104" text-anchor="middle" class="sk-sub">게임 기기를</text>
  <text x="496" y="122" text-anchor="middle" class="sk-sub">먼저 보내 줌</text>
  <rect x="570" y="44" width="140" height="110" rx="8" class="sk-box"/>
  <text x="640" y="80" text-anchor="middle" class="sk-label">⑤ 서버</text>
  <text x="640" y="104" text-anchor="middle" class="sk-sub">가까운 지역 고르기</text>
  <text x="360" y="184" text-anchor="middle" class="sk-sub">랜선 하나만 바꿔도 체감이 크게 달라져요</text>
</svg>
<figcaption>다섯 가지를 다 할 필요는 없고, 랜선 하나만으로도 체감이 달라진다.</figcaption>
</figure>

## 한 줄 정리

> **게임은 속도보다 핑이 중요합니다.** 랜선 · 5기가 · 다운로드 멈춤 · QoS · 가까운 서버.
{: .prompt-info }

## 퀴즈

1. 신호가 갔다 오는 시간을 뜻하는 말은? (핑 / 다운로드)
2. 핑을 줄이는 가장 효과 큰 방법은? (랜선 연결 / 요금제 올리기)

<details markdown="1">
<summary>정답 보기</summary>

1. **핑** — 밀리초(ms)로 재고, 작을수록 좋아요.
2. **랜선 연결** — 와이파이 간섭을 통째로 없애요.

</details>

## 집에서 해보기: 와이파이 vs 랜선 핑 비교

와이파이와 랜선에서 각각 30초씩 ping을 재 보세요.

1. 윈도우는 명령 창에 `ping 8.8.8.8 -t`, 맥은 터미널에 `ping 8.8.8.8` 을 입력합니다.
2. 30초쯤 지나면 Ctrl+C로 멈추고, `time` 숫자가 얼마나 고른지 와이파이와 랜선을 비교해 보세요.

> 평균보다 숫자가 고르게 나오는지가 핵심입니다.
{: .prompt-tip }

## 다음 편

- [우리 집 인터넷 해결사 EP.08 — 기기가 20대 넘을 때 생기는 일](/posts/home-ep08-many-devices/)
  집에 기기가 스무 대를 넘을 때 생기는 일, IP 충돌과 고정 IP를 알아봅니다.

- 시리즈 전체 목록: [우리 집 인터넷 해결사](/categories/우리-집-인터넷-해결사/)
