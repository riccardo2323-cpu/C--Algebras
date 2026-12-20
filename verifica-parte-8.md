# Verifica della convergenza modulare finita della parte VIII

Nota di lavoro separata dal libro. Sorgente controllato: `C_-algebras.tex`, commit `fb3f8ac47b8571ba183761fd5407fc7059dcbc70`, ancora corrente al controllo. Nessun file del libro è stato modificato.

Riferimenti controllabili nel sorgente: [taglie bilanciate, riga 39685](https://github.com/riccardo2323-cpu/C--Algebras/blob/fb3f8ac47b8571ba183761fd5407fc7059dcbc70/C_-algebras.tex#L39685), [proiezioni finite, riga 39774](https://github.com/riccardo2323-cpu/C--Algebras/blob/fb3f8ac47b8571ba183761fd5407fc7059dcbc70/C_-algebras.tex#L39774), [passaggio alle finestre del modulo generale, riga 40899](https://github.com/riccardo2323-cpu/C--Algebras/blob/fb3f8ac47b8571ba183761fd5407fc7059dcbc70/C_-algebras.tex#L40899), [D-norma corretta, riga 41067](https://github.com/riccardo2323-cpu/C--Algebras/blob/fb3f8ac47b8571ba183761fd5407fc7059dcbc70/C_-algebras.tex#L41067), [teorema conclusivo, riga 41387](https://github.com/riccardo2323-cpu/C--Algebras/blob/fb3f8ac47b8571ba183761fd5407fc7059dcbc70/C_-algebras.tex#L41387).

## 1. Risultato e limite esatto della verifica

La conclusione geometrica desiderata si ottiene per ogni
\(\theta\in(0,1)\setminus\mathbb Q\) e ogni \((m,\nu)\in\mathbb Z^2\) con \(m+\nu\theta>0\), senza primitività e senza restrizione sul segno di \(\nu\). La costruzione seguente conserva **le algebre finite del libro**, i convergenti, la Lip-norma euclidea, il modulo e la D-norma canonici al limite, e la formula delle connessioni finite corrette. Dimostra la convergenza nella propinquità modulare definita nel capitolo 75.

Occorre però sostituire i **moduli finiti** dei capitoli 76–79 con campioni del modulo generale. Non è un cambiamento soltanto nella prova: cambia la definizione degli approssimanti. Per evitare qualsiasi identificazione indebita, li denotiamo \(\widetilde E_n\), e le loro proiezioni \(\widetilde e_n\). Il teorema dimostrato qui non afferma la convergenza degli stessi vecchi \(E_n\) verso ogni \(E_\theta^{m,\nu}\).

Come per ogni enunciato di convergenza, si lavora su una coda della successione: i convergenti devono appartenere all'intorno in cui il frame è proseguito e \(m+\nu p_n/q_n>0\). Sono esclusi soltanto finitissimi termini; non si restringono le coppie ammesse al limite.

Il blocco letterale è dimostrato nel §2. La costruzione corretta e la prova della sua convergenza sono nei §§3–10. La distinzione fra le due affermazioni è parte del risultato della verifica, non una riserva bibliografica.

Non assumiamo teoremi esterni di campionamento, stabilità dei frame, convergenza dei fuzzy tori o continuità degli spazi degli stati. Usiamo la teoria elementare delle C*-algebre e dei moduli di Hilbert, Parseval per serie di Fourier, Poisson per funzioni Schwartz, integrazione di Bochner e separazione convessa in dimensione finita. Di Poisson viene anche indicata la dimostrazione applicabile qui. Non si pretende con questa nota di verificare tutte le altre dimostrazioni del libro.

## 2. Il passaggio originale che non si può dimostrare

Nel capitolo 77, per \(t_n=p_n/q_n\), sono fissati
\[
 a_n=p_nq_n,\quad N_n=p_nq_n,\quad M_n=q_n^2,
 \quad d_n=(p_nq_n)^2.
\]
Il frame finito dei capitoli 76–79 è un frame Gabor Parseval nello spazio scalare \(\mathbb C^{d_n}\), con orbita indicizzata da \(N_nM_n\) unitarie. Se le finestre sono \(z_1,\ldots,z_b\), prendendo la traccia ordinaria nell'identità del frame si ottiene
\[
 N_nM_n\sum_i\|z_i\|_2^2=d_n.
\]
Il coefficiente identità di ciascun elemento diagonale della matrice di Gram è \(\|z_i\|_2^2\). Perciò, con traccia matriciale non normalizzata sul fattore delle finestre,
\[
 (\operatorname{Tr}_b\otimes\tau_n)(e_n)
 =\frac{d_n}{N_nM_n}=\frac{p_n}{q_n}.                 \tag{2.1}
\]
Questo vale indipendentemente dal numero delle finestre e dalla loro scelta, purché il frame scalare sia Parseval nello spazio specificato.

Invece la proiezione \(p\) di un frame Parseval del modulo generale del capitolo 80 soddisfa
\[
 (\operatorname{Tr}_b\otimes\tau_\theta)(p)=m+\nu\theta.
                                                               \tag{2.2}
\]
La convergenza dei coefficienti di \(e_n\) a quelli di \(p\), invocata nella prova della proposizione `Chapter80FixedWindowGrassmannLimit`, implica in particolare la convergenza dei coefficienti diagonali all'indice \((0,0)\). Da (2.1)–(2.2) seguirebbe
\[
 \theta=m+\nu\theta.
\]
Poiché \(\theta\) è irrazionale e \(m,\nu\) sono interi, ciò è possibile soltanto per \((m,\nu)=(0,1)\).

**Conclusione precisa.** Per ogni altra coppia, quel passaggio della prova è falso per i vecchi campioni; non è un lemma difficile ancora da trovare. Modificare i potenziali di connessione non modifica (2.1). Questo argomento, da solo, non è un teorema generale di impossibilità di qualsiasi convergenza modulare e non viene presentato come tale. Dimostra l'incompatibilità della identificazione delle proiezioni usata dalla prova originale. Inoltre i frame dei capitoli 76–79 sono frame sul modello scalare specifico, mentre quelli del capitolo 80 sono dichiarati sul modulo generale: identificarli richiede precisamente ciò che manca.

## 3. Modello continuo, positività e frame espliciti

Supponiamo \(\nu\ne0\). Scriviamo
\[
 v=|\nu|,\quad \epsilon=\operatorname{sgn}\nu,
 \quad r_t=m+\nu t>0,\quad h_t=r_t/\nu.
\]
Il parametro varia in un intervallo compatto \(J\) contenente \(\theta\), sul quale \(r_t>0\). Sullo spazio \(\mathcal S(\mathbb R\times\mathbb Z_v)\) usiamo le azioni del capitolo 71:
\[
 (fU_t)(x,\alpha)=e^{2\pi i(x-m\alpha/\nu)}f(x,\alpha),
 \qquad(fV_t)(x,\alpha)=f(x-h_t,\alpha-1).
                                                               \tag{3.1}
\]
Gli operatori \(R_a f=fa\) soddisfano \(R_{ab}=R_bR_a\); il rapporto delle due fasi è \(e^{2\pi i(h_t-m/\nu)}=e^{2\pi it}\). Dunque (3.1) è un'azione destra dell'algebra con \(VU=e^{2\pi it}UV\).

I prodotti interni scalari sono lineari nella prima variabile e quelli di modulo nella seconda. Posto \(W_t^{k,l}=U_t^kV_t^l\), definiamo
\[
 \langle f,g\rangle_t=\sum_{k,l}c^t_{f,g}(k,l)W_t^{k,l},
\]
\[
 c^t_{f,g}(k,l)=
 \sum_{\alpha\in\mathbb Z_v}\int_{\mathbb R}
 e^{-2\pi ik(x-m\alpha/\nu)}
 g(x+lh_t,\alpha+l)\overline{f(x,\alpha)}\,dx.
                                                               \tag{3.2}
\]
Equivalentemente, \(c^t_{f,g}(k,l)=(R_{(W_t^{k,l})^*}g,f)_2\).

Per famiglie di finestre limitate in Schwartz, integrazione per parti in \(x\) e
\[
 (1+|l|)^b\le C_b(1+|x|)^b(1+|x+lh_t|)^b
\]
danno, per ogni \(a,b\),
\[
 |c^t_{f,g}(k,l)|\le C_{a,b}(1+|k|)^{-a}(1+|l|)^{-b}.
                                                               \tag{3.3}
\]
Infatti \(h_t\) resta lontano da zero; dopo aver assorbito i pesi nelle seminorme delle finestre, gli integrali sono dominati da una costante per \(\int(1+|x|)^{-2}dx\). La continuità puntuale in \(t,f,g\) segue dalla convergenza dominata; (3.3) a ordini maggiori la promuove alla continuità in ogni norma di coefficienti \(\ell^1\) con peso polinomiale.

Il prodotto interno è destro-lineare e aggiunta-simmetrico: si verifica sui monomi usando l'antirappresentazione e poi si passa alle serie assolutamente convergenti. La sua caratterizzazione tracciale è
\[
 \tau_t(a\langle f,g\rangle_t)=(R_a g,f)_2.
\]
In particolare \(\tau_t(a^*\langle f,f\rangle_t a)=\|fa\|_2^2\ge0\). La traccia canonica è fedele anche per \(t\) razionale: è la media dell'azione di gauge, che manda ogni elemento nella sua componente scalare; se la media di un elemento positivo è zero, la continuità e la positività delle sue valutazioni lungo l'azione implicano che l'elemento è zero. Nella rappresentazione GNS tracciale, l'ultima disuguaglianza su un insieme denso di vettori implica \(\langle f,f\rangle_t\ge0\). Inoltre \(\tau_t\langle f,f\rangle_t=\|f\|_2^2\), dunque la forma è definita positiva. La stima corretta per l'azione è
\[
 \|a^*Ha\|\le\|a\|^2\|H\|\quad(H\ge0),
\]
non la disuguaglianza d'ordine \(a^*Ha\le\|a\|^2H\).

Costruiamo ora un frame senza usare stabilità esterna. Sia \(r_+=\max_Jr_t\). Scegliamo finitissime funzioni \(b_i\in C_c^\infty(\mathbb R)\), ciascuna con supporto in un intervallo di lunghezza minore di \(1/r_+\), le cui traslate intere ricoprano la retta nei loro insiemi di non annullamento. Un ricoprimento finito del cerchio e funzioni bump forniscono questa scelta. Poniamo
\[
 H(u)=\sum_{i,z\in\mathbb Z}|b_i(u-z)|^2,
 \quad\psi_i=b_i/\sqrt H,
 \quad g_i(t)(x,\alpha)=\mathbf1_{\{0\}}(\alpha)\psi_i(x/r_t).
\]
Qui la somma in \(i\) è finita. Si ha \(H>0\), \(H\) liscia periodica e
\[
 \sum_{i,z}|\psi_i(u-z)|^2=1.                              \tag{3.4}
\]
Per \(l\) fissato, \(R_{W_t^{k,l}}g_i(t)\) ha componente \(\alpha=l\pmod v\) e supporto reale di lunghezza minore di uno. Parseval su un intervallo di lunghezza uno dà
\[
 \sum_k|(f,R_{W_t^{k,l}}g_i(t))_2|^2
 =\int|f(x,\alpha)|^2|\psi_i((x-lh_t)/r_t)|^2dx.
\]
Per una componente fissata, \(l=\alpha+vz\) e \(vh_t=\epsilon r_t\). Sommando e usando (3.4) si ottiene l'identità di Parseval nello spazio scalare. Inoltre
\[
 \sum_i g_i(t)\langle g_i(t),f\rangle_t
 =\sum_{i,k,l}(f,R_{W_t^{k,l}}g_i(t))_2R_{W_t^{k,l}}g_i(t)=f.
                                                               \tag{3.5}
\]
Per \(f\) Schwartz la serie converge in Schwartz, grazie a (3.3) e alla crescita polinomiale delle seminorme delle traslate. L'identità si estende al completamento del modulo. Ne segue che la matrice di Gram \(p_t\) è una proiezione e l'analisi identifica il modulo con \(p_tA_t^b\). Integrando (3.4) su un periodo,
\[
 (\operatorname{Tr}_b\otimes\tau_t)(p_t)
 =\sum_i\|g_i(t)\|_2^2=r_t.                              \tag{3.6}
\]
Al parametro irrazionale questo è il modulo standard del libro, con le azioni (3.1); non si identifica un modulo razionale soltanto attraverso la traccia.

La pienezza vale anche al parametro razionale. Le traslazioni e modulazioni orizzontali implementano tutte le fasi della gauge action sui prodotti interni. L'ideale da essi generato è quindi invariante; la media di un suo elemento positivo non nullo è \(\tau_t(b)1\ne0\), perciò l'ideale contiene l'unità.

## 4. Proseguire un frame Parseval iniziale arbitrario

Siano \(f_1,\ldots,f_c\) le finestre Schwartz del frame assegnato a \(\theta\). Usiamo il frame esplicito precedente per coordinare i moduli vicini. Se \(T_t\) è la sua analisi, poniamo
\[
 C_t=(\langle g_a(t),f_i\rangle_t)_{a,i},\quad
 P_t=p_t,\quad B_t=C_tC_t^*,\quad H_t=B_t+I-P_t.
\]
Per (3.5), \(P_tC_t=C_t\), e al limite \(B_\theta=P_\theta\), quindi \(H_\theta=I\). Prodotti e aggiunti di successioni Schwartz dipendono continuamente da \(t\): nei prodotti il cociclo ha modulo uno, i pesi sono submoltiplicativi e i cocicli convergono su ogni insieme finito; le code sono uniformemente piccole. Pertanto \(H_t-I\to0\) in tutte le norme \(\|\cdot\|_{1,s}\).

Su un solo intorno di \(\theta\) possiamo imporre \(\|K_t\|_{1,0}\le c_0<1\), dove \(K_t=H_t-I\). Per \(s\ge1\) intero,
\[
 \|K_t^a\|_{1,s}\le a^s\|K_t\|_{1,s}\|K_t\|_{1,0}^{a-1}.
                                                               \tag{4.1}
\]
La disuguaglianza segue da
\((1+|u_1+\cdots+u_a|)^s\le a^{s-1}\sum_j(1+|u_j|)^s\)
nell'espansione della convoluzione. La serie binomiale di \((I+K_t)^{-1/2}\) converge quindi in tutte le norme pesate su quello stesso intorno e tende a \(I\) in ciascuna di esse. Nel completamento C* coincide con l'inversa radice positiva. Inoltre \(H_t\) commuta con \(P_t\).

Definiamo
\[
 f_i(t)=T_t^{-1}H_t^{-1/2}T_tf_i.
\]
Il simbolo \(T_t^{-1}\) indica la sintesi sul range. In coordinate,
\[
 \sum_i(T_tf_i(t))(T_tf_i(t))^*
 =H_t^{-1/2}B_tH_t^{-1/2}=P_t.
\]
Il nuovo frame è Parseval e coincide con quello iniziale a \(\theta\). Le azioni delle serie rapidamente decrescenti sulle finestre sono continue in Schwartz, poiché ogni seminorma di \(R_{W_t^u}f\) cresce al più polinomialmente in \(u\), uniformemente su \(J\). Dunque \(f_i(t)\to f_i\) in Schwartz. Nel seguito denotiamo questa continuazione con \(g_i(t)\) e il suo Gram con \(p_t\); poniamo \(p=p_\theta\).

## 5. Campionamento generale sulle stesse algebre finite

Fissiamo un razionale \(t=p_0/q\in J\cap(0,1)\), ridotto, e poniamo
\[
 K=p_0q=N,\qquad L=q^2=M.
\]
Questi sono gli ordini originali dei generatori. Si ha \(Kt,Lt\in\mathbb Z\). Scriviamo \(r=m+\nu t>0\), \(h=r/\nu\). Nel gruppo \(\mathbb R\times\mathbb Z_v\) consideriamo il sottogruppo discreto
\[
 X=\{(x,\alpha):x-m\alpha/\nu\in K^{-1}\mathbb Z\}.
                                                               \tag{5.1}
\]
È ben definito indipendentemente dal rappresentante di \(\alpha\): cambiarlo di \(v\) cambia \(m\alpha/\nu\) di un intero. Il vettore \(b=(h,1)\) appartiene a \(X\), perché \(h-m/\nu=t\in K^{-1}\mathbb Z\). Definiamo il gruppo finito
\[
 Y=X/\mathbb Z(Lb).                                          \tag{5.2}
\]
La sua cardinalità è
\[
 |Y|=KLr.                                                   \tag{5.3}
\]
Per verificarlo, \(X\) è generato da \(a=(1/K,0)\) e \(c=(m/\nu,1)\), con unica relazione \(vc=Km\epsilon a\). Poiché \(b=c+Kt\,a\), il quoziente (5.2) aggiunge la relazione \(L c+LKt\,a=0\). Il valore assoluto del determinante delle due relazioni è
\[
 |(-Km\epsilon)L-vLKt|=KL|m\epsilon+vt|=KLr.
\]
È positivo, quindi il quoziente è finito e l'indice è quello dichiarato. Per i convergenti,
\[
 |Y_n|=p_nq_n^2(mq_n+\nu p_n).
\]

Su \(\ell^2(Y)\), con misura di conteggio, poniamo
\[
 (zU)([x,\alpha])=e^{2\pi i(x-m\alpha/\nu)}z([x,\alpha]),
 \qquad (zV)([x,\alpha])=z([x-h,\alpha-1]).                 \tag{5.4}
\]
La modulazione discende al quoziente perché la fase su \(Lb\) è \(e^{2\pi iLt}=1\). Si ha \(U^K=V^L=1\) e la relazione destra corretta. L'ordine di \(V\) è esattamente \(L\): \(lb\in\mathbb Z(Lb)\) implica \(l\in L\mathbb Z\), dato che \(h\ne0\). La modulazione assume tutte le radici \(K\)-esime, già sul generatore \(a\), dunque ha ordine \(K\).

I \(KL\) monomi sono ortonormali per la traccia scalare normalizzata di questa antirappresentazione. Infatti, se \(l\not\equiv0\pmod L\), la traslazione non ha punti fissi; per \(l=0\), la somma del carattere non banale \(U^k\) su \(Y\) è zero. Quindi (5.4) rappresenta fedelmente, come algebra opposta, l'algebra dei coefficienti
\[
 B=C^*(\mathbb Z_K\times\mathbb Z_L,\sigma_t),\qquad
 \sigma_t((k,l),(k',l'))=e^{2\pi itlk'}.
\]
È la stessa algebra astratta \(B_n\) del capitolo 80, con gli stessi generatori e ordini; cambia il modulo sul quale agisce. Il quoziente canonico \(\rho:A_t\to B\) impone \(U^K=V^L=1\).

Definiamo il campionamento con periodizzazione congiunta:
\[
 (Ff)([x,\alpha])=K^{-1/2}
 \sum_{z\in\mathbb Z}f(x+zLh,\alpha+zL).
                                                               \tag{5.5}
\]
La serie converge assolutamente e la formula è indipendente dal rappresentante. Campiona una griglia di passo \(1/K\) in ciascuna componente, traslata di \(m\alpha/\nu\); periodizza lungo \((Lh,L)\), non soltanto lungo l'asse reale. Per sostituzione in (3.1),
\[
 F(fU)=(Ff)U,\qquad F(fV)=(Ff)V.                            \tag{5.6}
\]
Nella prima identità le copie differiscono per la fase \(e^{2\pi izLt}=1\).

Sul modello finito definiamo
\[
 \langle z,w\rangle_B=
 \sum_{k\bmod K,\ l\bmod L}(R_{(W^{k,l})^*}w,z)_2W^{k,l}.
                                                               \tag{5.7}
\]
Positività e definitezza seguono dalla prova tracciale del §3, ora su un'algebra finita con traccia fedele.

**Identità esatta.** Per finestre Schwartz,
\[
 \langle Ff,Fg\rangle_B=\rho(\langle f,g\rangle_t),
\]
\[
 c^{\rm fin}_{f,g}(k,l)=
 \sum_{u,w\in\mathbb Z}c^t_{f,g}(k+uK,l+wL).               \tag{5.8}
\]
Ecco la prova, comprese le fasi. Svolgendo una delle due periodizzazioni nel coefficiente sinistro, si ottiene
\[
 \frac1K\sum_{\alpha\in\mathbb Z_v}\sum_{x\in m\alpha/\nu+K^{-1}\mathbb Z}
 \sum_z e^{-2\pi ik(x-m\alpha/\nu)}
 g(x+(l+zL)h,\alpha+l+zL)\overline{f(x,\alpha)}.
\]
Per una funzione Schwartz \(G\) e uno spostamento \(a\), Poisson sulla griglia traslata dice
\[
 \frac1K\sum_jG(a+j/K)
 =\sum_u e^{2\pi iuKa}\int G(x)e^{-2\pi iuKx}dx.
\]
Questa formula si dimostra periodizzando \(G\) con periodo \(1/K\), calcolandone i coefficienti Fourier per integrazione su un periodo e valutando la serie in \(a\); il decadimento Schwartz giustifica sia gli scambi sia la valutazione assoluta. Applicandola con \(a=m\alpha/\nu\), il fattore aggiuntivo è precisamente quello che trasforma la fase di indice \(k\) nella fase di indice \(k+uK\) di (3.2). L'altro indice diventa \(l+zL\). Questo prova (5.8), senza condizioni \(v\mid K\) o \(v\mid L\), e senza fasi residue.

La mappa \(F\) è suriettiva: si sceglie un rappresentante per ciascun punto di \(Y\), e nella sua componente si interpola con bump lisci che incontrino \(X\) soltanto in quel punto, con supporti di raggio minore di \(1/(3K)\). Moltiplicare il valore prescritto per \(\sqrt K\) compensa la normalizzazione. Nessun'altra copia della periodizzazione intercetta quei supporti.

Applicando \(F\) a (3.5), e usando (5.6)–(5.8), si ottiene su tutto \(\ell^2(Y)\)
\[
 z=\sum_i Fg_i(t)\langle Fg_i(t),z\rangle_B.
\]
Quindi il Gram
\[
 \widetilde e=(\langle Fg_i(t),Fg_j(t)\rangle_B)_{i,j}
 =\rho^{(b)}(p_t)                                           \tag{5.9}
\]
è una proiezione esatta, e \(\widetilde E=\widetilde eB^b\) è il modulo campionato. L'identità dei prodotti interni mostra anche, per completamento, che
\[
 \widetilde E\simeq E_t^{m,\nu}\otimes_\rho B,
 \qquad f\otimes b\longmapsto(Ff)b.                         \tag{5.10}
\]
La mappa è bilanciata, isometrica anche sulle somme di tensori e suriettiva. Pertanto l'identificazione non dipende dal frame e il modulo è pieno.

Infine la traccia scalare dell'identità di frame dà
\[
 (\operatorname{Tr}_b\otimes\tau_B)(\widetilde e)
 =\frac{|Y|}{KL}=r=m+\nu t.                                \tag{5.11}
\]
Non abbiamo assunto che \(\rho\) preservi la traccia: in generale non la preserva.

## 6. Convergenza pesata e continuità delle norme

Usiamo rappresentanti centrati per \(\mathbb Z_{K_n}\times\mathbb Z_{L_n}\), estendendo i coefficienti a zero fuori dal rettangolo. Poiché \(p_{t_n}\to p\) in ogni norma \(\ell^1_s\), (5.8) implica
\[
 \|\widehat{\widetilde e_n}-\widehat p\|_{1,s}\longrightarrow0
 \qquad(s\ge0).                                           \tag{6.1}
\]
Infatti riportare un indice al centro non aumenta il peso. La differenza fra periodizzazione e troncamento è dominata, per \(a>s\), da
\[
 C\min(K_n,L_n)^{s-a}\|p_{t_n}\|_{1,a},
\]
e si aggiungono la coda di \(p\) e la differenza \(p_{t_n}-p\). Tutti questi termini tendono a zero. Il medesimo argomento vale per prodotti e aggiunti: su una finestra fissata i cocicli convergono e non c'è avvolgimento; le code sono controllate in peso superiore. I simboli delle differenze finite sono dominati dalla frequenza corrispondente e convergono a \(iu_j\), perciò una differenza consuma soltanto un peso.

Le norme C* dei polinomi corrispondenti convergono, anche a livello matriciale. Per il limite superiore le classi di \((U_n),(V_n)\) in \(\prod B_n/\bigoplus B_n\) soddisfano la relazione al parametro \(\theta\); l'universalità dà
\(\limsup\|a_n\|\le\|a_\theta\|\).
Per il limite inferiore, per ogni intero \(j\) fissato, i coefficienti e la traccia di \((a_n^*a_n)^j\) convergono, senza avvolgimento quando \(n\) è grande. Quindi
\[
 \liminf_n\|a_n\|\ge
 \tau_\theta((a_\theta^*a_\theta)^j)^{1/(2j)}.
\]
Il membro destro tende a \(\|a_\theta\|\): la misura spettrale tracciale di un elemento positivo ha supporto uguale al suo spettro, per fedeltà della traccia, e le sue norme \(L^j\) tendono al massimo del supporto. Per matrici si usa la traccia matriciale normalizzata. La convergenza è uniforme sui compatti dei coefficienti, grazie alla stima \(\|\sum a_uW^u\|\le\sum\|a_u\|\) e a una rete finita. Le code \(\ell^1\) estendono il risultato alle serie di (6.1).

## 7. Ponti di base, inclusa l'altezza: prova diretta

Questa prova vale per gli ordini originali \(K_n,L_n\); non richiede un cociclo antisimmetrico né un'ipotesi di parità.

Sia \(\ell\) la distanza geodetica euclidea dall'identità su \(\mathbb T^2\), di diametro \(D_*=\pi\sqrt2\). Sulle algebre finite si restringe al sottogruppo \(G_n=\mathbb U_{K_n}\times\mathbb U_{L_n}\). Definiamo
\[
 L(a)=\sup_{g\ne1}\|\beta_g(a)-a\|/\ell(g).
\]
La media della gauge action è \(\tau(a)1\), dunque
\[
 \|a-\tau(a)1\|\le D_*L(a).                                \tag{7.1}
\]
L'azione dà direttamente Leibniz, simmetria rispetto all'aggiunto e semicontinuità inferiore.

Scegliamo polinomi trigonometrici non negativi \(\phi_R\), di integrale uno, che costituiscano un'identità approssimata, per esempio prodotti di nuclei di Fejér. Il loro primo momento \(\mu_R=\int\phi_R\ell\) tende a zero per concentrazione all'identità. Per \(n\) grande, la media discreta di \(\phi_R\) è esattamente uno, perché il suo supporto Fourier è fissato e non ci sono frequenze non nulle multiple degli ordini. I momenti discreti \(\mu_{n,R}\) tendono a \(\mu_R\) per somme di Riemann. Le convoluzioni positive \(S_R,S_{n,R}\) soddisfano
\[
 \|S\|\le1,\quad L(Sa)\le L(a),\quad
 \|a-Sa\|\le\mu L(a).                                    \tag{7.2}
\]
Il loro range è contenuto in una finestra Fourier fissa. (7.1)–(7.2) danno totale limitatezza delle palle centrate; con semicontinuità danno la condizione di Lip-norma.

Su finestre fissate convergono uniformemente sui compatti anche le Lip-norme. Vicino all'identità, con \(g=e^{ix}\) e \(w=x/|x|\),
\[
 \frac{e^{iu\cdot x}-1}{|x|}=iu\cdot w+E_u(x),
 \quad |E_u(x)|\le\tfrac12|u|^2|x|.
\]
Le norme dei polinomi direzionali convergono uniformemente sulla circonferenza per il §6. Lontano dall'identità il denominatore è separato da zero, quindi la convergenza delle norme è uniforme. Si ottiene il limite superiore; il limite inferiore segue approssimando ciascun \(g\ne1\) con punti di \(G_n\). La stima \(L(\sum a_uW^u)\le\sum|u|\|a_u\|\) e una rete finita danno uniformità sui compatti dei coefficienti. Per autoaggiunti si usa \(\operatorname{Re}\sum a_uW_t^u\), tenendo conto dell'aggiunto dipendente da \(t\).

Rappresentiamo tutte le algebre su \(\mathcal H=\ell^2(\mathbb Z^2)\). Per il limite usiamo
\[
 \pi_\theta(W^u)e_x=e^{2\pi i\theta u_2x_1}e_{x+u}.
\]
È fedele: il vettore \(e_0\) induce la traccia canonica fedele. Per \(B_n\), tasselliamo \(\mathbb Z^2\) con celle centrate di lati \(K_n,L_n\) e su ciascuna poniamo la rappresentazione regolare ritorta finita. La somma diretta \(\pi_n\) è fedele. Su ogni insieme fissato di indici le matrici coincidono, per \(n\) grande, con le formule senza avvolgimento al parametro \(t_n\), quindi convergono alle matrici limite.

Sia \(P_J\) la proiezione su \(|x|_\infty\le J\). Come pivot prendiamo l'operatore diagonale \(w_J\) uguale a uno su quella scatola, lineare da uno a zero fra i raggi \(J\) e \(2J\), nullo oltre \(2J\). Ha norma uno e
\[
 \|[\pi_\theta(W^u),w_J]\|\le |u|_\infty/J.                \tag{7.3}
\]
Ogni stato normale con densità sostenuta da \(P_J\) è di livello uno. Per polinomi corrispondenti su una finestra fissata,
\[
 \operatorname{bn}_{J,n}(a_\theta,a_n)
 \le J^{-1}\sum_u|a_u||u|_\infty+o_n(1),                 \tag{7.4}
\]
uniformemente sui compatti dei coefficienti, a \(J\) fissato. Infatti si separa il commutatore (7.3) dal termine \(w_J(\pi_\theta(a_\theta)-\pi_n(a_n))\), la cui matrice ha supporto finito comune e converge in norma.

**Reach in entrambe le direzioni.** Per \(a=a^*\), \(L(a)\le1\), sottraiamo \(\tau(a)1\), applichiamo (7.2) e trasferiamo all'altro estremo i coefficienti dello smoothing, prendendo la parte reale. Sono in un compatto comune per (7.1). La continuità uniforme delle Lip-norme dà seminorma al più \(1+\delta_n\), con \(\delta_n\to0\). Dividendo per \(\max(1,L)\) si ottiene un elemento della Lip-palla dell'altro estremo, con errore di norma al più \(C_R\delta_n\). Si riaggiunge la costante scalare originale, che non contribuisce alla seminorma di ponte. Scegliendo prima \(R\), poi \(J\) e poi \(n\), (7.2) e (7.4) rendono l'errore arbitrariamente piccolo. Partire dall'estremo finito dà la direzione inversa con le stesse scelte.

**Altezza in entrambe le direzioni.** Fissata la finestra, siano \(X_t^1,\ldots,X_t^d\) le parti reali e immaginarie delle parole Fourier. Gli insiemi dei momenti degli stati
\[
 K_t=\{(\varphi(X_t^j))_{j=1}^d:\varphi\in S(A_t)\}
\]
sono compatti convessi. Le funzioni di supporto sono
\(h_{K_t}(z)=\max\operatorname{spec}(\sum z_jX_t^j)\).
Per \(|z|=1\), scegliendo \(C\) maggiore di tutte le norme considerate, questo massimo è
\(\|C1+\sum z_jX_t^j\|-C\).
Il §6 implica convergenza uniforme delle funzioni di supporto, quindi convergenza di Hausdorff \(K_n\to K_\theta\). L'implicazione è elementare: un punto esterno a distanza maggiore di \(\delta\) da un convesso si separa mediante un funzionale unitario con differenza delle funzioni di supporto maggiore di \(\delta\).

Sia \(K_{\theta,J}\) il sottoinsieme ottenuto dagli stati con densità su \(P_J\mathcal H\). La sua funzione di supporto è il massimo di Rayleigh della compressione \(P_J\pi_\theta(\sum z_jX_\theta^j)P_J\) sul range. Per densità dei vettori a supporto finito e fedeltà di \(\pi_\theta\), questi massimi crescono al massimo spettrale. La convergenza è uniforme in \(|z|=1\): le funzioni sono uniformemente Lipschitz e basta una rete finita. Dunque \(K_{\theta,J}\to K_\theta\) in Hausdorff. A \(J\) fissato, la convergenza locale delle matrici dà \(K_{n,J}\to K_{\theta,J}\), usando la stessa densità ai due estremi. Triangolando,
\[
 \limsup_n\operatorname{Haus}(K_n,K_{n,J})
 \le\operatorname{Haus}(K_\theta,K_{\theta,J}).              \tag{7.5}
\]
Tutti gli stati di entrambi gli estremi sono quindi approssimati sui momenti della finestra da stati di livello uno. Per passare alla metrica di Monge–Kantorovich, si usa (7.2) su \(a-\tau(a)1\). I coefficienti dello smoothing hanno modulo al più \(D_*\). Se i momenti differiscono al più di \(\delta\),
\[
 \operatorname{mk}_L(\varphi,\psi)
 \le 2\mu+2|S_R|D_*\delta.                                \tag{7.6}
\]
Scegliamo \(R\), poi \(\delta\), poi \(J\) e infine \(n\). Questo rende piccole le due altezze; aumentare \(J\) migliora anche il controllo del reach.

Con tolleranze decrescenti e includendo al passo \(j\) il controllo di (7.4) sulle prime \(j\) finestre, scegliamo \(J_j\uparrow\infty\) e soglie \(n_j\uparrow\infty\). Per \(n_j\le n<n_{j+1}\) usiamo \(w_{J_j}\). Otteniamo ponti singoli \(\gamma_n\) di lunghezza tendente a zero e seminorma di ponte tendente a zero su ogni finestra fissa, uniformemente sui compatti dei coefficienti. Vale anche per coefficienti convergenti, aggiungendo la loro differenza in norma \(\ell^1\).

## 8. Connessioni corrette e intere palle della D-norma

Per alleggerire la notazione, in questa sezione scriviamo \(e_n=\widetilde e_n\). Sia \(T:E_\theta^{m,\nu}\to pA_\theta^b\) l'analisi del frame. Dalla compatibilità hermitiana della connessione,
\[
 T\nabla_jT^{-1}x=p\delta_jx+\omega_jx,
 \quad \omega_j=-pC_jp,\quad
 C_j=(\langle\nabla_jg_i,g_k\rangle)_{i,k}.                \tag{8.1}
\]
Infatti \(\delta_j\langle g_i,\xi\rangle=\langle\nabla_jg_i,\xi\rangle+\langle g_i,\nabla_j\xi\rangle\); si inserisce la ricostruzione e si moltiplica per \(p\). Tutti i coefficienti sono Schwartz.

Siano \(\alpha_{n,1},\alpha_{n,2}\) le gauge elementari con passi \(h_{n,1}=2\pi/K_n\), \(h_{n,2}=2\pi/L_n\). Poniamo
\[
 \Delta_j^+=(\alpha_j-I)/h_j,\qquad
 \Delta_j^-=(I-\alpha_j^{-1})/h_j.
\]
Sia \(\mathcal P_n\) la periodizzazione lineare dei coefficienti da \(A_\theta^\infty\) a \(B_n\), non una mappa moltiplicativa. Definiamo esattamente come nel capitolo 80
\[
 \omega_{n,j}^{\pm}=e_n\mathcal P_n(\omega_j)\alpha_{n,j}^{\pm}(e_n),
\]
\[
 \nabla_{n,j}^{\pm}x=e_n\Delta_{n,j}^{\pm}x+
 \omega_{n,j}^{\pm}\alpha_{n,j}^{\pm}(x),
\]
\[
 D_n(x)=\max\left\{\|x\|,
 \sup_{s^2+t^2=1}\max_{\pm}
 \|s\nabla_{n,1}^{\pm}x+t\nabla_{n,2}^{\pm}x\|\right\}.    \tag{8.2}
\]
I corner sono esatti. Il Leibniz ritorto è
\(\nabla_j^{\pm}(xa)=x\Delta_j^{\pm}a+(\nabla_j^{\pm}x)\alpha_j^{\pm}a\).
La decomposizione di \(\Delta(ex)\) dà
\[
 \Delta_j^{\pm}x=\nabla_j^{\pm}x+
 (\Delta_j^{\pm}e_n-\omega_{n,j}^{\pm})\alpha_j^{\pm}x.
                                                               \tag{8.3}
\]
Per (6.1), sono finite le costanti
\[
 K_0=\sup_{n,j,\pm}\|\Delta_j^{\pm}e_n\|,
 \quad W_0=\sup_{n,j,\pm}\|\omega_{n,j}^{\pm}\|,
 \quad C_0=1+K_0+W_0.
\]
Quindi \(\|\Delta_j^{\pm}x\|\le C_0D_n(x)\). Il Leibniz ritorto e Cauchy–Schwarz danno
\[
 D_n(xa)\le2\sqrt2\max(\|a\|,L_n^{\rm E}(a))D_n(x).
\]
Infatti ogni direzione si stima con \(|s|+|t|\le\sqrt2\), \(\|\Delta_ja\|\le L_n^{\rm E}(a)\) e \(\|\nabla_jx\|\le D_n(x)\). Inoltre
\[
 \Delta_j^{\pm}\langle x,y\rangle=
 \langle x,\Delta_j^{\pm}y\rangle+
 \langle\Delta_j^{\pm}x,\alpha_j^{\pm}y\rangle.
\]
Telescopizzando lungo cammini minimi nelle due coordinate del gruppo finito si ottiene
\[
 L_n^{\rm E}(\langle x,y\rangle)
 \le2\sqrt2 C_0D_n(x)D_n(y).
\]
Quindi si possono prendere \(G_0=2\sqrt2\) e \(H_0=\max(2,2\sqrt2 C_0)\). Le palle finite sono compatte perché \(D_n\) è una norma continua su uno spazio finito e domina la norma del modulo.

Ora controlliamo tutte le palle, non soltanto finestre fissate. Sia \(S=S_{n,R}\) la convoluzione del §7 e poniamo \(Qx=e_nSx\). Da (8.3) e telescopizzazione,
\[
 \|x-Qx\|\le\sqrt2 C_0\mu_{n,R}D_n(x).                    \tag{8.4}
\]
Per una direzione e un segno, abbreviare \(e,\Delta,\alpha,\omega\) dà l'identità
\[
 \nabla(eSx)-eS(\nabla x)
 =eS((1-e)(\Delta e)\alpha x)+e(\Delta e)\alpha(Sx)
   +\omega\alpha(Sx)-eS(\omega\alpha x).                   \tag{8.5}
\]
Per verificarla si espande \(\Delta(eSx)=e\Delta(Sx)+(\Delta e)\alpha(Sx)\), si usa \(\Delta S=S\Delta\) e \((1-e)\Delta x=(1-e)(\Delta e)\alpha x\).

La stima di commutatore della convoluzione è
\[
 \|S(ay)-aS(y)\|\le\mu_{n,R}L_n^{\rm E}(a)\|y\|,
\]
ottenuta integrando \((\beta_g(a)-a)\beta_g(y)\). Nel primo termine di (8.5) si commuta \(S\) con \((1-e)\Delta e\); il termine senza commutatore è zero. Nel secondo si usa \(e(\Delta e)\alpha(e)=0\), conseguenza di \(e^2=e\), e
\((1-e)Sx=(1-e)(S(ex)-eSx)\).
Negli ultimi due termini si commuta \(S\) con \(\omega\) e si usa \(e\omega=\omega\). I coefficienti \(e,\omega,(1-e)\Delta e\) hanno Lip-norme uniformi per (6.1) a peso due. Ne segue
\[
 \|\nabla Qx-eS\nabla x\|\le C\mu_{n,R}\|x\|,
 \quad D_n(Qx)\le D_n(x)+C'\mu_{n,R}\|x\|.                \tag{8.6}
\]
Le costanti includono il fattore \(\sqrt2\) delle direzioni. Dividendo \(Qx\) per \(1+C'\mu_{n,R}\), si ottengono approssimanti nella D-palla, a distanza \(O(\mu_{n,R})\), appartenenti a \(e_n\) volte uno spazio Fourier finito comune.

Sul modulo continuo il medesimo calcolo vale inizialmente sui vettori Schwartz, sostituendo \(\Delta\) con \(\delta\), \(\alpha\) con l'identità e \(e\) con \(p\). Occorre giustificare l'estensione all'intera palla della D-norma globale del libro. L'azione orizzontale è
\[
 (\sigma_{s,t}\xi)(x,\alpha)=
 e^{i\nu t(x+s/(4\pi))/r_\theta}\xi(x+s/(2\pi),\alpha).
\]
Preserva la norma del modulo: è unitaria in \(L^2\) e trasforma il prodotto interno per la gauge action, come si verifica da (3.2). È fortemente continua. Lungo ciascuna retta è un gruppo e il suo generatore sui vettori Schwartz è \(s\nabla_1+t\nabla_2\). Il teorema fondamentale del calcolo lungo quella retta e il limite delle differenze all'origine danno esattamente
\[
 D(\xi)=\max\{\|\xi\|,\sup_{s^2+t^2=1}\|s\nabla_1\xi+t\nabla_2\xi\|\}
\]
sui vettori Schwartz. Non si sostituisce questo sup con il massimo delle sole due derivate.

Per \(f\ge0\), liscia a supporto piccolo in \(\mathbb R^2\), di integrale uno, poniamo \(\xi_f=\int f(w)\sigma_w\xi\,dw\). La relazione proiettiva ha commutatore \(e^{i\kappa z\wedge w}\), con \(|\kappa|=|\nu|/(2\pi r_\theta)\). Commutando attraverso l'integrale,
\[
 \|\xi_f-\xi\|\le D(\xi)\int|w|f(w)dw,
\]
\[
 D(\xi_f)\le D(\xi)+|\kappa|\|\xi\|\int|w|f(w)dw.          \tag{8.7}
\]
Questi regolarizzati sono Schwartz. Infatti, cambiando variabile nella formula di \(\sigma_z\xi_f\), le derivate di ogni ordine cadono su un nucleo liscio a supporto compatto e su una fase polinomiale; si può derivare nella norma del modulo. Poiché \(\|\eta\|_2\le\|\eta\|_E\) e i generatori sono \(\partial_x/(2\pi)\) e \(i\nu x/r_\theta\), tutti i momenti e tutte le derivate miste sono in \(L^2\). Applicando \(\|u\|_\infty^2\le2\|u\|_2\|u'\|_2\) a \(u=x^a\partial_x^b\xi_f\), componente per componente, si ottengono tutte le seminorme Schwartz. La disuguaglianza si ricava integrando \((|u|^2)'\) e applicando Cauchy–Schwarz; vale per approssimazione anche in \(H^1\).

Per \(R\) fissato, \(x\mapsto pS_Rx\) è continua in norma e ha range finito-dimensionale liscio, sul quale \(D\) è continua. Applicando il calcolo continuo ai regolarizzati (8.7) e passando al limite, (8.4)–(8.6) valgono su tutta la palla continua. La D-norma globale è semicontinua inferiormente come sup di funzioni continue. Le approssimazioni finite provano totale limitatezza e quindi compattezza della palla continua. Covarianza e compatibilità del prodotto interno danno le stime continue con \(G=H=2\); dunque anche il limite appartiene alla classe comune \((G_0,H_0)\).

## 9. Ancore e conclusione della convergenza

Per una finestra finita \(S\) e coefficienti vettoriali \(a=(a_u)_{u\in S}\), poniamo
\[
 x_n(a)=\widetilde e_n\sum_{u\in S}a_uW_n^u,
 \quad x(a)=p\sum_{u\in S}a_uW_\theta^u.
\]
Da (6.1), (8.1)–(8.2) e dalla continuità delle norme del §6,
\[
 \|x_n(a)\|\to\|x(a)\|,
 \quad D_n(x_n(a))\to D_\theta^{m,\nu}(T^{-1}x(a)),         \tag{9.1}
\]
uniformemente sui compatti dei coefficienti. Per verificarlo, si tronca ogni prodotto a una finestra comune, si usa la convergenza dei cocicli e dei simboli e si controllano le code con un peso in più. Il sup direzionale e i due segni sono insiemi compatti, quindi la convergenza è uniforme anche rispetto a essi. Lo stesso argomento dà convergenza pesata dei prodotti interni fra coppie di questi vettori.

Fissato \(\eta>0\), il §8 approssima entrambe le D-palle con vettori delle forme precedenti per una sola finestra. I coefficienti prima di moltiplicare per la proiezione stanno in un cubo compatto comune: ogni coefficiente di una componente di un vettore di norma al più uno ha modulo al più uno, e i moltiplicatori del filtro hanno modulo al più uno. La normalizzazione di (8.6) non aumenta questi limiti.

Scegliamo una rete finita \(a^1,\ldots,a^J\) del cubo e prendiamo le immagini normalizzate dividendo per \(\max(1,D)\), separatamente ai due estremi. Sono ancore valide. Le mappe normalizzate sono uniformemente equicontinue: le mappe lineari \(a\mapsto x_n(a)\) hanno norme uniformi, anche per \(D_n\), grazie alle stime pesate; inoltre \(a\mapsto\max(1,D_n(x_n(a)))\) è uniformemente Lipschitz e ha valori almeno uno. Una rete abbastanza fine approssima quindi le parti troncate e, con il §8, le palle intere a errore \(O(\eta)\).

I prodotti interni delle finitissime ancore hanno coefficienti convergenti e code \(\ell^1\) uniformemente piccole. Sui troncamenti, i ponti del §7 hanno seminorma tendente a zero. Sulle code, la seminorma di ponte è al più la somma delle due norme, poiché rappresentazioni e pivot sono contrattivi. Il modular reach tende quindi a zero. L'imprint è \(O(\eta)\), perché \(k_D(\xi,\zeta)\le\|\xi-\zeta\|\), direttamente da Cauchy–Schwarz. La lunghezza di base tende a zero.

Per la definizione di lunghezza del ponte modulare e per il bound di un solo ponte del capitolo 75,
\[
 \limsup_n\Lambda^{\rm mod}(\widetilde\Omega_n,\Omega_\theta^{m,\nu})
 \le C\eta.
\]
Lasciando \(\eta\downarrow0\), abbiamo dimostrato
\[
 \boxed{\Lambda^{\rm mod}
 \left((\widetilde E_n,\langle\cdot,\cdot\rangle_n,
 D_n^{\rm corr},B_n,L_n^{\rm E}),\Omega_\theta^{m,\nu}\right)
 \longrightarrow0.}                                      \tag{9.2}
\]
Non è stato usato un teorema esterno di convergenza modulare, né una catena di ponti è stata impropriamente identificata con un solo ponte.

## 10. Caso libero, ricostruzione e confini della conclusione

Se \(\nu=0\), allora \(m>0\). Sulle stesse algebre \(B_n\), prendiamo \(\widetilde E_n=B_n^m\). Per il frame canonico \(p=I_m\), \(\omega=0\); (6.1) è immediata e i §§7–9 si applicano senza variazioni. Il dominio continuo si regolarizza con convoluzione torale. Non si forza un modello \(\mathcal S(\mathbb R)\) per un modulo libero. Se si vuole mantenere un altro frame Parseval liscio iniziale, il §4 vale prendendo come frame di riferimento la base canonica: tutti i suoi argomenti sono in coefficienti Schwartz e rimangono validi per le algebre a parametro variabile. Il relativo Gram e le relative connessioni finite si trattano nei §§6–9, e il modulo resta isomorfo a \(B_n^m\).

Per \(\nu\ne0\), la ricostruzione delle finestre non richiede di rinunciare al controllo Schwartz. In ogni componente si scelgono rappresentanti con \(x\in[-|L_nh_{t_n}|/2,|L_nh_{t_n}|/2)\), si rimuove il fattore \(K_n^{-1/2}\) e si ricostruisce sulla griglia traslata di passo \(\gamma_n=1/K_n\) con
\[
 \gamma_n\sum_j c(x_{\alpha,j})\rho_{\varepsilon_n}(x-x_{\alpha,j}),
 \quad \varepsilon_n=K_n^{-1/2},
\]
dove \(\widehat\rho\in C_c^\infty\) è uno vicino all'origine. Per i campioni completi la trasformata è
\[
 \widehat\rho(\varepsilon_n\xi)
 \sum_u e^{2\pi iuK_nm\alpha/\nu}\widehat g_\alpha(t_n)(\xi+uK_n).
\]
Il termine \(u=0\) converge in Schwartz. Sul supporto del filtro \(|\xi|=O(\sqrt{K_n})=o(K_n)\); i termini \(u\ne0\), anche dopo qualunque numero fissato di derivate e pesi, tendono a zero per decadimento Schwartz. Le fasi hanno modulo uno e non dipendono da \(\xi\). Le copie rimosse e il troncamento costano code più piccole di ogni potenza del periodo. Infatti
\[
 \frac{|L_nh_{t_n}|}{K_n}
 \longrightarrow\frac{r_\theta}{v\theta}>0,
\]
quindi queste code assorbono ogni costo polinomiale del filtro. Il campionamento con componente ciclica traslata cambia soltanto la componente della finestra nelle copie di coda; il numero delle componenti è fisso. Ne segue convergenza Schwartz, e anche nella D-norma continua, perché (3.3) controlla la norma del modulo e le due derivate canoniche.

Questo preserva l'approssimazione analitica dei generatori, ma **non** l'identità letterale fra vecchio spazio scalare \(\mathbb C^{(p_nq_n)^2}\), vecchio periodo \(p_nq_n\) e modulo generale. Il nuovo spazio ha cardinalità (5.3); in generale la periodizzazione collega anche componenti cicliche diverse. La richiesta di conservare contemporaneamente tutti quei vecchi oggetti e la nuova dimensione tracciale è incompatibile con (2.1).

## 11. Verdetto da usare prima di intervenire sul libro

1. **Conclusione generale di approssimazione finita:** la costruzione e la prova (9.2) sono chiuse per tutte le coppie ammesse. Si mantengono perfino le algebre finite originarie; non serve la modifica delle loro taglie proposta nella nota precedente.
2. **Teorema letterale con gli stessi vecchi moduli dei capitoli 76–79:** questa non ne è una dimostrazione. La convergenza delle proiezioni impiegata dalla prova originale è impossibile per \((m,\nu)\ne(0,1)\), per il calcolo del §2. La nota individua questo blocco esatto; non lo chiama una semplice omissione e non pretende di aver provato la falsità universale della sola conclusione metrica con qualsiasi altra prova.
3. **Modifica necessaria per ottenere il risultato dimostrato:** definire gli approssimanti mediante (5.1)–(5.10), con il caso libero separato, e sostituire i richiami esterni indispensabili con i lemmi qui provati. I lemmi possono essere inseriti nei capitoli interessati, senza un'appendice nel libro. Il limite, la D-norma canonica e l'insieme delle coppie ammesse non vengono indeboliti.
4. **Cosa non si dichiara:** nessun tasso quantitativo, nessuna convergenza alla connessione canonica delle sole connessioni di Grassmann, nessuna verifica completa di tutte le parti del libro, nessuna attestazione di originalità bibliografica.

Controllo supplementare, non usato come prova: per \((m,\nu,t)=(1,3,1/2),(2,-3,1/2),(-1,4,2/3),(2,2,1/3),(0,1,2/3)\), la cardinalità dei quozienti è stata verificata con aritmetica razionale esatta; la relazione delle azioni e (5.8), confrontata per finestre gaussiane con la formula analitica dei coefficienti, danno scarti massimi dell'ordine di \(10^{-15}\). Questi casi includono \(v\nmid K\), \(v\nmid L\), \(\nu<0\) e coppie non primitive. Le dimostrazioni per tutti i parametri sono quelle scritte sopra.
