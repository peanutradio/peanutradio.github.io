---
title: "네트워크 입문 Day 6 — 프로그램끼리의 대화: API와 JSON, Microsoft Graph"
date: 2026-12-06 08:10:00 +0900
categories: [Study Notes, 네트워크 입문]
tags: [networking, microsoft-365, hands-on]
description: 네트워크 입문 공부 노트 여섯째 날. 프로그램끼리 HTTP로 대화하는 API와 REST 요청 한 줄의 구조, 응답으로 오는 JSON을 상자·키·목록으로 읽는 법, Microsoft 365 데이터의 단일 입구인 Microsoft Graph를 그림으로 잡고, Invoke-RestMethod와 Graph Explorer의 GET /me로 직접 불러 본다.
---

[Day 5](/posts/network-basics-day05-http-https/)에서 브라우저와 웹 서버가 요청 한 번, 응답 한 번으로 대화하는 것을 봤다.
그런데 Power Automate 흐름이 내 메일을 읽어 오거나, Copilot 에이전트가 일정을 확인할 때는 화면을 보고 클릭하는 사람이 없다. 그럼 프로그램끼리는 어떻게 대화할까?
답은 의외로 단순하다. **같은 HTTP를 쓰되, 꾸민 화면 대신 데이터만 주고받는다.**

오늘 Day 6의 결론은 두 줄이다.

- API는 **프로그램끼리 HTTP로 대화하는 창구**다. REST 방식에서는 **Method + 주소**로 무엇을 할지 말하고, 응답은 대부분 **JSON**으로 온다. JSON은 **`{ }` 상자, `"키": 값`, `[ ]` 목록** 세 가지만 알면 읽힌다
- **Microsoft Graph**(`https://graph.microsoft.com`)는 Microsoft 365 데이터로 들어가는 하나의 입구다. Graph Explorer에서 `GET /me` 한 줄이면 로그인한 내 정보가 JSON으로 온다. 무엇까지 읽을 수 있는지는 **권한**이 정한다(Day 7)


---

## 영상으로 보기

이 글의 내용과 실습을 영상으로도 정리했다. (네트워크 실습 랩 Day 6)

{% include embed/youtube.html id='ofX4BopNBYU' %}

같은 주제의 쇼츠 2편은 이어서 이틀 동안 하나씩 공개된다.

---

## 1. API — 프로그램끼리의 HTTP 대화

API(Application Programming Interface)는 프로그램이 다른 프로그램에게 일을 부탁하는 창구다.
사람이 쓰는 웹 페이지와 프로그램이 쓰는 API는 **같은 HTTP 요청·응답**을 쓴다. 다른 점은 돌아오는 내용이다.

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="사람과 프로그램의 요청 비교 — 사람은 브라우저로 요청해 꾸민 웹 페이지(HTML)를 받고, 프로그램은 API로 요청해 데이터만 담긴 JSON을 받는다. 둘 다 HTTP 요청과 응답이다">
  <defs>
    <marker id="nd6-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="nd6-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 같은 HTTP, 다른 손님</text>

  <rect x="10" y="36" width="150" height="62" rx="8" class="sk-box"/>
  <text x="85" y="62" text-anchor="middle" class="sk-label">사람</text>
  <text x="85" y="82" text-anchor="middle" class="sk-sub">브라우저 (Edge)</text>
  <path d="M162,67 L516,67" class="sk-line" marker-end="url(#nd6-m1)"/>
  <text x="339" y="58" text-anchor="middle" class="sk-sub">GET https://www.example.com/</text>
  <text x="339" y="86" text-anchor="middle" class="sk-label">← 꾸민 웹 페이지 (HTML · 그림 · 스크립트)</text>

  <rect x="10" y="142" width="150" height="62" rx="8" class="sk-box-accent"/>
  <text x="85" y="168" text-anchor="middle" class="sk-label">프로그램</text>
  <text x="85" y="188" text-anchor="middle" class="sk-sub">PowerShell · 흐름 · 앱</text>
  <path d="M162,173 L516,173" class="sk-line-accent" marker-end="url(#nd6-a1)"/>
  <text x="339" y="164" text-anchor="middle" class="sk-sub">GET https://graph.microsoft.com/v1.0/me</text>
  <text x="339" y="192" text-anchor="middle" class="sk-label">← 데이터만 (JSON)</text>

  <rect x="522" y="36" width="190" height="168" rx="10" class="sk-box"/>
  <text x="617" y="96" text-anchor="middle" class="sk-label">서비스</text>
  <text x="617" y="116" text-anchor="middle" class="sk-sub">웹 페이지 창구</text>
  <text x="617" y="134" text-anchor="middle" class="sk-sub">+ API 창구</text>
  <text x="360" y="236" text-anchor="middle" class="sk-sub">둘 다 Day 5의 요청 한 번, 응답 한 번 — 상태 코드 200·401·403·404도 그대로 쓴다</text>
</svg>
<figcaption>API 응답은 사람이 아니라 프로그램이 읽는다. 그래서 색·글꼴 없이, 이름표(키)와 값만 담긴 JSON으로 온다.</figcaption>
</figure>

### REST 요청 한 줄 해부

요즘 웹 API는 대부분 **REST** 방식이다. 주소 하나가 자원(사용자, 메일, 파일…) 하나를 가리키고, Method로 그 자원에 무엇을 할지 정한다. Microsoft Graph 요청은 이런 모양이다.

```text
GET https://graph.microsoft.com/v1.0/me?$select=displayName,mail
```

| 조각 | 예 | 뜻 |
|---|---|---|
| Method | `GET` | 무엇을 할지 (Day 5의 GET·POST·PATCH·DELETE) |
| 입구 | `https://graph.microsoft.com` | 어느 서비스로 갈지 |
| 버전 | `v1.0` | 정식판. `beta`는 바뀔 수 있어 운영용으로 쓰지 않는다 |
| 자원 | `/me` | 로그인한 나. `/users/{id}`와 같은 대상을 가리키는 지름길 |
| 쿼리 매개변수 | `?$select=displayName,mail` | 응답을 다듬는 옵션. 여기서는 "이 두 칸만 주세요" |

이렇게 Method와 주소를 합친 요청 대상을 흔히 **엔드포인트(endpoint)** 라고 부른다.

---

## 2. Microsoft Graph — M365 데이터의 한 입구

Microsoft 365의 사용자, 메일, 일정, 파일, Teams 데이터는 서비스마다 따로 문을 두지 않고, **`https://graph.microsoft.com` 하나의 입구** 아래 주소로 나뉘어 있다.

<figure class="sketch">
<svg viewBox="0 0 720 270" role="img" aria-label="Microsoft Graph 허브 — Graph Explorer, PowerShell, Power Automate와 Copilot Studio 커넥터가 graph.microsoft.com 한 입구로 요청하고, 그 아래 me, messages, events, drive, joinedTeams 같은 주소로 사용자·메일·일정·파일·Teams 데이터에 닿는다">
  <defs>
    <marker id="nd6-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="nd6-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② Microsoft Graph — 부르는 쪽은 여럿, 입구는 하나</text>

  <rect x="10" y="40" width="170" height="44" rx="8" class="sk-box"/>
  <text x="95" y="67" text-anchor="middle" class="sk-label">Graph Explorer</text>
  <rect x="10" y="100" width="170" height="44" rx="8" class="sk-box"/>
  <text x="95" y="127" text-anchor="middle" class="sk-label">PowerShell</text>
  <rect x="10" y="160" width="170" height="54" rx="8" class="sk-box"/>
  <text x="95" y="183" text-anchor="middle" class="sk-label">커넥터</text>
  <text x="95" y="201" text-anchor="middle" class="sk-sub">Power Automate 등</text>
  <path d="M182,62 L268,118" class="sk-line" marker-end="url(#nd6-m2)"/>
  <path d="M182,122 L268,128" class="sk-line" marker-end="url(#nd6-m2)"/>
  <path d="M182,187 L268,140" class="sk-line" marker-end="url(#nd6-m2)"/>

  <rect x="274" y="86" width="172" height="86" rx="10" class="sk-box-accent"/>
  <text x="360" y="118" text-anchor="middle" class="sk-label">Microsoft Graph</text>
  <text x="360" y="138" text-anchor="middle" class="sk-sub">graph.microsoft.com</text>
  <text x="360" y="156" text-anchor="middle" class="sk-sub">HTTP + JSON</text>

  <path d="M448,108 L536,52" class="sk-line-accent" marker-end="url(#nd6-a2)"/>
  <path d="M448,118 L536,92" class="sk-line-accent" marker-end="url(#nd6-a2)"/>
  <path d="M448,129 L536,132" class="sk-line-accent" marker-end="url(#nd6-a2)"/>
  <path d="M448,140 L536,172" class="sk-line-accent" marker-end="url(#nd6-a2)"/>
  <path d="M448,150 L536,212" class="sk-line-accent" marker-end="url(#nd6-a2)"/>
  <rect x="542" y="36" width="170" height="32" rx="6" class="sk-box"/>
  <text x="556" y="57" class="sk-label">사용자</text><text x="700" y="57" text-anchor="end" class="sk-sub">/me</text>
  <rect x="542" y="76" width="170" height="32" rx="6" class="sk-box"/>
  <text x="556" y="97" class="sk-label">메일</text><text x="700" y="97" text-anchor="end" class="sk-sub">/me/messages</text>
  <rect x="542" y="116" width="170" height="32" rx="6" class="sk-box"/>
  <text x="556" y="137" class="sk-label">일정</text><text x="700" y="137" text-anchor="end" class="sk-sub">/me/events</text>
  <rect x="542" y="156" width="170" height="32" rx="6" class="sk-box"/>
  <text x="556" y="177" class="sk-label">파일</text><text x="700" y="177" text-anchor="end" class="sk-sub">/me/drive</text>
  <rect x="542" y="196" width="170" height="32" rx="6" class="sk-box"/>
  <text x="556" y="217" class="sk-label">Teams</text><text x="700" y="217" text-anchor="end" class="sk-sub">/me/joinedTeams</text>

  <text x="360" y="258" text-anchor="middle" class="sk-sub">모든 요청에는 "누가 부르는지"를 증명하는 토큰이 붙는다 — Day 7</text>
</svg>
<figcaption>Graph Explorer는 실습용 화면, 커넥터는 이 API 호출을 버튼 하나로 감싼 부품이다. 뒤에서 오가는 것은 모두 같은 HTTP 요청이다.</figcaption>
</figure>

### 같이 알아 둘 것

- **커넥터 = API 래퍼(wrapper)**

  Power Automate, Copilot Studio의 커넥터는 API를 감싼 부품이다. "Office 365 Users — 내 프로필 가져오기" 같은 동작을 누르면, 뒤에서는 Graph 같은 API로 HTTP 요청이 나간다. 흐름이 실패했을 때 실행 기록의 원시 출력에서 오늘 배운 상태 코드와 JSON이 그대로 보이는 이유다.

- **`/me`는 로그인한 사람이 있어야 쓴다**

  `/me`는 "지금 로그인한 사용자"를 뜻하는 지름길이라, 사용자 없이 앱 혼자 부르는 방식(앱 전용 권한)에서는 쓸 수 없다. 이 차이는 Day 7에서 다룬다.

---

## 3. JSON 읽는 법 — 상자, 키, 목록

JSON(JavaScript Object Notation)은 데이터를 글자로 적는 형식이다. 아래는 내 메일 목록(`/me/messages`) 응답을 줄인 예시다.

<figure class="sketch">
<svg viewBox="0 0 720 324" role="img" aria-label="JSON 읽기 — 중괄호는 데이터 한 건을 묶은 객체, 따옴표 친 키와 값이 짝을 이루고, 대괄호는 여러 건의 배열로 번호는 0부터다. value[0].subject는 첫 메일의 제목, value[0].from.emailAddress.name은 첫 메일 보낸 사람 이름이다">
  <defs>
    <marker id="nd6-a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ JSON — 바깥에서 안쪽으로, 점을 따라</text>

  <rect x="10" y="30" width="390" height="286" rx="8" class="sk-box"/>
  <text x="26" y="54" class="sk-sub">{</text>
  <text x="40" y="74" class="sk-sub">"value": [</text>
  <text x="56" y="94" class="sk-sub">{</text>
  <text x="72" y="114" class="sk-sub">"subject": "주간 회의 자료",</text>
  <text x="72" y="134" class="sk-sub">"from": {</text>
  <text x="88" y="154" class="sk-sub">"emailAddress": {</text>
  <text x="104" y="174" class="sk-sub">"name": "Alex Kim",</text>
  <text x="104" y="194" class="sk-sub">"address": "alex@contoso.com"</text>
  <text x="88" y="214" class="sk-sub">}</text>
  <text x="72" y="234" class="sk-sub">}</text>
  <text x="56" y="254" class="sk-sub">},</text>
  <text x="56" y="272" class="sk-sub">{ "subject": "견적 요청", "from": { … } }</text>
  <text x="40" y="288" class="sk-sub">]</text>
  <text x="26" y="304" class="sk-sub">}</text>

  <path d="M240,74 L414,60" class="sk-line-accent" marker-end="url(#nd6-a3)"/>
  <rect x="420" y="40" width="292" height="40" rx="6" class="sk-box-accent"/>
  <text x="432" y="58" class="sk-label">[ ] 배열 = 여러 건의 목록</text>
  <text x="432" y="73" class="sk-sub">번호는 0번부터 — 첫 메일이 value[0]</text>

  <path d="M260,94 L414,108" class="sk-line-accent" marker-end="url(#nd6-a3)"/>
  <rect x="420" y="90" width="292" height="40" rx="6" class="sk-box-accent"/>
  <text x="432" y="108" class="sk-label">{ } 객체 = 데이터 한 건 (상자)</text>
  <text x="432" y="123" class="sk-sub">안에는 "키": 값 쌍이 쉼표로 이어진다</text>

  <path d="M290,114 L414,156" class="sk-line-accent" marker-end="url(#nd6-a3)"/>
  <rect x="420" y="140" width="292" height="40" rx="6" class="sk-box"/>
  <text x="432" y="158" class="sk-label">value[0].subject</text>
  <text x="432" y="173" class="sk-sub">= "주간 회의 자료" (첫 메일의 제목)</text>

  <path d="M270,174 L414,206" class="sk-line-accent" marker-end="url(#nd6-a3)"/>
  <rect x="420" y="190" width="292" height="40" rx="6" class="sk-box"/>
  <text x="432" y="208" class="sk-label">value[0].from.emailAddress.name</text>
  <text x="432" y="223" class="sk-sub">= "Alex Kim" (첫 메일 보낸 사람)</text>

  <rect x="420" y="244" width="292" height="40" rx="6" class="sk-box-muted"/>
  <text x="432" y="262" class="sk-label">상자 안에 상자 = 중첩</text>
  <text x="432" y="277" class="sk-sub">점(.)을 따라 한 칸씩 안으로 들어간다</text>
</svg>
<figcaption>들여쓰기는 사람이 읽기 좋으라고 넣은 것이다. 실제 응답은 한 줄로 붙어서 오기도 하는데, 괄호만 따라가면 구조는 같다.</figcaption>
</figure>

### 값의 종류는 여섯 가지뿐

| 모양 | 종류 | 예 |
|---|---|---|
| `"..."` | 문자열 | `"Alex Kim"` |
| `123` | 숫자 | `2` |
| `true` / `false` | 참·거짓 | `true` |
| `null` | 값 없음 | `"mobilePhone": null` |
| `{ ... }` | 객체(상자) | `"from": { ... }` |
| `[ ... ]` | 배열(목록) | `"businessPhones": []` (빈 목록) |

---

## 4. 오늘의 용어

| 약어 | 풀네임 | 한 줄 뜻 |
|---|---|---|
| API | Application Programming Interface | 프로그램끼리 기능·데이터를 주고받는 창구 |
| REST | Representational State Transfer | 주소(자원) + Method로 다루는 API 방식 |
| JSON | JavaScript Object Notation | 키·값으로 데이터를 적는 글자 형식 |
| Endpoint | — | API 요청을 보내는 주소 |
| UPN | User Principal Name | 로그인 ID. 메일 주소처럼 생겼다 |
| GUID | Globally Unique Identifier | 겹치지 않게 만든 고유 번호 (`New-Guid`) |

---

## 5. 실습 — API를 직접 불러 보기

결과의 이름·메일·번호는 모두 설명용 예시다(`Alex Kim`, `alex@contoso.com`). 실제 화면에는 내 정보가 나오니, 캡처해 공유할 때는 꼭 가린다.

### 실습 1. 로그인 없이 부르는 공개 API

Microsoft 365가 "우리 서비스 주소·IP 목록"을 공개하는 웹 서비스가 있다. 로그인 없이 부를 수 있어서 첫 API 실습에 딱 맞다. 대신 요청마다 `clientrequestid`라는 GUID를 붙이라고 하니, `New-Guid`로 만들어 붙인다.

```powershell
$u = "https://endpoints.office.com/version/Worldwide"
$u += "?clientrequestid=$(New-Guid)"
Invoke-RestMethod $u
```

```text
instance  latest
--------  ------
Worldwide 2026103000
```

`Invoke-RestMethod`는 요청을 보내고, 돌아온 **JSON을 PowerShell 객체로 풀어서** 보여 준다. 표 머리의 `instance`, `latest`가 JSON의 키이고, 아래 줄이 값이다. `latest`는 M365 주소 목록의 최신 버전 번호다(숫자는 시점마다 다르다).

가공 전 JSON 그대로 보고 싶으면 같은 주소를 `curl.exe`로 부른다.

```powershell
curl.exe -s $u
```

```text
{"instance":"Worldwide","latest":"2026103000"}
```

> 이 서비스는 같은 PC에서 한 시간에 한 번 이상 부르지 않도록 권장한다. 실습이라도 반복 호출 스크립트는 만들지 않는다.
{: .prompt-tip }

### 실습 2. 키로 값 꺼내기

```powershell
$r = Invoke-RestMethod $u
$r.latest
$r | ConvertTo-Json
```

```text
2026103000
{
    "instance":  "Worldwide",
    "latest":  "2026103000"
}
```

`.latest`처럼 점 뒤에 키 이름을 붙이면 그 값만 나온다. JSON의 "점 따라 읽기"가 PowerShell에서도 그대로 통한다. `ConvertTo-Json`은 객체를 다시 JSON 글자로 바꾼다.

이번에는 목록(배열)이 오는 주소를 불러 본다. 인스턴스 이름을 빼면 모든 인스턴스의 버전이 배열로 온다.

```powershell
$all = Invoke-RestMethod ("https://endpoints.office.com/version?clientrequestid=" + (New-Guid))
$all[0].instance
$all.instance
```

```text
Worldwide
Worldwide
USGovDoD
USGovGCCHigh
China
```

`$all[0]`은 목록의 첫 번째 상자, `.instance`는 그 상자의 키다. 번호가 0번부터라는 것을 직접 확인할 수 있다. (인스턴스 목록과 순서는 서비스 쪽 사정에 따라 달라질 수 있다)

### 실습 3. Graph Explorer로 GET /me

1. 브라우저에서 **Graph Explorer**(`developer.microsoft.com/graph/graph-explorer`)를 연다
2. 오른쪽 위에서 **본인 계정으로 직접 로그인**한다. 로그인하지 않으면 Microsoft가 준비한 샘플 데이터가 나온다
3. Method는 **GET**, 버전은 **v1.0**, 주소 끝이 **`/me`** 인지 확인한다
4. **Run query**를 누른다

```text
GET https://graph.microsoft.com/v1.0/me
OK - 200
```

```json
{
    "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#users/$entity",
    "businessPhones": [],
    "displayName": "Alex Kim",
    "givenName": "Alex",
    "jobTitle": "IT 운영 담당",
    "mail": "alex@contoso.com",
    "mobilePhone": null,
    "officeLocation": null,
    "preferredLanguage": "ko-KR",
    "surname": "Kim",
    "userPrincipalName": "alex@contoso.com",
    "id": "11111111-2222-3333-4444-555555555555"
}
```

- **OK - 200** = Day 5의 그 상태 코드. 요청이 성공했다
- **displayName** = 화면에 보이는 이름
- **mail** vs **userPrincipalName** = 메일 주소와 로그인 ID. 같을 때가 많지만 다를 수도 있다
- **businessPhones: []** = 빈 목록, **null** = 값 없음

응답 옆 **Response headers** 탭을 누르면 Day 5에서 본 응답 헤더(`content-type` 등)도 그대로 보인다.

### 실습 4. 필요한 칸만 받기, 그리고 권한 미리 보기

주소에 `$select`를 붙이면 필요한 칸만 온다.

```text
GET https://graph.microsoft.com/v1.0/me?$select=displayName,mail
```

```json
{
    "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#users(displayName,mail)/$entity",
    "displayName": "Alex Kim",
    "mail": "alex@contoso.com"
}
```

이제 쿼리 칸 아래 **Modify permissions** 탭을 열어 본다. 지금 주소를 부르는 데 필요한 권한 목록이 보인다. `/me`는 내 프로필을 읽는 **`User.Read`** 면 충분하다.
회사 전체 사용자 목록(`/users`)처럼 더 넓은 데이터를 부르면 `403`과 권한 부족 메시지가 돌아올 수 있다. 계정에 이미 동의된 권한에 따라 결과는 다르다.

> 회사 계정으로 로그인한 Graph Explorer에서 POST·PATCH·DELETE 같은 **쓰기 요청은 실제 회사 데이터를 바꾼다**. 쓰기 연습은 개발자용 테스트 테넌트에서 하고, 권한 탭의 **Consent(동의)** 버튼은 회사 규칙을 확인하기 전에는 누르지 않는다. 같은 화면의 **Access token** 탭에 보이는 긴 문자열은 비밀번호처럼 다룬다(Day 7).
{: .prompt-warning }

---

## 6. 스스로 점검

<details>
<summary>Q1. /me/messages 응답에서 두 번째 메일의 제목은 어떤 경로로 읽을까?</summary>
<p><code>value[1].subject</code>. 목록 번호는 0부터라 첫 메일이 <code>value[0]</code>, 두 번째가 <code>value[1]</code>이다.</p>
</details>

<details>
<summary>Q2. /me 응답의 mail과 userPrincipalName은 어떻게 다를까?</summary>
<p>mail은 메일을 받는 주소, userPrincipalName(UPN)은 로그인할 때 쓰는 ID다. 같은 값인 경우가 많지만, 회사 설정에 따라 다를 수 있다. 로그인 문제를 볼 때는 UPN을 기준으로 본다.</p>
</details>

<details>
<summary>Q3. Graph Explorer에서는 되는데 Power Automate 흐름에서는 같은 데이터가 403이라면, 무엇부터 의심할까?</summary>
<p>요청 자체는 같아도 "누가, 어떤 권한으로" 부르는지가 다르다. 흐름의 연결(커넥터)에 쓰인 계정과 그 계정·앱에 동의된 권한을 확인한다. 자세한 구조는 Day 7에서 토큰과 함께 본다.</p>
</details>

다음 Day 7에서는 오늘 Graph에 들어갈 때 쓴 **자격**, 즉 Entra ID 로그인과 토큰, 위임 권한과 앱 권한을 정리한다.

---

## 같이 보기

- [Day 5 — 브라우저와 서버의 대화: HTTP와 HTTPS](/posts/network-basics-day05-http-https/)
- [네트워크 기초 EP.10 HTTP](/posts/network-ep10-http/)

---

## 참고

- [Overview of Microsoft Graph — Microsoft Learn](https://learn.microsoft.com/graph/overview) (단일 입구 `https://graph.microsoft.com`)
- [Use the Microsoft Graph API — Microsoft Learn](https://learn.microsoft.com/graph/use-the-api) (요청 구성: Method · 버전 · 자원 · 쿼리 매개변수)
- [Use Graph Explorer to try Microsoft Graph APIs — Microsoft Learn](https://learn.microsoft.com/graph/graph-explorer/graph-explorer-overview) (로그인 없이 샘플, 회사 계정 쓰기 요청 주의)
- [Work with Graph Explorer — Microsoft Learn](https://learn.microsoft.com/graph/graph-explorer/graph-explorer-features) (Modify permissions, Access token 탭)
- [Get a user — Microsoft Learn](https://learn.microsoft.com/graph/api/user-get) (`/me`, 기본으로 오는 속성, `$select`)
- [Working with users in Microsoft Graph — Microsoft Learn](https://learn.microsoft.com/graph/api/resources/users) (`GET /me`에 필요한 `User.Read`)
- [Microsoft Graph error responses — Microsoft Learn](https://learn.microsoft.com/graph/errors) (403 Forbidden)
- [Overview of Microsoft Graph permissions — Microsoft Learn](https://learn.microsoft.com/graph/permissions-overview) (위임 권한과 앱 권한 — Day 7)
- [Customize responses with query parameters — Microsoft Learn](https://learn.microsoft.com/graph/query-parameters)
- [Microsoft 365 IP Address and URL web service — Microsoft Learn](https://learn.microsoft.com/microsoft-365/enterprise/microsoft-365-ip-web-service) (version 메서드, ClientRequestId, 호출 빈도)
- [Invoke-RestMethod — Microsoft Learn](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/invoke-restmethod) (JSON을 객체로 변환)
- [Use Power Platform connectors in Copilot Studio — Microsoft Learn](https://learn.microsoft.com/microsoft-copilot-studio/advanced-connectors) (커넥터 = API 래퍼)
- [RFC 8259 — The JSON Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)
