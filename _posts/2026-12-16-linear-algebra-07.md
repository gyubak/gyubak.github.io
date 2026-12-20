---
title: "선형대수 7: 직교성과 사영, 최소제곱"
date: 2026-12-16 10:07:00 +0900
section: fundamentals
subject: 선형대수
tags: [linear algebra]
---

> 이 게시글은 MIT OpenCourseWare 강의를 듣고 노트한 자료를 가지고 AI를 이용해 정리한 게시글입니다. 불충분한 노트 일부에 대하여 AI가 내용을 보충했을 수 있습니다. 강의는 MIT 18.06 Linear Algebra, Spring 2005(https://youtube.com/playlist?list=PLE7DDD91010BC51F8) Lecture 14, 15, 16에 해당합니다.

## Summary

행공간과 영공간은 서로 직교하고 열공간과 왼쪽 영공간도 서로 직교한다. $Ax = b$의 해가 없을 때는 $b$를 열공간에 사영한 $p$에 대해 $A\hat{x} = p$를 푼다. 이 해는 정규 방정식 $A^T A \hat{x} = A^T b$로 구하며 오차의 제곱합 $\lVert Ax - b \rVert^2$를 최소화하는 최소제곱 해와 같다.

## 1 직교 벡터

두 벡터 $x$와 $y$가 직각을 이루면 피타고라스 정리에 따라 다음이 성립한다.

$$
\lVert x \rVert^2 + \lVert y \rVert^2 = \lVert x + y \rVert^2
$$

길이의 제곱은 $\lVert x \rVert^2 = x^T x$이므로 오른쪽을 전개하면 $x^T x + x^T y + y^T x + y^T y$가 된다. 양변을 비교하면 $x^T y + y^T x = 0$이고 $x^T y$와 $y^T x$는 같은 값이므로 다음 조건을 얻는다.

$$
x \perp y \quad \Longleftrightarrow \quad x^T y = 0
$$

## 2 직교 부분공간

두 부분공간 $S$와 $T$는 $S$의 모든 벡터가 $T$의 모든 벡터와 직교할 때 직교한다. 이 정의는 생각보다 엄격하다. 예를 들어 방의 벽과 바닥은 직교하는 부분공간이 아니다. 두 평면이 만나는 선 위의 벡터는 양쪽에 모두 속하는데 자기 자신과는 직교하지 않기 때문이다.

### 2.1 행공간과 영공간

$Ax = 0$을 행 단위로 쓰면 각 행과 $x$의 내적이 0이라는 뜻이다.

$$
Ax = \begin{bmatrix} \text{row } 1 \\ \vdots \\ \text{row } m \end{bmatrix} x = \begin{bmatrix} 0 \\ \vdots \\ 0 \end{bmatrix}
$$

따라서 영공간의 $x$는 모든 행과 직교하고 행들의 모든 결합과도 직교한다. 즉, 행공간과 영공간은 $\mathbb{R}^n$ 안에서 서로 직교한다. 같은 논리를 $A^T$에 적용하면 열공간과 왼쪽 영공간도 $\mathbb{R}^m$ 안에서 서로 직교한다.

### 2.2 직교 여공간

행공간의 차원은 $r$이고 영공간의 차원은 $n - r$이므로 두 공간의 차원을 더하면 $n$이다. 따라서 두 공간은 단순히 직교하는 것을 넘어 $\mathbb{R}^n$을 둘로 나눈다. 영공간은 행공간에 직교하는 모든 벡터를 담고 있다. 이런 관계를 직교 여공간(orthogonal complement)이라 한다. 열공간과 왼쪽 영공간도 $\mathbb{R}^m$ 안에서 서로의 직교 여공간이다.

## 3 직선 위로의 사영

벡터 $b$를 벡터 $a$가 이루는 직선 위로 사영(projection)한 점을 $p = \hat{x} a$라 하자. 오차 $e = b - p$는 $a$와 직교해야 하므로 다음이 성립한다.

$$
a^T (b - \hat{x} a) = 0 \quad \Longrightarrow \quad \hat{x} = \frac{a^T b}{a^T a}, \quad p = a \frac{a^T b}{a^T a}
$$

$p = Pb$로 쓰면 사영 행렬 $P$는 다음과 같다. 분모의 $a^T a$는 스칼라이다.

$$
P = \frac{a a^T}{a^T a}
$$

$P$의 열공간은 $a$를 지나는 직선이고 rank는 1이다. $P$는 다음 두 성질을 갖는다.

- $P^T = P$: 사영 행렬은 대칭이다.
- $P^2 = P$: 이미 직선 위에 있는 점을 다시 사영해도 그 점 그대로이다. 그래서 두 번 사영한 결과가 한 번 사영한 결과와 같다.

## 4 부분공간으로의 사영

### 4.1 사영이 필요한 이유

$A$가 $m \times n$이고 $m > n$이면 식이 미지수보다 많아서 $Ax = b$의 해가 없는 경우가 많다. $Ax$는 항상 열공간 안에 있는데 $b$가 열공간 밖에 있기 때문이다. 이때는 $b$를 열공간에 사영한 $p$를 구하고 대신 $A\hat{x} = p$를 푼다. 이것이 풀 수 있는 문제 중 원래 문제에 가장 가까운 문제이다.

### 4.2 정규 방정식

$p = A\hat{x}$이고 오차 $e = b - A\hat{x}$는 열공간과 직교해야 한다. 즉, $A$의 모든 열과 직교해야 하므로 다음이 성립한다.

$$
A^T (b - A\hat{x}) = 0 \quad \Longrightarrow \quad A^T A \hat{x} = A^T b
$$

이 식을 정규 방정식(normal equation)이라 한다. $Ax = b$의 양변 왼쪽에 $A^T$를 곱하기만 하면 얻을 수 있다. $A^T A$는 $n \times n$ 행렬이므로 $m$개의 식이 $n$개로 줄어든다. 이때 $b$에서 열공간 성분만 남고 열공간에 직교하는 성분은 사라진다.

정규 방정식에서 사영 행렬을 얻는다.

$$
\hat{x} = (A^T A)^{-1} A^T b, \quad p = A\hat{x}, \quad P = A (A^T A)^{-1} A^T
$$

$A$는 정사각 행렬이 아니므로 $(A^T A)^{-1}$을 $A^{-1}(A^T)^{-1}$로 나눌 수 없다. 만약 $A$가 가역인 정사각 행렬이라면 $P = I$가 되는데 이때는 열공간이 전체 공간이므로 당연한 결과이다.

$P$는 다음과 같이 동작한다.

- $b$가 열공간 안에 있으면 $Pb = b$이다.
- $b$가 열공간에 직교하면 $Pb = 0$이다. 이때 $b$는 왼쪽 영공간에 있다.
- 일반적인 $b$는 열공간 성분 $p = Pb$와 왼쪽 영공간 성분 $e = (I - P)b$로 나뉜다.

### 4.3 $A^T A$가 가역일 조건

$A$의 열들이 독립이면 $A^T A$는 가역이다. $A^T A x = 0$이라고 하자. 양변에 $x^T$를 곱하면 $x^T A^T A x = \lVert Ax \rVert^2 = 0$이므로 $Ax = 0$이다. 열들이 독립이면 $x = 0$이어야 한다. 따라서 $A^T A$의 영공간은 영벡터뿐이다.

## 5 최소제곱

세 점 $(t, b) = (1, 1), (2, 2), (3, 2)$를 지나는 직선 $b = C + Dt$를 찾는다고 하자. 세 점은 한 직선 위에 있지 않으므로 다음 연립방정식은 해가 없다.

$$
\begin{bmatrix} 1 & 1 \\ 1 & 2 \\ 1 & 3 \end{bmatrix} \begin{bmatrix} C \\ D \end{bmatrix} = \begin{bmatrix} 1 \\ 2 \\ 2 \end{bmatrix}
$$

대신 오차의 제곱합 $\lVert Ax - b \rVert^2 = \lVert e \rVert^2$를 최소화하는 $C$와 $D$를 찾는다. 이것이 최소제곱(least squares) 문제이며 해는 정규 방정식으로 구한다.

$$
A^T A = \begin{bmatrix} 3 & 6 \\ 6 & 14 \end{bmatrix}, \quad A^T b = \begin{bmatrix} 5 \\ 11 \end{bmatrix}
\quad \Longrightarrow \quad \hat{x} = \begin{bmatrix} C \\ D \end{bmatrix} = \begin{bmatrix} 2/3 \\ 1/2 \end{bmatrix}
$$

최적의 직선은 $b = 2/3 + t/2$이다. 사영 $p$와 오차 $e$는 다음과 같다.

$$
p = A\hat{x} = \begin{bmatrix} 7/6 \\ 5/3 \\ 13/6 \end{bmatrix}, \quad e = b - p = \begin{bmatrix} -1/6 \\ 1/3 \\ -1/6 \end{bmatrix}
$$

$e$는 $A$의 두 열 $(1, 1, 1)$과 $(1, 2, 3)$에 모두 직교한다. 실제로 내적을 계산하면 둘 다 0이다.

미적분으로 풀어도 같은 결과가 나온다. 오차의 제곱합을 다음과 같이 쓴다.

$$
E = (C + D - 1)^2 + (C + 2D - 2)^2 + (C + 3D - 2)^2
$$

$E$를 $C$와 $D$로 각각 편미분하여 0으로 두면 정규 방정식과 같은 두 식이 나온다.
