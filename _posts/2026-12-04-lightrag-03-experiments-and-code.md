---
title: "LightRAG 개념 이해 ③ — 실험은 어디까지 믿을까, 그리고 코드의 mix mode"
date: 2026-12-04 06:38:00 +0900
categories: [Study Notes, LightRAG]
tags: [rag, llm, ai-agent, lecture]
description: LightRAG 논문의 실험 설계와 win rate 결과, 평가 방식의 한계를 정리하고, 지금 오픈소스 코드가 실제로 쓰는 query mode와 기본값인 mix mode가 왜 더 잘 되는지 살펴봤다.
---

[①편](/posts/lightrag-01-indexing/)은 그래프를 만드는 법, [②편](/posts/lightrag-02-dual-level-retrieval/)은 그 그래프에서 찾는 법이었다. 마지막 글은 두 가지다. **논문의 실험 결과를 어떻게 읽어야 하는지**, 그리고 **지금 공개된 코드는 논문과 무엇이 다른지**.

결론부터 쓰면 이렇다.

> **논문 숫자는 "정답 대비 정확도"가 아니라 "LLM 심판이 두 답 중 LightRAG 쪽을 고른 비율"이다. 비용·속도 이점은 확실하지만 품질 우위는 조심해서 읽어야 한다. 그리고 실제로 쓸 때는 논문 방식(local/global/hybrid)이 아니라 벡터 검색까지 섞은 mix mode가 기본값이고, 성능도 그쪽이 낫다.**
{: .prompt-tip }

---

## 1. 실험 설계

| 데이터셋 | 문서 수 | 토큰 수 |
|---|---|---|
| Agriculture | 12 | 2,017,886 |
| CS | 10 | 2,306,535 |
| Legal | 94 | 5,081,069 |
| Mix | 61 | 619,009 |

- **질문**

  데이터셋마다 125개. 사람이 만든 게 아니라 **LLM이 '가상 사용자 5명 × 과제 5개 × 질문 5개'로 생성**했다.
- **비교 대상(baseline)**

  NaiveRAG, RQ-RAG, HyDE, GraphRAG
- **모델**

  추출·답변·채점 모두 GPT-4o-mini
- **설정**

  chunk 1,200 토큰, gleaning 1회(놓친 것을 한 번 더 뽑게 하는 재추출)

### 보충 — 비교 대상들

- **NaiveRAG**

  ①편에서 본 기본 벡터 RAG. 조각을 잘라 비슷한 것을 찾는다.
- **RQ-RAG**

  질문을 LLM이 다듬거나 쪼갠 뒤(Refine Query) 검색하는, 당시 유행하던 개량형 RAG.
- **HyDE**

  질문으로 바로 찾지 않고, **LLM이 먼저 '가상의 답'을 써 본 뒤 그 답과 비슷한 문서를 찾는다.** 질문과 답은 문장 모양이 달라서(예: "이순신 장군이 돌아가신 해는?"과 "1598년 노량해전에서…") 질문으로 찾으면 정답 문장이 잘 안 걸리기 때문이다.
- **GraphRAG**

  Microsoft의 커뮤니티 보고서 방식.

---

## 2. 평가 방식 — 정답이 아니라 '둘 중 뭐가 낫나'

<figure class="sketch">
<svg viewBox="0 0 720 250" role="img" aria-label="질문 125개를 LightRAG와 비교 대상에 각각 넣어 답변 A와 B를 만든다. 심판 LLM이 두 답을 직접 비교해 포괄성, 다양성, 이해 도움, 종합 네 기준에서 승자를 고른다. win rate는 LightRAG가 이긴 비율이다">
  <defs>
    <marker id="lr3-m1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">① A/B 테스트처럼 채점한다</text>

  <rect x="4" y="96" width="96" height="56" rx="8" class="sk-box"/>
  <text x="52" y="120" text-anchor="middle" class="sk-label">질문</text>
  <text x="52" y="138" text-anchor="middle" class="sk-sub">125개</text>

  <rect x="130" y="50" width="150" height="48" rx="8" class="sk-box-accent"/>
  <text x="205" y="79" text-anchor="middle" class="sk-label">LightRAG</text>
  <rect x="130" y="150" width="150" height="48" rx="8" class="sk-box"/>
  <text x="205" y="172" text-anchor="middle" class="sk-label">Baseline</text>
  <text x="205" y="189" text-anchor="middle" class="sk-sub">Naive·RQ·HyDE·Graph</text>
  <path d="M102,116 L124,80" class="sk-line" marker-end="url(#lr3-m1)"/>
  <path d="M102,134 L124,168" class="sk-line" marker-end="url(#lr3-m1)"/>

  <rect x="306" y="54" width="80" height="40" rx="8" class="sk-box"/>
  <text x="346" y="79" text-anchor="middle" class="sk-sub">답변 A</text>
  <rect x="306" y="154" width="80" height="40" rx="8" class="sk-box"/>
  <text x="346" y="179" text-anchor="middle" class="sk-sub">답변 B</text>
  <path d="M282,74 L300,74" class="sk-line" marker-end="url(#lr3-m1)"/>
  <path d="M282,174 L300,174" class="sk-line" marker-end="url(#lr3-m1)"/>
  <path d="M388,74 L420,110" class="sk-line" marker-end="url(#lr3-m1)"/>
  <path d="M388,174 L420,138" class="sk-line" marker-end="url(#lr3-m1)"/>

  <rect x="426" y="30" width="290" height="200" rx="10" class="sk-box-muted"/>
  <text x="571" y="54" text-anchor="middle" class="sk-label">심판 LLM (GPT-4o-mini)</text>
  <text x="442" y="84" class="sk-label">Comprehensiveness</text>
  <text x="616" y="84" class="sk-sub">빠짐없이 다뤘나</text>
  <text x="442" y="112" class="sk-label">Diversity</text>
  <text x="616" y="112" class="sk-sub">관점이 다양한가</text>
  <text x="442" y="140" class="sk-label">Empowerment</text>
  <text x="616" y="140" class="sk-sub">이해·판단에 도움</text>
  <text x="442" y="168" class="sk-label">Overall</text>
  <text x="616" y="168" class="sk-sub">셋을 종합한 승자</text>
  <text x="571" y="208" text-anchor="middle" class="sk-sub">win rate = 125개 중 이쪽을 고른 비율</text>
</svg>
<figcaption>win rate는 정답과 비교한 정확도가 아니다. '심판 LLM의 선호'다.</figcaption>
</figure>

### 결과 — chunk 방식에는 크게, GraphRAG에는 근소하게

논문 Table 1의 **Overall** 항목만 뽑으면 이렇다(LightRAG 승률).

| 상대 | Agriculture | CS | Legal | Mix |
|---|---|---|---|---|
| NaiveRAG | 67.6% | 61.2% | 84.8% | 60.0% |
| HyDE | 75.2% | 58.4% | 73.6% | 57.6% |
| GraphRAG | 54.8% | 52.0% | 52.8% | **49.6%** |

NaiveRAG·RQ-RAG·HyDE 같은 chunk 기반 방식에는 모든 데이터셋에서 크게 이긴다. 특히 문서가 가장 큰 Legal에서 차이가 크다.
그런데 **GraphRAG와는 거의 반반**이다. Mix 데이터셋에서는 오히려 GraphRAG가 이겼다(Overall 50.4% 대 49.6%).

### Ablation — 하나씩 빼 보면

Ablation(절제 실험)은 구성 요소를 하나씩 빼서 성능이 얼마나 떨어지는지 보는 실험이다. 중요한 부품일수록 뺐을 때 크게 떨어진다. NaiveRAG 대비 Overall 승률로 보면 이렇다(논문의 Ablation 표).

| 버전 | Agriculture | Legal |
|---|---|---|
| LightRAG 전체 | 67.6% | 84.8% |
| high-level 검색 뺌 (-High) | 64.8% | 78.0% |
| low-level 검색 뺌 (-Low) | 65.2% | 81.2% |
| 원문 chunk 안 씀 (-Origin) | **74.4%** | 84.4% |

하나씩 뺐을 때 떨어지는 폭이 크지 않다. 더 재미있는 건 **원문 chunk를 빼도 거의 안 떨어지고, Agriculture에선 오히려 올랐다**는 점이다. 그러면 성능이 정확히 어디서 나오는지 더 따져 봐야 한다.

### 비용과 속도는 확실히 이긴다

여기는 논란이 적다. GraphRAG는 질문 하나에 커뮤니티 보고서를 여러 번 읽느라 LLM을 계속 부르지만, LightRAG는 키워드 추출 한 번이면 된다. 문서를 추가할 때도 커뮤니티를 다시 만들지 않으니 훨씬 빠르고, 저장 공간도 적다(논문의 비용 분석).

다만 강의에서 직접 두 구현체를 돌려 본 경험담도 나왔다. **LightRAG의 질의 응답이 기대만큼 빠르지는 않다**는 것이다. 질문 처리 시간 차이가 저장 공간 차이만큼 극적이지는 않다고 한다.

---

## 3. 평가의 한계 — 이 숫자를 조심해서 읽어야 하는 이유

### 정답(ground truth)이 없다

win rate는 정확도가 아니라 **심판 LLM이 둘 중 어느 쪽을 더 마음에 들어 했는지**다. 심지어 둘 중 하나를 반드시 골라야 하는 구조라, 둘 다 비슷하게 좋거나 나빠도 승패가 갈린다.

### 질문을 LLM이 만들었고, 전부 '요약형' 질문이다

문서 전체를 아우르는 질문만 있어서, "누가 썼나?" 같은 **단순한 사실 질문에서의 성능은 알 수 없다.**

### 답변과 채점에 같은 모델을 썼다

답도 GPT-4o-mini가, 채점도 GPT-4o-mini가 했다. 요즘은 이렇게 하지 않는다.

> **LLM-as-a-Judge 보충.** LLM을 심판으로 쓸 때는 **답을 만든 모델과 다른 회사의 모델로 채점**하는 게 일종의 불문율이다. 모델이 자기와 비슷한 스타일의 답을 더 좋아하는 경향(self-preference)이 있기 때문이다. 예를 들어 GPT로 답을 만들었다면 Gemini나 Claude로 채점한다. 또 세 기준(포괄성·다양성·이해 도움)은 모두 **길고 넓은 답변에 유리**하다.
{: .prompt-warning }

사람 없이 바로 성능 지표가 나온다는 건 장점이지만, 같은 이유로 단점이기도 하다.

---

## 4. 방법 자체의 한계

<figure class="sketch">
<svg viewBox="0 0 720 220" role="img" aria-label="chunk에서 LLM 추출, Index Graph, Retrieval, 답변으로 이어지는 흐름. 추출이 틀리면 Index가 틀리고, Dedupe는 같은 이름만 합치며, 이웃은 1-hop까지라 각 단계의 한계가 다음 단계로 누적된다">
  <defs>
    <marker id="lr3-m2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">② 앞 단계의 실수는 뒤로 그대로 흘러간다</text>

  <rect x="0" y="40" width="110" height="52" rx="8" class="sk-box"/>
  <text x="55" y="71" text-anchor="middle" class="sk-label">chunk</text>
  <rect x="140" y="40" width="130" height="52" rx="8" class="sk-box-accent"/>
  <text x="205" y="63" text-anchor="middle" class="sk-label">LLM 추출</text>
  <text x="205" y="81" text-anchor="middle" class="sk-sub">chunk 수만큼 호출</text>
  <rect x="300" y="40" width="130" height="52" rx="8" class="sk-box"/>
  <text x="365" y="63" text-anchor="middle" class="sk-label">Index Graph</text>
  <text x="365" y="81" text-anchor="middle" class="sk-sub">추출 결과 그대로</text>
  <rect x="460" y="40" width="130" height="52" rx="8" class="sk-box"/>
  <text x="525" y="63" text-anchor="middle" class="sk-label">Retrieval</text>
  <text x="525" y="81" text-anchor="middle" class="sk-sub">key 매칭 · 1-hop</text>
  <rect x="620" y="40" width="96" height="52" rx="8" class="sk-box"/>
  <text x="668" y="71" text-anchor="middle" class="sk-label">답변</text>
  <path d="M112,66 L134,66" class="sk-line" marker-end="url(#lr3-m2)"/>
  <path d="M272,66 L294,66" class="sk-line" marker-end="url(#lr3-m2)"/>
  <path d="M432,66 L454,66" class="sk-line" marker-end="url(#lr3-m2)"/>
  <path d="M592,66 L614,66" class="sk-line" marker-end="url(#lr3-m2)"/>

  <rect x="140" y="112" width="130" height="92" rx="8" class="sk-box-muted"/>
  <text x="150" y="134" class="sk-sub">추출이 틀리면</text>
  <text x="150" y="152" class="sk-sub">Index도 틀린다</text>
  <text x="150" y="176" class="sk-sub">추출 품질을 따로</text>
  <text x="150" y="194" class="sk-sub">평가하지 않음</text>
  <rect x="300" y="112" width="130" height="92" rx="8" class="sk-box-muted"/>
  <text x="310" y="134" class="sk-sub">Dedupe는 같은</text>
  <text x="310" y="152" class="sk-sub">이름만 합친다</text>
  <text x="310" y="176" class="sk-sub">"MS"와 "Microsoft"는</text>
  <text x="310" y="194" class="sk-sub">다른 점으로 남음</text>
  <rect x="460" y="112" width="130" height="92" rx="8" class="sk-box-muted"/>
  <text x="470" y="134" class="sk-sub">이웃은 1-hop까지</text>
  <text x="470" y="158" class="sk-sub">multi-hop 질문은</text>
  <text x="470" y="176" class="sk-sub">실험하지 않음</text>
</svg>
<figcaption>Index의 품질이 LLM 추출 품질에 달려 있다. LightRAG만의 문제가 아니라 그래프 기반 RAG 전체의 숙제다.</figcaption>
</figure>

논문이 스스로 밝힌 한계(7절)는 **멀티모달 데이터와 시간 정보를 다루지 못한다**는 것이다. 강의에서는 그보다 위 그림의 문제들이 더 크다고 봤다. 실제로 LightRAG의 추출 방식을 그대로 쓰면 지식 그래프 품질이 꽤 낮게 나온다는 경험담도 있었다. 그래서 Entity Resolution(이름이 다른 같은 대상 합치기) 같은 데이터 설계를 따로 보완하는 게 중요하다.

---

## 5. 지금 코드는 논문과 다르다 — Query mode

LightRAG 공식 저장소는 논문 이후로도 계속 업데이트되고 있다. 질문할 때 **어느 색인을 찾을지** 고르는 `mode`가 여섯 가지 있다. 색인은 세 종류다. 점을 찾는 Entity 벡터DB, 선을 찾는 Relation 벡터DB, 원문 조각을 찾는 Chunk 벡터DB.

| mode | Entity | Relation | Chunk | 프롬프트에 들어가는 것 |
|---|:---:|:---:|:---:|---|
| `naive` | – | – | ○ | 벡터로 찾은 chunk (= NaiveRAG) |
| `local` | ○ | – | – | 점, 연결된 선, 점의 원문 chunk (= low-level) |
| `global` | – | ○ | – | 선, 양 끝의 점, 선의 원문 chunk (= high-level) |
| `hybrid` | ○ | ○ | – | local + global (= 논문의 Dual-level) |
| **`mix` (기본값)** | ○ | ○ | ○ | hybrid + 벡터로 찾은 chunk |
| `bypass` | – | – | – | 검색 없이 LLM에게 바로 |

논문이 말하는 Dual-level Retrieval은 `hybrid`다. 그런데 **코드의 기본값은 `mix`** 다.

### mix mode의 동작

<figure class="sketch">
<svg viewBox="0 0 720 270" role="img" aria-label="mix mode는 질문에서 키워드를 뽑아 low-level은 Entity 벡터DB에서 40개, high-level은 Relation 벡터DB에서 40개를 찾고, 질문 원문으로 Chunk 벡터DB에서 20개를 찾는다. 이것들을 합치고 재정렬한 뒤 entity 6천, relation 8천, 전체 3만 토큰 예산 안에서 프롬프트를 만든다">
  <defs>
    <marker id="lr3-m3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-muted"/>
    </marker>
    <marker id="lr3-a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="sk-fill-accent"/>
    </marker>
  </defs>
  <text x="0" y="14" class="sk-title">③ mix = hybrid(그래프) + naive(벡터)</text>

  <rect x="0" y="108" width="100" height="56" rx="8" class="sk-box"/>
  <text x="50" y="132" text-anchor="middle" class="sk-label">질문</text>
  <text x="50" y="150" text-anchor="middle" class="sk-sub">키워드 추출</text>

  <rect x="130" y="40" width="130" height="48" rx="8" class="sk-box"/>
  <text x="195" y="61" text-anchor="middle" class="sk-label">low-level</text>
  <text x="195" y="78" text-anchor="middle" class="sk-sub">top_k 40</text>
  <rect x="130" y="112" width="130" height="48" rx="8" class="sk-box"/>
  <text x="195" y="133" text-anchor="middle" class="sk-label">high-level</text>
  <text x="195" y="150" text-anchor="middle" class="sk-sub">top_k 40</text>
  <rect x="130" y="184" width="130" height="48" rx="8" class="sk-box-accent"/>
  <text x="195" y="205" text-anchor="middle" class="sk-label">질문 원문</text>
  <text x="195" y="222" text-anchor="middle" class="sk-sub">chunk_top_k 20</text>
  <path d="M102,126 L124,66" class="sk-line" marker-end="url(#lr3-m3)"/>
  <path d="M102,136 L124,136" class="sk-line" marker-end="url(#lr3-m3)"/>
  <path d="M102,146 L124,206" class="sk-line-accent" marker-end="url(#lr3-a3)"/>

  <rect x="284" y="40" width="140" height="48" rx="8" class="sk-box"/>
  <text x="354" y="61" text-anchor="middle" class="sk-label">Entity VDB</text>
  <text x="354" y="78" text-anchor="middle" class="sk-sub">→ 연결된 relation</text>
  <rect x="284" y="112" width="140" height="48" rx="8" class="sk-box"/>
  <text x="354" y="133" text-anchor="middle" class="sk-label">Relation VDB</text>
  <text x="354" y="150" text-anchor="middle" class="sk-sub">→ 양 끝의 entity</text>
  <rect x="284" y="184" width="140" height="48" rx="8" class="sk-box-accent"/>
  <text x="354" y="205" text-anchor="middle" class="sk-label">Chunk VDB</text>
  <text x="354" y="222" text-anchor="middle" class="sk-sub">naive와 같은 검색</text>
  <path d="M262,64 L278,64" class="sk-line" marker-end="url(#lr3-m3)"/>
  <path d="M262,136 L278,136" class="sk-line" marker-end="url(#lr3-m3)"/>
  <path d="M262,208 L278,208" class="sk-line-accent" marker-end="url(#lr3-a3)"/>

  <rect x="456" y="40" width="260" height="56" rx="8" class="sk-box"/>
  <text x="586" y="63" text-anchor="middle" class="sk-label">chunk 합치기 + Rerank</text>
  <text x="586" y="82" text-anchor="middle" class="sk-sub">재정렬 모델이 있으면 순서를 다시 매김</text>
  <rect x="456" y="116" width="260" height="70" rx="8" class="sk-box-muted"/>
  <text x="586" y="138" text-anchor="middle" class="sk-label">토큰 예산 안에서 프롬프트</text>
  <text x="586" y="158" text-anchor="middle" class="sk-sub">entity 최대 6,000 · relation 최대 8,000</text>
  <text x="586" y="176" text-anchor="middle" class="sk-sub">chunk는 남은 예산 · 전체 최대 30,000</text>
  <rect x="456" y="204" width="260" height="40" rx="8" class="sk-box-accent"/>
  <text x="586" y="229" text-anchor="middle" class="sk-label">LLM 답변</text>
  <path d="M426,64 L450,64" class="sk-line" marker-end="url(#lr3-m3)"/>
  <path d="M426,136 L440,136 L440,74 L450,74" class="sk-line" marker-end="url(#lr3-m3)"/>
  <path d="M426,208 L444,208 L444,84 L450,84" class="sk-line-accent" marker-end="url(#lr3-a3)"/>
  <path d="M586,98 L586,110" class="sk-line" marker-end="url(#lr3-m3)"/>
  <path d="M586,188 L586,198" class="sk-line" marker-end="url(#lr3-m3)"/>
</svg>
<figcaption>mix는 그래프 검색이 놓친 부분을 원문 chunk 검색이 메운다. 숫자는 코드 기본값이다.</figcaption>
</figure>

### mix가 잘 되는 이유

- **키워드가 그래프와 안 맞아도 답할 수 있다**

  ②편에서 본 치명적 약점, 즉 키워드가 엉뚱한 점을 찾는 경우에도 mix는 **질문 원문으로 찾은 chunk만으로 답을 만들 수 있다.** local·global·hybrid는 이 경우 답을 못 만든다.
- **요약이 아닌 원문을 함께 본다**

  점·선의 설명(value)은 LLM이 쓴 요약이다. mix는 질문으로 원문 chunk를 직접 찾아 함께 넘긴다.
- **대신 프롬프트가 길어진다**

  프롬프트가 길어지면 답을 만드는 LLM도 힘들다. 그래서 chunk 순서를 다시 매기는 **Reranker**가 중요한데, 모델을 연결하지 않으면 이 단계는 동작하지 않는다.

강의의 평가도 같았다. **두 가지의 장점을 다 노리니 mix mode가 보통 성능이 가장 좋게 나온다.**

---

## 6. 그 밖에 코드에 더해진 것

| | 논문 | 코드 (2026년 11월 main) |
|---|---|---|
| **설명 병합** | Dedupe로 합침 | 이어 붙이다가 **8개 이상 쌓이면 LLM이 다시 요약** |
| **entity 종류** | 적혀 있지 않음 | 여러 chunk에서 가장 많이 나온 종류로 정함 |
| **Reranker** | 없음 | 기본으로 켜져 있음. 모델을 연결해야 동작 |
| **문서 삭제** | 다루지 않음 | `adelete_by_doc_id` — 남은 chunk로 그래프를 다시 만듦 |
| **그래프 편집** | 다루지 않음 | `amerge_entities`, `aedit_entity`, `ainsert_custom_kg` |
| **멀티모달** | 한계로 남김 | 2026년 5월 RAG-Anything을 LightRAG에 병합(README) |

운영에 필요한 기능들이 꾸준히 붙고 있다. 논문만 읽고 판단하기보다 **코드를 직접 돌려 보는 게 정확하다.**

---

## 시리즈를 마치며 — 그래서 LightRAG는 언제 쓰나

세 편을 정리하면서 내린 내 결론은 이렇다.

### 잘 맞는 경우

문서가 자주 추가되고, 비용과 응답 속도가 중요하고, 질문이 "~에 대해 전반적으로 알려 줘" 같은 요약형이 많을 때. GraphRAG를 돌리기엔 부담스러운데 벡터 RAG로는 넓은 질문이 아쉬울 때 좋은 중간 지점이다.

### 조심할 경우

여러 단계를 건너야 하는 질문(multi-hop)이 중요하거나, 고유명사 표기가 제각각이라 Entity Resolution이 중요한 데이터일 때. 이때는 추출·정제 단계를 따로 설계해야 한다.

### 쓴다면

논문 방식(hybrid)보다 **기본값인 mix mode**로 시작하고, Reranker를 연결하고, 추출된 그래프 품질을 직접 눈으로 확인한다.

LightRAG는 "GraphRAG가 좋긴 한데, 그렇게까지 무겁게 하지 않아도 된다"는 걸 보여 준 초기 연구다. 그 뒤로 나온 그래프 기반 RAG들이 이 약점들을 어떻게 메우는지는 다음 공부 주제로 남겨 둔다.

## 참고

이 글은 LightRAG 논문 리뷰 강의를 듣고, 아래 원 자료로 확인하며 정리·재구성한 것이다.

- Zirui Guo 외, *LightRAG: Simple and Fast Retrieval-Augmented Generation* — [arXiv:2410.05779](https://arxiv.org/abs/2410.05779) (4장 실험: 데이터셋 표, Table 1 승률, Ablation 표, 비용 분석, 7절 한계)
- [HKUDS/LightRAG GitHub](https://github.com/HKUDS/LightRAG) — 2026년 11월 main 브랜치(v1.5.9): `lightrag/base.py`(QueryParam mode 기본값 mix, enable_rerank), `lightrag/constants.py`(TOP_K 40, CHUNK_TOP_K 20, MAX_ENTITY_TOKENS 6000, MAX_RELATION_TOKENS 8000, MAX_TOTAL_TOKENS 30000, FORCE_LLM_SUMMARY_ON_MERGE 8), `lightrag/lightrag.py`, README(2026.05 RAG-Anything 병합)
- HyDE — Gao et al., *Precise Zero-Shot Dense Retrieval without Relevance Labels* — [arXiv:2212.10496](https://arxiv.org/abs/2212.10496)
