# week4

## 1.6-5

求出常数 $a$ 与 $b$, 使

$$
\lim_{x\to+\infty}[\frac{x^2+1}{x+1}-(ax+b)]=0.
$$

试说明几何意义.

## 1.6-7

证明 $\lim_{x\to+\infty}(1+\frac1x)^{x^2}=+\infty$.

## 1.6-9

设 $\lim_{x\to+\infty}\frac{f(x)}x=0$, 且 $f(x)>0$ ($x>0$). 证明 $\lim_{x\to+\infty}(1+\frac1x)^{f(x)}=1$.

## 1.6-10

设 $y=D(x)$ 为 Dirichlet 函数. 证明: 对于任意一点 $a\in\mathbb{R}$, 极限 $\lim_{x\to{}a}D(x)$ 不存在.

## 1.6-11

求极限: $\lim_{x\to+\infty}\frac{(\ln{}x)^5}{x}$.

## 1.7-1

指出下列函数的间断点及其类型:

(1) $y=\operatorname{sgn}(\sin{}x)$;

(2)

$$
y=f(x)=\begin{cases}x^2e^x,&x>0,\\sin\frac{\pi}{1+x^2},&x<0,\\1,&x=0;\end{cases}
$$

(3) $y=\cos\{(x-[x])\pi\}$;

(4)

$$
y=f(x)=\begin{cases}e^{\sin\frac1x},&x\ne0,\\0,&x=0.\end{cases}
$$

## 1.7-2-2

试用 $\varepsilon$-$\delta$ 语言证明: 若 $y=f(x)$ 在 $a$ 点连续, 则 $y=\lvert{}f(x)\rvert$ 在 $a$ 点连续.

## 1.7-3

利用初等函数的连续性求下列极限:

(1) $\lim_{x\to0}\cos(\sqrt{1+x^2}-1)$;

(2) $\lim_{x\to0}e^{\frac{\sin{}x}{\sin2x}}$;

(3) $\lim_{x\to\infty}\arctan\frac{\sqrt{x^4+2}}{1+x^2}$;

(4) $\lim_{x\to5}x^{\sqrt{x}}$;

(5) $\lim_{x\to\infty}(1+\frac1x+\frac1{x^2})^{x+\sqrt{x}}$.

## 1.7-4

设 $y=f(x)$ 在 $(a,b)$ 中连续. 又设 $x=g(t)$ 当 $t\to\infty$ 时有极限, 且极限落在 $(a,b)$ 之中. 试证明

$$
\lim_{t\to\infty}f(g(t))=f(\lim_{t\to\infty}g(t)).
$$

## 1.7-5

设 $y=f(x)$ 及 $y=g(x)$ 在实数域 $\mathbb{R}$ 中有定义且连续. 假定 $f(x)=g(x)$ 对一切 $x\in\mathbb{Q}$ 成立, 试证明 $f(x)\equiv{}g(x)$ 对一切 $x\in\mathbb{R}$ 成立.

## 1.7-6

设 $t_1$ 与 $t_2$ 是任意两个实数. 请在不利用公式 $e^{t_1+t_2}=e^{t_1}\cdot{}e^{t_2}$ 的条件下, 证明下列极限等式:

$$
\lim_{x\to\infty}[(1+\frac{t_1}{x})(1+\frac{t_2}{x})]^x=e^{t_1+t_2}.
$$

## 1.8-2

设 $y=f(x)$ 在 $(a,b)$ 上连续. 又设 $x_1,x_2,x_3$ 为 $(a,b)$ 中三点, $x_1<{}x_2<{}x_3$. 令

$$
\eta=\frac13[f(x_1)+f(x_2)+f(x_3)].
$$

证明: 在 $[x_1,x_3]$ 中存在一点 $\xi$, 使得 $f(\xi)=\eta$.

## 1.8-3

设 $y=f(x)$ 在 $\left[a,+\infty\right)$ 中连续, 并且 $\lim_{x\to+\infty}f(x)=l$, 且 $l>f(a)$. 证明: 对于任一数 $\eta$ 满足 $f(a)<\eta<{}l$, 一定存在一个点 $\xi\in(a,+\infty)$, 使得 $f(\xi)=\eta$.

## 1.8-4

设 $y=f(x)$ 在 $\left[a,+\infty\right)$ 上连续, 且 $\lim_{x\to+\infty}f(x)$ 存在. 证明: $f$ 在 $\left[a,+\infty\right)$ 上为有界函数.

## 1.8-5

设 $y=f(x)$ 在 $(a,b)$ 中连续. 又设 $x_1,x_2\in(a,b)$, $x_1<{}x_2$, $m_1>0$, $m_2>0$. 证明: 存在一点 $\xi\in(a,b)$, 使得

$$
f(\xi)=\frac{m_1f(x_1)+m_2f(x_2)}{m_1+m_2}.
$$

## 1.8-6

设 $f:[0,1]\to[0,1]$ 为连续映射. 证明: 它在 $[0,1]$ 中至少有一个不动点, 也即存在一个点 $x_0\in[0,1]$, 使得 $f(x_0)=x_0$.
