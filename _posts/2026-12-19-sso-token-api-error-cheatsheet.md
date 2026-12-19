---
title: "SSO·토큰·API 오류, 한 장으로 진단하기 — 기술지원 체크시트"
date: 2026-12-19 17:40:00 +0900
categories: [Study Notes, 기술지원]
tags: [identity, security, observability]
description: "로그인이 안 돼요", "API가 401을 줘요" 같은 문의를 받았을 때 어디부터 볼지 한 장으로 정리했다. 로그인(SSO) → 토큰 → API 호출의 세 층, 401과 403의 차이, 자주 보는 상태 코드와 Entra ID의 AADSTS 오류, 그리고 범위 확인부터 근거까지 5단계 진단 순서.
---

고객 기술지원에서 가장 자주 받는 문의는 결국 세 가지로 모인다. **로그인이 안 된다, 권한이 없다고 나온다, API가 오류를 준다.**
이 세 가지는 따로 보이지만 사실 한 줄로 이어진 흐름이다. 어느 층에서 끊겼는지만 정확히 짚으면 절반은 풀린다.

이 글은 그 흐름을 한 장으로 정리한 내 체크시트다. 개념 자체는 예전에 쓴 [SSO 흐름 정리](/posts/sso-saml-oidc/)와 [Entra 토큰 노트](/posts/network-basics-day07-entra-token/)에 있고, 여기서는 **"오류가 났을 때 어디를 볼까"**에만 집중한다.

## 세 층으로 나눠 보기

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="로그인, 토큰 발급, API 호출의 세 층과 각 층에서 나는 대표 오류">
  <defs>
    <marker id="st-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 문의는 세 층 중 한 곳에서 끊긴다</text>
  <rect x="8" y="40" width="200" height="70" rx="8" class="sk-box"/>
  <text x="108" y="68" text-anchor="middle" class="sk-label">1. 로그인 (SSO)</text>
  <text x="108" y="88" text-anchor="middle" class="sk-sub">IdP: Entra ID · Okta · Auth0</text>
  <rect x="260" y="40" width="200" height="70" rx="8" class="sk-box"/>
  <text x="360" y="68" text-anchor="middle" class="sk-label">2. 토큰 발급</text>
  <text x="360" y="88" text-anchor="middle" class="sk-sub">ID 토큰 · 액세스 토큰</text>
  <rect x="512" y="40" width="200" height="70" rx="8" class="sk-box-accent"/>
  <text x="612" y="68" text-anchor="middle" class="sk-label">3. API 호출</text>
  <text x="612" y="88" text-anchor="middle" class="sk-sub">Authorization: Bearer …</text>
  <path d="M210,75 L256,75" class="sk-line" marker-end="url(#st-m1)"/>
  <path d="M462,75 L508,75" class="sk-line" marker-end="url(#st-m1)"/>
  <rect x="8" y="140" width="200" height="90" rx="8" class="sk-box-muted"/>
  <text x="108" y="164" text-anchor="middle" class="sk-sub">리디렉션 주소 불일치</text>
  <text x="108" y="184" text-anchor="middle" class="sk-sub">MFA·조건부 액세스 차단</text>
  <text x="108" y="204" text-anchor="middle" class="sk-sub">앱에 사용자 미할당</text>
  <rect x="260" y="140" width="200" height="90" rx="8" class="sk-box-muted"/>
  <text x="360" y="164" text-anchor="middle" class="sk-sub">동의(consent) 없음</text>
  <text x="360" y="184" text-anchor="middle" class="sk-sub">클라이언트 시크릿 만료</text>
  <text x="360" y="204" text-anchor="middle" class="sk-sub">토큰 만료·대상(aud) 불일치</text>
  <rect x="512" y="140" width="200" height="90" rx="8" class="sk-box-muted"/>
  <text x="612" y="164" text-anchor="middle" class="sk-sub">401 · 403 · 404</text>
  <text x="612" y="184" text-anchor="middle" class="sk-sub">429 호출 한도 초과</text>
  <text x="612" y="204" text-anchor="middle" class="sk-sub">5xx 서버 쪽 문제</text>
</svg>
<figcaption>같은 "안 돼요"라도 로그인·토큰·API 중 어느 층에서 끊겼는지 먼저 정하면 볼 곳이 절반으로 준다.</figcaption>
</figure>

### 1. 로그인(SSO) 층

회사 계정으로 로그인하는 단계다. 앱이 사용자를 IdP(Entra ID, Okta, Auth0 같은 신원 공급자)로 보내고, IdP가 확인한 뒤 결과를 앱으로 돌려준다. 방식은 SAML 또는 OIDC다.

여기서 나는 문제는 대부분 **설정**이다. 앱에 등록된 돌아올 주소가 다르거나, 조건부 액세스가 막았거나, 사용자가 앱에 할당되지 않은 경우다.

### 2. 토큰 층

로그인이 끝나면 IdP가 토큰을 준다. ID 토큰은 "이 사람이 누구인지", 액세스 토큰은 "이 사람이 무엇을 할 수 있는지"를 담는다. 토큰은 대개 JWT 형식이라 디코딩하면 만료 시각(`exp`), 대상(`aud`), 권한 범위(`scp`/`roles`)를 바로 볼 수 있다.

### 3. API 호출 층

앱이나 고객 코드가 액세스 토큰을 `Authorization: Bearer` 헤더에 담아 API를 부른다. 여기서 받는 HTTP 상태 코드가 가장 정직한 단서다.

## 401과 403은 다르다

<figure class="sketch">
<svg viewBox="0 0 720 200" role="img" aria-label="401은 누구인지 모르는 것, 403은 누군지는 알지만 권한이 없는 것">
  <text x="0" y="14" class="sk-title">② 401 = 신분증 문제, 403 = 출입 권한 문제</text>
  <rect x="8" y="36" width="340" height="150" rx="8" class="sk-box"/>
  <text x="178" y="62" text-anchor="middle" class="sk-label">401 Unauthorized</text>
  <text x="178" y="84" text-anchor="middle" class="sk-sub">"당신이 누군지 확인이 안 됩니다"</text>
  <text x="178" y="112" text-anchor="middle" class="sk-mono">토큰 없음 · 만료 · 서명 오류</text>
  <text x="178" y="136" text-anchor="middle" class="sk-sub">→ 다시 로그인하거나</text>
  <text x="178" y="156" text-anchor="middle" class="sk-sub">새 토큰을 받으면 풀리는 경우가 많다</text>
  <rect x="372" y="36" width="340" height="150" rx="8" class="sk-box-accent"/>
  <text x="542" y="62" text-anchor="middle" class="sk-label">403 Forbidden</text>
  <text x="542" y="84" text-anchor="middle" class="sk-sub">"누군지는 아는데 이건 못 합니다"</text>
  <text x="542" y="112" text-anchor="middle" class="sk-mono">scope·role 부족 · 정책 차단</text>
  <text x="542" y="136" text-anchor="middle" class="sk-sub">→ 다시 로그인해도 안 풀린다</text>
  <text x="542" y="156" text-anchor="middle" class="sk-sub">관리자가 권한·동의를 줘야 한다</text>
</svg>
<figcaption>401은 다시 로그인하면 풀릴 수 있지만, 403은 권한을 바꾸지 않는 한 몇 번을 다시 해도 그대로다.</figcaption>
</figure>

이 차이를 고객에게 정확히 설명할 수 있으면 대화가 짧아진다. 401인데 권한 요청을 하게 하거나, 403인데 비밀번호를 바꾸게 하면 시간만 쓴다.

## 자주 보는 상태 코드

| 코드 | 뜻 | 먼저 볼 것 |
|---|---|---|
| 400 | 요청 형식이 틀림 | 필수 값 누락, JSON 문법, 잘못된 파라미터 |
| 401 | 인증 실패 | 토큰이 있나, 만료됐나(`exp`), 헤더 형식이 `Bearer` 인가 |
| 403 | 권한 없음 | 토큰의 `scp`/`roles`, 관리자 동의, 조건부 액세스 |
| 404 | 대상 없음 | 주소 오타, ID가 다른 테넌트·워크스페이스 것인지 |
| 429 | 호출 한도 초과 | 응답의 `Retry-After` 헤더, 반복 호출 루프 |
| 500·502·503 | 서버 쪽 문제 | 서비스 상태 페이지, 같은 시각 다른 고객도 같은지 |

## Entra ID라면 AADSTS 코드부터

Microsoft Entra ID 로그인에서 실패하면 화면이나 응답에 `AADSTS`로 시작하는 코드가 나온다. 숫자만 알면 원인이 거의 정해진다.

| 코드 | 원인 | 조치 |
|---|---|---|
| AADSTS50011 | 돌아올 주소(Reply URL)가 앱 등록 값과 다름 | 앱 등록의 리디렉션 URI 확인 |
| AADSTS50076 | MFA가 필요함 (조건부 액세스 등) | 사용자가 MFA를 완료 |
| AADSTS53003 | 조건부 액세스 정책이 차단 | 적용된 정책을 로그인 로그에서 확인 |
| AADSTS65001 | 사용자·관리자 동의 없음 | 관리자 동의 요청 |
| AADSTS700016 | 해당 테넌트에 앱이 없음 | 클라이언트 ID·테넌트 확인 |
| AADSTS50105 | 사용자가 앱에 할당되지 않음 | 관리자가 사용자 할당 |

> 코드 설명은 바뀔 수 있다. `https://login.microsoftonline.com/error?code=숫자` 로 바로 최신 설명을 볼 수 있다.
{: .prompt-tip }

## 진단 5단계

<figure class="sketch">
<svg viewBox="0 0 720 170" role="img" aria-label="범위 확인, 재현, 층 정하기, 증거 모으기, 근거와 함께 답하기의 5단계">
  <defs>
    <marker id="st-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 고치기 전에 "왜 고쳐지는지"까지 안다</text>
  <rect x="4" y="40" width="128" height="80" rx="8" class="sk-box"/>
  <text x="68" y="70" text-anchor="middle" class="sk-label">1. 범위</text>
  <text x="68" y="90" text-anchor="middle" class="sk-sub">한 명? 전체?</text>
  <text x="68" y="106" text-anchor="middle" class="sk-sub">언제부터?</text>
  <rect x="150" y="40" width="128" height="80" rx="8" class="sk-box"/>
  <text x="214" y="70" text-anchor="middle" class="sk-label">2. 재현</text>
  <text x="214" y="90" text-anchor="middle" class="sk-sub">같은 조건으로</text>
  <text x="214" y="106" text-anchor="middle" class="sk-sub">직접 다시 해보기</text>
  <rect x="296" y="40" width="128" height="80" rx="8" class="sk-box"/>
  <text x="360" y="70" text-anchor="middle" class="sk-label">3. 층 정하기</text>
  <text x="360" y="90" text-anchor="middle" class="sk-sub">로그인·토큰·API</text>
  <text x="360" y="106" text-anchor="middle" class="sk-sub">설정·환경 먼저 배제</text>
  <rect x="442" y="40" width="128" height="80" rx="8" class="sk-box"/>
  <text x="506" y="70" text-anchor="middle" class="sk-label">4. 증거</text>
  <text x="506" y="90" text-anchor="middle" class="sk-sub">시각·요청 ID</text>
  <text x="506" y="106" text-anchor="middle" class="sk-sub">로그·화면 기록</text>
  <rect x="588" y="40" width="128" height="80" rx="8" class="sk-box-accent"/>
  <text x="652" y="70" text-anchor="middle" class="sk-label">5. 근거 있는 답</text>
  <text x="652" y="90" text-anchor="middle" class="sk-sub">해결 or 에스컬</text>
  <text x="652" y="106" text-anchor="middle" class="sk-sub">이유까지 설명</text>
  <path d="M134,80 L146,80" class="sk-line-accent" marker-end="url(#st-m3)"/>
  <path d="M280,80 L292,80" class="sk-line-accent" marker-end="url(#st-m3)"/>
  <path d="M426,80 L438,80" class="sk-line-accent" marker-end="url(#st-m3)"/>
  <path d="M572,80 L584,80" class="sk-line-accent" marker-end="url(#st-m3)"/>
  <text x="360" y="150" text-anchor="middle" class="sk-sub">개발팀에 넘길 때도 4번의 증거(시각·요청 ID·재현 순서)가 있으면 바로 움직인다</text>
</svg>
<figcaption>순서를 건너뛰면 "해봤는데 안 돼요"가 반복된다. 범위와 층을 먼저 정하는 게 가장 빠른 길이다.</figcaption>
</figure>

### 1. 범위 확인

한 사용자만인지, 한 회사 전체인지, 모든 고객인지. 그리고 언제부터인지. 모든 고객이면 서비스 장애를, 한 회사면 그 회사의 IdP·정책 설정을, 한 사람이면 계정·브라우저를 먼저 의심한다.

### 2. 재현

같은 계정 유형, 같은 브라우저, 같은 API 호출로 직접 다시 해본다. API라면 Postman이나 `curl`로 요청을 그대로 보내 본다.

```bash
curl -i https://api.example.com/v1/items \
  -H "Authorization: Bearer <액세스 토큰>"
# -i 로 상태 코드와 응답 헤더(Retry-After 등)까지 본다
```

### 3. 층 정하기

로그인 화면에서 막히면 SSO 층, 로그인은 되는데 특정 기능만 안 되면 토큰 권한, 코드에서만 안 되면 API 호출 층이다. 이때 **설정·환경 문제를 먼저 배제**한다. 시크릿 만료, 리디렉션 주소, 프록시, 브라우저 확장 같은 것들이다.

### 4. 증거 모으기

오류가 난 정확한 시각, 요청 ID(응답 헤더에 있는 경우가 많다), 오류 원문, 재현 순서. 로그 도구가 있다면 그 시각 전후로 같은 사용자의 기록을 본다. 토큰은 디코딩해서 `exp`·`aud`·`scp`를 확인한다(토큰 원문을 외부 사이트에 붙여넣지 않는다).

### 5. 근거와 함께 답하기

해결이면 "무엇이 원인이었고, 왜 이 조치로 풀리는지"까지 쓴다. 에스컬레이션이면 4번의 증거를 그대로 붙인다. 근거 없이 "이것 한번 해보세요"를 여러 번 보내는 것이 가장 나쁜 지원이다.

## 정리

외워둘 건 많지 않다. **세 층(로그인 → 토큰 → API), 401과 403의 차이, 진단 5단계.** 이 세 가지가 머리에 있으면 처음 보는 제품의 오류도 같은 순서로 좁힐 수 있다.

## 참고

- [Microsoft Entra authentication and authorization error codes (AADSTS)](https://learn.microsoft.com/en-us/entra/identity-platform/reference-error-codes)
- [Error AADSTS50011 — reply URL mismatch (SAML)](https://learn.microsoft.com/en-us/troubleshoot/entra/entra-id/app-integration/error-code-aadsts50011-reply-url-mismatch)
- [Troubleshoot the remote Azure DevOps MCP Server — AADSTS error codes](https://learn.microsoft.com/en-us/azure/devops/mcp-server/remote-mcp-server-troubleshooting)
- [MDN — HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [RFC 6749 — The OAuth 2.0 Authorization Framework](https://datatracker.ietf.org/doc/html/rfc6749)
- [RFC 7519 — JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519)
- [RFC 6585 — Additional HTTP Status Codes (429)](https://datatracker.ietf.org/doc/html/rfc6585)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
