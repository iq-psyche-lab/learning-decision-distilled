<div align="center">

# 🧠 Learning & Decision Distilled

### 두 옵션 중 하나를 **"그냥 골랐다" 고 느끼는 것** 과,

$$\delta_t = R_t + \gamma V(s_{t+1}) - V(s_t)\qquad(\text{TD 오차}),\qquad \Delta V = \alpha\beta(\lambda - V)\quad(\text{Rescorla–Wagner})$$

### 그 선택이 **모델 프리 가치** $Q(s,a)$ 에서 나왔는지 **모델 기반 계획** 에서 나왔는지를 분리하고,

### 도파민 발화가 **그 선택의 신경 서명** 인지 — 언제 가치 계산이 행동을 장악하고 언제 무너지는지를 — 아는 것은 **다르다.**

<br/>

> *"인간은 이성적으로 결정한다" 고 **가정하는 것** 과,*
>
> $$v(x) = \begin{cases} x^{\alpha} & x \ge 0 \\ -\lambda(-x)^{\beta} & x < 0 \end{cases}\quad(\lambda \approx 2.25,\ \text{Kahneman–Tversky})$$
>
> *카너먼·트버스키가 문서화한 편향들이 **오류가 아니라 제한된 자원 내의 합리적 어림법** 임을 — 언제 유용하고 언제 실패하는지를 아는 것은 다르다.*
>
> *강화학습을 **"AI 기술" 로만 아는 것** 과,*
>
> $$\underbrace{\text{CS} \to \text{US}}_{\text{조건화(심리학)}} \;=\; \underbrace{\delta_t = R_t + \gamma V(s_{t+1}) - V(s_t)}_{\text{TD 학습(AI)}} \;=\; \underbrace{\text{VTA 발화} \propto \delta}_{\text{도파민 RPE(신경과학)}}$$
>
> *도파민이 TD 오차를 신호한다는 발견이 **조건화 이론과 RL 알고리즘을 하나의 수학으로 통합** 한다는 것 — 행동주의 시대의 실험이 무의식중에 TD 학습의 신경 구현을 탐구했음을 아는 것은 다르다.*
>
> *"습관 vs 의지" 를 **도덕의 문제로 아는 것** 과,*
>
> $$\text{습관} = \text{모델 프리}(\text{선조체}) \quad\ne\quad \text{목표 지향} = \text{모델 기반}(\text{PFC·해마})$$
>
> *습관과 목표 지향 행동이 **서로 다른 신경 시스템·다른 학습 알고리즘** 이고, 중독이 왜 모델 프리 시스템의 과도한 우세인지를 추적하는 것은 다르다.*
>
> *시간 할인을 **"참을성 부족" 으로 뭉뚱그리는 것** 과,*
>
> $$\text{지수 } r = \delta^t R \quad\text{vs}\quad \text{쌍곡 } r = \frac{R}{1 + kt}\;\;\Rightarrow\;\;\text{시간 선호 역전}$$
>
> *쌍곡 할인이 왜 지수 할인보다 더 인간적이며, 할인 곡선의 왜곡이 어떻게 자기 통제 실패와 **계산적으로** 연결되는지 — 사전 확약(Ulysses의 계약)이 왜 효과적인지를 아는 것은 다르다.*

<br/>

**선택 ≠ 자유로운 의지의 신비** — 가치 계산은 측정 불가능한 잔여가 아니라, 조건화·TD 학습·할인·게임 이론의 *알고리즘* 으로 추적할 수 있다. 그리고 그 모든 알고리즘이 *함께* 도 닿지 못하는 "선택한다는 경험" 의 핵심이 어디인지를 정직하게 표시하는 것이 이 레포의 규율이다.

<br/>

**다루는 원리 (가치 계산에서 선택의 경험으로, 그리고 그 사이의 다리)**

가치 기반 결정 · 기대효용 공리 · 시스템 1/2 · vmPFC·선조체·편도 · Rescorla–Wagner · 조작적 조건화 · TD 학습 · 도파민 RPE(Schultz) · Q-학습·SARSA · 모델 프리 vs 모델 기반 · 선조체 vs PFC·해마 · 습관 형성 · 중독(가치 함수 왜곡) · 자기 통제의 갈등 · 손실 회피·전망 이론 · 가용성·닻 내리기·확증 편향 · 생태적 합리성 · 지수 vs 쌍곡 할인 · 현재 편향 · 죄수의 딜레마·팃포탯 · 최후통첩·불평등 혐오 · 신뢰 게임·옥시토신 · 관찰 학습 · 인간 RL vs AI RL

<br/>

**핵심 질문**

> **마음은 가치를 *어떻게* 계산하며 — 그 계산은 "선택한다는 경험" 과 *어디서* 갈라지는가?** 모든 학습·결정 알고리즘에는 그것이 설명하는 행동과, 도달하지 못하는 1인칭이 있다. 이 레포는 **"인간은 합리적"** 과 **"습관은 의지로 바꾼다"** 와 **"강화학습은 그냥 AI 기술"** 을 금지하고, 가치 계산의 문제부터 조건화·TD·도파민의 통합 → 모델 프리/기반 이분법 → 인지 편향(어림법) → 시간 할인 → 사회적 결정까지 — **원리 명시 → 알고리즘 분석 → 실험 증거 → 설명적 간극의 정직한 표시** 를 한 단계씩 전개합니다.

<br/>

[![Psyche](https://img.shields.io/badge/Psyche-L2_가치계산·결정-ec4899?style=flat-square&logo=brain&logoColor=white)](https://github.com/iq-ai-lab)
[![GitHub](https://img.shields.io/badge/GitHub-iq--ai--lab-181717?style=flat-square&logo=github)](https://github.com/iq-ai-lab)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.26-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-1.11-8CAAE6?style=flat-square&logo=scipy&logoColor=white)](https://scipy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-11557C?style=flat-square)](https://matplotlib.org/)
[![Docs](https://img.shields.io/badge/Docs-34개-ec4899?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![Analysis](https://img.shields.io/badge/알고리즘_분석(□)-162개-success?style=flat-square)](./README.md)
[![Verifications](https://img.shields.io/badge/수치_실험-24개-critical?style=flat-square)](./README.md)
[![Exercises](https://img.shields.io/badge/Exercises-102개-orange?style=flat-square)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

<br/>

***Explain it, don't explain it away.***
*설명하되, 경험을 지우지 않는다.*

</div>

---

## 🎯 이 레포에 대하여

가치와 결정을 다루는 자료는 대부분 **"인간은 비합리적이다"** 라는 편향 목록에서 멈추거나, 반대로 **"강화학습은 AI 알고리즘"**, **"습관은 의지의 문제"** 로 분리해 버립니다. 하지만 인지 편향이 *왜* 제한된 자원 안의 어림법인지, 조건화·TD 학습·도파민이 *어떻게* 같은 수학인지, 습관과 목표 지향이 *어떤 조건* 에서 행동을 장악하는지, 시간 할인의 왜곡이 *왜* 자기 통제 실패와 같은 것인지 — 이런 "어떻게" 와 "어디까지" 는 제대로 구분되지 않습니다.

이 레포는 **결정을 통제 가능한 가치 계산의 지형** 으로 펼칩니다. 모든 알고리즘에 **원리 · 계산 절차 · 신경 기반 · 적응적 맥락 · 도달 못 하는 곳(설명적 간극)** 을 명시하고, numpy/scipy 로 Q-학습·Rescorla–Wagner·할인 곡선·전망 이론·최후통첩 게임을 직접 돌려 그 주장을 눈으로 검증합니다. **알고리즘을 설명하되, 선택의 경험 자체를 지우지 않습니다.**

| 일반 자료 | 이 레포 |
|----------|---------|
| "인간은 비합리적이다" | **비합리 ≠ 오류** — 편향은 제한된 자원 내 *어림법*. 손실 회피·가용성·닻 내리기 각각이 *어떤 환경* 에서 적응적인가(생태적 합리성) $\square$ |
| "강화학습은 AI 기술이다" | **조건화 = TD = 도파민** — 파블로프 $\text{CS→US}$, TD 오차 $\delta_t$, Schultz 도파민 RPE 가 *같은 수학*. 3분야가 170년에 걸쳐 독립적으로 발견한 하나의 원리 $\square$ |
| "습관은 의지의 문제다" | **두 개의 알고리즘** — 습관(모델 프리·선조체)과 목표 지향(모델 기반·PFC·해마)은 *다른 학습 시스템*. "자동 vs 의도" 가 아니라 계산 원리의 차이 $\square$ |
| "중독은 의지 박약이다" | **알고리즘 고장** — 중독 = 약물에 의한 *가치 함수 왜곡* + 모델 프리 과우세. 의지가 아니라 시스템 장악의 메커니즘 $\square$ |
| "참을성은 성격이다" | **할인 곡선의 기하학** — 지수 $\delta^t$ vs 쌍곡 $1/(1+kt)$. 쌍곡 할인의 *시간 선호 역전* 이 자기 통제 실패의 계산적 이유 $\square$ |
| "기대효용이 선택을 설명한다" | **인간이 어기는 공리** — 폰 노이만–모르겐슈테른 기대효용의 공리를, 사람은 *체계적으로* 위반. 전망 이론이 그 위반을 모형화 $\square$ |
| "더 느리게 생각하면 낫다" | **이중 과정의 한계** — 시스템 2(느림·분석)가 항상 더 좋은 것이 아닌 이유. 어떤 환경에서 시스템 1(빠름·자동)이 더 정확한가 $\square$ |
| "공정성은 도덕 감정이다" | **계산되는 공정성** — 최후통첩 게임에서 불공정한 제안의 거부 = 불평등 혐오의 *효용 항*. 신뢰·협력의 신경 기반(옥시토신·세로토닌) $\square$ |
| 원리 나열 | numpy/scipy 로 **Q-학습 수렴** · **Rescorla–Wagner 포화** · **쌍곡 vs 지수 할인 역전** · **전망 이론 가치 함수** · **최후통첩 불평등 혐오** 를 직접 구현해 알고리즘을 눈으로 확인 |

---

## 📌 Psyche 레이어 지도 — 선행과 창발

```
                          ┌──────────────── L2 (이 레포) ────────────────┐
[L1 neuromodulation] ─────┤                                              │
   도파민 RPE·기저핵 선택   │   🧠  Learning & Decision Distilled          │
[L0 information-prediction]┤   "인간은 합리적 ✗ → 가치 계산 어림법"        │
   베이즈 추론으로서 가치    │   "습관 = 모델 프리, 의지 ✗"                  │
[L2 memory] ──────────────┤   "조건화 = TD = 도파민, 하나의 수학"          │
[L2 attention-wm] ────────┤   (시너지: 기억·주의·감정)                    │
[L2 emotion-motivation] ──┘                                              │
                          └──────────────────────┬───────────────────────┘
                                                 │  가치 계산이 다시 쓰이는 곳
        ┌────────────────────────────────────────┼─────────────────────────────────┐
        ▼              ▼               ▼               ▼                ▼            ▼
[L5 free-will]    [L5 meaning]   [L6 prediction]  [AI Lab: RL]  [Phronesis: 결정]  [중독·습관]
 가치 계산이       의미 추구의      TD = 예측        최적 제어·     윤리적 의사결정    임상 응용
 자유의지로        가치 함수        원리의 구현      다중 에이전트   ·실천지(phronesis)
```

> ⚠️ **선행 학습**: 이 레포는 **neuromodulation-arousal-distilled** (L1 — 도파민 RPE, 기저핵 선택 회로) 를 **필수** 로 전제하며, **information-prediction-distilled** (L0 — 베이즈 추론으로서의 가치 학습) 를 강하게 권장합니다.

> 🤝 **L2 내부 시너지**: **memory-distilled** (기억이 가치 함수를 *어떻게* 저장하는가) · **attention-working-memory-distilled** (주의가 학습 신호를 *어떻게* 선택하는가) · **emotion-motivation-distilled** (감정이 가치 계산에 *어떻게* 개입하는가) — *가치를 표상·갱신·동기화하는 언어* 를 공유합니다.

> 🪜 **창발 (위 레이어가 이 레포를 다시 쓴다)**: Chapter 1~3 의 가치 계산은 **L5 free-will-agency** 에서 "자유의지" 와의 연결로, Chapter 5 의 할인·자기 통제는 **L5 meaning-mortality** 의 의미 추구가 갖는 가치 함수로, Chapter 2 의 TD 학습은 **L6 prediction-everywhere** 에서 예측 원리의 가장 강력한 구현으로 이어집니다. 그리고 **IQ AI Lab**(RL·최적 제어·다중 에이전트) 과 **IQ Phronesis Lab**(결정 이론·윤리적 의사결정·실천지) 이 매 챕터 말미에서 이 레포와 교차합니다.

> 🟡 **이 레포의 성격**: 여기서 다루는 핵심 — **가치 계산이 선택의 경험을 설명하는가**, **모델 프리/기반의 깔끔한 분리 가능성**, **편향의 적응성 평가** — 는 여전히 **진행 중인 신경과학·심리학·AI 영역** 입니다. 레포는 "정답" 이 아니라 **"가치를 계산하는 알고리즘과, 그것이 선택의 경험에 닿지 못하는 곳의 지도"** 를 제공합니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 시작하세요!

[![Ch1](https://img.shields.io/badge/🔹_Ch1-가치를_계산하는_마음-ec4899?style=for-the-badge)](./ch1-value-mind/01-value-based-decision.md)
[![Ch2](https://img.shields.io/badge/🔹_Ch2-RL과_조건화의_통합-ec4899?style=for-the-badge)](./ch2-rl-conditioning/01-pavlovian-conditioning.md)
[![Ch3](https://img.shields.io/badge/🔹_Ch3-모델_기반_vs_프리-ec4899?style=for-the-badge)](./ch3-model-based-free/01-model-based.md)
[![Ch4](https://img.shields.io/badge/🔹_Ch4-인지_편향·어림법-ec4899?style=for-the-badge)](./ch4-cognitive-biases/01-loss-aversion.md)
[![Ch5](https://img.shields.io/badge/🔹_Ch5-시간_할인-ec4899?style=for-the-badge)](./ch5-time-discounting/01-exponential-vs-hyperbolic.md)
[![Ch6](https://img.shields.io/badge/🔹_Ch6-사회적_결정·게임_이론-ec4899?style=for-the-badge)](./ch6-social-decision/01-prisoners-dilemma.md)
[![Ch7](https://img.shields.io/badge/🔹_Ch7-종합·계산-ec4899?style=for-the-badge)](./ch7-synthesis-tools/01-td-learning-implementation.md)

---

## 📚 전체 학습 지도

> 💡 각 챕터를 클릭하면 상세 문서 목록이 펼쳐집니다 · **총 34개 문서**

<br/>

### 🔹 Chapter 1: 가치를 계산하는 마음

> **핵심 질문:** 왜 선택은 어려운가 — 옵션 비교의 *계산 비용* 은 무엇인가? 폰 노이만–모르겐슈테른 기대효용의 공리를 인간은 *어디서* 어기는가? 시스템 1(빠름·자동)과 시스템 2(느림·분석)는 어떻게 다르며, 느린 생각이 *항상* 더 좋은 것은 아닌 이유는? 그리고 vmPFC·선조체·편도는 가치 계산에서 *어떻게* 협력하는가?

<details>
<summary><b>가치 기반 결정의 문제부터 뇌의 가치 시스템까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 원리·반례·검증 |
|------|---------------------|
| [01. 가치 기반 결정의 문제](./ch1-value-mind/01-value-based-decision.md) | **선택의 계산 비용** — 왜 옵션 비교가 어려운가. 공통 통화(common currency)로서의 가치, 차원 축소의 필요. 결정이 *계산* 이라는 관점의 출발 $\square$ |
| [02. 효용 이론](./ch1-value-mind/02-utility-theory.md) | **기대효용과 그 위반** — 폰 노이만–모르겐슈테른 공리(완비성·이행성·독립성). 인간이 *체계적으로* 어기는 공리들(앨레의 역설). 규범 vs 기술 $\square$ |
| [03. 이중 과정 이론](./ch1-value-mind/03-dual-process.md) | **시스템 1과 2** — 빠름·자동·감정적 vs 느림·의식적·분석적(Kahneman). 이중 과정의 근거와 한계, "느린 생각" 이 항상 낫지 않은 이유 $\square$ |
| [04. 뇌의 가치 시스템](./ch1-value-mind/04-brain-value-system.md) | **가치의 신경 회로** — vmPFC(통합)·선조체(예측 오차)·편도(현저성)의 협력. 가치가 *어디서* 계산되고 비교되는가 $\square$ |

</details>

<br/>

### 🔹 Chapter 2: 강화학습과 조건화 — 하나의 수학

> **핵심 질문:** 파블로프 조건화의 시간적 구조(CS·US·CR)를 Rescorla–Wagner 는 *어떻게* 수량화하는가? 스키너의 조작적 조건화는 어떤 알고리즘인가? TD 학습은 *왜* 파블로프와 조작적을 하나로 묶는 열쇠인가? Schultz 의 도파민 발화가 TD 오차의 신경 구현임은 어떻게 밝혀졌는가? 그리고 인간 RL 은 AI RL 과 *어떻게* 다른가?

<details>
<summary><b>파블로프 조건화부터 인간 RL 의 특성까지 (6개 문서)</b></summary>

<br/>

| 문서 | 핵심 원리·반례·검증 |
|------|---------------------|
| [01. 파블로프 조건화의 수학](./ch2-rl-conditioning/01-pavlovian-conditioning.md) | **Rescorla–Wagner** — $\Delta V = \alpha\beta(\lambda - V)$. CS 의 연상 강도가 포화 곡선으로 수렴. 블로킹·과잉기대가 *예측 오차* 임을 드러냄 $\square$ |
| [02. 조작적 조건화](./ch2-rl-conditioning/02-operant-conditioning.md) | **스키너의 알고리즘** — 강화·처벌·소거. 행동→결과의 가치 매핑. 강화 스케줄과 행동 빈도의 함수 관계 $\square$ |
| [03. TD 학습 — 통합의 열쇠](./ch2-rl-conditioning/03-td-learning.md) | **시간차 오차** — $\delta_t = R_t + \gamma V(s_{t+1}) - V(s_t)$. Rescorla–Wagner 가 *1-스텝 TD* 의 특수 경우임을 증명. 파블로프와 조작적의 통합 $\square$ |
| [04. 도파민과 TD 오차](./ch2-rl-conditioning/04-dopamine-td-error.md) | **Schultz 의 발견** — VTA 발화 ↑ = $\delta>0$, ↓ = $\delta<0$. 보상 예측 오차(RPE)의 신경 구현(→ neuromodulation). 보상 전이 현상 $\square$ |
| [05. 모델 프리 학습](./ch2-rl-conditioning/05-model-free-learning.md) | **Q-학습·SARSA** — 경험으로부터 직접 가치 함수 갱신. on-policy vs off-policy. 세계 모델 없이 작동하는 빠른 실행 $\square$ |
| [06. 인간 강화학습의 특성](./ch2-rl-conditioning/06-human-rl.md) | **인간 RL vs AI RL** — 샘플 효율성·전이 학습·추상적 보상의 차이. 어느 쪽이 더 나은가가 아니라 *어떻게 다른가*(표 정리) $\square$ |

</details>

<br/>

### 🔹 Chapter 3: 모델 기반 vs 모델 프리

> **핵심 질문:** 모델 기반 학습은 세계 모델을 *어떻게* 만들고 계획하는가 — 느리지만 유연한 이유는? 모델 프리는 *왜* 빠르지만 경직되며, 습관의 알고리즘인가? PFC·해마(모델 기반)와 선조체·기저핵(모델 프리)의 신경 분리는? 어떤 조건에서 행동이 모델 프리로 이전(습관 형성)되며, 중독은 *왜* 모델 프리의 과도한 우세이고, 자기 통제는 두 시스템의 어떤 갈등인가?

<details>
<summary><b>모델 기반 학습부터 자기 통제까지 (6개 문서)</b></summary>

<br/>

| 문서 | 핵심 원리·반례·검증 |
|------|---------------------|
| [01. 모델 기반 학습](./ch3-model-based-free/01-model-based.md) | **세계 모델 + 계획** — 상태 전이 모델을 구축해 시뮬레이션으로 평가. 느린 실행, 높은 유연성. 새 목표에 즉시 적응 $\square$ |
| [02. 모델 프리 학습](./ch3-model-based-free/02-model-free.md) | **직접 가치 매핑 — 습관의 알고리즘** — 캐시된 $Q$ 값을 직접 조회. 빠른 실행, 낮은 유연성. 환경 변화에 둔감 $\square$ |
| [03. 두 시스템의 신경 기반](./ch3-model-based-free/03-two-systems-neural.md) | **PFC·해마 vs 선조체** — Daw (2011)의 fMRI: 두 시스템의 분리된 예측 오차 신호. 행동이 둘의 *가중 혼합* 임을 증명 $\square$ |
| [04. 습관의 형성](./ch3-model-based-free/04-habit-formation.md) | **모델 프리로의 이전** — 반복·안정 환경에서 통제가 선조체로 이동. 결과 가치 절하(devaluation) 실험이 습관을 정의 $\square$ |
| [05. 중독 — 모델 프리의 과도한 우세](./ch3-model-based-free/05-addiction.md) | **알고리즘 고장** — 약물이 도파민 RPE 를 *직접* 자극해 가치 함수 왜곡 + 습관 시스템 장악. 의지가 아니라 메커니즘 $\square$ |
| [06. 자기 통제 — 두 시스템의 갈등](./ch3-model-based-free/06-self-control.md) | **PFC 의 억제** — 모델 기반이 모델 프리 충동을 억제. 인지 부하·피로·스트레스에서 *언제* 억제가 실패하는가 $\square$ |

</details>

<br/>

### 🔹 Chapter 4: 인지 편향 — 어림법의 해부

> **핵심 질문:** 손실이 이득보다 2배 크게 느껴지는 *진화적* 이유는? 가용성 어림법은 *왜* 공포와 통계를 분리시키는가? 닻 내리기는 협상·가격에서 어떤 함의를 갖는가? 확증 편향은 베이즈 갱신의 *선택적* 적용인가? 그리고 각 편향은 *어떤 환경* 에서 적응적인가 — 생태적 합리성의 관점에서 편향은 실패가 아니라 어림법인가?

<details>
<summary><b>손실 회피부터 편향을 어림법으로까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 원리·반례·검증 |
|------|---------------------|
| [01. 손실 회피](./ch4-cognitive-biases/01-loss-aversion.md) | **전망 이론** — $v(x)$ 가 손실 영역에서 $\lambda\approx2.25$ 배 가파름. 준거점 의존·민감도 체감. 손실 회피의 진화적 설명 $\square$ |
| [02. 가용성 어림법](./ch4-cognitive-biases/02-availability-heuristic.md) | **떠오름 = 확률?** — 쉽게 인출되는 사례를 더 가능하다고 판단. 공포(상어·비행기)와 통계(심장병·자동차)의 분리. 빈도 추정의 지름길 $\square$ |
| [03. 닻 내리기](./ch4-cognitive-biases/03-anchoring.md) | **초기값의 중력** — 무관한 초기 정보가 추정을 끌어당김. 불충분한 조정. 협상·가격 책정·법정 양형에서의 함의 $\square$ |
| [04. 확증 편향](./ch4-cognitive-biases/04-confirmation-bias.md) | **선택적 베이즈** — 기존 믿음을 지지하는 증거만 탐색·가중. 갱신의 비대칭. 가설 검정 vs 가설 보호 $\square$ |
| [05. 편향을 어림법으로](./ch4-cognitive-biases/05-biases-as-heuristics.md) | **생태적 합리성** — 각 편향이 *어떤 환경 통계* 에서 적응적인가(Gigerenzer). "빠르고 검소한" 어림법의 정확성. 비합리의 재평가 $\square$ |

</details>

<br/>

### 🔹 Chapter 5: 시간 할인 — 미래는 작게 보인다

> **핵심 질문:** 경제학은 *왜* 지수 할인을 가정하며, 인간은 *왜* 쌍곡 할인을 보이는가? 현재 편향("지금 당장" 의 과도한 가중)은 자기 통제 실패의 *계산적* 이유인가? 즉각 보상(복측 선조체)과 지연 보상(PFC)의 신경 갈등은? 그리고 사전 확약·제도적 설계가 *왜* 작동하는가 — Ulysses 의 계약은 어떤 알고리즘인가?

<details>
<summary><b>지수 vs 쌍곡 할인부터 자기 통제 전략까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 원리·반례·검증 |
|------|---------------------|
| [01. 지수 할인 vs 쌍곡 할인](./ch5-time-discounting/01-exponential-vs-hyperbolic.md) | **두 할인 함수** — 지수 $\delta^t$(시간 일관) vs 쌍곡 $1/(1+kt)$(현재 과중). 왜 인간은 쌍곡인가, 시간 선호 역전의 기하학 $\square$ |
| [02. 현재 편향](./ch5-time-discounting/02-present-bias.md) | **"지금" 의 프리미엄** — $\beta\delta$ 모형(준쌍곡). 사전엔 큰 지연 보상, 순간엔 작은 즉각 보상. 자기 통제 실패의 계산적 정의 $\square$ |
| [03. 할인 편향의 신경 기반](./ch5-time-discounting/03-discounting-neural.md) | **두 시스템의 시간** — 즉각 보상(복측 선조체·변연계) vs 지연 보상(외측 PFC)의 경쟁(McClure 2004). 충동의 신경 서명 $\square$ |
| [04. 자기 통제 전략](./ch5-time-discounting/04-self-control-strategies.md) | **사전 확약의 논리** — Ulysses 의 계약·제도적 설계·환경 구조화가 *왜* 작동하는가. 미래 자아를 위한 현재 자아의 구속 $\square$ |

</details>

<br/>

### 🔹 Chapter 6: 사회적 결정과 게임 이론

> **핵심 질문:** 반복 게임에서 협력은 *어떻게* 창발하는가(팃포탯)? 최후통첩 게임에서 불공정한 제안을 거부하는 것은 *왜* 비합리가 아니라 불평등 혐오의 효용인가? 신뢰 게임에서 옥시토신·세로토닌은 어떤 역할을 하는가? 그리고 사회적 학습 — 타인의 결정에서 가치를 *추론* 하는 관찰 학습은 어떤 알고리즘인가?

<details>
<summary><b>죄수의 딜레마부터 사회적 학습까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 원리·반례·검증 |
|------|---------------------|
| [01. 죄수의 딜레마와 협력](./ch6-social-decision/01-prisoners-dilemma.md) | **협력의 창발** — 1회 게임의 배신 균형 vs 반복 게임의 협력. 팃포탯의 견고성(Axelrod). 그림자 미래·보복·용서 $\square$ |
| [02. 공정성과 뇌](./ch6-social-decision/02-fairness-brain.md) | **불평등 혐오** — 최후통첩 게임의 불공정 제안 거부. 거부 = 손해를 감수한 *효용 항*(Fehr–Schmidt). 섬엽의 혐오 신호 $\square$ |
| [03. 신뢰와 보상](./ch6-social-decision/03-trust-reward.md) | **신뢰의 신경화학** — 신뢰 게임에서 옥시토신이 신뢰 투자를 증가. 세로토닌과 사회적 처벌. 신뢰의 가치 계산 $\square$ |
| [04. 사회적 학습](./ch6-social-decision/04-social-learning.md) | **관찰로부터의 가치** — 모방·관찰 학습. 타인의 선택을 *역강화학습* 으로 읽어 보상 함수 추론. 사회적 RPE $\square$ |

</details>

<br/>

### 🔹 Chapter 7: 종합 · 계산

> **핵심 질문:** Q-학습으로 가치 함수의 수렴을 *어떻게* 시각화하는가? 쌍곡 vs 지수 할인의 시간 선호 역전을 어떻게 시뮬레이션하는가? 손실 회피·가용성·닻 내리기를 어떤 확률 모델로 재현하는가? 최후통첩 게임의 불평등 혐오 모형으로 행동을 어떻게 예측하는가? 그리고 종합 — "가치 계산의 알고리즘" 과 "선택한다는 경험" 의 간극은 어디인가?

<details>
<summary><b>TD 학습 구현부터 종합까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 원리·반례·검증 |
|------|---------------------|
| [01. TD 학습 구현](./ch7-synthesis-tools/01-td-learning-implementation.md) | **Q-학습 + 수렴** — 간단한 환경에서 $\epsilon$-greedy 탐색, TD 갱신으로 가치 함수 수렴 시각화. 학습률·할인의 효과(Python) $\square$ |
| [02. 쌍곡 vs 지수 할인 시뮬레이션](./ch7-synthesis-tools/02-discounting-simulation.md) | **시간 선호 역전** — 두 할인 함수의 교차점에서 선호가 뒤집히는 순간을 재현. 사전 확약의 수치적 논거(Python) $\square$ |
| [03. 인지 편향 시뮬레이션](./ch7-synthesis-tools/03-bias-simulation.md) | **확률 모델** — 전망 이론 가치 함수, 가용성·닻 내리기의 베이즈 왜곡 모형. 편향의 정량적 재현(Python) $\square$ |
| [04. 최후통첩 게임 시뮬레이션](./ch7-synthesis-tools/04-ultimatum-simulation.md) | **불평등 혐오 모형** — Fehr–Schmidt 효용으로 제안·거부 행동 예측. 공정성 파라미터의 효과(Python) $\square$ |
| [05. 종합](./ch7-synthesis-tools/05-synthesis.md) | **알고리즘과 경험의 간극** — RL·할인·편향·게임을 한 지도로. "가치 계산" 이 "선택한다는 경험" 을 설명 못 하는 지점. L5 free-will 로의 발사대 |

</details>

---

> 🆕 **2026-06 최신 업데이트**: Ch2-01 의 Rescorla–Wagner 를 블로킹·과잉기대 예측과 함께 *1-스텝 TD* 동형 증명으로 강화, Ch2-04 의 도파민 RPE 를 Schultz (1997) 의 보상 전이 패러다임으로 명시, Ch3-03 의 두 시스템을 Daw (2011) 의 가중 혼합 fMRI 증거로 정렬, Ch4-01 의 손실 회피를 $\lambda\approx2.25$ 전망 이론 가치 함수로 수치화, Ch5-02 의 현재 편향을 $\beta\delta$ 준쌍곡 모형으로 명시, Ch6-02 의 불평등 혐오를 Fehr–Schmidt 효용으로 보강 — **10-섹션 Principle → Boundary → Experience 골격이 전체 34개 문서에서 일관** 됩니다.

## 📐 문서 형식 — Principle → Boundary → Experience

모든 문서는 **Psyche 표준 10-섹션** 으로 작성되고, 마지막 세 단(Principle · Boundary · Experience)으로 종결됩니다.

| # | 섹션 | 내용 |
|:-:|------|------|
| 1 | 🎯 **핵심 질문** | 어떤 학습/결정 현상을, 어떤 가치 계산 원리에서 설명하나 |
| 2 | 🌍 **어디서 마주치나** | 이 원리가 작동하는 장면(중독·협상·습관·금융) |
| 3 | 🔍 **직관의 함정** | "인간은 합리적"·"습관은 의지로 바꾼다" 같은 오해 |
| 4 | ⚙️ **알고리즘 분석** | TD 학습·모델 기반/프리·할인·편향을 *단계별* 로 |
| 5 | 🧪 **실험 증거** | Schultz·Kahneman·Tversky·Daw 의 실험이 이론을 어떻게 지지하나 |
| 6 | 🌉 **설명적 간극** | 가치 계산이 "선택한다는 경험" 을 설명 못 하는 지점 |
| 7 | 🧬 **횡단 원리** | 예측·자기참조가 결정에서 어떻게 나타나나 |
| 8 | 🪞 **1인칭** | 선택·후회·습관에 끌림이 *경험으로서* 어떻게 느껴지나 |
| 9 | 📐 **예측·반증** | 이 결정 이론이 내놓는 반증 가능한 예측 |
| 10 | 🤔 **다음 질문** | 다음 문서/레이어로의 연결 |

```
🧩 Principle  — 이 학습/결정 알고리즘이 가치를 어떻게 계산하는가
🌉 Boundary   — 가치 계산이 "선택한다는 경험" 을 설명 못 하는 지점
🪞 Experience — 선택·습관·후회가 1인칭으로 어떻게 경험되는가
```

> 📚 **연습문제 총 102개** (34 문서 × 3): **기초 / 심화 / 논문 비평** 3-tier, 모두 `<details>` 펼침 해설. 기대효용 공리 위반의 손 계산부터 TD 오차 갱신, 쌍곡 할인의 역전 시점, 전망 이론 가치 함수, 최후통첩 균형까지 단계적 심화.
>
> 🧮 **수치 실험 총 24개** (`### 실험 N` 형식): Python 3 + numpy + scipy + matplotlib. Q-학습 수렴 · Rescorla–Wagner 포화 · 지수 vs 쌍곡 할인 역전 · 전망 이론 · 최후통첩 불평등 혐오. 모든 코드 블록은 실행 검증을 거쳤습니다.
>
> 🧭 **푸터 네비게이션**: 각 문서 하단에 `◀ 이전 / 📚 README / 다음 ▶` 링크. 챕터 경계에서도 다음 챕터 첫 문서로 연결.

---

## 🏆 핵심 결과 인덱스

이 레포에서 **완전한 알고리즘 분석** 또는 **scipy/numpy 검증** 을 제공하는 대표 결과 모음입니다. 각 문서에서 $\square$ 로 종결되는 분석 또는 `results/` 하의 그림을 확인할 수 있습니다.

| 결과 | 서술 | 출처 문서 |
|------|------|----------|
| **조건화 = TD = 도파민** | $\text{CS→US}$, $\delta_t$, VTA 발화의 동일성 | [Ch2-03](./ch2-rl-conditioning/03-td-learning.md), [Ch2-04](./ch2-rl-conditioning/04-dopamine-td-error.md) |
| **Rescorla–Wagner = 1-스텝 TD** | $\Delta V = \alpha\beta(\lambda-V)$ 포화 곡선 | [Ch2-01](./ch2-rl-conditioning/01-pavlovian-conditioning.md) |
| **모델 프리 vs 모델 기반** | Q-학습 vs 계획, 선조체 vs PFC·해마 | [Ch3-01](./ch3-model-based-free/01-model-based.md), [Ch3-02](./ch3-model-based-free/02-model-free.md) |
| **두 시스템의 가중 혼합** | Daw (2011) fMRI: 분리된 예측 오차 | [Ch3-03](./ch3-model-based-free/03-two-systems-neural.md) |
| **중독 = 모델 프리 과우세** | 가치 함수 왜곡 + 습관 시스템 장악 | [Ch3-05](./ch3-model-based-free/05-addiction.md) |
| **손실 회피 $\lambda\approx2.25$** | 전망 이론 가치 함수, 준거점 의존 | [Ch4-01](./ch4-cognitive-biases/01-loss-aversion.md) |
| **편향 = 생태적 어림법** | 각 편향의 적응적 환경(Gigerenzer) | [Ch4-05](./ch4-cognitive-biases/05-biases-as-heuristics.md) |
| **시간 선호 역전** | 쌍곡 $1/(1+kt)$ 의 선호 뒤집힘 | [Ch5-01](./ch5-time-discounting/01-exponential-vs-hyperbolic.md) |
| **현재 편향 $\beta\delta$** | 준쌍곡 모형, 자기 통제 실패 | [Ch5-02](./ch5-time-discounting/02-present-bias.md) |
| **불평등 혐오** | Fehr–Schmidt 효용, 불공정 거부 | [Ch6-02](./ch6-social-decision/02-fairness-brain.md) |
| **팃포탯의 견고성** | 반복 게임 협력 창발(Axelrod) | [Ch6-01](./ch6-social-decision/01-prisoners-dilemma.md) |
| **Q-학습 수렴** | $\epsilon$-greedy + TD 갱신 시각화(Python) | [Ch7-01](./ch7-synthesis-tools/01-td-learning-implementation.md) |
| **할인 역전 시뮬레이션** | 두 할인 함수의 교차·선호 역전(Python) | [Ch7-02](./ch7-synthesis-tools/02-discounting-simulation.md) |
| **알고리즘과 경험의 간극** | 가치 계산이 선택의 경험에 닿지 못함 | [Ch7-05](./ch7-synthesis-tools/05-synthesis.md) |

> 💡 **챕터별 문서·결과 수** (목표):
>
> | 챕터 | 문서 수 | $\square$ 분석 | 수치 실험 | 연습문제 |
> |------|---------|---------------|-----------|----------|
> | Ch1 가치를 계산하는 마음 | 4 | 52 | 4 | 12 |
> | Ch2 RL과 조건화의 통합 | 6 | 23 | 3 | 18 |
> | Ch3 모델 기반 vs 프리 | 6 | 7 | 2 | 18 |
> | Ch4 인지 편향·어림법 | 5 | 12 | 2 | 15 |
> | Ch5 시간 할인 | 4 | 21 | 4 | 12 |
> | Ch6 사회적 결정·게임 이론 | 4 | 20 | 3 | 12 |
> | Ch7 종합·계산 | 5 | 27 | 6 | 15 |
> | **합계** | **34** | **162** | **24** | **102** |
>
> 연습문제는 문서당 3개 (기초/심화/논문 비평, 모두 `<details>` 해설) 로 총 **102개**, 수치 실험은 `### 실험 N` 형식의 실행 가능한 Python 코드로 총 **24개** 입니다 (모두 실행 검증 완료).

---

## 💻 실험 환경

모든 챕터의 검증은 아래 환경에서 재현 가능합니다 (GPU 불필요 — 순수 numpy/scipy 기반).

```bash
# requirements.txt
numpy==1.26.0
scipy==1.11.0
matplotlib==3.8.0
pandas==2.1.0       # 시행 로그·보상 이력 정리
jupyter==1.0.0
```

```bash
# 환경 설치 (CPU only, 1분 내)
pip install numpy==1.26.0 scipy==1.11.0 matplotlib==3.8.0 pandas==2.1.0 jupyter==1.0.0

jupyter notebook
```

```python
# 대표 실험 ① — TD 학습(Q-학습): 가치 함수의 수렴 (Ch2-05, Ch7-01)
import numpy as np

def q_learning(env_size=5, n_episodes=500, alpha=0.1, gamma=0.9, epsilon=0.1):
    """경험으로부터 직접 가치 함수를 갱신한다 — 모델 없이."""
    Q = np.zeros((env_size, 2))           # 상태 × 행동
    rewards = []
    rng = np.random.default_rng(0)
    for _ in range(n_episodes):
        state, total = 0, 0.0
        while state < env_size - 1:
            action = rng.integers(2) if rng.random() < epsilon else int(np.argmax(Q[state]))
            step = 1 if action == 1 else -1
            next_state = min(max(state + step, 0), env_size - 1)   # [0, env_size-1] 로 클램프
            reward = 1.0 if next_state == env_size - 1 else 0.0
            delta = reward + gamma * np.max(Q[next_state]) - Q[state, action]   # TD 오차
            Q[state, action] += alpha * delta
            state, total = next_state, total + reward
        rewards.append(total)
    return Q, rewards

Q, hist = q_learning()
print(f"수렴한 가치 함수:\n{Q.round(2)}")
# → 목표에 가까운 상태일수록 높은 가치: TD 오차가 보상을 거꾸로 전파한다

# ─────────────────────────────────────────────
# 대표 실험 ② — Rescorla–Wagner 포화 (Ch2-01)
#   ΔV = αβ(λ − V) → V 가 λ 로 수렴, 1-스텝 TD 와 동형
#
# 대표 실험 ③ — 인지 편향: 전망 이론 가치 함수 (Ch4-01, Ch7-03)
#   v(x)=x^α (x≥0), −λ(−x)^β (x<0) → 손실이 ~2.25배 가파름
#
# 대표 실험 ④ — 최후통첩 게임: 불평등 혐오 (Ch6-02, Ch7-04)
#   Fehr–Schmidt 효용으로 불공정 제안의 거부를 예측
```

```python
# 대표 실험 ② — 쌍곡 vs 지수 할인: 시간 선호 역전 (Ch5-01, Ch7-02)
import numpy as np

def hyperbolic(delay, k=0.20):   return 1.0 / (1.0 + k * delay)
def exponential(delay, d=0.95):  return d ** delay

# 작은 즉각 보상 vs 큰 지연 보상 — 결정 시점만 다르게
small, big, gap = 10.0, 15.0, 4          # big 은 small 보다 gap 만큼 늦게
for decide_now in (0, 6):                # 지금 결정 vs 6일 뒤 결정
    vs = small * hyperbolic(decide_now)
    vb = big   * hyperbolic(decide_now + gap)
    choice = "큰 지연 보상" if vb > vs else "작은 즉각 보상"
    print(f"결정 시점 t={decide_now}:  작은={vs:5.2f}  큰={vb:5.2f}  →  {choice}")
# → 멀리서 보면 큰 지연 보상, 가까이서 보면 작은 즉각 보상: 선호가 역전된다
#   ⇒ 자기 통제 실패의 계산적 이유 · 사전 확약(Ulysses)이 효과적인 까닭
```

---

## 🗺️ 추천 학습 경로

<details>
<summary><b>🟢 "가치 계산의 직관을 빠르게 잡고 싶다" — 입문 투어 (1주, 약 10~12시간)</b></summary>

<br/>

```
Day 1  Ch1-01  가치 기반 결정의 문제
       Ch1-03  이중 과정 이론
Day 2  Ch2-03  TD 학습 — 통합의 열쇠
       Ch2-04  도파민과 TD 오차
Day 3  Ch3-02  모델 프리 학습 (습관)
       Ch3-05  중독 — 모델 프리 과우세
Day 4  Ch4-01  손실 회피
       Ch4-05  편향을 어림법으로
Day 5  Ch5-01  지수 vs 쌍곡 할인
       Ch5-04  자기 통제 전략
Day 6  Ch6-02  공정성과 뇌
       Ch7-01  TD 학습 구현
Day 7  Ch3-06  자기 통제 — 두 시스템의 갈등
       Ch7-05  종합
```

</details>

<details>
<summary><b>🟡 "알고리즘을 정복한다" — 이론 집중 (2주, 약 22~26시간)</b></summary>

<br/>

```
1주차 — 가치·조건화·두 시스템
  Day 1  Ch1 전체            가치 문제·효용·이중 과정·뇌 회로
  Day 2  Ch2-01~03           Rescorla–Wagner + 조작적 + TD
  Day 3  Ch2-04~06           도파민 RPE + 모델 프리 + 인간 RL
  Day 4  Ch3-01~03           모델 기반·프리 + 신경 기반
  Day 5  Ch3-04~06           습관 + 중독 + 자기 통제
  Day 6  Ch4-01~03           손실 회피 + 가용성 + 닻 내리기
  Day 7  Ch4-04~05           확증 편향 + 생태적 합리성

2주차 — 할인·사회적 결정·종합
  Day 1  Ch5-01~02           지수/쌍곡 + 현재 편향
  Day 2  Ch5-03~04           할인 신경 기반 + 자기 통제 전략
  Day 3  Ch6-01~02           죄수의 딜레마 + 공정성
  Day 4  Ch6-03~04           신뢰·보상 + 사회적 학습
  Day 5  Ch7-01~02           TD 구현 + 할인 시뮬레이션
  Day 6  Ch7-03~04           편향 + 최후통첩 시뮬레이션
  Day 7  Ch7-05              종합
```

</details>

<details>
<summary><b>🔴 "가치 계산의 과학을 완전 정복한다" — 전체 정복 (7주, 약 35~45시간 + 실험 재현 10~12시간)</b></summary>

<br/>

```
1주차  Chapter 1 — 가치를 계산하는 마음
        → 결정을 계산으로 보는 관점
        → 기대효용 공리와 그 위반
        → 시스템 1/2 와 가치의 신경 회로

2주차  Chapter 2 — RL과 조건화의 통합
        → Rescorla–Wagner = 1-스텝 TD 증명
        → TD 오차 = 도파민 RPE 연결
        → 인간 RL vs AI RL 비교표

3주차  Chapter 3 — 모델 기반 vs 프리
        → 두 학습 알고리즘의 계산적 이점·한계
        → 습관 형성·devaluation 실험
        → 중독·자기 통제의 메커니즘

4주차  Chapter 4 — 인지 편향
        → 전망 이론 가치 함수 손 분석
        → 가용성·닻 내리기·확증 편향
        → 생태적 합리성으로의 재평가

5주차  Chapter 5 — 시간 할인
        → 지수 vs 쌍곡 할인 유도
        → 시간 선호 역전·현재 편향
        → 사전 확약의 알고리즘

6주차  Chapter 6 — 사회적 결정·게임 이론
        → 죄수의 딜레마·팃포탯
        → 불평등 혐오·신뢰의 신경화학
        → 사회적 학습·역강화학습

7주차  Chapter 7 — 종합·계산
        → Q-학습·할인·전망 이론 직접 구현
        → 최후통첩 불평등 혐오 시뮬레이션
        → "알고리즘과 경험의 간극" 종합 + 위 레이어로의 다리
```

</details>

---

## 🔗 연관 레포지토리

| 레포 | 주요 내용 | 연관 챕터 |
|------|----------|-----------|
| [neuromodulation-arousal-distilled](https://github.com/iq-ai-lab) | 도파민 RPE · 기저핵 선택 회로 | **Ch2 전체, Ch3-05** (도파민·선조체) — **필수 선행 (L1)** |
| [information-prediction-distilled](https://github.com/iq-ai-lab) | 베이즈 추론 · 예측 부호화 | **Ch2, Ch4-04** (가치 학습 = 추론) — 권장 선행 (L0) |
| [memory-distilled](https://github.com/iq-ai-lab) | 기억 · 가치 함수의 저장 | **Ch3** (모델 기반의 기억) — 시너지 (L2) |
| [attention-working-memory-distilled](https://github.com/iq-ai-lab) | 주의 · 학습 신호 선택 | **Ch1, Ch4** (주의가 가치 계산에) — 시너지 (L2) |
| [emotion-motivation-distilled](https://github.com/iq-ai-lab) | 감정 · 동기와 가치 | **Ch1-04, Ch6** (감정의 가치 개입) — 시너지 (L2) |
| [free-will-agency-distilled](https://github.com/iq-ai-lab) | 자유의지 · 행위 주체성 | **Ch7-05** (가치 계산과 자유의지) — 창발 (L5) |
| [meaning-mortality-distilled](https://github.com/iq-ai-lab) | 의미 추구의 가치 함수 | **Ch5** (의미와 할인) — 창발 (L5) |
| [prediction-everywhere](https://github.com/iq-ai-lab) | 예측 원리의 보편성 | **Ch2** (TD = 예측의 구현) — 창발 (L6) |

> 💡 이 레포는 **"인간은 합리적이 아니라, 제한된 자원 안에서 가치를 계산한다"** 에 집중합니다. L1 의 **neuromodulation-arousal**(도파민 RPE·기저핵)을 먼저 익히면 Chapter 2(조건화·TD)·Chapter 3(모델 기반/프리)이 자연스럽습니다. 그리고 이 레포에서 만난 가치 계산·습관·할인·사회적 결정은 위 레이어(**L5 free-will · L5 meaning · L6 prediction**)와 **IQ AI Lab**(RL·최적 제어) · **IQ Phronesis Lab**(결정 이론·실천지)에서 *다시, 더 깊게* 쓰입니다.

---

## 📖 Reference

### 🏛️ 결정과 효용의 토대
- **Theory of Games and Economic Behavior** (von Neumann & Morgenstern, 1944) — 기대효용 공리
- **"Prospect Theory: An Analysis of Decision under Risk"** (Kahneman & Tversky, 1979) — 전망 이론 원전
- **Thinking, Fast and Slow** (Daniel Kahneman, 2011) — 이중 과정·인지 편향의 정전

### 🔬 강화학습과 조건화
- **Reinforcement Learning: An Introduction** (Sutton & Barto, 2018) — RL 의 표준 교과서
- **"A Theory of Pavlovian Conditioning"** (Rescorla & Wagner, 1972) — 예측 오차 학습의 원전
- **"A Neural Substrate of Prediction and Reward"** (Schultz, Dayan & Montague, 1997, *Science*) — 도파민 = TD 오차

### 🧠 모델 기반/프리와 중독
- **"Model-Based Influences on Humans' Choices and Striatal Prediction Errors"** (Daw et al., 2011, *Neuron*) — 두 시스템 분리의 fMRI 증거
- **"The Role of Learning in the Operation of Motivational Systems"** (Dickinson & Balleine, 2002) — devaluation·습관
- **Behave** (Robert Sapolsky, 2017) — 행동의 신경·진화·사회적 층위

### 🌀 할인·사회적 결정
- **"Separate Neural Systems Value Immediate and Delayed Monetary Rewards"** (McClure et al., 2004, *Science*) — 할인의 신경 기반
- **"A Theory of Fairness, Competition, and Cooperation"** (Fehr & Schmidt, 1999, *QJE*) — 불평등 혐오
- **The Evolution of Cooperation** (Robert Axelrod, 1984) — 팃포탯·반복 게임

---

<div align="center">

**🧠 The Knowledge Pentad**

*Psyche 의 모든 문서는 가치 계산이 제 자리를 얻는 다섯 가지 방식으로 검증된다 —*

**🧩 Compute** (가치를 알고리즘으로 계산하는가) · **🔬 Ground** (신경·실험 증거에 닿는가) · **🌉 Boundary** (설명적 간극에서 정직한가) · **🪞 Experience** (선택의 경험을 지우지 않는가) · **📐 Falsify** (반증 가능한 예측을 내놓는가)

<br/>

**⭐️ 도움이 되셨다면 Star 를 눌러주세요!**

Made with 🧠 by [IQ AI Lab](https://github.com/iq-ai-lab) · **Psyche** Layer 2

<br/>

***Explain it, don't explain it away. 설명하되, 경험을 지우지 않는다.***

<br/>

*"두 옵션 중 하나를 '그냥 골랐다' 고 느끼는 것과 — 그 선택을 모델 프리 가치와 모델 기반 계획으로 분리하고 · 조건화·TD·도파민이 하나의 수학(Schultz)임을 보이며 · 인지 편향이 오류가 아니라 제한된 자원의 어림법임을(Kahneman–Tversky) 긋고 · 쌍곡 할인의 시간 선호 역전으로 자기 통제 실패를 계산하며 · 불평등 혐오로 공정성을(Fehr–Schmidt) 모형화하되 — 그 모든 알고리즘이 함께도 닿지 못하는 '선택한다는 경험' 의 핵심을 정직하게 표시하는 것은 다르다."*

</div>
