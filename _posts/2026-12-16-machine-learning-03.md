---
title: "머신러닝 3: 지수족과 일반화 선형 모델, 소프트맥스 회귀"
date: 2026-12-16 11:03:00 +0900
section: fundamentals
subject: 머신러닝
tags: [machine learning, CS229]
---

> 이 게시글은 Stanford Online 강의를 듣고 노트한 자료를 가지고 AI를 이용해 정리한 게시글입니다. 불충분한 노트 일부에 대하여 AI가 내용을 보충했을 수 있습니다. 강의는 Stanford CS229 Machine Learning, Autumn 2018(https://youtube.com/playlist?list=PLoROMvodv4rMiGQp3WXShtMGgzqpfVfbU)에 해당합니다.

## Summary

지수족은 베르누이 분포와 가우시안 분포를 비롯한 여러 분포를 하나의 형태로 묶은 것이다. 일반화 선형 모델(GLM)은 출력이 지수족을 따르고 자연 파라미터가 $\theta^T x$라는 가정에서 출발한다. 이 가정만으로 선형 회귀와 로지스틱 회귀와 소프트맥스 회귀가 모두 같은 틀에서 유도되고 학습 규칙도 같은 모양이 된다.

## 1 지수족

### 1.1 정의

다음 형태로 쓸 수 있는 확률 분포를 지수족(exponential family)이라 한다.

$$
p(y; \eta) = b(y) \exp\left( \eta^T T(y) - a(\eta) \right)
$$

| 기호 | 이름 | 뜻 |
| --- | --- | --- |
| $y$ | 데이터 | |
| $\eta$ | 자연 파라미터 (natural parameter) | 분포의 모양을 정하는 파라미터 |
| $T(y)$ | 충분 통계량 (sufficient statistic) | 대부분 $T(y) = y$ |
| $b(y)$ | 기저 측도 (base measure) | $\eta$와 관계없는 부분 |
| $a(\eta)$ | 로그 분배 함수 (log partition function) | 확률의 합이 1이 되도록 맞추는 정규화 항 |

$a$와 $b$와 $T$를 어떻게 고르느냐에 따라 서로 다른 분포가 나온다.

### 1.2 베르누이 분포

$y \in \lbrace 0, 1 \rbrace$이고 $y = 1$일 확률이 $\phi$인 베르누이 분포를 지수족 형태로 바꾼다.

$$
p(y; \phi) = \phi^y (1 - \phi)^{1 - y} = \exp\left( y \log \frac{\phi}{1 - \phi} + \log(1 - \phi) \right)
$$

따라서 각 항은 다음과 같다.

$$
b(y) = 1, \quad T(y) = y, \quad \eta = \log \frac{\phi}{1 - \phi}, \quad a(\eta) = -\log(1 - \phi) = \log(1 + e^\eta)
$$

$\eta = \log \frac{\phi}{1 - \phi}$를 $\phi$에 대해 풀면 $\phi = \frac{1}{1 + e^{-\eta}}$이다. 시그모이드 함수가 여기서 나온다.

### 1.3 가우시안 분포

분산을 $\sigma^2 = 1$로 고정한 가우시안 분포는 다음과 같이 정리된다.

$$
p(y; \mu) = \frac{1}{\sqrt{2\pi}} \exp\left( -\frac{(y - \mu)^2}{2} \right) = \frac{1}{\sqrt{2\pi}} e^{-y^2/2} \exp\left( \mu y - \frac{1}{2}\mu^2 \right)
$$

$$
b(y) = \frac{1}{\sqrt{2\pi}} e^{-y^2/2}, \quad T(y) = y, \quad \eta = \mu, \quad a(\eta) = \frac{1}{2}\eta^2
$$

분산을 1로 고정해도 학습 결과는 달라지지 않는다. 2편에서 보았듯이 최소제곱 해는 $\sigma$와 관계없기 때문이다.

### 1.4 데이터 종류에 따른 분포

| 데이터 | 분포 |
| --- | --- |
| 0 또는 1 | 베르누이 |
| 실수 | 가우시안 |
| 개수 (0, 1, 2, ...) | 포아송 |
| 양의 실수 | 감마, 지수 |
| 확률 값 | 베타, 디리클레 |

### 1.5 성질

- 자연 파라미터 $\eta$에 대한 로그 우도는 오목 함수이다. 따라서 최댓값을 찾기 쉽다. 실제로는 로그 우도에 음수를 붙인 음의 로그 우도(NLL)를 최소화하는 경우가 많으며 NLL은 볼록 함수가 된다.
- 평균을 적분 없이 미분으로 구할 수 있다: $\mathbb{E}[y; \eta] = \frac{\partial}{\partial \eta} a(\eta)$
- 분산도 미분으로 구할 수 있다: $\text{Var}[y; \eta] = \frac{\partial^2}{\partial \eta^2} a(\eta)$

예를 들어 베르누이 분포에서 $a(\eta) = \log(1 + e^\eta)$를 미분하면 $\frac{1}{1 + e^{-\eta}} = \phi$로 평균이 바로 나온다.

## 2 일반화 선형 모델

### 2.1 세 가지 가정

일반화 선형 모델(Generalized Linear Model, GLM)은 선형 회귀를 일반화한 것이며 다음 세 가지 가정에서 출발한다.

1. $x$가 주어졌을 때 $y$는 자연 파라미터가 $\eta$인 지수족 분포를 따른다.
2. 자연 파라미터는 입력의 선형 결합이다: $\eta = \theta^T x$
3. 예측할 때는 $y$의 기댓값을 출력한다: $h_\theta(x) = \mathbb{E}[y \mid x; \theta]$

### 2.2 세 가지 모델이 나오는 과정

출력의 종류에 맞는 분포만 고르면 가설이 자동으로 정해진다.

| 출력 | 분포 | $h_\theta(x) = \mathbb{E}[y \mid x]$ | 모델 |
| --- | --- | --- | --- |
| 실수 | 가우시안 | $\mu = \eta = \theta^T x$ | 선형 회귀 |
| 0 또는 1 | 베르누이 | $\phi = \frac{1}{1 + e^{-\theta^T x}}$ | 로지스틱 회귀 |
| $k$개 범주 중 하나 | 범주형 (다항) | $\frac{e^{\theta_j^T x}}{\sum_l e^{\theta_l^T x}}$ | 소프트맥스 회귀 |

로지스틱 회귀에서 시그모이드를 쓰는 이유가 여기에 있다. 출력이 베르누이 분포를 따른다고 가정하고 $\eta = \theta^T x$로 두면 기댓값이 시그모이드가 될 수밖에 없다.

### 2.3 학습

모든 GLM의 학습 규칙은 같은 모양이다.

$$
\theta_j := \theta_j + \alpha \sum_{i=1}^{m} \left( y^{(i)} - h_\theta(x^{(i)}) \right) x_j^{(i)}
$$

1편과 2편에서 선형 회귀와 로지스틱 회귀의 갱신 규칙이 같았던 이유가 이것이다. 원래 로그 우도의 미분은 지수와 로그가 섞인 복잡한 식이다. 하지만 $\eta = \theta^T x$로 두면 연쇄 법칙을 거치며 모두 상쇄되고 '정답 빼기 예측 곱하기 입력'만 남는다.

### 2.4 용어

| 용어 | 뜻 |
| --- | --- |
| 정준 반응 함수 (canonical response function) | 자연 파라미터를 평균으로 보내는 함수 $g(\eta) = \mathbb{E}[y; \eta]$. 로지스틱 회귀에서는 시그모이드이다. |
| 정준 연결 함수 (canonical link function) | 평균을 자연 파라미터로 보내는 역함수 $g^{-1}$. 로지스틱 회귀에서는 로짓 $\log \frac{\phi}{1 - \phi}$이다. |

## 3 소프트맥스 회귀

### 3.1 가설

$k$개의 범주 중 하나를 고르는 다중 분류에서는 범주마다 파라미터 $\theta_c \in \mathbb{R}^n$을 둔다. 각 범주의 점수 $\theta_c^T x$를 지수 함수로 양수로 만든 뒤 전체 합으로 나누어 확률로 만든다.

$$
\theta_c^T x \ \rightarrow \ \exp(\theta_c^T x) \ \rightarrow \ \hat{p}(c \mid x) = \frac{\exp(\theta_c^T x)}{\sum_{l=1}^{k} \exp(\theta_l^T x)}
$$

이 함수를 소프트맥스(softmax)라 한다. 정답 $y$는 해당 범주만 1이고 나머지가 0인 원핫 벡터로 나타낸다.

### 3.2 교차 엔트로피

학습은 정답 분포 $p$와 예측 분포 $\hat{p}$의 거리를 줄이는 방향으로 한다. 이 거리로 교차 엔트로피(cross entropy)를 쓴다. 정답 분포는 원핫이므로 합에서 정답 범주의 항 하나만 남는다.

$$
\text{CE}(p, \hat{p}) = -\sum_{c} p(c) \log \hat{p}(c) = -\log \hat{p}(c_{\text{정답}}) = -\log \frac{\exp(\theta_{\text{정답}}^T x)}{\sum_{l} \exp(\theta_l^T x)}
$$

교차 엔트로피를 최소화하는 것은 범주형 분포의 로그 우도를 최대화하는 것과 같다. 따라서 소프트맥스 회귀도 GLM의 한 예이며 GLM의 틀을 거치지 않고 교차 엔트로피 최소화로 바로 유도할 수도 있다. 범주가 두 개이면 소프트맥스 회귀는 로지스틱 회귀와 같아진다.
