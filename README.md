<div align="center">

# 🧭 Game Theory Distilled

**"내쉬 균형을 정의할 줄 아는 것과, 균형이 최선이 아님을 알고 보수 구조를 바꿔 다른 균형으로 옮기는 것은 다르다"**

<br/>

> *"게임이론 용어를 아는 것과, 눈앞의 상황을 플레이어·보수·정보·반복성으로 매핑해 균형을 예측하고 필요하면 게임 자체를 바꾸는 것은 다르다"*

죄수의 딜레마에서 개인 최선이 왜 집단 최악이 되는지,
반복게임의 '미래의 그림자'가 어떤 조건에서 협력을 만드는지,
학위가 왜 비싸야 신호가 되는지, 2위 가격 경매에서 왜 정직이 지배전략이 되는지 —
**보수 행렬과 게임 트리의 직접 계산까지** 해부해 상황을 게임으로 읽는 눈을 손에 쥐여줍니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-phronesis--lab-181717?style=flat-square&logo=github)](https://github.com/phronesis-lab)
[![Series](https://img.shields.io/badge/Phronesis-Layer_3-D4AF37?style=flat-square&logo=compass&logoColor=white)](https://github.com/phronesis-lab)
[![Strategies](https://img.shields.io/badge/전략-38개-C9A227?style=flat-square)](./README.md)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![Docs](https://img.shields.io/badge/Docs-38개-B8860B?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

게임이론 입문서는 넘쳐납니다. 하지만 대부분은 **"내쉬 균형을 정의"** 하는 데서 멈춥니다.
용어는 늘어나는데, 정작 경쟁사가 가격을 내릴 때 반사적으로 따라 내립니다.

이 레포는 정의가 아니라 **상황을 게임으로 적는 절차**와 **균형을 옮기는 설계**를 한 몸으로 다룹니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "죄수의 딜레마를 조심하라" | 가격 전쟁·과대광고·야근 경쟁·군비 경쟁이 *전부 같은 행렬*임을 보이고, 탈출구는 착해지기가 아니라 *게임 바꾸기*임을 증명한다 |
| "반복하면 협력이 생긴다" | 협력이 균형이 되는 조건 δ ≥ (T−R)/(T−P)를 *직접 유도*하고, δ를 '재계약 확률 × 미래 가치'로 번역해 내 거래에 대입한다 |
| "시그널링은 정보를 전달한다" | *비용이 있어야 신호가 된다*(Spence)를 분리 균형으로 유도 — 학위·보증·선투자가 작동하고 말(치프톡)이 안 통하는 이유 |
| "2위 가격 경매가 좋다" | 정직 입찰이 *지배전략이 되는 증명*(Vickrey)을 시뮬레이션으로 재현, 메커니즘 디자인의 원형으로 연결 |
| "팃포탯이 이긴다" | Axelrod 토너먼트를 *코드로 직접 재현*하고, 노이즈(5% 오인)를 넣어 보복 나선과 관대한 변형의 부상까지 관찰 |
| "내쉬 균형이 결과다" | 균형 예측에서 멈추지 않고 *게임을 바꾸는 5개의 손잡이*로 다른 균형으로 옮기는 설계 관점 |
| 게임이론 용어 카탈로그 | 깊게 다룬 38개 + numpy 시뮬레이션 + **반례 데이터베이스**(행동 게임이론) + **풀 분석 워크스루**(실제 경쟁 1건을 매핑→예측→설계) |

> **이 레포의 척추**: 균형 ≠ 최선. 개인 합리성과 집단 합리성의 분리가 모든 장의 기둥이다 — 가격 전쟁·과대광고·군비 경쟁이 전부 같은 행렬에서 나온다.

> **함께 보면 좋은 레포**: [microeconomics-distilled](https://github.com/phronesis-lab)(과점에서 바통을 받는다) · [negotiation-distilled](https://github.com/phronesis-lab)(협상 = 게임의 실전)와 병행하면 Chapter 2·7이 깊어집니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![Game as Lens](https://img.shields.io/badge/🧭_Ch1-게임이라는_렌즈-D4AF37?style=for-the-badge)](./game-as-lens/01-strategic-interaction.md)
[![Prisoners Dilemma](https://img.shields.io/badge/🧭_Ch2-죄수의_딜레마와_협력-C9A227?style=for-the-badge)](./prisoners-dilemma/01-dilemma-anatomy.md)
[![Coordination](https://img.shields.io/badge/🧭_Ch3-조정과_신호-B8860B?style=for-the-badge)](./coordination-and-signals/01-coordination-games.md)
[![Credibility](https://img.shields.io/badge/🧭_Ch4-신뢰성과_위협-CD853F?style=for-the-badge)](./credibility-and-threats/01-credible-commitment.md)
[![Auctions](https://img.shields.io/badge/🧭_Ch5-경매와_매칭-DAA520?style=for-the-badge)](./auctions-and-matching/01-auction-design-space.md)
[![Collective](https://img.shields.io/badge/🧭_Ch6-집단의_게임-BDB76B?style=for-the-badge)](./games-of-the-collective/01-tragedy-of-commons.md)
[![In Practice](https://img.shields.io/badge/🧭_Ch7-실전-8B7500?style=for-the-badge)](./game-theory-in-practice/01-game-analysis-procedure.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🧭 Chapter 1: 게임이라는 렌즈

> **핵심 질문:** 내 보수가 남의 선택에 달릴 때, 상황을 어떻게 행렬/트리로 적는가?

<details>
<summary><b>전략적 상호작용, 게임의 해부, 지배전략, 내쉬 균형, 균형 ≠ 최선까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 전략적 상호작용](./game-as-lens/01-strategic-interaction.md) | 내 보수가 남의 선택에 달릴 때 — 의사결정론과 게임이론의 경계(dec와의 분업) |
| [02. 게임의 해부](./game-as-lens/02-anatomy-of-a-game.md) | 플레이어·전략·보수·정보 — 상황을 *행렬/트리로 적는 절차* |
| [03. 지배전략](./game-as-lens/03-dominant-strategy.md) | 상대가 뭘 하든 최선인 수 — 있을 때의 단순함과 그 드묾 |
| [04. 내쉬 균형](./game-as-lens/04-nash-equilibrium.md) | 서로가 서로에게 최선 대응 — "왜 거기서 멈추나"의 의미, 복수 균형의 문제 |
| [05. 균형 ≠ 최선](./game-as-lens/05-equilibrium-not-optimal.md) | 개인 합리성의 합이 *집단 비합리*가 되는 분리(**이 레포의 척추**), 죄수의 딜레마 예고 |

</details>

<br/>

### 🧭 Chapter 2: 죄수의 딜레마와 협력

> **핵심 질문:** 똑똑한 개인들이 왜 함께 망하며, 어떤 조건에서 협력이 균형이 되는가?

<details>
<summary><b>딜레마의 해부, 현실의 딜레마들, 미래의 그림자, Axelrod 토너먼트, 4덕목, 붕괴 조건까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 딜레마의 해부](./prisoners-dilemma/01-dilemma-anatomy.md) | 배신이 지배전략인 보수 구조의 유도 — 왜 똑똑할수록 함께 망하나 |
| [02. 현실의 딜레마들](./prisoners-dilemma/02-real-world-dilemmas.md) | 가격 전쟁·과대광고·야근 경쟁·군비 — *같은 행렬의 변장들* |
| [03. 반복과 미래의 그림자](./prisoners-dilemma/03-shadow-of-the-future.md) | 무한 반복에서 협력이 균형이 되는 조건 — 할인인자 δ의 유도(**할인의 세 번째 재등장**) |
| [04. Axelrod 토너먼트](./prisoners-dilemma/04-axelrod-tournament.md) | 팃포탯의 승리와 그 조건 — 토너먼트 *직접 재현*(negotiation 약속의 회수) |
| [05. 협력의 4덕목](./prisoners-dilemma/05-four-virtues.md) | 친절·보복·용서·명료 — 각각이 *없을 때 무너지는 방식* |
| [06. 협력의 붕괴 조건](./prisoners-dilemma/06-cooperation-breakdown.md) | 끝이 보일 때(역진 귀납)·익명성·관측 노이즈 — 협력 설계의 경계 |

</details>

<br/>

### 🧭 Chapter 3: 조정과 신호

> **핵심 질문:** 옳은 답이 아니라 같은 답이 중요할 때, 정보 비대칭은 무엇으로 풀리는가?

<details>
<summary><b>조정 게임, 표준 전쟁, 시그널링, 스크리닝, 신호 인플레, 치프톡까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 조정 게임](./coordination-and-signals/01-coordination-games.md) | 옳은 답이 아니라 *같은 답*이 중요한 게임 — 복수 균형과 포컬 포인트(Schelling) |
| [02. 표준 전쟁](./coordination-and-signals/02-standards-war.md) | QWERTY·VHS·충전 규격 — 네트워크 효과 위의 조정 게임(moats 예고) |
| [03. 시그널링](./coordination-and-signals/03-signaling.md) | 학위는 왜 비싼가 — *비용이 있어야 신호가 된다*(Spence)의 유도, 분리 균형 |
| [04. 스크리닝](./coordination-and-signals/04-screening.md) | 메뉴로 정보를 캐다 — pricing 자기 선택의 게임이론 완결(**약속의 회수**) |
| [05. 신호의 인플레이션](./coordination-and-signals/05-signal-inflation.md) | 모두가 신호에 투자하면 군비경쟁이 된다 — 학력 인플레의 구조 |
| [06. 치프톡의 한계](./coordination-and-signals/06-cheap-talk.md) | 말은 언제 신호가 되나 — 이해 일치도와 신빙성의 관계 |

</details>

<br/>

### 🧭 Chapter 4: 신뢰성과 위협

> **핵심 질문:** 위협과 약속은 언제 믿을 만한가 — 말이 아니라 무엇이 신빙성을 만드는가?

<details>
<summary><b>신뢰할 수 있는 약속, 배수진의 역설, 역진 귀납, 선발 vs 후발, 평판 게임까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 신뢰할 수 있는 약속](./credibility-and-threats/01-credible-commitment.md) | 위협·약속의 신빙성 조건 — *말이 아니라 구조*가 만든다 |
| [02. 배수진의 역설](./credibility-and-threats/02-burning-bridges.md) | 선택지를 줄여서 이긴다 — 다리를 불태우는 전략의 수학(Schelling) |
| [03. 순차 게임과 역진 귀납](./credibility-and-threats/03-backward-induction.md) | 트리를 끝에서 거꾸로 푸는 절차 — 최후통첩의 분석과 실험의 배신 |
| [04. 선발 vs 후발](./credibility-and-threats/04-first-vs-second-mover.md) | 먼저 두는 이득과 보는 이득 — 선점 우위의 조건(moats 예고) |
| [05. 평판 게임](./credibility-and-threats/05-reputation-games.md) | 일회성 게임의 연쇄를 *반복게임으로 만드는 자산*(negotiation·compounding 직결) |

</details>

<br/>

### 🧭 Chapter 5: 경매와 매칭

> **핵심 질문:** 규칙이 행동을 정한다면, 정직을 끌어내는 규칙은 어떻게 설계되는가?

<details>
<summary><b>경매의 설계 공간, 2위 가격의 마법, 광고 경매, 승자의 저주, 매칭 시장까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 경매의 설계 공간](./auctions-and-matching/01-auction-design-space.md) | 영국식·네덜란드식·비공개 1위/2위 — *규칙이 행동을 정한다* |
| [02. 2위 가격의 마법](./auctions-and-matching/02-second-price-magic.md) | 정직 입찰이 지배전략이 되는 *증명*(Vickrey) — 메커니즘 디자인의 원형(incentive 예고) |
| [03. 광고 경매의 실제](./auctions-and-matching/03-ad-auctions.md) | GSP·VCG와 입찰 전략 — funnel 광고 경매 약속의 회수 |
| [04. 승자의 저주](./auctions-and-matching/04-winners-curse.md) | 공통 가치 경매에서 이긴 자가 *과대평가자*인 구조(bias 직결), 입찰 보정 절차 |
| [05. 매칭 시장](./auctions-and-matching/05-matching-markets.md) | 가격 없는 배분(Roth) — 레지던트·학교 배정, 안정 매칭의 직관 |

</details>

<br/>

### 🧭 Chapter 6: 집단의 게임

> **핵심 질문:** 믿음이 현실을 만들고 모두가 따르며 모두가 반대할 때, 균형은 어떻게 깨지는가?

<details>
<summary><b>공유지의 비극, 투표의 역설, 자기실현적 균형, 다수의 무지, 티핑과 혁명까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 공유지의 비극](./games-of-the-collective/01-tragedy-of-commons.md) | micro Ch6의 게임 정식화 — n인 딜레마와 제도 해법의 게임 구조 |
| [02. 투표의 역설](./games-of-the-collective/02-voting-paradox.md) | 콩도르세 순환·전략 투표 — *집단 선호가 정의되지 않는* 구조 |
| [03. 자기실현적 균형](./games-of-the-collective/03-self-fulfilling-equilibrium.md) | 뱅크런·버블·화폐 — *믿음이 현실을 만드는* 게임(macro·feedback-loops 직결) |
| [04. 다수의 무지](./games-of-the-collective/04-pluralistic-ignorance.md) | 모두가 반대하면서 모두가 따르는 균형 — 침묵의 구조와 깨지는 순간 |
| [05. 티핑과 혁명](./games-of-the-collective/05-tipping-and-revolution.md) | 선호 위장과 임계 모델(Granovetter·Kuran) — 갑작스러운 변화의 게임 구조 |

</details>

<br/>

### 🧭 Chapter 7: 실전

> **핵심 질문:** 상황을 게임으로 적었다면, 균형 예측에서 멈추지 않고 게임을 어떻게 바꾸는가?

<details>
<summary><b>게임 분석 절차, 게임을 바꾸는 법, 경쟁의 게임, 협상의 게임이론, 한계, 종합까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 게임 분석 절차](./game-theory-in-practice/01-game-analysis-procedure.md) | 플레이어·보수·정보·반복성 *매핑 시트* — 상황을 게임으로 적는 훈련 |
| [02. 게임을 바꾸는 법](./game-theory-in-practice/02-changing-the-game.md) | 보수 변경·플레이어 추가/제거·규칙 변경·커미트먼트 — *균형 이동의 설계*(incentive로 가는 다리) |
| [03. 경쟁의 게임](./game-theory-in-practice/03-game-of-competition.md) | 가격 전쟁의 회피 구조(신호·차별화·세분화), 암묵적 담합과 법의 경계(law 직결) |
| [04. 협상의 게임이론](./game-theory-in-practice/04-game-theory-of-negotiation.md) | negotiation 전체의 이론적 정리 — BATNA = 외부 옵션, 양보 = 순차 게임 |
| [05. 게임이론의 한계](./game-theory-in-practice/05-limits-of-game-theory.md) | 합리성 가정의 실패 지점(행동 게임이론: 최후통첩·공공재 실험), 모델과 현실의 거리 |
| [06. 종합](./game-theory-in-practice/06-synthesis.md) | 실제 경쟁 1건을 *매핑 → 균형 예측 → 게임 변경 설계*까지 풀 분석 |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "딜레마·반복·신호" 같은 핵심 구조를 내 경쟁 상황에 바로 쓰고 싶다 (2주)</b></summary>

<br/>

**Week 1 — 딜레마와 협력의 구조**
```
Ch1-05  균형 ≠ 최선          (이 레포의 척추)
Ch2-01  딜레마의 해부
Ch2-02  현실의 딜레마들
Ch2-03  반복과 미래의 그림자
```

**Week 2 — 신호와 게임 바꾸기**
```
Ch3-03  시그널링
Ch5-02  2위 가격의 마법
Ch7-02  게임을 바꾸는 법
Ch7-06  종합               (풀 분석으로 종합)
```

</details>

<details>
<summary><b>🔵 게임이론을 챕터 순서대로 체계적으로 익히고 싶은 사람 (7주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — 게임이라는 렌즈
Week 2  Chapter 2 전체 — 죄수의 딜레마와 협력
Week 3  Chapter 3 전체 — 조정과 신호
Week 4  Chapter 4 전체 — 신뢰성과 위협
Week 5  Chapter 5 전체 — 경매와 매칭
Week 6  Chapter 6 전체 — 집단의 게임
Week 7  Chapter 7 전체 — 실전
```

</details>

<details>
<summary><b>🔴 "경쟁사 가격 인하에 어떻게 대응할까"를 풀고 싶은 창업가 (집중 코스)</b></summary>

<br/>

```
핵심 경로 (보수 행렬을 직접 적으며 진행)

Step 1  Ch1-05  균형 ≠ 최선 — 개인 최선이 집단 최악이 되는 구조
Step 2  Ch2-02  현실의 딜레마들 — 가격 전쟁이 곧 죄수의 딜레마
Step 3  Ch2-03  미래의 그림자 — 협력의 조건 δ를 내 업계로 번역
Step 4  Ch3-01  조정 게임 — 차별화·세분화로 게임을 가르기
Step 5  Ch7-03  경쟁의 게임 — 가격 전쟁의 회피 구조
Step 6  Ch7-02  게임을 바꾸는 법 — 5개의 손잡이
Step 7  Ch7-06  종합 — 내 경쟁 상황 1건을 풀 분석

각 문서의 "📜 사례"와 "🔨 반례" 섹션에서 이론 예측이 맞고 빗나간 실제 기록을 확인하세요.
```

</details>

---

## 📖 각 문서 구성 방식 (phronesis 표준)

모든 문서는 동일한 10개 섹션으로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서가 바꾸려는 *결정* |
| 🌍 **어디서 마주치나** | 사업·일상에서 이 원리가 작동하는 장면 |
| 🔍 **통념** | 흔한 오해, 그 오해가 *비싼 이유* |
| ⚙️ **메커니즘** | 왜 그렇게 작동하는가 — 보수 행렬·게임 트리의 직접 계산 |
| 📜 **사례** | 실제 가격 전쟁·표준 전쟁·경매의 검증된 기록 |
| 🔨 **반례** | *깨지는 조건* — 행동 게임이론이 이론 예측을 빗나가게 한 곳 |
| 🧬 **횡단 연결** | 다른 레이어에서 반복되는 같은 구조 |
| ⚖️ **트레이드오프** | 이 원리를 적용하는 비용 |
| 🧭 **판단 규칙** | Principle → Boundary → Rule |
| 🤔 **다음 질문** | 미해결 질문, 다음 문서 연결 |

> 이 레포에서 **⚙️ 메커니즘은 말이 아니라 행렬입니다.** 모든 게임 분석은 2×2 보수 행렬·게임 트리·간단한 δ 계산으로 재현됩니다(전부 작은 숫자). **🔨 반례**는 합리성 가정이 깨지는 실험 결과(최후통첩·공공재 게임)를 모든 균형 예측에 병기합니다.

### 🔨 반례 데이터베이스 (맛보기)

각 챕터에서 *이론 예측이 실제로 빗나간* 공개 사례·실험을 가져옵니다.

| 챕터 | 이론이 빗나간 실제 기록 |
|------|----------------------|
| 1. 게임이라는 렌즈 | 복수 균형에서 인간이 포컬 포인트로 조정하는 실험(Schelling) |
| 2. 죄수의 딜레마 | 일회성 PD에서도 나타나는 협력률 · 끝이 보이는 반복게임의 역진 붕괴 |
| 3. 조정과 신호 | 치프톡이 작동한 사례 · 이해 일치 시 신호 없는 협력 |
| 4. 신뢰성과 위협 | 최후통첩 게임의 거절(공정성) · 신빙성 없는 위협의 실패 |
| 5. 경매와 매칭 | 2위 가격 경매에서의 과소·과대 입찰(실험실 편차) · 승자의 저주 반복 |
| 6. 집단의 게임 | 공공재 게임의 조건부 협력 · 임계 분포의 작은 변화가 가른 폭발/침묵 |
| 7. 실전 | 행동 게임이론이 합리성 가정을 깬 지점들의 종합 |

---

## 🔬 검증 프로토콜

> 토너먼트·경매 시뮬레이션 + 보수 행렬 계산 + 실사례 매핑. 핵심은 **"게임의 수학적 골격을 코드로 재현하고, 행동 실험으로 경계를 친다"** 입니다.
>
> 각 문서의 코드는 `pip install numpy` 환경에서 문서 위에서부터 순서대로 실행됩니다(뒤 블록은 앞 블록의 변수를 이어 씁니다).

```python
# 환경: Python 3 + numpy (이 레포의 백미: Axelrod 토너먼트 직접 구현)

# 1) Axelrod 토너먼트 재현  ── 이 레포의 척추
#    전략 8종(팃포탯·올배신·올협력·그러지·랜덤·팃포투탯·탐침·페이블락)
#    → 라운드로빈 200회 반복게임 토너먼트 → 순위 재현
#    → 노이즈(5% 오인) 추가 → 보복 나선과 관대한 변형의 부상 확인

# 2) 미래의 그림자 계산
#    죄수의 딜레마 보수(T>R>P>S)에서 협력 유지 조건 δ ≥ (T−R)/(T−P) 유도
#    → 보수를 바꿔가며 "협력에 필요한 미래 가중치" 변화 관찰
#    → 사업 관계의 δ(재계약 확률)로 번역하는 연습

# 3) 경매 시뮬레이션
#    1위 가격 vs 2위 가격 경매, 가치 분포에서 입찰자 생성
#    → 2위 가격에서 정직 입찰이 최선임을 시뮬레이션으로 확인
#    → 승자의 저주: 공통 가치 + 추정 노이즈 → 낙찰자의 체계적 손실 측정

# 4) 임계(티핑) 모델
#    참여 임계값이 분포된 100명 군중 시뮬레이션(Granovetter)
#    → 임계 분포의 작은 변화가 전체 폭발/침묵을 가르는 비선형 재현

# 5) 자기실현 균형 (뱅크런 미니 모형)
#    예금자 n명, 인출 비율이 임계를 넘으면 은행 파산
#    → "남들이 뺀다고 믿으면 빼는 게 합리" 균형 2개 공존 확인

# 6) 실사례 매핑 (살아있는 검증)
#    내 주변 경쟁 상황 3건을 행렬로 작성 → 균형 예측 → 추후 결과 대조
```

---

## 🧠 핵심 분석 대상

```
죄수의 딜레마 (균형 ≠ 최선의 원형):
              상대 협력      상대 배신
  나 협력  │  (3, 3)      │  (0, 5)
  나 배신  │  (5, 0)      │  (1, 1) ← 유일한 균형
  → 배신이 지배전략 → 둘 다 배신 (1,1) → 둘 다 (3,3)을 놓친다
  → 가격 전쟁·과대광고·야근 경쟁이 전부 이 행렬이다
  → 탈출구는 착해지기가 아니라 게임 바꾸기: 반복·계약·평판·규제

미래의 그림자 (협력의 조건 — 할인의 세 번째 재등장):
  무한 반복 + 팃포탯 상대일 때 협력이 이득인 조건:
  R/(1−δ) ≥ T + δ·P/(1−δ)  →  δ ≥ (T−R)/(T−P)
  → δ = "다음 라운드가 있을 확률 × 미래의 가치"
  → 협력은 도덕이 아니라 δ의 함수: 거래가 계속될수록, 끝이 안 보일수록
  → 실전: 협력을 원하면 δ를 키워라 (장기 계약·재구매 구조·좁은 업계)

시그널링 (비용이 신호다):
  능력자에겐 학위 비용 4, 비능력자에겐 8 / 학위 프리미엄 6
  → 능력자만 학위 취득 (6>4), 비능력자는 포기 (6<8) → 분리 균형
  → 신호의 조건: "거짓말하기엔 너무 비쌀 것"
  → 보증·선투자·공개 약속이 작동하는 이유 / 말(치프톡)이 안 통하는 이유
  → 부작용: 모두가 투자하면 신호 인플레 (학력 군비경쟁)

게임을 바꾸는 5개의 손잡이 (분석에서 설계로):
  ① 보수 변경: 계약·벌금·보상으로 행렬 자체를 수정 (incentive로)
  ② 반복화: 일회성을 반복으로 (δ 키우기)
  ③ 플레이어 변경: 제3자 보증·연합·심판 도입
  ④ 정보 변경: 신호·공개·투명화로 균형 선택
  ⑤ 커미트먼트: 배수진으로 내 선택지를 묶어 상대의 최선 대응을 바꾼다
  → "이 균형이 싫다"의 다음 문장은 다섯 손잡이 중 하나여야 한다

판단 규칙 예시 (Principle → Boundary → Rule):
  Principle : 나쁜 결과가 반복되면 사람이 아니라 게임의 보수 구조를 의심한다
  Boundary  : 진짜 일회성 게임(다시 안 볼 상대·익명)에선 구조 설계의
              여지가 작다 — 이때는 방어(검증·에스크로)가 우선이다
  Rule      : 경쟁자의 공격적 수(가격 인하 등)에 대응하기 전에 행렬을
              적는다. 내 대응이 (배신,배신) 균형으로 가는 한 수라면
              따라가지 않고 게임 변경(차별화·세분화·신호)을 먼저 시도한다
```

---

## 🔗 레포 연결

```
⬆️ 선행 학습
  probabilistic-thinking-distilled → 기댓값·혼합 전략의 토대
  microeconomics-distilled         → 과점에서 바통을 받는다

🤝 시너지
  negotiation-distilled            → 협상은 게임의 실전 (반복게임 약속의 회수)
  incentive-design-distilled       → 메커니즘 디자인 = 역게임이론 (이 레포의 설계 편)

🧬 수렴 (이 레포가 L3 테제 "구조가 행동을 만든다"의 원점이다)
  strategy-moats-distilled         → 표준 전쟁·경쟁 균형
  markets-investing-distilled      → 시장 = 거대한 게임: 상대가 누구인가의 완결
  feedback-loops-everywhere        → 자기실현적 균형 = 되먹임
```

---

## 🙏 Reference

- *The Evolution of Cooperation* — Robert Axelrod (반복게임·토너먼트 원전)
- *The Strategy of Conflict* — Thomas Schelling (포컬 포인트·커미트먼트)
- *The Art of Strategy* — Dixit & Nalebuff (실전 번역의 표준)
- Spence, "Job Market Signaling" (1973) — 시그널링 원전
- *Who Gets What — and Why* — Alvin Roth (매칭·시장 설계)
- *Co-opetition* — Brandenburger & Nalebuff (게임을 바꾸는 법, PARTS)

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with 🧭 by [Phronesis Lab](https://github.com/phronesis-lab)

<br/>

**"균형을 정의하는 것과, 균형이 최선이 아님을 알고 게임을 바꾸는 것은 다르다"**

</div>
