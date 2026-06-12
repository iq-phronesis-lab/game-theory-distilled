# 04. Axelrod 토너먼트

> **팃포탯의 승리와 그 조건 — 라운드로빈 토너먼트, 노이즈(5% 오인) 추가 시 보복 나선과 관대한 변형.**

---

## 🎯 핵심 질문

어떤 전략이 반복 죄수의 딜레마에서 가장 강인한가? 단순한 전략이 정교한 전략을 이기는 조건은 무엇인가? 그리고 현실에서 불가피한 오인(noise)이 추가될 때 최강 전략은 바뀌는가?

---

## 🌍 어디서 마주치나

- **비즈니스 협상**: 반복 거래에서 어떤 응수 패턴이 장기 파트너십을 형성하는가.
- **외교**: 국가 간 제재·보복·유화의 사이클 설계.
- **팀 관리**: 기여-무임승차 행동에 대한 적절한 응수 수위.
- **플랫폼 정책**: 규칙 위반자에 대한 제재 강도와 복귀 허용 여부.
- **생물학**: 진화적으로 안정된 전략(ESS) — 개체군에서 어떤 행동 양식이 살아남는가.

---

## 🔍 통념

**통념 1: "가장 정교하고 복잡한 전략이 이긴다."**
Axelrod 토너먼트에서 가장 단순한 전략인 TFT(4줄 코드)가 수십 개의 정교한 전략을 제쳤다. 복잡성은 예측 불가능성을 낳고, 예측 불가능한 상대는 협력 관계를 형성하기 어렵다. 명료함 자체가 전략적 자산이다.

**통념 2: "상대를 최대한 착취하는 전략이 최고 점수를 얻는다."**
착취 전략은 피착취 전략에 대한 단기 이익은 크지만, 협력 가능한 전략들로부터 오는 장기 이익을 잃는다. 토너먼트는 총점 게임이다 — 모든 상대와의 평균 성과가 중요하다.

**통념 3: "용서하면 약자로 보여 착취된다."**
용서는 약함의 신호가 아니라 오인(noise) 환경에서의 필수 생존 전략이다. 노이즈가 있는 토너먼트에서 용서 없는 TFT는 오인 한 번으로 인한 보복 나선에 빠져 양쪽 모두 피를 흘린다.

---

## ⚙️ 메커니즘

### 토너먼트 설정

```
Axelrod 제1차 컴퓨터 토너먼트 (1980)
  참가 전략: 14개 (심리학자, 경제학자, 수학자, 정치학자 제출)
  형식: 라운드로빈 (모든 쌍이 서로 대결)
  각 대결: 200 라운드 반복
  보수: T=5, R=3, P=1, S=0 (표준 행렬)
  승자: Anatol Rapoport의 TFT

제2차 토너먼트 (1980)
  참가 전략: 62개 (1차 결과 공개 후 접수)
  1차보다 정교한 전략 다수 포함
  승자: 다시 TFT
```

### TFT 의사코드

```python
# Tit-for-Tat (팃포탯)
def tit_for_tat(history):
    """
    history: 상대의 이전 행동 목록 ['C', 'D', 'C', ...]
    """
    if len(history) == 0:
        return 'C'          # 규칙 1: 첫 라운드는 협력
    else:
        return history[-1]  # 규칙 2: 상대의 직전 행동을 따라 함
```

4가지 덕목이 이 4줄에 모두 들어 있다:
- 첫 라운드 C → 친절(niceness)
- 상대 D에 즉시 D → 보복(retaliation)
- 상대 C에 즉시 C → 용서(forgiveness)
- 단순한 규칙 → 명료(clarity)

### 라운드로빈 토너먼트 시뮬레이션 의사코드

```python
# 토너먼트 시뮬레이션
PAYOFF = {('C','C'): (3,3), ('C','D'): (0,5),
          ('D','C'): (5,0), ('D','D'): (1,1)}

def play_match(strategy_A, strategy_B, rounds=200):
    history_A, history_B = [], []
    score_A, score_B = 0, 0
    for t in range(rounds):
        a = strategy_A(history_B)  # A는 B의 과거 행동을 봄
        b = strategy_B(history_A)  # B는 A의 과거 행동을 봄
        pa, pb = PAYOFF[(a, b)]
        score_A += pa
        score_B += pb
        history_A.append(a)
        history_B.append(b)
    return score_A, score_B

def round_robin_tournament(strategies):
    total_scores = {name: 0 for name in strategies}
    for i, (name_A, strat_A) in enumerate(strategies.items()):
        for j, (name_B, strat_B) in enumerate(strategies.items()):
            if i != j:
                sa, sb = play_match(strat_A, strat_B)
                total_scores[name_A] += sa
    return sorted(total_scores.items(), key=lambda x: -x[1])
```

### 주요 전략들과 TFT 대결 결과

```
전략별 TFT 대비 성과 (200라운드, 표준 보수):

TFT vs. AllC (항상 협력):
  TFT: 200×3 = 600
  AllC: 200×3 = 600
  → 무승부 (서로 협력 유지)

TFT vs. AllD (항상 배신):
  라운드1: TFT=0(S), AllD=5(T)
  라운드2~200: TFT=1(P), AllD=1(P) × 199회
  TFT 총점: 0 + 199×1 = 199
  AllD 총점: 5 + 199×1 = 204
  → AllD 소승, 그러나 총 토너먼트에서 AllD는 다른 전략에도 착취적이라 하위권

TFT vs. Tester (1회 배신 후 반응 탐색):
  라운드1: Tester=D, TFT=C → Tester=5, TFT=0
  라운드2: TFT=D (보복), Tester=C
  라운드3~200: 상호 협력 복구
  → Tester는 TFT에게서 1라운드 착취 이익밖에 못 얻음
```

### 노이즈(5% 오인) 환경에서의 TFT 문제

```
노이즈 모델: 각 라운드에서 5% 확률로 행동이 뒤집힘
  (의도: C, 실행: D) 또는 (의도: D, 실행: C)

TFT vs. TFT (노이즈 없음):
  C, C, C, C, C, ... → 둘 다 R/(1-δ) 보수

TFT vs. TFT (노이즈 5%):
  라운드7에서 A가 실수로 D 실행
  라운드8: B가 D로 보복 (TFT 규칙)
  라운드9: A가 D로 보복 (B의 D를 봤으므로)
  라운드10: B가 D로 보복
  → 보복 나선(defection spiral) 시작
  → 실수 1회로 P/(1-δ) 보수로 추락

기대 손실 계산 (δ=0.9):
  협력 유지 시: R/(1-δ) = 3/0.1 = 30
  나선 후: P/(1-δ) = 1/0.1 = 10
  오인 1회당 기대 손실: 0.05 × (30-10) = 1.0 단위
```

### 관대한 TFT (Generous TFT, GTFT)

```python
import random

def generous_tft(history, forgiveness_rate=0.1):
    """
    상대의 배신을 forgiveness_rate 확률로 용서
    """
    if len(history) == 0:
        return 'C'
    if history[-1] == 'C':
        return 'C'
    else:
        # 상대가 D였어도 10% 확률로 용서
        return 'C' if random.random() < forgiveness_rate else 'D'
```

```
GTFT의 노이즈 환경 성과 (forgiveness_rate=0.1):
  오인으로 인한 보복 나선 발생 확률 대폭 감소
  기대 보수: TFT보다 10~15% 높음 (노이즈 5% 환경)
  단, forgiveness_rate가 너무 높으면 AllD에 착취됨

최적 용서율 (Nowak & May, 1992):
  forgiveness_rate = (T-R) / ((T-R) + (R-P))
               = (5-3) / ((5-3) + (3-1))
               = 2/4 = 0.25

노이즈가 심할수록 최적 용서율이 올라감
```

### Axelrod 4덕목 체크리스트

```
전략 평가 체크리스트:
  □ 친절 (Niceness):    먼저 배신하는가?       아니면 +점수
  □ 보복 (Retaliation): 배신에 즉시 응수하는가? 그렇다면 +점수
  □ 용서 (Forgiveness): 상대가 협력으로 돌아오면 협력 재개? 그렇다면 +점수
  □ 명료 (Clarity):     상대가 전략을 예측 가능? 그렇다면 +점수

토너먼트 상위 8개 전략: 모두 4덕목 충족
토너먼트 하위 8개 전략: 대부분 친절하지 않음(먼저 배신)
```

---

## 📜 사례

**Axelrod 제2차 토너먼트 — 복잡성의 역설 (1980)**
1차 토너먼트 결과가 공개된 후 진행된 2차 토너먼트에는 62개의 전략이 참가했다. 참가자들은 TFT의 승리를 알고 있었고, 이를 이기기 위한 더 정교한 전략들을 제출했다. 그럼에도 TFT는 다시 1위를 차지했다. Axelrod의 분석에 따르면, TFT를 이기려는 전략들은 협력적 전략들과의 관계에서 손해를 봤다. TFT가 이긴 이유는 TFT 자체가 최고 점수를 얻어서가 아니라, TFT와 협력하는 전략들이 함께 높은 점수를 얻었기 때문이다.

**생물학적 검증 — 가시고기의 협력 (Milinski, 1987)**
Manfred Milinski는 가시고기(stickleback)가 포식자를 탐색할 때 짝과 번갈아 가며 앞으로 나아가는 행동이 TFT 패턴과 일치함을 보였다. 파트너가 탐색을 회피하면(배신) 본인도 회피하고, 파트너가 다시 나서면(협력 회복) 본인도 나선다. 이는 TFT가 이론적 구성물이 아니라 진화적으로 선택된 행동 패턴임을 시사한다.

---

## 🔨 반례

**반례 1: Win-Stay, Lose-Shift (Pavlov 전략)의 우위**
Nowak과 Sigmund(1993)는 노이즈 환경에서 "Win-Stay, Lose-Shift(파블로프)" 전략이 TFT보다 높은 성과를 낼 수 있음을 보였다. 파블로프 전략: 이번 라운드 보수가 좋으면 같은 행동 유지, 나쁘면 전환. 이 전략은 상호 배신 상태에서도 일방 전환으로 협력을 복구할 수 있어 노이즈에 더 강인하다. TFT는 "최선 반응"이지만 절대 최강이 아니다.

**반례 2: 인구 구성에 따른 전략 우위 변화**
TFT는 협력 전략들이 많은 환경에서 강하지만, AllD 플레이어가 지배하는 환경(예: 초기 무법 상태)에서는 생존하지 못한다. Axelrod의 진화 시뮬레이션에서, AllD가 90% 이상인 집단에 TFT 소수를 투입하면 TFT 클러스터가 형성돼야만 살아남는다. 분산된 개별 TFT는 AllD에 착취되며 사라진다. 협력의 씨앗은 집단 형태로 심어야 한다.

**반례 3: 비대칭 보수 구조에서 TFT 실패**
두 플레이어의 보수 행렬이 비대칭일 때(강자/약자 관계), TFT의 "동등한 보복" 원칙이 부적절하다. 강자의 보복은 약자에게 치명적이고, 약자의 보복은 강자에게 무의미하다. 이 경우 비례적 보복(proportional retaliation)이나 비대칭 TFT가 필요하다.

---

## 🧬 횡단 연결

- **반복과 미래의 그림자** (`03-shadow-of-the-future.md`): TFT가 협력 균형을 만드는 이론적 조건 — δ ≥ (T-R)/(T-P).
- **협력의 4덕목** (`05-four-virtues.md`): 이 문서에서 TFT 승리 분석 → 다음 문서에서 각 덕목의 기능적 역할 심화.
- **협력의 붕괴 조건** (`06-cooperation-breakdown.md`): 노이즈와 오인이 TFT를 무너뜨리는 조건.
- **전략적 해자** (`strategy-moats-distilled`): TFT의 명료함이 상대에게 "협력하면 협력 돌아온다"는 신뢰 신호를 보내 해자가 됨.
- **피드백 루프** (`feedback-loops-everywhere`): 보복 나선은 음성 피드백이 양성 피드백으로 전환되는 사례 — 한 번의 오인이 무한 배신을 유발.
- **인센티브 설계** (`incentive-design-distilled`): 조직에서 "TFT형" 응수 규칙을 제도화하는 방법.
- **협상** (`negotiation-distilled`): "조건부 협력 제안" — TFT의 명료성을 협상 전술로 활용.

---

## ⚖️ 트레이드오프

| 전략 | 노이즈 없음 | 노이즈 5% | AllD 다수 환경 |
|------|-----------|-----------|--------------|
| TFT | 최강 | 보복 나선 위험 | 취약 (클러스터 필요) |
| AllC | 협력자에게 강 | 동일 | AllD에 착취됨 |
| AllD | 착취로 단기 강 | 동일 | 강 (단, 총점 낮음) |
| Generous TFT | TFT와 유사 | TFT보다 강 | TFT보다 약간 취약 |
| Pavlov | TFT보다 약함 | TFT보다 강 | 중간 |

핵심 트레이드오프: **보복 강도(착취 방지) vs. 용서율(노이즈 복구력)**. 환경의 노이즈 수준이 최적 전략을 결정한다.

---

## 🧭 판단 규칙

**Principle:** 반복 협력 관계를 설계할 때 TFT의 4덕목을 기본값으로 채택하라. 그러나 관계에 오인 가능성(커뮤니케이션 불명확, 측정 노이즈)이 있다면 용서율을 높인 Generous TFT로 조정하라.

**Boundary:** TFT는 AllD가 지배하는 환경에서 홀로 작동하지 않는다. 제도적 신뢰(법, 계약, 중재), 또는 협력자들의 집단 형성이 선행돼야 한다.

**Rule:** 상대방의 행동이 배신처럼 보일 때, 의도적 배신인지 오인인지 먼저 분류하라. 오인이라면 용서하고 협력을 제안하라. 반복적 패턴이 확인된 의도적 배신이라면 즉각, 명확하게, 비례적으로 보복하라.

---

## 🤔 다음 질문

1. TFT의 4덕목 — 친절, 보복, 용서, 명료 — 각각이 없을 때 정확히 어떻게 전략이 무너지는가? → `05-four-virtues.md`
2. 역진 귀납이 작동해 협력이 붕괴하는 조건을 어떻게 식별하고 예방하는가? → `06-cooperation-breakdown.md`
3. 비대칭 보수 구조에서의 최적 전략은 무엇인가?
4. 진화적으로 안정된 전략(ESS)과 TFT의 관계는?

---

<div align="center">

[![이전](https://img.shields.io/badge/◀_이전-미래의_그림자-lightgrey?style=flat-square)](03-shadow-of-the-future.md) · [![홈](https://img.shields.io/badge/🧭_홈-목차로-D4AF37?style=flat-square)](../README.md) · [![다음](https://img.shields.io/badge/다음_▶-협력의_4덕목-D4AF37?style=flat-square)](05-four-virtues.md)

</div>
