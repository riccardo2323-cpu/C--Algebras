# Campionamento Gabor per i moduli di Heisenberg generali

**Aggiornamento:** la verifica successiva è in [verifica-parte-8.md](verifica-parte-8.md). Essa costruisce il campionamento generale mantenendo le algebre finite originarie, mediante griglie traslate e periodizzazione congiunta della coordinata reale e di quella ciclica. Le taglie alternative di questa prima nota non sono quindi necessarie. Resta necessaria la distinzione fra nuovi moduli campionati generali e vecchi moduli dei capitoli 76–79. La nuova nota contiene la prova completa della costruzione proposta e individua separatamente il blocco nella prova letterale originale.

Nota di verifica matematica, separata dal libro. Riferimento: sorgente alla revisione `fb3f8ac47b8571ba183761fd5407fc7059dcbc70`.

## Portata e dipendenze

Si dimostra una costruzione mediante campionamento e periodizzazione per ogni modulo standard di dimensione positiva, senza ipotesi di primitività. Le proiezioni finite sono matrici di Gram di frame effettivamente campionati: non sono ottenute arrotondando una proiezione approssimata.

La revisione di controllo aggiunge tre complementi dimostrativi: taglie esattamente bilanciate (Appendice A), costruzione diretta del ponte di base con prove separate di reach e altezza (Appendice B), costanti metriche e dominio della D-norma (Appendice C). La conclusione non assume più il teorema di convergenza dei fuzzy tori come scatola nera. Restano come fondamenti la teoria elementare delle C*-algebre e dei moduli di Hilbert, Parseval, Poisson per funzioni Schwartz, integrazione di Bochner e le definizioni delle metriche del libro. Non si pretende di ridimostrare qui questi fondamenti.

La costruzione quadrata dei paragrafi 4–9 è una prima realizzazione valida. Per rispettare anche la relazione esatta fra griglia e periodo usata nel libro, la versione da adottare è quella rettangolare dell'Appendice A. Le prove comuni si applicano a entrambe; le sostituzioni di indici sono specificate nell'appendice.

La costruzione sostituisce le taglie del campionamento dei capitoli 76–79 con taglie dipendenti dal modulo. Mantiene sia la generalità del modulo limite sia la natura Gabor degli approssimanti. Non afferma che le vecchie proiezioni, lasciate immutate, approssimino tutti i moduli.

## 1. Convenzioni e modello continuo

Fissiamo $\theta\in(0,1)\setminus\mathbb Q$ e $(m,\nu)\in\mathbb Z^2$ con
\[
r_\theta=m+\nu\theta>0.
\]
Trattiamo prima $\nu\ne0$. Poniamo $v=|\nu|$, $\epsilon=\operatorname{sgn}(\nu)$ e, per $t$ in un intervallo compatto $J$ sufficientemente piccolo intorno a $\theta$,
\[
r_t=m+\nu t>0,\qquad h_t=r_t/\nu.
\]
Sul nucleo $\mathcal S(\mathbb R\times\mathbb Z_v)$ usiamo esattamente le azioni destre del libro:
\[
(fU_t)(x,\alpha)=e^{2\pi i(x-m\alpha/\nu)}f(x,\alpha),\qquad
(fV_t)(x,\alpha)=f(x-h_t,\alpha-1).
\]
Scriviamo $R_a f=fa$. Allora $R_{ab}=R_bR_a$ e
\[
R_{U_t}R_{V_t}=e^{2\pi it}R_{V_t}R_{U_t}.
\]
I prodotti interni scalari sono lineari nella prima variabile; quelli dei moduli nella seconda. Con $W_t^{k,l}=U_t^kV_t^l$, poniamo
\[
c^t_{f,g}(k,l)=(R_{(W_t^{k,l})^*}g,f)_2,
\qquad
\langle f,g\rangle_t=\sum_{k,l}c^t_{f,g}(k,l)W_t^{k,l}.
\]
Esplicitamente,
\[
c^t_{f,g}(k,l)=\sum_{\alpha\in\mathbb Z_v}\int_{\mathbb R}
e^{-2\pi ik(x-m\alpha/\nu)}g(x+lh_t,\alpha+l)\overline{f(x,\alpha)}\,dx.\tag{1}
\]
Questa formula fissa anche tutti i segni necessari al campionamento.

Per famiglie limitate e continue in Schwartz, (1) dà coefficienti limitati e continui in $\mathcal S(\mathbb Z^2)$, uniformemente in $t\in J$. Ecco una stima esplicita che giustifica questa proprietà, usata più volte. Per interi $a,b\ge0$, integrare per parti $a$ volte trasferisce il fattore $(2\pi ik)^a$ al prodotto delle due finestre. Inoltre, essendo $|h_t|\ge c>0$,
\[
(1+|l|)^b\leq C_b(1+|x|)^b(1+|x+lh_t|)^b.
\]
Ogni integrale risultante è quindi dominato da un prodotto di un numero finito di seminorme Schwartz delle finestre, moltiplicato per
\[
\int(1+|x|)^{-2}(1+|x+lh_t|)^{-2}dx\leq\int(1+|x|)^{-2}dx.
\]
Usando anche gli ordini inferiori, si ottiene
\[
|c^t_{f,g}(k,l)|\leq C_{a,b}(1+|k|)^{-a}(1+|l|)^{-b}.
\]
Le costanti dipendono solo da seminorme fissate delle finestre e dall'intervallo $J$. Per ciascun indice, la continuità in $t$ segue per convergenza dominata nell'integrale; la stima uniforme di ordine superiore rende piccole le code e dà la continuità in ogni seminorma di successioni Schwartz. Scegliendo $a,b$ sufficientemente grandi si ottiene qualsiasi somma pesata richiesta. Non si deduce una somma convergente da un semplice limite puntuale uniforme.

Anche i prodotti, gli aggiunti e le azioni sulle finestre sono continui in queste topologie al variare del parametro. Per i prodotti si espande la convoluzione ritorta e si usa $w(u+v)\leq w(u)w(v)$, con $w(u)=1+|u|_1$; i cocicli hanno modulo uno e convergono su ogni insieme finito. Per l'aggiunto si invertono gli indici e si moltiplica per una fase continua. Per l'azione su una finestra, ogni seminorma Schwartz di $R_{W_t^u}f$ è limitata da un polinomio in $|u|$ volte un numero finito di seminorme di $f$, uniformemente in $t\in J$. Le code rapidamente decrescenti consentono quindi, in tutti e tre i casi, di passare dal controllo finito al controllo completo.

La forma è destra-lineare e aggiunta-simmetrica per le identità delle rappresentazioni. È positiva: per $H=\langle f,f\rangle_t$ e ogni polinomio $a$,
\[
\tau_t(a^*Ha)=\|fa\|_2^2\ge0.
\]
La rappresentazione tracciale fedele dà $H\ge0$; inoltre $\tau_t(H)=\|f\|_2^2$, quindi la forma è definita positiva. Questo argomento vale anche per $t$ razionale e non usa la semplicità. Per la norma dell'azione destra si usa $\|a^*Ha\|\leq\|a\|^2\|H\|$, senza affermare la falsa disuguaglianza d'ordine $a^*Ha\leq\|a\|^2H$.

La pienezza continua, se richiesta, non dipende dalla semplicità ai parametri razionali. Infatti le traslazioni e modulazioni orizzontali normalizzano le due azioni dei generatori e inducono tutte le fasi della gauge action; applicando (1) si vede che mandano prodotti interni in prodotti interni trasformati dalla gauge action. L'ideale chiuso generato dai prodotti interni è quindi invariante. Contiene un elemento positivo non nullo $b$; la media della gauge action è $\tau_t(b)1$, con $\tau_t(b)>0$ per fedeltà. L'ideale contiene dunque $1$.

## 2. Frame Parseval lisci espliciti per ogni coppia $(m,\nu)$

Sia $r_+=\max_{t\in J}r_t$. Scegliamo un numero finito di funzioni $b_j\in C_c^\infty(\mathbb R)$, ciascuna sostenuta in un intervallo di lunghezza strettamente minore di $1/r_+$, le cui traslate intere coprano la retta nei loro insiemi di non annullamento. È sufficiente scegliere un ricoprimento finito del cerchio con intervalli abbastanza corti e sollevare le relative funzioni bump.

La funzione
\[
H(u)=\sum_{j,z\in\mathbb Z}|b_j(u-z)|^2
\]
è liscia, periodica e strettamente positiva. Definiamo
\[
\psi_j(u)=b_j(u)H(u)^{-1/2}.
\]
Allora
\[
\sum_{j,z\in\mathbb Z}|\psi_j(u-z)|^2=1.\tag{2}
\]
Poniamo
\[
g_j(t)(x,\alpha)=\mathbf1_{\{0\}}(\alpha)\psi_j(x/r_t).\tag{3}
\]
Queste finestre variano continuamente in Schwartz. Ogni loro supporto reale ha lunghezza minore di uno.

**Lemma 1.** La famiglia $\{R_{W_t^{k,l}}g_j(t):j,k,l\}$ è un frame Parseval dello spazio scalare $L^2(\mathbb R\times\mathbb Z_v)$. Le $g_j(t)$ formano quindi un frame Parseval finito del modulo destro.

**Dimostrazione.** Per $l$ fissato, la finestra traslata ha una sola componente finita, $\alpha=l\pmod v$. L'azione di $U_t^k$, a meno di una fase scalare, è la modulazione $e^{2\pi ikx}$. Poiché il supporto della finestra ha lunghezza minore di uno, Parseval per le serie di Fourier su un intervallo di lunghezza uno dà
\[
\sum_k |(f,R_{W_t^{k,l}}g_j(t))_2|^2
=\int_{\mathbb R}|f(x,\alpha)|^2|\psi_j((x-lh_t)/r_t)|^2\,dx.
\]
Per una componente $\alpha$ fissata, scriviamo $l=\alpha+vz$. Poiché $vh_t=\epsilon r_t$, la somma su $j,z$ dei pesi nell'integrale è uno per (2). Sommando su $\alpha$ otteniamo $\|f\|_2^2$.

Inoltre, dalla definizione dei coefficienti,
\[
\sum_jg_j(t)\langle g_j(t),f\rangle_t
=\sum_{j,k,l}(f,R_{W_t^{k,l}}g_j(t))_2R_{W_t^{k,l}}g_j(t)=f.
\]
Per $f$ Schwartz la serie converge in Schwartz: i coefficienti sono rapidamente decrescenti e le seminorme dei vettori traslati crescono al più polinomialmente. Si ottiene così l'identità di frame nel modulo e, per completamento, su tutto il modulo. $\square$

La matrice
\[
p_t=(\langle g_i(t),g_j(t)\rangle_t)_{i,j}
\]
è dunque una proiezione liscia, e l'analisi identifica il modulo con $p_tA_t^b$, dove $b$ indica il numero di finestre.

La dimensione è
\[
(\operatorname{Tr}_b\otimes\tau_t)(p_t)
=\sum_j\|g_j(t)\|_2^2
=r_t\sum_j\int_{\mathbb R}|\psi_j(u)|^2du=r_t.\tag{4}
\]
L'ultima uguaglianza segue integrando (2) su $[0,1]$. Al parametro irrazionale la traccia identifica la classe $(m,\nu)$; la connessione canonica del libro ha curvatura $i\nu/(2\pi r_\theta)$ e Chern numero $\nu$. Non occorre inferire la classe $K_0$ dalla traccia ai parametri razionali.

## 3. Se si vuole conservare un frame liscio già scelto

La costruzione non obbliga a sostituire il frame iniziale al parametro $\theta$.

Sia $f_1,\ldots,f_c$ un qualunque frame Parseval Schwartz di $E_\theta^{m,\nu}$. Usiamo il frame esplicito (3) per coordinare i moduli vicini e poniamo
\[
C_t=(\langle g_a(t),f_i\rangle_t)_{a,i},\qquad P_t=p_t,\qquad
B_t=C_tC_t^*,\qquad H_t=B_t+I-P_t.
\]
Si ha $P_tC_t=C_t$, mentre $B_\theta=P_\theta$, dunque $H_\theta=I$. Le successioni di coefficienti di $H_t-I$ tendono a zero in ogni norma $\ell^1$ con peso polinomiale, grazie a (1) e alla continuità del prodotto ritorto su tali successioni.

Per $t$ vicino a $\theta$, la serie binomiale di $H_t^{-1/2}$ converge nella norma $\ell^1$ e in tutte le norme pesate. Per giustificare quest'ultima affermazione senza supporre piccole simultaneamente tutte le seminorme, poniamo $K=H_t-I$ e usiamo, per $s\ge1$ intero,
\[
\|K^a\|_{1,s}\leq a^s\|K\|_{1,s}\|K\|_{1,0}^{a-1}.
\]
La stima segue espandendo il prodotto ritorto: il cociclo ha modulo uno e il peso della somma degli $a$ indici, elevato alla potenza $s$, è al più $a^{s-1}$ volte la somma dei loro pesi alla potenza $s$. Quando $\|K\|_{1,0}\leq c<1$, la serie binomiale converge dunque per ogni $s$ e la sua differenza da $I$ è limitata da $C_{s,c}\|K\|_{1,s}$. Il caso $s=0$ è la normale stima geometrica. Le somme coincidono con l'inversa radice positiva nel completamento C*. Poiché $H_t$ commuta con $P_t$, poniamo
\[
f_i(t)=T_t^{-1}H_t^{-1/2}T_tf_i,
\]
dove $T_t$ è l'analisi del frame (3), e $T_t^{-1}$ è la sintesi sul suo range. In coordinate,
\[
\sum_i(T_tf_i(t))(T_tf_i(t))^*
=H_t^{-1/2}B_tH_t^{-1/2}=P_t.
\]
Quindi $f_i(t)$ è Parseval e $f_i(\theta)=f_i$. L'azione dei coefficienti rapidamente decrescenti sui vettori Schwartz è continua, anche al variare di $t$; pertanto $f_i(t)\to f_i$ in Schwartz. La stima appena provata dà regolarità in tutte le seminorme su uno stesso intorno e convergenza in ciascuna di esse.

Nel seguito si può usare sia il frame esplicito sia questa continuazione di un frame assegnato. Lo denotiamo sempre $g_1(t),\ldots,g_b(t)$ e poniamo $p=p_\theta$.

## 4. Taglie finite adattate al modulo

Sia $t_n=p_n/q_n\to\theta$ una successione di frazioni ridotte con $q_n\to\infty$, in particolare quella dei convergenti. Omettiamo i termini per cui
\[
s_n=mq_n+\nu p_n
\]
non è positivo. Sono al più un numero finito di termini. Definiamo
\[
Q_n=2vq_n,\qquad L_n=2s_n,\qquad d_n=Q_nL_n=4vq_ns_n,\qquad A_n=\epsilon L_n.\tag{5}
\]
Qui $L_n$ è un periodo spaziale, non una Lip-norma. Si ha
\[
h_{t_n}=A_n/Q_n,\quad Q_nh_{t_n}=\epsilon L_n,\quad
v\mid Q_n,\quad t_nQ_n=2vp_n\in2\mathbb Z.\tag{6}
\]
Inoltre $Q_n,L_n\to\infty$ e $L_n/Q_n\to r_\theta/v>0$.

Lo spazio scalare finito è
\[
\mathcal H_n=\ell^2(\mathbb Z_{d_n}\times\mathbb Z_v)
\]
con misura di conteggio. Le azioni destre sono
\[
(cU_n)(k,\alpha)=e^{2\pi i(k/Q_n-m\alpha/\nu)}c(k,\alpha),
\]
\[
(cV_n)(k,\alpha)=c(k-A_n,\alpha-1).\tag{7}
\]
Le formule sono ben definite: $d_n/Q_n=L_n\in\mathbb Z$ e il cambio del rappresentante di $\alpha$ modifica l'esponente di un intero. I due operatori hanno ordine esattamente $Q_n$. Per $V_n$ lo spostamento reale ha ordine $d_n/L_n=Q_n$, e la componente finita è compatibile perché $v\mid Q_n$.

Il rapporto fra le fasi nei due ordini è
\[
e^{2\pi i(h_{t_n}-m/\nu)}=e^{2\pi it_n}.
\]
Quindi (7) è un'antirappresentazione dell'algebra
\[
B_n=C^*(U_n,V_n\mid V_nU_n=e^{2\pi it_n}U_nV_n,\ U_n^{Q_n}=V_n^{Q_n}=1).
\]
I $Q_n^2$ monomi $W_n^{k,l}$ sono ortonormali per la traccia normalizzata della rappresentazione su $\mathcal H_n$. Infatti una potenza non nulla di $V_n$ ha traslazione reale non nulla; se $l=0$, la somma della modulazione sui $d_n$ punti reali si annulla salvo $k=0\pmod {Q_n}$. Pertanto la rappresentazione è fedele e
\[
B_n\simeq C^*(\mathbb Z_{Q_n}^2,\sigma_n),\qquad
\sigma_n((k,l),(k',l'))=e^{2\pi it_nlk'}.
\]
Esiste il quoziente suriettivo $\rho_n:A_{t_n}\to B_n$ che manda i generatori nei generatori.

## 5. Campionamento, intertwining e identità esatta dei prodotti interni

Definiamo
\[
(F_nf)(k,\alpha)=Q_n^{-1/2}\sum_{z\in\mathbb Z}f(k/Q_n+zL_n,\alpha).\tag{8}
\]
La serie converge assolutamente per $f$ Schwartz. Per (6),
\[
F_n(fU_{t_n})=(F_nf)U_n,\qquad
F_n(fV_{t_n})=(F_nf)V_n.\tag{9}
\]
La prima identità usa $e^{2\pi izL_n}=1$; la seconda usa $h_{t_n}=A_n/Q_n$. Le identità si estendono alle serie Fourier rapidamente decrescenti.

Sul modello finito definiamo
\[
\langle c,d\rangle_n=
\sum_{k,l\bmod Q_n}(R_{(W_n^{k,l})^*}d,c)_{\mathcal H_n}W_n^{k,l}.\tag{10}
\]
La stessa prova tracciale del paragrafo 1 ne dà positività e definitezza. Destra-linearità e simmetria seguono dall'antirappresentazione.

**Lemma 2 (aliasing esatto).** Per $f,g$ Schwartz,
\[
\langle F_nf,F_ng\rangle_n=\rho_n(\langle f,g\rangle_{t_n}).\tag{11}
\]
In particolare, per rappresentanti centrati $k,l$,
\[
c^{\mathrm{fin}}_{f,g}(k,l)=
\sum_{u,w\in\mathbb Z}c^{t_n}_{f,g}(k+uQ_n,l+wQ_n).\tag{12}
\]

**Dimostrazione.** Espandiamo il coefficiente sinistro mediante (8) e (10), svolgendo una delle due periodizzazioni. Il risultato è
\[
\frac1{Q_n}\sum_{\alpha,z,j}
e^{-2\pi ik(j/Q_n-m\alpha/\nu)}
g(j/Q_n+lh_{t_n}+zL_n,\alpha+l)\overline{f(j/Q_n,\alpha)}.
\]
La formula di Poisson sulla griglia $Q_n^{-1}\mathbb Z$ sostituisce la somma in $j$, comprensiva del fattore $1/Q_n$, con gli integrali aventi frequenze $k+uQ_n$. La fase della componente finita non cambia, perché $Q_nm\alpha/\nu$ è intero. Infine $Q_nh_{t_n}=\epsilon L_n$ e $Q_n=0\pmod v$ trasformano le traslazioni $zL_n$ esattamente negli indici $l+wQ_n$ di (1). Tutte le serie sono assolutamente convergenti. Si ottiene (12). Il quoziente $\rho_n$ riduce gli esponenti modulo $Q_n$, quindi (12) equivale a (11). Non restano fasi non specificate. $\square$

Il campionamento $F_n$ è suriettivo sullo spazio vettoriale finito: basta interpolare i valori prescritti sui $d_n$ punti di un periodo, in ciascuna componente $\alpha$, mediante bump lisci con supporti disgiunti di raggio minore di $1/(3Q_n)$, e moltiplicare i valori per $\sqrt{Q_n}$.

**Teorema 3 (trasferimento esatto del frame).** Se $g_i(t_n)$ è un frame Parseval Schwartz del modulo continuo al parametro $t_n$, allora
\[
g_{n,i}=F_ng_i(t_n)
\]
è un frame Parseval del modulo finito (10) e un frame Gabor Parseval scalare per l'orbita dei $Q_n^2$ monomi. La matrice
\[
e_n=(\langle g_{n,i},g_{n,j}\rangle_n)_{i,j}
=\rho_n^{(b)}(p_{t_n})\tag{13}
\]
è una proiezione esatta.

**Dimostrazione.** Applichiamo $F_n$ all'identità continua
$f=\sum_i g_i(t_n)\langle g_i(t_n),f\rangle_{t_n}$. Per (9) e (11),
\[
F_nf=\sum_i g_{n,i}\langle g_{n,i},F_nf\rangle_n.
\]
La suriettività estende l'identità a ogni vettore finito. Espandendo (10), questa è precisamente l'identità di ricostruzione Gabor scalare. La matrice di Gram è quindi una proiezione; equivalentemente lo è per (13). L'analisi identifica il modulo finito con $e_nB_n^b$. $\square$

**Identificazione del modulo, indipendente dal frame.** L'identità (11) implica
\[
\|F_nf\|_{E_n}^2=\|\rho_n\langle f,f\rangle_{t_n}\|\leq\|f\|_{E_{t_n}}^2.
\]
Quindi $F_n$ si estende al completamento. La mappa $f\otimes b\mapsto(F_nf)b$ sul prodotto tensoriale interno $E_{t_n}^{m,\nu}\otimes_{\rho_n} B_n$ è bilanciata per (9) e conserva il prodotto interno per (11), anche sulle somme finite di tensori. Si estende perciò a un'isometria di moduli. È suriettiva perché il campionamento Schwartz è già suriettivo sullo spazio finito. In particolare,
\[
E_n\cong E_{t_n}^{m,\nu}\otimes_{\rho_n}B_n.
\]
Questo identifica il modulo campionato senza dedurlo soltanto dalla traccia. La sua pienezza segue da quella continua e dalla suriettività di $\rho_n$.

La traccia ha **esattamente** il valore richiesto. Prendendo la traccia scalare nell'identità del frame Gabor,
\[
Q_n^2\sum_i\|g_{n,i}\|_2^2=\dim\mathcal H_n=d_nv.
\]
Di conseguenza,
\[
(\operatorname{Tr}_b\otimes\tau_n)(e_n)
=\sum_i\|g_{n,i}\|_2^2
=\frac{d_nv}{Q_n^2}
=\frac{s_n}{q_n}=m+\nu t_n.\tag{14}
\]
Non si assume che il quoziente $\rho_n$ preservi la traccia su tutti gli elementi di $A_{t_n}$: in generale non la preserva. (14) è provata attraverso il frame.

## 6. Convergenza pesata e ricostruzione

Indichiamo con $\|\cdot\|_{1,s}$ la somma dei moduli dei coefficienti pesati da $(1+|k|+|l|)^s$, usando rappresentanti centrati nel caso finito.

**Lemma 4.** Estendendo a zero fuori dal quadrato centrato la successione dei coefficienti di $e_n$, per ogni $s\ge0$ si ha
\[
\|\widehat e_n-\widehat p\|_{1,s}\longrightarrow0.\tag{15}
\]
In particolare tutte le norme pesate di ordine fissato sono uniformemente limitate.

**Dimostrazione.** I coefficienti di $p_{t_n}$ convergono a quelli di $p$ in Schwartz, per (1). La differenza fra periodizzazione e troncamento è dominata dalla coda esterna al quadrato centrato: per un indice riportato al centro il peso non aumenta. Se $t>s$, tale coda è al più
\[
C Q_n^{s-t}\|p_{t_n}\|_{1,t}.
\]
Il termine a destra tende a zero e la norma pesata superiore è uniforme. Si aggiunge la coda di $p$ e la differenza $p_{t_n}-p$. $\square$

Questo argomento è valido entrywise per matrici, per i coefficienti contenenti $\nabla_jg_i(t)$ e per ogni numero fissato di derivate. I simboli delle differenze finite sono dominati da $|k|$ o $|l|$; pertanto (15), con un peso in più, controlla anche le differenze delle proiezioni.

Si conserva inoltre il risultato di ricostruzione dei generatori. Posti $\gamma_n=1/Q_n$ ed $\varepsilon_n=Q_n^{-1/2}$, si rimuove il fattore $Q_n^{-1/2}$ dai campioni, si sceglie un periodo centrato e si sintetizza con
\[
R_{\gamma,\varepsilon}c(x)=\gamma\sum_kc(\gamma k)\rho_\varepsilon(x-\gamma k),
\]
dove $\widehat\rho\in C_c^\infty$ è uno vicino all'origine. La trasformata della ricostruzione dei campioni completi è
\[
\widehat\rho(\varepsilon_n\xi)\sum_{z\in\mathbb Z}
\widehat{g_i(t_n)}(\xi+zQ_n).
\]
Il termine $z=0$ converge in Schwartz; quelli non nulli tendono a zero in ogni seminorma, perché sul supporto del filtro $|\xi|=O(\sqrt{Q_n})=o(Q_n)$ e le finestre sono uniformemente Schwartz. La rimozione delle copie periodiche e il troncamento a un periodo costano code più piccole di ogni potenza di $L_n^{-1}$; poiché $L_n\asymp Q_n$, queste assorbono ogni costo polinomiale delle derivate del filtro. Per le finestre compatte (3), il periodo centrato contiene già tutto il supporto per $n$ grande.

Ne segue convergenza Schwartz, quindi convergenza in $S_0^{(1)}$ e nella D-norma continua, componente per componente. Non si usa l'interpolazione lineare non liscia.

## 7. Continuità delle norme C* e ponte di base

La convergenza delle norme dei polinomi Fourier si può verificare senza identificare una fibra centrale.

Per il limite superiore, le classi di $(U_n)$ e $(V_n)$ nel quoziente $\prod_n B_n/\bigoplus_n B_n$ sono unitarie e soddisfano la relazione al parametro $\theta$. La proprietà universale di $A_\theta$ dà, per ogni polinomio $a$ con coefficienti fissati,
\[
\limsup_n\|a_n\|\leq\|a_\theta\|.
\]
Per il limite inferiore, per ogni intero $k$ fissato non vi è avvolgimento degli indici nel polinomio $(a_n^*a_n)^k$ quando $n$ è grande. I coefficienti e le tracce convergono, dunque
\[
\liminf_n\|a_n\|\geq
\tau_\theta((a_\theta^*a_\theta)^k)^{1/(2k)}.
\]
Lasciando $k\to\infty$ si ottiene $\|a_\theta\|$, per la fedeltà della traccia. La stessa prova vale per matrici usando la traccia matriciale normalizzata. La convergenza è uniforme sui compatti dei coefficienti; le code $\ell^1$ permettono il passaggio alle serie considerate sopra.

Per la parte metrica, usiamo la Lip-norma dell'azione di $\mathbb U_{Q_n}^2$ con lunghezza euclidea ereditata dal toro. La scelta (5) risolve l'ostacolo di parità: il bicharattere
\[
b_n((k,l),(k',l'))=e^{\pi it_n(lk'-kl')}
\]
e la cochain $c_n(k,l)=e^{\pi it_nkl}$ sono ben definiti modulo $Q_n$ perché $t_nQ_n$ è pari. Si verifica direttamente
\[
\sigma_n\,\partial c_n=b_n,
\qquad \partial c_n(x,y)=c_n(x)c_n(y)c_n(x+y)^{-1}.
\]
Questi cambi di fase commutano con l'azione duale; su ogni finestra fissa convergono al cambio di fase continuo. Ciò verifica le ipotesi del teorema sui fuzzy tori del 2015. Per non assumere quel teorema, l'Appendice B costruisce direttamente ponti singoli con lunghezza tendente a zero e seminorma di ponte tendente a zero sui polinomi con coefficienti corrispondenti. Non si passa a una singola componente matriciale di $B_n$.

## 8. Connessioni corrette e controllo delle palle intere

Nel frame limite scelto, poniamo
\[
C_j=(\langle\nabla_jg_i(\theta),g_k(\theta)\rangle_\theta)_{i,k},
\qquad \omega_j=-pC_jp.
\]
La connessione trasportata è $p\delta_j+\omega_j$. Sia $\mathcal P_n$ la periodizzazione dei coefficienti di una serie al parametro $\theta$ nelle parole ordinate di $B_n$. È una mappa lineare; non la confondiamo con il quoziente $\rho_n$, il cui dominio è invece $A_{t_n}$.

Con $h_n=2\pi/Q_n$, automorfismi elementari $\alpha_{n,j}$ e differenze $\Delta_{n,j}^\pm$, definiamo
\[
\omega_{n,j}^\pm=e_n\mathcal P_n(\omega_j)\alpha_{n,j}^\pm(e_n),
\]
\[
\nabla_{n,j}^{\pm,\mathrm{corr}}x
=e_n\Delta_{n,j}^\pm x+\omega_{n,j}^\pm\alpha_{n,j}^\pm(x),
\]
\[
D_n(x)=\max\left\{\|x\|,
\sup_{s^2+t^2=1}\max_{\pm}
\|s\nabla_{n,1}^{\pm,\mathrm{corr}}x+t\nabla_{n,2}^{\pm,\mathrm{corr}}x\|\right\}.\tag{16}
\]
Le stime pesate del Lemma 4 e la submoltiplicatività dei pesi danno limiti uniformi per $e_n$, le sue differenze, i potenziali e le prime differenze dei potenziali. Il corner è esatto e vale il Leibniz ritorto. Inoltre
\[
\Delta_j^\pm x=\nabla_j^{\pm,\mathrm{corr}}x+
(\Delta_j^\pm e_n-\omega_{n,j}^\pm)\alpha_j^\pm(x),
\]
quindi $\max_{j,\pm}\|\Delta_j^\pm x\|\leq C D_n(x)$ con $C$ indipendente da $n$. Il Leibniz dei moduli e quello dei prodotti interni seguono con costanti comuni $G,H$, esattamente dalla regola ritorta e da Cauchy–Schwarz. Le palle finite sono compatte.

Per completezza, esplicitiamo perché il controllo si estende alle palle intere. Sia $S_{n,R}$ la convoluzione con un polinomio trigonometrico positivo, normalizzato, con supporto Fourier finito e primo momento $\mu_{n,R}$. Si può scegliere la famiglia in modo che
\[
\lim_{R\to\infty}\limsup_{n\to\infty}\mu_{n,R}=0.
\]
Poniamo $Q_{n,R}x=e_nS_{n,R}x$. Il controllo delle differenze dà
\[
\|x-Q_{n,R}x\|\leq C\mu_{n,R}D_n(x).
\]
Per una direzione e un segno, abbreviare $e,\Delta,\alpha,\omega,S$ dà l'identità
\[
\nabla(eSx)-eS(\nabla x)
=eS((1-e)(\Delta e)\alpha x)+e(\Delta e)\alpha(Sx)
+\omega\alpha(Sx)-eS(\omega\alpha x).
\]
Si usano
\[
e(\Delta e)\alpha(e)=0,\quad e(1-e)\Delta e=0,
\quad \|S(ay)-aS(y)\|\leq\mu_{n,R}L_n^{\mathrm E}(a)\|y\|.
\]
Nel primo termine si commuta $S$ con $(1-e)\Delta e$ e si usa $e(1-e)\Delta e=0$. Nel secondo si inserisce $\alpha(1-e)Sx$ e si usa $(1-e)Sx=(1-e)(S(ex)-eSx)$. Gli ultimi due termini sono il commutatore di $S$ con $\omega$, dopo moltiplicazione per $e$. Le stime pesate danno perciò
\[
\|\nabla Q_{n,R}x-e_nS_{n,R}\nabla x\|\leq C'\mu_{n,R}\|x\|.
\]
Sommando direzioni e usando la contrattività di $e_nS_{n,R}$,
\[
D_n(Q_{n,R}x)\leq D_n(x)+C''\mu_{n,R}\|x\|.
\]
Dividere per $1+C''\mu_{n,R}$ produce approssimanti dentro la D-palla, con errore $O(\mu_{n,R})$, in $e_n$ volte uno spazio Fourier finito.

Il corrispondente argomento continuo vale prima sui vettori Schwartz. Per estenderlo all'intera palla della D-norma globale, si regolarizza mediante convoluzione dell'azione orizzontale di Heisenberg con un'identità approssimata liscia a supporto piccolo. La relazione proiettiva dà $D(\xi_\eta)\leq(1+o(1))D(\xi)$ e $\xi_\eta\to\xi$ in norma. Derivando la convoluzione si ottengono tutte le derivate lungo i generatori; il dominio liscio coincide qui con Schwartz, perché tutte le derivate e tutti i momenti sono in $L^2$ e il lemma di Sobolev sulla retta dà i corrispondenti supremi. Per il modulo libero si usa la convoluzione dell'azione torale. Si applica la stima ai regolarizzati e si passa al limite per semicontinuità inferiore della D-norma. Non si assume che ogni vettore D-Lipschitz sia già nel dominio forte delle due derivate.

## 9. Conclusione modulare

Per un insieme finito di frequenze $S$ e un vettore di coefficienti $a$, definiamo
\[
x_n(a)=e_n\sum_{u\in S}a_uW_n^u,\qquad
x(a)=p\sum_{u\in S}a_uW_\theta^u.
\]
Il Lemma 4, la continuità delle norme del paragrafo 7 e la convergenza dei simboli delle differenze a quelli delle derivate implicano, uniformemente sui compatti dei coefficienti,
\[
\|x_n(a)\|\to\|x(a)\|,\qquad
D_n(x_n(a))\to D_\theta^{m,\nu}(T^{-1}x(a)).\tag{17}
\]
Infatti si tronca ogni prodotto a una finestra comune, si applica la convergenza finita, e si controllano le code con un peso in più. La combinazione direzionale e la scelta fra i due segni sono uniformi su un insieme compatto. La stessa dimostrazione dà convergenza pesata dei prodotti interni di coppie di tali vettori.

Fissato un errore $\eta>0$, il paragrafo 8 approssima entrambe le D-palle con vettori delle forme precedenti per una sola finestra $S$. I coefficienti prima della moltiplicazione per $e_n$ o $p$ appartengono a un cubo compatto comune: ogni coefficiente di una componente di un vettore di norma al più uno ha modulo al più uno, e il filtro ha moltiplicatori di modulo al più uno.

Scegliamo una rete finita nel cubo e normalizziamo ciascuna immagine dividendo per $\max(1,D)$. Per (17) e le stime uniformi delle mappe lineari dai coefficienti ai moduli, le mappe normalizzate sono equicontinue. La stessa rete fornisce quindi ancore nelle due D-palle con imprint $O(\eta)$. I loro prodotti interni hanno code $\ell^1$ uniformemente piccole e coefficienti convergenti; il ponte di base del paragrafo 7 ha dunque modular reach tendente a zero. La sua lunghezza di base tende anch'essa a zero. Dalla definizione di lunghezza di un ponte modulare segue
\[
\limsup_n\Lambda^{\mathrm{mod}}(\Omega_n,\Omega_\theta^{m,\nu})\leq C\eta.
\]
Lasciando $\eta\downarrow0$ otteniamo
\[
\boxed{\Lambda^{\mathrm{mod}}\bigl((e_nB_n^b,\langle\cdot,\cdot\rangle,D_n,B_n,L_n^{\mathrm E}),\Omega_\theta^{m,\nu}\bigr)\longrightarrow0.}\tag{18}
\]
Qui $e_n$ è proprio la matrice di Gram del frame campionato (8), non una proiezione sostitutiva costruita mediante correzione funzionale. La correzione di ordine zero della connessione resta quella del capitolo 80: non si sostiene la convergenza della connessione nuda di Grassmann alla connessione canonica.

## 10. Caso libero e limiti della conclusione

Se $\nu=0$, la positività impone $m>0$ e il modulo è $A_\theta^m$. Si prendono $Q_n=2q_n$, l'algebra finita con le due potenze $Q_n$ uguali a uno e il modulo libero $B_n^m$. Il frame canonico è esatto, la proiezione è $I_m$, i potenziali sono zero e lo stesso argomento Fourier e dei ponti dà (18). Non si introduce un modello Schwartz sulla retta dove non è previsto.

Non si afferma alcun tasso quantitativo, ottimalità delle taglie o originalità bibliografica. Non si dimostra la convergenza delle vecchie proiezioni per una classe diversa dalla loro. La conclusione è qualitativa e riguarda connessioni finite corrette.

Il nucleo verificato qui comprende: frame lisci per ogni $(m,\nu)$; prosecuzione di un frame iniziale assegnato; campionamento esatto sul gruppo reale con componente finita; identità dei prodotti interni e trasferimento Parseval; traccia corretta; convergenza pesata sufficiente alla costruzione modulare; ponte di base diretto. Le dipendenze fondazionali sono quelle dichiarate all'inizio.

## Appendice A. Versione esattamente bilanciata e teorema da integrare

La prima scelta (5) soddisfa $L_n\asymp Q_n$, ma in generale non $L_n=Q_n$. Questo non invalida le prove precedenti, però non riproduce il bilanciamento esatto $\gamma_n=d_n^{-1/2}$ del libro. Lo si ottiene come segue.

Per $\nu\ne0$, conserviamo $v=|\nu|$, $s_n=mq_n+\nu p_n>0$ e poniamo
\[
M_n=2vq_ns_n,\qquad N_n=2v^2q_n^2,\qquad
a_n=M_n,\qquad \mathcal L_n=M_n,\qquad d_n=M_n^2,
\qquad A_n=2\operatorname{sgn}(\nu)s_n^2.\tag{A1}
\]
Qui $M_n$ è l'ordine del generatore $U$ (modulazione), $N_n$ quello di $V$ (traslazione), $a_n$ l'inverso della griglia e $\mathcal L_n$ il periodo. Questi nomi sono locali alla nota e vanno tradotti esplicitamente se si adottano i nomi del capitolo 76.

Si verifica
\[
a_nh_{t_n}=A_n,\qquad N_nh_{t_n}=\operatorname{sgn}(\nu)\mathcal L_n,
\qquad v\mid M_n,\quad v\mid N_n,
\]
\[
t_nM_n=2vp_ns_n\in2\mathbb Z,\qquad
t_nN_n=2v^2p_nq_n\in2\mathbb Z.\tag{A2}
\]
La griglia è esattamente $a_n^{-1}=d_n^{-1/2}$ e il periodo è esattamente $\sqrt{d_n}$. Inoltre $M_n,N_n\to\infty$ e $M_n/N_n=s_n/(vq_n)\to r_\theta/v>0$.

Su $\mathcal H_n=\ell^2(\mathbb Z_{d_n}\times\mathbb Z_v)$ poniamo
\[
(cU_n)(k,\alpha)=e^{2\pi i(k/M_n-m\alpha/\nu)}c(k,\alpha),
\qquad(cV_n)(k,\alpha)=c(k-A_n,\alpha-1).
\]
L'ordine di $U_n$ è $M_n$. Quello della traslazione reale di $V_n$ è
\[
\frac{d_n}{\gcd(d_n,|A_n|)}
=\frac{4v^2q_n^2s_n^2}{2s_n^2}=N_n.
\]
Poiché $v\mid N_n$, anche $V_n$ ha ordine esattamente $N_n$. La stessa prova di traccia del paragrafo 4 rende i monomi ortonormali e identifica fedelmente l'algebra con
\[
B_n=C^*(\mathbb Z_{M_n}\times\mathbb Z_{N_n},\sigma_n),
\qquad \sigma_n((k,l),(k',l'))=e^{2\pi it_nlk'}.
\]

Il campionamento è
\[
(F_nf)(k,\alpha)=M_n^{-1/2}\sum_z f(k/M_n+zM_n,\alpha).\tag{A3}
\]
La prova del Lemma 2 ora usa frequenze di aliasing $uM_n$ e traslazioni $z\mathcal L_n=wN_nh_{t_n}$. Per (A2), le componenti finite e le fasi coincidono esattamente; pertanto
\[
c^{\mathrm{fin}}_{f,g}(k,l)
=\sum_{u,w}c^{t_n}_{f,g}(k+uM_n,l+wN_n),
\qquad
\langle F_nf,F_ng\rangle_n=\rho_n\langle f,g\rangle_{t_n}.\tag{A4}
\]
L'intertwining e la suriettività sono quelli già dimostrati, con griglia $1/M_n$ e periodo $M_n$. Il Teorema 3 vale dunque senza altre ipotesi. La traccia diventa
\[
(\operatorname{Tr}_b\otimes\tau_n)(e_n)
=\frac{d_nv}{M_nN_n}=\frac{s_n}{q_n}=m+\nu t_n.\tag{A5}
\]

Nelle stime di coda si sostituisce $Q_n$ con $\min(M_n,N_n)$. I passi delle differenze sono $2\pi/M_n$ per $U$ e $2\pi/N_n$ per $V$. La ricostruzione usa $\gamma_n=1/M_n$ ed $\varepsilon_n=M_n^{-1/2}$. Le prove dei paragrafi 6, 8 e 9 non richiedono passi uguali: le automorfie sono commutanti, i simboli sono dominati dalle rispettive frequenze e la lunghezza di gruppo è la stessa lunghezza euclidea del toro. (A2) rende ben definiti anche il bicharattere e la cochain del paragrafo 7.

**Teorema verificato.** Fissati $\theta\in(0,1)\setminus\mathbb Q$ e $(m,\nu)\in\mathbb Z^2$ con $m+\nu\theta>0$, per i convergenti $t_n=p_n/q_n$ e un qualunque frame Parseval Schwartz iniziale di $E_\theta^{m,\nu}$, si possono scegliere continuazioni Schwartz Parseval $g_i(t_n)$. Per $\nu\ne0$, i campioni (A3) producono le proiezioni esatte $e_n$ e i moduli $e_nB_n^b$; le connessioni corrette (16), con i due passi rettangolari, danno
\[
\Lambda^{\mathrm{mod}}\bigl((e_nB_n^b,D_n^{\mathrm{corr}},B_n,L_n^{\mathrm E}),
\Omega_\theta^{m,\nu}\bigr)\longrightarrow0
\]
in una classe comune $(G_0,H_0)$. Il caso libero è quello del paragrafo 10. Non si richiede $\gcd(m,\nu)=1$ e non si richiede $\nu>0$.

La prova è la concatenazione dei Lemmi 1–4, di (A1)–(A5), del ponte costruito nell'Appendice B e delle stime delle D-palle completate nell'Appendice C. Questo è l'enunciato con la stessa tesi geometrica del capitolo 80 e con una costruzione bilanciata di campioni generali. Non coincide letteralmente con l'enunciato che mantiene le vecchie proiezioni dei capitoli 76–79: quelle definizioni devono essere sostituite.

## Appendice B. Prova diretta del ponte di base

Questa appendice vale sia per i quadrati del paragrafo 4 sia per i rettangoli dell'Appendice A. Scriviamo $M_n,N_n$ per gli ordini e assumiamo solo $M_n,N_n\to\infty$, $t_n\to\theta$ e che il cociclo ordinato discenda al gruppo finito. Non usiamo un teorema di convergenza dei fuzzy tori né un teorema di continuità dei campi di stati.

### B1. Smoothing uniforme e continuità delle Lip-norme sulle finestre

Sia $\ell$ la distanza geodetica euclidea dall'identità su $\mathbb T^2$, con diametro $D_*=\pi\sqrt2$. Su ciascuna algebra usiamo
\[
L(a)=\sup_{g\ne1}\frac{\|\beta_g(a)-a\|}{\ell(g)},
\]
dove il gruppo è il toro oppure il sottogruppo finito. La media dell'azione è $\tau(a)1$, quindi
\[
\|a-\tau(a)1\|\leq D_*L(a).\tag{B1}
\]
La seminorma è Leibniz, simmetrica rispetto all'aggiunto e semicontinua inferiormente, direttamente dalla definizione. L'azione è ergodica perché fissa solo il coefficiente identità.

Scegliamo un'identità approssimata di polinomi trigonometrici non negativi $\phi_R$ di integrale uno. Ad esempio i prodotti dei nuclei di Fejér: la concentrazione in ogni intorno dell'identità e la limitatezza di $\ell$ provano che il primo momento $\mu_R=\int\phi_R\ell$ tende a zero. Per $n$ grande, la media discreta di $\phi_R$ è esattamente uno, poiché nessuna sua frequenza non nulla è multipla degli ordini. I primi momenti discreti $\mu_{n,R}$ convergono a $\mu_R$ per le somme di Riemann. La convoluzione $S_R$, o $S_{n,R}$, è contrattiva, commuta con l'azione e soddisfa
\[
L(Sa)\leq L(a),\qquad \|a-Sa\|\leq\mu L(a).\tag{B2}
\]
Il range è contenuto in una finestra Fourier fissa. Insieme a (B1), ciò prova anche la totale limitatezza delle palle centrate continue; con la semicontinuità si ottiene la consueta condizione di Lip-norma.

Per polinomi con supporto fisso, oltre alle norme C* del paragrafo 7 convergono le Lip-norme, uniformemente sui compatti dei coefficienti. Ecco la verifica del punto vicino all'identità, dove una semplice convergenza delle norme non basta. Scriviamo $g=e^{ix}$, $x/|x|=w$. Per ogni frequenza $u$,
\[
\frac{e^{iu\cdot x}-1}{|x|}=i u\cdot w+E_u(x),
\qquad |E_u(x)|\leq\tfrac12|u|^2|x|.\tag{B3}
\]
Sulla finestra fissata l'errore è uniforme, e le norme dei polinomi direzionali $\sum a_u(iu\cdot w)W^u$ convergono uniformemente per $|w|=1$. Lontano dall'identità la divisione per $\ell(g)$ è uniformemente continua e si applica direttamente la convergenza delle norme. Questo prova il limite superiore delle Lip-norme. Per quello inferiore, si approssima ogni $g\ne1$ del toro con punti dei sottogruppi finiti e si prende poi il sup su $g$. La stima
\[
L\left(\sum a_uW^u\right)\leq\sum |u|\,|a_u|
\]
rende uniforme la conclusione sui compatti. Per polinomi autoaggiunti si usa la parametrizzazione $\operatorname{Re}\sum a_uW^u$, così l'aggiunto dipendente dal parametro non viene ignorato.

### B2. Rappresentazioni comuni e pivot

Usiamo $\mathcal H=\ell^2(\mathbb Z^2)$ e la rappresentazione regolare continua
\[
\pi_\theta(W^u)e_x=e^{2\pi i\theta u_2x_1}e_{x+u}.
\]
È fedele: è unitaria e non nulla, e $A_\theta$ è semplice per $\theta$ irrazionale. Per l'algebra finita, decomponiamo $\mathbb Z^2$ in celle rettangolari centrate di lati $M_n,N_n$ e poniamo su ogni cella una copia della rappresentazione regolare ritorta finita. La loro somma diretta $\pi_n$ è fedele. In qualunque insieme finito di indici, per $n$ grande non avviene avvolgimento, e le formule sono le stesse con $t_n$ al posto di $\theta$.

Sia $P_J$ la proiezione sui vettori $e_x$ con $|x|_\infty\leq J$. Definiamo il pivot diagonale positivo
\[
w_J(x)=\begin{cases}
1,& |x|_\infty\leq J,\\
2-|x|_\infty/J,&J<|x|_\infty<2J,\\
0,&|x|_\infty\geq2J.
\end{cases}
\]
La norma di $w_J$ è uno e
\[
\|[\pi_\theta(W^u),w_J]\|\leq |u|_\infty/J.\tag{B4}
\]
Ogni stato normale su $B(\mathcal H)$ con densità sostenuta da $P_J$ è uno stato di livello uno del pivot. Quindi $(B(\mathcal H),\pi_\theta,\pi_n,w_J)$ è un ponte.

Per una finestra fissa, i termini $w_J(\pi_\theta(W^u)-\pi_n(W_n^u))$ tendono a zero in norma per $n\to\infty$, a $J$ fissato: le loro matrici hanno supporto in un insieme finito comune e le fasi convergono. Usando (B4), per polinomi corrispondenti con coefficienti limitati si ha
\[
\operatorname{bn}_{J,n}(a_\theta,a_n)
\leq J^{-1}\sum_u |a_u|\,|u|_\infty+o_{n\to\infty}(1),\tag{B5}
\]
uniformemente sul compatto dei coefficienti.

### B3. Le due direzioni del reach

Fissiamo $\eta>0$. Scegliamo $R$ in modo che entrambi gli errori (B2) siano minori di $\eta$ per $n$ grande. Ogni elemento autoaggiunto della Lip-palla, dopo sottrazione della propria traccia, ha norma al più $D_*$ per (B1); i coefficienti del suo smoothing hanno modulo al più $D_*$. Sono dunque in un compatto comune della finestra di $\phi_R$.

Trasferiamo tali coefficienti all'altro estremo e prendiamo la parte reale. Per la continuità delle norme e delle Lip-norme dimostrata in B1 e nel paragrafo 7, il polinomio trasferito ha norma uniformemente limitata e Lip-norma al più $1+\delta_n$, con $\delta_n\to0$ uniforme. Dividendo per $\max(1,L)$ lo si porta nella Lip-palla dell'altro estremo, con errore di norma al più $C_R\delta_n$. Si riaggiunge la stessa costante scalare sottratta prima; le costanti non contribuiscono alla seminorma di ponte.

Scegliamo $J$ abbastanza grande da rendere il primo termine di (B5) minore di $\eta$, e poi $n$ abbastanza grande per il termine restante e la normalizzazione. Ne segue
\[
\inf_{L_n(b)\leq1}\operatorname{bn}_{J,n}(a,b)<3\eta
\]
per ogni $a=a^*$ con $L_\theta(a)\leq1$. Partendo invece dall'elemento finito, si usa lo stesso compatto dei coefficienti e la stessa convergenza delle Lip-norme: si ottiene la direzione inversa con lo stesso limite. Il reach è quindi piccolo in entrambe le direzioni, non soltanto sui generatori.

### B4. Altezza: approssimazione uniforme degli stati

Nella stessa finestra scegliamo le coordinate reali $X_t^1,\ldots,X_t^d$ date da parti reali e immaginarie delle parole Fourier. Sia
\[
K_t=\{(\varphi(X_t^j))_{j=1}^d:\varphi\in S(A_t)\},
\]
con $A_t=B_n$ agli estremi finiti. Sono insiemi convessi compatti di uno spazio reale finito. La loro funzione di supporto è
\[
h_{K_t}(z)=\max\operatorname{spec}\left(\sum_jz_jX_t^j\right).
\]
Su $|z|=1$ scegliamo una costante comune $C$ maggiore della norma delle combinazioni. Allora il massimo spettrale è $\|C1+\sum z_jX_t^j\|-C$. La convergenza uniforme delle norme del paragrafo 7 implica $h_{K_n}\to h_{K_\theta}$ uniformemente e quindi $K_n\to K_\theta$ in distanza di Hausdorff euclidea. Quest'ultima implicazione segue dal teorema di separazione: se un punto di un convesso dista più di $\delta$ dall'altro, un iperpiano di supporto separa le rispettive funzioni di supporto di più di $\delta$.

Sia $K_{\theta,J}$ l'insieme dei momenti degli stati con densità sostenuta da $P_J$. Le sue funzioni di supporto sono i massimi di Rayleigh delle compressioni $P_J\pi_\theta(\sum z_jX_\theta^j)P_J$ sul range di $P_J$. Poiché i vettori a supporto finito sono densi in $\mathcal H$, tali massimi crescono al massimo spettrale della rappresentazione fedele. La convergenza è uniforme sulla sfera: tutte queste funzioni sono uniformemente Lipschitz e basta una rete finita della sfera. Pertanto $K_{\theta,J}\to K_\theta$ in Hausdorff.

Per $J$ fissato, la convergenza locale delle matrici delle rappresentazioni dà $K_{n,J}\to K_{\theta,J}$, perché la stessa densità su $P_J\mathcal H$ può essere usata ai due estremi. Triangolando,
\[
\limsup_n\operatorname{Haus}(K_n,K_{n,J})
\leq\operatorname{Haus}(K_\theta,K_{\theta,J}).\tag{B6}
\]
Perciò, scelto $J$ grande e poi $n$ grande, ogni stato di entrambi gli estremi è approssimato sui momenti della finestra da uno stato proveniente da una densità su $P_J$. Queste densità sono stati di livello uno del ponte.

Per passare dai momenti alla distanza di Monge–Kantorovich, si usa (B2). Per un elemento autoaggiunto $a$ della Lip-palla, lo smoothing di $a-\tau(a)1$ ha al più $|S_R|$ coefficienti, ciascuno di modulo al più $D_*$. Se tutti i momenti differiscono di al più $\delta$, le valutazioni dello smoothing differiscono di al più $2|S_R|D_*\delta$. I due resti costano al più $2\mu$. Quindi
\[
\operatorname{mk}_L(\varphi,\psi)\leq2\mu+2|S_R|D_*\delta.\tag{B7}
\]
Prima si sceglie $R$, poi $\delta$, poi $J$ e infine $n$. (B7) prova le due stime di altezza richieste. Aumentare $J$ per questo scopo migliora anche (B4); l'ordine delle scelte è quindi compatibile con il reach.

### B5. Una successione di ponti singoli

Applicando B3–B4 con tolleranze tendenti a zero, e imponendo anche (B5) sulle prime $j$ finestre Fourier al passo $j$, si scelgono $J_j\to\infty$ e soglie crescenti $n_j$. Per $n_j\leq n<n_{j+1}$ si usa il pivot $w_{J_j}$. Le lunghezze dei ponti tendono a zero e, per ogni finestra fissa, le seminorme dei polinomi corrispondenti tendono uniformemente a zero sui compatti dei coefficienti. I termini con coefficienti convergenti si trattano aggiungendo la loro differenza in norma $\ell^1$. Questa è esattamente la proprietà usata nel paragrafo 9 per i prodotti interni delle ancore. La costruzione è una successione di ponti singoli, non una catena identificata impropriamente con un solo ponte.

## Appendice C. Costanti comuni e dominio continuo

Poniamo
\[
K=\sup_{n,j,\pm}\|\Delta_{n,j}^\pm e_n\|,
\quad W=\sup_{n,j,\pm}\|\omega_{n,j}^\pm\|,
\quad C_0=1+K+W.
\]
Sono finiti per le stime pesate. Dal recupero delle differenze nel paragrafo 8 si ottiene $\|\Delta_j^\pm x\|\leq C_0D_n(x)$. Il Leibniz ritorto dà per ogni direzione unitaria
\[
\|s\nabla_1^\pm(xa)+t\nabla_2^\pm(xa)\|
\leq\sqrt2\bigl(\|a\|+L_n^{\mathrm E}(a)\bigr)D_n(x).
\]
Quindi si può prendere $G_0=2\sqrt2$ nella convenzione a massimo del libro. L'identità
\[
\Delta_j^\pm\langle x,y\rangle
=\langle x,\Delta_j^\pm y\rangle+
\langle\Delta_j^\pm x,\alpha_j^\pm y\rangle
\]
e la telescopizzazione lungo le due coordinate danno
\[
L_n^{\mathrm E}(\langle x,y\rangle)
\leq2\sqrt2 C_0D_n(x)D_n(y).
\]
È quindi sufficiente $H_0=\max(2,2\sqrt2 C_0)$. Le parti reali e immaginarie non aumentano la seminorma. La D-norma finita è una norma continua su tutto il modulo finito e domina la norma del modulo, dunque ha palla compatta e dominio denso. Il modulo continuo soddisfa le costanti più forti del capitolo 73 e appartiene alla medesima classe ampliata.

Completiamo il passaggio dalla palla continua ai vettori lisci. Nell'azione orizzontale $\sigma_z$ il commutatore ha fase $e^{i\kappa(z\wedge w)}$, con $|\kappa|=|\nu|/(2\pi r_\theta)$. Per una funzione $f\geq0$, liscia, a supporto compatto e integrale uno, definiamo $\xi_f=\int f(w)\sigma_w\xi\,dw$. Allora
\[
\|\xi_f-\xi\|\leq D(\xi)\int|w|f(w)dw,
\]
\[
D(\xi_f)\leq D(\xi)+|\kappa|\|\xi\|\int|w|f(w)dw.\tag{C1}
\]
La seconda stima segue commutando $\sigma_z$ attraverso l'integrale e usando $|e^{i\kappa(z\wedge w)}-1|\leq|\kappa||z||w|$. Prendendo supporti tendenti all'origine, si ottengono approssimanti di norma D al più $1+o(1)$ per tutta la D-palla.

Per verificare che siano lisci, nella formula per $\sigma_{tv}\xi_f$ si cambia variabile $u=w+tv$. Il nucleo diventa $f(u-tv)$ moltiplicato per una fase liscia con esponente lineare in $u$ e $t$. Ogni derivata in $t$ è una combinazione finita di derivate di $f$ moltiplicate per polinomi in $u$, tutte integrabili sullo stesso compatto per $t$ piccolo. La derivazione sotto l'integrale è quindi valida nella norma del modulo a ogni ordine. Poiché $\|\xi\|_2\leq\|\xi\|_E$ e i due generatori sono $\partial_x/(2\pi)$ e $i\nu x/r_\theta$, tutte le derivate e i momenti del vettore regolarizzato sono in $L^2$. Applicando la disuguaglianza $\|u\|_\infty^2\leq2\|u\|_2\|u'\|_2$ a ogni $u=x^a\partial_x^b\xi_f$, si ottengono tutte le seminorme Schwartz. Il caso libero usa invece la convoluzione torale e i moltiplicatori Fourier.

Infine, per $R$ fissato, la mappa $x\mapsto pS_Rx$ ha range finito-dimensionale costituito da vettori lisci. È continua in norma, e la D-norma ristretta al range è continua. Si può perciò passare al limite nella stima di smoothing applicata ai regolarizzati di (C1). Questo giustifica il controllo dell'intera palla, senza identificare il dominio D con il dominio forte dei generatori.

## Controllo indipendente delle formule finite

Un controllo numerico supplementare ha costruito le finestre corte e l'operatore del frame finito per $(m,\nu,t)=(0,1,1/2),(1,1,1/2),(1,-1,1/2),(2,2,1/2),(-1,2,2/3)$. L'operatore coincide con l'identità entro gli errori di arrotondamento; le masse delle finestre sono rispettivamente $1/2,3/2,1/2,3,1/3$. Questo controllo verifica le convenzioni di segno e normalizzazione in esempi, ma non sostituisce le prove dei Lemmi 1–2 e del Teorema 3.

Un secondo controllo, con finestre gaussiane arbitrarie e non normalizzate, ha confrontato direttamente i coefficienti del prodotto interno finito con la somma di aliasing (12), negli stessi cinque casi. Gli errori massimi su $-2\leq k,l\leq2$ sono compresi fra $1.49\cdot10^{-16}$ e $1.38\cdot10^{-15}$. Non si inferisce l'identità esatta da tali valori: l'identità è dimostrata con Poisson nel Lemma 2.

Il controllo è stato ripetuto per le taglie esattamente bilanciate (A1). Nei cinque casi precedenti gli ordini $(M_n,N_n)$ risultano $(4,8),(12,8),(4,8),(48,32),(12,72)$. Le identità aritmetiche, compresa (A5), sono state verificate con aritmetica razionale esatta. Per le finestre corte, ogni classe di residui della modulazione contiene al più un punto non nullo di ciascuna finestra traslata: il controllo dell'operatore del frame si riduce quindi alla diagonale, il cui massimo scarto da uno è stato $2.23\cdot10^{-14}$. Le tracce hanno scarto massimo $4.45\cdot10^{-16}$. Questi risultati sono controlli supplementari; la dimostrazione per tutte le coppie intere è quella delle sezioni e appendici precedenti.

## Esito del controllo e corrispondenza con il capitolo 80

- Ipotesi sul limite: le stesse, $\theta$ irrazionale e $m+\nu\theta>0$.
- Successione aritmetica: gli stessi convergenti; basta eliminare un segmento iniziale finito.
- Modulo continuo e connessione: esattamente quelli dei capitoli 71–73, con le stesse azioni destre e normalizzazioni.
- Frame iniziale: arbitrario fra i frame Parseval Schwartz, grazie al paragrafo 3.
- Moduli finiti: campionamenti esatti del modulo razionale generale, identificati anche mediante cambio di base.
- Bilanciamento: esatto nella costruzione dell'Appendice A; la costruzione quadrata iniziale aveva solo scale comparabili.
- Geometria finita: Lip-norma euclidea e connessioni corrette, con costanti comuni esplicite; non si promettono connessioni ordinarie non ritorte.
- Conclusione: convergenza qualitativa nella propinquità modulare definita nel libro, con controllo delle palle intere.
- Fondamento del ponte: dimostrato in Appendice B, inclusa l'altezza; non è più assunto il teorema di convergenza della fonte.
- Modifica inevitabile: le vecchie definizioni delle taglie e dei moduli campionati vanno sostituite. Non sarebbe corretto dichiarare verificato il teorema letterale mantenendo quegli oggetti invariati.

Il controllo riguarda questa nota e il collegamento al teorema conclusivo. Non costituisce una verifica di tutte le altre dimostrazioni del libro, né una verifica bibliografica di originalità.
