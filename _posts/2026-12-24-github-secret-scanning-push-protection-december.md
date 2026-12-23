---
title: "GitHub 시크릿 차단 대상 확대 — 막힌 push 대응 점검"
date: 2026-12-24 06:51:00 +0900
categories: [IT News]
tags: [github, security, devops]
description: GitHub가 12월 22~23일 시크릿 탐지기와 push 차단 대상을 늘렸습니다. 무엇이 바뀌었고 운영자가 무엇을 확인해야 하는지 정리했습니다.
---

> 이 글은 GitHub Changelog의 12월 22~23일 발표 3건을 읽고, GitHub 공식 문서를 더해 정리·재구성한 것입니다.
{: .prompt-info }

GitHub가 이틀 사이에 시크릿 스캐닝 소식을 세 건 냈습니다. 하나하나는 짧지만 합쳐 보면 **어제까지 올라가던 커밋이 오늘은 push 단계에서 막힐 수 있다**는 이야기입니다.

결론부터 적으면 이렇습니다.

- push protection이 기본으로 막는 토큰 종류가 늘었습니다
- 비공개 저장소는 GitHub Secret Protection 라이선스가 있어야 해당됩니다
- 새 탐지기 목록보다 "막혔을 때 누가 어떻게 처리하나"를 먼저 정해야 합니다

## 무엇이 바뀌었나

**12월 22일 Confluent**

`confluent_cloud_api_secret` 탐지기가 추가됐고, 이 토큰은 push protection에서 기본으로 차단됩니다.

**12월 23일 CrowdStrike·GoDaddy**

`crowdstrike_cid`, `crowdstrike_falcon`, `godaddy_personal_access_token` 탐지기가 새로 생겼습니다.

같은 공지에서 기존 탐지기 7종이 **기본 차단 대상**에 들어갔습니다.

| 서비스 | 토큰 유형 |
|---|---|
| Buildkite | `buildkite_user_access_token` |
| Cloudflare | `cloudflare_access_service_token` |
| Docker | `docker_swarm_unlock_key` |
| Firebase | `firebase_cloud_messaging_server_key` |
| Flickr | `flickr_api_key` |
| GitLab | `gitlab_pipeline_trigger_token` |
| Siemens | `siemens_code_token` |

**12월 22일 Public monitoring**

엔터프라이즈의 Public monitoring 화면에 개인 키, 데이터베이스 연결 문자열처럼 **특정 공급자에 묶이지 않는 시크릿** 경고가 표시되기 시작했습니다. 기능을 켠 시점까지 거슬러 올라가 탐지된 것도 보일 수 있습니다. GitHub Secret Protection 또는 Advanced Security를 쓰는 GitHub Enterprise Cloud 고객에게 추가 비용 없이 제공됩니다.

## "탐지"와 "차단"은 다릅니다

이번 공지를 읽을 때 가장 헷갈리기 쉬운 부분입니다. 탐지는 이미 저장소에 들어온 시크릿을 경고로 알려 주는 것이고, push protection은 들어오기 **전에** 막는 것입니다.

<figure class="sketch">
<svg viewBox="0 0 720 210" role="img" aria-label="커밋이 push protection에서 걸러지고, 통과한 것은 저장소의 시크릿 스캐닝이 경고로 알리는 흐름">
  <defs>
    <marker id="ghss-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 막는 곳과 알려 주는 곳</text>
  <rect x="8" y="60" width="150" height="56" rx="8" class="sk-box"/>
  <text x="83" y="84" text-anchor="middle" class="sk-label">git push</text>
  <text x="83" y="103" text-anchor="middle" class="sk-sub">커밋에 토큰 포함</text>
  <path d="M160,88 L258,88" class="sk-line" marker-end="url(#ghss-m1)"/>
  <rect x="262" y="60" width="180" height="56" rx="8" class="sk-box-accent"/>
  <text x="352" y="84" text-anchor="middle" class="sk-label">push protection</text>
  <text x="352" y="103" text-anchor="middle" class="sk-sub">저장 전에 차단</text>
  <path d="M444,88 L550,88" class="sk-line" marker-end="url(#ghss-m1)"/>
  <text x="497" y="78" text-anchor="middle" class="sk-sub">통과·우회</text>
  <rect x="554" y="60" width="158" height="56" rx="8" class="sk-box"/>
  <text x="633" y="84" text-anchor="middle" class="sk-label">secret scanning</text>
  <text x="633" y="103" text-anchor="middle" class="sk-sub">저장 후 경고</text>
  <path d="M352,118 L352,160" class="sk-line" marker-end="url(#ghss-m1)"/>
  <rect x="232" y="162" width="240" height="40" rx="8" class="sk-box-muted"/>
  <text x="352" y="187" text-anchor="middle" class="sk-sub">제거 후 다시 push 또는 사유를 대고 우회</text>
</svg>
<figcaption>기본 차단 목록이 늘면 사고 대응이 아니라 개발 흐름이 먼저 영향을 받습니다.</figcaption>
</figure>

또 하나, "기본 차단"은 **패턴**의 기본값이라는 점을 구분해야 합니다. 문서 기준으로 저장소 수준의 push protection 기능 자체는 GitHub Secret Protection이 필요하고 **기본은 꺼짐**입니다. 반면 GitHub.com의 개인 계정용 push protection은 기본으로 켜져 있어 공개 저장소에 시크릿을 올리는 것을 막아 줍니다.

그래서 "GitHub가 알아서 막아 준다"는 말은 절반만 맞습니다. 사내 비공개 저장소는 라이선스와 설정이 둘 다 있어야 합니다.

## 실무에서 달라지는 점

### 1. 저장소 관리자: 켜져 있는지부터 확인

저장소·조직·엔터프라이즈 수준에서 각각 켤 수 있습니다. 조직 관리자는 조직 Settings의 Advanced Security → Global settings에서 사용자 지정 패턴과 패턴 구성(공개 프리뷰)을 다룹니다. 패턴 구성에서는 패턴별로 push protection 적용 여부를 바꿀 수 있습니다. 문서는 GitHub의 기본값이 시간이 지나며 바뀔 수 있다고 적고 있으니, 고정하고 싶은 패턴은 직접 지정해 두는 편이 낫습니다.

### 2. 개발팀: 우회 규칙을 정하기

저장소 push protection의 기본 동작은 **쓰기 권한자라면 사유를 고르고 우회할 수 있는** 방식입니다. 사유에 따라 결과가 다릅니다.

- "테스트에서 사용" 또는 "오탐": 경고가 닫힌 상태로 생성됩니다
- "나중에 수정": 경고가 열린 상태로 남습니다

CLI에서는 우회를 허용한 뒤 **3시간 안에** 다시 push해야 합니다. 아무나 우회하는 것이 곤란하면 delegated bypass로 우회 권한자를 따로 지정하세요.

### 3. 보안 담당: 개인 우회는 안 보일 수 있음

개인 계정용 push protection을 우회한 경우에는, 저장소 수준 기능이 함께 켜져 있지 않으면 **경고가 생성되지 않습니다.** 개인 설정만 믿으면 우회 기록을 놓칩니다.

### 4. 비용 담당: 커미터 수와 AI 크레딧

Secret Protection은 최근 90일의 활성 커미터 수를 기준으로 과금합니다(GitHub App 봇 제외). AI로 일반 비밀번호를 찾는 push protection(공개 프리뷰)은 별도의 AI 크레딧을 쓰며, 문서는 **아무것도 차단하지 않은 push도 크레딧을 소비할 수 있다**고 안내합니다. 도입 전에 켤지 말지 따로 판단하세요.

### 5. 교육: "지우고 다시 커밋"으로는 부족

차단된 시크릿은 **그것이 들어 있는 모든 커밋에서** 없애야 합니다. 마지막 커밋이면 `git commit --amend --all`로 고치고, 이전 커밋이면 `git rebase -i <COMMIT-ID>~1`로 해당 커밋을 수정합니다. 다음 커밋에서 파일만 지우면 이력에는 그대로 남습니다. 이미 원격에 올라간 토큰이라면 이력 정리보다 **폐기·재발급**이 먼저라는 점도 함께 강조하면 좋겠습니다.

## 내 의견

탐지기 이름을 외울 필요는 없습니다. 대신 Confluent, Cloudflare, GitLab, Firebase처럼 우리 팀이 실제로 쓰는 서비스가 목록에 있다면, CI 스크립트와 예제 설정 파일에 토큰이 하드코딩돼 있지 않은지 이번에 한 번 훑어볼 만합니다. 차단은 새로 올리는 것에 걸리고, 이미 들어가 있는 것은 경고 목록에서 따로 처리해야 하기 때문입니다.

코드 생성 도구까지 포함한 전체 방어선은 [AI가 코드를 쓰는 시대, GitHub의 보안 점검 4단계](/posts/github-ai-code-security-layers/)에서 이어 읽을 수 있습니다.

## 참고

- [Secret scanning adds CrowdStrike and GoDaddy detectors](https://blog.github.com/changelog/2026-12-23-secret-scanning-adds-crowdstrike-and-godaddy-detectors/)
- [Secret scanning adds a detector for Confluent](https://blog.github.com/changelog/2026-12-22-secret-scanning-adds-a-detector-for-confluent/)
- [Public monitoring adds alerts for generic patterns](https://blog.github.com/changelog/2026-12-22-public-monitoring-adds-alerts-for-generic-patterns/)
- [About push protection](https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection)
- [Working with push protection from the command line](https://docs.github.com/en/code-security/secret-scanning/working-with-secret-scanning-and-push-protection/working-with-push-protection-from-the-command-line)
- [Configuring global security settings](https://docs.github.com/en/code-security/how-tos/secure-at-scale/configure-organization-security/establish-complete-coverage/configure-global-settings)
- [GitHub Advanced Security billing](https://docs.github.com/en/billing/concepts/product-billing/github-advanced-security)
