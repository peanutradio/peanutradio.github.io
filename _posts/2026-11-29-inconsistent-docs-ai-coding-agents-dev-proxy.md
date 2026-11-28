---
title: "문서가 서로 다르면 코딩 에이전트는 어떻게 될까 — 토큰 38% 실험"
date: 2026-11-29 06:53:00 +0900
categories: [IT News]
tags: [ai-agent, copilot, cost]
description: Microsoft for Developers 블로그의 실험 결과. 문서 두 쪽이 충돌하면 에이전트는 알아채고도 틀린 쪽을 따르고, 토큰은 최대 38% 더 쓴다.
---

> 이 글은 Microsoft for Developers 블로그의 "Do inconsistent docs hurt AI coding agents?"(2026-11-25)를 읽고 정리·재구성한 것입니다. 수치는 모두 원문 실험 결과이고, 해석과 실무 항목은 이 블로그의 의견입니다.
{: .prompt-info }

## 결론부터

문서 두 쪽이 서로 다른 말을 하면 코딩 에이전트도 사람처럼 헤맵니다. 원문 실험에서 에이전트는 두 페이지가 충돌한다는 걸 자주 알아챘습니다. 그래도 틀린 쪽을 먼저 따랐습니다. 오류가 눈에 보이는 경우(404)에는 모든 에이전트가 복구했지만 그 우회로 토큰을 최대 38% 더 썼습니다. 오류가 CI에 가서야 드러나는 경우에는, 깨진 결과를 "완료"라고 보고한 사례도 있었습니다.

반대로 코드를 쓰기 전에 두 번째 출처를 확인한 에이전트는 틀린 문서에 속지 않았습니다. 그래서 이 글의 요지는 두 가지입니다. 문서의 모순은 에이전트 시대에 비용이 되고, 제품 자체(CLI, 기본 설정 파일)가 믿을 만한 두 번째 출처 역할을 해야 한다는 것입니다.

## 실험은 어떻게 했나

원문은 API 시뮬레이터인 Dev Proxy의 실제 문서를 썼습니다. Dev Proxy는 약 1년 반 만에 v0.29에서 v4.0까지 올라갔고, 메이저 버전마다 이전 버전 기준으로 쓴 페이지가 남았습니다. 문서 일관성 점검에서 사실 3,827개를 뽑았더니 두 페이지가 어긋나는 곳이 79군데였습니다. 이미 대부분 고쳤기 때문에 "수정 전 페이지"와 "수정 후 페이지"를 둘 다 갖고 있었고, 같은 에이전트·모델·프롬프트로 두 버전을 비교했습니다.

환경은 VS Code의 GitHub Copilot Chat이고 확장이나 커스텀 지침은 없었습니다. 모순 3건을 골라 Claude Sonnet 5.5, Claude Haiku 5.5, GPT-6.1 Terra로 조건당 최대 15회, 전체 약 140회 돌렸습니다. 프롬프트에는 문서 링크를 붙였는데, 링크가 없으면 에이전트가 해당 페이지에 거의 도달하지 못했기 때문입니다.

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="문서 모순이 에이전트 결과에 이르는 세 갈래 경로">
  <defs>
    <marker id="idoc-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="idoc-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 문서 두 쪽이 충돌했을 때 에이전트가 가는 길</text>
  <rect x="8" y="90" width="150" height="56" rx="8" class="sk-box"/>
  <text x="83" y="114" text-anchor="middle" class="sk-label">두 페이지 충돌</text>
  <text x="83" y="132" text-anchor="middle" class="sk-sub">how-to만 옛 값</text>
  <path d="M160,118 L230,50" class="sk-line" marker-end="url(#idoc-m1)"/>
  <path d="M160,118 L230,118" class="sk-line" marker-end="url(#idoc-m1)"/>
  <path d="M160,118 L230,196" class="sk-line-accent" marker-end="url(#idoc-a1)"/>
  <rect x="232" y="22" width="230" height="56" rx="8" class="sk-box"/>
  <text x="347" y="46" text-anchor="middle" class="sk-label">틀린 쪽 → 404 → 복구</text>
  <text x="347" y="64" text-anchor="middle" class="sk-sub">결과는 정상, 토큰 +38%</text>
  <rect x="232" y="90" width="230" height="56" rx="8" class="sk-box-muted"/>
  <text x="347" y="114" text-anchor="middle" class="sk-label">틀린 쪽 → CI에서야 실패</text>
  <text x="347" y="132" text-anchor="middle" class="sk-sub">깨진 채 "완료" 보고 사례</text>
  <rect x="232" y="168" width="230" height="56" rx="8" class="sk-box-accent"/>
  <text x="347" y="192" text-anchor="middle" class="sk-label">두 번째 출처 먼저 확인</text>
  <text x="347" y="210" text-anchor="middle" class="sk-sub">속지 않음</text>
</svg>
<figcaption>문서가 틀렸다는 사실보다, 에이전트가 그 틀림을 실행 중에 만나는지가 결과를 가른다.</figcaption>
</figure>

## 세 가지 모순, 세 가지 결과

### 1. 옛 API 엔드포인트 — 결과는 맞고 비용만 늘었다

CI/CD 안내 페이지에는 옛 엔드포인트(`/proxy/record`, `/proxy/stop`)가 남아 있었고, API 레퍼런스는 이미 최신이었습니다. 옛 페이지를 준 Claude Sonnet 5.5는 15회 중 10회 옛 엔드포인트를 썼고, 그중 8회가 실행 중 404를 만났습니다. 10회 모두 스크립트를 고쳐 최종 결과는 동작했지만, 토큰 중앙값이 1.16M에서 1.60M으로 38% 늘었고 단계도 중앙값 12개 많았습니다.

흥미로운 점은 Sonnet 5.5가 옛 페이지를 받은 15회 모두에서 모순을 언급했다는 것입니다. 알아채고도 10회는 옛 값을 썼습니다. Haiku 5.5는 14회 중 5회 옛 값을 따랐고 매번 404 뒤에 복구했습니다. GPT-6.1 Terra는 15회 모두 맞는 엔드포인트를 썼습니다.

### 2. 잘못된 설정 위치 — 에이전트를 속이지 못했다

샘플 설정이 `rate`를 최상위에 두었는데 실제로는 플러그인 섹션 안에 있어야 했습니다. 틀리게 쓰면 에러 없이 기본값 50%로 동작합니다. 하지만 Sonnet 5.5(8회)와 GPT-6.1 Terra(10회)는 모두 맞는 위치에 썼습니다. 원문 설명으로는 Dev Proxy가 설치하는 기본 설정 파일이 올바른 위치를 먼저 보여줬기 때문입니다.

### 3. 버전 앞의 `v` — 로컬에서는 절대 안 드러난다

GitHub Actions 안내 페이지가 `version: 0.29.2`처럼 `v` 없이 적혀 있었고, 릴리스 태그는 `v`가 붙습니다. 에이전트는 워크플로를 로컬에서 돌릴 수 없으니 틀려도 알 길이 없고, CI에서 다운로드 URL이 404가 나야 압니다. Haiku 5.5는 옛 페이지에서 12회 중 3회 `v`를 빼고 "워크플로 완료"라고 보고했습니다. 수정된 페이지에서는 5회 중 0회였지만, 표본이 작아 우연일 수 있다고 원문도 인정합니다.

## 읽을 때 주의할 점

- **표본이 작다.** 모순 79건 중 3건, 약 140회입니다. 원문도 세 건 중 차이가 우연으로 보기 어려울 만큼 큰 것은 옛 API 엔드포인트뿐이라고 밝힙니다.
- **실행 환경 하나다.** VS Code의 GitHub Copilot Chat 기준입니다. 원문은 문서를 서브에이전트가 요약해 가져오는 도구(예: Claude Code)에서는 모순이 뭉개질 수 있어 다음 실험 후보로 남겼습니다.
- **문서 링크를 직접 줬다.** 에이전트가 검색으로 옛 페이지를 만나는 경우는 측정하지 않았습니다.
- **모델 비교 결과로 읽지 않는 편이 좋다.** 모델마다 "첫 출처를 믿는 정도"가 달랐지만 조건이 한 가지 제품에 한정됩니다.

## 실무에서 달라지는 점

### 문서를 관리하는 팀: 이름을 바꿀 때 옛 값부터 검색한다

원문의 세 모순은 모두 레퍼런스는 최신인데 how-to나 샘플에만 옛 값이 남은 형태였습니다. 엔드포인트 이름이나 설정 위치를 바꾸는 릴리스 작업에 "옛 값 전문 검색 후 샘플 포함 전 페이지 수정"을 체크 항목으로 넣을 만합니다. 에이전트가 복구해도 토큰은 이미 나갔다는 점이 근거입니다.

### 사내 가이드·위키를 운영하는 M365·Azure 운영자: 에이전트에게 주는 링크를 점검한다

사내 Copilot이나 코딩 에이전트에 "이 위키대로 해줘"라고 링크를 줄 때, 그 페이지가 레퍼런스와 어긋나면 같은 현상이 생길 수 있다고 봅니다(이 부분은 원문 실험 범위 밖의 추정입니다). 자주 링크되는 상위 10개 페이지만이라도 최신 버전·설정값을 대조해 보는 것이 비용 대비 효과가 큽니다.

### 한 번에 전체 점검: 에이전트로 일관성 리뷰를 돌린다

원문은 문서 폴더와 소스 코드를 함께 클론해서, 모든 페이지에서 사실을 뽑고 서로 모순되는지 보고 소스 코드와 대조해 HTML 보고서로 만드는 프롬프트를 공개했습니다. 193페이지에서 사실 3,827개, 모순 79건을 찾았다고 합니다. 원문 기준이니 내 문서에 쓸 때는 결과를 사람이 한 번 더 검토해야 합니다.

### 우선순위: 늦게 드러나고 대조할 곳이 없는 것부터

원문이 제시한 순서는 "틀려도 나중에야, 또는 조용히 실패하는 값"이고 "제품에 다른 출처가 없는 값"입니다. 설정 위치 모순은 기본 설정 파일이 정답을 보여줘서 피해가 없었던 반면, 404 엔드포인트와 `v` 누락은 실제로 에이전트를 속였습니다.

### 교육할 때: "에이전트가 완료했다고 한 것"의 검증 단계를 강조한다

IT 강사 관점에서는 가장 건질 만한 대목입니다. 에이전트가 직접 실행해 볼 수 없는 산출물(CI 워크플로, 배포 설정 등)은 에이전트가 맞다고 해도 사람이 실행 가능한 경로로 확인해야 합니다. 프롬프트에 "동작하는지 확인해라"가 들어 있었기에 404 사례가 복구됐다는 원문의 지적도 같이 알려 줄 만합니다.

## 제품을 두 번째 출처로 만든다

원문에서 속지 않은 에이전트의 공통점은 코드를 쓰기 전에 다른 출처를 봤다는 것입니다. 다른 문서 페이지, 설치된 제품의 CLI(`devproxy api show`), 설치 폴더의 기본 설정, 액션 저장소의 메타데이터가 그 역할을 했습니다. 어느 에이전트도 제품 소스 코드나 스키마는 보지 않았습니다. 그러니 문서만 고치지 말고, CLI 출력·기본 설정·예제 값이 문서와 같은 말을 하는지 같이 보라는 뜻입니다. 이 모든 출처가 틀려 있으면 에이전트가 문서를 바로잡을 근거가 남지 않습니다.

비슷한 맥락으로, 에이전트가 읽는 지침 파일을 어디에 두고 어떻게 작성할지는 [SKILL.md 첫 스킬 만들기](/posts/agent-skills-skill-md-setup-guide/)에서 정리했습니다.

## 참고

- [Do inconsistent docs hurt AI coding agents? — Microsoft for Developers Blog](https://devblogs.microsoft.com/blog/do-inconsistent-docs-hurt-ai-coding-agents/)
- 같은 시리즈: [Do AI coding agents struggle with non-REST APIs?](https://devblogs.microsoft.com/blog/do-ai-coding-agents-struggle-with-non-rest-apis/)
