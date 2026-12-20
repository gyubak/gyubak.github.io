---
title: "선형대수 10: 고유값과 고유벡터, 대각화"
date: 2026-12-16 10:10:00 +0900
section: fundamentals
subject: 선형대수
tags: [linear algebra]
---

> 이 게시글은 MIT OpenCourseWare 강의를 듣고 노트한 자료를 가지고 AI를 이용해 정리한 게시글입니다. 불충분한 노트 일부에 대하여 AI가 내용을 보충했을 수 있습니다. 강의는 MIT 18.06 Linear Algebra, Spring 2005(https://youtube.com/playlist?list=PLE7DDD91010BC51F8) Lecture 21, 22에 해당합니다.

## Summary

고유벡터는 $A$를 곱해도 방향이 바뀌지 않는 벡터이고 고유값은 그때 곱해지는 배수이다. 고유값은 $\det(A - \lambda I) = 0$으로 구한다. 독립인 고유벡터가 $n$개 있으면 $A = S\Lambda S^{-1}$로 대각화할 수 있고 거듭제곱이 $A^k = S\Lambda^k S^{-1}$로 단순해진다. 이를 이용하면 $u_{k+1} = Au_k$ 형태의 차분 방정식을 고유값의 거듭제곱으로 풀 수 있다.

## 1 고유값과 고유벡터

행렬 $A$를 벡터 $x$를 입력받아 $Ax$를 출력하는 변환으로 생각하자. 대부분의 $x$는 $A$를 곱하면 방향이 바뀐다. 그런데 $Ax$가 $x$와 평행한 특별한 벡터들이 있다. 이 벡터들을 고유벡터(eigenvector)라 하고 그때의 배수 $\lambda$를 고유값(eigenvalue)이라 한다.

$$
Ax = \lambda x
$$

$\lambda = 0$이면 $Ax = 0$이므로 고유값 0의 고유벡터는 영공간의 벡터이다.

### 1.1 예

- **사영 행렬** $P$: 사영할 평면 위의 벡터는 $Px = x$이므로 고유값이 1이다. 평면에 수직인 벡터는 $Px = 0$이므로 고유값이 0이다.
- **치환 행렬** $$\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$$: $x = (1, 1)$은 그대로이므로 고유값이 1이다. $x = (1, -1)$은 부호만 바뀌므로 고유값이 $-1$이다.

## 2 고유값을 구하는 방법

$Ax = \lambda x$를 $(A - \lambda I)x = 0$으로 옮겨 쓴다. 고유벡터는 0이 아닌 벡터이므로 $A - \lambda I$의 영공간에 0이 아닌 벡터가 있어야 한다. 즉, $A - \lambda I$는 특이 행렬이고 행렬식이 0이다.

$$
\det(A - \lambda I) = 0
$$

이 식을 특성 방정식(characteristic equation)이라 한다. 특성 방정식으로 고유값을 먼저 구한다. 이어서 각 고유값에 대해 $(A - \lambda I)x = 0$을 풀어 고유벡터를 구한다. 이때 4편처럼 자유 변수에 1을 넣으면 된다.

$$
A = \begin{bmatrix} 3 & 1 \\ 1 & 3 \end{bmatrix}: \quad
\det \begin{bmatrix} 3 - \lambda & 1 \\ 1 & 3 - \lambda \end{bmatrix} = \lambda^2 - 6\lambda + 8 = 0
\quad \Longrightarrow \quad \lambda = 4, 2
$$

$\lambda = 4$의 고유벡터는 $(1, 1)$이고 $\lambda = 2$의 고유벡터는 $(1, -1)$이다. 이 $A$는 1.1의 치환 행렬에 $3I$를 더한 것이다. 그래서 고유벡터는 같고 고유값만 3씩 커졌다.

## 3 대각합과 행렬식

고유값의 합은 대각 성분의 합인 대각합(trace)과 같고 고유값의 곱은 행렬식과 같다.

$$
\lambda_1 + \lambda_2 + \cdots + \lambda_n = a_{11} + a_{22} + \cdots + a_{nn}, \quad \lambda_1 \lambda_2 \cdots \lambda_n = \det A
$$

위의 예에서 $4 + 2 = 3 + 3$이고 $4 \times 2 = 9 - 1$이다. 계산한 고유값을 검산할 때 유용하다.

## 4 주의할 경우

### 4.1 복소수 고유값

90도 회전 행렬 $$Q = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$$은 대각합이 0이고 행렬식이 1이다. 따라서 $\lambda^2 + 1 = 0$이고 고유값은 $i$와 $-i$이다. 평면의 모든 벡터가 90도 회전하므로 회전 전과 평행한 실수 벡터가 없기 때문이다. 이 $Q$는 직교 행렬이다.

### 4.2 고유벡터의 부족

행렬 $$A = \begin{bmatrix} 3 & 0 \\ 1 & 3 \end{bmatrix}$$은 삼각행렬이므로 고유값이 대각 성분인 3과 3이다. 그런데 $$A - 3I = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$$의 영공간은 1차원이므로 독립인 고유벡터는 $(0, 1)$ 하나뿐이다. 이처럼 고유값이 중복되면 고유벡터가 부족할 수 있다.

## 5 대각화

### 5.1 $S^{-1}AS = \Lambda$

$A$의 독립인 고유벡터 $n$개를 열로 놓은 행렬을 $S$라 하자. $A$에 $S$를 곱하면 각 열이 $Ax_i = \lambda_i x_i$가 된다.

$$
AS = A \begin{bmatrix} x_1 & \cdots & x_n \end{bmatrix} = \begin{bmatrix} \lambda_1 x_1 & \cdots & \lambda_n x_n \end{bmatrix} = S\Lambda
$$

여기서 $\Lambda$는 고유값을 대각선에 놓은 대각 행렬이다. $S$가 가역이므로 다음과 같이 쓸 수 있다.

$$
S^{-1}AS = \Lambda, \quad A = S\Lambda S^{-1}
$$

$S$가 가역이려면 독립인 고유벡터가 $n$개 있어야 한다. 고유값이 모두 다르면 고유벡터는 항상 독립이다. 고유값이 중복되면 경우에 따라 다르다. 단위 행렬은 고유값이 모두 1이지만 모든 벡터가 고유벡터이다. 반면 4.2의 행렬은 고유벡터가 부족하여 대각화할 수 없다.

### 5.2 거듭제곱

대각화의 가장 큰 장점은 거듭제곱이 쉬워진다는 것이다. 가운데의 $S^{-1}S$가 계속 상쇄되기 때문이다.

$$
A^k = (S\Lambda S^{-1})(S\Lambda S^{-1}) \cdots (S\Lambda S^{-1}) = S\Lambda^k S^{-1}
$$

$\Lambda^k$는 대각 성분을 각각 $k$제곱하기만 하면 된다. 따라서 모든 고유값의 절댓값이 1보다 작으면 $k \to \infty$일 때 $A^k \to 0$이다. 이런 행렬을 안정(stable) 행렬이라 한다. 반면 절댓값이 1보다 큰 고유값이 있으면 $A^k$는 발산한다.

## 6 차분 방정식 $u_{k+1} = Au_k$

### 6.1 풀이

$u_{k+1} = Au_k$는 현재 상태 $u_k$에서 다음 상태를 구하는 선형 이산시간 시스템이다. 공학에서는 상태 공간 방정식이라고도 한다. $Ax = b$가 정적인 문제였다면 이 식은 시간에 따라 변하는 동적인 문제이다. 해는 $u_k = A^k u_0$이며 다음 순서로 구한다.

1. 초기 상태를 고유벡터의 결합으로 나타낸다. $u_0 = c_1 x_1 + \cdots + c_n x_n$이며 이는 $u_0 = Sc$를 푸는 것과 같다.
2. 각 고유벡터 성분에 고유값의 거듭제곱을 곱한다.

$$
u_k = A^k u_0 = c_1 \lambda_1^k x_1 + c_2 \lambda_2^k x_2 + \cdots + c_n \lambda_n^k x_n = S\Lambda^k c
$$

고유벡터 방향으로 나누면 각 성분이 서로 섞이지 않고 따로 변한다. 이것이 고유벡터를 쓰는 이유이다.

### 6.2 피보나치 수열

피보나치 수열 $0, 1, 1, 2, 3, 5, 8, 13, \dots$은 $F_{k+2} = F_{k+1} + F_k$를 만족한다. 이 식은 2계 방정식이므로 상태 벡터를 $u_k = (F_{k+1}, F_k)$로 정의하여 1계 시스템으로 바꾼다.

$$
\begin{aligned}
F_{k+2} &= F_{k+1} + F_k \\
F_{k+1} &= F_{k+1}
\end{aligned}
\quad \Longrightarrow \quad
u_{k+1} = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix} u_k
$$

특성 방정식은 $\lambda^2 - \lambda - 1 = 0$이므로 고유값은 다음과 같다.

$$
\lambda_1 = \frac{1 + \sqrt{5}}{2} \approx 1.618, \quad \lambda_2 = \frac{1 - \sqrt{5}}{2} \approx -0.618
$$

고유벡터는 $x_i = (\lambda_i, 1)$이다. 초기 상태 $u_0 = (1, 0)$을 고유벡터로 나타내면 $u_0 = (x_1 - x_2)/\sqrt{5}$이다. 따라서 다음 공식을 얻는다.

$$
F_k = \frac{\lambda_1^k - \lambda_2^k}{\sqrt{5}}
$$

$\lvert \lambda_2 \rvert < 1$이므로 $k$가 커지면 $\lambda_2^k$는 사라진다. 그래서 $F_{100} \approx 1.618^{100} / \sqrt{5}$처럼 큰 고유값 하나가 수열의 증가율을 결정한다.

### 6.3 미분 방정식으로의 연결

피보나치 수열을 선형대수로 푼 것은 연속 시간 시스템 $du/dt = Au$를 풀기 위한 준비이다. 차분 방정식의 해는 고유값의 거듭제곱 $\lambda^k$의 선형 결합이다. 미분 방정식의 해는 고유값의 지수 함수 $e^{\lambda t}$의 선형 결합이며 다음 글에서 다룬다.
