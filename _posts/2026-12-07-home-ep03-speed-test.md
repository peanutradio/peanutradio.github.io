---
title: "우리 집 인터넷 해결사 EP.03 — 인터넷 속도 측정, 제대로 읽는 법"
date: 2026-12-07 08:15:00 +0900
categories: [Video Lectures, 우리 집 인터넷 해결사]
tags: [networking, hands-on, lecture]
description: 속도 측정의 세 숫자, Mbps를 MB/s로 바꾸는 법, 랜선·와이파이 비교, 최저보장속도를 정리한 약 4분 강의와 정리.
---

**500메가 인터넷인데 파일이 1초에 60메가밖에 안 받아져도 고장이 아닙니다. 요금제 숫자를 8로 나누면 파일 받는 속도가 나와요.** 속도 측정 결과의 세 숫자와 단위 환산, 랜선·와이파이 비교, 최저보장속도까지 다룹니다. 약 4분, 4개 챕터의 강의예요.

> 소리를 켜고 보세요. 약 4분짜리 영상입니다.
{: .prompt-tip }

## 강의 보기

{% include embed/youtube.html id='Tq3i4zyAhoc' %}

> 📺 **Peanut Radio AI** 유튜브 채널에서 보기: [채널](https://www.youtube.com/channel/UCvVodonuWF9nFdEJBGZ6vUg) · [우리 집 인터넷 해결사 재생목록](https://www.youtube.com/playlist?list=PLal6KLO_znWs) — 구독하면 새 강의를 먼저 받아 볼 수 있어요.
{: .prompt-info }

## 오늘의 질문

> 500메가 인터넷인데, 파일은 왜 1초에 60메가밖에 안 받아질까요?

사실 고장이 아닙니다. 지난 2편에서는 공유기를 집 가운데, 높은 곳에 두면 빨라진다는 걸 배웠어요. 이번에는 그 속도를 제대로 읽는 법입니다.

| 챕터 | 내용 |
|---|---|
| 1. 속도 측정 결과의 세 숫자 (00:21) | 다운로드·업로드·핑이 각각 뜻하는 것 |
| 2. Mbps와 MB/s, 8로 나누세요 (01:04) | 요금제 단위와 파일 크기 단위의 차이 |
| 3. 랜선과 와이파이를 둘 다 재야 하는 이유 (01:42) | 느린 원인이 통신사인지 와이파이인지 가르기 |
| 4. 너무 느리면, 최저보장속도 (02:14) | 기록을 남겨 통신사와 이야기하기 |

## 1. 속도 측정 결과의 세 숫자

속도를 재면 숫자가 세 개 나옵니다. 측정을 시작하면 숫자가 올라가다가 멈추는데, 멈춘 숫자가 결과예요.

- **다운로드**

  받는 속도입니다. 영상 보기나 파일 받기에서 중요해요.

- **업로드**

  보내는 속도입니다. 사진 올리기나 영상 통화 때 중요합니다.

- **핑**

  신호가 다녀오는 시간입니다. 게임이나 화상 회의에서 중요해요.

숫자가 클수록 좋은 건 다운로드와 업로드, 작을수록 좋은 건 핑입니다. 세 숫자 중 무엇이 중요한지는 내가 인터넷으로 뭘 하느냐에 달려 있어요.

<figure class="sketch">
<svg viewBox="0 0 720 200" role="img" aria-label="속도 측정 결과의 세 숫자. 다운로드는 받는 속도로 클수록 좋고, 업로드는 보내는 속도로 클수록 좋고, 핑은 신호가 다녀오는 시간으로 작을수록 좋다">
  <text x="0" y="14" class="sk-title">① 측정 결과의 세 숫자</text>
  <rect x="10" y="44" width="215" height="130" rx="8" class="sk-box"/>
  <text x="117" y="74" text-anchor="middle" class="sk-label">다운로드</text>
  <text x="117" y="98" text-anchor="middle" class="sk-sub">받는 속도</text>
  <text x="117" y="118" text-anchor="middle" class="sk-sub">영상 보기 · 파일 받기</text>
  <text x="117" y="152" text-anchor="middle" class="sk-mono">클수록 좋음</text>
  <rect x="252" y="44" width="215" height="130" rx="8" class="sk-box"/>
  <text x="359" y="74" text-anchor="middle" class="sk-label">업로드</text>
  <text x="359" y="98" text-anchor="middle" class="sk-sub">보내는 속도</text>
  <text x="359" y="118" text-anchor="middle" class="sk-sub">사진 올리기 · 영상 통화</text>
  <text x="359" y="152" text-anchor="middle" class="sk-mono">클수록 좋음</text>
  <rect x="494" y="44" width="216" height="130" rx="8" class="sk-box-accent"/>
  <text x="602" y="74" text-anchor="middle" class="sk-label">핑</text>
  <text x="602" y="98" text-anchor="middle" class="sk-sub">신호가 다녀오는 시간</text>
  <text x="602" y="118" text-anchor="middle" class="sk-sub">게임 · 화상 회의</text>
  <text x="602" y="152" text-anchor="middle" class="sk-mono">작을수록 좋음</text>
</svg>
<figcaption>세 숫자 중 핑만 거꾸로다 — 다운로드·업로드는 클수록, 핑은 작을수록 좋다.</figcaption>
</figure>

## 2. Mbps와 MB/s, 8로 나누세요

인터넷 요금제의 '메가'는 메가비피에스(Mbps), 1초에 몇 백만 비트가 가는지를 뜻합니다. 반면 파일 크기는 메가바이트(MB)로 셉니다. 1바이트는 8비트라서, 8로 나누면 돼요.

그래서 요금제의 숫자와 다운로드 창의 숫자는 단위부터 다릅니다. 500메가 인터넷이면 1초에 최대 약 62메가바이트예요. 60메가바이트씩 받아진다면 아주 잘 나오는 겁니다.

앞으로 다운로드 창에 메가바이트가 보이면, 8을 곱해서 요금제와 비교해 보세요.

<figure class="sketch">
<svg viewBox="0 0 720 210" role="img" aria-label="요금제의 Mbps를 8로 나누면 파일 받는 속도 MB/s가 되고, 반대로 MB/s에 8을 곱하면 요금제와 비교할 수 있다. 예: 500Mbps는 약 62MB/s">
  <defs>
    <marker id="home-ep03-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep03-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 요금제 속도 ÷ 8 = 파일 속도</text>
  <rect x="10" y="50" width="240" height="90" rx="8" class="sk-box"/>
  <text x="130" y="82" text-anchor="middle" class="sk-label">요금제 (Mbps)</text>
  <text x="130" y="104" text-anchor="middle" class="sk-sub">1초에 몇 백만 비트</text>
  <text x="130" y="124" text-anchor="middle" class="sk-mono">500 Mbps</text>
  <path d="M254,82 L466,82" class="sk-line-accent" marker-end="url(#home-ep03-a1)"/>
  <text x="360" y="72" text-anchor="middle" class="sk-label">÷ 8</text>
  <path d="M466,110 L254,110" class="sk-line" marker-end="url(#home-ep03-m1)"/>
  <text x="360" y="130" text-anchor="middle" class="sk-sub">× 8 (비교할 때)</text>
  <rect x="470" y="50" width="240" height="90" rx="8" class="sk-box-accent"/>
  <text x="590" y="82" text-anchor="middle" class="sk-label">파일 속도 (MB/s)</text>
  <text x="590" y="104" text-anchor="middle" class="sk-sub">다운로드 창의 메가바이트</text>
  <text x="590" y="124" text-anchor="middle" class="sk-mono">최대 약 62 MB/s</text>
  <rect x="10" y="164" width="700" height="34" rx="8" class="sk-box-muted"/>
  <text x="360" y="186" text-anchor="middle" class="sk-sub">1바이트 = 8비트 → 60 MB/s가 나오면 500메가 인터넷이 아주 잘 나오는 것</text>
</svg>
<figcaption>숫자가 작아 보여도 고장이 아니다 — 단위가 다를 뿐이다.</figcaption>
</figure>

## 3. 랜선과 와이파이를 둘 다 재야 하는 이유

와이파이로만 재면, 느린 게 통신사 탓인지 와이파이 탓인지 알 수 없습니다. 그래서 노트북을 공유기에 랜선으로 연결해서 한 번, 와이파이로 한 번 재 보세요.

랜선은 전파가 아니라 선으로 바로 이어지니까, 벽이나 거리의 영향을 받지 않아요.

- **랜선도 느리면**

  통신사나 회선 쪽을 의심합니다.

- **랜선만 빠르면**

  우리 집 와이파이 문제예요.

같은 자리, 같은 시간에 재야 비교가 정확합니다.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="같은 자리 같은 시간에 랜선과 와이파이로 각각 속도를 잰다. 랜선도 느리면 통신사나 회선 문제, 랜선만 빠르면 우리 집 와이파이 문제">
  <defs>
    <marker id="home-ep03-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="home-ep03-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 랜선과 와이파이, 둘 다 재서 원인 가르기</text>
  <rect x="10" y="80" width="170" height="70" rx="8" class="sk-box"/>
  <text x="95" y="108" text-anchor="middle" class="sk-label">같은 자리·같은 시간</text>
  <text x="95" y="128" text-anchor="middle" class="sk-sub">노트북으로 두 번 측정</text>
  <path d="M182,100 L258,66" class="sk-line" marker-end="url(#home-ep03-m2)"/>
  <path d="M182,130 L258,164" class="sk-line" marker-end="url(#home-ep03-m2)"/>
  <rect x="260" y="40" width="160" height="52" rx="8" class="sk-box"/>
  <text x="340" y="64" text-anchor="middle" class="sk-label">랜선으로 측정</text>
  <text x="340" y="82" text-anchor="middle" class="sk-sub">벽·거리 영향 없음</text>
  <rect x="260" y="138" width="160" height="52" rx="8" class="sk-box"/>
  <text x="340" y="162" text-anchor="middle" class="sk-label">와이파이로 측정</text>
  <text x="340" y="180" text-anchor="middle" class="sk-sub">전파로 연결</text>
  <path d="M422,66 L488,66" class="sk-line" marker-end="url(#home-ep03-m2)"/>
  <path d="M422,164 L488,164" class="sk-line-accent" marker-end="url(#home-ep03-a2)"/>
  <rect x="490" y="40" width="220" height="52" rx="8" class="sk-box"/>
  <text x="600" y="64" text-anchor="middle" class="sk-label">랜선도 느리다</text>
  <text x="600" y="82" text-anchor="middle" class="sk-sub">→ 통신사·회선</text>
  <rect x="490" y="138" width="220" height="52" rx="8" class="sk-box-accent"/>
  <text x="600" y="162" text-anchor="middle" class="sk-label">랜선만 빠르다</text>
  <text x="600" y="180" text-anchor="middle" class="sk-sub">→ 우리 집 와이파이</text>
</svg>
<figcaption>한 번만 재면 원인을 모른다 — 두 번 재면 통신사 탓인지 와이파이 탓인지 갈린다.</figcaption>
</figure>

## 4. 너무 느리면, 최저보장속도

국내 인터넷 요금제에는 최저보장속도가 있습니다. 그보다 계속 느리면 요금을 깎아 주는 제도예요. 요금제 안내나 가입 서류에 최저 속도가 적혀 있는 경우가 많습니다.

통신사가 안내하는 공식 측정 사이트에서, 랜선으로 여러 번 재서 기록을 남기는 게 중요해요. 정확한 기준과 신청 방법은 통신사마다 조금씩 달라서, 고객센터나 약관을 꼭 확인하세요.

> 기록이 쌓이면, 통신사와 이야기할 때 든든한 근거가 됩니다.
{: .prompt-tip }

## 한 줄 정리

> **요금제 Mbps ÷ 8 = 파일 속도 MB/s.** 원인을 찾을 땐 **랜선과 와이파이를 둘 다** 재 보세요.
{: .prompt-info }

## 퀴즈

1. 100Mbps 인터넷은 1초에 최대 몇 MB를 받을까요? (약 12MB / 약 100MB)
2. 게임할 때 가장 중요한 숫자는? (다운로드 / 핑)

<details markdown="1">
<summary>정답 보기</summary>

1. **약 12MB** — 100 ÷ 8 = 12.5, 약 12메가바이트예요.
2. **핑** — 핑은 반응 속도예요. 작을수록 좋아요.

</details>

## 집에서 해보기: 랜선·와이파이 속도 비교표 만들기

휴대폰이나 컴퓨터 브라우저면 충분합니다. Windows와 Mac 모두 fast.com에서 '자세한 정보 보기'를 누르면 됩니다.

1. 랜선으로 한 번, 와이파이로 한 번 속도를 재 보세요.
2. 두 숫자를 메모해 두세요. 두 숫자의 차이가 우리 집 와이파이의 실력입니다.

> 같은 시간대에 랜선 1회, 와이파이 1회. 숫자를 메모해 두면 7편과 10편에서 다시 써요.
{: .prompt-tip }

## 다음 편

- [우리 집 인터넷 해결사 EP.04 — 2.4GHz vs 5GHz vs 6GHz, 뭘 골라야?](/posts/home-ep04-wifi-bands/)
  와이파이 이름 뒤에 붙은 5G, 그리고 새로 나온 6기가헤르츠까지 정리해 봐요.

- 시리즈 전체 목록: [우리 집 인터넷 해결사](/categories/우리-집-인터넷-해결사/)
