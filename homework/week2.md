# week2

## 1.3-2-2

求极限:

$$
\lim_{n\to\infty}(\sqrt[n]{1}+\sqrt[n]{2}+\cdots+\sqrt[n]{100}).
$$

## 1.3-2-4

求极限: $\lim_{n\to\infty}\frac{\frac12+\frac1{2^2}+\cdots+\frac1{2^n}}{\frac13+\frac1{3^2}+\cdots+\frac1{3^n}}$.

## 1.3-2-6

求极限: $\lim_{n\to\infty}\frac{n^3+3n^2-100}{4n^3-n+2}$.

## 1.3-2-8

求极限: $\lim_{n\to\infty}(1+\frac1n)^{-2n}$.

## 1.3-2-10

求极限: $\lim_{n\to\infty}\sin(\pi\sqrt{n^2+1})$.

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

设 $\lim_{n\to\infty}a_n=l$, 证明: $\lim_{n\to\infty}\lvert{}a_n\rvert=\lvert{}l\rvert$.

## 1.3-5

令 $x_1>\sqrt2$, $x_{n+1}=\frac12(x_n+\frac2{x_n})$, $n=1,2,\cdots$. 证明:

(1) $x_n\ge\sqrt2$;

(2) $\{x_n\}$ 单调递减;

(3) $\lim_{n\to\infty}x_n$ 存在, 且 $\lim_{n\to\infty}x_n=\sqrt2$.

## 1.4-1

求下列极限:

(1) $\lim_{n\to\infty}(1+\frac1{n+1})^{n-1}$;

(2) $\lim_{n\to\infty}(1-\frac1{n^2})^{n^2+1}$;

(3) $\lim_{n\to\infty}(1+\frac3{3n+1})^n$;

(4) $\lim_{n\to\infty}(\frac{n+3}{n+1})^{n+1}$.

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
(n+1)a^n<\frac{b^{n+1}-a^{n+1}}{b-a}<(n+1)b^n;
$$

(2) 令 $a=1+\frac1{n+1}$, $b=1+\frac1n$, 由上式推出 $(1+\frac1n)^n$ 严格递增, $(1+\frac1n)^{n+1}$ 严格递减.

## 1.4-5

证明

$$
(1+\frac1n)^n<{}e<(1+\frac1n)^{n+1},\quad{}n=1,2,\cdots.
$$

## 1.4-6

设 $\{a_n\}$ 为递增序列, 而 $\{b_n\}$ 为递减序列, 并假定 $\lim_{n\to\infty}(a_n-b_n)=0$. 证明 $\lim{}a_n$ 与 $\lim{}b_n$ 都存在, 且相等.

## 1.4-9

证明

$$
e=\lim_{n\to\infty}(1+1+\frac1{2!}+\cdots+\frac1{n!}).
$$

## 1.4-10

利用上题结果证明 $2<{}e<3$.

## 1.4-14

设有两个序列 $\{a_n\}$ 与 $\{b_n\}$, 其中 $\{a_n\}$ 为无穷小量, 而 $\{b_n\}$ 为有界序列, 即存在正数 $M$ 使得 $\lvert{}b_n\rvert\le{}M$ 对一切 $n$ 成立. 证明 $\lim_{n\to\infty}a_nb_n=0$.
