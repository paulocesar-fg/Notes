#math #inequacoes 

Sendo $f(x)$ e $g(x)$ duas funções na variável x, as inequações
$$\frac{f(x)}{g(x)}>0, \frac{f(x)}{g(x)} < 0, \frac{f(x)}{g(x)} \geq 0, \frac{f(x)}{g(x)}\leq 0$$
São denominadas inequações quociente
PS: $g(x) \neq 0$, pois isso causaria uma indefinição em R.

### Exemplos
Seja a inequação $\frac{3x+4}{1-x}\leq 2$ em R, temos
1º) Forma 
$$\frac{3x+4}{1-x}\leq 2 \implies \frac{3x+4}{1-x} -2 \leq 0 \implies \frac{3x+4-2(1-x)}{1-x}\leq 0 \implies \frac{5x + 2}{1-x} \leq 0$$
Pelo [[Quadro de Sinais]] teriamos
$$S=\left\{  x\in \mathbb{R} : x \leq -\frac{2}{5} \lor x > 1  \right\}$$
2º) Forma 
Podemos multiplicar a inequação $\frac{3x+4}{1-x}\leq 2$ multiplicando por $h(x) = 1-x$ e examinando dois casos

I] Caso: $(1-x) > 0$ logo $x < 1$ 
$$\begin{flalign*}
&\frac{3x+4}{1-x} \cdot {(1-x)} \leq 2(1-x) \implies 3x+4 \leq 2-2x \\
&\implies 5x \leq -2 \implies x \leq -\frac{2}{5} \\
&\text{Logo, } S_{1} = \left\{  x \in \mathbb{R} : x \leq -\frac{2}{5}  \right\} \cap \{ x \in \mathbb{R}: x < 1 \} = \left\{  x \in \mathbb{R} : x \leq -\frac{2}{5}  \right\}
\end{flalign*} $$
II] Caso: $(1-x) < 0$ logo $x > 1$
$$\begin{flalign*}
&\frac{3x+4}{1-x} \cdot {(1-x)} \geq  2(1-x) \implies 3x+4 \geq 2-2x \\
&\implies 5x \geq -2 \implies x \geq -\frac{2}{5} \\
&\text{Logo, } S_{2} = \left\{  x \in \mathbb{R} : x \geq -\frac{2}{5}  \right\} \cap \{ x \in \mathbb{R}: x > 1 \} = \{ x \in \mathbb{R} : x>1  \} 
\end{flalign*}$$
Portanto,
$$S = S_{1} \cap S_{2} = \left\{  x\in \mathbb{R} : x \leq -\frac{2}{5} \lor x > 1  \right\}$$
