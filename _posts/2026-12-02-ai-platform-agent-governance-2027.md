---
title: "에이전트는 늘어나는데 관리는 비어 있다 — 글로벌 리서치로 본 'AI 플랫폼'이 필요한 이유"
date: 2026-12-02 16:26:00 +0900
categories: [AI Agent]
tags: [ai-agent, governance, finops, gartner, forrester, seminar]
description: AI 에이전트 운영 웨비나 발표를 듣고 정리했다. 가트너·포레스터·BCG·맥킨지 등 2026년 하반기 리서치 숫자로 본 AI 에이전트 운영의 빈칸과 2027년에 답해야 할 세 가지 질문(가시성·통제·성과).
---

AI 에이전트 운영을 주제로 한 웨비나에서 발표 하나를 들었다. 가트너, 포레스터, BCG, 맥킨지 같은 글로벌 리서치 회사가 최근 6개월 사이에 낸 보고서 숫자를 묶어서 **"왜 지금 AI 플랫폼(운영 계층)이 필요한가"** 를 설명하는 발표였다.
녹음과 슬라이드를 다시 보면서 내 말로 정리했다. 그림은 슬라이드를 옮기지 않고 우리 블로그 스케치로 새로 그렸고, **그림마다 아래에 원 출처를 적었다.**

결론부터 쓰면 이렇다.

> **에이전트를 쓰는 속도는 빨라지는데, 그것을 보고·통제하고·성과를 재는 체계는 아직 비어 있다. 2027년의 경쟁은 "어떤 모델을 쓰나"가 아니라 "모델 바깥의 운영 계층을 갖췄나"로 옮겨 간다.**
{: .prompt-tip }

숫자는 발표 슬라이드에 적힌 값과 출처를 그대로 옮겼다. 원 보고서를 내가 전부 직접 열어 본 것은 아니라서, 회사 보고에 쓰려면 아래 출처의 원문을 한 번 더 확인하는 것을 권한다.
{: .prompt-info }

### 🎬 영상으로 보기

이 글의 내용을 5분 영상으로 정리했다.

{% include embed/youtube.html id='pb42wgUGGVQ' %}

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="발표 전체 흐름. 사용 확대, 관리 공백, 통제 계층, 세 가지 질문 순서">
  <defs>
    <marker id="ap0-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/></marker>
    <marker id="ap0-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/></marker>
  </defs>
  <text x="0" y="14" class="sk-title">이 글의 흐름 한 장</text>
  <rect x="10" y="40" width="160" height="96" rx="10" class="sk-box"/>
  <text x="90" y="78" text-anchor="middle" class="sk-label">사용 확대</text>
  <text x="90" y="104" text-anchor="middle" class="sk-sub">에이전트가 빠르게 늘어난다</text>
  <path d="M172,88 L186,88" class="sk-line-accent" marker-end="url(#ap0-a)"/>
  <rect x="190" y="40" width="160" height="96" rx="10" class="sk-box"/>
  <text x="270" y="78" text-anchor="middle" class="sk-label">관리 공백</text>
  <text x="270" y="104" text-anchor="middle" class="sk-sub">보안·데이터·비용이 따로 논다</text>
  <path d="M352,88 L366,88" class="sk-line-accent" marker-end="url(#ap0-a)"/>
  <rect x="370" y="40" width="160" height="96" rx="10" class="sk-box"/>
  <text x="450" y="78" text-anchor="middle" class="sk-label">통제 계층</text>
  <text x="450" y="104" text-anchor="middle" class="sk-sub">모델 바깥 운영 층이 핵심</text>
  <path d="M532,88 L546,88" class="sk-line-accent" marker-end="url(#ap0-a)"/>
  <rect x="550" y="40" width="160" height="96" rx="10" class="sk-box-accent"/>
  <text x="630" y="78" text-anchor="middle" class="sk-label">세 가지 질문</text>
  <text x="630" y="104" text-anchor="middle" class="sk-sub">가시성 · 통제 · 성과</text>
  <text x="360" y="170" text-anchor="middle" class="sk-sub">발표 흐름: 숫자로 문제를 보여 주고, 해법의 방향을 세 가지 질문으로 묶는다</text>

  <line x1="0" y1="200" x2="720" y2="200" class="sk-box-muted"/>
  <text x="0" y="220" class="sk-sub">출처: AI 에이전트 운영 웨비나 발표(2026) 구성을 내가 다시 정리</text>
</svg>
<figcaption>에이전트가 늘어나는 속도를 관리 체계가 못 따라가고 있다는 것이 발표 전체의 줄기다.</figcaption>
</figure>

---

## 1. 우버 사례 — 사용량을 늘리다가, 비용 대비 성과를 보기 시작했다

발표는 우버 이야기로 시작했다. 우버는 2025년 12월에 Claude Code를 사내에 도입했고, 엔지니어 약 5,000명이 쓰기 시작했다. 사용량 순위 리더보드까지 만들어서 "많이 쓰자"는 분위기를 만들었다.

결과는 이랬다.

- **사용률은 32%에서 84%로 올랐다**

  엔지니어 대부분이 매일 쓰는 도구가 됐다.
- **2026년 AI 예산을 4개월 만에 다 썼다**

  1인당 한 달에 150~250달러, 많게는 2,000달러까지 나왔다. COO가 "토큰 사용과 기능 성과의 연결고리는 아직 없다"고 말할 정도였다.
- **그래서 6월부터 관리 방식을 바꿨다**

  도구별로 한 달 1,500달러 한도를 두고, 넘으면 승인을 받게 했다. 사용량과 비용은 대시보드로 모두에게 공개했다.

내가 가장 흥미롭게 들은 부분은 그 뒤다. 우버는 사용을 막지 않았다. 대신 **모델 라우팅**(일에 맞는 모델로 보내기), **프롬프트 캐싱**(같은 앞부분은 다시 계산하지 않기), **엔지니어가 자기 비용을 실시간으로 보는 대시보드**를 붙였다. 그랬더니 토큰 낭비가 줄었다.
2월부터 8월까지 에이전트 주간 활성 사용자는 7배, 요청 수는 9.4배 늘었는데 **총 AI 지출은 4월 이후 안정됐다.** 세션당 비용은 52%, 요청당 비용은 34% 줄었다.

<figure class="sketch">
<svg viewBox="0 0 720 350" role="img" aria-label="우버 사례 3단계. 사용 확대, 예산 4개월 만에 소진, 한도와 대시보드로 비용 대비 성과 관리">
  <defs>
    <marker id="ap1-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/></marker>
    <marker id="ap1-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/></marker>
  </defs>
  <text x="0" y="14" class="sk-title">사례 · 우버, 사용량 확대에서 비용 대비 성과 관리로</text>
  <rect x="10" y="32" width="220" height="210" rx="10" class="sk-box"/>
  <text x="24" y="56" text-anchor="start" class="sk-label">1 · 사용 확대</text>
  <text x="24" y="76" text-anchor="start" class="sk-sub">2025.12 ~ 2026.3</text>
  <text x="120" y="124" text-anchor="middle" class="sk-mono" style="font-size:34px;font-weight:700">32% → 84%</text>
  <text x="120" y="146" text-anchor="middle" class="sk-sub">엔지니어 사용률</text>
  <text x="24" y="184" text-anchor="start" class="sk-sub">Claude Code 사내 도입, 약 5,000명</text>
  <text x="24" y="206" text-anchor="start" class="sk-sub">사용량 순위 리더보드로 경쟁 유도</text>
  <path d="M232,137 L246,137" class="sk-line-accent" marker-end="url(#ap1-a)"/>
  <rect x="248" y="32" width="220" height="210" rx="10" class="sk-box"/>
  <text x="262" y="56" text-anchor="start" class="sk-label">2 · 예산 소진</text>
  <text x="262" y="76" text-anchor="start" class="sk-sub">2026.4 ~ 5</text>
  <text x="358" y="124" text-anchor="middle" class="sk-mono" style="font-size:34px;font-weight:700">4개월</text>
  <text x="358" y="146" text-anchor="middle" class="sk-sub">2026년 AI 예산 소진까지</text>
  <text x="262" y="184" text-anchor="start" class="sk-sub">1인당 월 150~250달러</text>
  <text x="262" y="206" text-anchor="start" class="sk-sub">COO: 토큰 사용과 성과의 연결은 아직</text>
  <path d="M470,137 L484,137" class="sk-line-accent" marker-end="url(#ap1-a)"/>
  <rect x="486" y="32" width="220" height="210" rx="10" class="sk-box-accent"/>
  <text x="500" y="56" text-anchor="start" class="sk-label">3 · 비용·성과 관리</text>
  <text x="500" y="76" text-anchor="start" class="sk-sub">2026.6 ~ 8</text>
  <text x="596" y="124" text-anchor="middle" class="sk-mono" style="font-size:34px;font-weight:700">7배</text>
  <text x="596" y="146" text-anchor="middle" class="sk-sub">에이전트 주간 활성 사용자</text>
  <text x="500" y="184" text-anchor="start" class="sk-sub">도구별 월 1,500달러 한도, 대시보드 공개</text>
  <text x="500" y="206" text-anchor="start" class="sk-sub">세션당 비용 52% · 요청당 34% 절감</text>
  <text x="360" y="272" text-anchor="middle" class="sk-label">총 AI 지출은 4월 이후 안정 — 한도·대시보드·모델 라우팅·프롬프트 캐싱</text>

  <line x1="0" y1="300" x2="720" y2="300" class="sk-box-muted"/>
  <text x="0" y="320" class="sk-sub">출처: PYMNTS(2026.6.2) · Quartz(2026.5) · Uber Engineering Blog(2026.8.27)</text>
  <text x="0" y="340" class="sk-sub">Fortune(2026.8.7) · 원보도 The Information, Bloomberg</text>
</svg>
<figcaption>사용을 막지 않고 한도와 대시보드를 붙였더니, 사용량은 늘면서 총지출은 안정됐다.</figcaption>
</figure>

발표자는 이 흐름이 2027년에는 모든 엔터프라이즈의 기본이 될 것이라고 봤다. 사용량을 늘리는 단계에서 **비용 대비 성과를 관리하는 단계**로 넘어간다는 뜻이다.

---

## 2. 규모 — 에이전트는 사람의 속도를 넘어 늘어난다

첫 번째 트렌드는 규모다. 가트너는 2026년 9월에 낸 *2027년 이후 전략 예측* 에서 **2030년 말까지 자율 에이전트가 100억 개를 넘어 공공 서비스 인프라에 부하를 줄 정도가 될 것** 이라고 전망했다.

기업 안도 마찬가지다. 가트너의 *에이전틱 AI 하이프 사이클* 에 따르면 지금 에이전트를 배포한 조직은 17%인데, 60% 이상이 2년 안에 배포할 계획이다.
발표자는 이 60%도 보수적이라고 했다. 실제로는 70~80%를 넘을 것으로 본다고 했다.

<figure class="sketch">
<svg viewBox="0 0 720 300" role="img" aria-label="가트너 전망. 2030년 말 자율 에이전트 100억 개 이상, 기업 배포 17%에서 2년 내 60% 이상">
  <defs>
    <marker id="ap2-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/></marker>
    <marker id="ap2-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/></marker>
  </defs>
  <text x="0" y="14" class="sk-title">트렌드 1 · 규모</text>
  <text x="170" y="120" text-anchor="middle" class="sk-mono" style="font-size:56px;font-weight:700">100억+</text>
  <text x="170" y="156" text-anchor="middle" class="sk-sub">2030년 말 전 세계 자율 에이전트 수 전망</text>
  <text x="170" y="186" text-anchor="middle" class="sk-sub">공공 서비스 인프라에 부하를 줄 수준</text>
  <rect x="360" y="40" width="350" height="180" rx="10" class="sk-box"/>
  <text x="380" y="70" text-anchor="start" class="sk-label">기업 내 에이전트 배포</text>
  <text x="380" y="106" text-anchor="start" class="sk-sub">현재 배포</text>
  <text x="690" y="108" text-anchor="end" class="sk-mono" style="font-size:22px;font-weight:700">17%</text>
  <rect x="380" y="116" width="310" height="12" rx="6" class="sk-box-muted"/>
  <rect x="380" y="116" width="52.7" height="12" rx="6" class="sk-box"/>
  <text x="380" y="162" text-anchor="start" class="sk-sub">2년 내 배포 계획</text>
  <text x="690" y="164" text-anchor="end" class="sk-mono" style="font-size:22px;font-weight:700">60%+</text>
  <rect x="380" y="172" width="310" height="12" rx="6" class="sk-box-muted"/>
  <rect x="380" y="172" width="186.0" height="12" rx="6" class="sk-box-accent"/>
  <text x="535" y="206" text-anchor="middle" class="sk-sub">발표자 의견: 60%도 보수적, 70~80%를 넘을 것</text>

  <line x1="0" y1="250" x2="720" y2="250" class="sk-box-muted"/>
  <text x="0" y="270" class="sk-sub">출처: Gartner, Top Strategic Predictions for 2027 and Beyond(2026.9.15)</text>
  <text x="0" y="290" class="sk-sub">Gartner Hype Cycle for Agentic AI(2026.6)</text>
</svg>
<figcaption>에이전트는 사람의 요청 속도를 넘어서 늘어난다. 관리되지 않는 에이전트도 함께 늘어난다.</figcaption>
</figure>

문제는 속도다. 포레스터는 생성형 AI 의사결정자 절반 이상이 **에이전트 스프롤**(관리되지 않는 에이전트가 무분별하게 늘어나는 것)을 주요 과제로 꼽았다고 발표했다.

---

## 3. 격차 — 맡기고 싶은 마음은 42%, 맡길 준비는 5%

BCG가 2026년 9월에 낸 *Applied AI Index 2026* (1,330명 조사)에서 **2030년까지 에이전트에게 실제 의사결정 권한을 주겠다는 기업은 42%** 였다.
그런데 이것을 감당할 **필수 통제 6개 항목**(사람 감독, 롤백, 보안, 감사 추적, 비용 가드레일 등)**을 모두 갖춘 기업은 5%** 뿐이었다.

<figure class="sketch">
<svg viewBox="0 0 720 320" role="img" aria-label="BCG 조사. 의사결정 권한을 주겠다는 기업 42%, 필수 통제 6개를 모두 갖춘 기업 5%">
  <defs>
    <marker id="ap3-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/></marker>
    <marker id="ap3-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/></marker>
  </defs>
  <text x="0" y="14" class="sk-title">트렌드 2 · 권한은 늘리는데 통제는 비어 있다</text>
  <text x="20" y="56" text-anchor="start" class="sk-label">2030년까지 에이전트에 의사결정 권한을 주겠다</text>
  <rect x="20" y="70" width="560" height="22" rx="6" class="sk-box-muted"/>
  <rect x="20" y="70" width="235.2" height="22" rx="6" class="sk-box"/>
  <text x="700" y="90" text-anchor="end" class="sk-mono" style="font-size:26px;font-weight:700">42%</text>
  <text x="20" y="140" text-anchor="start" class="sk-label">필수 통제 6개 항목을 모두 갖춘 기업</text>
  <rect x="20" y="154" width="560" height="22" rx="6" class="sk-box-muted"/>
  <rect x="20" y="154" width="28.0" height="22" rx="6" class="sk-box-accent"/>
  <text x="700" y="174" text-anchor="end" class="sk-mono" style="font-size:26px;font-weight:700">5%</text>
  <text x="20" y="212" text-anchor="start" class="sk-sub">통제 항목 예: 사람 감독 · 롤백 · 보안 · 감사 추적 · 비용 가드레일 등</text>
  <text x="20" y="236" text-anchor="start" class="sk-sub">Forrester: 생성형 AI 의사결정자 과반이 '에이전트 스프롤'(무분별한 증식)을 주요 과제로 꼽음</text>

  <line x1="0" y1="270" x2="720" y2="270" class="sk-box-muted"/>
  <text x="0" y="290" class="sk-sub">출처: BCG, Applied AI Index 2026(2026.9.30, 1,330명)</text>
  <text x="0" y="310" class="sk-sub">Forrester, Predictions 2027(2026.10.21)</text>
</svg>
<figcaption>더 맡기고 싶은 마음(42%)과 맡길 준비(5%) 사이의 차이가 발표의 핵심 문제다.</figcaption>
</figure>

기업들은 에이전트를 더 쓰고 싶어 한다. 그런데 관리할 운영 체계가 없어서 권한을 넓히지 못하고 있다. 내가 보기엔 이 42와 5 사이의 간격이 이 발표 전체의 출발점이다.

---

## 4. 운영 단계의 빈칸 세 가지 — 보안, 데이터, 비용

발표에서는 운영 단계의 공백을 세 가지로 나눴다.

1. **보안 모니터링**

   PwC 조사(2026년 10월)에서 사이버 방어 영역의 에이전트 **완전 자율 실행을 승인하겠다는 보안 리더는 22%** 였다. 다섯 명 중 한 명꼴이다. 에이전트가 무엇을 했는지 설명할 수단이 없기 때문이다.
2. **데이터 거버넌스**

   포레스터는 2027년에 에이전트를 **프로덕션 규모로 지원할 수 있는 기업이 4곳 중 1곳** 에 그칠 것으로 봤다. 에이전트는 데이터를 읽는 데서 끝나지 않는다. 위임받은 권한으로 일을 하다가 예상하지 못한 장애를 낼 수 있다.
3. **비용 관리**

   맥킨지 분석(2026년 7월)에 따르면 **93%의 기업이 연초에 계획한 AI 예산을 이미 넘겼다.** 우버와 같은 일이 대부분 기업에서 벌어지는 셈이다.

<figure class="sketch">
<svg viewBox="0 0 720 330" role="img" aria-label="에이전트 운영 공백 세 가지. 보안 22퍼센트, 데이터 4곳 중 1곳, 비용 93퍼센트">
  <defs>
    <marker id="ap4-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/></marker>
    <marker id="ap4-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/></marker>
  </defs>
  <text x="0" y="14" class="sk-title">트렌드 3 · 운영 단계의 관리 공백</text>
  <rect x="10" y="32" width="220" height="190" rx="10" class="sk-box"/>
  <text x="120" y="60" text-anchor="middle" class="sk-label">보안 모니터링</text>
  <text x="120" y="122" text-anchor="middle" class="sk-mono" style="font-size:44px;font-weight:700">22%</text>
  <text x="120" y="156" text-anchor="middle" class="sk-sub">완전 자율 실행을</text>
  <text x="120" y="176" text-anchor="middle" class="sk-sub">승인하겠다는 보안 리더</text>
  <text x="120" y="206" text-anchor="middle" class="sk-mono">PwC · 2026.10</text>
  <rect x="248" y="32" width="220" height="190" rx="10" class="sk-box"/>
  <text x="358" y="60" text-anchor="middle" class="sk-label">데이터 거버넌스</text>
  <text x="358" y="122" text-anchor="middle" class="sk-mono" style="font-size:44px;font-weight:700">1/4</text>
  <text x="358" y="156" text-anchor="middle" class="sk-sub">프로덕션 규모를 지원할</text>
  <text x="358" y="176" text-anchor="middle" class="sk-sub">컨텍스트 계층을 갖춘 기업</text>
  <text x="358" y="206" text-anchor="middle" class="sk-mono">Forrester · 2027년 전망</text>
  <rect x="486" y="32" width="220" height="190" rx="10" class="sk-box-accent"/>
  <text x="596" y="60" text-anchor="middle" class="sk-label">비용 관리</text>
  <text x="596" y="122" text-anchor="middle" class="sk-mono" style="font-size:44px;font-weight:700">93%</text>
  <text x="596" y="156" text-anchor="middle" class="sk-sub">연초 AI 예산을</text>
  <text x="596" y="176" text-anchor="middle" class="sk-sub">이미 넘긴 기업</text>
  <text x="596" y="206" text-anchor="middle" class="sk-mono">McKinsey · 2026.7</text>
  <text x="360" y="256" text-anchor="middle" class="sk-label">토큰 단가는 내려가는데, 반복 추론·검증 때문에 에이전트 총비용은 올라간다</text>

  <line x1="0" y1="280" x2="720" y2="280" class="sk-box-muted"/>
  <text x="0" y="300" class="sk-sub">출처: PwC, 2027 Global Digital Trust Insights(2026.10.1)</text>
  <text x="0" y="320" class="sk-sub">Forrester, Predictions 2027(2026.10.21) · McKinsey Quarterly(2026.7.13)</text>
</svg>
<figcaption>무엇을 했는지 설명할 수 없고, 데이터 권한이 정리되지 않았고, 비용은 예산을 넘는다.</figcaption>
</figure>

비용 이야기는 한 번 더 짚을 만하다. 토큰 단가는 계속 내려가는데 에이전트 총비용은 올라간다. 에이전트가 한 번 답하는 데 추론과 검증을 여러 번 반복하기 때문이다. 단가만 보고 "AI가 싸졌다"고 생각하면 예산이 터진다.

### 2027년의 리스크 — 관리되지 않는 에이전트

이 공백이 그대로 가면 어떻게 될까. 발표에 나온 경고는 세 개였다.

- **가트너: 2027년까지 기업 5곳 중 2곳이 에이전트를 회수할 수 있다**

  거버넌스 공백 때문이다.
- **포레스터: 2027년 아시아·태평양 대기업 3곳 중 1곳에서, 승인된 에이전트 1개당 직원이 만든 섀도 에이전트가 10개 나올 것**

  숫자가 10이 될지 100이 될지는 모른다. 중요한 건 IT가 관리하는 에이전트보다 직원이 알음알음 쓰는 에이전트가 훨씬 빨리 늘어난다는 점이다.
- **가트너: 2028년에는 기업 보안 침해의 25%가 에이전트 악용에서 나올 것**

<figure class="sketch">
<svg viewBox="0 0 720 360" role="img" aria-label="2027 리스크. 회수 가능성 40퍼센트, 섀도 에이전트 10대 1, 보안 침해 중 에이전트 악용 25퍼센트">
  <defs>
    <marker id="ap5-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/></marker>
    <marker id="ap5-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/></marker>
  </defs>
  <text x="0" y="14" class="sk-title">2027 리스크 · 관리되지 않는 에이전트</text>
  <text x="110" y="80" text-anchor="middle" class="sk-mono" style="font-size:40px;font-weight:700">40%</text>
  <text x="230" y="62" text-anchor="start" class="sk-label">에이전트를 회수할 가능성이 있는 기업</text>
  <text x="230" y="84" text-anchor="start" class="sk-sub">Gartner · 2027년까지 · 5곳 중 2곳</text>
  <text x="110" y="160" text-anchor="middle" class="sk-mono" style="font-size:40px;font-weight:700">10:1</text>
  <text x="230" y="142" text-anchor="start" class="sk-label">승인 에이전트 1개당 직원이 만든 섀도 에이전트</text>
  <text x="230" y="164" text-anchor="start" class="sk-sub">Forrester · 2027년 APAC 대기업 3곳 중 1곳</text>
  <circle cx="240" cy="184" r="6" class="sk-fill-accent"/>
  <circle cx="262" cy="184" r="6" class="sk-box-muted"/>
  <circle cx="280" cy="184" r="6" class="sk-box-muted"/>
  <circle cx="298" cy="184" r="6" class="sk-box-muted"/>
  <circle cx="316" cy="184" r="6" class="sk-box-muted"/>
  <circle cx="334" cy="184" r="6" class="sk-box-muted"/>
  <circle cx="352" cy="184" r="6" class="sk-box-muted"/>
  <circle cx="370" cy="184" r="6" class="sk-box-muted"/>
  <circle cx="388" cy="184" r="6" class="sk-box-muted"/>
  <circle cx="406" cy="184" r="6" class="sk-box-muted"/>
  <circle cx="424" cy="184" r="6" class="sk-box-muted"/>
  <text x="110" y="240" text-anchor="middle" class="sk-mono" style="font-size:40px;font-weight:700">25%</text>
  <text x="230" y="222" text-anchor="start" class="sk-label">기업 보안 침해 중 에이전트 악용 비중</text>
  <text x="230" y="244" text-anchor="start" class="sk-sub">Gartner · 2028년 전망</text>
  <text x="360" y="284" text-anchor="middle" class="sk-label">2027년은 새로 만드는 해보다 이미 있는 에이전트를 찾아내고 정리하는 해</text>

  <line x1="0" y1="310" x2="720" y2="310" class="sk-box-muted"/>
  <text x="0" y="330" class="sk-sub">출처: Gartner(TechRadar 보도, 2026.5.28)</text>
  <text x="0" y="350" class="sk-sub">Forrester, 2027 APAC Predictions(2026.10.22) · Gartner(2026.10.20)</text>
</svg>
<figcaption>직원이 개인적으로 쓰는 AI에 매출·기밀 자료가 올라가는 것이 IT 담당자의 가장 큰 걱정이다.</figcaption>
</figure>

섀도 AI 이야기는 현실감이 있었다. 지금도 많은 직원이 ChatGPT, Claude, Gemini를 개인적으로 쓴다. IT 담당자가 가장 걱정하는 것은 **매출 정보나 기밀 문서가 외부 AI에 올라가는 것** 이다.
발표의 표현을 빌리면 2027년은 **새로 만드는 해보다, 이미 만들어진 에이전트를 찾아내고 정리하는 해** 가 될 것 같다.

---

## 5. 성과 검증 — "도입했나"에서 "성과를 내나"로

질문이 바뀌고 있다. 예전에는 "에이전트를 도입했나, 몇 % 도입했나"를 물었다면 이제는 **"도입한 에이전트가 성과를 내고 있나"** 를 묻는다. 그런데 그 답을 낼 체계가 없다.

1. **활용도 — 제대로 쓰이고 있나**

   G2가 2026년 10월에 B2B 소프트웨어 구매자 1,000명을 조사했더니, **45%가 기대한 효과의 1/4 이상을 에이전트 감독과 오류 수정에 쓰고 있었다.** 10%는 매주 6시간 이상을 감독에 쓴다. 일을 줄여 주려고 들인 에이전트가 "에이전트 감독"이라는 새 일을 만든 셈이다.
2. **정확도 — 정확하게 처리하나**

   VentureBeat 조사(2026년 7월)에서 **50%의 기업이 내부 평가를 통과한 뒤에도 고객 접점에서 오류를 겪었다.**
3. **성과 과금 — 성과로 돈을 내나**

   가트너(2026년 8월)에 따르면 **성과 기반 계약을 적용한 구매 기업은 19%** 뿐이다. 판매자 쪽에서도 정액제가 공정하다고 답한 곳은 9%였다. 기업은 성과만큼 내고 싶은데, 성과를 어떻게 재야 할지 몰라서 계약을 못 바꾸는 상황이다.

<figure class="sketch">
<svg viewBox="0 0 720 340" role="img" aria-label="성과 검증 부재. 활용도 45퍼센트, 정확도 50퍼센트, 성과 과금 19퍼센트">
  <defs>
    <marker id="ap6-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/></marker>
    <marker id="ap6-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/></marker>
  </defs>
  <text x="0" y="14" class="sk-title">트렌드 4 · 도입 이후 성과 검증 체계가 없다</text>
  <rect x="10" y="34" width="700" height="66" rx="10" class="sk-box"/>
  <text x="28" y="62" text-anchor="start" class="sk-label">활용도 · 제대로 쓰이는가</text>
  <text x="28" y="84" text-anchor="start" class="sk-mono">G2 · 2026.10</text>
  <text x="330" y="78" text-anchor="middle" class="sk-mono" style="font-size:32px;font-weight:700">45%</text>
  <text x="400" y="72" text-anchor="start" class="sk-sub">기대 효과의 1/4 이상을 감독·수정에 쓰는 기업</text>
  <rect x="10" y="112" width="700" height="66" rx="10" class="sk-box"/>
  <text x="28" y="140" text-anchor="start" class="sk-label">정확도 · 정확하게 처리하는가</text>
  <text x="28" y="162" text-anchor="start" class="sk-mono">VentureBeat Pulse · 2026.7</text>
  <text x="330" y="156" text-anchor="middle" class="sk-mono" style="font-size:32px;font-weight:700">50%</text>
  <text x="400" y="150" text-anchor="start" class="sk-sub">내부 평가 통과 후 고객 접점 오류가 난 기업</text>
  <rect x="10" y="190" width="700" height="66" rx="10" class="sk-box-accent"/>
  <text x="28" y="218" text-anchor="start" class="sk-label">성과 과금 · 성과로 돈을 내는가</text>
  <text x="28" y="240" text-anchor="start" class="sk-mono">Gartner · 2026.8</text>
  <text x="330" y="234" text-anchor="middle" class="sk-mono" style="font-size:32px;font-weight:700">19%</text>
  <text x="400" y="228" text-anchor="start" class="sk-sub">성과 기반 계약을 적용한 서비스 구매 기업</text>

  <line x1="0" y1="270" x2="720" y2="270" class="sk-box-muted"/>
  <text x="0" y="290" class="sk-sub">출처: G2, 2026 AI Agents Report(2026.10.14)</text>
  <text x="0" y="310" class="sk-sub">VentureBeat Pulse, Agentic Reliability &amp; Evals(2026.7)</text>
  <text x="0" y="330" class="sk-sub">Gartner(Channel Dive 보도, 2026.8.31)</text>
</svg>
<figcaption>질문이 '도입했나'에서 '성과를 내나'로 바뀌었다. 그런데 성과를 잴 수단이 없다.</figcaption>
</figure>

### 평가(Evaluation) 역량은 오히려 줄었다

KPMG 조사(2026년 9월)를 보면 매출 10억 달러 이상 미국 기업 중 **에이전트를 구축·배포한 곳은 62%** 로, 직전 분기 53%보다 늘었다.
그런데 **모니터링·평가 절차를 가진 곳은 30%** 로, 두 분기 전 43%에서 오히려 줄었다.

VentureBeat 조사는 더 구체적이다. 에이전트가 **돌아가는지만** 확인하는 곳이 절반쯤이다. 답변이 의도와 맞는지까지 보는 곳은 **23%**, 자동 평가 결과를 완전히 믿을 수준까지 만든 곳은 **5%** 였다.

<figure class="sketch">
<svg viewBox="0 0 720 340" role="img" aria-label="평가 역량 퍼널. 구축 62퍼센트, 평가 절차 30퍼센트, 정확성 모니터링 23퍼센트, 자동 평가 신뢰 5퍼센트">
  <defs>
    <marker id="ap7-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/></marker>
    <marker id="ap7-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/></marker>
  </defs>
  <text x="0" y="14" class="sk-title">트렌드 5 · 평가(Evaluation) 역량</text>
  <rect x="10.0" y="34" width="700" height="44" rx="8" class="sk-box"/>
  <text x="28.0" y="62" text-anchor="start" class="sk-label">에이전트 구축·배포</text>
  <text x="692.0" y="65" text-anchor="end" class="sk-mono" style="font-size:22px;font-weight:700">62%</text>
  <text x="630.0" y="62" text-anchor="end" class="sk-sub">직전 분기 53%에서 상승</text>
  <rect x="70.0" y="88" width="580" height="44" rx="8" class="sk-box-accent"/>
  <text x="88.0" y="116" text-anchor="start" class="sk-label">모니터링·평가 절차 보유</text>
  <text x="632.0" y="119" text-anchor="end" class="sk-mono" style="font-size:22px;font-weight:700">30%</text>
  <text x="570.0" y="116" text-anchor="end" class="sk-sub">두 분기 전 43%에서 하락</text>
  <rect x="120.0" y="142" width="480" height="44" rx="8" class="sk-box"/>
  <text x="138.0" y="170" text-anchor="start" class="sk-label">답변 정확성 모니터링</text>
  <text x="582.0" y="173" text-anchor="end" class="sk-mono" style="font-size:22px;font-weight:700">23%</text>
  <rect x="160.0" y="196" width="400" height="44" rx="8" class="sk-box"/>
  <text x="178.0" y="224" text-anchor="start" class="sk-label">자동 평가 결과를 완전히 신뢰</text>
  <text x="542.0" y="227" text-anchor="end" class="sk-mono" style="font-size:22px;font-weight:700">5%</text>
  <text x="360" y="270" text-anchor="middle" class="sk-sub">Gartner: 2028년 AI 도입 조직 40%가 전용 AI 관찰성(Observability) 도구 도입</text>

  <line x1="0" y1="290" x2="720" y2="290" class="sk-box-muted"/>
  <text x="0" y="310" class="sk-sub">출처: 위 2개 KPMG, Q3 2026 AI Pulse Survey(2026.9.24)</text>
  <text x="0" y="330" class="sk-sub">아래 2개 VentureBeat Pulse(2026.7) · Gartner(2026.5.12)</text>
</svg>
<figcaption>만드는 기업은 늘었는데 평가하는 기업은 오히려 줄었다. 도입 속도를 평가 체계가 못 따라간다.</figcaption>
</figure>

에이전트가 수천, 수만 개로 늘어나면 사람이 하나하나 답을 확인할 수 없다. 토큰은 계속 쓰이는데 품질은 아무도 안 보는 상태가 된다. 그래서 가트너는 2028년이면 AI 도입 조직의 40%가 **전용 AI 관찰성(Observability) 도구** 를 들일 것으로 본다.

---

## 6. 시장의 움직임 — 벤더들이 '통제 계층'을 표준화하고 있다

최근 3개월 사이 시장 움직임도 한 방향이었다.

- **2026년 8월 · BCG**

  CIO를 위한 엔터프라이즈 AI 컨트롤 플레인 가이드를 냈다. 여러 플랫폼 위에 통합 거버넌스 계층을 두자는 내용이다.
- **2026년 9월 · Blueprint Alliance**

  인증 보안 회사 Okta가 AWS, Google Cloud, Salesforce, ServiceNow 등 12개사와 에이전트 보안 공동 참조 아키텍처를 만드는 연합을 출범시켰다.
- **2026년 9월 · NVIDIA Open Agent Safety**

  Microsoft, Anthropic, ServiceNow 등 18개사가 참여한다.
- **2026년 9월 · Okta 통합 컨트롤 플레인**

  사람, 비인간(서비스 계정 등), 에이전트의 ID를 한 곳에서 관리하는 제품이다.
- **2026년 10월 · 가트너**

  **'AI 에이전트 ID'** 를 2027년 10대 전략 기술로 뽑았다.

<figure class="sketch">
<svg viewBox="0 0 720 330" role="img" aria-label="시장 움직임 타임라인. 2026년 8월 BCG, 9월 블루프린트 얼라이언스와 NVIDIA와 Okta, 10월 가트너 에이전트 ID">
  <defs>
    <marker id="ap8-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/></marker>
    <marker id="ap8-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/></marker>
  </defs>
  <text x="0" y="14" class="sk-title">시장 · 주요 벤더·컨소시엄이 '통제 계층'을 표준화한다</text>
  <line x1="20" y1="150" x2="700" y2="150" class="sk-line"/>
  <circle cx="80" cy="150" r="7" class="sk-box"/>
  <text x="80" y="172" text-anchor="middle" class="sk-mono">2026.8</text>
  <text x="80" y="54" text-anchor="middle" class="sk-label">BCG</text>
  <text x="80" y="76" text-anchor="middle" class="sk-sub">CIO용 컨트롤 플레인 가이드</text>
  <text x="80" y="96" text-anchor="middle" class="sk-sub">플랫폼 위 통합 거버넌스 계층</text>
  <circle cx="220" cy="150" r="7" class="sk-box"/>
  <text x="220" y="136" text-anchor="middle" class="sk-mono">2026.9</text>
  <text x="220" y="200" text-anchor="middle" class="sk-label">Blueprint Alliance</text>
  <text x="220" y="222" text-anchor="middle" class="sk-sub">Okta·AWS·Google Cloud·Salesforce 등</text>
  <text x="220" y="242" text-anchor="middle" class="sk-sub">12개사 에이전트 보안 참조 아키텍처</text>
  <circle cx="360" cy="150" r="7" class="sk-box"/>
  <text x="360" y="172" text-anchor="middle" class="sk-mono">2026.9</text>
  <text x="360" y="54" text-anchor="middle" class="sk-label">NVIDIA Open Agent Safety</text>
  <text x="360" y="76" text-anchor="middle" class="sk-sub">Microsoft·Anthropic·ServiceNow 등</text>
  <text x="360" y="96" text-anchor="middle" class="sk-sub">18개사 참여</text>
  <circle cx="500" cy="150" r="7" class="sk-box"/>
  <text x="500" y="136" text-anchor="middle" class="sk-mono">2026.9</text>
  <text x="500" y="200" text-anchor="middle" class="sk-label">Okta 통합 컨트롤 플레인</text>
  <text x="500" y="222" text-anchor="middle" class="sk-sub">사람·비인간·에이전트 ID</text>
  <text x="500" y="242" text-anchor="middle" class="sk-sub">한 곳에서 관리</text>
  <circle cx="640" cy="150" r="7" class="sk-fill-accent"/>
  <text x="640" y="172" text-anchor="middle" class="sk-mono">2026.10</text>
  <text x="640" y="54" text-anchor="middle" class="sk-label">Gartner 2027 트렌드</text>
  <text x="640" y="76" text-anchor="middle" class="sk-sub">'AI 에이전트 ID'를</text>
  <text x="640" y="96" text-anchor="middle" class="sk-sub">10대 전략 기술로 선정</text>

  <line x1="0" y1="280" x2="720" y2="280" class="sk-box-muted"/>
  <text x="0" y="300" class="sk-sub">출처: BCG(2026.8.14) · TechNode Global(2026.9.23) · NVIDIA(2026.9.28)</text>
  <text x="0" y="320" class="sk-sub">Forrester(2026.10.1) · Gartner(2026.10.20)</text>
</svg>
<figcaption>플랫폼마다 따로 관리하던 것을 전사 에이전트 통합 관리로 묶으려는 움직임이 3개월 사이에 몰렸다.</figcaption>
</figure>

에이전트 ID를 설명한 비유가 쉬웠다. 회사에 처음 출근하면 사원증과 메일 주소부터 받는다. 그 ID를 IT팀이 관리한다. **에이전트도 사람처럼 ID를 받고, 무엇에 접근할 수 있는지 관리돼야 한다.** 이 관리 능력이 내년 기업 경쟁력이 된다는 것이 가트너의 메시지다.

---

## 7. 2027 전망 — 경쟁은 모델 바깥의 '하네스'로

애널리스트들은 다음 경쟁 지점을 **모델 안쪽이 아니라 바깥** 에서 찾고 있다.

포레스터는 2027년 **AI 플랫폼 도입 결정의 3/4을 모델 성능이 아니라 하네스가 좌우할 것** 이라고 봤다.
하네스(harness)가 낯설 수 있는데, 모델을 둘러싼 운영 계층 전체를 말한다. 일을 어느 모델로 보낼지 정하는 라우팅, 필요한 맥락(컨텍스트)을 전달하는 방법, 에이전트가 쓰는 도구와 그 도구에 대한 접근 권한, 그리고 출력 관리까지 모두 여기에 들어간다.
이 그림은 슬라이드에 없던 내용이라 발표 설명을 듣고 새로 그렸다.

<figure class="sketch">
<svg viewBox="0 0 720 450" role="img" aria-label="하네스 그림. 가운데 모델을 라우팅, 컨텍스트, 도구 접근, 출력 관리, FinOps, 에이전트 ID가 둘러싼다">
  <defs>
    <marker id="ap9-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/></marker>
    <marker id="ap9-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/></marker>
  </defs>
  <text x="0" y="14" class="sk-title">2027 전망 · 경쟁은 모델 바깥의 운영 계층으로</text>
  <rect x="270" y="110" width="180" height="70" rx="10" class="sk-box-accent"/>
  <text x="360" y="140" text-anchor="middle" class="sk-label">LLM 모델</text>
  <text x="360" y="162" text-anchor="middle" class="sk-sub">성능 경쟁은 이미 평준화</text>
  <rect x="280" y="36" width="160" height="36" rx="18" class="sk-box"/>
  <text x="360" y="60" text-anchor="middle" class="sk-sub">라우팅</text>
  <rect x="70" y="80" width="160" height="36" rx="18" class="sk-box"/>
  <text x="150" y="104" text-anchor="middle" class="sk-sub">컨텍스트 전달</text>
  <rect x="490" y="80" width="160" height="36" rx="18" class="sk-box"/>
  <text x="570" y="104" text-anchor="middle" class="sk-sub">도구 · 도구 접근</text>
  <rect x="70" y="170" width="160" height="36" rx="18" class="sk-box"/>
  <text x="150" y="194" text-anchor="middle" class="sk-sub">출력 관리</text>
  <rect x="490" y="170" width="160" height="36" rx="18" class="sk-box"/>
  <text x="570" y="194" text-anchor="middle" class="sk-sub">FinOps · 비용 통제</text>
  <rect x="280" y="216" width="160" height="36" rx="18" class="sk-box"/>
  <text x="360" y="240" text-anchor="middle" class="sk-sub">에이전트 ID · 권한</text>
  <rect x="40" y="26" width="640" height="248" rx="26" class="sk-box-muted"/>
  <text x="360" y="300" text-anchor="middle" class="sk-label">하네스(운영 계층) = 모델을 둘러싼 이 바깥 층 전체</text>
  <text x="20" y="330" text-anchor="start" class="sk-sub">Forrester: 2027년 AI 플랫폼 도입 결정의 3/4을 하네스가 좌우</text>
  <text x="20" y="352" text-anchor="start" class="sk-sub">Gartner: 2028년 Global 500의 60%가 추론 단계 AI FinOps 통제 내장 · IDC: 2028년 대기업 42%가 에이전트·앱 포트폴리오 재정비</text>

  <line x1="0" y1="380" x2="720" y2="380" class="sk-box-muted"/>
  <text x="0" y="400" class="sk-sub">출처: Forrester, Predictions 2027(2026.10.21)</text>
  <text x="0" y="420" class="sk-sub">Gartner, Top Strategic Predictions for 2027 and Beyond(2026.9.15)</text>
  <text x="0" y="440" class="sk-sub">IDC FutureScape 2027(2026.9.24)</text>
</svg>
<figcaption>어떤 모델을 쓰느냐보다, 그 모델을 어떻게 통제하고 조율하느냐가 선택 기준이 된다.</figcaption>
</figure>

비용 쪽 전망도 같은 방향이다.

- **가트너: 2028년까지 Global 500 기업의 60%가 추론 단계에 AI FinOps 통제를 내장한다**

  FinOps는 Finance와 Operations를 합친 말이다. 클라우드 시대에 FinOps로 클라우드 비용을 최적화했듯이, 에이전트 시대에는 토큰 비용이 기하급수적으로 늘어나니 같은 관리가 필요하다는 뜻이다.
- **IDC: 2028년까지 세계 대기업의 42%가 에이전트·앱 포트폴리오 전체를 재정비한다**

정리하면 기업의 관심이 **성능에서 비용 효율과 보안으로** 옮겨 가고 있다.

---

## 8. 정리 — 2027년에 답해야 할 세 가지 질문

발표는 세 가지 질문으로 끝났다.

1. **가시성**

   우리 회사 에이전트를 지금 한곳에서 볼 수 있나?
2. **통제**

   에이전트에게 어디까지 맡기고, 누가 승인하나?
3. **성과**

   에이전트가 얼마나 도움이 됐는지 숫자로 말할 수 있나?

질의응답에서 발표자가 덧붙인 말도 기억에 남는다. 통제 쪽에서는 에이전트 ID를 체계적으로 관리하는 능력이 아직 부족하고, 위임된 권한과 개인정보를 관리하는 부담이 IT팀에 몰리고 있다고 했다.
성과 쪽에서는 **사용량만으로 평가하면 굳이 만들 필요 없는 보고서까지 만들게 된다** 고 했다. 그래서 토큰을 얼마나 썼는지가 아니라, 그 결과물이 원하던 결과였는지를 재는 도구를 사내에 마련하는 것이 가장 중요하다고 했다.

아래 체크 항목은 발표 내용을 바탕으로 내가 정리해 본 것이다.

<figure class="sketch">
<svg viewBox="0 0 720 350" role="img" aria-label="세 가지 질문. 가시성, 통제, 성과와 각각의 체크 항목">
  <defs>
    <marker id="ap10-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/></marker>
    <marker id="ap10-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/></marker>
  </defs>
  <text x="0" y="14" class="sk-title">정리 · 2027년에 답해야 할 세 가지 질문</text>
  <rect x="10" y="32" width="220" height="236" rx="10" class="sk-box"/>
  <text x="26" y="62" text-anchor="start" class="sk-title">01 가시성</text>
  <text x="26" y="94" text-anchor="start" class="sk-label">우리 회사 에이전트,</text>
  <text x="26" y="116" text-anchor="start" class="sk-label">지금 한곳에서 볼 수 있나?</text>
  <line x1="26" y1="136" x2="214" y2="136" class="sk-box-muted"/>
  <text x="26" y="166" text-anchor="start" class="sk-sub">□ 몇 개인지</text>
  <text x="26" y="194" text-anchor="start" class="sk-sub">□ 누가 만들고 누가 쓰는지</text>
  <text x="26" y="222" text-anchor="start" class="sk-sub">□ 비용은 얼마인지</text>
  <rect x="248" y="32" width="220" height="236" rx="10" class="sk-box"/>
  <text x="264" y="62" text-anchor="start" class="sk-title">02 통제</text>
  <text x="264" y="94" text-anchor="start" class="sk-label">어디까지 맡기고,</text>
  <text x="264" y="116" text-anchor="start" class="sk-label">누가 승인하나?</text>
  <line x1="264" y1="136" x2="452" y2="136" class="sk-box-muted"/>
  <text x="264" y="166" text-anchor="start" class="sk-sub">□ 허용 범위</text>
  <text x="264" y="194" text-anchor="start" class="sk-sub">□ 되돌릴 수 없는 일은 사람 확인</text>
  <text x="264" y="222" text-anchor="start" class="sk-sub">□ 문제 시 책임 소재</text>
  <rect x="486" y="32" width="220" height="236" rx="10" class="sk-box-accent"/>
  <text x="502" y="62" text-anchor="start" class="sk-title">03 성과</text>
  <text x="502" y="94" text-anchor="start" class="sk-label">얼마나 도움이 됐는지</text>
  <text x="502" y="116" text-anchor="start" class="sk-label">숫자로 말할 수 있나?</text>
  <line x1="502" y1="136" x2="690" y2="136" class="sk-box-muted"/>
  <text x="502" y="166" text-anchor="start" class="sk-sub">□ 사용량이 아니라 결과</text>
  <text x="502" y="194" text-anchor="start" class="sk-sub">□ 같은 기준으로 비교</text>
  <text x="502" y="222" text-anchor="start" class="sk-sub">□ 계속 투자할 근거</text>
  <text x="360" y="300" text-anchor="middle" class="sk-label">세 질문에 답할 수 있어야 내년 AI 예산을 늘릴지 줄일지 판단할 수 있다</text>

  <line x1="0" y1="320" x2="720" y2="320" class="sk-box-muted"/>
  <text x="0" y="340" class="sk-sub">출처: 웨비나 발표(2026, 최근 6개월 리포트·시장 동향 종합) — 체크 항목은 내가 정리</text>
</svg>
<figcaption>도구를 하나 더 들이기 전에, 이 세 칸을 채울 수 있는지부터 보면 된다.</figcaption>
</figure>

---

## 내 생각

나도 맥 미니에서 여러 AI 에이전트를 돌리고 있는데, 이 발표를 듣고 바로 떠오른 것이 "내 에이전트가 몇 개고, 한 달에 얼마를 쓰고, 그중 무엇이 실제로 도움이 되는지 나는 한 화면에서 볼 수 있나?"였다. 솔직히 아직 아니다.
개인도 이런데 수천 명이 쓰는 회사는 더할 것이다. 새 도구를 하나 더 들이기 전에, **가시성·통제·성과 세 칸을 채울 수 있는지** 부터 보는 것이 순서라고 생각한다.

## 출처

발표 슬라이드에 적힌 출처를 그대로 옮겼다(날짜는 발표 표기 기준).

- Gartner, *Top Strategic Predictions for 2027 and Beyond* (2026.9.15)
- Gartner, *Hype Cycle for Agentic AI* (2026.6)
- Gartner — TechRadar 보도(2026.5.28), Channel Dive 보도(2026.8.31), 발표(2026.5.12, 2026.10.20)
- Forrester, *Predictions 2027* (2026.10.21), *2027 APAC Predictions* (2026.10.22), 발표(2026.10.1)
- BCG, *Applied AI Index 2026* (2026.9.30) · CIO용 엔터프라이즈 AI 컨트롤 플레인 가이드(2026.8.14)
- PwC, *2027 Global Digital Trust Insights* (2026.10.1)
- McKinsey Quarterly (2026.7.13)
- IDC, *FutureScape 2027* (2026.9.24)
- KPMG, *Q3 2026 AI Pulse Survey* (2026.9.24)
- G2, *2026 AI Agents Report* (2026.10.14)
- VentureBeat Pulse, *Agentic Reliability & Evals* (2026.7)
- NVIDIA (2026.9.28) · TechNode Global (2026.9.23)
- 우버 사례 — PYMNTS (2026.6.2), Quartz (2026.5), Uber Engineering Blog (2026.8.27), Fortune (2026.8.7), 원보도 The Information · Bloomberg
- 발표: AI 에이전트 운영 웨비나 세션 1 — "AI 플랫폼의 중요성"
