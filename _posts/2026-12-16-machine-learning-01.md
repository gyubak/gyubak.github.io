---
title: "머신러닝 1: 선형 회귀와 경사 하강법"
date: 2026-12-16 11:01:00 +0900
section: fundamentals
subject: 머신러닝
tags: [machine learning, CS229]
---

> 이 게시글은 Stanford Online 강의를 듣고 노트한 자료를 가지고 AI를 이용해 정리한 게시글입니다. 불충분한 노트 일부에 대하여 AI가 내용을 보충했을 수 있습니다. 강의는 Stanford CS229 Machine Learning, Autumn 2018(https://youtube.com/playlist?list=PLoROMvodv4rMiGQp3WXShtMGgzqpfVfbU)에 해당합니다.

## Summary

지도 학습은 입력 $x$와 정답 $y$가 주어진 데이터로 $x$에서 $y$를 예측하는 가설 $h$를 학습한다. 선형 회귀는 $h_\theta(x) = \theta^T x$로 두고 오차 제곱합 $J(\theta)$를 최소화하는 $\theta$를 찾는다. 해는 경사 하강법으로 반복해서 구할 수도 있고 정규 방정식 $\theta = (X^T X)^{-1} X^T y$로 한 번에 구할 수도 있다.

## 1 머신러닝의 세 가지 종류

| 종류 | 주어지는 것 | 예 |
| --- | --- | --- |
| 지도 학습 (supervised learning) | 입력 $x$와 정답 $y$ | 집의 크기로 가격 예측 |
| 비지도 학습 (unsupervised learning) | 입력 $x$만 | 비슷한 데이터끼리 묶기 |
| 강화 학습 (reinforcement learning) | 정답 없이 행동의 결과로 받는 보상 | 헬리콥터 제어, 바둑 |

강화 학습은 정답이 미리 주어지지 않는다. 대신 실제 환경이나 시뮬레이션에서 행동하며 얻은 보상으로 학습한다.

## 2 선형 회귀

### 2.1 가설

지도 학습은 학습 데이터로 학습 알고리즘을 돌려 가설(hypothesis) $h$를 얻는다. 이후 새로운 입력 $x$가 들어오면 $h$로 $y$를 예측한다. $y$가 실수이면 회귀(regression) 문제이고 $y$가 0이나 1처럼 범주이면 분류(classification) 문제이다.

선형 회귀(linear regression)는 가설을 입력의 선형 결합으로 둔다. 입력이 두 개이면 다음과 같다.

$$
h_\theta(x) = \theta_0 + \theta_1 x_1 + \theta_2 x_2
$$

$x_0 = 1$로 두면 절편 $\theta_0$까지 하나의 내적으로 쓸 수 있다.

$$
h_\theta(x) = \sum_{j=0}^{n} \theta_j x_j = \theta^T x
$$

기호는 다음과 같이 쓴다.

| 기호 | 뜻 |
| --- | --- |
| $\theta$ | 파라미터 |
| $n$ | 입력 특징(feature)의 개수 |
| $m$ | 학습 데이터의 개수 |
| $(x^{(i)}, y^{(i)})$ | $i$번째 학습 데이터 |

### 2.2 비용 함수

학습이란 학습 데이터에서 $h_\theta(x)$가 $y$에 가까워지도록 $\theta$를 고르는 것이다. 선형 회귀는 예측값과 정답의 차이를 제곱해 더한 값을 비용 함수로 쓰고 이를 최소화한다. 이를 최소제곱(least squares)이라 한다.

$$
J(\theta) = \frac{1}{2} \sum_{i=1}^{m} \left( h_\theta(x^{(i)}) - y^{(i)} \right)^2
$$

앞의 $\frac{1}{2}$은 미분할 때 지수의 2와 상쇄되도록 붙인 것이며 최솟값의 위치에는 영향을 주지 않는다. 왜 하필 제곱 오차를 쓰는지는 2편에서 확률로 설명한다.

## 3 경사 하강법

### 3.1 갱신 규칙

경사 하강법(gradient descent)은 임의의 $\theta$에서 출발하여 $J(\theta)$가 줄어드는 방향으로 $\theta$를 조금씩 옮긴다. 각 $\theta_j$를 $J$의 기울기 반대 방향으로 옮기며 $\alpha$는 한 번에 옮기는 크기인 학습률(learning rate)이다.

$$
\theta_j := \theta_j - \alpha \frac{\partial}{\partial \theta_j} J(\theta)
$$

$\theta_j$를 조금 바꿨을 때 $J$가 크게 변할수록 갱신도 크게 일어난다. 선형 회귀의 $J$를 미분하면 갱신 규칙은 다음과 같다.

$$
\theta_j := \theta_j - \alpha \sum_{i=1}^{m} \left( h_\theta(x^{(i)}) - y^{(i)} \right) x_j^{(i)}
$$

이 갱신을 수렴할 때까지 반복한다. 선형 회귀의 $J$는 볼록한 이차 함수이므로 국소 최솟값이 곧 전역 최솟값이다.

### 3.2 배치와 확률적 경사 하강법

| 방식 | 한 번의 갱신에 쓰는 데이터 | 특징 |
| --- | --- | --- |
| 배치 경사 하강법 | 학습 데이터 전체 $m$개 | 정확하지만 데이터가 많으면 한 번의 갱신이 느리다. |
| 확률적 경사 하강법 (SGD) | 데이터 하나 | 갱신이 빠르지만 최솟값 근처에서 흔들린다. |
| 미니배치 경사 하강법 | 데이터 일부 | 둘의 절충이며 실제로 가장 많이 쓴다. |

확률적 경사 하강법의 갱신 규칙은 합 기호 없이 데이터 하나에 대해 적용한다.

$$
\theta_j := \theta_j - \alpha \left( h_\theta(x^{(i)}) - y^{(i)} \right) x_j^{(i)}
$$

## 4 정규 방정식

선형 회귀는 반복 없이 해를 한 번에 구할 수도 있다. 학습 데이터를 행렬로 모은다. $X$의 각 행은 데이터 하나의 입력 $(x^{(i)})^T$이고 $y$는 정답을 모은 벡터이다.

$$
X = \begin{bmatrix} (x^{(1)})^T \\ \vdots \\ (x^{(m)})^T \end{bmatrix}, \quad
y = \begin{bmatrix} y^{(1)} \\ \vdots \\ y^{(m)} \end{bmatrix}, \quad
X\theta = \begin{bmatrix} h_\theta(x^{(1)}) \\ \vdots \\ h_\theta(x^{(m)}) \end{bmatrix}
$$

그러면 비용 함수는 다음과 같이 쓸 수 있다.

$$
J(\theta) = \frac{1}{2}(X\theta - y)^T (X\theta - y) = \frac{1}{2}\left( \theta^T X^T X \theta - 2\theta^T X^T y + y^T y \right)
$$

$\theta$에 대한 기울기를 0으로 두면 다음을 얻는다.

$$
\nabla_\theta J(\theta) = X^T X \theta - X^T y = 0
\quad \Longrightarrow \quad
\theta = (X^T X)^{-1} X^T y
$$

이 식을 정규 방정식(normal equation)이라 한다. [선형대수 7편]({% post_url 2026-12-16-linear-algebra-07 %})의 최소제곱과 같은 식이다. 예측값 $X\theta$는 $X$의 열공간 위의 점이고 오차 $X\theta - y$는 열공간에 직교한다. 즉, 선형 회귀는 $y$를 $X$의 열공간에 사영하는 문제이다.

정규 방정식은 $X^T X$의 역행렬을 구해야 한다. 그래서 특징의 수 $n$이 매우 크면 계산이 무거워지고 이때는 경사 하강법을 쓴다. 또한 정규 방정식은 선형 회귀에서만 이렇게 닫힌 형태로 나온다.
