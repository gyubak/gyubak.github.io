---
title: "머신러닝 5: 커널과 서포트 벡터 머신"
date: 2026-12-16 11:05:00 +0900
section: fundamentals
subject: 머신러닝
tags: [machine learning, CS229]
---

> 이 게시글은 Stanford Online 강의를 듣고 노트한 자료를 가지고 AI를 이용해 정리한 게시글입니다. 불충분한 노트 일부에 대하여 AI가 내용을 보충했을 수 있습니다. 강의는 Stanford CS229 Machine Learning, Autumn 2018(https://youtube.com/playlist?list=PLoROMvodv4rMiGQp3WXShtMGgzqpfVfbU)와 Stanford CS229 Machine Learning, Spring 2022(https://youtube.com/playlist?list=PLoROMvodv4rNyWOpJg_Yh4NSqI4Z4vOYy)에 해당합니다.

## Summary

특징 사상 $\phi(x)$로 입력을 고차원으로 보내면 선형 모델로도 비선형 관계를 표현할 수 있다. 커널 트릭은 알고리즘 전체를 내적으로만 쓴 뒤 내적을 커널 함수 $K(x, z) = \phi(x)^T \phi(z)$로 바꾸어 $\phi(x)$를 직접 계산하지 않는다. 서포트 벡터 머신(SVM)은 데이터와 결정 경계 사이의 기하적 마진을 최대화하는 최적 마진 분류기에 커널 트릭을 결합한 것이다.

## 1 특징 사상

다음 가설은 $x$에 대해서는 비선형이지만 $\theta$에 대해서는 선형이다.

$$
h_\theta(x) = \theta_0 + \theta_1 x + \theta_2 x^2 + \theta_3 x^3
$$

$\phi(x) = (1, x, x^2, x^3)$으로 두면 $h_\theta(x) = \theta^T \phi(x)$가 된다. 즉, 입력 $x$를 특징 벡터 $\phi(x)$로 바꾸면 비선형 문제도 선형 회귀처럼 풀 수 있다. 이 $\phi$를 특징 사상(feature map)이라 한다. 학습 데이터 $(x^{(i)}, y^{(i)})$를 $(\phi(x^{(i)}), y^{(i)})$로 바꾸고 경사 하강법을 적용하면 된다.

$$
\theta := \theta + \alpha \sum_{i=1}^{n} \left( y^{(i)} - \theta^T \phi(x^{(i)}) \right) \phi(x^{(i)})
$$

문제는 $\phi(x)$의 차원 $p$가 매우 커질 수 있다는 것이다. 입력이 여러 개이고 3차 이하의 모든 단항식을 특징으로 쓰면 $p$는 입력 차원의 세제곱에 비례한다. 이때 한 번의 갱신에 $O(np)$의 계산이 필요하다. $p$가 무한대이면 아예 계산할 수 없다.

## 2 커널 트릭

### 2.1 $\theta$를 데이터의 결합으로 쓰기

$\theta = 0$에서 출발하면 위의 갱신은 항상 $\phi(x^{(i)})$들의 선형 결합을 더한다. 따라서 $\theta$는 언제나 다음 형태로 쓸 수 있다.

$$
\theta = \sum_{i=1}^{n} \beta_i \, \phi(x^{(i)})
$$

이를 갱신 규칙에 넣으면 $\theta$ 대신 $\beta$를 갱신하게 된다.

$$
\beta_i := \beta_i + \alpha \left( y^{(i)} - \sum_{j=1}^{n} \beta_j \, \phi(x^{(j)})^T \phi(x^{(i)}) \right) = \beta_i + \alpha \left( y^{(i)} - \sum_{j=1}^{n} \beta_j K(x^{(j)}, x^{(i)}) \right)
$$

여기서 $\phi(x)$는 내적 $\phi(x^{(j)})^T \phi(x^{(i)})$의 형태로만 남는다. 이 내적을 커널 함수(kernel function)라 한다.

$$
K(x, z) = \langle \phi(x), \phi(z) \rangle = \phi(x)^T \phi(z)
$$

### 2.2 계산량

모든 데이터 쌍의 커널 값을 미리 계산해 두면 한 번의 갱신은 $O(n^2)$이다. 파라미터도 $p$개의 $\theta$ 대신 $n$개의 $\beta$만 유지하면 된다. 예측할 때도 $\phi$ 없이 커널만 쓴다.

$$
\theta^T \phi(x) = \sum_{i=1}^{n} \beta_i K(x^{(i)}, x)
$$

$\phi$는 커널을 계산하는 데만 쓰이고 그 밖에는 등장하지 않는다. 그래서 $\phi$를 설계하는 대신 커널 함수 $K$를 바로 정하는 방향으로 생각이 바뀐다.

### 2.3 커널의 예

- **선형 커널**: $\phi(x) = x$이면 $K(x, z) = x^T z$이다.
- **다항 커널**: $K(x, z) = (x^T z)^2$은 $x_i x_j$ 꼴의 모든 곱을 특징으로 쓰는 $\phi$에 대응한다. $\phi(x)$는 $n^2$차원이므로 직접 계산하면 $O(n^2)$이지만 $(x^T z)^2$는 $O(n)$에 계산된다.
- **가우시안 커널**: $K(x, z) = \exp\left( -\frac{\lVert x - z \rVert^2}{2\sigma^2} \right)$은 무한 차원의 $\phi$에 대응하며 가장 널리 쓰인다.

커널은 두 입력이 비슷할수록 크고 다를수록 작으므로 유사도 함수로 이해할 수 있다.

### 2.4 유효한 커널의 조건

아무 함수나 커널이 되는 것은 아니다. 어떤 $\phi$의 내적으로 쓸 수 있어야 한다. 데이터 점 $x^{(1)}, \dots, x^{(d)}$에 대해 $K_{ij} = K(x^{(i)}, x^{(j)})$인 커널 행렬을 만든다. 머서 정리(Mercer's theorem)에 따르면 $K$는 어떤 데이터 점들을 고르더라도 커널 행렬이 다음 두 조건을 만족할 때 유효한 커널이다.

- 대칭이다.
- 양의 준정부호이다. 즉, 모든 $z$에 대해 $z^T K z \ge 0$이다.

[선형대수 12편]({% post_url 2026-12-16-linear-algebra-12 %})에서 본 것처럼 $A^T A$ 꼴의 행렬은 항상 양의 준정부호이며 커널 행렬도 $\Phi \Phi^T$ 꼴이기 때문이다.

## 3 서포트 벡터 머신

### 3.1 표기

SVM에서는 레이블을 $y \in \lbrace -1, +1 \rbrace$로 쓰고 절편을 $b$로 따로 떼어 낸다.

$$
h_{w, b}(x) = g(w^T x + b), \quad g(z) = \begin{cases} 1 & (z \ge 0) \\ -1 & (z < 0) \end{cases}
$$

좋은 분류기란 두 가지를 만족하는 분류기이다. 첫째로 정답이 $+1$이면 $w^T x + b$가 0보다 충분히 커야 한다. 즉, 확신을 갖고 맞혀야 한다. 둘째로 결정 경계가 데이터에서 최대한 멀리 떨어져 있어야 한다. 두 조건은 각각 함수적 마진과 기하적 마진으로 표현된다.

### 3.2 함수적 마진

학습 데이터 하나에 대한 함수적 마진(functional margin)은 다음과 같다.

$$
\hat{\gamma}^{(i)} = y^{(i)} (w^T x^{(i)} + b), \quad \hat{\gamma} = \min_i \hat{\gamma}^{(i)}
$$

$y^{(i)} = 1$이면 $w^T x + b \gg 0$이기를 바라고 $y^{(i)} = -1$이면 $w^T x + b \ll 0$이기를 바란다. 두 경우 모두 $\hat{\gamma}^{(i)}$가 큰 양수일수록 좋다. 학습 데이터 전체의 함수적 마진은 보수적으로 가장 작은 값을 쓴다. 가장 확신이 없는 데이터를 기준으로 평가하는 것이다.

그런데 함수적 마진에는 약점이 있다. $w$와 $b$를 두 배로 키우면 결정 경계는 그대로인데 마진만 두 배가 된다. 그래서 길이로 나눈 기하적 마진을 쓴다.

### 3.3 기하적 마진

기하적 마진(geometric margin)은 데이터와 결정 경계 사이의 실제 거리이다.

$$
\gamma^{(i)} = \frac{y^{(i)} (w^T x^{(i)} + b)}{\lVert w \rVert}, \quad \gamma = \min_i \gamma^{(i)}
$$

### 3.4 최적 마진 분류기

데이터가 직선으로 완전히 나뉘는 경우 기하적 마진을 최대화하는 $w$와 $b$를 찾는다.

$$
\max_{\gamma, w, b} \ \gamma \quad \text{s.t.} \quad \frac{y^{(i)} (w^T x^{(i)} + b)}{\lVert w \rVert} \ge \gamma, \quad i = 1, \dots, m
$$

$w$와 $b$의 크기는 결정 경계를 바꾸지 않으므로 함수적 마진이 1이 되도록 크기를 고정할 수 있다. 그러면 $\gamma = 1 / \lVert w \rVert$이고 $\gamma$를 최대화하는 것은 $\lVert w \rVert$를 최소화하는 것과 같다.

$$
\min_{w, b} \ \frac{1}{2} \lVert w \rVert^2 \quad \text{s.t.} \quad y^{(i)} (w^T x^{(i)} + b) \ge 1, \quad i = 1, \dots, m
$$

이 문제는 볼록 최적화 문제이므로 전역 최적해를 효율적으로 구할 수 있다. 이 해가 최적 마진 분류기(optimal margin classifier)이다.

### 3.5 커널과의 결합

2.1에서 본 것처럼 최적해의 $w$도 학습 데이터의 선형 결합으로 쓸 수 있다. 이를 표현 정리(representer theorem)라 한다. 로지스틱 회귀의 갱신 $\theta := \theta - \alpha (h_\theta(x^{(i)}) - y^{(i)}) x^{(i)}$에서도 $\theta$는 항상 학습 데이터의 결합이었으므로 자연스러운 가정이다.

$$
w = \sum_{i=1}^{m} \alpha_i y^{(i)} x^{(i)}
$$

이를 최적화 문제에 넣으면 목적 함수와 제약이 모두 내적 $\langle x^{(i)}, x^{(j)} \rangle$로만 표현된다.

$$
\min_{\alpha} \ \frac{1}{2} \sum_{i} \sum_{j} \alpha_i \alpha_j y^{(i)} y^{(j)} \langle x^{(i)}, x^{(j)} \rangle
\quad \text{s.t.} \quad y^{(i)} \left( \sum_{j} \alpha_j y^{(j)} \langle x^{(j)}, x^{(i)} \rangle + b \right) \ge 1
$$

이제 커널 트릭을 적용할 수 있다. 커널 트릭은 다음 순서로 쓴다.

1. 알고리즘 전체를 내적 $\langle x, z \rangle$으로만 표현한다.
2. 입력을 고차원 특징 $\phi(x)$로 보낸다고 생각한다.
3. $K(x, z) = \phi(x)^T \phi(z)$를 빠르게 계산하는 방법을 찾는다.
4. 알고리즘의 $\langle x, z \rangle$을 $K(x, z)$로 바꾼다.

즉, SVM은 최적 마진 분류기에 커널 트릭을 결합한 것이다. 가우시안 커널을 쓰면 무한 차원의 특징 공간에서 선형 분류를 하는 것과 같으므로 원래 입력 공간에서는 비선형 결정 경계가 만들어진다. 최적해에서 $\alpha_i$는 대부분 0이고 결정 경계에 가장 가까운 소수의 데이터만 0이 아니다. 이 데이터들을 서포트 벡터(support vector)라 한다.

### 3.6 소프트 마진

데이터가 직선으로 완전히 나뉘지 않거나 이상치가 있으면 위의 제약을 모두 만족할 수 없다. 소프트 마진(soft margin) SVM은 데이터마다 여유 변수 $\xi_i \ge 0$을 두어 마진 안쪽으로 들어오거나 잘못 분류되는 것을 허용한다. 대신 그 양에 벌점을 준다.

$$
\min_{w, b, \xi} \ \frac{1}{2} \lVert w \rVert^2 + C \sum_{i=1}^{m} \xi_i \quad \text{s.t.} \quad y^{(i)} (w^T x^{(i)} + b) \ge 1 - \xi_i, \quad \xi_i \ge 0
$$

$\xi_i = 0$이면 마진을 지킨 데이터이고 $\xi_i > 0$이면 마진을 그만큼 침범한 데이터이다. 벌점이 $\xi_i$의 합인 L1 노름이므로 L1 소프트 마진이라 부른다. $C$는 마진을 넓히는 것과 침범을 줄이는 것 사이의 균형을 정한다.
