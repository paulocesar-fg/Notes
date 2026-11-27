#math #calculo #derivadas 

Um função $f(x) = |x|$, por exemplo, não é derivável em $p=0$. Entretanto, f é contínua em p=0.
Deste modo, **continuidade não implica derivalibilidade**. Contudo,  **derivalibilidade  implica continuidade**

**Teorema.** Se f for derivável em p, então f será contínua em p.

### Demonstração

Pela hipótese, $f$ é derivável em p, logo $\lim_{ x \to p }{\frac{f(x)-f(p)}{x-p}}$ existe e é igual a $f'(p)$. Assim , precisa-se provar que $f$ é contínua em $p$, isto é, $\lim_{ x \to p }f(x)=f(p)$. Temos pela equação da reta tangente:
$$f(x)- f(p) = {\frac{f(x)-f(p)}{x-p}} (x-p)$$
daí 
$$\lim_{ x \to p }[f(x)-f(p)]=\lim_{ x \to p }{\frac{f(x)-f(p)}{x-p}} \lim_{ x \to p }{(x-p)}=f'(p)\cdot 0 =0 $$
Ou seja,
$$\lim_{ x \to p }[f(x)-f(p)]=0$$
e, portanto
$$\lim_{ x \to p } f(x)=f(p)$$
