---
title: "Azure Speech 빠른 전사 설정 — 일반·LLM 모드 고르는 법"
date: 2026-12-08 06:53:00 +0900
categories: [Azure AI]
tags: [azure, llm, automation]
description: Azure Speech fast transcription API의 호출 순서와, 기본 모드·LLM Speech(enhanced) 모드를 고르는 기준, 자주 막히는 지점을 문서 기준으로 정리했다.
---

> 이 글은 Microsoft Learn의 fast transcription 문서와 LLM Speech 문서(둘 다 2026-11-30 갱신)를 읽고 정리한 것이다. 직접 실행한 기록이 아니라 문서 기준 순서이며, 메뉴·값은 문서에서 확인된 것만 썼다.
{: .prompt-info }

## 결론 3줄

- 녹음 파일을 바로 텍스트로 바꾸려면 fast transcription 한 엔드포인트로 충분하고, LLM Speech는 별도 API가 아니라 같은 엔드포인트의 `enhancedMode` 옵션이다.
- 기본 모드는 리전이 넓고(21개), LLM Speech는 100개 이상 언어를 자동 감지하고 번역·프롬프트가 되지만 리전이 7개뿐이다.
- 가장 흔한 실패는 리전·키 불일치와 `definition` 따옴표 형식이다. 호출 전에 이 둘부터 점검한다.

## 단계별 순서 (문서 기준)

### 1. 리소스와 리전 확인

Azure Speech 리소스가 fast transcription이 제공되는 리전에 있어야 한다. 문서의 리전 표 기준으로 fast transcription은 koreacentral, japaneast, eastus 등 21개 리전, LLM Speech의 transcribe·translate는 centralindia, eastus, northeurope, southeastasia, westeurope, westus, westus2 7개 리전이다. 한국 중부(koreacentral)는 기본 모드에는 있지만 LLM Speech 목록에는 없다. 키는 리전에 묶여 있어 다른 리전 엔드포인트에 쓰면 인증 오류가 난다고 문서가 밝힌다.

### 2. 오디오 조건 확인

길이 5시간 미만, 크기 500MB 미만이고, WAV·MP3·OPUS/OGG·FLAC·WMA·AAC·AMR·WebM·SPEEX 등 배치 전사가 지원하는 형식이어야 한다. 긴 파일은 직접 업로드보다 공개 URL 방식이 권장된다.

### 3. 인증 방식 고르기

헤더에 `Ocp-Apim-Subscription-Key`를 쓰는 키 방식이 기본 예제이고, Microsoft Entra ID를 쓸 때는 키 헤더 대신 `Authorization: Bearer <토큰>`을 쓴다. 문서는 키 없는 인증으로 Entra ID를 권장한다.

### 4. 기본 모드 호출

엔드포인트는 다음과 같고 multipart/form-data POST다.

```
https://<리소스이름>.cognitiveservices.azure.com/speechtotext/transcriptions:transcribe?api-version=2025-10-15
```

문서 예제의 구조는 `audio=@"파일"` 파트와 `definition` 파트(`"locales":["en-US"]` 등)다. `locales`는 선택이지만 권장되고, 생략하면 최신 다국어 모델이 언어를 식별한다. 화자 분리는 `"diarization": {"maxSpeakers": 2, "enabled": true}`, 용어 힌트는 `"phraseList": {"phrases": [...]}`(api-version 2025-10-15 필요), 욕설 처리는 `profanityFilterMode`(None·Masked·Removed·Tags, 기본 Masked)다.

### 5. LLM Speech(enhanced) 호출

같은 엔드포인트에 `definition`으로 아래를 넣는다.

```
"enhancedMode": { "enabled": true, "task": "transcribe" }
```

번역은 `"task": "translate"`에 `"targetLanguage": "ko"`처럼 대상 언어를 반드시 지정한다. 출력 형식을 바꾸는 프롬프트는 `"prompt": ["..."]`로 넣으며, 문서는 프롬프트가 출력 형식 용도로만 권장되고 최대 20,000자이며 영어 작성을 권장한다고 한다.

### 6. 응답 확인과 재시도 정책

응답에는 `durationMilliseconds`, `combinedPhrases`, `phrases`(각 `text`·`words`·`locale`·`confidence`, 화자 분리 시 `speaker`)가 들어 있다. 재시도는 429·500·502·503·504에서만 지수 백오프(2·4·8·16·32초, 최대 5회)로 하고, 400·401·422 같은 4xx는 재시도하지 않는 것이 문서 가이드다.

## 모드 고르는 표

<figure class="sketch">
<svg viewBox="0 0 720 220" role="img" aria-label="전사 모드 선택 흐름">
  <defs>
    <marker id="sp-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 같은 엔드포인트, 옵션으로 갈린다</text>
  <rect x="8" y="80" width="170" height="56" rx="8" class="sk-box"/>
  <text x="93" y="104" text-anchor="middle" class="sk-label">오디오 + definition</text>
  <text x="93" y="122" text-anchor="middle" class="sk-sub">transcriptions:transcribe</text>
  <path d="M180,100 L260,60" class="sk-line" marker-end="url(#sp-m1)"/>
  <path d="M180,116 L260,156" class="sk-line-accent" marker-end="url(#sp-m1)"/>
  <rect x="262" y="34" width="210" height="54" rx="8" class="sk-box"/>
  <text x="367" y="58" text-anchor="middle" class="sk-label">기본 모드</text>
  <text x="367" y="76" text-anchor="middle" class="sk-sub">21개 리전 · 15개 다국어 로케일</text>
  <rect x="262" y="130" width="210" height="54" rx="8" class="sk-box-accent"/>
  <text x="367" y="154" text-anchor="middle" class="sk-label">enhancedMode (LLM Speech)</text>
  <text x="367" y="172" text-anchor="middle" class="sk-sub">100+ 언어 · 번역 · 프롬프트 · 7개 리전</text>
  <rect x="520" y="80" width="190" height="56" rx="8" class="sk-box-muted"/>
  <text x="615" y="104" text-anchor="middle" class="sk-label">JSON 결과</text>
  <text x="615" y="122" text-anchor="middle" class="sk-sub">phrases · speaker</text>
  <path d="M474,62 L518,100" class="sk-line" marker-end="url(#sp-m1)"/>
  <path d="M474,158 L518,118" class="sk-line-accent" marker-end="url(#sp-m1)"/>
</svg>
<figcaption>모드를 바꾸는 것은 URL이 아니라 definition 안의 한 옵션이다.</figcaption>
</figure>

| 기준 | 기본 모드 | LLM Speech (enhanced) |
|---|---|---|
| 사용 리전 | 21개(koreacentral 포함) | 7개(koreacentral 없음) |
| 언어 | `locales` 지정 또는 다국어 모델(문서 목록 15개 로케일, ko-KR 포함) | 100개 이상, `locales` 생략 시 자동 감지 |
| 번역 | 미지원 | 지원(`targetLanguage` 필수) |
| 사용자 프롬프트 | 미지원 | 출력 형식용으로 지원 |
| 신뢰도(confidence) | 반환 | 항상 0 |
| 단어별 시간 | 반환 | translate 작업에서는 미지원 |
| 선택 기준 | 데이터 상주 리전이 한국·일본, 단순 전사 | 다국어 혼합 녹음, 번역, 출력 형식 통제 |

문서에는 가격이 없으므로 비용 비교는 Azure 가격 페이지에서 따로 확인해야 한다.

## 자주 막히는 지점

### 1. 키와 엔드포인트의 리전이 다르다

키는 리전에 묶여 있어 다른 리전 엔드포인트로 호출하면 인증 오류가 난다. 리소스 이름과 리전을 만든 곳 그대로 확인한다. LLM Speech를 쓰려는데 리소스가 koreacentral이면 목록에 없는 리전이므로, 지원 리전에 새 리소스를 만들어야 할 수 있다.

### 2. `definition`의 따옴표 형식이 문서마다 다르다

fast transcription 문서의 예제는 JSON을 따옴표로 감싼 문자열이고, LLM Speech 문서 예제는 따옴표 없는 JSON 객체다. 셸에서 curl로 호출할 때 따옴표 이스케이프 때문에 400 오류가 나기 쉽다. 파일로 저장한 JSON을 `--form 'definition=<def.json'`처럼 넘기는 방식은 문서에 없으므로, 문서에 있는 형식 그대로 시작해서 하나씩 바꾸는 것이 안전하다.

### 3. 화자 분리와 채널 옵션을 같이 쓴다

문서상 화자 분리를 켠 스테레오에서는 `channels: [0,1]`이 허용되지 않고, Python 기준으로 화자 분리는 단일 채널(mono) 오디오에서만 지원된다고 한다. 두 사람이 좌우 채널로 나뉜 녹음이면 화자 분리 대신 채널별 전사를 쓰는지 먼저 정한다.

### 4. 번역에서 기대한 필드가 비어 있다

translate 작업에서는 단어별 시간이 지원되지 않고, 화자 분리도 지원되지 않아 `speaker1`만 반환된다. 자막 싱크나 화자별 회의록을 만들 계획이라면 transcribe로 먼저 받고 번역은 별도 단계로 나누는 구조를 검토한다.

### 5. 혼합 언어 녹음을 단일 로케일로 처리한다

문서에 따르면 언어 식별은 파일당 주 언어 하나를 찾도록 설계돼 있다. 한 파일에 한국어와 영어가 섞이면 다국어 모델(로케일 생략)이나 LLM Speech를 쓰고, 문서 설명상 출력은 해당 언어의 대표 로케일(예: 영국 영어도 en-US)로 표기될 수 있다는 점을 후처리에서 고려한다.

### 6. 재시도 로직이 4xx까지 돌린다

400·401·422를 재시도하면 같은 실패를 반복하며 시간만 쓴다. 429와 5xx만 백오프로 재시도하도록 분리한다.

## 도입 전 점검표

- 리소스 리전이 선택한 모드의 지원 리전에 있는가
- 오디오가 5시간 미만·500MB 미만인가, 긴 파일은 URL 업로드로 바꿨는가
- 키 대신 Entra ID를 쓸 수 있는가
- 신뢰도 점수나 단어별 시간에 의존하는 후처리가 있는가(LLM Speech에서는 제약)
- 가격은 가격 페이지에서 확인했는가

## 참고

- Microsoft Learn, Use the fast transcription API: https://learn.microsoft.com/en-us/azure/ai-services/speech-service/fast-transcription-create
- Microsoft Learn, Azure LLM Speech: https://learn.microsoft.com/en-us/azure/ai-services/speech-service/llm-speech
- Microsoft Learn, Speech service supported regions: https://learn.microsoft.com/en-us/azure/ai-services/speech-service/regions?tabs=llmspeech
- 함께 보면 좋은 글: [Foundry 모델 배포 유형 고르는 법](/posts/foundry-deployment-types-selection-guide/)
