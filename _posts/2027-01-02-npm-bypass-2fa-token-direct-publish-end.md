---
title: "npm 2FA 우회 토큰 직접 게시 종료 — 2월 말 전 CI 점검"
date: 2027-01-02 06:53:00 +0900
categories: [IT News]
tags: [github, devops, security, automation]
description: npm이 2027년 2월 28일을 목표로 2FA 우회 토큰의 직접 게시를 끝낸다. CI 게시 방식 두 가지 대안과 전환 전에 걸리는 조건을 정리했다.
---

> 이 글은 GitHub의 2026년 12월 14일 npm 변경 공지와 npm 공식 문서를 읽고 정리·재구성한 것이다. 직접 전환해 본 기록은 아니다.
{: .prompt-info }

CI에서 장기 토큰으로 `npm publish`를 하는 파이프라인이 있다면 지금 손봐야 한다. npm은 **2027년 2월 28일을 목표로**, 2단계 인증(2FA)을 건너뛰는 granular access token(GAT)의 직접 게시를 끝내려 한다. 오늘(1월 2일) 기준으로 57일 남았다. 사내 공용 패키지든 MCP 서버든, 사람 손 없이 게시되던 것은 모두 점검 대상이다.

## 무엇이 바뀌나

공지 내용은 짧다.

- 변경이 적용되면 직접 게시 권한이 있는 2FA 우회 GAT는 **자동으로 만료**된다.
- 2FA를 거치는 직접 게시는 계속 된다.
- CI에는 두 가지 길이 남는다. **trusted publishing**으로 바꾸거나, 새 2FA 우회 GAT로 **staged publishing**을 쓰는 것이다.

원문 표현은 "targeting"이다. 확정 시행일이 아니라 목표일이므로 밀릴 수는 있다. 다만 밀리기를 기대하고 계획을 세울 일은 아니다.

<figure class="sketch">
<svg viewBox="0 0 720 300" role="img" aria-label="CI에서 2FA 우회 토큰으로 직접 게시하던 경로가 끝나고, trusted publishing과 staged publishing 두 경로가 남는 구조">
  <defs>
    <marker id="np-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① CI 게시 경로가 이렇게 갈린다</text>
  <rect x="8" y="128" width="120" height="56" rx="8" class="sk-box"/>
  <text x="68" y="153" text-anchor="middle" class="sk-label">CI 파이프라인</text>
  <text x="68" y="171" text-anchor="middle" class="sk-sub">릴리스 실행</text>
  <rect x="220" y="36" width="270" height="56" rx="8" class="sk-box-muted"/>
  <text x="355" y="61" text-anchor="middle" class="sk-label">2FA 우회 토큰 + npm publish</text>
  <text x="355" y="79" text-anchor="middle" class="sk-sub">2027-02-28 목표로 종료</text>
  <rect x="220" y="128" width="270" height="56" rx="8" class="sk-box-accent"/>
  <text x="355" y="153" text-anchor="middle" class="sk-label">trusted publishing (OIDC)</text>
  <text x="355" y="171" text-anchor="middle" class="sk-sub">저장 토큰 없이 직접 게시</text>
  <rect x="220" y="220" width="270" height="56" rx="8" class="sk-box"/>
  <text x="355" y="245" text-anchor="middle" class="sk-label">staged publishing</text>
  <text x="355" y="263" text-anchor="middle" class="sk-sub">올려 두고 사람이 2FA 승인</text>
  <rect x="580" y="128" width="132" height="56" rx="8" class="sk-box"/>
  <text x="646" y="161" text-anchor="middle" class="sk-label">npm 레지스트리</text>
  <path d="M128,146 L216,72" class="sk-line" marker-end="url(#np-m1)"/>
  <path d="M128,156 L216,156" class="sk-line-accent" marker-end="url(#np-m1)"/>
  <path d="M128,168 L216,244" class="sk-line" marker-end="url(#np-m1)"/>
  <path d="M490,156 L576,156" class="sk-line-accent" marker-end="url(#np-m1)"/>
  <path d="M490,248 L600,188" class="sk-line" marker-end="url(#np-m1)"/>
</svg>
<figcaption>완전 자동 게시를 유지하려면 토큰을 갱신하는 게 아니라 인증 방식을 바꿔야 한다.</figcaption>
</figure>

## 두 대안, 어떻게 고를까

### trusted publishing — 자동 게시를 유지한다

CI가 발급받은 OIDC 신원으로 npm에 인증한다. 저장해 둘 장기 토큰이 없다. npm CLI 11.5.1 이상, Node 22.14.0 이상이 필요하다. GitHub Actions라면 핵심은 `id-token: write` 권한이다.

```yaml
permissions:
  id-token: write
  contents: read
```

### staged publishing — 사람의 승인을 넣는다

`npm stage publish`로 대기 영역에 올리고, 관리자가 CLI나 npmjs.com에서 2FA로 승인해야 공개된다. npm CLI 11.15.0 이상이 필요하다. trusted publishing과 함께 쓸 수도 있어서, OIDC로 올리고 사람이 승인하는 조합이 가능하다.

내 판단은 이렇다. 하루에도 여러 번 나가는 내부 패키지는 trusted publishing 직접 게시가 맞다. 외부 사용자가 설치하는 패키지라면 승인 한 번이 아깝지 않다. 워크플로가 오염돼도 마지막에 사람이 멈출 수 있기 때문이다.

## 전환하다 걸리기 쉬운 곳

공지만 읽으면 간단해 보이는데, 문서에는 조건이 꽤 붙어 있다.

- **지원 CI가 정해져 있다**

  GitHub Actions(GitHub 호스팅 러너), GitLab CI/CD(GitLab.com 공유 러너), CircleCI 클라우드다. 자체 호스팅 러너는 아직 지원하지 않는다. Azure Pipelines는 문서의 지원 목록에 없다.

- **직접 게시 권한은 따로 켜야 한다**

  2026년 9월 3일 이후 만든 설정은 기본이 `npm stage publish`다. `npm publish`를 그대로 쓰려면 직접 게시 허용을 선택해야 한다.

- **저장할 때 검증하지 않는다**

  저장소나 워크플로 파일명을 틀려도 게시 시점에야 오류가 난다. 새 설정은 2일 안에 첫 게시에 성공하지 않으면 만료된다. 릴리스 직전에 맞춰 설정하는 편이 낫다.

- **설치용 토큰은 여전히 필요할 수 있다**

  trusted publishing은 `npm install`용이 아니다. 비공개 의존성이 있으면 `npm ci`에 읽기 전용 토큰을 따로 써야 한다.

## 실무에서 달라지는 점

### 1. 지금 토큰 사용처부터 찾는다

저장소 시크릿과 CI 변수에서 `NPM_TOKEN`, `NODE_AUTH_TOKEN`을 검색한다. 찾은 토큰이 게시용인지 설치용인지, 2FA를 우회하는지, 직접 게시 권한이 있는지 나눠 적는다. 담당자가 퇴사하거나 부서를 옮긴 패키지가 있으면 관리자 권한부터 확인한다.

### 2. Azure DevOps·자체 호스팅 러너 팀은 설계를 먼저 한다

Microsoft 중심 조직에서 가장 걸릴 부분이다. 선택지는 게시 단계만 지원 CI로 옮기거나, 새 토큰으로 staged publishing을 하고 사람이 승인하는 것이다. 후자는 파이프라인은 덜 고치지만 릴리스 담당자가 필요하다.

### 3. 승인자를 두 명 이상 정한다

staged publishing을 고르면 승인이 릴리스의 병목이 된다. 야간 핫픽스 때 누가 승인하는지 정해 둔다. npmjs.com의 일괄 승인은 2FA 한 번에 최대 100개 버전까지지만, 순차 배포 중이라 계정에 아직 안 보일 수 있다.

### 4. 전환 후에는 토큰 게시를 잠근다

문서는 패키지의 Publishing access에서 "Require two-factor authentication and disallow tokens"를 켜라고 권장한다. 시크릿에 남은 옛 토큰도 지운다.

### 5. 교육할 때는 "로그인"과 "승인"을 나눠 설명한다

trusted publishing은 **어느 워크플로가 올리는가**를 증명하고, staged publishing은 **이 버전을 내보내도 되는가**를 사람이 확인한다. 둘은 경쟁 관계가 아니라 겹쳐 쓸 수 있는 두 겹이다.

## 일정은 2월 중순으로 잡자

목표일인 2월 28일은 일요일이다. 나라면 2월 셋째 주 전에 전환을 끝내고, 실제 릴리스를 최소 한 번 새 경로로 내보내 본다.

<figure class="sketch">
<svg viewBox="0 0 720 150" role="img" aria-label="1월 초 토큰 목록 작성, 1월 말 게시 방식 결정과 설정, 2월 중순 새 경로로 릴리스, 2월 28일 목표일로 이어지는 일정">
  <defs>
    <marker id="np-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 권장 전환 일정</text>
  <rect x="8" y="56" width="148" height="60" rx="8" class="sk-box"/>
  <text x="82" y="82" text-anchor="middle" class="sk-label">1월 초</text>
  <text x="82" y="101" text-anchor="middle" class="sk-sub">토큰·패키지 목록</text>
  <rect x="196" y="56" width="148" height="60" rx="8" class="sk-box"/>
  <text x="270" y="82" text-anchor="middle" class="sk-label">1월 말</text>
  <text x="270" y="101" text-anchor="middle" class="sk-sub">방식 결정·파이프라인 수정</text>
  <rect x="384" y="56" width="148" height="60" rx="8" class="sk-box-accent"/>
  <text x="458" y="82" text-anchor="middle" class="sk-label">2월 중순</text>
  <text x="458" y="101" text-anchor="middle" class="sk-sub">새 경로로 실제 릴리스</text>
  <rect x="572" y="56" width="140" height="60" rx="8" class="sk-box-muted"/>
  <text x="642" y="82" text-anchor="middle" class="sk-label">2월 28일</text>
  <text x="642" y="101" text-anchor="middle" class="sk-sub">npm 목표일</text>
  <path d="M156,86 L192,86" class="sk-line" marker-end="url(#np-m2)"/>
  <path d="M344,86 L380,86" class="sk-line" marker-end="url(#np-m2)"/>
  <path d="M532,86 L568,86" class="sk-line" marker-end="url(#np-m2)"/>
</svg>
<figcaption>목표일이 아니라 "새 경로로 한 번 배포해 본 날"이 전환 완료일이다.</figcaption>
</figure>

파이프라인을 여는 김에 배포 흐름 전체를 다시 보고 싶다면 [Foundry 프롬프트 에이전트 CI/CD 글](/posts/foundry-prompt-agent-cicd-github-actions-guide/)을, 저장소에 남은 시크릿 점검은 [GitHub 시크릿 차단 대상 확대 글](/posts/github-secret-scanning-push-protection-december/)을 이어 읽으면 된다.

## 참고

- [npm: ending bypass-2FA direct publishing (GitHub Changelog, 2026-12-14)](https://blog.github.com/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/)
- [npm Docs — Trusted publishing](https://docs.npmjs.com/trusted-publishers)
- [npm Docs — Staged publishing](https://docs.npmjs.com/staged-publishing)
