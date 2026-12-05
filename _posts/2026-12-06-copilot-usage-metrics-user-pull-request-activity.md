---
title: "Copilot 사용량 API에 사용자별 PR 지표 추가 — 읽는 법과 함정"
date: 2026-12-06 06:51:00 +0900
categories: [IT News]
tags: [copilot, github, governance, cost]
description: GitHub Copilot 사용량 지표 API의 사용자 단위 리포트에 pull_requests 객체가 붙었다. 필드 의미와 숫자를 읽을 때 조심할 점을 정리한다.
---

> 이 글은 GitHub changelog(2026-12-04)의 발표를 읽고 정리·재구성한 것이다. 필드 설명과 주의점은 원문 기준이고, 해석과 운영 관점은 내 생각이다.
{: .prompt-info }

## 결론부터

- Copilot 사용량 지표 API의 **사용자 단위 1일·28일 리포트**에 `pull_requests` 객체가 추가됐다. 사용자별로 PR을 몇 개 만들고, 리뷰하고, 병합했는지, 그중 Copilot이 얼마나 관여했는지 한 행에서 볼 수 있다.
- 지금까지 PR 지표는 엔터프라이즈·조직·저장소 단위 집계로만 있었다. 이제 사람별·팀별 비교가 API 호출 한 번으로 된다.
- 다만 이 숫자는 "Copilot을 쓴 날"에만 잡히고 리뷰어가 둘이면 중복으로 세어진다. **사람을 평가하는 점수가 아니라 도입 추세를 보는 보조 지표**로 쓰는 게 안전하다.

## 무엇이 바뀌었나

원문에 따르면 기업·조직의 사용자 단위 리포트에서 사용자별 행에 `pull_requests` 객체가 붙는다. 필드는 일곱 개다.

### 만든 PR

`total_created`는 사용자가 만든 PR 수다. Copilot 클라우드 에이전트가 만든 PR은 에이전트를 시작한 사용자의 몫으로 센다. `total_created_by_copilot`은 그중 클라우드 에이전트가 만든 것이다.

### 리뷰한 PR

`total_reviewed`는 사용자가 리뷰한 PR 수이고 본인 PR은 빠진다. `total_reviewed_by_copilot`은 해당 사용자의 PR 중 Copilot 코드 리뷰가 리뷰한 수다. 이름이 비슷해서 헷갈리기 쉬운데, 앞은 "내가 남의 PR을 본 것", 뒤는 "내 PR을 Copilot이 본 것"이다.

### 병합된 PR

`total_merged`는 사용자의 PR 중 병합된 수다. `total_merged_created_by_copilot`은 클라우드 에이전트가 만든 것, `total_merged_reviewed_by_copilot`은 Copilot 코드 리뷰를 거친 것이다.

<figure class="sketch">
<svg viewBox="0 0 720 270" role="img" aria-label="사용자 행의 pull_requests 객체가 만들기, 리뷰, 병합 세 묶음과 Copilot 관여분으로 나뉘는 구조">
  <defs>
    <marker id="cu-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 사용자 한 행에 붙은 pull_requests</text>
  <rect x="8" y="40" width="170" height="64" rx="8" class="sk-box-accent"/>
  <text x="93" y="68" text-anchor="middle" class="sk-label">사용자 1행</text>
  <text x="93" y="88" text-anchor="middle" class="sk-sub">Copilot 쓴 날만 등장</text>
  <rect x="260" y="30" width="200" height="44" rx="8" class="sk-box"/>
  <text x="360" y="57" text-anchor="middle" class="sk-mono">total_created</text>
  <rect x="260" y="106" width="200" height="44" rx="8" class="sk-box"/>
  <text x="360" y="133" text-anchor="middle" class="sk-mono">total_reviewed</text>
  <rect x="260" y="182" width="200" height="44" rx="8" class="sk-box"/>
  <text x="360" y="209" text-anchor="middle" class="sk-mono">total_merged</text>
  <rect x="520" y="30" width="190" height="44" rx="8" class="sk-box-muted"/>
  <text x="615" y="57" text-anchor="middle" class="sk-sub">_by_copilot (에이전트)</text>
  <rect x="520" y="106" width="190" height="44" rx="8" class="sk-box-muted"/>
  <text x="615" y="133" text-anchor="middle" class="sk-sub">_by_copilot (코드 리뷰)</text>
  <rect x="520" y="182" width="190" height="44" rx="8" class="sk-box-muted"/>
  <text x="615" y="209" text-anchor="middle" class="sk-sub">_created / _reviewed_by_copilot</text>
  <path d="M180,72 L256,52" class="sk-line" marker-end="url(#cu-m1)"/>
  <path d="M180,74 L256,128" class="sk-line" marker-end="url(#cu-m1)"/>
  <path d="M180,90 L256,200" class="sk-line" marker-end="url(#cu-m1)"/>
  <path d="M462,52 L516,52" class="sk-line" marker-end="url(#cu-m1)"/>
  <path d="M462,128 L516,128" class="sk-line" marker-end="url(#cu-m1)"/>
  <path d="M462,204 L516,204" class="sk-line" marker-end="url(#cu-m1)"/>
</svg>
<figcaption>필드는 "사람이 한 일" 세 묶음과 그중 "Copilot이 거든 몫" 세 개로 읽으면 된다.</figcaption>
</figure>

## 권한과 호출 방법

원문은 권한을 이렇게 밝힌다. 엔터프라이즈 소유자와 결제 관리자, 조직 소유자, 또는 "View Organization Copilot Metrics" / "View Enterprise Copilot Metrics" 커스텀 역할이 필요하고, Copilot usage metrics 정책이 켜져 있어야 한다.

REST 문서 기준으로 사용자 단위 엔드포인트는 다음과 같다.

- `GET /orgs/{org}/copilot/metrics/reports/users-1-day?day=YYYY-MM-DD`
- `GET /orgs/{org}/copilot/metrics/reports/users-28-day/latest`
- 엔터프라이즈는 `/enterprises/{enterprise}/...`로 같은 구조다.

응답에 데이터가 바로 들어 있지는 않다. `download_links`에 담긴 만료 시간이 있는 서명 URL로 리포트 파일을 받는 방식이다. 문서 예시는 `curl -L`로 따라간다. 헤더에는 `X-GitHub-Api-Version: 2026-03-10`이 적혀 있다. 한 가지 짚을 점은, 내가 확인한 REST 문서 본문에는 `pull_requests` 필드 설명이 아직 없고 changelog에만 있다는 것이다. 또 GA인지 프리뷰인지 표기도 원문에 없다. 스키마가 바뀔 수 있으니 파싱 코드는 필드가 없을 때도 죽지 않게 짜는 편이 낫다.

## 숫자를 읽을 때 조심할 점

원문이 직접 적은 주의점이 곧 해석의 출발점이다.

### Copilot을 쓴 날에만 나타난다

리포트에 사용자가 나오는 날은 그 사용자가 Copilot을 쓴 날뿐이다. 그래서 "PR을 한 번도 안 만든 사람"과 "Copilot을 안 쓴 사람"을 이 데이터만으로 구분할 수 없다. 전체 개발 생산성 지표가 아니라 **Copilot 사용자 코호트의 지표**다.

### 합계가 집계값과 다를 수 있다

Copilot 클라우드 에이전트 외의 봇 PR은 사용자에게 귀속되지 않는다. 그래서 사용자 합계가 조직 집계보다 작을 수 있다. 반대로 리뷰어가 두 명인 PR은 각 리뷰어에게 한 번씩 세어져 `total_reviewed` 합이 집계보다 커질 수 있다.

### 병합 시간 중앙값은 없다

사용자 리포트에는 병합까지 걸린 시간의 중앙값이 없다. 그건 엔터프라이즈·조직·저장소 리포트에만 있다. 속도 변화를 말하려면 두 리포트를 따로 받아 맞춰 봐야 한다.

## 실무에서 달라지는 점

### 도입 효과 보고서의 재료가 늘어난다

Copilot 라이선스 갱신 때 "얼마나 쓰나"는 기존 지표로 답했다면, 이제 "Copilot이 만든 PR이 병합까지 간 비율"(`total_merged_created_by_copilot` ÷ `total_created_by_copilot`)처럼 결과 쪽 비율을 만들 수 있다. 분모가 0인 사용자를 걸러내는 처리는 직접 해야 한다.

### 권한 부여를 먼저 정리해야 한다

사용자별 PR 수는 사람 이름이 붙은 데이터다. 조직 소유자 전원이 아니라 필요한 사람에게만 "View Organization Copilot Metrics" 커스텀 역할을 주는 편이 맞다. 도입 전에 누가 이 리포트를 볼지, 팀 단위로만 공유할지 정해 두자.

### 개인 평가에 쓰지 않는다는 규칙을 먼저 정한다

PR 수는 작업 쪼개는 습관, 리뷰 정책, 모노레포 여부에 따라 크게 달라진다. 개인 순위로 쓰기 시작하면 PR을 잘게 쪼개 숫자만 올리는 방향으로 행동이 바뀌기 쉽다. 팀 평균과 추세만 보겠다는 원칙을 공지에 넣는 것을 권한다.

### 12/30 과금 변경과 같이 본다

앞서 정리한 [Copilot 코드 리뷰 과금, 12/30부터 조직 청구가 기본값](/posts/copilot-code-review-billing-default-organization/) 글처럼 코드 리뷰 비용이 조직 청구로 모이면, `total_reviewed_by_copilot`은 비용 쪽 질문("이 리뷰가 얼마나 돌았나")과 연결된다. 청구서와 지표를 같은 달 기준으로 대조하는 습관이 필요하다. 코드 리뷰 구조는 [Copilot 코드 리뷰는 왜 리뷰어를 여러 명 쓰나](/posts/copilot-code-review-multi-reviewer-tiers/)에서 정리했다.

### 교육할 때는 집계 방식부터 설명한다

IT 강사 입장에서 이 지표를 소개한다면 필드 이름보다 "누구에게 귀속되고 무엇이 빠지는가"를 먼저 보여 주는 편이 좋다. 에이전트 PR이 시작한 사람 몫이라는 점, 이중 집계가 생긴다는 점만 알아도 잘못된 해석이 많이 줄어든다.

## 정리

새 필드는 도입 효과를 숫자로 설명할 재료를 늘려 주지만, 정의가 정확히 맞아떨어지는 값은 아니다. 문서와 changelog의 설명을 기준으로 필드별 의미를 먼저 고정하고, 사용자 합계와 조직 집계를 한 번 비교해 차이가 설명되는지 확인한 뒤에 보고서에 올리는 순서를 권한다.

## 참고

- GitHub Changelog, Copilot usage metrics API adds user pull request activity (2026-12-04): <https://blog.github.com/changelog/2026-12-04-copilot-usage-metrics-api-adds-pull-request-activity-to-user-reports/>
- GitHub Docs, REST API endpoints for Copilot usage metrics: <https://docs.github.com/en/rest/copilot/copilot-usage-metrics>
