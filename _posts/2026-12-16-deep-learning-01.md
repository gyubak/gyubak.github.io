---
title: "딥러닝 1: 신경망의 기울기와 역전파"
date: 2026-12-16 12:01:00 +0900
section: fundamentals
subject: 딥러닝
tags: [deep learning]
---

> 이 게시글은 필자가 『밑바닥부터 시작하는 딥러닝 2』를 읽고 노트한 자료를 가지고 AI를 이용해 정리한 게시글입니다. 필자의 불충분한 노트테이킹 일부에 대하여 AI가 내용을 보충했을 수 있습니다.

## Summary

인공 신경망은 뇌의 뉴런 연결을 본떠 만든 모델이다. 입력과 출력이 여러 개인 함수의 기울기는 야코비 행렬이고 합성 함수의 기울기는 야코비 행렬의 곱이다. 신경망의 역전파는 출력 쪽에서 흘러온 기울기를 재사용하며 각 층의 국소 기울기만 곱해 나가는 과정이다. 실제 구현에서는 각 층이 순전파와 역전파를 따로 구현하고 학습의 목표는 손실 $L$에 대한 가중치의 기울기 $\partial L / \partial W$를 구하는 것이다.

## 1 인공 신경망

사람의 생각은 뇌의 뉴런들이 시냅스로 연결되어 만들어진다. 수백억 개의 뉴런이 시냅스로 연결된 지도를 커넥톰(connectome)이라 한다. 오랫동안 떠올리지 않은 기억은 시냅스 연결이 약해지고 다시 떠올리려고 애쓰다가 생각이 나는 순간은 끊어졌던 연결이 다시 이어지는 것이다.

인공 신경망(Artificial Neural Network, ANN)은 이런 신경망을 컴퓨터에서 구현하려는 시도에서 나왔다. 실제로는 뇌를 그대로 흉내 내기보다 선형 변환과 비선형 함수를 여러 번 합성한 수학적 모델이다.

## 2 기울기와 야코비 행렬

### 2.1 입력과 출력이 하나일 때

$f(x) = x^3$의 기울기는 도함수 $\frac{df}{dx} = 3x^2$이다. 입력을 조금 바꾸면 출력이 얼마나 바뀌는지를 나타낸다.

### 2.2 입력이 여러 개일 때

$f(x) = f(x_1, \dots, x_n)$처럼 출력은 하나이고 입력이 $n$개이면 기울기는 각 입력에 대한 편미분을 모은 벡터이다.

$$
\frac{\partial f}{\partial x} = \left[ \frac{\partial f}{\partial x_1}, \frac{\partial f}{\partial x_2}, \dots, \frac{\partial f}{\partial x_n} \right]
$$

### 2.3 입력과 출력이 모두 여러 개일 때

출력이 $m$개이고 입력이 $n$개인 함수 $f(x) = (f_1(x), \dots, f_m(x))$의 기울기는 $m \times n$ 행렬이며 이를 야코비 행렬(Jacobian)이라 한다.

$$
\frac{\partial f}{\partial x} = \begin{bmatrix} \frac{\partial f_1}{\partial x_1} & \cdots & \frac{\partial f_1}{\partial x_n} \\ \vdots & \ddots & \vdots \\ \frac{\partial f_m}{\partial x_1} & \cdots & \frac{\partial f_m}{\partial x_n} \end{bmatrix}, \quad \left( \frac{\partial f}{\partial x} \right)_{ij} = \frac{\partial f_i}{\partial x_j}
$$

## 3 연쇄 법칙

1변수 함수의 합성에서는 도함수를 곱한다. $z = 3y$이고 $y = x^2$이면 다음과 같다.

$$
\frac{dz}{dx} = \frac{dz}{dy} \frac{dy}{dx} = 3 \cdot 2x = 6x
$$

다변수 함수의 합성에서는 야코비 행렬을 곱한다. $h = f(z)$이고 $z = Wx + b$이면 다음과 같다.

$$
\frac{\partial h}{\partial x} = \frac{\partial h}{\partial z} \frac{\partial z}{\partial x}
$$

### 3.1 자주 쓰는 야코비 행렬

| 함수 | 야코비 행렬 | 이유 |
| --- | --- | --- |
| $h = f(z)$ (원소별 함수) | $\frac{\partial h}{\partial z} = \text{diag}(f'(z))$ | $h_i$는 $z_i$에만 의존하므로 대각선 밖은 0이다. |
| $z = Wx + b$ | $\frac{\partial z}{\partial x} = W$ | |
| $z = Wx + b$ | $\frac{\partial z}{\partial b} = I$ | |
| $s = u^T h$ | $\frac{\partial s}{\partial u} = h^T$ | |

## 4 신경망의 역전파

### 4.1 문제

다음 신경망을 생각하자. 입력 $x$에 선형 변환과 원소별 활성화 함수를 적용하고 마지막에 벡터 $u$와의 내적으로 점수 $s$를 낸다.

$$
x \ \rightarrow \ z = Wx + b \ \rightarrow \ h = f(z) \ \rightarrow \ s = u^T h
$$

### 4.2 $\partial s / \partial b$ 구하기

**1단계**: 식을 단순한 조각으로 나눈다. $s = u^T h$, $h = f(z)$, $z = Wx + b$

**2단계**: 연쇄 법칙을 적용한다.

$$
\frac{\partial s}{\partial b} = \frac{\partial s}{\partial h} \frac{\partial h}{\partial z} \frac{\partial z}{\partial b}
$$

**3단계**: 3.1의 야코비 행렬을 넣는다. 대각 행렬을 곱하는 것은 원소별 곱 $\odot$과 같다.

$$
\frac{\partial s}{\partial b} = u^T \, \text{diag}(f'(z)) \, I = u^T \odot f'(z)
$$

### 4.3 계산의 재사용

$W$에 대한 기울기도 앞의 두 항이 같다.

$$
\frac{\partial s}{\partial W} = \frac{\partial s}{\partial h} \frac{\partial h}{\partial z} \frac{\partial z}{\partial W}, \qquad
\frac{\partial s}{\partial b} = \frac{\partial s}{\partial h} \frac{\partial h}{\partial z} \frac{\partial z}{\partial b}
$$

공통 부분을 $\delta$로 둔다. $\delta$는 위쪽에서 흘러 들어온 기울기(upstream gradient)이다.

$$
\delta = \frac{\partial s}{\partial h} \frac{\partial h}{\partial z} = u^T \odot f'(z)
$$

그러면 두 기울기를 $\delta$ 하나로 간단히 구할 수 있다.

$$
\frac{\partial s}{\partial W} = \delta^T x^T, \qquad \frac{\partial s}{\partial b} = \delta
$$

$\partial s / \partial W$는 $W$와 같은 크기의 행렬이어야 하므로 열벡터 $\delta^T$와 행벡터 $x^T$의 외적이 된다. 역전파의 핵심은 이처럼 위에서 내려온 기울기를 한 번 계산해 두고 아래층에서 계속 재사용하는 것이다.

### 4.4 기울기의 모양

기울기의 모양을 정하는 방법은 두 가지이다.

1. **야코비 형태**: 수학적으로 일관되어 연쇄 법칙을 적용하기 쉽다. 계산을 마친 뒤 마지막에 모양을 맞춘다.
2. **모양 규칙**: 기울기를 항상 파라미터와 같은 모양으로 둔다. $W$를 $W - \eta \frac{\partial L}{\partial W}$로 바로 갱신할 수 있으므로 구현이 쉽다.

### 4.5 자동 미분

순전파와 역전파를 한 번에 자동화하려는 시도도 있었다. 하지만 일반적인 딥러닝 프레임워크는 층마다 순전파와 역전파를 따로 구현한다. 역전파에서 각 층은 위에서 내려온 기울기만 받고 자기 자신의 국소 기울기는 스스로 계산한다. 새로운 층이나 함수를 만들 때는 사용자가 이 두 가지를 구현해야 한다.

## 5 기본 층

| 층 | 순전파 | 역할 |
| --- | --- | --- |
| 완전 연결층 (Affine) | $y = xW + b$ | 입력의 선형 결합 |
| 시그모이드 | $\sigma(x) = \frac{1}{1 + \exp(-x)}$ | 0과 1 사이로 누르는 활성화 함수 |
| 소프트맥스 | $y_k = \frac{\exp(s_k)}{\sum_i \exp(s_i)}$ | 점수 $s$를 확률로 바꾼다. |
| 교차 엔트로피 오차 | $L = -\sum_k t_k \log y_k$ | 정답 $t$(원핫 벡터)와 예측 $y$의 차이 |

학습의 최종 목표는 손실 $L$에 대한 모든 가중치의 기울기 $\partial L / \partial W$를 구하는 것이다. 그 기울기로 가중치를 $W := W - \eta \frac{\partial L}{\partial W}$로 갱신한다. 여기서 $\eta$는 학습률이다.

같은 신경망의 기울기를 스칼라 단위의 연쇄 법칙으로 구하는 방법은 [머신러닝 8편]({% post_url 2026-12-16-machine-learning-08 %})에서 다룬다.
