---
title: "머신러닝 7: 학습 이론"
date: 2026-12-16 11:07:00 +0900
section: fundamentals
subject: 머신러닝
tags: [machine learning, CS229]
---

> 이 게시글은 Stanford Online 강의를 듣고 노트한 자료를 가지고 AI를 이용해 정리한 게시글입니다. 불충분한 노트 일부에 대하여 AI가 내용을 보충했을 수 있습니다. 강의는 Stanford CS229 Machine Learning, Autumn 2018(https://youtube.com/playlist?list=PLoROMvodv4rMiGQp3WXShtMGgzqpfVfbU)에 해당합니다.

## Summary

학습 알고리즘은 유한한 데이터로 파라미터를 추정하는 추정기이므로 그 결과에는 편향과 분산이 있다. 일반화 오차는 근사 오차와 추정 오차와 줄일 수 없는 오차로 나뉜다. 경험적 위험을 최소화한 가설이 실제로도 좋다는 것은 합집합 한계와 호에프딩 부등식으로 보일 수 있다. 가설이 $k$개일 때 일반화 오차는 높은 확률로 최선의 가설보다 $2\sqrt{\frac{1}{2m}\log\frac{2k}{\delta}}$ 이상 나빠지지 않는다.

## 1 설정

데이터 $(x, y)$는 어떤 분포 $D$에서 독립적으로 뽑힌다고 가정한다. 여기서 $D$가 가우시안일 필요는 없다. 중요한 것은 학습 데이터와 시험 데이터가 같은 분포 $D$에서 서로 독립적으로 뽑혔다는 것이다(IID).

학습 알고리즘은 표본 데이터를 받아 가설 $\hat{h}$나 파라미터 $\hat{\theta}$를 내놓는 추정기(estimator)이다. 같은 분포에서 다른 데이터를 뽑으면 다른 $\hat{\theta}$가 나오므로 $\hat{\theta}$는 확률 변수이다.

## 2 추정기의 편향과 분산

같은 분포에서 데이터 세트를 여러 번 새로 뽑아 각각 학습했다고 하자. 그러면 $\hat{\theta}$들이 파라미터 공간에 흩어진다.

- **편향**: $\hat{\theta}$들의 평균이 참값 $\theta^{\ast}$에서 얼마나 떨어져 있는가. 데이터 크기와 관계없이 $\mathbb{E}[\hat{\theta}] = \theta^{\ast}$이면 비편향 추정기(unbiased estimator)라 한다.
- **분산**: $\hat{\theta}$들이 얼마나 넓게 퍼져 있는가.

데이터가 무한히 많아지면($m \to \infty$) 좋은 추정기는 다음 두 성질을 갖는다.

- $\text{Var}[\hat{\theta}] \to 0$: 분산이 0으로 줄어든다. 줄어드는 속도를 통계적 효율(statistical efficiency)이라 한다.
- $\hat{\theta} \to \theta^{\ast}$: 참값으로 수렴한다. 이런 알고리즘을 일치(consistent) 추정기라 한다.

분산을 줄이는 방법은 데이터를 늘리는 것과 6편의 정규화가 있다. 정규화는 편향을 조금 늘리는 대신 분산을 크게 줄인다.

## 3 오차의 분해

다음 세 가설을 구분한다.

| 기호 | 뜻 |
| --- | --- |
| $g$ | 가능한 모든 함수 중 최선의 가설 |
| $h^{\ast}$ | 고른 가설 집합 $\mathcal{H}$ 안에서 최선의 가설 |
| $\hat{h}$ | 유한한 데이터로 실제로 학습한 가설 |

오차도 두 가지를 구분한다.

$$
\varepsilon(h) = P_{(x, y) \sim D}\left( h(x) \neq y \right), \qquad
\hat{\varepsilon}(h) = \frac{1}{m} \sum_{i=1}^{m} \mathbb{1}\lbrace h(x^{(i)}) \neq y^{(i)} \rbrace
$$

$\varepsilon(h)$는 분포 $D$에서 새 데이터를 하나 뽑았을 때 $h$가 틀릴 확률인 일반화 오차(generalization error)이며 위험(risk)이라고도 한다. $\hat{\varepsilon}(h)$는 가지고 있는 $m$개의 데이터에서의 오차인 경험적 위험(empirical risk)이다.

학습한 가설의 일반화 오차는 세 부분으로 나뉜다.

$$
\varepsilon(\hat{h}) = \underbrace{\varepsilon(\hat{h}) - \varepsilon(h^*)}_{\text{추정 오차}} + \underbrace{\varepsilon(h^*) - \varepsilon(g)}_{\text{근사 오차}} + \underbrace{\varepsilon(g)}_{\text{줄일 수 없는 오차}}
$$

| 오차 | 원인 | 뜻 |
| --- | --- | --- |
| 추정 오차 (estimation error) | 데이터 | 데이터가 유한하거나 치우쳐 있어서 가설 집합 안의 최선 $h^{\ast}$에 도달하지 못한 손실이다. 추정의 편향과 분산으로 다시 나뉜다. |
| 근사 오차 (approximation error) | 가설 집합 | 선형 모델처럼 너무 단순한 가설 집합을 골라서 아무리 학습해도 $g$에 도달할 수 없는 한계이다. |
| 줄일 수 없는 오차 (irreducible error) | 문제 자체 | 측정 잡음이나 관측하지 못한 변수 때문에 어떤 모델로도 없앨 수 없는 오차이며 베이즈 오차라고도 한다. |

이를 다시 묶으면 6편의 편향과 분산과 같은 관점이 된다. 근사 오차와 추정의 편향은 편향에 해당하고 추정의 분산은 분산에 해당한다.

## 4 경험적 위험 최소화

경험적 위험 최소화(Empirical Risk Minimization, ERM)는 학습 데이터에서 가장 적게 틀리는 가설을 고르는 것이다. 수식은 복잡해 보이지만 100개 중 몇 개를 틀렸는지 세어 가장 적게 틀린 가설을 고른다는 뜻이다.

$$
\hat{h}_{\text{ERM}} = \arg\min_{h \in \mathcal{H}} \hat{\varepsilon}(h)
$$

학습 이론의 핵심 질문은 두 가지이다.

1. 학습 오차 $\hat{\varepsilon}(h)$는 일반화 오차 $\varepsilon(h)$와 얼마나 가까운가.
2. 학습한 가설의 일반화 오차 $\varepsilon(\hat{h})$는 최선의 가설 $\varepsilon(h^{\ast})$와 얼마나 가까운가.

## 5 두 가지 도구

### 5.1 합집합 한계

사건 $A_1, \dots, A_k$ 중 하나라도 일어날 확률은 각 확률의 합보다 크지 않다. 사건들이 독립이 아니어도 성립한다.

$$
P(A_1 \cup A_2 \cup \cdots \cup A_k) \le P(A_1) + P(A_2) + \cdots + P(A_k)
$$

### 5.2 호에프딩 부등식

$z_1, \dots, z_m$이 확률 $\phi$인 베르누이 분포에서 독립적으로 뽑혔고 $\hat{\phi}$가 그 평균이라 하자. 임의의 $\gamma > 0$에 대해 다음이 성립한다.

$$
P\left( \lvert \hat{\phi} - \phi \rvert > \gamma \right) \le 2 \exp(-2\gamma^2 m)
$$

데이터가 많아질수록 표본 평균이 참값에서 $\gamma$ 이상 벗어날 확률이 지수적으로 작아진다는 뜻이다. 반대로 허용 오차 $\gamma$를 줄이려면 그만큼 데이터 $m$이 더 필요하다.

## 6 균등 수렴

### 6.1 가설이 하나일 때

가설 $h$ 하나를 고정하면 각 데이터에서 $h$가 틀리는지 여부는 확률 $\varepsilon(h)$인 베르누이 시행이다. 학습 오차 $\hat{\varepsilon}(h)$는 그 평균이므로 호에프딩 부등식에 따라 $\varepsilon(h)$에 가까워진다.

### 6.2 가설이 $k$개일 때

가설 집합에 $k$개의 가설이 있다고 하자. 각 가설에 호에프딩 부등식을 쓰고 합집합 한계로 묶으면 어느 하나라도 학습 오차가 일반화 오차에서 $\gamma$ 이상 벗어날 확률을 구할 수 있다.

$$
P\left( \exists h \in \mathcal{H} : \lvert \hat{\varepsilon}(h) - \varepsilon(h) \rvert > \gamma \right) \le 2k \exp(-2\gamma^2 m)
$$

부정하면 다음과 같다. 확률 $1 - \delta$ 이상으로 모든 가설에서 학습 오차와 일반화 오차의 차이가 $\gamma$ 이하이다. 이를 균등 수렴(uniform convergence)이라 한다.

$$
P\left( \forall h \in \mathcal{H} : \lvert \hat{\varepsilon}(h) - \varepsilon(h) \rvert \le \gamma \right) \ge 1 - 2k \exp(-2\gamma^2 m) = 1 - \delta
$$

$\delta$는 이 보장이 실패할 확률이고 $\gamma$는 오차의 허용 범위이다.

### 6.3 ERM 가설의 성능

균등 수렴이 성립하면 ERM으로 고른 $\hat{h}$에 대해 다음 세 단계가 성립한다.

$$
\varepsilon(\hat{h}) \le \hat{\varepsilon}(\hat{h}) + \gamma \le \hat{\varepsilon}(h^*) + \gamma \le \varepsilon(h^*) + 2\gamma
$$

1. 첫 번째 부등식은 균등 수렴이다. 실제 오차는 학습 오차보다 $\gamma$ 넘게 크지 않다.
2. 두 번째 부등식은 ERM의 정의이다. $\hat{h}$는 학습 오차가 가장 작으므로 $h^{\ast}$의 학습 오차보다 크지 않다.
3. 세 번째 부등식은 다시 균등 수렴이다. $h^{\ast}$의 학습 오차는 실제 오차보다 $\gamma$ 넘게 크지 않다.

즉, 실제 세계의 오차에서 학습 데이터의 오차로 한 번 건너가고 다시 실제 세계의 오차로 돌아오면서 허용 범위 $\gamma$가 두 번 더해진다. $\delta = 2k \exp(-2\gamma^2 m)$을 $\gamma$에 대해 풀어 넣으면 최종 결과는 다음과 같다.

$$
\varepsilon(\hat{h}) \le \varepsilon(h^*) + 2\sqrt{\frac{1}{2m} \log \frac{2k}{\delta}}
$$

데이터 $m$이 많아지면 두 번째 항이 줄어든다. 가설의 개수 $k$가 많아지면 $h^{\ast}$가 좋아지는 대신 두 번째 항은 로그 속도로 커진다. 이는 가설 집합이 클수록 근사 오차는 줄고 추정 오차는 커진다는 편향과 분산의 관계를 수식으로 보여 준다.
