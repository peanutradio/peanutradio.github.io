---
title: "LightRAG 개념 이해 ① — 문서를 '키가 달린 그래프'로 바꾸는 법"
date: 2026-12-02 06:38:00 +0900
categories: [Study Notes, LightRAG]
tags: [rag, llm, ai-agent, lecture]
description: LightRAG의 첫 단계인 Graph-based Text Indexing을 RAG 기초부터 차근차근 정리했다. chunk에서 entity와 relation을 뽑고, key-value를 붙이고, 같은 것을 합치는 세 단계와 새 문서를 합집합으로 더하는 방법까지.
---

LightRAG 논문 리뷰 강의를 듣고 정리한 공부 노트다. 나는 이 분야를 깊이 아는 편이 아니라서, 강의 내용 사이사이에 **처음 듣는 사람도 따라올 수 있게 기초 설명을 덧붙였다.**
그림은 강의 자료를 옮기지 않고 이해한 대로 새로 그렸다. 사실관계는 원 논문과 공식 GitHub 코드로 다시 확인했다.

결론부터 쓰면 이렇다.

> **LightRAG는 문서를 미리 "이름표(key)와 설명(value)이 붙은 지식 그래프"로 바꿔 두고, 질문이 오면 키워드로 그 이름표를 찾아 바로 옆 칸(1-hop)까지만 읽어 오는 가벼운 GraphRAG다.**
{: .prompt-tip }

이 시리즈는 세 편이다.

- **① 이번 글**

  RAG 기초 → GraphRAG의 고민 → LightRAG가 그래프를 만드는 방법(Indexing)과 새 문서 추가(Incremental Update)
- **② 다음 글**

  질문을 두 종류로 나누고, 두 수준의 키워드로 찾는 Dual-level Retrieval
- **③ 마지막 글**

  실험 결과를 어디까지 믿을 수 있는지, 그리고 오픈소스 코드의 query mode와 mix mode

---

## 영상으로 보기

이 글의 앞부분(RAG 기초)은 영상으로도 만들었다. 오픈북 시험 비유와 '의미 좌표' 그림을 4분 안에 볼 수 있다.

{% include embed/youtube.html id='fMResFV0m3o' %}

> 「LightRAG 개념 이해」 영상 시리즈는 [재생목록](https://www.youtube.com/playlist?list=PLTrQtRmfZmLY)에서 이어진다.
{: .prompt-info }

## 0. 먼저 기초부터 — RAG와 GraphRAG

### RAG는 '오픈북 시험'이다

LLM은 학습할 때 본 것만 안다. 우리 회사 문서나 어제 나온 자료는 모른다.
그래서 질문이 오면 **관련 문서를 먼저 찾아서(Retrieval) 프롬프트에 같이 넣어 주고, 그걸 보고 답하게(Generation)** 하는 방식이 RAG(Retrieval-Augmented Generation)다. 책을 펴 놓고 보는 오픈북 시험과 같다.

가장 흔한 방식은 **벡터 RAG**다.

- **문서를 잘게 자른다**

  한 조각을 chunk라고 부른다. LightRAG 실험에서는 1,200 토큰 단위로 잘랐다.
- **조각마다 '의미 좌표'를 만든다**

  이걸 임베딩(embedding) 벡터라고 한다. 뜻이 비슷한 문장은 좌표도 가까이 찍힌다.
- **질문도 좌표로 바꿔서 가장 가까운 조각 몇 개를 가져온다**

### 벡터 RAG가 약한 질문

"『오만과 편견』은 누가 썼나?" 같은 질문은 답이 들어 있는 조각 하나만 찾으면 된다. 벡터 RAG가 잘한다.
그런데 "이 문서들 전체에서 인공지능이 교육에 주는 영향은?" 같은 질문은 답이 **여러 조각에 흩어져 있다.** 가까운 조각 몇 개만 봐서는 전체 그림이 안 나온다.

<figure class="sketch">
<svg viewBox="0 0 720 300" role="img" aria-label="벡터 RAG는 질문과 가까운 조각 몇 개만 가져와서 흩어진 정보를 놓친다. 그래프 RAG는 조각에서 뽑은 개념들을 선으로 이어 두어서 연결된 정보까지 함께 가져온다">
  <defs>
    <marker id="lr1-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="lr1-a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① 벡터 RAG vs 그래프 RAG — 무엇을 가져오나</text>

  <text x="170" y="48" text-anchor="middle" class="sk-label">벡터 RAG</text>
  <rect x="20" y="64" width="300" height="200" rx="10" class="sk-box-muted"/>
  <rect x="44" y="88" width="76" height="34" rx="6" class="sk-box-accent"/>
  <text x="82" y="110" text-anchor="middle" class="sk-sub">조각 A ✓</text>
  <rect x="140" y="88" width="76" height="34" rx="6" class="sk-box"/>
  <text x="178" y="110" text-anchor="middle" class="sk-sub">조각 B</text>
  <rect x="236" y="88" width="66" height="34" rx="6" class="sk-box-accent"/>
  <text x="269" y="110" text-anchor="middle" class="sk-sub">조각 C ✓</text>
  <rect x="44" y="140" width="76" height="34" rx="6" class="sk-box"/>
  <text x="82" y="162" text-anchor="middle" class="sk-sub">조각 D</text>
  <rect x="140" y="140" width="76" height="34" rx="6" class="sk-box"/>
  <text x="178" y="162" text-anchor="middle" class="sk-sub">조각 E</text>
  <rect x="236" y="140" width="66" height="34" rx="6" class="sk-box"/>
  <text x="269" y="162" text-anchor="middle" class="sk-sub">조각 F</text>
  <text x="170" y="204" text-anchor="middle" class="sk-sub">질문과 '뜻이 가까운' 조각만 집어 온다</text>
  <text x="170" y="226" text-anchor="middle" class="sk-sub">B·D·E·F에 흩어진 관련 정보는 놓친다</text>

  <text x="530" y="48" text-anchor="middle" class="sk-label">그래프 RAG</text>
  <rect x="380" y="64" width="320" height="200" rx="10" class="sk-box-muted"/>
  <circle cx="470" cy="116" r="28" class="sk-box-accent"/>
  <text x="470" y="120" text-anchor="middle" class="sk-sub">양봉가</text>
  <circle cx="610" cy="100" r="28" class="sk-box"/>
  <text x="610" y="104" text-anchor="middle" class="sk-sub">꿀벌</text>
  <circle cx="620" cy="200" r="28" class="sk-box"/>
  <text x="620" y="204" text-anchor="middle" class="sk-sub">농업</text>
  <circle cx="460" cy="210" r="28" class="sk-box"/>
  <text x="460" y="214" text-anchor="middle" class="sk-sub">꿀</text>
  <path d="M498,112 L580,103" class="sk-line-accent" marker-end="url(#lr1-a1)"/>
  <path d="M612,130 L618,170" class="sk-line" marker-end="url(#lr1-m1)"/>
  <path d="M466,144 L462,180" class="sk-line-accent" marker-end="url(#lr1-a1)"/>
  <text x="540" y="252" text-anchor="middle" class="sk-sub">개념(점)과 관계(선)를 따라 연결된 정보까지 가져온다</text>
</svg>
<figcaption>벡터 RAG는 '비슷한 조각'을, 그래프 RAG는 '연결된 개념'을 가져온다. 넓은 질문일수록 이 차이가 커진다.</figcaption>
</figure>

### 지식 그래프 — 점과 선

그래서 나온 것이 **지식 그래프(Knowledge Graph)** 를 쓰는 RAG다. 용어 세 개만 알면 된다.

| 용어 | 뜻 | 예 |
|---|---|---|
| **entity (node, 점)** | 문서에 나오는 '대상' | 양봉가(Beekeeper), 꿀벌, 산업형 농업 |
| **relation (edge, 선)** | 두 대상 사이의 관계 | 양봉가 → 꿀벌을 관찰한다 |
| **1-hop 이웃** | 어떤 점과 선 하나로 바로 이어진 점들 | 양봉가의 1-hop 이웃 = 꿀벌, 꿀 |

### GraphRAG의 고민 — 좋은데, 비싸다

Microsoft의 **GraphRAG**는 그래프를 만든 뒤 한 단계를 더 한다. 가까운 점들을 묶어 **커뮤니티(community)** 를 만들고, 커뮤니티마다 LLM이 **요약 보고서(community report)** 를 미리 써 둔다. 넓은 질문이 오면 이 보고서들을 하나씩 읽어 부분 답을 만든 뒤 합친다.

넓은 질문에 강하지만 대가가 크다.

- **만들 때**

  커뮤니티마다 LLM이 보고서를 써야 해서 토큰이 많이 든다.
- **질문할 때**

  보고서를 하나씩 읽으며 LLM을 여러 번 부른다.
- **문서가 추가될 때**

  커뮤니티 구성이 바뀌면 관련 보고서를 다시 만들어야 한다.

LightRAG가 던진 질문은 하나다. **"커뮤니티와 보고서 없이, 토큰을 덜 쓰면서 넓은 질문에도 답할 수 없을까?"**

---

## 1. Graph-based Text Indexing — 문서를 그래프로 바꾸는 세 단계

LightRAG의 인덱싱은 이름 그대로 **텍스트를 그래프 형태의 색인(Index)으로 바꾸는 작업**이다. 논문은 이걸 식 하나로 쓴다.

```text
D̂ = (V̂, Ê) = Dedupe ∘ Prof(V, E),   V, E = ∪ Recog(Dᵢ)
```

식이 낯설어도 괜찮다. 오른쪽부터 읽으면 된다.

### ① Recog — 뽑기

chunk 하나하나(Dᵢ)를 LLM에게 보여 주고 **entity(V)와 relation(E)을 뽑게** 한다. 어떤 프롬프트로 뽑았는지는 논문 부록에 전부 공개돼 있다.
예를 들어 "양봉가는 벌의 행동을 관찰하고 벌통 상태를 살핀다"라는 조각에서 `Beekeeper`, `Bees`라는 entity와 `Beekeeper → Observe → Bees`라는 relation이 나온다.

### ② Prof — 이름표와 설명 붙이기

뽑힌 entity와 relation마다 LLM이 **key-value 한 쌍**을 쓴다. key는 '찾을 때 쓸 이름표', value는 '답할 때 쓸 설명 문단'이다. 설명은 새로 지어내는 게 아니라 원문에 있던 내용을 정리한 것이다.

### ③ Dedupe — 같은 것 합치기

여러 chunk에서 같은 대상이 따로따로 뽑힌다. "Beekeeper"와 "beekeeper"처럼 같은 것을 **하나의 점으로 합친다.**

<figure class="sketch">
<svg viewBox="0 0 720 260" role="img" aria-label="인덱싱 세 단계. 문서를 chunk로 자르고, Recog로 entity와 relation을 뽑고, Prof로 key-value를 붙이고, Dedupe로 같은 것을 합치면 검색에 쓰는 Index Graph가 된다">
  <defs>
    <marker id="lr1-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 인덱싱 = Recog + Prof + Dedupe</text>

  <rect x="4" y="44" width="120" height="60" rx="8" class="sk-box"/>
  <text x="64" y="70" text-anchor="middle" class="sk-label">chunk</text>
  <text x="64" y="90" text-anchor="middle" class="sk-sub">문서를 1,200토큰씩</text>

  <rect x="150" y="44" width="120" height="60" rx="8" class="sk-box-accent"/>
  <text x="210" y="70" text-anchor="middle" class="sk-label">Recog</text>
  <text x="210" y="90" text-anchor="middle" class="sk-sub">LLM이 뽑기</text>

  <rect x="296" y="44" width="120" height="60" rx="8" class="sk-box-accent"/>
  <text x="356" y="70" text-anchor="middle" class="sk-label">Prof</text>
  <text x="356" y="90" text-anchor="middle" class="sk-sub">LLM이 key-value</text>

  <rect x="442" y="44" width="120" height="60" rx="8" class="sk-box"/>
  <text x="502" y="70" text-anchor="middle" class="sk-label">Dedupe</text>
  <text x="502" y="90" text-anchor="middle" class="sk-sub">같은 것 합치기</text>

  <rect x="588" y="44" width="128" height="60" rx="8" class="sk-box-accent"/>
  <text x="652" y="70" text-anchor="middle" class="sk-label">Index Graph</text>
  <text x="652" y="90" text-anchor="middle" class="sk-sub">검색할 때 쓴다</text>

  <path d="M126,74 L144,74" class="sk-line" marker-end="url(#lr1-m2)"/>
  <path d="M272,74 L290,74" class="sk-line" marker-end="url(#lr1-m2)"/>
  <path d="M418,74 L436,74" class="sk-line" marker-end="url(#lr1-m2)"/>
  <path d="M564,74 L582,74" class="sk-line" marker-end="url(#lr1-m2)"/>

  <rect x="4" y="128" width="120" height="110" rx="8" class="sk-box-muted"/>
  <text x="14" y="150" class="sk-sub">"양봉가는 벌의</text>
  <text x="14" y="168" class="sk-sub">행동을 관찰하고</text>
  <text x="14" y="186" class="sk-sub">벌통 상태를</text>
  <text x="14" y="204" class="sk-sub">살핀다…"</text>

  <rect x="150" y="128" width="120" height="110" rx="8" class="sk-box-muted"/>
  <text x="160" y="150" class="sk-mono">Beekeeper</text>
  <text x="160" y="168" class="sk-mono">Bees</text>
  <text x="160" y="194" class="sk-sub">Beekeeper →</text>
  <text x="160" y="212" class="sk-sub">Observe → Bees</text>

  <rect x="296" y="128" width="120" height="110" rx="8" class="sk-box-muted"/>
  <text x="306" y="150" class="sk-sub">key:</text>
  <text x="306" y="168" class="sk-mono">"Beekeeper"</text>
  <text x="306" y="194" class="sk-sub">value: 꿀과 관련</text>
  <text x="306" y="212" class="sk-sub">제품을 만드는 사람</text>

  <rect x="442" y="128" width="120" height="110" rx="8" class="sk-box-muted"/>
  <text x="452" y="150" class="sk-mono">"Beekeeper"</text>
  <text x="452" y="168" class="sk-sub">+</text>
  <text x="452" y="186" class="sk-mono">"beekeeper"</text>
  <text x="452" y="212" class="sk-sub">→ 점 하나로</text>

  <rect x="588" y="128" width="128" height="110" rx="8" class="sk-box-muted"/>
  <text x="598" y="150" class="sk-sub">점과 선마다</text>
  <text x="598" y="168" class="sk-sub">key-value가 붙은</text>
  <text x="598" y="186" class="sk-sub">그래프</text>
</svg>
<figcaption>LLM이 일하는 단계는 Recog와 Prof 둘이다. 그래서 그래프의 품질은 결국 LLM이 얼마나 잘 뽑느냐에 달려 있다.</figcaption>
</figure>

> **도서관 색인 카드로 생각하면 쉽다.** 책(문서)을 다 읽고, 등장하는 인물·개념마다 카드(entity)를 만들고, 카드 맨 위에 이름(key)을, 아래에 요약(value)을 적고, 카드끼리 "이 사람은 저 개념과 관련 있음"이라는 실(relation)로 묶어 둔 상태다. 같은 사람 카드가 두 장 생기면 한 장으로 합친다.
{: .prompt-info }

---

## 2. Key-Value Profiling — entity와 relation은 key가 다르다

여기가 LightRAG의 핵심 아이디어다. **점(entity)과 선(relation)의 key를 다르게 만든다.**

| | Entity (점) | Relation (선) |
|---|---|---|
| **key** | 이름 하나. 예: `"Beekeeper"` | 여러 개. 연결된 두 대상을 아우르는 **주제어**. 예: `"Agriculture"` |
| **value** | 꿀과 관련 제품을 만드는 사람… | 꿀벌은 산업형 농업에서 부정적인 영향을 받는다… |
| **함께 저장** | entity 종류(PERSON 등), 원문 chunk ID | 출발점·도착점(Honey Bee → Industrial agriculture), 원문 chunk ID |
| **검색에서 쓰임** | **구체적인** 키워드와 매칭 | **주제** 키워드와 매칭 |

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="Beekeeper 점의 카드에는 이름 key와 설명 value, 종류, 원문 위치가 적혀 있다. 꿀벌과 산업형 농업을 잇는 선의 카드에는 Agriculture 같은 주제어 key와 관계 설명이 적혀 있다">
  <defs>
    <marker id="lr1-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ 점 카드와 선 카드</text>

  <circle cx="90" cy="70" r="34" class="sk-box-accent"/>
  <text x="90" y="74" text-anchor="middle" class="sk-sub">Beekeeper</text>
  <rect x="10" y="118" width="250" height="118" rx="8" class="sk-box"/>
  <text x="22" y="140" class="sk-label">점(entity) 카드</text>
  <text x="22" y="162" class="sk-sub">key  </text><text x="60" y="162" class="sk-mono">"Beekeeper"</text>
  <text x="22" y="182" class="sk-sub">value  꿀과 관련 제품을 만드는 사람…</text>
  <text x="22" y="202" class="sk-sub">type  PERSON</text>
  <text x="22" y="222" class="sk-sub">source  chunk-12</text>
  <path d="M90,104 L90,114" class="sk-line" marker-end="url(#lr1-m3)"/>

  <circle cx="400" cy="70" r="30" class="sk-box"/>
  <text x="400" y="74" text-anchor="middle" class="sk-sub">Honey Bee</text>
  <circle cx="640" cy="70" r="30" class="sk-box"/>
  <text x="640" y="68" text-anchor="middle" class="sk-sub">Industrial</text>
  <text x="640" y="82" text-anchor="middle" class="sk-sub">agriculture</text>
  <path d="M432,70 L606,70" class="sk-line-accent" marker-end="url(#lr1-m3)"/>
  <text x="520" y="62" text-anchor="middle" class="sk-sub">영향을 받는다</text>
  <rect x="330" y="118" width="380" height="118" rx="8" class="sk-box"/>
  <text x="342" y="140" class="sk-label">선(relation) 카드</text>
  <text x="342" y="162" class="sk-sub">key  </text><text x="380" y="162" class="sk-mono">"Agriculture", "Environmental impact"…</text>
  <text x="342" y="182" class="sk-sub">value  꿀벌은 산업형 농업에서 부정적인 영향을 받는다…</text>
  <text x="342" y="202" class="sk-sub">from → to  Honey Bee → Industrial agriculture</text>
  <text x="342" y="222" class="sk-sub">source  chunk-12, chunk-31</text>
  <path d="M520,80 L520,114" class="sk-line" marker-end="url(#lr1-m3)"/>
</svg>
<figcaption>점 카드는 "그게 뭐냐"에, 선 카드는 "그게 어떤 주제와 엮이냐"에 답한다. 이 차이가 다음 글의 Dual-level Retrieval로 이어진다.</figcaption>
</figure>

왜 이렇게 나눴을까. 점 하나는 **구체적인 대상**이라 "Precision" 같은 좁은 질문에 맞다. 반면 선에는 두 대상을 아우르는 **주제**가 붙어 있어서 "평가 방법 전반" 같은 넓은 질문에 맞다.
GraphRAG가 커뮤니티 보고서로 하던 '넓은 맥락' 역할을, LightRAG는 **선 카드의 주제어 key**에 맡긴 셈이다.

그리고 key-value가 붙은 결과는 그대로 지식 그래프에 옮기면 된다. 점과 선이 이미 정해져 있으니 따로 변환할 것이 없다.

---

## 3. Dedupe는 생각보다 단순하다

강의에서 인상 깊었던 부분이다. 논문의 Dedupe는 **꽤 무식하게** 합친다. 대소문자나 특수 문자 정도를 정리한 뒤 이름이 같으면 같은 것으로 본다.
그래서 **표기가 다른 같은 대상은 서로 다른 점으로 남는다.** 예를 들어 "MS"와 "Microsoft"는 합쳐지지 않는다. 특수 문자에 의미가 있는 경우에도 지워질 수 있다.

> 이름은 다르지만 같은 대상을 찾아 합치는 작업을 **Entity Resolution**이라고 한다. 지식 그래프 품질을 좌우하는 큰 요소인데, 논문 방식의 LightRAG는 이 부분이 약하다. 지금 코드는 필요하면 LLM으로 합치는 기능도 지원한다.
{: .prompt-warning }

---

## 4. Incremental Update — 새 문서는 '합집합'으로 끝

GraphRAG가 어려워하는 부분이 문서 추가다. 새 문서가 들어오면 커뮤니티가 바뀌고, 바뀐 커뮤니티의 보고서를 다시 써야 한다.

LightRAG는 이걸 정말 단순하게 푼다.

### 새 문서도 똑같은 절차로

새 문서 D′에 같은 인덱싱(Recog → Prof → Dedupe)을 돌려서 **작은 새 그래프(V̂′, Ê′)** 를 만든다.

### 기존 그래프와 합친다

기존 그래프와 **합집합(V̂ ∪ V̂′, Ê ∪ Ê′)** 을 한다. 겹치는 점은 하나로 합쳐지고, 없던 점과 선은 새로 붙는다. 끝이다.

<figure class="sketch">
<svg viewBox="0 0 720 260" role="img" aria-label="문서가 추가될 때 GraphRAG는 커뮤니티를 다시 나누고 보고서를 다시 쓴다. LightRAG는 새 문서로 작은 그래프를 만들어 기존 그래프에 합집합으로 붙이기만 한다">
  <defs>
    <marker id="lr1-m4" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="lr1-a4" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">④ 새 문서가 들어오면</text>

  <text x="0" y="52" class="sk-label">GraphRAG</text>
  <rect x="100" y="34" width="110" height="40" rx="8" class="sk-box"/>
  <text x="155" y="59" text-anchor="middle" class="sk-sub">새 문서 D′</text>
  <rect x="236" y="34" width="140" height="40" rx="8" class="sk-box-muted"/>
  <text x="306" y="59" text-anchor="middle" class="sk-sub">커뮤니티 다시 나누기</text>
  <rect x="402" y="34" width="150" height="40" rx="8" class="sk-box-muted"/>
  <text x="477" y="59" text-anchor="middle" class="sk-sub">바뀐 보고서 다시 쓰기</text>
  <rect x="578" y="34" width="138" height="40" rx="8" class="sk-box-muted"/>
  <text x="647" y="59" text-anchor="middle" class="sk-sub">LLM 호출 많음 · 느림</text>
  <path d="M212,54 L230,54" class="sk-line" marker-end="url(#lr1-m4)"/>
  <path d="M378,54 L396,54" class="sk-line" marker-end="url(#lr1-m4)"/>
  <path d="M554,54 L572,54" class="sk-line" marker-end="url(#lr1-m4)"/>

  <text x="0" y="132" class="sk-label">LightRAG</text>
  <rect x="100" y="112" width="110" height="40" rx="8" class="sk-box"/>
  <text x="155" y="137" text-anchor="middle" class="sk-sub">새 문서 D′</text>
  <rect x="236" y="112" width="140" height="40" rx="8" class="sk-box-accent"/>
  <text x="306" y="130" text-anchor="middle" class="sk-sub">같은 인덱싱</text>
  <text x="306" y="145" text-anchor="middle" class="sk-sub">Recog·Prof·Dedupe</text>
  <rect x="402" y="112" width="150" height="40" rx="8" class="sk-box"/>
  <text x="477" y="137" text-anchor="middle" class="sk-sub">작은 새 그래프</text>
  <path d="M212,132 L230,132" class="sk-line-accent" marker-end="url(#lr1-a4)"/>
  <path d="M378,132 L396,132" class="sk-line-accent" marker-end="url(#lr1-a4)"/>

  <circle cx="586" cy="206" r="46" class="sk-box-muted"/>
  <text x="572" y="210" text-anchor="middle" class="sk-sub">기존 그래프</text>
  <circle cx="666" cy="206" r="36" class="sk-box-accent"/>
  <text x="672" y="210" text-anchor="middle" class="sk-sub">새 그래프</text>
  <path d="M554,132 L666,132 L666,164" class="sk-line-accent" marker-end="url(#lr1-a4)"/>
  <text x="430" y="210" text-anchor="middle" class="sk-label">합집합 ∪ 하면 끝</text>
  <text x="430" y="230" text-anchor="middle" class="sk-sub">겹치는 점은 하나로, 없던 점·선은 새로 붙는다</text>
</svg>
<figcaption>LightRAG는 '다시 계산할 요약'이 없기 때문에 문서를 더해도 기존 그래프를 건드릴 일이 거의 없다.</figcaption>
</figure>

다시 정리해야 할 커뮤니티 요약이 애초에 없으니 가능한 방법이다. 이 단순함이 이름에 'Light'가 붙은 이유 중 하나다.

다만 강의에서도 짚었듯 **LightRAG가 GraphRAG보다 성능이 극적으로 좋은 건 아니다.** 어떤 항목은 오히려 떨어진다. LightRAG의 메시지는 "GraphRAG만큼 무겁게 하지 않아도 꽤 된다"에 가깝다. 결과는 ③편에서 숫자로 본다.

---

## 한 장 요약

| 질문 | 답 |
|---|---|
| LightRAG가 푼 문제 | GraphRAG의 비싼 커뮤니티 보고서 없이 넓은 질문에 답하기 |
| 인덱싱 세 단계 | Recog(뽑기) → Prof(key-value 붙이기) → Dedupe(같은 것 합치기) |
| 점(entity) key | 이름 하나 → 구체적인 질문용 |
| 선(relation) key | 주제어 여러 개 → 넓은 질문용 |
| 새 문서 추가 | 같은 절차로 작은 그래프 → 기존 그래프와 합집합 |
| 약점 | 그래프 품질이 LLM 추출 품질에 그대로 달려 있음, Dedupe가 단순함 |

다음 글에서는 이렇게 만든 그래프에서 **질문을 받아 실제로 무엇을 찾아오는지**(Dual-level Retrieval)를 따라가 본다.

## 참고

이 글은 LightRAG 논문 리뷰 강의를 듣고, 아래 원 자료로 확인하며 정리·재구성한 것이다.

- Zirui Guo, Lianghao Xia, Yanhua Yu, Tu Ao, Chao Huang, *LightRAG: Simple and Fast Retrieval-Augmented Generation* — [arXiv:2410.05779](https://arxiv.org/abs/2410.05779) (식 (1)·(2), 3.1절 Graph-based Text Indexing, 부록 프롬프트)
- [HKUDS/LightRAG GitHub](https://github.com/HKUDS/LightRAG) — 2026년 11월 main 브랜치(v1.5.9) 기준
- Microsoft GraphRAG — [microsoft/graphrag GitHub](https://github.com/microsoft/graphrag)
