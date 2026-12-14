---
title: "네트워크 입문 Day 9 — Copilot에 질문 하나가 처리되는 길"
date: 2026-12-15 08:10:00 +0900
categories: [Study Notes, 네트워크 입문]
tags: [networking, microsoft-365, hands-on]
description: 네트워크 입문 공부 노트 아홉째 날. Copilot에 질문 하나를 보내면 받기·그라운딩·후처리·돌려주기 순서로 처리되는 과정, 내 권한만큼만 일어나는 그라운딩, Microsoft 365 서비스 경계와 데이터 약속, 그리고 이 모든 것이 타는 네트워크 길(DNS·443·WSS)을 Microsoft Learn 문서 기준으로 정리하고 PowerShell로 확인한다.
---

[Day 8](/posts/network-basics-day08-proxy-vpn-m365/)까지 PC에서 Microsoft 365까지 가는 길을 한 칸씩 봤다. 주소(IP), 이름(DNS), 문(포트), 대화(HTTP), 출입증(토큰), 회사망의 관문(프록시·VPN).
오늘은 그 길 끝에서 실제로 일어나는 일을 본다. Teams에서 Copilot에게 "지난주 회의 요약해 줘"라고 치면, 몇 초 사이에 무슨 일이 일어날까?

오늘 Day 9의 결론은 두 줄이다.

- 질문은 **받기 → 그라운딩(Graph에서 자료 찾기) → LLM → 후처리(검사) → 돌려주기** 순서로 처리된다. 그라운딩은 **내가 볼 권한이 있는 데이터만** 쓴다
- 네트워크로 보면 이 모든 게 **HTTPS(TCP 443)와 WSS** 위에서 일어난다. 그런데 **Copilot 버튼 자체가 안 보이는 건 네트워크가 아니라 라이선스·설정** 문제인 경우가 많다

> 이 글은 Microsoft Learn 문서에 적힌 범위만 정리했다. 2026년 문서 기준으로 Microsoft 365 Copilot은 **Microsoft Copilot**, Microsoft 365 Copilot Chat은 **Microsoft Copilot Chat**으로 이름이 바뀌었다. 이 글에서는 둘 다 짧게 "Copilot"이라고 쓴다.
{: .prompt-info }


---

## 영상으로 보기

이 글의 내용과 실습을 영상으로도 정리했다. (네트워크 실습 랩 Day 9)

{% include embed/youtube.html id='efEvuK5_V98' %}

같은 주제의 쇼츠 2편은 이어서 이틀 동안 하나씩 공개된다.

---

## 1. 질문 하나가 처리되는 네 단계

Microsoft Learn의 Copilot 애플리케이션 카드(Application card)는 처리 과정을 네 단계로 설명한다. 내 말로 옮기면 이렇다.

<figure class="sketch">
<svg viewBox="0 0 720 300" role="img" aria-label="Copilot 처리 흐름 — 앱에서 받은 질문을 Copilot이 Graph로 그라운딩해 LLM에 보내고, 돌아온 답을 후처리로 검사한 뒤 앱으로 돌려준다. Copilot·Graph·LLM은 Microsoft 365 서비스 경계 안에 있다">
  <defs>
    <marker id="nd9-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="nd9-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 질문 하나가 처리되는 길</text>

  <rect x="8" y="104" width="120" height="70" rx="8" class="sk-box"/>
  <text x="68" y="134" text-anchor="middle" class="sk-label">앱</text>
  <text x="68" y="154" text-anchor="middle" class="sk-sub">Teams · Word</text>

  <rect x="180" y="32" width="532" height="252" rx="10" class="sk-box-muted"/>
  <text x="192" y="50" class="sk-sub">Microsoft 365 서비스 경계</text>

  <rect x="196" y="104" width="150" height="70" rx="8" class="sk-box-accent"/>
  <text x="271" y="134" text-anchor="middle" class="sk-label">Copilot</text>
  <text x="271" y="154" text-anchor="middle" class="sk-sub">조율 (오케스트레이터)</text>

  <rect x="400" y="62" width="150" height="58" rx="8" class="sk-box"/>
  <text x="475" y="88" text-anchor="middle" class="sk-label">Microsoft Graph</text>
  <text x="475" y="106" text-anchor="middle" class="sk-sub">메일·파일·회의 (내 권한만)</text>

  <rect x="400" y="160" width="150" height="58" rx="8" class="sk-box"/>
  <text x="475" y="186" text-anchor="middle" class="sk-label">LLM</text>
  <text x="475" y="204" text-anchor="middle" class="sk-sub">답 만들기</text>

  <rect x="590" y="104" width="112" height="70" rx="8" class="sk-box"/>
  <text x="646" y="134" text-anchor="middle" class="sk-label">후처리</text>
  <text x="646" y="154" text-anchor="middle" class="sk-sub">책임 있는 AI·보안</text>

  <path d="M130,128 L190,128" class="sk-line-accent" marker-end="url(#nd9-a1)"/>
  <text x="154" y="118" text-anchor="middle" class="sk-sub">① 질문</text>
  <path d="M348,122 L394,98" class="sk-line" marker-end="url(#nd9-m1)"/>
  <text x="372" y="96" text-anchor="end" class="sk-sub">② 그라운딩</text>
  <path d="M348,158 L394,184" class="sk-line" marker-end="url(#nd9-m1)"/>
  <text x="372" y="198" text-anchor="end" class="sk-sub">질문+자료</text>
  <path d="M552,186 L600,176" class="sk-line" marker-end="url(#nd9-m1)"/>
  <text x="596" y="200" text-anchor="middle" class="sk-sub">③ 답</text>
  <path d="M640,176 L640,250 L68,250 L68,178" class="sk-line-accent" marker-end="url(#nd9-a1)"/>
  <text x="360" y="268" text-anchor="middle" class="sk-sub">④ 검사를 마친 답이 앱으로 돌아온다 (인용 포함)</text>
</svg>
<figcaption>Copilot은 AI 자체라기보다 Graph·LLM·검사를 묶는 조율자다. 화살표 번호는 아래 네 단계와 같다.</figcaption>
</figure>

### ① 받기

Teams·Word 같은 앱에서 사용자의 질문(프롬프트)을 받는다.

### ② 다듬기와 그라운딩

Copilot이 질문을 더 구체적으로 다듬고, 입력 파일이나 **Microsoft Graph로 찾은 내용**을 붙여 LLM에 보낸다. 질문과 관련된 자료를 찾아 LLM에게 함께 주는 것을 **그라운딩(grounding)** 이라고 한다. Graph 데이터는 어휘·의미 기반 색인(semantic index)으로 찾는다.

### ③ 후처리

LLM이 돌려준 답을 그대로 내보내지 않는다. Graph에 대한 추가 그라운딩, **책임 있는 AI 검사**(콘텐츠 분류기 등), **보안·규정 준수·개인정보 검사**, 명령 생성이 여기서 일어난다. 프롬프트 인젝션(탈옥 시도)을 막는 분류기도 이 보호 장치에 포함된다.

### ④ 돌려주기

검사를 마친 답을 앱으로 돌려준다. 업무 문서를 근거로 한 답에는 가능한 경우 출처(인용)가 붙는다. 생성형 AI의 답은 100% 정확하다고 보장되지 않으니 **사람이 검토**하는 단계까지가 한 세트다.

> Copilot의 LLM은 Microsoft가 운영하는 모델(Azure OpenAI)뿐 아니라 Anthropic·OpenAI 같은 서브프로세서가 제공하는 모델일 수도 있고, 관리자가 이런 모델의 사용 여부를 정할 수 있다. 모델이 바뀌어도 조직의 보안·개인정보·규정 준수 설정은 바뀌지 않는다고 문서는 설명한다. 지역 처리 같은 세부 조건은 참고 링크의 개인정보 문서에서 확인한다.
{: .prompt-tip }

---

## 2. 그라운딩은 내 권한만큼 — 그리고 서비스 경계

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="그라운딩과 권한 — 나에게 공유된 문서는 근거로 쓰이고, 권한 없는 문서는 Copilot도 보지 못하고, 모든 사람에게 공유된 문서는 나에게도 열려 있어 답에 나올 수 있다">
  <defs>
    <marker id="nd9-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="nd9-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② Copilot이 볼 수 있는 범위 = 내 권한</text>

  <rect x="10" y="96" width="150" height="66" rx="8" class="sk-box"/>
  <text x="85" y="124" text-anchor="middle" class="sk-label">alex@contoso.com</text>
  <text x="85" y="144" text-anchor="middle" class="sk-sub">영업팀</text>
  <rect x="220" y="96" width="140" height="66" rx="8" class="sk-box-accent"/>
  <text x="290" y="124" text-anchor="middle" class="sk-label">Copilot</text>
  <text x="290" y="144" text-anchor="middle" class="sk-sub">alex의 권한으로</text>
  <path d="M162,129 L214,129" class="sk-line" marker-end="url(#nd9-m2)"/>

  <rect x="430" y="34" width="280" height="56" rx="8" class="sk-box"/>
  <text x="444" y="58" class="sk-label">영업 보고서</text>
  <text x="444" y="78" class="sk-sub">alex에게 공유됨 → 근거로 사용</text>
  <rect x="430" y="102" width="280" height="56" rx="8" class="sk-box-muted"/>
  <text x="444" y="126" class="sk-label">인사 평가표</text>
  <text x="444" y="146" class="sk-sub">권한 없음 → Copilot도 못 봄</text>
  <rect x="430" y="170" width="280" height="56" rx="8" class="sk-box"/>
  <text x="444" y="194" class="sk-label">전사 공유 폴더</text>
  <text x="444" y="214" class="sk-sub">"모든 사람" 공유 → 나에게도 보임</text>

  <path d="M362,118 L424,66" class="sk-line-accent" marker-end="url(#nd9-a2)"/>
  <path d="M362,130 L404,130" class="sk-line" stroke-dasharray="4 4"/>
  <text x="414" y="136" text-anchor="middle" class="sk-label">✕</text>
  <path d="M362,142 L424,194" class="sk-line-accent" marker-end="url(#nd9-a2)"/>
  <text x="290" y="200" text-anchor="middle" class="sk-sub">보였다면 = 이미 열려 있던 것</text>
  <text x="290" y="218" text-anchor="middle" class="sk-sub">확인할 곳: 공유 설정·그룹 구성원</text>
</svg>
<figcaption>Copilot은 권한을 넘지 않는다. 대신 너무 넓게 공유된 문서는 그대로 드러난다.</figcaption>
</figure>

### 기억할 네 가지

- **최소한 '볼' 권한이 있는 데이터만**

  Copilot은 사용자가 최소한 보기 권한을 가진 조직 데이터만 보여 준다. 다른 Microsoft 365 서비스와 같은 권한 장치를 쓰고, semantic index도 사용자 신원 기준의 접근 경계를 지킨다. 그래서 "Copilot이 다른 팀 문서를 보여 줬어요"라는 문의는 Copilot보다 **그 문서의 공유 범위**부터 본다.

- **Microsoft 365 서비스 경계 안의 서비스**

  Copilot은 SharePoint·Exchange·Teams처럼 Microsoft 365 서비스 경계 안에서 동작하는 서비스로 설명된다. 질문과 답 기록(문서 표현으로 '상호 작용 내용')은 조직의 다른 Microsoft 365 콘텐츠와 같은 계약상 약속에 따라 처리·저장되고, 저장할 때 암호화된다.

- **기반 모델 학습에 쓰지 않는다**

  프롬프트, 응답, Graph로 가져온 데이터는 Copilot이 쓰는 기반(foundation) LLM 학습에 쓰이지 않는다.

- **LLM 호출 위치**

  LLM 호출은 기본적으로 가까운 지역의 데이터센터로 가지만, 사용량이 몰릴 때는 다른 지역으로 갈 수 있다. EU 사용자는 EU Data Boundary 안에서 처리된다.

### 라이선스에 따라 그라운딩 범위가 다르다

| 경험 | 웹 데이터 | 회사 데이터(Graph) |
|---|---|---|
| Copilot Chat (Basic) | 사용 | 파일을 직접 올리거나, 열어 둔 콘텐츠·종량제 에이전트로만 |
| Microsoft 365 Copilot (Basic) | 사용 | 위와 같음 (Graph 자동 그라운딩 없음). 단 Word·Excel 등 앱 안 기능 일부 사용 |
| Microsoft 365 Copilot (Premium, 추가 라이선스) | 사용 | Graph로 **자동** 그라운딩 |

"Copilot이 내 메일을 못 찾아요"는 네트워크가 아니라 **어떤 경험(라이선스)인지**부터 확인할 질문이다. Microsoft 문서도 앱 안 Copilot 경험은 라이선스와 테넌트 설정에 따라 다르다고 적어 둔다.

---

## 3. 네트워크로 보면 — 지난 8일의 길 그대로

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="Copilot이 타는 네트워크 층 — 아래부터 내 PC와 사내망, DNS와 프록시, 로그인과 토큰, HTTPS와 WSS가 쌓이고 각 층을 확인하는 명령이 옆에 있다">
  <text x="0" y="14" class="sk-title">③ Copilot 질문이 타는 층</text>
  <rect x="10" y="36" width="440" height="40" rx="8" class="sk-box-accent"/>
  <text x="24" y="61" class="sk-label">HTTPS · WSS — TCP 443 암호화 연결</text>
  <text x="470" y="61" class="sk-sub">Test-NetConnection -Port 443 (Day 4·5)</text>
  <rect x="10" y="84" width="440" height="40" rx="8" class="sk-box"/>
  <text x="24" y="109" class="sk-label">로그인 · 토큰 — Entra ID</text>
  <text x="470" y="109" class="sk-sub">로그인 기록·토큰 (Day 7)</text>
  <rect x="10" y="132" width="440" height="40" rx="8" class="sk-box"/>
  <text x="24" y="157" class="sk-label">DNS · 프록시 — *.cloud.microsoft 허용</text>
  <text x="470" y="157" class="sk-sub">Resolve-DnsName · netsh (Day 3·8)</text>
  <rect x="10" y="180" width="440" height="40" rx="8" class="sk-box-muted"/>
  <text x="24" y="205" class="sk-label">내 PC · 사내망 — IP · 게이트웨이</text>
  <text x="470" y="205" class="sk-sub">ipconfig · ping (Day 1·2)</text>
</svg>
<figcaption>위층이 되려면 아래층이 먼저 돼야 한다. Day 10에서 이 순서로 장애를 좁힌다.</figcaption>
</figure>

Microsoft Learn의 Copilot 요구 사항 문서는 네트워크 쪽에서 이것들을 요구한다.

- **Microsoft 365 URL·IP 범위와 Copilot 엔드포인트 허용**, Microsoft 365 네트워크 연결 원칙 따르기 (Day 8에서 본 그 문서)
- **`*.cloud.microsoft` 도메인 전체 허용.** 일부 하위 주소만 골라 허용하는 방식은 지원하지 않는다. Copilot 앱 주소가 `copilot.cloud.microsoft`로 바뀌는 중이라 더 중요하다
- **WSS(WebSocket Secure) 연결**: `*.office.com`, `*.cloud.microsoft`, `copilot.cloud.microsoft`까지 WSS가 끝까지 통해야 한다. 경계 장비가 WSS를 막거나, 네트워크 장비의 TLS 검사가 연결에 끼어들거나, 프록시가 연결을 너무 빨리 끊으면 Copilot 연동이 실패할 수 있다

> WSS는 처음에 HTTPS(443)로 연결한 뒤, 그 연결을 열어 둔 채 양쪽이 계속 메시지를 주고받는 방식이다. 그래서 443이 열려 있어도 프록시가 오래 열린 연결을 끊어 버리면 Copilot만 이상하게 동작할 수 있다.
{: .prompt-info }

---

## 4. 오늘의 용어

| 약어·용어 | 풀네임 | 한 줄 뜻 |
|---|---|---|
| LLM | Large Language Model | 많은 텍스트로 학습해 글을 만들고 요약하는 언어 모델 |
| 그라운딩 | Grounding | 질문과 관련된 자료를 찾아 LLM에게 함께 주는 과정 |
| 후처리 | Post-processing | LLM 답을 받은 뒤 하는 추가 그라운딩·책임 있는 AI·보안 검사 |
| RAI | Responsible AI | 책임 있는 AI 원칙과 그에 따른 검사 |
| Semantic index | — | Graph 데이터를 의미 기준으로 찾게 해 주는 색인 |
| WSS | WebSocket Secure | TLS로 암호화된, 계속 열려 있는 양방향 연결 |
| 서비스 경계 | Microsoft 365 service boundary | Microsoft 365의 보안·규정 준수 약속이 적용되는 범위 |

---

## 5. 실습 — 내 PC에서 Copilot까지 확인하기

### 실습 1. Copilot 주소 이름 풀기 (DNS)

```powershell
Resolve-DnsName copilot.cloud.microsoft
```

```text
Name                     Type  TTL  IPAddress
----                     ----  ---  ---------
copilot.cloud.microsoft  A     60   198.51.100.20
```

IP 주소가 나오면 DNS 단계는 통과다. 실제로는 CNAME 줄이 여러 개 먼저 보일 수 있고, 주소는 위치마다 다르다. (결과의 IP는 설명용 예시 값이다)

### 실습 2. 443번 문이 열렸는지

```powershell
Test-NetConnection copilot.cloud.microsoft -Port 443
```

```text
ComputerName     : copilot.cloud.microsoft
RemoteAddress    : 198.51.100.20
RemotePort       : 443
SourceAddress    : 192.168.10.57
TcpTestSucceeded : True
```

`TcpTestSucceeded : True`면 TCP 443 연결까지는 된다. 이 테스트는 TCP 연결만 보므로, WSS나 TLS 검사 문제까지 잡아내지는 못한다.

### 실습 3. Copilot 연결 테스트 페이지

브라우저에서 Microsoft의 [Copilot 앱 연결 테스트](https://connectivity.m365.cloud.microsoft/copilot)를 열고 테스트를 실행한다. `*.cloud.microsoft` 쪽 연결을 확인해 준다. 더 넓은 Microsoft 365 연결은 [Microsoft 365 연결 테스트](https://connectivity.m365.cloud.microsoft)로 본다. 막힌 항목이 있으면 화면을 저장해 네트워크 담당자와 공유한다.

### 실습 4. 답의 출처(인용) 확인

Copilot에게 "내 최근 문서 중 회의 관련 파일 요약해 줘"처럼 업무 데이터가 필요한 질문을 한다.

- 답 아래 **인용 번호**를 눌러 어떤 파일을 근거로 썼는지 본다
- 그 파일을 내가 직접 열 수 있으면, 내 권한 안에 있어서 근거로 쓰인 것이다
- 인용이 전혀 없고 웹 내용만 나온다면, 지금 쓰는 경험(라이선스)이 Graph 자동 그라운딩을 지원하는지 확인한다

> 회사 문서로 실습할 때는 회사 규칙을 지킨다. 민감한 문서 이름이나 내용을 캡처해 외부에 올리지 않는다.
{: .prompt-warning }

---

## 6. 스스로 점검

<details>
<summary>Q1. "Copilot이 다른 부서 문서를 보여 줬어요" — 원인과 확인 지점은?</summary>
<p>Copilot은 사용자가 최소한 볼 권한이 있는 데이터만 보여 준다. 따라서 그 문서가 이미 사용자에게 공유되어 있었던 것이다(예: 모든 사람 공유, 넓은 그룹). SharePoint·OneDrive 공유 설정과 그룹 구성원을 확인한다.</p>
</details>

<details>
<summary>Q2. Test-NetConnection은 True인데 Word에 Copilot이 안 보인다. 무엇부터 볼까?</summary>
<p>네트워크보다 라이선스와 테넌트 설정이다. 앱 안 Copilot 경험은 라이선스·설정에 따라 다르고, 내용을 분석하는 연결된 경험이 꺼져 있어도 Word·Excel 등에서 기능이 보이지 않는다. 관리자는 Microsoft 365 관리 센터의 Copilot 서비스 플랜 진단(<code>copilot missing</code>)으로 확인할 수 있다.</p>
</details>

<details>
<summary>Q3. 443은 열려 있는데 Copilot 답이 중간에 끊기거나 연동이 실패한다. 어떤 구간을 의심할까?</summary>
<p>WSS 연결이다. 프록시·보안 장비가 WSS를 막거나, TLS 검사로 연결에 끼어들거나, 오래 열린 연결을 짧게 끊으면 이런 증상이 날 수 있다. Day 8의 프록시 설정과 Copilot 연결 테스트 결과를 함께 본다.</p>
</details>

다음 Day 10은 마지막 편이다. "Copilot이 안 돼요" 한 문장을 지금까지 배운 순서대로 좁혀 본다.

---

## 같이 보기

- [Day 8 — 회사망에서 M365로: 프록시·VPN](/posts/network-basics-day08-proxy-vpn-m365/)
- [Day 7 — 들어갈 자격: Entra ID 로그인과 토큰](/posts/network-basics-day07-entra-token/)
- [네트워크 기초 EP.07 포트](/posts/network-ep07-port/)
- [네트워크 기초 EP.11 HTTPS](/posts/network-ep11-https/)

---

## 참고

- [Application card: Microsoft Copilot (for organizations) — Microsoft Learn](https://learn.microsoft.com/copilot/plan/microsoft-365-copilot-application-card) (처리 네 단계, 후처리, 그라운딩·색인 용어)
- [Data, Privacy, and Security for Microsoft Copilot — Microsoft Learn](https://learn.microsoft.com/copilot/microsoft-365/microsoft-365-copilot-privacy) (권한 범위, 저장·암호화, 학습에 쓰지 않음, LLM 호출 지역, 연결된 경험)
- [Microsoft Copilot overview — Microsoft Learn](https://learn.microsoft.com/copilot/plan/copilot-overview) (라이선스별 경험, Graph·semantic index 그라운딩)
- [Service components for Copilot (Sensitive and Regulated customers) — Microsoft Learn](https://learn.microsoft.com/compliance/anz/blueprint-copilot-servicecom) (Microsoft 365 서비스 경계, Copilot Orchestrator)
- [Microsoft Copilot requirements — Microsoft Learn](https://learn.microsoft.com/copilot/microsoft-365/microsoft-365-copilot-requirements) (라이선스·Entra ID, `*.cloud.microsoft`, WSS, 연결 테스트)
- [Microsoft Copilot service plan diagnostic tool — Microsoft Learn](https://learn.microsoft.com/copilot/implement/copilot-service-diagnostic-tool) (`copilot missing` 진단)
- [Resolve-DnsName — Microsoft Learn](https://learn.microsoft.com/powershell/module/dnsclient/resolve-dnsname)
- [Test-NetConnection — Microsoft Learn](https://learn.microsoft.com/powershell/module/nettcpip/test-netconnection)
