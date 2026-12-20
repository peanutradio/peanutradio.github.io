---
title: "Copilot Studio 지식 소스 고르는 법 — 웹·파일·SharePoint 한도와 인증"
date: 2026-12-20 06:53:00 +0900
categories: [Copilot Studio]
tags: [copilot-studio, rag, microsoft-365, governance]
description: Copilot Studio 에이전트에 지식 소스를 붙이는 순서와 소스별 한도·인증 차이, 답이 안 나올 때 확인할 지점을 공식 문서 기준으로 정리했다.
---

> 이 글은 Microsoft Learn의 Copilot Studio 지식 소스 문서(개요·공개 웹사이트·파일 업로드·SharePoint·설정)를 읽고 정리·재구성한 것입니다. 직접 실습한 기록이 아니라 문서 기준 순서이며, 문서에 적힌 한도와 화면 이름만 옮겼습니다.
{: .prompt-info }

## 결론 3줄

- 지식 소스는 **"누구나 봐도 되는 내용이냐, 사용자 권한을 따라가야 하느냐"**로 먼저 가른다. 공개 웹사이트와 업로드 파일은 인증이 필요 없고, SharePoint·Dataverse·커넥터는 사용자 Microsoft Entra ID 인증을 거친다.
- 생성형 오케스트레이션과 클래식 오케스트레이션은 소스별 개수 한도가 다르다. 예를 들어 공개 웹사이트는 25개 대 4개, SharePoint URL은 25개 대 노드당 4개다.
- 답이 비어 있으면 모델이 아니라 **권한·URL 깊이·인용(citation)·일반 지식 토글**부터 본다.

## 단계별 순서 (문서 기준)

### 1. 소스 종류를 정한다

Add knowledge 대화상자에 나오는 종류는 공개 웹사이트, 파일 업로드, SharePoint, Dataverse, Azure AI Search, 실시간 커넥터, 비정형 데이터다. 이 글은 앞의 세 가지를 다룬다. Dataverse·Azure AI Search·커넥터 문서는 읽지 못했으니 따로 확인해야 한다.

### 2. 추가 버튼을 찾는다

에이전트의 **Overview** 또는 **Knowledge** 페이지에서 **Add knowledge**를 선택한다. 토픽의 생성형 답변 노드 **Properties**에서도 추가할 수 있다. 종류를 고른 뒤 이름과 설명을 쓰고 **Add to agent**를 누르는 흐름은 모든 소스가 같다.

### 3. 소스별 입력을 채운다

공개 웹사이트는 **Public website link**에 URL을 넣고 **Add**로 목록에 올린다. 파일은 끌어놓기 또는 찾아보기로 올리고, 이름은 파일명이 기본값이다. SharePoint는 Featured 영역의 **SharePoint**에서 URL을 넣고, 여러 개는 **Shift + Enter**로 구분한다. SharePoint 목록은 Upload file 영역의 SharePoint에서 **Browse items**로 고른다.

### 4. 설명을 구체적으로 쓴다

문서는 생성형 오케스트레이션에서 설명이 중요하다고 짚는다. 소스가 여러 개일 때 에이전트가 어느 소스를 볼지 고르는 단서가 이 설명이기 때문이다. "HR 문서" 같은 한 단어보다 "연차·휴직 규정, 2026년 개정판 기준"처럼 범위를 적는 편이 낫다.

### 5. 일반 지식과 웹 검색 토글을 정한다

생성형 AI 설정 페이지에서 **Allow ungrounded responses**(지식 소스·도구 없이도 모델 일반 지식으로 답하는 설정)와 **Use information from the Web**을 정한다. 내부 규정 답변용이라면 둘 다 끄는 쪽을 먼저 검토한다. 끄면 소스에서 못 찾았을 때 답을 만들지 않고 폴백 토픽으로 넘어간다. 단, 문서는 끈다고 해서 모델이 일반 지식을 절대 쓰지 않는다는 보장은 아니라고 적는다.

### 6. 인증을 맞춘 뒤 다시 게시한다

SharePoint 같은 내부 소스는 사용자 인증이 필요하다. Copilot Studio와 Teams에서 만든 에이전트는 기본값이 **Authenticate with Microsoft**다. 인증 방식 선택은 [사용자 인증 고르기](/posts/copilot-studio-user-authentication-guide/)에서 따로 다뤘다.

<figure class="sketch">
<svg viewBox="0 0 720 280" role="img" aria-label="지식 소스 선택 흐름도: 공개 여부와 권한 필요 여부에 따라 웹사이트, 파일, SharePoint로 나뉜다">
  <defs>
    <marker id="ks-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 지식 소스 고르는 흐름</text>
  <rect x="8" y="110" width="170" height="56" rx="8" class="sk-box-accent"/>
  <text x="93" y="134" text-anchor="middle" class="sk-label">답의 근거가 어디 있나</text>
  <text x="93" y="152" text-anchor="middle" class="sk-sub">공개 / 사내 문서</text>
  <path d="M180,128 L250,70" class="sk-line" marker-end="url(#ks-m1)"/>
  <path d="M180,138 L250,138" class="sk-line" marker-end="url(#ks-m1)"/>
  <path d="M180,148 L250,214" class="sk-line" marker-end="url(#ks-m1)"/>
  <rect x="254" y="40" width="200" height="56" rx="8" class="sk-box"/>
  <text x="354" y="64" text-anchor="middle" class="sk-label">공개 웹사이트</text>
  <text x="354" y="82" text-anchor="middle" class="sk-sub">인증 없음 · Bing 색인 기준</text>
  <rect x="254" y="110" width="200" height="56" rx="8" class="sk-box"/>
  <text x="354" y="134" text-anchor="middle" class="sk-label">파일 업로드</text>
  <text x="354" y="152" text-anchor="middle" class="sk-sub">Dataverse 저장 · 인증 없음</text>
  <rect x="254" y="184" width="200" height="56" rx="8" class="sk-box-accent"/>
  <text x="354" y="208" text-anchor="middle" class="sk-label">SharePoint</text>
  <text x="354" y="226" text-anchor="middle" class="sk-sub">사용자 Entra ID 권한을 따름</text>
  <path d="M456,68 L520,68" class="sk-line" marker-end="url(#ks-m1)"/>
  <path d="M456,138 L520,138" class="sk-line" marker-end="url(#ks-m1)"/>
  <path d="M456,212 L520,212" class="sk-line-accent" marker-end="url(#ks-m1)"/>
  <rect x="524" y="40" width="188" height="56" rx="8" class="sk-box-muted"/>
  <text x="618" y="64" text-anchor="middle" class="sk-label">확인: URL 깊이 2단계</text>
  <text x="618" y="82" text-anchor="middle" class="sk-sub">최상위 도메인 소유 여부</text>
  <rect x="524" y="110" width="188" height="56" rx="8" class="sk-box-muted"/>
  <text x="618" y="134" text-anchor="middle" class="sk-label">확인: 512MB · 500개</text>
  <text x="618" y="152" text-anchor="middle" class="sk-sub">암호화 파일 불가</text>
  <rect x="524" y="184" width="188" height="56" rx="8" class="sk-box-muted"/>
  <text x="618" y="208" text-anchor="middle" class="sk-label">확인: 읽기 권한</text>
  <text x="618" y="226" text-anchor="middle" class="sk-sub">없으면 "응답 없음"</text>
</svg>
<figcaption>소스 선택의 첫 기준은 기능이 아니라 인증 여부이고, 소스마다 막히는 지점이 다르다.</figcaption>
</figure>

## 소스별 판단표

| 구분 | 공개 웹사이트 | 파일 업로드 | SharePoint |
|---|---|---|---|
| 인증 | 없음 | 없음 | 사용자 Entra ID |
| 생성형 오케스트레이션 한도 | 25개 사이트 | 문서 전체(문서 기준) | 25개 URL |
| 클래식 오케스트레이션 한도 | 공개 URL 4개 | Dataverse 저장소 한도 | 생성형 답변 노드당 URL 4개 |
| 핵심 제약 | URL 깊이 2단계, Bing 색인 필요 | 파일당 512MB, 에이전트당 500개 | 읽기 권한 필요, 상·하위 아닌 사이트는 접근 안 함 |
| 맞는 용도 | 제품·공개 안내 페이지 | 고정된 PDF·매뉴얼 | 수시로 바뀌는 사내 문서 |
| 관리 부담 | 낮음 | 파일 갱신을 사람이 해야 함 | 권한 설계가 곧 답변 범위 |

표의 파일 업로드 한도는 문서 안에서 서로 다르게 적혀 있다. 개요 표는 Dataverse 저장소 한도, 업로드 페이지는 500개, 클래식 설정표는 "무제한"이라고 한다. 계획을 잡을 때는 가장 보수적인 500개와 저장소 용량을 기준으로 두는 편이 안전하다.

<figure class="sketch">
<svg viewBox="0 0 720 200" role="img" aria-label="답변이 비는 원인을 권한, URL, 인용, 토글 네 가지로 좁혀 가는 점검 순서">
  <defs>
    <marker id="ks-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 답이 비었을 때 점검 순서</text>
  <rect x="8" y="60" width="150" height="60" rx="8" class="sk-box-accent"/>
  <text x="83" y="86" text-anchor="middle" class="sk-label">1 권한</text>
  <text x="83" y="104" text-anchor="middle" class="sk-sub">사용자 읽기 권한</text>
  <path d="M160,90 L190,90" class="sk-line" marker-end="url(#ks-m2)"/>
  <rect x="194" y="60" width="150" height="60" rx="8" class="sk-box"/>
  <text x="269" y="86" text-anchor="middle" class="sk-label">2 URL·형식</text>
  <text x="269" y="104" text-anchor="middle" class="sk-sub">깊이·확장자·이름 변경</text>
  <path d="M346,90 L376,90" class="sk-line" marker-end="url(#ks-m2)"/>
  <rect x="380" y="60" width="150" height="60" rx="8" class="sk-box"/>
  <text x="455" y="86" text-anchor="middle" class="sk-label">3 인용</text>
  <text x="455" y="104" text-anchor="middle" class="sk-sub">인용 없으면 답 보류</text>
  <path d="M532,90 L562,90" class="sk-line" marker-end="url(#ks-m2)"/>
  <rect x="566" y="60" width="146" height="60" rx="8" class="sk-box"/>
  <text x="639" y="86" text-anchor="middle" class="sk-label">4 토글</text>
  <text x="639" y="104" text-anchor="middle" class="sk-sub">일반 지식·웹 검색</text>
</svg>
<figcaption>답이 안 나오면 모델 탓을 하기 전에 권한부터 네 단계로 좁혀 본다.</figcaption>
</figure>

## 실무에서 달라지는 점

### 1. 지식 소스 설계는 권한 설계다

SharePoint 소스는 사용자가 볼 수 있는 내용만 답에 쓴다. 그래서 같은 질문에 사람마다 답이 다를 수 있다. 운영자는 에이전트 설정을 만지기 전에 대상 사이트의 권한 그룹과 상속 구조를 먼저 점검해야 한다. 문서 기준으로 읽기 권한이 없는 사용자는 오류가 아니라 "응답 없음"을 받는다.

### 2. 사이트 이름·폴더 이름을 바꾸기 전에 에이전트를 확인한다

문서는 사이트나 폴더 이름을 바꾸면 소스 링크가 깨지고 권한 공백이 생길 수 있다고 적는다. SharePoint 관리자가 구조 개편을 할 때 에이전트 소유자에게 알리는 절차를 변경 관리에 넣는 것이 좋다.

### 3. 파일 업로드는 갱신 주체를 정해 둔다

업로드한 파일은 Dataverse에 저장되고 Dataverse 검색이 켜져 있어야 한다. 파일을 올릴 수 없다면 먼저 관리자에게 Dataverse 검색 활성화를 요청한다. 개정 문서를 올릴 때 옛 파일이 남으면 두 버전이 같이 근거가 될 수 있어서, 담당자와 갱신 주기를 정해 두어야 한다.

### 4. 공개 웹사이트는 "우리 사이트냐"부터 묻는다

문서는 Bing이 검색할 조직 소유 사이트를 확인해야 한다고 적는다. `www.fabrikam.com`은 `news.fabrikam.com`을 포함하지 않고 `fabrikam.com`은 둘 다 포함한다는 점도 도입 점검표에 넣을 만하다. 인증이 필요한 사이트나 Bing에 색인되지 않은 사이트는 지원 대상이 아니다.

### 5. 교육할 때는 "답이 없는 것도 정상 동작"을 알려 준다

일반 지식 토글을 끄면 근거가 없을 때 답하지 않는 편이 맞다. 사용자 교육에서는 답이 비었을 때 에이전트 문제로 단정하지 말고, 권한 요청이나 문서 위치 확인으로 이어지게 안내한다. 소스가 많아져 생성형 오케스트레이션이 소스를 걸러낼 수 있다는 점(25개 초과 시)도 운영 기준으로 둘 만하다. 오케스트레이션 방식 차이는 [생성형 vs 클래식 가이드](/posts/copilot-studio-generative-vs-classic-orchestration-guide/)를 이어서 보면 된다.

## 자주 막히는 지점

### 1. SharePoint 소스가 "응답 없음"이다

가장 먼저 해당 사용자의 사이트·목록 읽기 권한을 확인한다. 문서는 Read 권한이 없으면 응답이 없다고 한다. 그다음으로 Restricted SharePoint Search가 켜져 있는지 본다. 켜져 있으면 SharePoint 사용이 막힌다. 게스트 사용자는 SSO가 켜진 앱에서 SharePoint 기반 생성형 답변을 쓸 수 없다. 인증을 No authentication으로 두면 에이전트가 SharePoint 정보를 가져오지 않는다.

### 2. 공개 웹사이트 URL이 안 먹는다

문서의 유효 예시는 `www.fabrikam.com/engines/rotary/`이고 한 단계 더 깊은 `.../dual-shaft`는 유효하지 않다고 되어 있다. 다른 최상위 사이트로 리디렉션되면 내용이 포함되지 않는다. `bing.com` 같은 검색엔진 URL은 쓰지 않는다. 포럼·소셜 URL은 거부된 답변이 나올 위험이 커진다. 한국어처럼 멀티바이트 언어는 Bing 요청이 2,048자를 넘기기 쉬워서 질문을 짧게 유지하는 편이 좋다.

### 3. 근거가 있는데도 답이 보류된다

Allow ungrounded responses를 끈 상태에서는 인용이 붙은 답만 돌려준다. 모델이 인용을 빼먹으면 같은 질문도 재시도에서 통과할 수 있다. 문서가 제안하는 대응은 에이전트 지침에 인용 규칙을 넣고, 인용을 막거나 형식을 지나치게 고정하는 지시를 피하는 것이다.

### 4. 파일을 올릴 수 없다

지원 형식 밖이거나(이미지·영상·오디오·실행 파일), 암호화(민감도 레이블·비밀번호)된 파일이면 안 된다. PDF 안에 들어 있는 이미지만 대체 텍스트 기준으로 지원된다. 형식이 맞는데도 안 되면 앞서 말한 Dataverse 검색 설정을 확인한다.

### 5. 채널에서 인용이 글자로만 보인다

Adaptive Card나 비운 메시지 노드처럼 답변을 커스터마이즈하면 인용 렌더링을 직접 추가해야 한다. Teams는 커스터마이즈하지 않은 답변에서만 인용을 자동 링크한다.

## 참고

- [Copilot Studio 지식 소스 개요](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-copilot-studio)
- [공개 웹사이트를 지식 소스로 추가](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-add-public-website)
- [파일 업로드 지식 소스](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-add-file-upload)
- [SharePoint 지식 소스](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-add-sharepoint)
- [기존 지식 소스·제안 추가](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-add-existing-copilot)
- [지식 소스 설정](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-source-settings)
