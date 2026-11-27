# Operazioni sui Limiti

$\mathbf{Teorema.}$

Siano $f$ e $g$ due funzioni definite in un intorno di $x_{0}$, e $h(x)=g(x)+f(x)$ se si ha che:

$$
\lim_{ x \to x_{0} } f(x)=L; \qquad \lim_{ x \to x_{0} } g(x)=l
$$

Si avrà che:

$$
\lim_{ x \to x_{0} } h(x)=L+l
$$

Se esattamente uno dei limiti è infinito, il limite della somma è l'infinito di segno concorde; lo stesso accade se i limiti sono entrambi finiti di segni concordi. Mentre, se i limiti sono entrambi infiniti, ma di segni discordi, il limite va calcolato in un altro modo.

La dimostrazione di questo teorema è già stata fornita nel capitolo sull'Introduzione ai Limiti.

$\mathbf{Teorema.}$

Si abbiano $k \in \mathbb{R}$ e una funzione $f$ definita in un intorno di $x_{0}$ e $g(x)=kf(x)$. Se:

$$
\lim_{ x \to x_{0}} f(x)=L, L \in \mathbb{R}
$$

Si ha che:

$$
\lim_{ x \to x_{0} } g(x)=kL 
$$

$\mathbf{Dimostrazione.}$

Si intende dimostrare che:

$$
\lim_{ x \to x_{0} } g(x)=kL
$$

Se $k \neq 0$:

$$
\lvert g(x)-kL \rvert < \varepsilon, \varepsilon>0\qquad (1)
$$

$$
\lvert kf(x)-kL \rvert < \varepsilon
$$

$$
\lvert k \rvert \lvert f(x)- L\rvert < \varepsilon 
$$


$$
\lvert f(x)-L \rvert < \frac{\varepsilon}{\lvert k \rvert }\qquad (1)^{*}
$$

Dato che, per ipotesi, $L$ è il limite di $f$ per $x \to x_{0}$, esiste un intorno di raggio $\delta$ per cui vale la $(1)^{*}$. Ripercorrendo i passaggi a ritroso, si vede che vale la $(1)$, quindi:

$$
\lvert x-x_{0} \rvert <\delta \implies \lvert g(x)-kL \rvert < \varepsilon
$$

Se $k=0$:

$$
\lvert g(x)-kL \rvert <\varepsilon, \varepsilon>0
$$

$$
\lvert kf(x)-kL \rvert <\varepsilon
$$
Cioè:

$$
\varepsilon>0
$$
Che è vero per ipotesi.


$\mathbf{Q.E.D.}\qquad\blacksquare$









