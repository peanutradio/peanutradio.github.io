---
title: "네트워크 입문 Day 7 — 들어갈 자격: Entra ID 로그인과 토큰"
date: 2026-12-09 08:10:00 +0900
categories: [Study Notes, 네트워크 입문]
tags: [networking, microsoft-365, hands-on]
description: 네트워크 입문 공부 노트 일곱째 날. 인증과 권한 부여의 차이, Entra ID 로그인이 액세스 토큰(유효기간 있는 출입증)이 되는 흐름, 위임 권한과 앱 권한, 동의를 그림으로 잡고 jwt.ms와 dsregcmd로 직접 확인한다.
---

[Day 6](/posts/network-basics-day06-api-json-graph/)에서 Graph Explorer로 `/me`를 불러 내 정보를 JSON으로 받아 봤다.
그때 Graph Explorer가 요청마다 몰래 붙여 보낸 것이 있다. **액세스 토큰**이다.
헬프데스크에서 "로그인은 됐는데 접근이 거부됐대요"라는 말을 들으면, 막힌 곳은 대개 로그인 그 자체가 아니라 이 토큰 쪽이다.

오늘 Day 7의 결론은 두 줄이다.

- 로그인은 **인증**까지다. Entra ID가 비밀번호·MFA와 조건부 액세스 검사를 통과시키면 **액세스 토큰(유효기간 있는 출입증)** 을 내주고, 앱은 그 토큰을 들고 API를 부른다
- 권한은 두 종류다. **위임 권한(`scp`)** 은 로그인한 사람 대신 그 사람 몫만, **앱 권한(`roles`)** 은 사용자 없이 앱 혼자이며 관리자만 동의할 수 있다


---

## 영상으로 보기

이 글의 내용과 실습을 영상으로도 정리했다. (네트워크 실습 랩 Day 7)

{% include embed/youtube.html id='umwrFDApdw8' %}

같은 주제의 쇼츠 2편은 이어서 이틀 동안 하나씩 공개된다.

---

## 1. 인증과 권한 부여, 그리고 로그인 흐름

두 단어가 비슷해 보여서 자주 섞어 쓰는데, 묻는 질문이 다르다.

| 구분 | 묻는 것 | 결과물 |
|---|---|---|
| 인증 (Authentication) | "너 누구야?" — 비밀번호, MFA로 신원 확인 | ID 토큰 (로그인 증명) |
| 권한 부여 (Authorization) | "그래서 뭘 해도 돼?" — 허락된 API·데이터 범위 | 액세스 토큰 (API 호출용) |

Microsoft 365 앱 하나에 로그인할 때 실제로 일어나는 순서는 이렇다.

<figure class="sketch">
<svg viewBox="0 0 720 270" role="img" aria-label="로그인 흐름 — 앱이 사용자를 Entra ID로 보내 비밀번호와 MFA로 인증하고, 조건부 액세스 정책을 통과하면 액세스 토큰이 발급되며, 앱은 그 토큰을 들고 Microsoft 365에 요청한다. 정책에 막히면 토큰이 발급되지 않는다">
  <defs>
    <marker id="nd7-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="nd7-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 로그인이 토큰이 되기까지</text>

  <rect x="2" y="44" width="122" height="62" rx="8" class="sk-box"/>
  <text x="63" y="70" text-anchor="middle" class="sk-label">사용자 · 앱</text>
  <text x="63" y="90" text-anchor="middle" class="sk-sub">alex@contoso.com</text>

  <rect x="150" y="44" width="122" height="62" rx="8" class="sk-box-accent"/>
  <text x="211" y="70" text-anchor="middle" class="sk-label">Entra ID</text>
  <text x="211" y="90" text-anchor="middle" class="sk-sub">비밀번호 + MFA</text>

  <rect x="298" y="44" width="122" height="62" rx="8" class="sk-box"/>
  <text x="359" y="70" text-anchor="middle" class="sk-label">조건부 액세스</text>
  <text x="359" y="90" text-anchor="middle" class="sk-sub">장소 · 기기 검사</text>

  <rect x="446" y="44" width="122" height="62" rx="8" class="sk-box-accent"/>
  <text x="507" y="70" text-anchor="middle" class="sk-label">액세스 토큰</text>
  <text x="507" y="90" text-anchor="middle" class="sk-sub">유효기간 있는 출입증</text>

  <rect x="594" y="44" width="124" height="62" rx="8" class="sk-box"/>
  <text x="656" y="70" text-anchor="middle" class="sk-label">Microsoft 365</text>
  <text x="656" y="90" text-anchor="middle" class="sk-sub">토큰 확인 후 응답</text>

  <path d="M126,75 L146,75" class="sk-line" marker-end="url(#nd7-m1)"/>
  <path d="M274,75 L294,75" class="sk-line" marker-end="url(#nd7-m1)"/>
  <path d="M422,75 L442,75" class="sk-line-accent" marker-end="url(#nd7-a1)"/>
  <path d="M570,75 L590,75" class="sk-line-accent" marker-end="url(#nd7-a1)"/>

  <text x="63" y="132" text-anchor="middle" class="sk-sub">① 앱이 로그인 화면으로</text>
  <text x="211" y="132" text-anchor="middle" class="sk-sub">② 인증 (너 누구야?)</text>
  <text x="359" y="132" text-anchor="middle" class="sk-sub">③ 1차 인증 뒤 정책 검사</text>
  <text x="507" y="132" text-anchor="middle" class="sk-sub">④ 토큰 발급</text>
  <text x="656" y="132" text-anchor="middle" class="sk-sub">⑤ 토큰 들고 API 호출</text>

  <path d="M359,108 L359,186" class="sk-line" stroke-dasharray="4 4" marker-end="url(#nd7-m1)"/>
  <rect x="250" y="190" width="218" height="52" rx="8" class="sk-box-muted"/>
  <text x="359" y="212" text-anchor="middle" class="sk-label">정책에 막힘</text>
  <text x="359" y="230" text-anchor="middle" class="sk-sub">④가 일어나지 않는다 = 토큰 없음</text>
  <text x="360" y="264" text-anchor="middle" class="sk-sub">값은 모두 설명용 예시 (contoso.com은 문서용 가상 회사)</text>
</svg>
<figcaption>로그인 성공(②)과 API 호출 성공(⑤) 사이에는 정책 검사(③)와 토큰(④)이 있다.</figcaption>
</figure>

### 기억할 세 가지

- **MFA (다단계 인증)**

  비밀번호 하나로 끝내지 않고 휴대폰 앱 알림, 문자 같은 두 번째 수단을 더 요구하는 것. 인증(②) 단계의 일이다.

- **조건부 액세스 (Conditional Access)**

  "이 사용자가 이 앱에 들어오려면, 이 조건을 만족해야 한다"는 if-then 규칙이다. 접속 위치(IP), 기기 상태, 앱 종류 같은 신호를 본다. Microsoft 문서 기준으로 **1차 인증이 끝난 뒤** 적용되고, 차단 정책에 걸리면 토큰이 발급되지 않는다.

- **로그인 성공 ≠ 접근 성공**

  비밀번호와 MFA를 통과해도, 정책에 막히거나 앱에 권한이 없으면 여전히 거부된다. "로그인은 되는데요"라는 말만 듣고 계정 문제를 끝냈다고 보면 안 된다.

> 조건부 액세스는 Day 2에서 본 **공인 IP**를 신호로 쓰기도 한다. 그래서 사무실에서는 되는데 재택·핫스팟에서만 막히는 경우가 생긴다.
{: .prompt-tip }

---

## 2. 토큰 = 유효기간 있는 출입증

Microsoft ID 플랫폼이 쓰는 토큰은 세 가지다.

| 토큰 | 하는 일 | 비유 |
|---|---|---|
| ID 토큰 | 사용자가 로그인했다는 증명 (인증) | 신분증 확인 도장 |
| 액세스 토큰 | API를 불러도 된다는 증명 (권한) | 유효기간 있는 출입증 |
| refresh 토큰 | 만료된 액세스 토큰을 조용히 새로 받는 데 씀 | 출입증 재발급 신청서 |

액세스 토큰의 기본 수명은 발급할 때 **60~90분 사이에서 무작위**로 정해진다(평균 75분). 한꺼번에 만료돼 재발급 요청이 몰리지 않게 일부러 흩어 놓은 것이다. 조건부 액세스를 쓰지 않는 테넌트에서는 Teams·Microsoft 365 같은 클라이언트의 기본값이 2시간이다. 만료되면 앱이 refresh 토큰으로 새 액세스 토큰을 받아 오기 때문에 사용자는 다시 로그인하지 않아도 된다.

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="JWT 구조 — 토큰은 점으로 나뉜 헤더, 페이로드, 서명 세 덩어리이고, 페이로드에 aud, scp 또는 roles, exp, tid 같은 클레임이 들어 있다">
  <defs>
    <marker id="nd7-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 출입증의 실제 모습 — JWT</text>

  <rect x="10" y="40" width="190" height="58" rx="8" class="sk-box-muted"/>
  <text x="105" y="65" text-anchor="middle" class="sk-label">헤더</text>
  <text x="105" y="84" text-anchor="middle" class="sk-sub">형식 · 서명 방식</text>
  <text x="215" y="76" text-anchor="middle" class="sk-label">.</text>
  <rect x="230" y="40" width="260" height="58" rx="8" class="sk-box-accent"/>
  <text x="360" y="65" text-anchor="middle" class="sk-label">페이로드</text>
  <text x="360" y="84" text-anchor="middle" class="sk-sub">클레임 = 출입증에 적힌 정보</text>
  <text x="505" y="76" text-anchor="middle" class="sk-label">.</text>
  <rect x="520" y="40" width="190" height="58" rx="8" class="sk-box-muted"/>
  <text x="615" y="65" text-anchor="middle" class="sk-label">서명</text>
  <text x="615" y="84" text-anchor="middle" class="sk-sub">위조를 막는 도장</text>

  <path d="M360,100 L360,124" class="sk-line" marker-end="url(#nd7-m2)"/>
  <rect x="120" y="128" width="480" height="96" rx="8" class="sk-box"/>
  <text x="140" y="150" class="sk-label">aud</text>
  <text x="220" y="150" class="sk-sub">받을 API (예: https://graph.microsoft.com) — 어느 건물용?</text>
  <text x="140" y="170" class="sk-label">scp / roles</text>
  <text x="220" y="170" class="sk-sub">위임 권한 / 앱 권한 목록 — 어느 문까지?</text>
  <text x="140" y="190" class="sk-label">exp</text>
  <text x="220" y="190" class="sk-sub">만료 시각 (숫자로 된 시간) — 언제까지?</text>
  <text x="140" y="210" class="sk-label">tid</text>
  <text x="220" y="210" class="sk-sub">테넌트 ID — 어느 회사 출입증?</text>
  <text x="360" y="244" text-anchor="middle" class="sk-sub">세 덩어리는 각각 인코딩된 글자라, 디코더로 열면 JSON으로 읽힌다</text>
</svg>
<figcaption>내용은 열어 볼 수 있지만, 토큰 자체는 비밀번호급이다. 가진 사람이 그동안 나인 척할 수 있다.</figcaption>
</figure>

### 401과 403은 다르다

토큰이 있다고 끝이 아니다. Microsoft Graph는 토큰 문제를 두 가지 상태 코드로 구분해 돌려준다.

- **401 Unauthorized**

  인증 정보가 없거나 맞지 않는다. 토큰을 안 붙였거나, 만료됐거나, 잘못된 토큰이다.

- **403 Forbidden**

  토큰은 있는데 접근이 거부됐다. 필요한 권한(`scp`·`roles`)이 없거나, 다른 API용 토큰(`aud` 불일치)이거나, 라이선스·조건부 액세스 문제다.

> 403이 나오면 다시 로그인하기보다 **토큰을 열어 `aud`와 `scp`/`roles`부터** 본다. 권한이 없는 토큰은 백 번 새로 받아도 403이다.
{: .prompt-tip }

---

## 3. 위임 권한 vs 앱 권한, 그리고 동의

<figure class="sketch">
<svg viewBox="0 0 720 260" role="img" aria-label="위임 권한과 앱 권한 비교 — 위임 권한은 로그인한 사용자 대신 그 사람이 볼 수 있는 것만 접근하고 토큰의 scp 클레임에 적히며 사용자나 관리자가 동의할 수 있다. 앱 권한은 사용자 없이 앱 혼자 테넌트 전체 범위까지 접근할 수 있고 roles 클레임에 적히며 관리자만 동의할 수 있다">
  <defs>
    <marker id="nd7-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="nd7-a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 위임 권한 vs 앱 권한</text>

  <rect x="4" y="32" width="346" height="214" rx="10" class="sk-box-muted"/>
  <text x="18" y="52" class="sk-sub">위임 권한 (Delegated) · 사용자가 있을 때</text>
  <rect x="22" y="66" width="90" height="48" rx="8" class="sk-box"/>
  <text x="67" y="94" text-anchor="middle" class="sk-label">사용자</text>
  <text x="128" y="94" text-anchor="middle" class="sk-label">+</text>
  <rect x="144" y="66" width="90" height="48" rx="8" class="sk-box"/>
  <text x="189" y="94" text-anchor="middle" class="sk-label">앱</text>
  <path d="M236,90 L306,90" class="sk-line" marker-end="url(#nd7-m3)"/>
  <text x="326" y="94" text-anchor="middle" class="sk-label">API</text>
  <text x="22" y="146" class="sk-label">그 사람이 볼 수 있는 것만</text>
  <text x="22" y="168" class="sk-sub">토큰 클레임: scp (예: User.Read Mail.Read)</text>
  <text x="22" y="188" class="sk-sub">동의: 사용자 본인 또는 관리자</text>
  <text x="22" y="208" class="sk-sub">예: 내가 로그인한 앱이 "내 메일" 읽기</text>
  <text x="22" y="228" class="sk-sub">흐름: 인증 코드 흐름 등 (로그인 화면 있음)</text>

  <rect x="370" y="32" width="346" height="214" rx="10" class="sk-box-accent"/>
  <text x="384" y="52" class="sk-sub">앱 권한 (Application) · 사용자가 없을 때</text>
  <rect x="388" y="66" width="120" height="48" rx="8" class="sk-box"/>
  <text x="448" y="88" text-anchor="middle" class="sk-label">앱 혼자</text>
  <text x="448" y="104" text-anchor="middle" class="sk-sub">서비스 · 백그라운드</text>
  <path d="M510,90 L670,90" class="sk-line-accent" marker-end="url(#nd7-a3)"/>
  <text x="692" y="94" text-anchor="middle" class="sk-label">API</text>
  <text x="388" y="146" class="sk-label">권한에 해당하는 데이터 전부 가능</text>
  <text x="388" y="168" class="sk-sub">토큰 클레임: roles (예: User.Read.All)</text>
  <text x="388" y="188" class="sk-sub">동의: 관리자만</text>
  <text x="388" y="208" class="sk-sub">예: 야간 서비스가 여러 사람 메일 처리</text>
  <text x="388" y="228" class="sk-sub">흐름: 클라이언트 자격 증명 (로그인 화면 없음)</text>
</svg>
<figcaption>같은 이름의 권한이라도 위임이냐 앱이냐에 따라 닿는 범위가 완전히 다르다.</figcaption>
</figure>

Microsoft 문서의 예가 이해하기 쉽다. `Files.Read.All`을 **위임 권한**으로 받은 앱은 로그인한 사용자가 직접 열 수 있는 파일만 읽는다. 같은 `Files.Read.All`을 **앱 권한**으로 받은 앱은 테넌트의 모든 파일을 읽을 수 있다.

| 비교 | 위임 권한 | 앱 권한 |
|---|---|---|
| 상황 | 사용자가 로그인해 있음 | 사용자 없음 (서비스·데몬) |
| 닿는 범위 | 앱 권한 ∩ 그 사용자의 권한 | 권한에 해당하는 데이터 전부 |
| 토큰의 칸 | `scp` | `roles` |
| 누가 동의하나 | 사용자(자기 데이터) 또는 관리자(전체) | 관리자만 |
| 다른 이름 | scope, OAuth2 권한 범위 | app role, 앱 전용 권한 |

- **동의(consent)**

  앱에 권한을 허락하는 일이다. 처음 쓰는 앱이 "이 앱이 다음 권한을 요청합니다" 창을 띄우는 게 사용자 동의, 관리자가 조직 전체를 대신해 허락하는 게 관리자 동의다. 회사 설정에 따라 사용자 동의 자체를 막아 두기도 한다.

- **최소 권한**

  필요한 만큼만 준다. 내 정보만 읽으면 되는 앱에 `User.Read.All` 앱 권한을 주면, 그 앱이 털렸을 때 회사 전체 사용자 정보가 같이 나간다.

---

## 4. 오늘의 용어

| 약어 | 풀네임 | 한 줄 뜻 |
|---|---|---|
| MFA | Multi-Factor Authentication | 비밀번호 외 수단을 하나 더 요구하는 인증 |
| OAuth 2.0 | Open Authorization 2.0 | 토큰으로 권한을 넘겨주는 표준 |
| OIDC | OpenID Connect | OAuth 2.0 위에 로그인(신원 확인)을 더한 표준 |
| JWT | JSON Web Token | 헤더.페이로드.서명 형식의 토큰 |
| SSO | Single Sign-On | 한 번 로그인으로 여러 앱 사용 |
| PRT | Primary Refresh Token | Windows 로그인 때 받는 SSO용 기본 토큰 |
| aud · scp · roles · exp · tid | audience · scope · roles · expiration · tenant ID | 받을 API · 위임 권한 · 앱 권한 · 만료 · 테넌트 |

---

## 5. 실습 — 토큰과 내 PC의 등록 상태 확인하기

### 실습 1. jwt.ms로 토큰 열어 보기

1. Day 6의 Graph Explorer에서 **실습용 계정**으로 로그인한 뒤, Access token 탭의 토큰을 복사한다
2. 브라우저로 `https://jwt.ms`를 열고 붙여 넣는다
3. Decoded token 화면에서 `aud`, `scp`, `exp`, `tid`를 찾는다

```json
{
  "aud": "https://graph.microsoft.com",
  "scp": "openid profile User.Read Mail.Read",
  "exp": 1795396800,
  "tid": "<테넌트 ID>",
  "upn": "alex@contoso.com"
}
```

- **aud** = Graph용 토큰인지. 주소(`https://graph.microsoft.com`) 대신 Graph의 앱 ID(`00000003-0000-0000-c000-000000000000`)로 보이기도 한다
- **scp** = 지금 동의된 위임 권한. 앱 권한 토큰이라면 `scp` 대신 `roles`가 보인다
- **exp** = 만료 시각. 1970년 1월 1일부터 센 초 단위 숫자다

> 토큰은 비밀번호와 같다. **회사 실계정의 토큰을 채팅, 티켓, 블로그, 화면 캡처로 공유하지 않는다.** jwt.ms 같은 디코더도 실습용 계정의 토큰으로만 쓰고, 다 봤으면 창을 닫는다. Microsoft 문서도 디코딩은 검증·디버깅 용도로만 안내한다.
{: .prompt-warning }

### 실습 2. 이 PC는 어디에 조인됐나 (dsregcmd)

```powershell
dsregcmd /status
```

```text
+----------------------------------------------------------------------+
| Device State                                                         |
+----------------------------------------------------------------------+
             AzureAdJoined : YES
          EnterpriseJoined : NO
              DomainJoined : NO
```

`AzureAdJoined`와 `DomainJoined` 두 줄로 기기 상태를 읽는다.

| AzureAdJoined | DomainJoined | 기기 상태 |
|---|---|---|
| YES | NO | Microsoft Entra 조인 |
| NO | YES | 사내 AD 도메인 조인만 |
| YES | YES | Microsoft Entra 하이브리드 조인 |

개인 PC에 회사 계정만 추가한 경우(Microsoft Entra 등록)는 아래쪽 **User State** 구역의 `WorkplaceJoined : YES`로 보인다. 조건부 액세스의 "회사 기기만 허용" 같은 조건은 이런 기기 등록 상태를 근거로 판단한다.

### 실습 3. SSO 열쇠(PRT) 확인

같은 결과를 아래로 내리면 테넌트와 SSO 상태가 나온다.

```text
| Tenant Details |
                TenantName : Contoso
| SSO State |
                AzureAdPrt : YES
      AzureAdPrtUpdateTime : 2026-11-23 00:05:12.000 UTC
```

- **TenantName** = 이 PC가 속한 회사(테넌트)
- **AzureAdPrt : YES** = Windows 로그인 때 받은 기본 토큰(PRT)이 있다. 이 덕분에 Teams, Outlook에 따로 로그인하지 않아도 된다
- **AzureAdPrtUpdateTime** = PRT는 보통 4시간마다 갱신된다. 4시간보다 오래됐다면 갱신이 막힌 것을 의심한다. `AzureAdPrt : NO`면 앱마다 로그인 창이 뜰 수 있다

> `dsregcmd /status`는 Microsoft 문서대로 **일반 사용자 권한**의 PowerShell에서 실행한다. 관리자 권한 창에서 돌리면 User State·SSO State 일부가 사용자 기준으로 나오지 않을 수 있다.
{: .prompt-info }

### 실습 4. 로그인 기록과 조건부 액세스 결과 (관리자 화면)

보고서 읽기 권한(Reports Reader) 이상이 있을 때만 보인다. 없다면 관리자와 같이 본다.

1. Entra 관리 센터(`entra.microsoft.com`) → **Entra ID** → **모니터링 및 상태** → **로그인 로그**
2. 사용자 필터에 `alex@contoso.com`처럼 내 계정을 넣고 최근 기록 하나를 연다
3. **조건부 액세스** 탭에서 정책마다 결과를 본다 — 성공(Success), 실패(Failure), 적용 안 됨(Not Applied)

메뉴 이름은 포털 버전에 따라 조금 다를 수 있다. "로그인은 되는데 막혀요" 문의는 이 탭 한 장으로 원인이 갈리는 경우가 많다.

---

## 6. 스스로 점검

<details>
<summary>Q1. 사용자 없이 밤마다 도는 서비스가 여러 사람의 메일을 처리해야 한다. 어떤 권한이 필요하고, 누가 동의해야 할까?</summary>
<p>앱 권한(Application)이 필요하고, 관리자만 동의할 수 있다. 같은 일을 "내 메일"만 대상으로 로그인한 사용자가 한다면 위임 권한으로 충분하다.</p>
</details>

<details>
<summary>Q2. Graph에서 403이 나왔다. 토큰을 열었더니 aud가 Graph 주소가 아니다. 무엇이 문제일까?</summary>
<p>다른 API용으로 받은 토큰을 Graph에 보낸 것이다. Graph용(aud = graph.microsoft.com 또는 Graph 앱 ID) 토큰을 새로 받아야 한다.</p>
</details>

<details>
<summary>Q3. scp와 roles는 각각 어떤 권한 유형의 토큰에 나타날까?</summary>
<p>scp는 위임 권한 토큰, roles는 앱 권한 토큰이다. 앱 권한 토큰에는 scp가 없다.</p>
</details>

다음 Day 8에서는 회사망의 프록시와 재택 VPN이 Microsoft 365 연결에 어떤 영향을 주는지 정리한다.

---

## 같이 보기

- [Day 6 — 프로그램끼리의 대화: API와 JSON, Graph](/posts/network-basics-day06-api-json-graph/)
- [AD vs Entra ID](/posts/ad-vs-entra-id/)
- [SSO와 SAML·OIDC](/posts/sso-saml-oidc/)
- [네트워크 기초 EP.10 HTTP](/posts/network-ep10-http/)

---

## 참고

- [Microsoft identity platform glossary — Microsoft Learn](https://learn.microsoft.com/entra/identity-platform/developer-glossary) (인증·권한 부여 정의)
- [Access tokens in the Microsoft identity platform — Microsoft Learn](https://learn.microsoft.com/entra/identity-platform/access-tokens) (60~90분 무작위 수명, Teams·M365 2시간, jwt.ms는 검증·디버깅 용도)
- [Tokens and claims overview — Microsoft Learn](https://learn.microsoft.com/entra/identity-platform/security-tokens) (ID·액세스·refresh 토큰)
- [Overview of permissions and consent — Microsoft Learn](https://learn.microsoft.com/entra/identity-platform/permissions-consent-overview) (위임·앱 권한 비교, 동의 주체, Files.Read.All 예)
- [Application and delegated permissions for access tokens — Microsoft Learn](https://learn.microsoft.com/troubleshoot/entra/entra-id/app-integration/application-delegated-permission-access-tokens-identity-platform) (scp·roles 클레임, jwt.ms로 확인)
- [What is Conditional Access? — Microsoft Learn](https://learn.microsoft.com/entra/identity/conditional-access/overview) (1차 인증 뒤 적용)
- [Troubleshoot devices by using the dsregcmd command — Microsoft Learn](https://learn.microsoft.com/entra/identity/devices/troubleshoot-device-dsregcmd) (Device State·User State·SSO State 필드)
- [Troubleshoot primary refresh token issues — Microsoft Learn](https://learn.microsoft.com/entra/identity/devices/troubleshoot-primary-refresh-token) (PRT 4시간 갱신)
- [Microsoft Graph error responses — Microsoft Learn](https://learn.microsoft.com/graph/errors) · [Resolve Microsoft Graph authorization errors](https://learn.microsoft.com/graph/resolve-auth-errors) (401·403, aud 불일치)
- [Sign-in log activity details — Microsoft Learn](https://learn.microsoft.com/entra/identity/monitoring-health/concept-sign-in-log-activity-details) (조건부 액세스 탭 결과 값)
