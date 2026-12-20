---
title: "머신러닝 8: 신경망과 역전파"
date: 2026-12-16 11:08:00 +0900
section: fundamentals
subject: 머신러닝
tags: [machine learning, CS229]
---

> 이 게시글은 Stanford Online 강의를 듣고 노트한 자료를 가지고 AI를 이용해 정리한 게시글입니다. 불충분한 노트 일부에 대하여 AI가 내용을 보충했을 수 있습니다. 강의는 Stanford CS229 Machine Learning, Spring 2022(https://youtube.com/playlist?list=PLoROMvodv4rNyWOpJg_Yh4NSqI4Z4vOYy)에 해당합니다.

## Summary

신경망은 선형 변환과 비선형 활성화 함수를 여러 번 합성한 모델이다. 역전파는 연쇄 법칙을 출력에서 입력 방향으로 적용하여 모든 파라미터의 기울기를 한 번에 계산하는 방법이다. 미분 가능한 연산으로 이루어진 함수라면 기울기를 함수값 계산과 같은 차수의 시간에 구할 수 있다. 이 덕분에 파라미터가 아무리 많아도 경사 하강법으로 신경망을 학습할 수 있다.

## 1 2층 신경망

입력 $x \in \mathbb{R}^d$를 받아 실수 하나를 출력하는 2층 신경망을 예로 든다. 은닉층에는 뉴런이 $m$개 있다.

$$
\begin{aligned}
z_j &= (w_j^{[1]})^T x + b_j^{[1]}, \quad w_j^{[1]} \in \mathbb{R}^d, \quad j = 1, \dots, m \\
a_j &= \text{ReLU}(z_j) \\
o &= (w^{[2]})^T a + b^{[2]}, \quad w^{[2]} \in \mathbb{R}^m \\
J &= \frac{1}{2}(y - o)^2
\end{aligned}
$$

각 은닉 뉴런은 입력의 선형 결합을 계산하고 ReLU를 통과시킨다. 출력층은 은닉 뉴런들의 선형 결합이다. 활성화 함수가 없다면 선형 변환을 여러 번 합성해도 결국 하나의 선형 변환이므로 층을 쌓는 의미가 없다.

## 2 연쇄 법칙

비용 $J$가 중간 변수 $g_1, \dots, g_k$의 함수이고 각 중간 변수가 다시 파라미터 $\theta_1, \dots, \theta_p$의 함수라고 하자. 그러면 다음이 성립한다.

$$
\frac{\partial J}{\partial \theta_i} = \sum_{j=1}^{k} \frac{\partial J}{\partial g_j} \frac{\partial g_j}{\partial \theta_i}
$$

$\theta_i$가 여러 중간 변수에 영향을 주면 모든 경로의 영향을 더해야 한다. $\theta_i$가 중간 변수 하나에만 영향을 주면 나머지 항은 0이 되어 곱 하나만 남는다.

## 3 역전파로 기울기 구하기

### 3.1 출력층

$o$는 $w^{[2]}$에 선형이므로 바로 구할 수 있다.

$$
\frac{\partial J}{\partial w^{[2]}_l} = \frac{\partial J}{\partial o} \frac{\partial o}{\partial w^{[2]}_l} = (o - y)\, a_l
$$

### 3.2 은닉층

$w_j^{[1]}$은 $z_j$를 거쳐서만 $J$에 영향을 준다. 그래서 먼저 $\partial J / \partial z_j$를 구한다.

$$
\frac{\partial J}{\partial a_j} = \frac{\partial J}{\partial o} \frac{\partial o}{\partial a_j} = (o - y)\, w^{[2]}_j,
\qquad
\frac{\partial J}{\partial z_j} = \frac{\partial J}{\partial a_j} \frac{\partial a_j}{\partial z_j} = (o - y)\, w^{[2]}_j \, \text{ReLU}'(z_j)
$$

이를 이용하면 은닉층의 가중치에 대한 기울기는 다음과 같다.

$$
\frac{\partial J}{\partial (w_j^{[1]})_l} = \frac{\partial J}{\partial z_j} \frac{\partial z_j}{\partial (w_j^{[1]})_l} = (o - y)\, w^{[2]}_j \, \text{ReLU}'(z_j)\, x_l
$$

출력 쪽에서 구한 $\partial J / \partial o$가 은닉층으로 전달되고 다시 그 앞 층으로 전달된다. 앞에서 계산한 값을 재사용하며 뒤에서 앞으로 기울기를 전파하므로 역전파(backpropagation)라 한다.

## 4 역전파의 계산량

미분 가능한 회로(differentiable circuit)란 사칙연산과 $\cos$, $\exp$, $\log$, ReLU, 시그모이드 같은 기본 함수를 차례로 합성한 계산 과정이다. 신경망은 미분 가능한 회로이다.

> 크기가 $N$인 미분 가능한 회로가 실수 함수 $f: \mathbb{R}^l \to \mathbb{R}$을 계산하면 기울기 $\nabla f(x) \in \mathbb{R}^l$도 크기 $O(N)$인 회로로 $O(N)$ 시간에 계산할 수 있다.

이 정리가 중요한 이유는 다른 방법과 비교하면 드러난다. 파라미터마다 따로 미분하는 방법은 파라미터 $l$개에 대해 회로를 각각 계산해야 하므로 $O(lN)$이 필요하다. 신경망은 $l$이 수백만에서 수십억이므로 이 방법은 쓸 수 없다. 반면 역전파는 함수값을 한 번 계산하는 비용과 같은 차수의 비용으로 모든 파라미터의 기울기를 한꺼번에 구한다.

## 5 머신러닝 모델과의 차이

1편부터 3편까지의 선형 회귀와 로지스틱 회귀는 비용 함수가 볼록하므로 경사 하강법이 하나뿐인 전역 최솟값으로 수렴한다. 선형 회귀는 정규 방정식으로 해를 한 번에 구할 수도 있다. 반면 신경망의 비용 함수는 볼록하지 않다. 그래서 닫힌 형태의 해가 없고 경사 하강법이 국소 최솟값에 머물 수도 있다. 역전파는 이런 상황에서도 기울기를 효율적으로 계산하게 해 주는 도구이며 볼록성과는 별개의 문제이다.

신경망의 기울기를 야코비 행렬로 정리하는 방법은 [딥러닝 1편]({% post_url 2026-12-16-deep-learning-01 %})에서 다룬다.
