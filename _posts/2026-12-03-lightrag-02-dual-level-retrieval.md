---
title: "LightRAG 개념 이해 ② — 키워드를 두 층으로 나눠 찾는 Dual-level Retrieval"
date: 2026-12-03 06:38:00 +0900
categories: [Study Notes, LightRAG]
tags: [rag, llm, ai-agent, lecture]
description: LightRAG가 질문을 받아 답을 만드는 과정을 실제 예시 질문 하나로 따라가며 정리했다. low-level·high-level 키워드, 벡터 매칭, 1-hop 이웃, 그리고 'BM25랑 뭐가 다른가'라는 질문까지.
---

[①편](/posts/lightrag-01-indexing/)에서 LightRAG가 문서를 **key-value가 붙은 지식 그래프**로 바꾸는 과정을 봤다. 이번 글은 그 그래프에 **질문을 던졌을 때 무슨 일이 일어나는지**다.

결론부터 쓰면 이렇다.

> **LLM이 질문에서 '구체적인 키워드'와 '주제 키워드'를 따로 뽑는다. 구체적인 건 점(entity)에서, 주제는 선(relation)에서 찾고, 찾은 것과 바로 옆 칸(1-hop)의 설명을 모두 모아 LLM에게 넘긴다. LLM 호출은 키워드 뽑을 때 한 번, 답할 때 한 번이다.**
{: .prompt-tip }

---

## 1. 질문에는 두 종류가 있다

LightRAG는 질문을 두 갈래로 나눠서 생각한다. 논문 3.2절에 나오는 예시를 옮기면 이렇다.

| | Specific Query (구체적인 질문) | Abstract Query (주제 질문) |
|---|---|---|
| **예** | 『오만과 편견』은 누가 썼는가? | 인공지능은 현대 교육에 어떤 영향을 주는가? |
| **찾는 대상** | 특정 점이나 선에 붙은 정확한 정보 | 어느 한 대상에 묶이지 않는 주제, 요약 |
| **맞는 검색** | **Low-level Retrieval** — 대상과 그 속성, 바로 연결된 관계 | **High-level Retrieval** — 여러 대상과 관계에 걸친 정보 |

앞의 질문은 정답이 딱 하나 있다. 뒤의 질문은 정답이 정해져 있지 않고 여러 곳의 정보를 모아야 한다.
**질문 종류가 다르면 찾아야 할 곳도 달라야 한다**는 게 LightRAG의 출발점이다.

참고로 이 질문이 구체적인지 추상적인지 사람이 규칙으로 정해 두는 게 아니다. 키워드를 뽑는 **LLM이 판단**한다.

---

## 2. Dual-level Retrieval이란

논문은 이걸 "질의 키를 자세한 수준과 추상적인 수준 둘 다에서 만든다"라고 정의한다. 풀어 쓰면 이렇다.

- **low-level keywords**

  질문 속 구체적인 단어. 예: "Precision", "Recall". → **점(entity)** 의 key와 맞춰 본다.
- **high-level keywords**

  질문이 다루는 큰 주제. 예: "Evaluation methods". → **선(relation)** 의 주제어 key와 맞춰 본다.

①편에서 점 카드의 key는 '이름', 선 카드의 key는 '주제어'라고 했다. 그 설계가 바로 여기서 쓰인다.

### 보충 — '벡터 매칭'이 뭔가

키워드와 key를 맞춰 볼 때 글자가 똑같은지를 보는 게 아니다. 둘 다 **임베딩 벡터(의미 좌표)** 로 바꿔서 **좌표가 가까운 것**을 찾는다. 그래서 "평가 지표"와 "Evaluation metrics"처럼 표현이 달라도 뜻이 가까우면 걸린다.
즉 LightRAG도 안에서는 벡터 검색을 쓴다. 차이는 **문서 조각이 아니라 그래프의 점과 선을 대상으로 찾는다**는 점이다.

### 보충 — '1-hop 이웃'이 뭔가

찾은 점에서 **선 하나로 바로 이어진 점들**이다. 친구의 친구까지 가면 2-hop이다.
LightRAG는 **딱 1-hop까지만** 가져온다. 옵션으로 늘릴 수도 없다. 처음부터 효율이 목표였기 때문이다.

<figure class="sketch">
<svg viewBox="0 0 720 230" role="img" aria-label="키워드로 찾은 점 Precision을 중심으로 선 하나로 이어진 Recall, F1 score, Accuracy가 1-hop 이웃이다. 그 너머의 점은 2-hop이라 가져오지 않는다">
  <defs>
    <marker id="lr2-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 1-hop까지만 가져온다</text>

  <circle cx="300" cy="120" r="40" class="sk-box-accent"/>
  <text x="300" y="118" text-anchor="middle" class="sk-label">Precision</text>
  <text x="300" y="134" text-anchor="middle" class="sk-sub">찾은 점</text>

  <circle cx="160" cy="60" r="30" class="sk-box"/>
  <text x="160" y="64" text-anchor="middle" class="sk-sub">Recall</text>
  <circle cx="160" cy="180" r="30" class="sk-box"/>
  <text x="160" y="184" text-anchor="middle" class="sk-sub">F1 score</text>
  <circle cx="450" cy="70" r="30" class="sk-box"/>
  <text x="450" y="74" text-anchor="middle" class="sk-sub">Accuracy</text>
  <path d="M264,104 L188,72" class="sk-line"/>
  <path d="M264,138 L188,170" class="sk-line"/>
  <path d="M338,108 L420,80" class="sk-line"/>

  <circle cx="600" cy="70" r="30" class="sk-box-muted"/>
  <text x="600" y="74" text-anchor="middle" class="sk-sub">2-hop</text>
  <path d="M480,70 L570,70" class="sk-line" stroke-dasharray="4 4"/>

  <rect x="60" y="24" width="440" height="202" rx="16" class="sk-box-muted"/>
  <text x="560" y="140" class="sk-label">1-hop 범위</text>
  <text x="560" y="160" class="sk-sub">여기까지 설명(value)을</text>
  <text x="560" y="176" class="sk-sub">모두 프롬프트에 넣는다</text>
  <text x="560" y="206" class="sk-sub">그 너머는 안 간다</text>
</svg>
<figcaption>LightRAG는 이웃을 한 칸만 본다. 그래서 빠르지만, 여러 단계를 건너야 하는 질문(multi-hop)에는 약하다.</figcaption>
</figure>

---

## 3. 실제 질문 하나 따라가기

논문 부록의 예시를 그대로 따라가 본다. 질문은 이것이다.

> "What metrics are most informative for evaluating movie recommendation systems?"
> (영화 추천 시스템을 평가할 때 가장 유용한 지표는 무엇인가?)

### 1단계 — LLM이 키워드를 두 층으로 뽑는다

- **high-level**

  `"Metrics"`, `"Movie recommendation systems"`, `"Evaluation methods"`
- **low-level**

  `"Accuracy"`, `"Precision"`, `"Recall"`, `"F1 score"`, `"User satisfaction"`, `"Diversity"`, `"Coverage"`

### 2단계 — 각자 다른 곳에서 찾는다

low-level 키워드는 점(entity) key와, high-level 키워드는 선(relation) 주제어와 벡터로 맞춰 본다.

### 3단계 — 1-hop 이웃까지 모은다

찾은 점이면 거기 연결된 선과 이웃 점을, 찾은 선이면 그 양 끝의 점을 가져온다. 각자의 value(설명)와 **원문 chunk**도 함께 붙인다.

### 4단계 — 전부 프롬프트에 넣고 답하게 한다

프롬프트에는 `Entities`(예: PERFORMANCE METRICS, PRECISION-RECALL CURVE, ACCURACY…), `Relationships`(예: MEAN SQUARE ERROR ↔ VARIANCE…), `Sources`(원문 조각)가 들어간다. LLM은 이걸 보고 MAP@K, Precision·Recall, RMSE·MSE, AUC, F-Measure, 사용자 참여 지표를 정리한 답을 내놓는다.

<figure class="sketch">
<svg viewBox="0 0 720 300" role="img" aria-label="질문이 들어오면 LLM이 low-level과 high-level 키워드를 뽑는다. low-level은 entity와, high-level은 relation과 벡터로 매칭하고 각각 1-hop 이웃을 모은다. 모은 설명과 원문 chunk를 프롬프트에 넣어 LLM이 답을 만든다">
  <defs>
    <marker id="lr2-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="lr2-a2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 질문에서 답까지 — LLM은 두 번만 부른다</text>

  <rect x="0" y="30" width="716" height="34" rx="8" class="sk-box-muted"/>
  <text x="12" y="52" class="sk-sub">질문</text>
  <text x="50" y="52" class="sk-label">영화 추천 시스템을 평가할 때 가장 유용한 지표는?</text>

  <rect x="4" y="120" width="104" height="70" rx="8" class="sk-box-accent"/>
  <text x="56" y="148" text-anchor="middle" class="sk-label">LLM ①</text>
  <text x="56" y="168" text-anchor="middle" class="sk-sub">키워드 뽑기</text>

  <rect x="136" y="88" width="156" height="58" rx="8" class="sk-box"/>
  <text x="214" y="110" text-anchor="middle" class="sk-label">low-level</text>
  <text x="214" y="130" text-anchor="middle" class="sk-sub">Accuracy, Precision…</text>
  <rect x="136" y="166" width="156" height="58" rx="8" class="sk-box"/>
  <text x="214" y="188" text-anchor="middle" class="sk-label">high-level</text>
  <text x="214" y="208" text-anchor="middle" class="sk-sub">Metrics, Evaluation…</text>
  <path d="M110,145 L130,118" class="sk-line" marker-end="url(#lr2-m2)"/>
  <path d="M110,165 L130,192" class="sk-line" marker-end="url(#lr2-m2)"/>

  <rect x="320" y="88" width="110" height="58" rx="8" class="sk-box"/>
  <text x="375" y="110" text-anchor="middle" class="sk-label">Entity</text>
  <text x="375" y="130" text-anchor="middle" class="sk-sub">이름 key</text>
  <rect x="320" y="166" width="110" height="58" rx="8" class="sk-box"/>
  <text x="375" y="188" text-anchor="middle" class="sk-label">Relation</text>
  <text x="375" y="208" text-anchor="middle" class="sk-sub">주제어 key</text>
  <path d="M294,117 L314,117" class="sk-line" marker-end="url(#lr2-m2)"/>
  <path d="M294,195 L314,195" class="sk-line" marker-end="url(#lr2-m2)"/>
  <text x="304" y="160" text-anchor="middle" class="sk-sub">벡터 매칭</text>

  <rect x="452" y="88" width="104" height="58" rx="8" class="sk-box"/>
  <text x="504" y="110" text-anchor="middle" class="sk-label">1-hop</text>
  <text x="504" y="130" text-anchor="middle" class="sk-sub">연결된 점·선</text>
  <rect x="452" y="166" width="104" height="58" rx="8" class="sk-box"/>
  <text x="504" y="188" text-anchor="middle" class="sk-label">1-hop</text>
  <text x="504" y="208" text-anchor="middle" class="sk-sub">선의 양 끝 점</text>
  <path d="M432,117 L446,117" class="sk-line" marker-end="url(#lr2-m2)"/>
  <path d="M432,195 L446,195" class="sk-line" marker-end="url(#lr2-m2)"/>

  <rect x="584" y="84" width="132" height="70" rx="8" class="sk-box-muted"/>
  <text x="650" y="108" text-anchor="middle" class="sk-label">프롬프트</text>
  <text x="650" y="126" text-anchor="middle" class="sk-sub">점·선 설명</text>
  <text x="650" y="142" text-anchor="middle" class="sk-sub">+ 원문 chunk</text>
  <path d="M558,117 L578,117" class="sk-line-accent" marker-end="url(#lr2-a2)"/>
  <path d="M558,195 L570,195 L570,140 L578,140" class="sk-line-accent" marker-end="url(#lr2-a2)"/>

  <rect x="584" y="178" width="132" height="44" rx="8" class="sk-box-accent"/>
  <text x="650" y="205" text-anchor="middle" class="sk-label">LLM ② 답변</text>
  <path d="M650,156 L650,172" class="sk-line-accent" marker-end="url(#lr2-a2)"/>

  <text x="360" y="270" text-anchor="middle" class="sk-sub">GraphRAG처럼 커뮤니티 보고서를 하나씩 읽지 않는다 — 키워드 한 번, 답 한 번</text>
</svg>
<figcaption>Dual-level Retrieval의 전부는 '키워드 두 층 → 각자 매칭 → 1-hop → 몽땅 프롬프트'다. 생각보다 단순하다.</figcaption>
</figure>

강의에서 강조한 점이 있다. **어떤 RAG든 결국 LLM에게 넘기는 건 텍스트다.** 벡터 RAG든, 지식 그래프 RAG든, 온톨로지 기반 RAG든 마찬가지다. 차이는 **그 텍스트를 어떤 기준으로 골라 오느냐**에 있다. LightRAG의 답은 "두 층의 키워드 + 1-hop"이다.

---

## 4. GraphRAG와 무엇이 다른가

| | GraphRAG | LightRAG |
|---|---|---|
| **넓은 맥락을 담는 곳** | 커뮤니티마다 LLM이 써 둔 보고서 | 선(relation)의 주제어 key와 설명 |
| **질문할 때** | 보고서를 하나씩 읽고 부분 답을 합친다 | 키워드를 벡터로 매칭. LLM 호출은 키워드 뽑기 1번 |
| **문서를 더할 때** | 커뮤니티와 보고서를 다시 만든다 | 새 그래프를 기존 그래프에 합집합 |

한 줄로 줄이면 **"커뮤니티 순회 → 키워드 매칭"** 이다. 커뮤니티를 찾고 만들 필요가 없으니 토큰을 훨씬 덜 쓴다. 이름에 'Light'가 붙은 이유다.

> GraphRAG의 커뮤니티 보고서가 하던 '넓은 질문 담당' 역할을, LightRAG는 high-level 검색이 대신한다고 보면 된다.
{: .prompt-info }

---

## 5. 강의 Q&A — "그럼 BM25 키워드 검색이랑 뭐가 달라요?"

강의 중에 나온 질문인데, 이 질문 덕분에 LightRAG가 확실히 이해됐다.

### 키워드 매칭 단계만 보면 같다

BM25는 전통적인 키워드 검색 방식이다(단어가 얼마나 자주, 얼마나 드물게 나오는지로 점수를 매긴다). LLM에게 키워드를 뽑게 한 다음 BM25로 찾으면, **키워드를 찾는 단계까지는 LightRAG와 사실상 똑같다.** BM25를 쓰든 임베딩을 쓰든 '매칭'이라는 본질은 같다.

### 다른 점은 두 가지

- **두 층으로 나눴다**

  low-level로 세세한 정보를, high-level로 전반적인 정보를 함께 가져온다. 단일 키워드 검색으로는 넓은 질문에 필요한 정보를 충분히 모으기 어렵다.
- **1-hop 이웃이 붙는다**

  찾은 대상과 **지식 그래프에서 직접 연결된 대상의 정보**까지 함께 본다.

### 그래서 생기는 치명적인 약점

뿌리가 키워드 매칭이라서, **맨 앞에서 키워드가 엉뚱한 점을 찾으면 그 뒤는 전부 소용없다.** 그래프를 아무리 잘 만들어도 첫 단추가 틀리면 끝이다. 겉으로는 지식 그래프라 화려해 보여도, 결국 앞단에서는 벡터 RAG와 비슷한 한계를 그대로 안고 있다.

---

## 6. 정리하며 — Dual-level의 장점과 약점

<figure class="sketch">
<svg viewBox="0 0 720 210" role="img" aria-label="장점은 LLM 호출이 적고 빠르며 넓은 질문도 다룬다는 것. 약점은 키워드 추출이 틀리면 끝이고, high와 low의 경계가 모호하며, 1-hop이라 multi-hop 질문에 약하다는 것">
  <text x="0" y="14" class="sk-title">③ Dual-level Retrieval 한눈에</text>
  <rect x="0" y="30" width="350" height="170" rx="10" class="sk-box-accent"/>
  <text x="16" y="56" class="sk-label">좋은 점</text>
  <text x="16" y="84" class="sk-sub">• LLM 호출이 적다 (키워드 1번 + 답 1번)</text>
  <text x="16" y="108" class="sk-sub">• 커뮤니티를 만들고 읽을 필요가 없어 가볍다</text>
  <text x="16" y="132" class="sk-sub">• 넓은 질문도 high-level로 어느 정도 커버</text>
  <text x="16" y="156" class="sk-sub">• 이웃 정보까지 함께 봐서 맥락이 붙는다</text>

  <rect x="370" y="30" width="346" height="170" rx="10" class="sk-box-muted"/>
  <text x="386" y="56" class="sk-label">약한 점</text>
  <text x="386" y="84" class="sk-sub">• 키워드 추출·매칭이 틀리면 뒤가 다 무너진다</text>
  <text x="386" y="108" class="sk-sub">• high/low 경계가 모호하다 (관점에 따라 바뀜)</text>
  <text x="386" y="132" class="sk-sub">• 1-hop뿐이라 multi-hop 추론을 못 한다</text>
  <text x="386" y="156" class="sk-sub">• 그래프 품질 = LLM 추출 품질</text>
</svg>
<figcaption>LightRAG의 성능은 'LLM이 키워드를 얼마나 명료하게 뽑느냐'에 크게 기대고 있다.</figcaption>
</figure>

### high/low 경계가 왜 문제인가

어떤 단어는 한 관점에서 보면 넓은 주제지만, 더 큰 주제들 사이에서는 구체적인 쪽일 수 있다. 그런데 LightRAG는 키워드를 **둘 중 한쪽에만** 넣는다. 한쪽으로 정해지면 따라오는 1-hop 이웃도 달라져서, **다른 쪽에 있었을 정보를 놓치는 경우**가 생긴다.

### multi-hop이 왜 필요한가

"A 회사를 세운 사람이 졸업한 학교는 어디인가?"처럼 점을 두세 번 건너야 답이 나오는 질문이 있다. 이런 질문은 경로를 따라가며 필요한 점만 골라 와야 하는데, LightRAG는 이걸 깔끔하게 포기하고 1-hop에서 멈춘다.

다음 [③편](/posts/lightrag-03-experiments-and-code/)에서는 논문의 실험 결과를 어디까지 믿을 수 있는지, 그리고 지금 오픈소스 코드에서 실제로 쓰는 **mix mode**가 왜 더 잘 되는지를 본다.

## 참고

이 글은 LightRAG 논문 리뷰 강의를 듣고, 아래 원 자료로 확인하며 정리·재구성한 것이다.

- Zirui Guo 외, *LightRAG: Simple and Fast Retrieval-Augmented Generation* — [arXiv:2410.05779](https://arxiv.org/abs/2410.05779) (3.2절 Dual-level Retrieval Paradigm, Figure 2와 부록의 예시 질문·프롬프트)
- [HKUDS/LightRAG GitHub](https://github.com/HKUDS/LightRAG) — 2026년 11월 main 브랜치(v1.5.9) 기준
- BM25 개요 — [Okapi BM25 (Wikipedia)](https://en.wikipedia.org/wiki/Okapi_BM25)
