---
title: "선형대수 8: 직교 행렬과 그람-슈미트"
date: 2026-12-16 10:08:00 +0900
section: fundamentals
subject: 선형대수
tags: [linear algebra]
---

> 이 게시글은 MIT OpenCourseWare 강의를 듣고 노트한 자료를 가지고 AI를 이용해 정리한 게시글입니다. 불충분한 노트 일부에 대하여 AI가 내용을 보충했을 수 있습니다. 강의는 MIT 18.06 Linear Algebra, Spring 2005(https://youtube.com/playlist?list=PLE7DDD91010BC51F8) Lecture 17에 해당합니다.

## Summary

정규직교 벡터를 열로 갖는 행렬 $Q$는 $Q^T Q = I$를 만족하며 정사각이면 $Q^T = Q^{-1}$이다. $Q$를 쓰면 사영과 최소제곱이 $P = QQ^T$와 $\hat{x} = Q^T b$로 단순해진다. 그람-슈미트 과정은 독립인 벡터들을 정규직교 벡터로 바꾸며 그 결과는 $A = QR$로 정리된다.

## 1 정규직교 벡터와 직교 행렬

벡터 $q_1, \dots, q_n$이 서로 직교하고 길이가 모두 1이면 정규직교(orthonormal)라 한다.

$$
q_i^T q_j = \begin{cases} 0 & (i \neq j) \\ 1 & (i = j) \end{cases}
$$

정규직교 벡터를 열로 놓은 행렬 $Q$는 다음을 만족한다.

$$
Q^T Q = I
$$

$Q$가 정사각이면 이를 직교 행렬(orthogonal matrix)이라 한다. 이때 $Q^T Q = I$이므로 $Q^T$가 곧 역행렬이다. 즉, $Q^T = Q^{-1}$이다. 직교 행렬이라는 이름과 달리 열들은 직교할 뿐 아니라 길이도 1이어야 한다.

직교 행렬의 예는 다음과 같다.

$$
\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}, \quad
\begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}, \quad
\frac{1}{\sqrt{2}} \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}
$$

첫 번째는 치환 행렬이고 두 번째는 회전 행렬이다. 세 번째처럼 길이를 1로 맞추기 위해 상수를 곱해야 하는 경우가 많다.

## 2 $Q$가 계산을 단순하게 만드는 이유

7편의 사영 행렬에 $A = Q$를 넣으면 $Q^T Q = I$이므로 가운데 역행렬이 사라진다.

$$
P = Q (Q^T Q)^{-1} Q^T = Q Q^T
$$

$Q$가 정사각이면 $QQ^T = I$이므로 $P = I$가 된다. 열공간이 전체 공간이므로 사영해도 아무것도 바뀌지 않는다는 뜻이다.

정규 방정식도 같은 방식으로 단순해진다.

$$
Q^T Q \hat{x} = Q^T b \quad \Longrightarrow \quad \hat{x} = Q^T b, \quad \hat{x}_i = q_i^T b
$$

즉, 각 성분은 $b$와 $q_i$의 내적 하나로 바로 구해진다. 역행렬을 구할 필요가 없다.

## 3 그람-슈미트 과정

독립이지만 직교하지 않는 벡터 $a$와 $b$와 $c$가 있다고 하자. 그람-슈미트(Gram-Schmidt) 과정은 이 벡터들을 먼저 서로 직교하는 벡터 $A$와 $B$와 $C$로 바꾸고 이어서 길이를 1로 나누어 정규직교 벡터 $q_1$과 $q_2$와 $q_3$을 만든다.

**첫 번째 벡터**: $A = a$로 그대로 둔다.

**두 번째 벡터**: $b$에서 $A$ 방향 성분을 뺀다. 남는 것은 7편의 사영에서 오차 $e$에 해당하므로 $A$와 직교한다.

$$
B = b - \frac{A^T b}{A^T A} A
$$

**세 번째 벡터**: $c$에서 $A$ 방향 성분과 $B$ 방향 성분을 모두 뺀다. 그러면 $C$는 $A$와 $B$에 모두 직교한다.

$$
C = c - \frac{A^T c}{A^T A} A - \frac{B^T c}{B^T B} B
$$

**정규화**: 각 벡터를 길이로 나눈다.

$$
q_1 = \frac{A}{\lVert A \rVert}, \quad q_2 = \frac{B}{\lVert B \rVert}, \quad q_3 = \frac{C}{\lVert C \rVert}
$$

벡터가 더 있어도 같은 방식으로 앞에서 만든 모든 방향의 성분을 빼면 된다.

### 3.1 예

$a = (1, 1, 1)$이고 $b = (1, 0, 2)$라 하자. $A^T b = 3$이고 $A^T A = 3$이므로 다음과 같다.

$$
A = \begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix}, \quad B = \begin{bmatrix} 1 \\ 0 \\ 2 \end{bmatrix} - \frac{3}{3} \begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix} = \begin{bmatrix} 0 \\ -1 \\ 1 \end{bmatrix}
$$

$A^T B = 0$이므로 두 벡터는 직교한다. 길이로 나누면 $q_1 = (1, 1, 1)/\sqrt{3}$이고 $q_2 = (0, -1, 1)/\sqrt{2}$이다. $q_1$과 $q_2$가 생성하는 공간은 $a$와 $b$가 생성하는 공간과 같다.

## 4 $A = QR$

소거법의 결과를 $A = LU$로 정리했듯이 그람-슈미트의 결과는 $A = QR$로 정리된다. $A$의 열 $a_1, \dots, a_n$을 정규직교 벡터 $q_1, \dots, q_n$으로 표현하면 다음과 같다.

$$
A = \begin{bmatrix} a_1 & a_2 & a_3 \end{bmatrix} = \begin{bmatrix} q_1 & q_2 & q_3 \end{bmatrix} \begin{bmatrix} q_1^T a_1 & q_1^T a_2 & q_1^T a_3 \\ 0 & q_2^T a_2 & q_2^T a_3 \\ 0 & 0 & q_3^T a_3 \end{bmatrix} = QR
$$

$R = Q^T A$는 상삼각행렬이다. 그람-슈미트 과정에서 $q_j$는 앞선 벡터 $a_1, \dots, a_{j-1}$의 성분을 모두 뺀 뒤 만들어진다. 따라서 $q_j$는 $a_1, \dots, a_{j-1}$과 직교하고 대각선 아래의 $q_j^T a_i$ $(i < j)$는 모두 0이 된다.

$A = QR$을 쓰면 최소제곱의 정규 방정식이 $R\hat{x} = Q^T b$로 단순해진다. $R$이 상삼각행렬이므로 후진 대입으로 바로 풀 수 있다.
