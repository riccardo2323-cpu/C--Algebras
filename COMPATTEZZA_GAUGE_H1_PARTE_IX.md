# Parte IX — Gauge finite, sottolivelli piccoli e convergenza forte H¹

## 0. Scopo, stato e dipendenze

Questa nota raccoglie e sviluppa le due dimostrazioni discusse in chat:

1. compattezza modulo gauge su un piccolo sottolivello di eccesso **fissato**, con potenziali uniformemente limitati in H¹ e convergenza forte L²;
2. convergenza **forte H¹** dei quasi-minimizzatori, convergenza forte L² delle curvature e recupero H¹ mediante minimi finiti esatti.

Il secondo risultato non sostituisce il primo: una successione nel sottolivello fissato non è necessariamente quasi-minimizzante. Il teorema conclusivo conserva entrambe le affermazioni.

La nota è separata dal libro. Non modifica il TeX, i registri delle dimostrazioni o GitHub. Non è una rivendicazione di novità bibliografica né una certificazione dell'intero libro. Le nuove stime sono dimostrate qui; i risultati preesistenti usati sono elencati precisamente sotto, anziché essere ricopiati integralmente. Quindi «dimostrazione completa» significa completa **relativamente a queste dipendenze dichiarate**, non una ricostruzione delle Parti I–IX.

Versione del repository consultata: `0c2febcb171c83678f84ad4e725fdd867af096c5`. I localizzatori principali sono le label TeX, stabili rispetto agli spostamenti di riga.

### Dipendenze dal libro

| Dipendenza | Localizzatore | Contenuto effettivamente usato |
|---|---|---|
| Frame della Parte VIII | Capitoli 71 e 81 | Proiezioni lisce a parametro variabile; quoziente razionale esatto; convergenza dei coefficienti periodizzati in ogni ordine ℓ¹ pesato fissato. |
| Modello finito | Capitolo 90; `eq:YMFiniteScales`, `eq:YMLinkChartIsometry` | Blocchi, traccia, gauge, supporti dei link, carta polare e isometria delle differenze riscalate. |
| Consistenza liscia | `prop:YMSmoothConsistency` | Convergenza della curvatura in coefficienti ℓ¹, con controllo dei resti trasversali prima della divisione per h₁h₂. |
| Minimo ed eccesso | `thm:YMExactFiniteMinimum`, `cor:YMExcessControlsCurvature` | Minimi a plaquette scalare e stima del difetto di curvatura mediante la radice dell'eccesso. |
| Classificazione finita | `prop:YMFiniteMinModuli` | Tutti i minimi, compresi caratteri coincidenti, sono parametrizzati modulo gauge da Symᵍ(T²). |
| Stabilità | `thm:YMUniformStability` | Distanza L² riscalata dai minimi ≤ CE^(1/4), oppure C√E nella classe primitiva, uniformemente per E piccolo. |
| Cambio di frame | `lem:YMSmoothFrameTransport` | Isometria parziale rettangolare liscia e sue versioni finite, entrambi i supporti esatti, convergenza pesata e termine derivativo della connessione. |
| Liminf | `thm:YML2Liminf` | Liminf per potenziali convergenti fortemente in coefficienti L²; non richiede un controllo preventivo H¹. |
| Minimi continui e gauge lisce | `thm:YMArbitraryProjectiveModuli`, `lem:YMGaugeLift` | Forma normale di ogni minimo liscio e sollevamento delle gauge lisce. |

La parte analitica finita necessaria in aggiunta è dimostrata nelle sezioni 3–6. Non si assume un teorema esterno di Uhlenbeck, né compattezza globale a energia limitata. Il lavoro di M. Spera, *Sobolev theory for non commutative tori*, Rend. Sem. Mat. Univ. Padova 86 (1991), 143–156, è un riferimento per il contesto Sobolev, non la fonte delle stime uniformi sulle gauge finite qui dimostrate: <https://www.numdam.org/item/RSMUP_1991__86__143_0.pdf>.

## 1. Modello, norme e quantificatori

Fissiamo θ irrazionale in (0,1), una classe (m,ν) in Z² e

\[
r=m+\nu\theta>0,\qquad g=\gcd(|m|,|\nu|).
\]

La classe è fissa; nessuna costante è dichiarata uniforme quando g diverge. Nel caso ν=0 si ha m>0 e g=m.

Siano pⱼ,qⱼ positivi e coprimi, pⱼ/qⱼ→θ e qⱼ→∞. Poniamo

\[
K_j=p_jq_j,\quad L_j=q_j^2,\quad
h_{1,j}=2\pi/K_j,\quad h_{2,j}=2\pi/L_j,\quad
H_j=h_{1,j}h_{2,j},\quad r_j=m+\nu p_j/q_j.
\tag{1.1}
\]

Si usano le frame del libro e, se si lavora originariamente solo lungo i convergenti, si mantiene quella sottosuccessione. L'estensione a razionali coprimi generali richiede la stessa costruzione a parametro variabile e le stesse stime pesate: non segue da un cambio di nome dell'indice.

L'algebra Bⱼ è generata da U,V con VU=exp(2πipⱼ/qⱼ)UV e periodi Kⱼ,Lⱼ. Ha una base ortonormale tracialmente di monomi ordinati indicizzati da Z/Kⱼ × Z/Lⱼ. Scriviamo τⱼ per la traccia normalizzata e τⱼ,b=Tr_b⊗τⱼ sulle matrici. La dimensione b della frame è fissa. Poniamo

\[
\|x\|_{s,j}=\tau_{j,b}(|x|^s)^{1/s},\qquad 1\le s<\infty.
\]

Ometteremo j quando non ambiguo. La decomposizione in blocchi dà

\[
\|x\|_\infty\le N_j\|x\|_2,\qquad N_j=\sqrt{p_jq_j^2}.
\tag{1.2}
\]

Questa stima vale anche nel corner e non introduce un fattore dipendente dal rango del corner: ogni blocco ha peso 1/(pⱼqⱼ²) nella traccia matriciale non normalizzata.

Le automorfie α₁,α₂ moltiplicano il monomio di indice k per exp(ihᵢkᵢ). Definiamo Δᵢ=(αᵢ−I)/hᵢ. Su rappresentanti centrati degli indici,

\[
\frac2\pi|k_i|\le |e^{ih_ik_i}-1|/h_i\le |k_i|.
\tag{1.3}
\]

Definiamo

\[
\|x\|_{H^1_j}^2=\sum_{k\text{ centrato}}(1+|k|^2)
                 \|\widehat x(k)\|_{\mathrm{HS}}^2.
\tag{1.4}
\]

Le norme (1.4) e (||x||₂²+Σ||Δᵢx||₂²)^(1/2) sono uniformemente equivalenti. Per «convergenza in coefficienti H¹» si estendono per zero gli array finiti a Z² e si usa la norma pesata della differenza. È una nozione precisa; non viene sostituita da una convergenza di soli coefficienti fissati.

Sia eⱼ∈M_b(Bⱼ) la proiezione della frame, con τⱼ,b(eⱼ)=rⱼ. I link ammissibili soddisfano uᵢ*uᵢ=αᵢ(e), uᵢuᵢ*=e. Usiamo la parametrizzazione inversa delle gauge del libro:

\[
u_i\longmapsto v u_i\alpha_i(v^*),\qquad v\in\mathcal U(eM_b(B_j)e).
\]

La plaquette, la curvatura e l'azione sono

\[
P(u)=u_1\alpha_1(u_2)\alpha_2(u_1^*)u_2^*,\quad
Q(u)=(P(u)-e)/H,\quad \mathrm{YM}_j(u)=\|Q(u)\|_2^2.
\]

Scriviamo μⱼ per il minimo esatto, Eⱼ(u)=YMⱼ(u)−μⱼ,

\[
\lambda_j=\exp\!\left(\frac{2\pi i\nu}{K_jL_jr_j}\right),\qquad
\kappa_j=(\lambda_j-1)/H_j.
\tag{1.5}
\]

Le dipendenze elencate implicano, uniformemente su un sottolivello di azione fissato e per j grande,

\[
\|Q(u)-\kappa_je_j\|_2\le C\sqrt{E_j(u)},\quad
\kappa_j\longrightarrow \frac{i\nu}{2\pi r}.
\tag{1.6}
\]

## 2. La famiglia uniforme di riferimenti: costruzione e raccordo rettangolare

### Lemma 2.1 — Famiglia di riferimenti

Esistono un compatto T⊂R^(2g), campi ammissibili cⱼ(t), numeri ηⱼ→0 e ρⱼ→0, tali che:

1. ogni minimo finito è, dopo gauge, a distanza riscalata L² al più ηⱼ da un cⱼ(t);
2. scrivendo cᵢ=(e+hᵢbᵢ)wᵢ nella carta polare del libro, i bᵢ hanno norme Fourier ℓ¹ pesate di ordine 2 uniformemente limitate; lo stesso vale agli ordini superiori fissati, restringendosi a j abbastanza grande;
3. esistono estensioni unitarie ambientali Cᵢ con Cᵢαᵢ(e)Cᵢ*=e, Cᵢαᵢ(e)=cᵢ e
   \[
   C_i=1+h_i S_i,
   \]
   dove Sᵢ e le prime differenze sono uniformemente limitati in norma operatore;
4. uniformemente in t,
   \[
   \|Q(c_j(t))-\kappa_je_j\|_\infty\le\rho_j;
   \tag{2.1}
   \]
5. se tⱼ→t, i potenziali bⱼ(tⱼ) convergono fortemente in coefficienti H¹ a un minimo liscio. Le connessioni limite di questa famiglia rappresentano tutte le classi di minimi lisci.

#### Dimostrazione

Poniamo (m₀,ν₀)=(m/g,ν/g), r₀,ⱼ=rⱼ/g. Nella frame primitiva e₀,ⱼ prendiamo il recupero liscio uᵢ⁰ della connessione canonica, oppure di quella piatta se ν₀=0. Più precisamente, per il suo potenziale liscio aᵢ⁰ poniamo

\[
d_{i,j}^0=\tfrac12e_{0,j}(\mathcal T_j(a_i^0)-\mathcal T_j(a_i^0)^*)e_{0,j},\quad
u_{i,j}^0=\exp_{e_{0,j}}(h_i d_{i,j}^0)w_{i,j}^0.
\]

Qui Tⱼ è la periodizzazione ordinata del libro, non una rappresentazione moltiplicativa dell'algebra irrazionale. La serie dell'esponenziale mostra che

\[
B_i^0=(\exp_{e_0}(h_i d_i^0)-e_0)/h_i
\]

ha tutti gli ordini pesati fissati uniformemente limitati.

Sia Pⱼ=diag_g(e₀,ⱼ). Dal lemma di trasporto della frame si hanno vⱼ*vⱼ=Pⱼ, vⱼvⱼ*=eⱼ, con vⱼ e le sue differenze uniformemente controllati in ogni ordine pesato fissato. Per t in un rettangolo compatto definiamo

\[
d_i(t)=\operatorname{diag}_{a=1}^g(e^{ih_it_{i,a}}u_i^0),\qquad
c_i(t)=v_jd_i(t)\alpha_i(v_j^*).
\tag{2.2}
\]

I supporti dei link seguono moltiplicando queste identità con Pⱼ,eⱼ. Si ha dᵢ=(P+hᵢBᵢᴾ)wᵢᴾ, con

\[
B_i^P=\operatorname{diag}_a\left(e^{ih_it_{i,a}}B_i^0+
             \frac{e^{ih_it_{i,a}}-1}{h_i}e_0\right).
\tag{2.3}
\]

Poiché |(exp(ihᵢt)−1)/hᵢ|≤|t|, i controlli pesati sono uniformi in t.

Verifichiamo il punto delicato del cambio rettangolare. Poniamo

\[
K_i=v_jw_i^P\alpha_i(v_j^*)(w_i^e)^*.
\]

È un'unitaria del corner e, e il potenziale trasferito è esattamente

\[
b_i^e=v_jB_i^Pv_j^*K_i+(K_i-e)/h_i.
\tag{2.4}
\]

Definendo kᵢᴾ=(wᵢᴾ−1)/hᵢ e ℓᵢᵉ=((wᵢᵉ)*−1)/hᵢ, si ottiene, senza eliminare il termine derivativo,

\[
\frac{K_i-e}{h_i}=
v_jk_i^P\alpha_i(v_j^*)(w_i^e)^*
+v_j\Delta_i(v_j^*)(w_i^e)^*+e\ell_i^e.
\tag{2.5}
\]

Per controllare i quozienti polari, sia Q una delle proiezioni, d=(αᵢ(Q)−Q)/hᵢ. La formula polare, usando Qd+dQ=d−hᵢd², è

\[
w_i^Q=(1+h_i[Q,d]-h_i^2d^2)(1-h_i^2d^2)^{-1/2}.
\tag{2.6}
\]

In ogni algebra ℓ¹ pesata fissata, per j grande la serie binomiale converge con stime uniformi: hᵢ²||d²|| tende a zero. La formula e la regola del prodotto mostrano che (wᵢᴽ−1)/hᵢ e le sue differenze hanno i controlli richiesti. Le norme pesate sono submoltiplicative anche dopo periodizzazione: la lunghezza del rappresentante centrato di una somma è al più la somma delle lunghezze centrate. Le formule (2.3)–(2.6) provano il punto 2.

L'estensione ambientale

\[
C_i=(1-e+c_i(w_i^e)^*)w_i^e=(1+h_ib_i^e)w_i^e
\tag{2.7}
\]

è unitaria, poiché il primo fattore è l'unitaria cᵢ(wᵢᵉ)* sul corner e e l'identità sul complemento. Inoltre Cᵢαᵢ(e)=cᵢ. Le espansioni precedenti danno il punto 3. In particolare, non si assume erroneamente che cᵢ, che è un'isometria parziale, sia vicino all'identità ambientale.

Per il controllo della plaquette, se Cᵢ=1+hᵢSᵢ,

\[
\frac{C_1\alpha_1(C_2)-C_2\alpha_2(C_1)}{h_1h_2}
=\Delta_1S_2-\Delta_2S_1+S_1\alpha_1(S_2)-S_2\alpha_2(S_1).
\tag{2.8}
\]

Non compare alcun rapporto h₁/h₂. Più precisamente, nella famiglia (2.2) le fasi scalari cancellano esattamente e

\[
P(c_j(t))=v_j\operatorname{diag}_g(P(u_j^0))v_j^*.
\tag{2.9}
\]

La consistenza liscia in ℓ¹ dice che la curvatura primitiva converge alla curvatura scalare canonica. Poiché ν₀/r₀,ⱼ=ν/rⱼ, (2.9), la convergenza pesata di vⱼ e (1.5) provano (2.1), uniformemente in t. Questo argomento prova convergenza in norma operatore, più forte della sola convergenza dell'energia.

Resta la copertura di tutti i minimi. Per stabilità primitiva esistono minimi esatti fⱼ⁰ con

\[
\delta_j:=\left(\sum_i\|(f_{i,j}^0-u_{i,j}^0)/h_i\|_2^2\right)^{1/2}\to0.
\]

La gauge di stabilità può essere assorbita nel minimo senza alterare la distanza. Le famiglie

\[
F_i(t)=v_j\operatorname{diag}_a(e^{ih_it_{i,a}}f_{i,j}^0)\alpha_i(v_j^*)
\tag{2.10}
\]

sono minimi esatti. Il grado irriducibile è dⱼ=m₀qⱼ+ν₀pⱼ=qⱼr₀,ⱼ. Le potenze centrali delle due olonomie variano dei fattori

\[
e^{id_jp_jh_1t_1}=e^{2\pi i r_{0,j}t_1},\qquad
e^{id_jq_jh_2t_2}=e^{2\pi i r_{0,j}t_2}.
\]

Quindi |tᵢ,ₐ|≤1/(2r₀,ⱼ) percorre tutti i caratteri centrali. Gli intervalli sono contenuti in un rettangolo T fissato. La classificazione finita copre tutti i minimi, anche con caratteri ripetuti. Non si sceglie una diagonalizzazione differenziabile rispetto a t.

Per x=P x αᵢ(P), la tracialità e i due supporti di vⱼ danno

\[
\|v_jx\alpha_i(v_j^*)\|_2^2=\tau(x^*x).
\]

Ne segue che la distanza tra (2.10) e (2.2) è √g δⱼ, indipendentemente da t. Possiamo dunque prendere ηⱼ=√g δⱼ. Infine le formule (2.3)–(2.6) e la convergenza pesata delle frame danno, per tⱼ→t, il limite

\[
V\left[\bigoplus_{a=1}^g(\nabla_1^0+it_{1,a},\nabla_2^0+it_{2,a})\right]V^*.
\]

Il termine derivativo del potenziale trasferito è Vδᵢ(V*)Π; è presente in (2.5). Il teorema continuo sui minimi prova l'ultima affermazione. □

## 3. Stime analitiche uniformi finite

### Lemma 3.1 — Gagliardo–Nirenberg

Per ogni x∈M_b(Bⱼ),

\[
\|x\|_4^2\le C\|x\|_2\left(\|x\|_2+
                      (\sum_i\|\Delta_i x\|_2^2)^{1/2}\right),
\tag{3.1}
\]

con C indipendente da j.

#### Dimostrazione

Sia f(k)=||x̂(k)||HS. Nel prodotto Fourier compaiono solo fasi di modulo uno; inoltre ||AB||HS≤||A||HS||B||HS. Plancherel e Young sul gruppo finito, con misura di conteggio sui coefficienti, danno

\[
\|x\|_4^2=\|x^*x\|_2\le\|\widetilde f*f\|_{\ell^2}
\le\|f\|_{\ell^{4/3}}^2,
\]

dove f̃ è f riflessa. Per N≥1, Hölder sui coefficienti con |k|≤N e su quelli con |k|>N dà

\[
\|f\|_{4/3}\le C\left(N^{1/2}\|f\|_2+
                    N^{-1/2}\||k|f(k)\|_2\right).
\tag{3.2}
\]

Infatti il primo insieme contiene al più CN² punti; per il secondo si usa Σ_{|k|>N}|k|^(−4)≤CN^(−2), valido anche restringendo la somma al rettangolo finito. Per x≠0 scegliamo N=max(1,|||k|f||₂/||f||₂). Ne segue ||f||_(4/3)²≤C||f||₂(||f||₂+|||k|f||₂). La stima (1.3) conclude. Per x=0 è immediata. Non è stata usata una disuguaglianza Sobolev con una costante dipendente dalla dimensione matriciale. □

### Lemma 3.2 — Differenze covarianti

Fissato un riferimento c della sezione 2, poniamo sul corner

\[
\beta_i(x)=c_i\alpha_i(x)c_i^*=C_i\alpha_i(x)C_i^*,\quad
D_i=(\beta_i-I)/h_i,\quad D_i^\dagger=(\beta_i^{-1}-I)/h_i.
\]

Le βᵢ sono automorfismi traciali del corner; Dᵢ† è l'aggiunto Hilbertiano di Dᵢ. Se ||Cᵢ−1||∞≤Mhᵢ, allora

\[
\|D_i x-\Delta_i x\|_s\le 2M\|x\|_s,\qquad 1\le s\le\infty.
\tag{3.3}
\]

#### Dimostrazione

Tracialità e supporti danno τ(cᵢαᵢ(x)cᵢ*)=τ(x). Per (3.3), sottraiamo αᵢ(x) da Cᵢαᵢ(x)Cᵢ* e separiamo i due fattori Cᵢ−1, Cᵢ*−1. Le unità ambientali agiscono isometricamente in Lˢ. □

Per una coppia a=(a₁,a₂), scriviamo

\[
A^2=\sum_i\|a_i\|_2^2,\qquad X^2=\sum_{i,k}\|D_i a_k\|_2^2.
\]

Da (3.1), (3.3), Hölder e l'isometria L⁴ delle βᵢ segue

\[
\|a_1\beta_1(a_2)-a_2\beta_2(a_1)\|_2\le C A(X+A).
\tag{3.4}
\]

Ad esempio ogni prodotto è al più ||a₁||₄||a₂||₄; la somma è controllata dalle due norme L⁴ al quadrato. Tutte le costanti sono uniformi nella famiglia di riferimenti fissata.

## 4. Gauge minimizzante e identità di Hodge

### Lemma 4.1 — Condizione di Coulomb esatta e difetto simmetrico

Scriviamo uᵢ=gᵢcᵢ con gᵢ=uᵢcᵢ* unitaria del corner. Minimizziamo sul gruppo unitario finito

\[
\Phi(v)=\sum_i h_i^{-2}\|v g_i\beta_i(v^*)-e\|_2^2.
\tag{4.1}
\]

Il minimo esiste. Dopo questa gauge, per aᵢ=(gᵢ−e)/hᵢ,

\[
\sum_iD_i^\dagger\operatorname{skew}(a_i)=0,\qquad
\left\|\sum_iD_i^\dagger a_i\right\|_2\le b_j A X,
\quad b_j\to0.
\tag{4.2}
\]

#### Dimostrazione

Compattezza del gruppo e continuità danno l'esistenza. Traslando il minimizzatore all'identità, variamo v=exp(tz), z*=−z. Poiché ||g−e||₂²=2τ(e)−2Re τ(g), la derivata di (4.1) è, a un fattore reale non nullo vicino,

\[
\operatorname{Re}\tau\left(z\sum_i
                 \frac{g_i-\beta_i^{-1}(g_i)}{h_i^2}\right).
\]

L'annullamento per ogni z antiautoaggiunto equivale all'annullamento della parte antiautoaggiunta della somma. Poiché Dᵢ† commuta con *, questo è il primo enunciato di (4.2).

L'unitarietà dà esattamente aᵢ+aᵢ*=−hᵢaᵢ*aᵢ. Perciò

\[
\sum_iD_i^\dagger a_i=-\tfrac12\sum_i h_iD_i^\dagger(a_i^*a_i).
\]

La regola del prodotto all'indietro dà

\[
D_i^\dagger(a_i^*a_i)=
D_i^\dagger(a_i^*)\,\beta_i^{-1}(a_i)+a_i^*D_i^\dagger a_i.
\]

Poiché ||Dᵢ†a||₂=||Dᵢa||₂, si ottiene

\[
\left\|\sum_iD_i^\dagger a_i\right\|_2
\le\sum_i h_i\|a_i\|_\infty\|D_i a_i\|_2
\le N_j\max_i h_i\, A X.
\]

Possiamo prendere bⱼ=Nⱼmax hᵢ=2πmax(pⱼ^(−1/2),√pⱼ/qⱼ)→0. Nessuna derivata della gauge è stata assunta limitata. □

### Lemma 4.2 — Hodge con commutatore controllato

Se ||(P(c)−ζe)/H||∞≤R, con |ζ|=1, allora

\[
X\le \|D_1a_2-D_2a_1\|_2+
       \|D_1^\dagger a_1+D_2^\dagger a_2\|_2+C\sqrt R\,A.
\tag{4.3}
\]

#### Dimostrazione

Moltiplicando i link si verifica

\[
\beta_1\beta_2=\operatorname{Ad}(P(c))\,\beta_2\beta_1.
\tag{4.4}
\]

Da questa identità,

\[
\beta_1^{-1}\beta_2=
\operatorname{Ad}(\beta_1^{-1}(P(c)^*))\,\beta_2\beta_1^{-1}.
\]

Per un'unitaria W, ||Ad(W)−I||_(2→2)≤2||W−ζe||∞. La moltiplicazione per una fase scalare non cambia Ad(W). Dividendo per h₁h₂ segue

\[
\|[D_1^\dagger,D_2]\|_{2\to2}\le2R.
\tag{4.5}
\]

Per evitare un'ambiguità di convenzione, espandiamo le norme usando temporaneamente (x,y)=τ(x*y), lineare nella seconda variabile. Questo non cambia alcuna norma né alcuna parte reale rispetto alla convenzione opposta. Ogni Dᵢ è normale, essendo un polinomio di un'unitaria Hilbertiana, e ||Dᵢ†x||₂=||Dᵢx||₂. Quindi

\[
\begin{aligned}
&\|D_1a_2-D_2a_1\|_2^2+
 \|D_1^\dagger a_1+D_2^\dagger a_2\|_2^2\\
&\qquad=X^2+2\operatorname{Re}(a_1,[D_1,D_2^\dagger]a_2).
\end{aligned}
\tag{4.6}
\]

Il commutatore in (4.6) è controllato da (4.5), per aggiunzione. Il valore assoluto dell'ultimo termine è al più 2R A². Ne segue X²≤||curl a||₂²+||div a||₂²+2R A², da cui (4.3). □

## 5. Identità della plaquette e controllo non lineare

Poniamo Z=g₁β₁(g₂), W=g₂β₂(g₁). Sono unitari nel corner. Il prodotto dei link nelle due direzioni dà

\[
P(u)W=ZP(c).
\tag{5.1}
\]

Infatti u₁α₁(u₂)=Z c₁α₁(c₂) e u₂α₂(u₁)=W c₂α₂(c₁); moltiplicando il primo per l'aggiunto del secondo si ottiene P(u)=ZP(c)W*.

Definiamo Dcal=(Z−W)/H. Allora

\[
\mathcal D=Q(u)W-ZQ(c)
=D_1a_2-D_2a_1+a_1\beta_1(a_2)-a_2\beta_2(a_1).
\tag{5.2}
\]

La seconda uguaglianza segue espandendo gᵢ=e+hᵢaᵢ: i termini lineari divisi per H sono (β₁(a₂)−a₂)/h₁−(β₂(a₁)−a₁)/h₂.

Due conseguenze, con usi diversi, sono:

\[
\|\mathcal D\|_2\le\sqrt{\mathrm{YM}_j(u)}+\|Q(c)\|_2;
\tag{5.3}
\]

e, sottraendo κⱼe e usando 1+Hκⱼ=λⱼ,

\[
\boxed{\lambda_j\mathcal D=
 (Q(u)-\kappa_je)W-Z(Q(c)-\kappa_je).}
\tag{5.4}
\]

In particolare, dalla sezione 2 e da (1.6),

\[
\|\mathcal D\|_2\le C\sqrt{E_j}+C\rho_j.
\tag{5.5}
\]

La (5.4) è esatta e non assume gᵢ vicino a e in norma operatore. Il termine scalare non va eliminato prima di usare Z−W=H Dcal.

## 6. Primo risultato: compattezza sul sottolivello piccolo fissato

### Teorema 6.1

Esistono ε*>0, C e j₀, dipendenti dalla classe fissa, da θ e dalle frame, tali che ogni campo ammissibile con Eⱼ(u)≤ε*, j≥j₀, ammette una gauge nella quale i potenziali polari soddisfano

\[
\sum_i\|A_i^{\mathrm{pol}}\|_{H^1_j}\le C.
\tag{6.1}
\]

Ogni successione in questo sottolivello ha, dopo gauge e sottosuccessione, potenziali convergenti fortemente in coefficienti L² a potenziali H¹ di una connessione hermitiana. Vale il liminf della Yang–Mills. Non si richiede Eⱼ→0 e non si conclude convergenza forte H¹ in questo teorema.

#### Dimostrazione

Dalla stabilità e dal lemma 2.1 scegliamo una gauge iniziale e tⱼ tali che, relativamente a cⱼ(tⱼ),

\[
A\le C_s E_j^{1/4}+\eta_j.
\tag{6.2}
\]

Tutti gli infimi necessari sono raggiunti in dimensione finita: si minimizza su gruppi e insiemi di minimi compatti. Applichiamo poi la minimizzazione (4.1), mantenendo fisso cⱼ(tⱼ). Il valore A non aumenta, quindi (6.2) rimane valido.

Usiamo (4.3) con ζ=1 e R=||Q(c)||∞, uniformemente limitato. Le (3.4), (4.2), (5.2), (5.3) danno

\[
X\le \sqrt{\mathrm{YM}_j(u)}+C+C A+C A^2+(C A+b_j A)X.
\tag{6.3}
\]

Fissiamo δ>0 tanto piccolo che Cδ≤1/4. Scegliamo ε*≤1 tale che C_s(ε*)^(1/4)≤δ/2; poi j₀ tale che ηⱼ≤δ/2 e bⱼδ≤1/4. Le scelte sono uniformi in u e t. Il coefficiente di X a destra è al più 1/2, quindi si assorbe. Poiché μⱼ resta limitato ed Eⱼ≤ε*, il lato restante è uniformemente limitato. Dunque X≤C.

Da (3.3) segue Σ||Δᵢaₖ||₂≤C(X+A)≤C. Per passare alla carta polare, usiamo cᵢ=(e+hᵢbᵢ)wᵢ e

\[
A_i^{\mathrm{pol}}=a_i+b_i+h_i a_i b_i.
\tag{6.4}
\]

Le norme operatore di bᵢ e Δₖbᵢ sono uniformemente limitate. La regola

\[
\Delta_k(xy)=\Delta_k(x)\alpha_k(y)+x\Delta_k(y)
\]

controlla ogni derivata del prodotto in (6.4), senza usare un'immersione H¹→L∞. Ne segue (6.1).

Per la compattezza, (1.4) dà una coda uniforme

\[
\sum_{|k|>N}\|\widehat A_i^{\mathrm{pol}}(k)\|_{\mathrm{HS}}^2\le C/N^2.
\tag{6.5}
\]

Ogni finestra fissata è finito-dimensionale. Una diagonale e (6.5) danno convergenza forte degli array in ℓ². Fatou sulle somme pesate mostra che il limite appartiene a H¹.

I supporti eⱼAᵢeⱼ=Aᵢ passano al limite, perché eⱼ converge in ℓ¹ pesata e la convoluzione è continua ℓ¹×ℓ²→ℓ². Il difetto di antiautoaggiunzione è

\[
A_i^{\mathrm{pol}}+(A_i^{\mathrm{pol}})^*
=-h_i(A_i^{\mathrm{pol}})^*A_i^{\mathrm{pol}}.
\]

Per (3.1) il lato destro tende a zero in L², essendo al più hᵢ||Aᵢ||₄². Anche l'aggiunzione passa al limite in coefficienti: sulle finestre fissate le fasi convergono, e le code ℓ² sono uniformemente piccole. Il limite è dunque antiautoaggiunto nel corner Π e definisce una connessione hermitiana H¹. Il teorema `thm:YML2Liminf`, applicabile alla convergenza forte L² ottenuta, conclude

\[
\mathrm{YM}_\theta(A)\le\liminf_j\mathrm{YM}_j(u_j).
\]

Non si è supposto alcun controllo iniziale sulle derivate dei campi o delle gauge. □

## 7. Secondo risultato: stabilità H¹ e quasi-minimizzatori

### Teorema 7.1 — Stabilità H¹ rispetto ai riferimenti lisci

Restringendo ε* e aumentando j₀ se necessario, esiste εⱼ→0 indipendente dal campo u tale che per Eⱼ(u)≤ε* si possono scegliere una gauge e tⱼ∈T con

\[
\left(\sum_i\|A_i^{\mathrm{pol}}-b_{i,j}(t_j)\|_{H^1_j}^2\right)^{1/2}
\le C E_j(u)^{1/4}+\epsilon_j.
\tag{7.1}
\]

Se la classe è primitiva, il termine E^(1/4) si sostituisce con √E. Il resto εⱼ dipende dalla discretizzazione e dal confronto dei riferimenti con minimi esatti. Non gli viene attribuito un tasso numerico.

#### Dimostrazione

Usiamo la medesima gauge minimizzante del teorema 6.1 e (6.2). Ora in (4.3) scegliamo ζ=λⱼ, quindi R≤ρⱼ. Combinando (3.4), (4.2), (5.5), otteniamo

\[
X\le C(\sqrt{E_j}+\rho_j+A^2+\sqrt{\rho_j}A)
                  +(CA+b_jA)X.
\tag{7.2}
\]

Le scelte uniformi del teorema precedente consentono ancora l'assorbimento. Con A≤C E^(1/4)+ηⱼ,

\[
A^2\le C\sqrt E+C\eta_j^2,\qquad
\sqrt{\rho_j}E^{1/4}\le(\rho_j+\sqrt E)/2,\qquad
\sqrt{\rho_j}\eta_j\le(\rho_j+\eta_j^2)/2.
\]

Pertanto

\[
\boxed{X\le C(\sqrt{E_j}+\rho_j+\eta_j^2).}
\tag{7.3}
\]

Per (3.3), le derivate ambientali soddisfano ||Δa||₂≤C(X+A). La (6.4) e la regola del prodotto danno

\[
\|A^{\mathrm{pol}}-b_j(t_j)\|_{H^1_j}\le C(A+X).
\tag{7.4}
\]

Per E≤ε*≤1, √E≤E^(1/4). Possiamo dunque prendere, dopo aver aumentato C,

\[
\epsilon_j=C(\eta_j+\rho_j+\eta_j^2).
\tag{7.5}
\]

Nella classe primitiva A≤C√E+ηⱼ. Allora A²≤C E+Cηⱼ² e, per ρⱼ≤1, √ρⱼ√E≤√E. La stessa argomentazione dà (7.1) con √E. □

### Teorema 7.2 — Convergenza forte H¹ dei quasi-minimizzatori

Se Eⱼ(uⱼ)→0, esistono gauge finite e una sottosuccessione per cui i potenziali polari convergono fortemente in coefficienti H¹ a un minimo liscio. Le curvature dei campi così trasformati convergono fortemente in coefficienti L² alla sua curvatura scalare. Sono comprese tutte le classi fisse positive, nonprimitive e con caratteri coincidenti.

#### Dimostrazione

Per j grande Eⱼ≤ε*. Dal teorema 7.1,

\[
\|A_j^{\mathrm{pol}}-b_j(t_j)\|_{H^1_j}\to0.
\tag{7.6}
\]

Estraiamo tⱼ→t dal compatto T. Il lemma 2.1 dà convergenza forte dei coefficienti bⱼ(tⱼ) in H¹ al potenziale b(t) del minimo liscio descritto lì. Questa convergenza non è solo puntuale in Fourier: un controllo uniforme ℓ¹ con peso di ordine maggiore di 1 controlla le code H¹, mentre i coefficienti su ogni finestra convergono. La disuguaglianza triangolare con (7.6) prova la conclusione sui potenziali.

Per le curvature non si deduce la convergenza da un principio informale di continuità non lineare. Si usa direttamente

\[
\|Q(u_j)-\kappa_je_j\|_2\le C\sqrt{E_j}\to0.
\tag{7.7}
\]

La gauge coniuga Q e lascia κⱼeⱼ scalare nel corner, quindi (7.7) resta vera dopo tutte le gauge impiegate. Poiché eⱼ→Π in coefficienti L² e κⱼ→iν/(2πr), il limite è iνΠ/(2πr). Questo è precisamente F(b(t)). Non vi è un difetto residuo di energia nelle alte frequenze.

I parametri sono semplicemente ordinati in un vettore di 2g coordinate prima di estrarre la sottosuccessione. Nessun denominatore contiene una differenza fra due caratteri. Non occorre scegliere autovettori continui quando i caratteri collidono. □

### Teorema 7.3 — Recupero H¹ mediante minimi esatti

Ogni connessione liscia minimizzante ammette una successione di minimi finiti esatti i cui potenziali polari convergono fortemente in coefficienti H¹ a quel rappresentante.

#### Dimostrazione

Consideriamo prima un rappresentante b(t) della famiglia normale. Fissiamo i suoi parametri t e i minimi esatti Fⱼ(t) della (2.10). La loro distanza riscalata L² da cⱼ(t) è ≤ηⱼ. Minimizziamo (4.1) con questo riferimento **fisso** cⱼ(t), senza selezionare un diverso parametro tramite la stabilità.

Nel ragionamento della sezione 7 abbiamo ora Eⱼ=0 e A≤ηⱼ. Dalla (7.2), assorbendo,

\[
X\le C(\rho_j+\eta_j^2+\sqrt{\rho_j}\eta_j)\to0.
\]

La gauge non cambia l'essere un minimo esatto. La (7.4) prova la convergenza H¹ al riferimento prescritto.

Ogni altro rappresentante liscio minimizzante si ottiene mediante una gauge liscia z del corner. Costruiamo gauge finite zⱼ con convergenza pesata delle differenze: comprimiamo la periodizzazione di z nel corner e prendiamo il suo fattore polare. Per j grande i due difetti rispetto a eⱼ sono piccoli in ogni ordine pesato fissato; la serie binomiale controlla il fattore polare e le sue differenze. È la costruzione del lemma `lem:YMGaugeLift` applicata a una gauge liscia.

Per esplicitare la continuità in H¹, se uᵢ=(e+hᵢAᵢ)wᵢ, poniamo

\[
T_{i,j}=z_jw_i\alpha_i(z_j^*)w_i^*.
\]

Il potenziale trasformato è esattamente

\[
A'_{i,j}=z_j A_{i,j}z_j^*T_{i,j}+(T_{i,j}-e_j)/h_i.
\tag{7.8}
\]

Tᵢ,ⱼ→eⱼ e il quoziente nell'ultimo termine convergono negli ordini pesati necessari, per l'espansione polare e le differenze di zⱼ; il limite di quel quoziente è zδᵢ(z*)Π. La moltiplicazione per coefficienti con norme ℓ¹ e prime differenze uniformi è limitata in H¹, come segue dalla regola del prodotto e da (1.3). Applicando (7.8) prima al potenziale recuperato e poi al riferimento liscio, la loro differenza H¹ tende a zero. Il riferimento trasformato converge alla gauge prescritta di b(t). Ogni campo finito rimane un minimo esatto. □

## 8. Enunciato complessivo consigliato

### Teorema — Compattezza locale e approssimazione forte dei minimi

Nel modello della Parte IX, per θ irrazionale e ogni classe fissa (m,ν) con m+νθ>0, esistono ε*>0, C e j₀ tali che:

1. **Sottolivello fisso.** Ogni successione ammissibile con Eⱼ≤ε* ammette gauge finite con potenziali uniformemente limitati in coefficienti H¹. Da ogni tale successione si estrae una sottosuccessione convergente fortemente in coefficienti L² a una connessione hermitiana H¹; vale il liminf dell'energia.
2. **Stabilità H¹ locale.** Nelle stesse gauge, scegliendo opportunamente un riferimento liscio cⱼ(tⱼ), la distanza H¹ fra i potenziali è ≤CEⱼ^(1/4)+εⱼ, εⱼ→0 uniformemente nei campi del sottolivello. Nella classe primitiva è ≤C√Eⱼ+εⱼ.
3. **Quasi-minimizzatori.** Se Eⱼ→0, si può estrarre una sottosuccessione convergente fortemente in coefficienti H¹ a un minimo liscio. Le curvature convergono fortemente in coefficienti L².
4. **Minimi esatti.** Ogni minimo liscio è recuperato in questa topologia H¹ mediante minimi finiti esatti.

La dimostrazione consiste nei teoremi 6.1 e 7.1–7.3. La seconda versione rafforza la prima sul sottoinsieme dei quasi-minimizzatori, ma non elimina il punto 1.

### Cosa non afferma questo teorema

- Non afferma compattezza modulo gauge su ogni sottolivello YMⱼ≤M arbitrario. Il termine CA X nella (6.3) richiede piccolezza di A; la presente prova la ottiene dall'eccesso piccolo.
- Non afferma convergenza forte H¹ di ogni successione nel sottolivello fissato. Senza Eⱼ→0, o un'altra ipotesi che elimini il difetto delle derivate, dal controllo H¹ segue solo la compattezza forte L².
- Non controlla le derivate delle gauge rispetto ai campi originali. Controlla i potenziali dopo gauge.
- Non rende uniforme la costante al crescere della classe topologica o della molteplicità.
- Non dimostra ottimalità degli esponenti 1/4 o 1/2, né un tasso per εⱼ.
- Non è un teorema di propinquità di secondo ordine e non usa tale oggetto.
- Non classifica implicitamente tutti i minimi deboli H¹: il recupero esatto riguarda i rappresentanti lisci, mentre il limite liscio dei quasi-minimizzatori è identificato tramite la famiglia esplicita di riferimenti.

## 9. Controllo separato dei possibili punti di rottura

Questa sezione registra il controllo logico della dimostrazione, non un insieme di test numerici presentati come prova.

| Possibile errore | Verifica svolta nel testo |
|---|---|
| Trattare cᵢ come unitaria ambientale vicina a 1 | La sezione 2 costruisce Cᵢ esplicitamente; cᵢ ha soltanto i supporti di un link. |
| Perdere la derivata della frame rettangolare | Formula esatta (2.5), con Δᵢ(vⱼ*), e limite Vδᵢ(V*)Π. |
| Introdurre h₁/h₂ nei resti della plaquette | Identità (2.8), con differenze trasversali controllate. |
| Usare solo convergenza dell'energia del riferimento | (2.1) usa consistenza in coefficienti ℓ¹ e covarianza esatta (2.9). |
| Confondere Coulomb della parte skew con Coulomb completo | Il difetto simmetrico è mantenuto e stimato nella (4.2). |
| Usare H¹→L∞ in dimensione due | Non usato. Il solo controllo L∞ del campo è quello finito (1.2), sempre accompagnato da hᵢ. |
| Usare differenze centrate con zeri di Nyquist | Si usano differenze avanti, con la stima uniforme (1.3). |
| Applicare Hodge come se β₁,β₂ commutassero | (4.4)–(4.6) conservano il commutatore e ne misurano il difetto scalare. |
| Eliminare troppo presto la curvatura scalare | (5.4) conserva λⱼDcal, derivato da 1+Hκⱼ=λⱼ. |
| Assumere gᵢ−e piccolo per giustificare (5.4) | L'identità usa solo prodotti unitari; nessuna espansione inversa. |
| Dedurre forte H¹ dalla sola limitatezza H¹ | Prima si prova X→0 rispetto al riferimento; poi (7.6) e la convergenza H¹ del riferimento. |
| Scegliere nuovi parametri durante il recupero prescritto | Nella prova 7.3 t resta fisso durante la minimizzazione della gauge. |
| Richiedere separazione dei caratteri | Nessuna stima divide per differenze di caratteri; la copertura usa il compatto dei parametri e la classificazione con molteplicità. |
| Tralasciare il modulo libero | Se ν=0, il blocco primitivo è libero di rango uno, λⱼ=1 e la costruzione usa la connessione piatta; le formule restano valide. |
| Trasformare questi argomenti in un audit di tutti gli input | Gli input sono dichiarati nella sezione 0; la nota non ripete l'audit dei capitoli che li provano. |

Prima dell'eventuale inserimento nel libro, occorre integrare i lemmi nuovi con label interne, aggiornare esplicitamente la portata del capitolo 96 e del registro delle dimostrazioni, e rimuovere soltanto le frasi che escludono H¹ per i quasi-minimizzatori. La domanda sulla compattezza globale a energia limitata deve restare aperta.
