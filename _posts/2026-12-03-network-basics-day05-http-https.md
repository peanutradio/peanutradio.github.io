---
title: "네트워크 입문 Day 5 — 브라우저와 서버의 대화: HTTP와 HTTPS"
date: 2026-12-03 08:10:00 +0900
categories: [Study Notes, 네트워크 입문]
tags: [networking, microsoft-365, hands-on]
description: 네트워크 입문 공부 노트 다섯째 날. 브라우저와 웹 서버가 주고받는 요청·응답(HTTP)의 생김새, 상태 코드 200·301·401·403·404·500·503을 읽는 법, HTTP를 암호화 통로에 넣는 HTTPS(TLS)와 인증서 사슬을 그림으로 잡고, 자물쇠·curl.exe·Invoke-WebRequest·Edge 개발자 도구로 직접 확인한다.
---

[Day 4](/posts/network-basics-day04-tcp-udp-ports/)에서 `Test-NetConnection`으로 443번 문이 열려 있는 것까지 확인했다.
그런데 문이 열려 있어도 페이지 대신 `403`이라는 숫자만 덩그러니 뜨는 날이 있다. 이 숫자는 누가, 왜 보낸 걸까?
오늘은 그 문 안에서 브라우저와 서버가 실제로 주고받는 말을 들여다본다.

오늘 Day 5의 결론은 두 줄이다.

- HTTP는 **요청 한 번(Method + 주소 + 헤더) → 응답 한 번(상태 코드 + 헤더 + 본문)** 의 대화다. 상태 코드는 첫 숫자만 봐도 절반은 안다. **2 성공 · 3 다른 곳으로 · 4 요청 쪽 문제 · 5 서버 쪽 문제**
- HTTPS는 새 규칙이 아니라 **HTTP를 TLS 암호화 통로에 넣은 것**이다. 통로를 만들기 전에 서버 인증서를 **루트 기관까지 거슬러 확인**하고, 끝까지 이어지면 주소창에 자물쇠가 뜬다


---

## 영상으로 보기

이 글의 내용과 실습을 영상으로도 정리했다. (네트워크 실습 랩 Day 5)

{% include embed/youtube.html id='FsdFIt8NQ0Q' %}

같은 주제의 쇼츠 2편은 이어서 이틀 동안 하나씩 공개된다.

---

## 1. 요청 한 번, 응답 한 번 — HTTP

HTTP(Hypertext Transfer Protocol)는 브라우저(클라이언트)와 웹 서버가 대화하는 규칙이다.
대화는 늘 한 쌍이다. 브라우저가 **요청**을 보내면 서버가 **응답**을 돌려준다. 페이지 하나를 열 때도 HTML, 그림, 스크립트마다 이 한 쌍이 수십 번 반복된다.

<figure class="sketch">
<svg viewBox="0 0 720 300" role="img" aria-label="HTTP 요청과 응답 — 브라우저가 GET 요청에 Host 같은 헤더를 붙여 보내고, 웹 서버가 200 OK 상태 코드와 헤더, 본문을 돌려준다">
  <defs>
    <marker id="nd5-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="nd5-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① HTTP — 요청 한 번, 응답 한 번</text>

  <rect x="10" y="30" width="130" height="58" rx="8" class="sk-box"/>
  <text x="75" y="55" text-anchor="middle" class="sk-label">브라우저</text>
  <text x="75" y="74" text-anchor="middle" class="sk-sub">Edge (클라이언트)</text>
  <rect x="580" y="30" width="130" height="58" rx="8" class="sk-box-accent"/>
  <text x="645" y="55" text-anchor="middle" class="sk-label">웹 서버</text>
  <text x="645" y="74" text-anchor="middle" class="sk-sub">www.example.com</text>
  <path d="M75,90 L75,296" class="sk-line" stroke-dasharray="4 4"/>
  <path d="M645,90 L645,296" class="sk-line" stroke-dasharray="4 4"/>

  <text x="360" y="104" text-anchor="middle" class="sk-label">요청 Request = Method + 주소 + 헤더</text>
  <path d="M80,112 L638,112" class="sk-line" marker-end="url(#nd5-m1)"/>
  <rect x="170" y="120" width="380" height="60" rx="6" class="sk-box-muted"/>
  <text x="186" y="140" class="sk-sub">GET /docs HTTP/1.1</text>
  <text x="400" y="140" class="sk-sub">← Method · 주소</text>
  <text x="186" y="156" class="sk-sub">Host: www.example.com</text>
  <text x="400" y="156" class="sk-sub">← 헤더(메모)</text>
  <text x="186" y="172" class="sk-sub">Accept: text/html</text>

  <text x="360" y="200" text-anchor="middle" class="sk-label">응답 Response = 상태 코드 + 헤더 + 본문</text>
  <path d="M640,208 L82,208" class="sk-line-accent" marker-end="url(#nd5-a1)"/>
  <rect x="170" y="216" width="380" height="76" rx="6" class="sk-box-muted"/>
  <text x="186" y="236" class="sk-sub">HTTP/1.1 200 OK</text>
  <text x="400" y="236" class="sk-sub">← 상태 코드</text>
  <text x="186" y="252" class="sk-sub">Content-Type: text/html</text>
  <text x="400" y="252" class="sk-sub">← 헤더</text>
  <text x="186" y="268" class="sk-sub">(빈 줄)</text>
  <text x="186" y="284" class="sk-sub">&lt;html&gt; … &lt;/html&gt;</text>
  <text x="400" y="284" class="sk-sub">← 본문</text>
</svg>
<figcaption>헤더는 요청·응답에 붙는 메모다. 로그인 표식(쿠키), 내용 종류(Content-Type), 이동할 주소(Location) 같은 것이 여기에 실린다.</figcaption>
</figure>

### Method — 무엇을 할지

요청 맨 앞의 동사다. 주소창에 주소를 넣고 엔터를 치는 것은 `GET` 요청이다.

| Method | 하는 일 | 예 |
|---|---|---|
| `GET` | 가져오기(조회) | 페이지 열기, 내 프로필 읽기 |
| `POST` | 새로 만들기 | 글 올리기, 메일 보내기 |
| `PUT` | 통째로 바꾸기 | 파일 하나를 새 내용으로 덮어쓰기 |
| `PATCH` | 일부만 고치기 | 이름 한 칸만 수정 |
| `DELETE` | 지우기 | 항목 삭제 |

### 상태 코드 — 첫 숫자만 봐도 절반

응답 첫 줄의 세 자리 숫자다. 앞자리가 종류를, 뒤 두 자리가 자세한 사정을 말한다.

| 코드 | 뜻 | 먼저 볼 곳 |
|---|---|---|
| `200 OK` | 성공 | — |
| `301` / `302` | 다른 주소로 가라(영구 / 임시). `Location` 헤더에 새 주소 | 보통 브라우저가 알아서 따라간다 |
| `401 Unauthorized` | 누군지 모름. 인증 정보가 없거나 만료됨 | 다시 로그인 |
| `403 Forbidden` | 누군지는 알지만 권한이 없음 | 권한·라이선스·접근 정책 |
| `404 Not Found` | 그런 주소(자원)가 없음 | 주소 오타, 삭제된 항목 |
| `500 Internal Server Error` | 서버 안에서 처리하다 오류 | 서버·서비스 쪽 |
| `503 Service Unavailable` | 지금은 요청을 받을 수 없음(점검·과부하) | 서비스 상태, 잠시 뒤 재시도 |

> 이름은 `401 Unauthorized`지만 실제 뜻은 "인증 안 됨(누군지 모름)"이다. "권한 없음"은 `403`이다. 그래서 **401은 로그인, 403은 권한**으로 외운다.
{: .prompt-tip }

---

## 2. HTTPS = HTTP + TLS

HTTP 대화는 그대로 두면 길 위의 장비들이 내용을 읽을 수 있다. 그래서 대화를 시작하기 전에 **TLS(Transport Layer Security)** 로 암호화 통로부터 만든다. 이 통로 안에서 HTTP를 하는 것이 HTTPS다. 통로는 Day 4에서 본 **TCP 443번** 연결 위에 만들어진다.

<figure class="sketch">
<svg viewBox="0 0 720 320" role="img" aria-label="HTTPS 연결 순서 — TCP 443 연결 뒤 Client Hello, 서버의 Server Hello와 인증서, 인증서 확인과 세션 키 합의로 통로를 만들고 그 안에서 HTTP 요청과 응답을 주고받는다">
  <defs>
    <marker id="nd5-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="nd5-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② HTTPS — 통로를 먼저 만들고, 그 안에서 HTTP</text>

  <rect x="10" y="30" width="130" height="58" rx="8" class="sk-box"/>
  <text x="75" y="55" text-anchor="middle" class="sk-label">브라우저</text>
  <text x="75" y="74" text-anchor="middle" class="sk-sub">내 PC</text>
  <rect x="580" y="30" width="130" height="58" rx="8" class="sk-box-accent"/>
  <text x="645" y="55" text-anchor="middle" class="sk-label">웹 서버</text>
  <text x="645" y="74" text-anchor="middle" class="sk-sub">www.example.com</text>
  <path d="M75,90 L75,252" class="sk-line" stroke-dasharray="4 4"/>
  <path d="M645,90 L645,252" class="sk-line" stroke-dasharray="4 4"/>

  <path d="M80,122 L638,122" class="sk-line" marker-end="url(#nd5-m2)" marker-start="url(#nd5-m2)"/>
  <text x="360" y="114" text-anchor="middle" class="sk-label">0 TCP 연결 — 443번 문 (Day 4)</text>
  <path d="M80,162 L638,162" class="sk-line" marker-end="url(#nd5-m2)"/>
  <text x="360" y="154" text-anchor="middle" class="sk-label">1 Client Hello — "이런 암호 방식을 쓸 수 있어요"</text>
  <path d="M640,202 L82,202" class="sk-line-accent" marker-end="url(#nd5-a2)"/>
  <text x="360" y="194" text-anchor="middle" class="sk-label">2 Server Hello + 인증서 — "제가 www.example.com입니다"</text>
  <path d="M80,242 L638,242" class="sk-line" marker-end="url(#nd5-m2)" marker-start="url(#nd5-m2)"/>
  <text x="360" y="234" text-anchor="middle" class="sk-label">3 인증서 확인 · 세션 키 합의 → 통로 완성</text>

  <rect x="10" y="262" width="700" height="50" rx="10" class="sk-box-accent"/>
  <text x="360" y="284" text-anchor="middle" class="sk-label">암호화 통로 안: GET /docs → 200 OK (1장의 대화 그대로)</text>
  <text x="360" y="301" text-anchor="middle" class="sk-sub">길 위의 장비는 "누구와 통신하는지"는 알아도 대화 내용은 읽지 못한다</text>
</svg>
<figcaption>TLS는 처음 한 번만 공개키 방식으로 상대를 확인하고 세션 키를 합의한다. 그 뒤 대화는 빠른 대칭키 암호로 오간다.</figcaption>
</figure>

### 인증서는 사슬로 믿는다

2단계에서 서버가 보내는 인증서에는 "이 공개키는 `www.example.com`의 것"이라는 내용과, 그것을 보증하는 기관(CA, Certificate Authority)의 서명이 들어 있다. 그 기관은 다시 더 위 기관의 서명을 받고, 맨 위에는 스스로 서명한 **루트 기관**이 있다.

<figure class="sketch">
<svg viewBox="0 0 720 240" role="img" aria-label="인증서 사슬 — 루트 기관이 중간 기관에 서명하고 중간 기관이 서버 인증서에 서명한다. 브라우저는 서버 인증서에서 루트까지 거슬러 확인하고, 발급자가 회사 보안 장비 이름이면 TLS 검사 중이다">
  <defs>
    <marker id="nd5-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="nd5-a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 인증서 사슬 — 루트까지 이어지면 자물쇠</text>

  <rect x="10" y="34" width="200" height="66" rx="8" class="sk-box-accent"/>
  <text x="110" y="60" text-anchor="middle" class="sk-label">루트 기관 (루트 CA)</text>
  <text x="110" y="80" text-anchor="middle" class="sk-sub">Windows·Edge가 믿는 목록</text>
  <path d="M212,67 L254,67" class="sk-line" marker-end="url(#nd5-m3)"/>
  <text x="233" y="58" text-anchor="middle" class="sk-sub">서명</text>
  <rect x="260" y="34" width="200" height="66" rx="8" class="sk-box"/>
  <text x="360" y="60" text-anchor="middle" class="sk-label">중간 기관 (중간 CA)</text>
  <text x="360" y="80" text-anchor="middle" class="sk-sub">실제로 인증서를 발급</text>
  <path d="M462,67 L504,67" class="sk-line" marker-end="url(#nd5-m3)"/>
  <text x="483" y="58" text-anchor="middle" class="sk-sub">서명</text>
  <rect x="510" y="34" width="200" height="66" rx="8" class="sk-box"/>
  <text x="610" y="60" text-anchor="middle" class="sk-label">서버 인증서</text>
  <text x="610" y="80" text-anchor="middle" class="sk-sub">발급 대상 www.example.com</text>

  <path d="M610,112 L610,130 L110,130 L110,112" class="sk-line-accent" marker-end="url(#nd5-a3)"/>
  <text x="360" y="150" text-anchor="middle" class="sk-label">브라우저는 서버 인증서 → 중간 → 루트 순서로 거슬러 확인</text>
  <text x="360" y="168" text-anchor="middle" class="sk-sub">발급 대상 = 접속한 주소 · 유효 기간 안 · 폐기되지 않음 · 루트가 믿는 목록에 있음</text>

  <rect x="10" y="184" width="700" height="48" rx="8" class="sk-box-muted"/>
  <text x="360" y="204" text-anchor="middle" class="sk-label">발급자가 회사 보안 장비 이름이라면?</text>
  <text x="360" y="222" text-anchor="middle" class="sk-sub">회사 프록시가 통로를 대신 열어 내용을 검사하는 중(TLS 검사) — Day 8에서 다룬다</text>
</svg>
<figcaption>사슬 중 한 칸이라도 어긋나면(주소 불일치, 만료, 믿지 않는 루트) Edge는 자물쇠 대신 경고 페이지를 띄운다.</figcaption>
</figure>

### M365에서 달라 보이는 것

- **403 + 라이선스**

  Microsoft 365·Graph 쪽 `403`은 권한뿐 아니라 **필요한 라이선스가 없을 때**도 나온다. "Copilot이 403이래요"라면 사용자 권한과 라이선스 할당부터 본다.

- **5xx는 서비스 상태부터**

  `500`·`503`처럼 5로 시작하면 내 PC보다 서비스 쪽을 먼저 의심한다. 관리자라면 Microsoft 365 관리 센터의 **상태 → 서비스 상태**에서 진행 중인 장애가 있는지 확인한다.

- **TLS 검사는 M365 연결을 느리게 하거나 깨뜨린다**

  Microsoft는 Microsoft 365 도메인으로 가는 트래픽은 프록시의 TLS 복호화·검사에서 **빼라(bypass)** 고 권장한다. 회사 PC에서만 인증서 발급자가 회사 이름으로 보이면, 이 설정이 걸려 있다는 뜻이다.

---

## 3. 오늘의 용어

| 약어 | 풀네임 | 한 줄 뜻 |
|---|---|---|
| HTTP | Hypertext Transfer Protocol | 웹의 요청·응답 규칙 |
| HTTPS | HTTP Secure | TLS 통로 안에서 하는 HTTP |
| TLS | Transport Layer Security | 암호화 통로를 만들고 상대를 인증서로 확인하는 규칙 |
| CA | Certificate Authority | 인증서를 발급·보증하는 기관 |
| URL | Uniform Resource Locator | 자원의 위치를 나타내는 주소 |
| DevTools | Developer Tools | Edge에서 F12로 여는 개발자 도구 |

---

## 4. 실습 — 요청과 응답을 직접 보기

결과의 주소·날짜·길이 값은 모두 설명용 예시다. 실제 값은 사이트와 시점마다 다르다.

### 실습 1. 주소창 자물쇠 눌러 보기 (인증서)

1. Edge에서 `https://www.example.com`을 연다
2. 주소창 왼쪽 **자물쇠**를 누른다
3. **연결이 안전합니다** → **인증서 아이콘**을 누르면 인증서 뷰어가 열린다
4. **일반** 탭에서 발급 대상과 발급자, 유효 기간을, **세부 정보** 탭에서 인증서 계층(루트 → 중간 → 서버)을 본다

- **발급 대상** = 접속한 주소와 같아야 한다
- **발급자** = 공인 인증 기관 이름이면 정상. 회사 PC에서만 회사·보안 장비 이름이 보이면 TLS 검사 중이다

> 메뉴 이름은 Edge 버전에 따라 조금씩 다르다. 경고 페이지가 뜨는 사이트에서 "계속 진행"을 누르는 습관은 들이지 않는다.
{: .prompt-warning }

### 실습 2. curl.exe로 응답 머리만 보기

```powershell
curl.exe -I https://www.example.com
```

```text
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1256
Date: Thu, 19 Nov 2026 01:18:42 GMT
```

`-I`(대문자 I)는 본문은 빼고 **응답 첫 줄과 헤더만** 받아 오는 옵션이다. 첫 줄의 `200`이 상태 코드다. curl 버전에 따라 첫 줄이 `HTTP/2 200`처럼 보일 수도 있는데, 읽는 법은 같다.

이번에는 일부러 `http://`로 요청해 본다.

```powershell
curl.exe -I http://learn.microsoft.com
```

```text
HTTP/1.1 301 Moved Permanently
Content-Length: 0
Location: https://learn.microsoft.com/
Date: Thu, 19 Nov 2026 01:20:11 GMT
```

`301` + `Location` = "이 주소로 다시 오세요". http로 온 요청을 https로 돌려보내는 흔한 모습이다.

> 반드시 `curl.exe`까지 쓴다. Windows PowerShell 5.1에서 `curl`만 치면 `Invoke-WebRequest`의 별칭이 실행되어 옵션이 먹지 않는다. (PowerShell 7에는 이 별칭이 없다)
{: .prompt-tip }

### 실습 3. PowerShell로 같은 요청 보내기

```powershell
$u = 'https://www.example.com'
$r = Invoke-WebRequest $u -UseBasicParsing
$r.StatusCode
$r.StatusDescription
$r.Headers['Content-Type']
```

```text
200
OK
text/html
```

`-UseBasicParsing`은 Windows PowerShell 5.1에서 HTML 해석 엔진 없이 응답만 받으라는 옵션이다(PowerShell 6 이상은 항상 이 방식이라 붙여도 그만, 안 붙여도 그만이다).

`Invoke-WebRequest`는 4xx·5xx 응답을 받으면 결과 대신 **오류를 던진다**. 상태 코드를 숫자로 보고 싶으면 이렇게 잡는다.

```powershell
try {
    Invoke-WebRequest https://learn.microsoft.com/no-such-page -UseBasicParsing
} catch {
    $_.Exception.Response.StatusCode.value__
}
```

```text
404
```

브라우저, curl, PowerShell은 모두 **같은 HTTP 요청과 응답**을 주고받는다. 도구만 다르다.

### 실습 4. Edge 개발자 도구 Network 탭

1. Edge에서 페이지를 열고 **F12** → 위쪽 **Network(네트워크)** 탭
2. **Preserve log(로그 유지)** 를 체크하고 **F5**로 새로 고친다
3. 요청 목록의 **Status** 열에서 200·301·404 같은 숫자를 본다
4. 한 줄을 누르고 **Headers** 탭에서 `Request Method`, `Status Code`, 응답 헤더를 읽는다
5. 목록 머리글을 오른쪽 클릭해 **Domain** 열을 켜면 요청이 어느 도메인으로 갔는지 한눈에 보인다

M365 웹에 InPrivate 창으로 접속하면서 이 화면을 켜 두면, 주소가 Microsoft 로그인 페이지 도메인으로 `302` 이동했다가 로그인 뒤 다시 돌아오는 순서가 보인다. 로그인 과정이 리디렉션(3xx)의 연속이라는 것을 눈으로 확인할 수 있다.

> 개발자 도구의 요청·응답에는 쿠키나 토큰 같은 로그인 정보가 그대로 보인다. 이 화면을 캡처해 공유할 때는 헤더 값을 꼭 가린다.
{: .prompt-warning }

---

## 5. 스스로 점검

<details>
<summary>Q1. 사용자가 "401이 떠요"와 "403이 떠요"라고 할 때, 각각 무엇부터 안내할까?</summary>
<p>401은 누군지 확인되지 않은 상태라 다시 로그인(로그아웃 후 로그인, 다른 계정 확인)부터 안내한다. 403은 로그인은 됐지만 권한이 없는 상태라 해당 리소스 권한, 라이선스 할당, 접근 정책을 확인한다.</p>
</details>

<details>
<summary>Q2. PUT과 PATCH는 어떻게 다를까?</summary>
<p>PUT은 대상을 보낸 내용으로 통째로 바꾸고, PATCH는 보낸 칸만 고친다. 이름 한 칸만 바꾸려고 PUT을 쓰면 나머지 칸이 비워질 수 있다.</p>
</details>

<details>
<summary>Q3. 회사 PC에서만 인증서 발급자가 회사 이름으로 보인다면 무슨 뜻일까?</summary>
<p>회사 프록시나 보안 장비가 TLS 통로를 대신 열어 내용을 검사하고 있다는 뜻이다. Microsoft는 M365 트래픽에 대해서는 이 검사를 빼도록 권장한다. Day 8에서 자세히 본다.</p>
</details>

다음 Day 6에서는 사람 대신 **프로그램**이 HTTP로 대화하는 API와 JSON, 그리고 Microsoft Graph를 실습한다.

---

## 같이 보기

- [Day 4 — 몇 번 문으로 들어가나: TCP·UDP와 포트](/posts/network-basics-day04-tcp-udp-ports/)
- [네트워크 기초 EP.10 HTTP](/posts/network-ep10-http/)
- [네트워크 기초 EP.11 HTTPS](/posts/network-ep11-https/)

---

## 참고

- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) (Method, 상태 코드, 헤더)
- [HTTP response status codes — MDN](https://developer.mozilla.org/docs/Web/HTTP/Status)
- [Microsoft Graph error responses — Microsoft Learn](https://learn.microsoft.com/graph/errors) (401·403·404 뜻, 403과 라이선스)
- [TLS Handshake Protocol — Microsoft Learn](https://learn.microsoft.com/windows/win32/secauthn/tls-handshake-protocol)
- [Schannel: X.509 Certificates — Microsoft Learn](https://learn.microsoft.com/windows/win32/com/schannel) (루트까지 이어지는 인증서 사슬)
- [Changes to Microsoft Edge browser TLS server certificate verification — Microsoft Learn](https://learn.microsoft.com/deployedge/microsoft-edge-security-cert-verification)
- [curl on Windows — Microsoft Learn](https://learn.microsoft.com/windows/curl/) (Windows PowerShell 5.1의 curl 별칭)
- [Invoke-WebRequest — Microsoft Learn](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/invoke-webrequest) (StatusCode, 오류 잡기, UseBasicParsing)
- [Inspect network activity (Edge DevTools) — Microsoft Learn](https://learn.microsoft.com/microsoft-edge/devtools/network/)
- [How to check Microsoft 365 service health — Microsoft Learn](https://learn.microsoft.com/microsoft-365/enterprise/view-service-health)
- [Microsoft 365 network connectivity principles — Microsoft Learn](https://learn.microsoft.com/microsoft-365/enterprise/microsoft-365-network-connectivity-principles) (M365 트래픽 TLS 검사 제외 권장)
