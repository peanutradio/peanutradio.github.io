---
title: "Copilot Studio Computer Use 설정 — 실행 머신 3가지 고르기"
date: 2027-01-01 06:53:00 +0900
categories: [Copilot Studio]
tags: [copilot-studio, automation, security, cost, power-platform]
description: Computer Use를 업무에 붙일 때 호스티드 브라우저, Cloud PC 풀, 자체 머신 중 무엇을 고를지와 설정 순서, 크레딧 계산, 막히는 지점을 정리했다.
---

> 이 글은 Microsoft Learn의 Copilot Studio Computer Use 문서를 읽고 정리·재구성한 것이다. 문서 기준 순서이며, 내가 실습한 기록은 아니다. 표준 harness(standard harness) 에이전트 기준이고, Microsoft Copilot harness의 Computer Use(프리뷰)는 문서가 따로 있다.
{: .prompt-info }

## 결론 3줄

1. 운영에 쓸 거라면 지금 문서상 프리뷰가 아닌 선택지는 **자체 머신(Bring-your-own machine)** 이다. 호스티드 브라우저와 Cloud PC 풀은 프리뷰다.
2. 설정은 도구를 추가하는 것보다 **머신·계정·허용 목록·검토자**를 정하는 일이 본체다.
3. 비용은 실행 횟수가 아니라 **단계 수**로 나간다. 표준 모델은 단계당 5크레딧, 프리미엄 모델은 15크레딧이다.

Computer Use가 무엇이고 언제 쓰는지는 [5분 신기술 EP.02 — Computer Use](/posts/msai-ep02-computer-use/)에 정리해 두었다. 이 글은 그다음 단계인 "어디에서, 어떻게 돌릴 것인가"를 다룬다.

## 먼저 고를 것: 어느 컴퓨터에서 돌릴까

Computer Use는 Windows 컴퓨터에서 가상 마우스와 키보드로 작업한다. 문서가 제시하는 실행 환경은 세 가지다.

| 판단 항목 | 호스티드 브라우저 | Cloud PC 풀 | 자체 머신 |
|---|---|---|---|
| 상태 | 프리뷰 | 프리뷰 | 프리뷰 표기 없음 |
| 관리 주체 | Microsoft | Microsoft 호스팅, 조직이 Intune으로 관리 | 조직 |
| Entra 조인·Intune | 테넌트에 조인 안 됨 | 조인·등록됨 | 조직 구성에 따름 |
| 회사 리소스 접근 | 지원 안 함 | 가능 | 가능(네트워크·계정에 따름) |
| 커스텀 데스크톱 앱 | 지원 안 함 | Windows 앱 작업용 | 설치해서 사용 |
| 확장 | 수요에 따라 제한 | 풀당 최대 10대 자동 확장 | 머신당 순차 실행 |
| 과금 외 비용 | 문서의 머신 비교에 별도 언급 없음 | Azure 종량제 미터 | 머신 운영 비용 |
| 어울리는 용도 | 웹 자동화 맛보기 | 검증, 확장 시험 | 운영, 사내 프로그램 |

고르는 기준은 간단하다.

- **공개 웹 화면만 빨리 시험**해 보려면 호스티드 브라우저
- **회사 계정으로 M365·SharePoint에 접근하면서 머신 관리를 덜고** 싶으면 Cloud PC 풀(프리뷰 조건 감수)
- **사내 전용 프로그램, 운영 업무**면 자체 머신

<figure class="sketch">
<svg viewBox="0 0 720 300" role="img" aria-label="회사 리소스나 데스크톱 앱이 필요 없고 시험만 할 때는 호스티드 브라우저, 필요하고 운영 업무라면 자체 머신, 필요하지만 검증 단계라면 Cloud PC 풀을 고른다">
  <defs>
    <marker id="copi-cu-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 머신 고르기 — 질문 두 개</text>
  <rect x="200" y="36" width="320" height="52" rx="8" class="sk-box-accent"/>
  <text x="360" y="60" text-anchor="middle" class="sk-label">회사 리소스나 사내 앱이 필요한가?</text>
  <text x="360" y="78" text-anchor="middle" class="sk-sub">사내 시스템 · M365 · 전용 프로그램</text>
  <path d="M250,90 L130,144" class="sk-line" marker-end="url(#copi-cu-m1)"/>
  <text x="165" y="112" text-anchor="middle" class="sk-sub">아니오</text>
  <path d="M470,90 L520,144" class="sk-line" marker-end="url(#copi-cu-m1)"/>
  <text x="515" y="112" text-anchor="middle" class="sk-sub">예</text>
  <rect x="20" y="146" width="220" height="64" rx="8" class="sk-box-muted"/>
  <text x="130" y="172" text-anchor="middle" class="sk-label">호스티드 브라우저</text>
  <text x="130" y="192" text-anchor="middle" class="sk-sub">프리뷰 · 시험용</text>
  <rect x="380" y="146" width="280" height="52" rx="8" class="sk-box-accent"/>
  <text x="520" y="178" text-anchor="middle" class="sk-label">지금 운영에 올릴 일인가?</text>
  <path d="M460,200 L385,234" class="sk-line" marker-end="url(#copi-cu-m1)"/>
  <text x="400" y="214" text-anchor="middle" class="sk-sub">예</text>
  <path d="M580,200 L620,234" class="sk-line" marker-end="url(#copi-cu-m1)"/>
  <text x="625" y="214" text-anchor="middle" class="sk-sub">검증 중</text>
  <rect x="260" y="236" width="210" height="52" rx="8" class="sk-box"/>
  <text x="365" y="268" text-anchor="middle" class="sk-label">자체 머신</text>
  <rect x="500" y="236" width="210" height="52" rx="8" class="sk-box"/>
  <text x="605" y="260" text-anchor="middle" class="sk-label">Cloud PC 풀</text>
  <text x="605" y="278" text-anchor="middle" class="sk-sub">프리뷰</text>
</svg>
<figcaption>머신 선택은 성능보다 "회사 안으로 들어가야 하는가"와 "운영에 올릴 것인가"가 가른다.</figcaption>
</figure>

## 단계별 순서

### 1. 관리자 스위치부터 확인

Power Platform 관리 센터에서 **Manage → Environments → 환경 선택 → Settings → Product → Features → Computer use** 토글을 확인한다. 쓰지 않을 환경은 여기서 끈다. CLI로 끌 때는 아래 명령이다.

```bash
pac auth create
pac env update-settings --environment <envid> --name iscomputeruseinmcsenabled --value false
```

호스티드 브라우저는 **Manage → Tenant settings → Hosted browser in computer use** 에서 테넌트 단위로 끌 수 있다.

### 2. 머신 준비 (자체 머신 기준)

1. Power Automate for desktop **2.61.132.25266 이상**을 설치한다. 설치할 때 **Install the machine-runtime app to connect to the Power Automate cloud portal** 옵션을 체크하고, 브라우저 작업이 있으면 웹 확장도 설치한다.
2. **Power Automate machine runtime** 앱에서 로그인하고, 사용할 환경에 머신을 등록한다.
3. [Power Automate](https://make.powerautomate.com/)의 **Machines → 해당 머신 → Settings** 에서 **Enable for computer use** 를 켜고 **Save** 한다.

문서는 Computer Use 전용 머신을 두라고 권한다. 사람이 같이 쓰는 PC는 피한다.

### 3. Cloud PC 풀을 쓴다면 관리자 사전 작업

- Intune 장치 유형 등록 제한에서 **Allow Windows (MDM) platform for corporate enrollment** 설정
- Microsoft Remote Desktop 서비스 주체(`a4a365df-50f1-4397-bc59-1a1564b8bb9c`)에 RDP용 Entra 인증 사용 설정
- 동적 장치 그룹을 만들고 동의 창 숨김 대상으로 등록. 규칙은 `(device.enrollmentProfileName -startsWith "CPCPool_")`

동적 그룹에는 Entra ID P1(또는 Intune for Education) 라이선스가 필요하다. 풀 생성은 도구의 **Machines** 항목에서 **Cloud PC pool → Add new** 로 하고, 프로비저닝에 최대 30분이 걸릴 수 있다.

### 4. 에이전트에 도구 추가

에이전트에 **생성형 오케스트레이션**이 켜져 있어야 한다.

1. 에이전트의 **Tools** 페이지 → **Add tool** → **New tool** → **Computer use**
2. 작업 지시를 입력하고 **Add and configure**
3. **Name, Description, Model, Instructions** 를 채우고, **Machine** 과 **Connection** 을 지정한 뒤 **Save**

지시문에는 전체 URL, 정확한 앱 이름, "제출까지 하라" 같은 행동을 명시한다. 긴 작업은 번호 목록으로 나눈다.

### 5. 계정과 울타리 설정

- **Credentials to use**

  기본값은 제작자 자격 증명(Maker-provided)이다. 자율 실행에는 맞지만, 이 상태로 에이전트를 공유하면 사용자가 **제작자 권한으로** 머신에서 동작하게 된다. 대화형이면 최종 사용자 자격 증명을 검토한다.

- **Stored credentials**

  실행 중 로그인 창에 넣을 계정이다. Power Platform 내부 저장소 또는 Azure Key Vault를 고른다.

- **Access control**

  허용할 웹사이트와 데스크톱 앱만 등록한다. 기본값은 제한 없음이다.

- **Enforce HTTPS**

  켜면 HTTP 사이트에서는 동작하지 않는다.

- **Human supervision**

  검토자를 최소 1명 지정한다. 비워 두면 확인이 필요한 순간 실행이 실패한다.

### 6. 테스트, 로그, 게시

**Test** 를 누르면 왼쪽에 판단·행동 로그, 오른쪽에 머신 화면이 보인다. 게시 전에 로그 보존 기간을 확인한다. **환경 Settings → Features** 의 Computer Use 로그 보존 기본값은 **7일**이다. 감사가 필요하면 **Send audit logs to Microsoft Purview** 를 켠다. Purview에서는 **CUAOperation** 활동으로 남는다.

## 비용 계산법

Computer Use는 Agent action 요율로 과금되며, 단계(step)마다 크레딧이 나간다.

**월 크레딧 = 1회 실행 단계 수 × 단계당 크레딧 × 월 실행 횟수**

문서 예시처럼 4단계짜리 근무시간표 입력은 표준 모델 20크레딧, 프리미엄 모델 60크레딧이다. 이 작업을 월 500회 돌린다고 가정하면(가정치) 1만 크레딧과 3만 크레딧 차이가 난다. 화면이 복잡하면 단계가 늘기 때문에, 테스트 로그에서 실제 단계 수를 세고 곱해야 한다.

| 모델 | 등급·상태 | 단계당 크레딧 |
|---|---|---|
| Computer-Using Agent (CUA) | 표준 · GA | 5 |
| GPT-6 Sol | 표준 · GA | 5 |
| Claude Sonnet 4.5 | 표준 · GA | 5 |
| Claude Sonnet 4.6 | 표준 · 실험 | 5 |
| Claude Opus 4.6 | 프리미엄 · 실험 | 15 |

Anthropic 모델은 관리자가 환경의 외부 모델 접근을 켜야 쓸 수 있다. 또 Computer Use 사용분은 **Microsoft 365 Copilot 사용자 라이선스에 포함되지 않는다.** 전체 견적 방법은 [Copilot Studio 크레딧 비용 계산법](/posts/copilot-studio-credit-cost-estimate-guide/)을 함께 보면 된다.

Cloud PC 풀은 크레딧과 별개로 Azure 종량제 미터가 붙는다. 평가용으로는 결제 계획 없이 테넌트당 풀 2개까지 만들 수 있다. 내장 테스트 채팅에서 실행한 사용분은 과금되지 않고, 게시한 에이전트의 자율 실행에는 테넌트당 50시간이 무료로 제공된다.

## 자주 막히는 지점

### 1. "Multi-factor auth (MFA) was detected"

Entra ID 자격 증명을 쓰는데 머신에 NLA가 켜져 있거나 원격 데스크톱에 Entra 인증이 요구될 때 난다. 문서는 해당 계정의 MFA 예외 또는 인증서 기반 인증을 안내한다. MFA 예외는 보안 정책 담당자와 먼저 합의하고, 전용 계정으로 범위를 좁히는 편이 낫다.

### 2. 연결이 끊긴 세션이 남아 있음

연결에 쓰는 계정의 세션이 대상 머신에 남아 있으면 실패한다. 원격 데스크톱으로 접속해 **창만 닫지 말고 로그아웃**한다. "An automation is already running" 오류는 테스트 직후라면 2~3분 뒤 다시 시도한다.

### 3. 허용 목록에 없는 사이트·앱

`CuaWebsiteIsNotAllowlisted`, `CuaDesktopAppIsNotAllowlisted` 오류다. 도구의 Access control에 추가한다. 앱 이름은 작업 관리자(Ctrl+Shift+Esc)의 **Processes** 탭에서 확인한다. 참고로 허용 목록은 **조작을 막는 것이지 여는 것까지 막지는 않는다.** 웹 접근은 Edge 정책 같은 머신 쪽 통제를 같이 걸어야 한다.

### 4. 게시했는데 결과가 안 온다

**Microsoft Copilot(Teams의 Copilot 포함)에 게시한 에이전트는 Computer Use를 지원하지 않는다.** 토픽에서 Computer Use를 실행하는 것, 멀티 스크린, 호스티드 머신 그룹도 지원하지 않는다. 게시 채널부터 정하고 설계한다.

### 5. 호스티드 브라우저가 간헐적으로 실패

"No machine able to run the automation has been found"는 이미 세션이 하나 떠 있거나 수요 제한에 걸렸을 때 날 수 있다. 사용자당 활성 세션은 1개, 세션 길이는 최대 3시간이다.

## 실무에서 달라지는 점

- **인프라 담당자**

  자동화 전용 PC와 전용 계정이 새 관리 대상이 된다. 패치, 앱 설치 제한(App Control), Edge 허용 사이트, 최소 권한을 서버처럼 관리한다. 같은 머신의 실행은 줄을 서므로, 동시 업무가 몇 건인지 먼저 센다.

- **M365·Power Platform 관리자**

  환경별 Computer use 토글과 호스티드 브라우저 설정을 도입 전에 정한다. 로그 7일 보존이 조직의 감사 기간에 맞는지 확인한다.

- **예산 담당자**

  M365 Copilot 라이선스가 있어도 크레딧이 나간다. PoC에서 작업 1회당 단계 수를 측정해 월 예상치를 만든다.

- **교육할 때**

  "확인 메일이 올 테니 안전하다"고 가르치면 안 된다. 사람 확인 요청은 모델의 확률적 판단으로 발생해서, 필요한 순간에 안 뜰 수 있다. 검토 요청에는 비밀번호나 개인정보를 답하지 않는다는 것도 같이 알려야 한다.

- **업무 선정**

  API나 커넥터가 있으면 그쪽이 먼저다. 문서는 금융 거래처럼 민감하거나 위험한 작업을 의도한 용도에서 제외한다.

## 참고

- [Automate web and desktop apps with computer use](https://learn.microsoft.com/en-us/microsoft-copilot-studio/computer-use)
- [Configure where computer use runs](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-where-computer-use-runs)
- [Use Cloud PC pool for computer user runs (preview)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/use-cloud-pc-pool)
- [Human supervision of computer use](https://learn.microsoft.com/en-us/microsoft-copilot-studio/human-supervision-computer-use)
- [Monitor computer use](https://learn.microsoft.com/en-us/microsoft-copilot-studio/monitor-computer-use)
- [Administer computer use](https://learn.microsoft.com/en-us/microsoft-copilot-studio/administer-computer-use)
- [Troubleshooting and limitations of computer use](https://learn.microsoft.com/en-us/microsoft-copilot-studio/troubleshooting-computer-use)
- [FAQ for the computer use tool](https://learn.microsoft.com/en-us/microsoft-copilot-studio/faqs-computer-use)
- [Billing rates and management](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-messages-management)
