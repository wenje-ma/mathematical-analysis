# week2

## 1.3-2-2

求极限:

$$
\lim_{n\to\infty}\left(\sqrt[n]{1}+\sqrt[n]{2}+\cdots+\sqrt[n]{100}\right).
$$

## 1.3-2-4

求极限: $\lim_{n\to\infty}\frac{\frac12+\frac1{2^2}+\cdots+\frac1{2^n}}{\frac13+\frac1{3^2}+\cdots+\frac1{3^n}}$.

## 1.3-2-6

求极限: $\lim_{n\to\infty}\frac{n^3+3n^2-100}{4n^3-n+2}$.

## 1.3-2-8

求极限: $\lim_{n\to\infty}\left(1+\frac1n\right)^{-2n}$.

## 1.3-2-10

求极限: $\lim_{n\to\infty}\sin\left(\pi\sqrt{n^2+1}\right)$.

## 1.3-3

根据极限的定义证明下列事实:

(1) 若 $\lim_{n\to\infty}a_n=l$, 则对于任意正整数 $k$, 都有

$$
\lim_{n\to\infty}a_{n+k}=l;
$$

(2) 若 $\lim_{n\to\infty}a_n=l$, 则有

$$
\lim_{n\to\infty}a_{2n-1}=l,\quad\lim_{n\to\infty}a_{2n}=l.
$$

## 1.3-4

设 $\lim_{n\to\infty}a_n=l$, 证明: $\lim_{n\to\infty}\left|a_n\right|=\left|l\right|$.

## 1.3-5

令 $x_1>\sqrt2$, $x_{n+1}=\frac12\left(x_n+\frac2{x_n}\right)$, $n=1,2,\cdots$. 证明:

(1) $x_n\ge\sqrt2$;

(2) $\left\{x_n\right\}$ 单调递减;

(3) $\lim_{n\to\infty}x_n$ 存在, 且 $\lim_{n\to\infty}x_n=\sqrt2$.

## 1.4-1

求下列极限:

(1) $\lim_{n\to\infty}\left(1+\frac1{n+1}\right)^{n-1}$;

(2) $\lim_{n\to\infty}\left(1-\frac1{n^2}\right)^{n^2+1}$;

(3) $\lim_{n\to\infty}\left(1+\frac3{3n+1}\right)^n$;

(4) $\lim_{n\to\infty}\left(\frac{n+3}{n+1}\right)^{n+1}$.

## 1.4-3-2

利用单调有界序列有极限, 证明序列

$$
a_n=\frac1{n+1}+\frac1{n+2}+\cdots+\frac1{2n}
$$

的极限存在.

## 1.4-4

令 $0<{}a<{}b$, $n$ 为正整数. 证明:

(1)

$$
\left(n+1\right)a^n<\frac{b^{n+1}-a^{n+1}}{b-a}<\left(n+1\right)b^n;
$$

(2) 令 $a=1+\frac1{n+1}$, $b=1+\frac1n$, 由上式推出 $\left(1+\frac1n\right)^n$ 严格递增, $\left(1+\frac1n\right)^{n+1}$ 严格递减.

## 1.4-5

证明

$$
\left(1+\frac1n\right)^n<{}e<\left(1+\frac1n\right)^{n+1},\quad{}n=1,2,\cdots.
$$

## 1.4-6

设 $\left\{a_n\right\}$ 为递增序列, 而 $\left\{b_n\right\}$ 为递减序列, 并假定 $\lim_{n\to\infty}\left(a_n-b_n\right)=0$. 证明 $\lim{}a_n$ 与 $\lim{}b_n$ 都存在, 且相等.

## 1.4-9

证明

$$
e=\lim_{n\to\infty}\left(1+1+\frac1{2!}+\cdots+\frac1{n!}\right).
$$

## 1.4-10

利用上题结果证明 $2<{}e<3$.

## 1.4-14

设有两个序列 $\left\{a_n\right\}$ 与 $\left\{b_n\right\}$, 其中 $\left\{a_n\right\}$ 为无穷小量, 而 $\left\{b_n\right\}$ 为有界序列, 即存在正数 $M$ 使得 $\left|b_n\right|\le{}M$ 对一切 $n$ 成立. 证明 $\lim_{n\to\infty}a_nb_n=0$.
