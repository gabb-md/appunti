# Pagina 1530

$\Huge{\mathbf{Esercizio\ 246.}}$

Nelle seguenti espressioni, determinare le forme indeterminate.

$\mathbf{a.}$


$$
\lim_{ x \to 0^{+} } 1^{\frac{1}{x}}
$$

Questa è una forma indeterminata del tipo $1^{+\infty}$, ma può essere facilmente risolta notando che la base è esattamente uguale ad $1$, quindi:

$$
\lim_{ x \to 0^{+} } 1^{\frac{1}{x}}=1.
$$

$\mathbf{b.}$


$$
\lim_{ x \to +\infty } \left( 1+\frac{3}{x} \right)^{x}=L
$$

Questa espressione è una forma indeterminata del tipo $1^{+\infty}$, ma a differenza della $\mathbf{a.}$, la base non è esattamente uguale ad $1$, quindi si sfrutta un limite notevole:

$$
\lim_{ \frac{x}{3} \to +\infty } \left(\left( 1+ \frac{1}{\frac{x}{3}} \right)^{\frac{x}{3}}\right )^{3}=e^{3}
$$

$\mathbf{c.}$


$$
\lim_{ x \to 1 } \left( \frac{2}{1-x} \right)^{x}
$$

La seguente non è una forma indeterminata perché è del tipo $\infty^{1}=\infty$, però il limite non esiste perché il limite destro non esiste (poiché il dominio della funzione è $x<1$).

$\mathbf{d.}$


$$
\lim_{ x \to +\infty } x^{\frac{1}{x+1}}=\lim_{ x \to +\infty } e^{\frac{\ln x}{x+1}}
$$

Il limite è nella forma indeterminata $\infty^{0}$, trasformato in una nuova forma indeterminata $\frac{\infty}{\infty}$. Non si può eliminare la forma indeterminata con gli strumenti a nostra disposizione, perciò si propone un procedimento alternativo per giungere ad un risultato.

Si nota innanzitutto che:

$$
\sqrt{ x }> \ln x \iff e^{\sqrt{ x }}> x
$$

che è sempre vero, poiché l'esponenziale è positiva, crescente monotona e definitivamente sempre maggiore di una funzione lineare. Allo stesso modo:

$$
\frac{1}{x}< \ln x \iff e^{ \frac{1}{x}}< x
$$

Per $x$ *grandi* l'affermazione è vera, poiché in tal caso $\frac{1}{x} \to 0 \implies e^{\frac{1}{x}} \to 1$, mentre $x \to +\infty$.

Per $x$ *grandi* allora vale che:

$$
\frac{1}{x}< \ln x< \sqrt{ x } \qquad (1)
$$

Si considera ora:

$$
f(x)= e^{\frac{1}{x+1}}
$$

Che è sempre maggiore di $1$, quindi nell'elevamento a potenza della $(1)$:

$$
e^{\frac{1}{x^{2}+x}}< e^{\frac{\ln x}{x+1}}< e^{\frac{\sqrt{ x }}{x+1}}
$$

Per $x \to +\infty$ si vede che:

$$
\frac{1}{x^{2}+x} \to 0,\qquad \frac{\sqrt{ x }}{x+1}=\frac{x}{x\left( \sqrt{ x }+ \frac{\sqrt{ x }}{x} \right)}= \frac{1}{\sqrt{ x }+\frac{x}{x\sqrt{ x }}}=\frac{1}{\sqrt{ x }+\frac{1}{\sqrt{ x }}}\to 0
$$

Sostituendo brutalmente:


$$
1< e^{\frac{\ln x}{x+1}}<1
$$

Si può dedurre che:

$$
\lim_{ x \to +\infty } e^{\frac{\ln x}{x+1}}=1
$$

che è anche il risultato del limite di partenza.

> ***NOTA:*** *la sovrastante non è da intendersi come una dimostrazione formale, ma come un'intuizione vincente, giustificata dal teorema del confronto.*

---

$\Huge{\mathbf{Esercizio\ 248.}}$


$$
	\lim_{ x \to 0^{+} } (2x)^{\frac{1}{\ln (2x)}}=e^{\ln (2x) \cdot \frac{2}{\ln (2x)}}=e^{2}
$$

---

$\Huge{\mathbf{Esercizio\ 249.}}$


$$
\lim_{ x \to \infty } x^{\frac{1}{\ln x}}=\lim_{ x \to \infty } e^{\ln x \cdot\frac{1}{\ln x}}=e
$$


---

$\Huge{\mathbf{Esercizio\ 250.}}$

$$
\lim_{ x \to 0^{+} } \left( \frac{x^{2}}{4} \right)^{\frac{1}{3\ln x}}= \lim_{ x \to 0^{+} } e^{2\ln\left( \frac{x}{2} \right) \cdot \frac{1}{3\ln x}}=\lim_{ x \to 0^{+} } e^{\frac{2\ln x-\ln 4}{3\ln x}}=\lim_{ x \to 0^{+} } e^{\frac{2}{3}-\frac{\ln 4}{3\ln x}}=e^{\frac{2}{3}}
$$

---

$\Huge{\mathbf{Esercizio\ 251.}}$


$$
\lim_{ x \to 0^{+} } \left( \frac{x}{2} \right)^{\frac{-3}{\ln x}}=\lim_{ x \to 0^{+} } e^{\frac{-3(\ln x-2)}{\ln x}}=\lim_{ x \to 0^{+} } e^{\frac{6-3\ln x}{\ln x}}=\lim_{ x \to 0^{+} } e^{\frac{6}{\ln x}-3}=e^{-3}=\frac{1}{e^{3}}
$$

---

$\Huge{\mathbf{Esercizio\ 257.}}$

Indicare le forme indeterminate nei limiti seguenti.

$\mathbf{a.}$


$$
\lim_{ x \to \pm\infty }\left( \frac{1}{x}-\frac{3}{x^{2}} \right)=0-0=0
$$

Non si hanno forme indeterminate.

$\mathbf{b.}$


$$
\lim_{ x \to 0 } -\frac{1}{x^{3}}
$$

Non è presente una forma indeterminata, ma il limite non esiste.

$\mathbf{c.}$


$$
\lim_{ x \to -\infty } 2x^{2}+x^{3}=+\infty-\infty
$$


Questa è una forma indeterminata, ma facilmente risolta:

$$
\lim_{ x \to -\infty } 2x^{2}+x^{3}=\lim_{ x \to -\infty } x^{3}\left( \frac{2}{x}+1 \right)=-\infty
$$

$\mathbf{d.}$


$$
\lim_{ x \to 0 } (x^{2}-3x^{3})=0-0=0
$$

Non c'è nessuna forma indeterminata.

---

$\Huge{\mathbf{Esercizio\ 258.}}$

$\mathbf{a.}$


$$
\lim_{ x \to \frac{\pi}{2} } x\tan x
$$

$\mathbf{b.}$


$$
\lim_{ x \to -\infty } \frac{e^{x}}{x}=\frac{0}{-\infty}=0
$$

Non è una forma indeterminata.

$\mathbf{c.}$


$$
\lim_{ x \to 0^{+} } xe^{\frac{1}{x}}
$$

Il limite è nella forma indeterminata $0 \cdot +\infty$.

$\mathbf{d.}$


$$
\lim_{ x \to +\infty } x^{2}\sin x=+\infty
$$

Il limite è infinito, perché il primo fattore cresce illimitatamente, mentre il secondo è semre compreso tra $[-1,1]$.

---

# Pagina 1534

$\Huge{\mathbf{Esercizio\ 347.}}$


$$
\lim_{ x \to 0 } \frac{x}{\sin x}=1
$$


Poiché questo è semplicemente il reciproco del limite notevole $\lim_{ x \to 0 } \frac{\sin x}{x}$.

---

$\Huge{\mathbf{Esercizio\ 348.}}$



$$
\lim_{ x \to 0 } \frac{\sin x}{2x}=\frac{1}{2}\lim_{ x \to 0 } \frac{\sin x}{x}=\frac{1}{2} \cdot 1 =\frac{1}{2}
$$

dallo stesso limite notevole.

---

$\Huge{\mathbf{Esercizio\ 349.}}$


$$
L=\lim_{ x \to 1 } \frac{(1-\cos x)^{2}}{x^{2}}
$$

Per $x\to 1$ l'espressione è determinata:


$$
L=\frac{(1-\cos 1)^{2}}{1^{2}}=(1-\cos 1)^{2}
$$

---

$\Huge{\mathbf{Esercizio\ 350.}}$


$$
\lim_{ x \to 0 } \frac{\cos x-1}{(4x)^{2}}=-\frac{1}{16}\lim_{ x \to 0 } \frac{1-\cos x}{x^{2}}=-\frac{1}{16} \cdot \frac{1}{2}=-\frac{1}{32}
$$

---

$\Huge{\mathbf{Esercizio\ 351.}}$


$$
\lim_{ x \to 0 } \frac{\tan x}{x}=\lim_{ x \to 0 } \frac{\sin x}{\cos x} \cdot \frac{1}{x}=\lim_{ x \to 0 } \frac{\sin x}{x} \cdot \lim_{ x \to 0 } \frac{1}{\cos x}=1 \cdot 1=1
$$

---

$\Huge{\mathbf{Esercizio\ 352.}}$


$$
\lim_{ x \to 0 } \frac{x+\sin x}{x}=\lim_{ x \to 0 } \frac{x}{x}+\lim_{ x \to 0 } \frac{\sin x}{x}=1+1=2
$$

---

$\Huge{\mathbf{Esercizio\ 353.}}$


$$
\lim_{ x \to 0 } \frac{\cos ^{2}x-1}{2x}=\lim_{ x \to 0 } \frac{\sin ^{2}x}{2x}=\lim_{ x \to 0 } \frac{\sin x}{x} \cdot \lim_{ x \to 0 } \frac{\sin x}{2}= 1 \cdot 0 =0
$$

---

$\Huge{\mathbf{Esercizio\ 354.}}$


$$
\lim_{ x \to 0 } \frac{2\tan x +x}{x}= \lim_{ x \to 0 } \frac{2\tan x}{x}+\lim_{ x \to 0 } \frac{x}{x}= \\ \\ =2\lim_{ x \to 0 } \frac{\tan x}{x}+1=2 \lim_{ x \to 0 } \frac{\sin x}{x} \cdot \lim_{ x \to 0 } \frac{1}{\cos x}+1=2+1=3 
$$

---

















$\mathbf{}$





















