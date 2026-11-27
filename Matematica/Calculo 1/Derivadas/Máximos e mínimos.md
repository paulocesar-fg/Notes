#math #funcoes 

## Definições

**DEF 1.** Sejam $f$ uma função, $A \subset D_{f}$ e $p \in A$ dizemos que $f(p)$ é o **valor máximo** de f em A ou que **p é um ponto máximo** de  f em A se $f(x)\leq f(p)$ para todo $x \in A$. Se $f(x) \geq f(p)$ para todo x em A, dizemos que $f(p)$ é o **valor mínimo** de f em A ou que p é **um ponto mínimo de f** em A.

[Grafico aqui]

**DEF 2.** Sejam f uma função e $p \in D_{f}$ , dizemos que f(p) é o **valor máximo global** de f ou  que p é **um ponto de máximo global** de f, se para todo x em $D_{f}$, $f(x) \leq f(p)$. Se, para todo x em $D_{f}$ , $f(x)\geq f(p)$, diremos então que $f(p)$ é um **ponto mínimo global de f**.

**DEF 3.** Sejam f um função e $p \in D_{f}$. Dizemos que **p é ponto máximo local** de f se existir r >0 tal que $f(x) \leq f(p)$, para todo x em $]p -r, p +r[ \cap D_{f}$. Por outro lado doemoz que **p é ponto mínimo local** de f se existir r  > 0 tal que $f(x) \geq f(p)$

[Grafico aqui]

PS: Uma boa maneira de se determinar pontos máximos e mínimos de um função é estudá-la com relação a **crescimento e decrescimento.**

## Condição necessária e condições suficientes para máximos e mínimos locais.

**Teorema 1.** Seja f uma função derivável em p, em que p é um ponto interior a $D_{f}(p \in D_{f})$. Uma condição necessária para que p seja **ponto de maimo e mínimo local** é que $f'(p) = 0$.
PS: p é um ponto crítico ou ponto estacionário de f se $f'(p) = 0$.

**Teorema 2.** Sejam f um função que admite derivada de 2ª ordem contínua no intervalo $I \text{ e }  p \in I$.
$$f'(p)=0 \text{ e } f''(p) > 0 \implies \text{ p é ponto de mínimo local}$$
$$f'(p)=0 \text{ e } f''(p) < 0 \implies \text{ p é ponto de máximo local}$$
$$f'(p)=0 \text{ e } f''(p) = 0 \implies \text{ p é ponto de inflexão}$$
## Máximo e mínimo de função contínua em intervalo fechado
Suponhamos f derivável em (a, b). Seja f(p) o valor máximo de f em (a, b); deste modo, p ou é extremidade de (a,b) ou $p \in (a,b)$. Se $p \in (a,b)$, pelo teorema 1, f'(p) = 0. Sendo assi, para obter o valor máximo basta comprar os pontos críticos de f com os valores de sua extremidade, o maior deles será o ponto máximo, o menor será o ponto mínimo.

## Exemplos de máximos e mínimos

a) $f(x) = \frac{x}{1+x²}$
Solução
$$\begin{flalign*}
& f'(x) = \frac{(x)'(1+x²)-(1+x²)'(x)}{(1+x²)²} \\
& = \frac{{-2x² + x²+1}}{(1+x²)²} = \frac{-x²+1}{(1+x²)²} \\ \\
&\text{ Como (1+x²)² é maior que 0 para todo } x \in \mathbb{R}, \text{ o sinal de } f'(x) \text{ depende apenas do numerador} \\
&f'(x) < 0 \text{ se } \{ x \in \mathbb{R} : x <  -1 \lor x >1 \} \\
&f'(x) > 0 \text{ se } \{ x \in \mathbb{R} : -1 < x < 1\} \\
&f'(x) = 0 \text{ se } x \in \{ -1,1 \} \\
&\text{Portanto, os máximo local é } 1 \text{ e } f(1) = \frac{1}{2} \text{e o mínimo local é } -1 \text{ e } f(-1)=-\frac{1}{2} \\ \\
&\text{Agora vamos estudar os máximos e mínimos globais} \\
&\lim_{ x \to \infty } \frac{{x}}{1+x²}= \frac{x²}{x²}\left( \frac{\frac{1}{x}}{\frac{1}{x²}+1} \right) = \frac{0}{1} = 0 \\
&\lim_{ x \to -\infty }{\frac{x}{1+x²}} =  0 \\
&\text{Sendo assim, 1 é ponto máximo global e 01 é ponto mínimo global.} 
\end{flalign*}$$
<hr>

b) $f(x) = xe^{-2x}$
Solução
$$\begin{flalign*}
&f(x) = (x)'(e^{-2x}) + (e^{-2x})'x = e^{-2x} + -2xe^{-2x} = (-2x+1)e^{-2x}\\ \\
&\text{Como } e^{-2x} > 0 \text{ para todo x real, o sinal de f'(x) depende exclusivamente de (-2x + 1).Temos} \\
&f'(x) > 0 \text{ se } x < \frac{1}{2}, f'(x) < 0 \text{ se } x > \frac{1}{2} \text{ e } f'(x)= 0 \text{ se } x=\frac{1}{2}.\\
&\text{ Logo, } \frac{1}{2} \text{ é ponto máximo local e global de f, pois}\\
&\lim_{ x \to \infty }{xe^{-2x}}= \lim_{ x \to \infty }  \frac{x}{\frac{1}{e^{-2x}}}=[\text{L'Hospital}]\lim_{ x \to \infty } {\frac{1}{2e^{2x}}}=0 \\
&\lim_{ x \to \infty }{xe^{-2x}}=-\infty    

\end{flalign*}$$

 