# Parte IX — Minimi deboli H¹ e recupero mediante minimi finiti esatti

## Stato e uso della nota

Questa è una **nota di lavoro separata dal libro**. Formula e sviluppa il passaggio discusso in chat: togliere la richiesta di liscezza dal rappresentante continuo minimizzante nel teorema di recupero della Parte IX. È scritta per poter essere verificata e, se approvata, accostata alla nota `COMPATTEZZA_GAUGE_H1_PARTE_IX.md` sul repository.

**Stato:** argomento proposto, condizionato ai risultati del libro elencati sotto. Le dipendenze non sono ricertificate qui. In particolare, la conclusione di recupero forte H¹ dell'ultima sezione dipende anche dal Teorema 7.3 della nota sulla compattezza di gauge, che è a sua volta ancora da verificare integralmente. Non si dichiara novità bibliografica mondiale.

Per il confronto: il sorgente `C_-algebras.tex` al commit `0c2febcb171c83678f84ad4e725fdd867af096c5` contiene il blocco Yang–Mills della Parte IX; la nota separata sulla compattezza H¹ è nel commit `ff56ec6ce7fa9a6c1b71dbe1a02e4801babaaf6c`. I riferimenti matematici qui usano le **label**, non numeri di riga che potrebbero cambiare. L'idea di usare la compattezza delle gauge finite era già stata indicata come possibile estensione nel precedente audit della Parte IX; qui viene sviluppata come argomento, non rivendicata come scoperta bibliografica.

## 1. Dati, convenzioni e dipendenze

Fissiamo `θ ∈ (0,1) \ Q` e una classe `(m,ν) ∈ Z²` di dimensione di traccia

\[
r=m+\nu\theta>0,\qquad g=\gcd(|m|,|\nu|).
\]

In particolare `g ≥ 1`. Prendiamo gli approssimanti `p_j/q_j` fra i **convergenti** di `θ`, per restare nel perimetro sicuro delle verifiche precedenti, e i modelli, le proiezioni `e_j`, i passi `h_{i,j}`, i trasporti polari `w_{i,j}` e la proiezione continua `Π` della Parte IX. I coefficienti Fourier finiti sono presi su rappresentanti centrati ed estesi per zero a `Z²`. Le norme traciali sulle matrici usano `Tr_b ⊗ τ_j`, con `b` fissato.

Indichiamo con

\[
\mathcal C=\{a=(a_1,a_2):a_i\in\Pi H^1(M_b(A_\theta))\Pi,\ a_i^*=-a_i\}
\]

lo spazio dei potenziali H¹ della Parte IX, dotato della topologia forte L² relativa, e con

\[
\mathcal G^2=U(\Pi H^2(M_b(A_\theta))\Pi)
\]

il gruppo di gauge del libro. Nella parametrizzazione inversa la sua azione è

\[
(v\cdot a)_i=v a_i v^*+v\,\Pi\delta_i(v^*)\Pi .
\tag{1.1}
\]

Si usano, **nelle loro esatte ipotesi e portate**, i seguenti risultati preesistenti:

1. `prop:YMH1Recovery`: per ogni `a ∈ C` esistono campi finiti ammissibili i cui potenziali convergono fortemente in coefficienti L² ad `a` e le cui azioni convergono a `YM_θ(a)`.
2. `cor:YMVariationalConclusion` e `thm:YMExactFiniteMinimum`: i minimi finiti `μ_j` convergono al minimo continuo `μ_θ=ν²/(4π²r)`; il limite è davvero il minimo sul dominio H¹ dichiarato.
3. `thm:YMAllClassQuasiMinCompactness`: per ogni sequenza con `YM_j−μ_j → 0` esistono una sottosuccessione e gauge finite per cui i potenziali convergono fortemente in L² a un minimo **liscio**. Ogni minimo liscio ha recupero L² mediante minimi finiti esatti.
4. `lem:YMGaugeLift`: ogni gauge `z ∈ G²` ammette gauge finite che trasportano il limite L² nella gauge `z`; i campi restano ammissibili e l'azione è gauge-invariante.
5. `prop:YMGaugeClosedOrbits`, le stime `H¹ ↪ L⁴`, la densità delle gauge lisce in `G²`, la moltiplicazione per coefficienti lisci e la regolarità di Fourier dichiarate nel libro.
6. La convergenza Fourier pesata delle proiezioni, la comparabilità uniforme dei simboli delle differenze in avanti e l'espansione polare di `w_{i,j}`. La classificazione liscia dei minimi e la sua topologia sono quelle di `thm:YMArbitraryProjectiveModuli` e dei risultati richiamati nella sua dimostrazione.

Per la successiva estensione H¹ forte si assume inoltre il **Teorema 7.3** della nota `COMPATTEZZA_GAUGE_H1_PARTE_IX.md`: ogni minimo continuo liscio è recuperato fortemente in coefficienti H¹ mediante minimi finiti esatti. Tale dipendenza non viene usata per la conclusione L² del teorema seguente.

## 2. Teorema: regolarità modulo gauge dei minimi H¹

**Teorema 2.1 — Minimi deboli e minimi lisci.** Assumendo le dipendenze 1–6, ogni minimo `a ∈ C` della Yang–Mills continua è gauge-equivalente, tramite un elemento di `G²`, a un minimo liscio. Ogni tale `a` è inoltre limite forte in coefficienti L² di una successione di **minimi finiti esatti**.

La dimostrazione usa il seguente lemma di confronto, scritto separatamente perché è il punto che impedisce di confondere la convergenza di due rappresentanti con l'equivalenza delle loro gauge limite.

### Lemma 2.2 — Compattezza delle gauge tra due successioni convergenti

Supponiamo che due successioni di campi finiti, entrambe scritte nella carta polare della stessa proiezione `e_j`, abbiano potenziali `A_j` e `B_j` con

\[
I_jA_j\longrightarrow a,\qquad I_jB_j\longrightarrow b
\quad\text{fortemente in coefficienti }L^2,
\tag{2.1}
\]

dove `a,b ∈ C`. Supponiamo che il secondo campo sia ottenuto dal primo mediante una gauge finita `v_j ∈ U(e_j M_b(B_j)e_j)`, nella convenzione inversa del libro. Allora, dopo estrazione, esiste `v ∈ G²` tale che

\[
b=v\cdot a.
\tag{2.2}
\]

**Dimostrazione.** Ponga

\[
\beta_{i,j}(x)=w_{i,j}\alpha_i(x)w_{i,j}^*,\qquad
D_{i,j}x=\frac{\beta_{i,j}(x)-x}{h_{i,j}}
\]

sul corner. La formula esatta di trasformazione del potenziale e la moltiplicazione a destra per `β_{i,j}(v_j)` danno

\[
D_{i,j}v_j=v_jA_{i,j}-B_{i,j}\beta_{i,j}(v_j).
\tag{2.3}
\]

Le gauge e le loro immagini tramite `β_{i,j}` sono unitarie nei corner. Da (2.1) e dall'invarianza tracialmente della norma L² segue quindi

\[
\sup_j\left(\|v_j\|_2+\sum_i\|D_{i,j}v_j\|_2\right)<\infty.
\tag{2.4}
\]

Per l'espansione polare e il controllo pesato delle proiezioni,

\[
\|w_{i,j}-1\|_\infty\le C h_{i,j}.
\]

Pertanto, per un elemento del corner,

\[
\|\Delta_i v_j-D_{i,j}v_j\|_2\le C\|v_j\|_2.
\tag{2.5}
\]

Sui rappresentanti centrati vale `|exp(i k_i h_{i,j})−1|/h_{i,j} ≥ 2|k_i|/π`. Le (2.4)–(2.5) forniscono un bound uniforme delle norme H¹ degli array di `v_j`. Le code L² fuori da `|k|≤N` sono quindi uniformemente `O(N⁻²)` per i **quadrati** delle norme. Per estrazione diagonale sulle finestre finite,

\[
I_jv_j\longrightarrow v\quad\text{fortemente in coefficienti }L^2,
\qquad v\in H^1.
\tag{2.6}
\]

Giustifichiamo il passaggio ai prodotti, che avviene fra algebre con parametri diversi. Per fattori con array convergenti fortemente in L², la tracialità e Hölder danno controllo L¹ dei prodotti. Si approssimano entrambi i fattori con finestre Fourier finite: su ciascuna finestra, per `j` grande non c'è avvolgimento e le fasi dei prodotti convergono; l'errore delle code si controlla con Cauchy–Schwarz. Lo stesso vale per gli aggiunti. Applicando questo argomento contro monomi di prova fissi a `v_j^*v_j=e_j` e `v_jv_j^*=e_j`, e usando la convergenza pesata di `e_j`, otteniamo

\[
v^*v=vv^*=\Pi.
\tag{2.7}
\]

Il limite è quindi unitario nel corner del completamento di von Neumann e ha norma operatore al più uno. I supporti `v_j=e_jv_je_j` passano nello stesso modo al limite: `v=ΠvΠ`.

Per identificare la derivata, usiamo l'espansione del trasporto polare

\[
w_{i,j}=1+h_{i,j}[e_j,\Delta_i e_j]+O(h_{i,j}^2)
\]

con controllo uniforme dei coefficienti richiesti. Integrando per parti contro un test Fourier a supporto finito, la convergenza pesata di `e_j` e (2.6) identificano il limite distribuzionale di `D_{i,j}v_j` con

\[
\delta_i v+[[\Pi,\delta_i\Pi],v]=\Pi\delta_i(v)\Pi.
\tag{2.8}
\]

L'ultima uguaglianza si verifica inserendo `v=ΠvΠ` e `Π(δ_iΠ)Π=0`. Il membro destro di (2.3) converge contro test limitati a `va_i−b_iv`, usando nuovamente troncamento Fourier e Hölder L²×L²→L¹. Segue

\[
\Pi\delta_i(v)\Pi=va_i-b_iv.
\tag{2.9}
\]

Ora `a_i,b_i ∈ H¹ ⊂ L⁴`, mentre `v` è limitato. Il membro destro di (2.9) è in L⁴. Per un elemento del corner,

\[
\delta_i v=(\delta_i\Pi)v+\Pi\delta_i(v)\Pi+v\delta_i\Pi,
\tag{2.10}
\]

quindi `δ_i v ∈ L⁴`. Derivando (2.9) in senso distribuzionale, le derivate seconde sono combinazioni di termini del tipo

\[
(\delta v)a,\quad v\delta a,\quad (\delta b)v,\quad b\delta v,
\]

e di termini con fattori lisci costruiti da `Π`. Tutti appartengono a L², usando Hölder L⁴×L⁴→L² e la limitatezza di `v`. Le regole distributive sono quelle giustificate per regolarizzazione di calore nella dimostrazione di `prop:YMGaugeClosedOrbits`. Dunque `v∈H²`. L'equazione (2.9), insieme a (2.7), è equivalente a `b=v·a` nella convenzione (1.1). Questo prova il lemma. □

**Punto da controllare nell'integrazione nel libro.** Il lemma usa la convergenza dei prodotti traciali fra fibre a parametro variabile e l'espansione polare con le convenzioni Fourier effettive della Parte IX. Queste interfacce sono precisate sopra ma non vengono ricertificate fino alla costruzione delle frame in questa nota.

### Dimostrazione del Teorema 2.1

Sia `a ∈ C` un minimo H¹. Per la dipendenza 1 esistono campi finiti `u_j` con potenziali `A_j → a` fortemente in coefficienti L² e

\[
\operatorname{YM}_j(u_j)\longrightarrow\operatorname{YM}_\theta(a)=\mu_\theta.
\]

Poiché `μ_j → μ_θ`, abbiamo `YM_j(u_j)−μ_j → 0`. Per la dipendenza 3, dopo una sottosuccessione e gauge finite `v_j`, i potenziali trasformati `B_j` convergono fortemente in coefficienti L² a un minimo liscio `b`. Il Lemma 2.2 dà `b=v·a` per qualche `v ∈ G²`. Dunque `a=v*·b`, e ogni minimo H¹ è gauge-equivalente a uno liscio.

Per il recupero esatto, la dipendenza 3 fornisce minimi finiti esatti `f_j` con potenziali convergenti in L² al minimo liscio `b`. Ponga `z=v*`. Il lemma di sollevamento 4 fornisce gauge finite `z_j` tali che i potenziali dei campi trasformati convergano ad `a=z·b`. Le gauge preservano l'azione, quindi i campi trasformati sono ancora minimi finiti **esatti**. □

## 3. Classificazione dello spazio dei minimi H¹

**Corollario 3.1.** Sotto le dipendenze 1–6 e le ipotesi topologiche della classificazione liscia del libro, il quoziente dei minimi H¹ per `G²`, con la metrica L² del libro, è omeomorfo a

\[
\operatorname{Sym}^{g}(\mathbb T^2).
\tag{3.1}
\]

**Dimostrazione.** La suriettività della famiglia normale liscia sul quoziente H¹ segue dal Teorema 2.1 e dalla classificazione dei minimi lisci.

Per l'iniettività occorre verificare che una gauge `H²` non identifichi due classi lisce distinte. Se `a,b` sono lisci e `b=v·a` con `v∈G²`, l'equazione `Πδ_i(v)Π=va_i−b_iv`, insieme a (2.10), esprime tutte le derivate prime di `v` mediante `v` e coefficienti lisci. La moltiplicazione per coefficienti lisci preserva ogni `H^s`; per induzione, da `v∈H²` si ottiene `v∈H^s` per ogni intero `s`. Il teorema di Fourier liscio del libro dà `v` liscia. Le due connessioni erano dunque già equivalenti nella classificazione liscia.

La famiglia normale liscia dipende continuamente dai suoi parametri, anche nella topologia L²; induce quindi una biezione continua da `Sym^g(T²)` al quoziente dei minimi H¹. Il primo spazio è compatto e il secondo è Hausdorff perché il libro lo dota della metrica di quoziente. Una biezione continua da compatto a Hausdorff è un omeomorfismo. Questo passaggio usa la continuità **della parametrizzazione concreta**, non soltanto un'identificazione astratta di insiemi. □

## 4. Rafforzamento condizionale: recupero esatto forte H¹

**Corollario 4.1.** Assumiamo, oltre alle dipendenze 1–6, il Teorema 7.3 della nota `COMPATTEZZA_GAUGE_H1_PARTE_IX.md`. Allora ogni minimo `a ∈ C` è limite forte in coefficienti H¹ di una successione di minimi finiti esatti.

**Dimostrazione.** Per il Teorema 2.1, `a=z·b` per un minimo liscio `b` e una gauge `z∈G²`. Per la densità enunciata in `prop:YMGaugeClosedOrbits` scegliamo gauge lisce `z_n→z` in H². La continuità dell'azione `H² × H¹ → H¹`, ottenuta dalla regola del prodotto, da `H¹ ↪ L⁴` e dalla moltiplicazione per elementi H², dà

\[
z_n\cdot b\longrightarrow z\cdot b=a\quad\text{in }H^1.
\]

Ogni `z_n·b` è un minimo liscio. Per il Teorema 7.3 della nota sulle gauge, per ogni `n` esiste una successione indicizzata da `j` di **minimi finiti esatti** i cui potenziali convergono fortemente in coefficienti H¹ a `z_n·b`. Scegliendo indici crescenti `J_n` che rendono tale errore minore di `1/n` per ogni `j≥J_n`, e usando per `J_n≤j<J_{n+1}` la successione associata a `n`, si ottiene una successione diagonale di minimi esatti che converge fortemente in H¹ ad `a`. □

La conclusione forte H¹ di questo corollario **non** è ricavata dalla sola compattezza L² dei quasi-minimi: dipende esplicitamente dalla stima più forte della nuova nota.

## 5. Perimetro e controlli prima dell'inserimento

- Il teorema tratta **minimi** H¹ di una classe fissa positiva. Non dimostra equicoercività di sottolivelli arbitrari, convergenza di tutti i campi critici, flussi o una propinquità di secondo ordine.
- Il recupero L² del Teorema 2.1 usa i risultati già enunciati nel libro. Il recupero H¹ del Corollario 4.1 usa anche la nota separata; nessuna delle due catene è qui promossa a certificazione indipendente delle Parti VIII–IX.
- Prima dell'eventuale inserimento, verificare uno per uno: le ipotesi degli approssimanti effettivamente ammesse dalle frame; l'espansione polare e i prodotti fra fibre nella prova del Lemma 2.2; la densità delle gauge lisce in H² e le regole distributive del bootstrap; la classificazione liscia, compreso il caso libero e le molteplicità; il Teorema 7.3 se si desidera il recupero H¹.
- Verificare che il TeX corrente coincida, nelle parti usate, con le versioni e le label indicate; ricontrollare segni, lati e convenzioni. La convergenza di un algoritmo o una compilazione non sostituisce queste verifiche.
- Non affermare una priorità scientifica senza una ricerca bibliografica separata. Questo testo non modifica il libro né i registri di prova.
