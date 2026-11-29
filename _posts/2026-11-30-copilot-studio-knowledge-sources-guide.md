---
title: "Copilot Studio 지식 소스 고르는 법 — 파일·SharePoint·웹의 차이"
date: 2026-11-30 06:53:00 +0900
categories: [Copilot Studio]
tags: [copilot-studio, rag, microsoft-365]
description: Copilot Studio 지식 소스 유형별 동기화·인증·한도를 공식 문서 기준으로 비교하고, 추가 순서와 자주 막히는 지점을 정리했다.
---

> 이 글은 learn.microsoft.com의 Copilot Studio 지식 소스 문서(2026-11-30 확인)를 읽고 정리·재구성한 것이다. 직접 구성해 본 기록이 아니라 문서 기준 순서이며, 한도 수치는 문서 개정으로 바뀔 수 있다.
{: .prompt-info }

## 결론 3줄

- 사내 SharePoint 문서는 가능하면 "SharePoint 전체 연동" 방식을 고른다. 원본이 그 자리에 남고 실시간으로 조회하며, 사용자가 볼 권한이 있는 내용만 답에 나온다.
- 파일 업로드와 업로드형 SharePoint·OneDrive는 Dataverse로 복사된다. 동기화는 4~6시간 주기이고 Dataverse 저장 공간을 쓴다.
- 공개 웹사이트는 인증이 없고 Bing 색인에 의존한다. 로그인이 필요한 사이트는 못 쓴다.

## 단계별 순서 (문서 기준)

### 1. 소스 종류를 먼저 정한다

아래 판단표로 후보를 좁힌다. 지식 소스 한도는 에이전트당 500개(전 종류 합산)다.

### 2. 지식 소스를 추가한다

에이전트를 열고 **Overview** 또는 **Knowledge** 페이지에서 **Add knowledge**를 선택한다. 공개 웹은 **Public websites**를 고르고 **Public website link**에 URL을 넣은 뒤 **Add**, 이름과 설명을 정하고 **Add to agent**를 누른다.

### 3. SharePoint는 연동 방식을 구분해서 넣는다

전체 연동은 **Add knowledge** > **Featured** > **SharePoint**에서 URL을 넣는다(여러 URL은 Shift + Enter). 목록(lists)은 **Add knowledge** > **Upload file** 영역 > **SharePoint** > **Browse items** 또는 URL > **Confirm selection** 순서다. 에이전트는 입력한 URL과 그 하위 경로만 검색하며 상위·형제 폴더는 보지 않는다.

### 4. 필터와 일반 지식 설정을 점검한다

**Knowledge** 페이지에서 점 세 개 > **Edit** > **Advanced settings**로 제목, 작성자, 수정자, 수정일 필터를 건다. 이 필터는 전체 연동 방식에서 쓸 수 있다고 문서가 설명한다.

### 5. 인증 방식을 확인한다

문서 기준 기본값은 "Authenticate with Microsoft"이고 Teams, Power Apps, Microsoft Copilot에서 동작한다. 수동 구성은 Entra ID 앱 등록에 `Sites.Read.All`, `Files.Read.All`을 scopes에 넣는 방식이다. 일반 OAuth는 지원하지 않는다.

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="SharePoint 전체 연동은 실시간 조회, 업로드형은 Dataverse 복사본 4~6시간 동기화">
  <defs>
    <marker id="ks-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="ks-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 같은 SharePoint, 두 가지 경로</text>
  <rect x="8" y="90" width="140" height="60" rx="8" class="sk-box"/>
  <text x="78" y="117" text-anchor="middle" class="sk-label">SharePoint</text>
  <text x="78" y="136" text-anchor="middle" class="sk-sub">원본 문서</text>
  <rect x="280" y="40" width="170" height="56" rx="8" class="sk-box-accent"/>
  <text x="365" y="64" text-anchor="middle" class="sk-label">전체 연동</text>
  <text x="365" y="82" text-anchor="middle" class="sk-sub">원본에서 실시간 조회</text>
  <rect x="280" y="150" width="170" height="56" rx="8" class="sk-box"/>
  <text x="365" y="174" text-anchor="middle" class="sk-label">업로드형</text>
  <text x="365" y="192" text-anchor="middle" class="sk-sub">Dataverse 복사 · 4~6시간</text>
  <rect x="560" y="90" width="152" height="60" rx="8" class="sk-box"/>
  <text x="636" y="117" text-anchor="middle" class="sk-label">에이전트 답변</text>
  <text x="636" y="136" text-anchor="middle" class="sk-sub">사용자 권한 기준</text>
  <path d="M150,110 L278,70" class="sk-line-accent" marker-end="url(#ks-a1)"/>
  <path d="M150,130 L278,176" class="sk-line" marker-end="url(#ks-m1)"/>
  <path d="M452,68 L558,108" class="sk-line-accent" marker-end="url(#ks-a1)"/>
  <path d="M452,178 L558,132" class="sk-line" marker-end="url(#ks-m1)"/>
</svg>
<figcaption>최신성과 필터가 중요하면 전체 연동, 저장 공간을 감수하고 복사본이 필요하면 업로드형이다.</figcaption>
</figure>

## 판단표

| 소스 | 저장 위치 | 인증 | 갱신 | 주요 한도 (문서 기준) |
|---|---|---|---|---|
| 공개 웹사이트 | Bing 색인 | 없음 | Bing 색인 따름 | 생성형 오케스트레이션 25개, 경로 2단계까지, 질의 2,048자 |
| 파일 업로드 | Dataverse | 없음 | 수동 교체 | 500개, 파일당 512 MB, 암호·민감도 레이블 파일 불가 |
| 업로드형 SharePoint·OneDrive | Dataverse 복사 | 사용자 로그인 | 4~6시간 | 소스당 1,000개 파일, 50개 폴더, 10단계 |
| SharePoint 전체 연동 | SharePoint 원본 | Entra ID | 실시간 | URL 25개(생성형), 필터·민감도 레이블 지원 |
| Dataverse | Dataverse | Entra ID | 실시간 | 소스 2개, 소스당 테이블 15개(할당량 문서 기준) |

## 자주 막히는 지점

### 파일 업로드가 안 될 때

문서는 Dataverse 검색이 켜져 있어야 한다고 설명한다. 추가 버튼에서 막히면 관리자에게 Dataverse 검색 활성화를 요청해야 한다. 이미지·영상·오디오 파일은 불가하고, 이미지는 PDF에 포함된 경우에만 지원된다.

### 사이트 이름을 바꿨더니 답이 안 나올 때

SharePoint 사이트나 폴더 이름을 바꾸면 소스 링크가 깨질 수 있다. 문서는 SharePoint 관리자에게 새 링크를 받아 지식 소스를 갱신하라고 안내한다.

### 큰 파일이 검색되지 않을 때

문서 기준으로 200 MB까지의 SharePoint 파일은 같은 테넌트의 Microsoft 365 Copilot 라이선스와 테넌트 그래프 그라운딩이 필요하다. 라이선스가 없는 제작자는 7 MB 미만 파일만 생성형 답변에 쓰인다. 또 Restricted SharePoint Search가 켜져 있으면 SharePoint 사용이 막힌다.

### 필터를 걸었는데 "응답 없음"이 나올 때

필터에 맞는 내용이 없으면 에이전트가 답을 내지 못한다. 문서는 웹 검색과 일반 지식 허용 설정을 꺼 두면 이런 결과가 나온다고 설명한다. 필터와 일반 지식 설정을 같이 설계해야 한다.

### 문서 간 수치가 다를 때

SharePoint 목록 선택 한도가 한 문서는 10개, 다른 문서는 15개로 적혀 있다. Dataverse도 개요 표는 "Unlimited"인데 할당량 문서는 소스 2개로 적었다. 한도는 요구사항·할당량 문서를 먼저 보고, 계획에는 낮은 값을 기준으로 잡는 편이 안전하다.

### 게스트 사용자가 답을 못 받을 때

문서는 SSO가 켜진 앱에서 게스트 사용자는 SharePoint 생성형 답변을 받을 수 없다고 밝힌다. 외부 협력사에게 에이전트를 열 계획이라면 도입 전에 확인할 항목이다.

## 확인할 것 체크

- 소스가 사내 인증을 요구하는가, 요구한다면 사용자별 권한이 답변에 반영되어도 되는가
- 갱신 주기가 4~6시간 지연되어도 업무에 문제가 없는가
- Dataverse 저장 공간과 Dataverse 검색 활성화가 가능한가
- 사용할 라이선스(Microsoft 365 Copilot)가 제작자와 같은 테넌트에 있는가

인증 설정의 큰 틀은 [Copilot Studio 사용자 인증 3종](/posts/copilot-studio-user-authentication-options-guide/)에서 따로 정리했다.

## 참고

- [Knowledge sources overview — Microsoft Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-copilot-studio)
- [Add a public website as a knowledge source](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-add-public-website)
- [Add files as a knowledge source](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-add-file-upload)
- [Add unstructured data as a knowledge source](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-unstructured-data)
- [Add SharePoint as a knowledge source](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-add-sharepoint)
- [Quotas and limits — Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-quotas)
