---
title: "Copilot Studio 에이전트를 환경 간 옮기기 — 솔루션 내보내기·가져오기"
date: 2026-12-02 06:53:00 +0900
categories: [Copilot Studio]
tags: [copilot-studio, governance, power-platform]
description: 개발 환경의 에이전트를 테스트·운영으로 옮기는 솔루션 방식. 문서 기준 순서, 관리형·비관리형 선택, 권한, 막히는 지점을 정리했다.
---

> 이 글은 Microsoft Learn의 Copilot Studio 솔루션 문서와 Power Platform ALM 문서를 읽고 정리·재구성한 것입니다. 메뉴 이름은 문서에 적힌 영문 라벨을 그대로 옮겼고, 직접 실행해 확인한 내용이 아니라 "문서 기준 순서"입니다.
{: .prompt-info }

## 결론

- 에이전트를 환경 간에 옮기려면 기본 솔루션이 아닌 **사용자 지정 솔루션**에 에이전트를 담아야 한다.
- 내보내기는 비관리형(Unmanaged) 솔루션에서만 한다. 대상 환경에는 관리형(Managed)으로 내보내 가져오는 것이 문서의 권장 흐름이다.
- 가져온 뒤에는 인증 재설정과 게시가 남는다. 전부 자동으로 옮겨지지 않는다.

<figure class="sketch">
<svg viewBox="0 0 720 200" role="img" aria-label="개발 환경의 비관리형 솔루션을 관리형으로 내보내 테스트와 운영 환경에 가져오는 흐름">
  <defs>
    <marker id="cse-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 개발 → 테스트·운영 이동 경로</text>
  <rect x="8" y="50" width="200" height="80" rx="8" class="sk-box-accent"/>
  <text x="108" y="82" text-anchor="middle" class="sk-label">개발 환경</text>
  <text x="108" y="102" text-anchor="middle" class="sk-sub">비관리형 솔루션 + 에이전트</text>
  <path d="M210,90 L290,90" class="sk-line-accent" marker-end="url(#cse-m1)"/>
  <text x="250" y="80" text-anchor="middle" class="sk-sub">내보내기</text>
  <rect x="292" y="50" width="140" height="80" rx="8" class="sk-box"/>
  <text x="362" y="82" text-anchor="middle" class="sk-label">관리형 .zip</text>
  <text x="362" y="102" text-anchor="middle" class="sk-sub">빌드 산출물</text>
  <path d="M434,90 L514,90" class="sk-line" marker-end="url(#cse-m1)"/>
  <text x="474" y="80" text-anchor="middle" class="sk-sub">가져오기</text>
  <rect x="516" y="50" width="196" height="80" rx="8" class="sk-box"/>
  <text x="614" y="82" text-anchor="middle" class="sk-label">테스트·운영 환경</text>
  <text x="614" y="102" text-anchor="middle" class="sk-sub">인증 재설정 → 게시</text>
  <rect x="8" y="150" width="704" height="34" rx="8" class="sk-box-muted"/>
  <text x="360" y="172" text-anchor="middle" class="sk-sub">수정은 항상 개발 환경에서, 운영에서는 직접 고치지 않는다</text>
</svg>
<figcaption>고치는 곳(개발)과 배포되는 곳(테스트·운영)을 나누면 환경 간 차이가 줄어든다.</figcaption>
</figure>

## 단계별 순서 (문서 기준)

### 1. 솔루션 탐색기 열기

사이드바의 줄임표(…)에서 **Solutions**를 선택한다. 또는 에이전트 화면에서 환경 이름 아래 **Settings** 옆 줄임표(…)를 눌러 **Import agent** 또는 **Export agent**를 고른다. 둘 다 솔루션 탐색기를 새 탭으로 연다.

### 2. 사용자 지정 솔루션 만들기

솔루션 탐색기에서 **New solution**을 선택해 만든다. 에이전트는 기본적으로 기본 솔루션에 생기므로, 옮기려면 사용자 지정 솔루션이 필요하다. 솔루션에는 게시자(publisher)가 붙는데, Power Platform ALM 문서는 기본 게시자 대신 자체 게시자를 만들고, 새 메타데이터를 만들기 전에 접두사를 정하라고 권한다. 접두사는 이름 충돌을 막는 장치이고 메타데이터 이름은 생성 후 바꿀 수 없기 때문이다.

### 3. 에이전트 추가

만든 솔루션을 열고 **Add existing** → **Agent** → **Agent**를 차례로 선택한다. **Add existing agents** 목록에서 에이전트를 골라 **Add**를 누른다.

### 4. 필요한 개체와 환경 변수 포함

솔루션 탐색기에서 솔루션을 열고 **Objects** 창의 에이전트(흐름이면 **Workflows**)에서 점 세 개(⋮) → **Advanced** → **Add required objects**를 선택한다. 환경 변수가 아직 솔루션에 없으면 **Add existing** → **More** → **Environment variable**로 추가한다.

### 5. 내보내기

비관리형 솔루션 목록에서 솔루션을 고르고 **Export solution**을 선택한다. Power Apps 문서 기준으로 **Before you export** 창에서 **Publish all changes**를 누르고 **Next**, 이어서 **Version number**와 **Export as**(**Managed** 또는 **Unmanaged**)를 정한다. 선택 사항으로 **Run solution checker on export**가 있다. 마지막에 **Export**.

### 6. 가져오기

대상 환경의 솔루션 탐색기에서 **Import solution**을 선택해 **Import a solution** 창의 안내를 따른다. 실패하면 **Download log file**로 XML 로그를 받는다. 문서는 가장 흔한 원인이 필수 구성 요소 누락이라고 한다. 커스텀 커넥터가 있으면 문서 표현대로 커스텀 커넥터를 먼저, 그다음 에이전트 솔루션과 연결 참조를 가져온다.

### 7. 가져온 뒤 마무리

**Objects** 창에서 **Agents**를 선택해 에이전트를 열고, 사용자 인증을 다시 설정한 다음 게시한다. 게시해야 공유할 수 있다. 아이콘이 모든 곳에 나타나기까지 최대 24시간 걸릴 수 있다고 문서가 안내한다.

## 판단표: 관리형 vs 비관리형

| 구분 | 비관리형 (Unmanaged) | 관리형 (Managed) |
|---|---|---|
| 용도 | 개발 환경에서 만들고 고침 | 테스트·UAT·운영에 배포 |
| Copilot Studio에서 내보내기 | 가능 | 불가 ("You can't export managed solutions.") |
| 구성 요소 직접 편집 | 가능 | 불가, 에이전트가 읽기 전용으로 열릴 수 있음 |
| 삭제 | 솔루션 삭제와 구성 요소 삭제가 구분됨 | 솔루션 삭제 시 사용자 지정이 제거되고 사용자 지정 테이블·열의 데이터는 사라짐 |
| 원본 환경에 가져오기 | 해당 없음 | 원본 비관리형이 있는 환경에는 불가 |
| 권장 보관 | 소스 제어에 체크인 | 비관리형을 관리형으로 내보낸 빌드 산출물 |

## 자주 막히는 지점

### 권한이 모자란 경우

솔루션 탐색기는 사용자의 보안 역할 권한을 그대로 따른다. 내보내기와 가져오기에는 최소 **System Customizer** 역할이 필요하다고 문서에 나온다. 메뉴가 안 보이거나 실패하면 역할부터 확인하자.

### 토픽 이름에 마침표가 있는 경우

문서에 따르면 토픽 이름에 마침표(`.`)가 있는 에이전트가 든 솔루션은 내보낼 수 없다. 이름을 바꾼 뒤 시도한다.

### 솔루션에서 구성 요소를 직접 만졌을 때

에이전트를 솔루션에서 제거해도 구성 요소는 남는다. 솔루션 쪽에서 구성 요소를 직접 지우거나 비관리형 구성 요소를 바꾸면 내보내기·가져오기가 실패한다. 토픽 변경은 Copilot Studio 화면에서 하라는 것이 문서의 안내다.

### 전부 옮겨졌다고 생각했는데 빠진 경우

개별 리소스나 Dataverse 테이블에 저장된 사용자 지정 토픽·지식 소스는 빠질 수 있다. 대화 ID, 환경 ID, 토픽·노드 주석은 옮겨지지 않고, 아이콘·채널 정보도 누락될 수 있다. 이전 후 점검표에 넣어 두자. 지식 소스는 [지식 소스 고르는 법](/posts/copilot-studio-knowledge-sources-guide/)도 참고할 만하다.

### 대형 에이전트와 연결 참조

토픽이 250개를 넘거나 엔터티가 100개를 넘으면 문서가 클래식 환경의 내보내기 절을 보라고 한다. 다만 링크 문구와 앵커가 맞지 않는 부분이 있어 현재 화면에서 확인이 필요하다. 연결 참조를 대상 환경에서 어떻게 연결·재매핑하는지, 환경 변수 값이 환경별로 어떻게 처리되는지는 이번에 읽은 Copilot Studio 문서에 서술이 없었다. 해당 Power Platform 문서를 따로 확인해야 한다.

## 참고

- [Solutions overview — Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-solutions-overview)
- [Export and import agents using solutions — Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-export-import-bots)
- [Export solutions — Power Apps](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/export-solutions)
- [Solution concepts — Power Platform ALM](https://learn.microsoft.com/en-us/power-platform/alm/solution-concepts-alm)
