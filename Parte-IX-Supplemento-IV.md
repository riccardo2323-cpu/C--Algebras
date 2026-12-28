# Parte IX, supplemento IV — Yang–Mills sui veri tori razionali e limite irrazionale

Nota di ricerca sul sorgente `C_-algebras.tex`, 771bc72. I risultati sotto sono proposte di dimostrazione. I riferimenti I, II, III indicano i tre supplementi precedenti. Si distinguono i passaggi diretti dalle conseguenze di risultati ancora da sottoporre a revisione.

## 1. Il problema e le dipendenze

Sia t_j→θ, con t_j=p_j/q_j ridotto nel caso centrale. L'algebra di partenza A_t ha sempre **tutti** gli indici Fourier in ℤ². Per t=p/q non si impongono periodi ai generatori. U^q e V^q sono centrali, non si pongono uguali a 1. Le derivazioni agiscono sui monomi ordinati con moltiplicatori ik₁,ik₂ e la traccia canonica prende il coefficiente zero.

Siano P_t proiezioni lisce in una matrice di taglia fissa, convergenti a P_θ in ogni ℓ¹ pesata. Confrontiamo le connessioni P_t δ+a sui moduli destri P_t A_t^b, con a antihermitiano nel corner. Usiamo la traccia matriciale esterna non normalizzata. Indichiamo con V_t le coppie L² di questo tipo, con X_t il quoziente per le gauge unitarie H¹ della chiusura tracciale e con d_t la distanza orbitale L². L'energia estesa è
\[
 E_t(a)=\|F_t(a)\|_2^2,\qquad
 F_t(a)=P_t[\delta_1P_t,\delta_2P_t]P_t+
 P_t(\delta_1a_2-\delta_2a_1)P_t+[a_1,a_2]_t,
\]
con valore +∞ se la distribuzione non è L². Su tutto lo spazio ambiente comune ℓ² si pone +∞ fuori da V_t. La convergenza di classi significa che esistono rappresentanti convergenti in coefficienti L² a un rappresentante della classe limite.

* I §§2–3 danno un confronto diretto. Per il recupero su tutto il dominio e le gauge H¹ servono le approssimazioni di II §§7–8, non la compattezza globale. La versione sui rappresentanti H¹ si dimostra con i soli strumenti Fourier del libro.
* I §§4–6 trattano gli strati lisci per t vicino a θ irrazionale in (0,1), classe (m,ν) fissata, r(θ)=m+νθ>0 e frame standard. Non richiedono la stima di Nash di II.
* Il §7 usa II §4 per ottenere compattezza uniforme, poi il §8 tratta Palais–Smale. Qui è essenziale che il limite sia irrazionale come nel libro.
* Il §9 trasferisce il teorema di flusso III §5 per qualunque limite reale, senza richiedere II §4. Il §10 precisa cosa si può affermare per gli spazi metrici dei sottolivelli.

Nel caso standard la dipendenza di P_t è precisamente prop:GeneralExplicitParsevalFrame, righe 43349–43364. Per ν=0 si usa il libero. Una proiezione liscia qualsiasi ammette localmente una continuazione. Simmetrizzare la stessa serie Fourier nella nuova fibra, ottenendo d_t, e porre
\[
 P_t=\tfrac12\big[1+(2d_t-1)(1+4(d_t^2-d_t))^{-1/2}\big].
\]
La serie binomiale converge vicino al parametro base in ogni peso fissato perché il difetto tende a zero. La proiezione è liscia per il calcolo funzionale liscio, anche quando si sceglie inizialmente l'intorno al solo peso zero. Infatti le derivate dell'inverso si ottengono derivando l'identità di inversione, poi si integra la risolvente su un contorno spettrale fisso. Questo dà continuità in tutti i pesi sull'intorno ristretto, usando le stime delle derivate per i coefficienti Fourier.

## 2. Continuità dei prodotti e Γ-convergenza

Posto W_k=U^{k₁}V^{k₂}, le identità esatte sono
\[
 W_k W_l=e^{2\pi i t k_2 l_1}W_{k+l},\qquad
 W_k^*=e^{2\pi i t k_1k_2}W_{-k}.
\]
Il secondo segno è positivo perché si riordina V^{-k₂}U^{-k₁}. Per due fattori lisci f,g, fissati come array, segue anche la stima quantitativa
\[
 \|f*_t g-f*_\theta g\|_{\ell^1_s}
 \le 2\pi |t-\theta|\,\|f\|_{\ell^1_{s+1}}\|g\|_{\ell^1_{s+1}},
 \qquad s\ge0.
\]
Basta usare |exp(ix)−exp(iy)|≤|x−y| e la submoltiplicatività dei pesi. Lo stesso argomento per l'involuzione costa due pesi. I prodotti ℓ¹_s×H^s→H^s sono uniformemente continui bilineari per Young. Inoltre H^s×H^s→L² è uniformemente limitato per s>1/2. Si applica la convoluzione ℓ^{4/3}×ℓ^{4/3}→ℓ² alle norme dei coefficienti, poi Hölder pesata come in lem:YMSobolevTools. In ciascun caso il passaggio da parametri fissi a variabili segue troncando entrambi gli array prima di usare la continuità delle fasi.

**Teorema.** Se a_j→a in H¹ in coefficienti, con a_j∈V_{t_j}, allora F_{t_j}(a_j)→F_θ(a) in coefficienti L². Se la convergenza è soltanto forte L² vale
\[
 E_\theta(a)\le\liminf_j E_{t_j}(a_j).
\]
Per ogni a∈V_θ con F_θ(a)∈L² esiste una successione a_j liscia con a_j→a e F_{t_j}(a_j)→F_θ(a) fortemente in L². Quando a∈H¹ si può chiedere a_j→a in H¹. In particolare i funzionali estesi Γ-convergono nella topologia forte L².

**Dimostrazione.** Il caso H¹ segue dalle stime precedenti, anche per il termine di Grassmann. Per il liminf estrarre una sottosuccessione di energia limitata che realizza il liminf finito. I vincoli di corner e involuzione passano per continuità forte. La parte lineare della curvatura converge in H^{-1} per dualità con H¹ e moltiplicazione per le proiezioni lisce convergenti. Per il prodotto di due array L² ogni singolo coefficiente ha norma ≤‖a‖₂‖b‖₂ per Cauchy–Schwarz. Per un indice fissato si possono quindi troncare entrambi gli array con errore uniforme usando la convergenza forte delle code. Segue la convergenza distribuzionale del termine quadratico. Ogni limite debole L² delle curvature ha questi coefficienti, dunque coincide con F_θ(a). La semicontinuità della norma dà il liminf. Se anche le energie convergono al valore limite finito, le curvature convergono fortemente.

Per a∈H¹ usare direttamente
\[
 a_{i,j}=P_{t_j}\operatorname{skew}_{t_j}\Big(\sum_k\widehat a_i(k)W_k^{t_j}\Big)P_{t_j}.
\]
La convergenza H¹ segue per troncamento e i vincoli al limite. Se si vogliono termini lisci, troncare prima e diagonalizzare. Per a soltanto L² con curvatura L² si usa la densità nel grafico della curvatura di II §7 nel solo toro limite. Essa produce a^{(n)} lisci con convergenza simultanea di potenziali e curvature. Applicare la formula a ogni n, scegliendo soglie crescenti J_n oltre le quali i due errori di cambio di fibra sommano meno di 1/n. Usare il termine n per J_n≤j<J_{n+1}. Per valore infinito non c'è vincolo di limsup. □

**Precisazione quantitativa.** Per dati lisci e P_t localmente lipschitziani nelle norme pesate necessarie il recupero per compressione ha errore di curvatura ed energia O(|t−θ|), per la stima sulle fasi e il costo di un peso per derivata. La regolarità parametrica delle finestre standard è trattata nel TeX attorno alle righe 44872–44930. Questa stima non è uniforme sulla palla H¹.

## 3. Gauge, distanze e quoziente

Per gauge liscia v nel corner limite, comprimere la sua serie nella fibra t e prendere il fattore polare. Entrambi i difetti rispetto a P_t tendono a zero in ogni peso fissato, per cui v_t converge con tutte le derivate necessarie. L'azione
\[
 v_t\cdot a_t=v_t a_t v_t^*+v_tD_t^0(v_t^*),\qquad D_{t,i}^0x=P_t\delta_i(x)P_t
\]
converge in L² se a_t converge in L². Per gauge H¹ nel limite usare prima la densità liscia in G¹ di II §8, poi la diagonale. Per H² si usa prop:YMGaugeClosedOrbits. La covarianza sul dominio massimale segue da II §8 mediante densità nel grafico. Di conseguenza il §2 passa al quoziente.

**Lemma metrico.** Se a_j→a e b_j→b in coefficienti L² allora
\[
 d_{t_j}([a_j],[b_j])\longrightarrow d_\theta([a],[b]).
\]
Il limsup segue dal sollevamento appena descritto. Per il liminf scegliere v_j quasi ottimali con errore ≤1/j e porre c_j=v_j·a_j. La successione c_j è limitata in L². L'equazione
\[
 D_{t_j,i}^0 v_j=v_j a_{i,j}-c_{i,j}v_j
\]
limita le derivate compresse in L². Le parti esterne sono (δᵢP_j)v_j+v_jδᵢP_j. Rellich sugli array dà v_j→v forte L² e c_j⇀c debole L² dopo estrazione. L'unitarietà si legge sui coefficienti dei due prodotti per l'argomento L²×L² del §2, che identifica i prodotti L¹ nella chiusura tracciale. L'identità v∗v=vv∗=P implica limitatezza e unitarietà nel corner. Nel prodotto debole-forte contro un test polinomiale il fattore forte traslato converge in L² per troncamento e continuità delle fasi. Si ottiene c=v·a. La semicontinuità dà il liminf. Se entrambe le estremità convergono fortemente a potenziali H¹, la gauge limite è H² per eq:YMGaugeBootstrap. □

Il lemma implica l'unicità della classe limite e consente di confrontare famiglie compatte per il criterio sequenziale, senza fissare una gauge continua al variare del parametro.

## 4. Aritmetica razionale senza cancellazione razionale presupposta

Per i §§4–6 assumere θ irrazionale in (0,1), P_t frame standard di (m,ν). Si considerano i parametri vicini a θ, compresi i razionali.

**Coordinate di un sottoblocco.** Per ogni proiezione liscia Q a parametro t∈(0,1), il numero n=−2πi τ(Q[δ₁Q,δ₂Q]Q) e il numero a=τ(Q)−tn sono interi, con traccia matriciale sottintesa. Per t irrazionale è thm:ChernCoordinatesRotationAlgebra. Per t razionale continuare Q localmente con la formula del §1 verso parametri irrazionali. Le due espressioni convergono per le stime del §2, e gli interi sono chiusi. Per invarianza della traccia di curvatura, prop:YMTraceCurvatureChargeInvariant, si può calcolare n con qualunque connessione compatibile. Le coordinate sono additive. Sulla frame standard valgono (m,ν) per la traccia della frame e la curvatura canonica.

**Parallelismo.** Un critico liscio soddisfa DᵢF=0 per la prima variazione. Lo spazio degli endomorfismi lisci paralleli è finito dimensionale perché le derivate ordinarie si esprimono mediante coefficienti lisci e l'endomorfismo, quindi la palla L² unitaria è precompatta per Rellich. È un'algebra involutiva unitaria nel corner. Le proiezioni spettrali di −iF vi appartengono e sono preservate dalla connessione. Su un blocco di coordinate (a,n) la curvatura è i n/(2π(a+nt)). Il viceversa segue dalla prima variazione. Non serve semplicità dell'algebra per questo passaggio.

**Realizzazione simultanea.** Fissare una partizione in coppie primitive distinte (m_l,n_l) di molteplicità d_l, con somma pesata (m,ν), dimensioni primitive r_l(t)=m_l+n_l t positive al limite. Formare la somma Q_t delle relative frame, inclusa la libera. Al solo parametro θ usare lem:YMIrrationalRotationCancellation per avere V con V∗V=Q_θ e VV∗=P_θ, liscio. Comprimere la serie di V fra P_t e Q_t e correggere polarmente come in lem:YMSmoothFrameTransport, TeX 50300–50350. I due difetti piccoli danno isometrie rettangolari V_t con entrambi i supporti esatti, anche a t razionale. La mappa ξ↦V_tξ preserva il prodotto interno perché V_t∗V_t=Q_t e commuta con entrambe le moltiplicazioni destre per associatività. Trasporta le due connessioni con potenziali
\[
 a_{i,t}'=V_t a_{i,t} V_t^*+V_t\delta_i(V_t^*)P_t,\qquad i=1,2 .
\]
Infatti applicare V_t(Q_t δᵢ+aᵢ)V_t∗ a una sezione P_tξ e usare Leibniz. La curvatura viene coniugata. Non si identifica un modulo razionale per sola uguaglianza di traccia.

Le connessioni canoniche primitive dipendono continuamente in coefficienti lisci. Per la frame di analisi J_t ξ=(⟨g_h(t),ξ⟩)_h il potenziale è la matrice (⟨g_h,∇ᵢ⁰g_k⟩) compressa a destra dalla proiezione di Gram, come segue sviluppando J_t∇ᵢ⁰J_t∗. La continuità è nella proposizione citata al §1. Sul modello di Schwartz per n≠0, r=m+nt,
\[
 R_U f=e^{2\pi i(x-m\alpha/n)} f,\quad
 R_V f=f(x-r/n,\alpha-1),\quad
 \nabla_1^0=(2\pi)^{-1}\partial_x,\quad \nabla_2^0=i n x/r.
\]
I commutatori di ∇₁⁰ con R_U,R_V sono iR_U,0 e quelli di ∇₂⁰ sono 0,iR_V. Il commutatore delle connessioni vale i n/(2πr). Queste identità sono indipendenti dalla razionalità di t.

## 5. Perché la famiglia canonica esaurisce gli strati razionali

Qui serve un argomento aggiuntivo. La realizzazione del §4 da sola non esclude altri critici razionali.

**Lemma di estrazione.** A t=p/q ridotto, ogni blocco liscio di curvatura scalare e coordinate d(m,n), con (m,n) primitiva positiva, si decompone unitariamente e differenzialmente in d copie della connessione canonica primitiva, ciascuna traslata di due costanti immaginarie.

Sia E₀ la copia primitiva e F il blocco assegnato. Lo spazio liscio di mappe rettangolari E₀→F è non nullo. Infatti le rappresentazioni U↦zC, V↦wS per (z,w)∈𝕋², con C e S del lemma YMFiniteBlocks, sono suriettive in M_q poiché gli autovalori di C sono distinti e S li percorre tutti. Il rango dell'immagine di ciascuna proiezione è costante per connessione del toro. La media delle tracce matriciali normalizzate coincide con la traccia canonica sui monomi, quindi i due ranghi sono positivi. In una rappresentazione scegliere una matrice rettangolare che abbia compressione non nulla e sollevarne le entrate con polinomi in U,V. La compressione dà la mappa richiesta.

Su tale spazio porre LᵢT=∇ᵢ^F T−T∇ᵢ⁰. Le Lᵢ sono antisimmetriche per la traccia di T∗S, per compatibilità metrica e integrazione per parti. Commutano poiché le curvature coincidono. La forma Σ‖LᵢT‖₂²+‖T‖₂² è equivalente alla norma H¹ al quadrato sullo spazio compresso. Infatti le parti esterne delle derivate sono determinate dalle due proiezioni e i potenziali sono lisci. La forma è chiusa con immersione compatta in L². Il suo operatore positivo ha quindi autospazi finito-dimensionali e una base di autovettori. Per verificarne la regolarità, completare nell'ambiente con la proiezione ortogonale rettangolare di Hilbert \(\mathsf P(T)=P_F T P_0\). Sul complemento aggiungere la compressione di 1−Δ. L'operatore a blocchi differisce da 1−Δ per termini di ordine ≤1 a coefficienti lisci, perché i termini misti di ordine due si cancellano. Dall'equazione debole e dal moltiplicatore (1−Δ)^{-1} si guadagna un ordine alla volta a partire da H¹. Gli autovettori sono lisci. Ogni autospazio del blocco è preservato dalle Lᵢ per commutazione sul nucleo liscio. Diagonalizzando le due matrici antiermitiane commutanti si trova T non nullo con LᵢT=i sᵢT.

Ora T∗T è parallelo su E₀. Ogni proiezione parallela non nulla su E₀ ha la stessa pendenza del modulo, dunque coordinate intere (a,b) con bm=na. Per primitività sono k(m,n), k intero positivo. La dimensione impone k≤1, e la fedeltà della traccia forza la proiezione totale. Le proiezioni spettrali di T∗T esistono nell'algebra finito-dimensionale dei paralleli. Pertanto T∗T è scalare positivo e possiamo normalizzarlo a 1. La proiezione TT∗ è parallela, e
\[
 \nabla_i^F T=T(\nabla_i^0+i s_i).
\]
Il complemento ha coordinate (d−1)(m,n), per additività, e si procede per induzione. Per d=1 il complemento è nullo per fedeltà. □

**Periodi esatti.** Un elemento di matrice di una gauge che intreccia due copie traslate soddisfa [∇ᵢ⁰,T]=iλᵢT con λ differenza dei parametri. Se n≠0, sul modello di Schwartz
\[
 \exp(-2\pi r\nabla_1^0)=R_V^n,\qquad
 \exp(2\pi r\nabla_2^0)=R_U^n.
\]
Infatti il primo membro trasla x di −r e il secondo moltiplica per exp(2πinx). Il fattore exp(−2πimα) è 1, e il ritorno dell'indice discreto vale anche per n negativo. Coniugando T lungo i due gruppi, la derivata dà iλᵢ volte il coniugato. Al tempo indicato esso ritorna a T per linearità destra. Ne segue rλᵢ∈ℤ per T non nullo. Per la liceità della derivazione, le mappe lisce fra frame agiscono continuamente sullo spazio di Schwartz tramite analisi e sintesi, e le traslazioni e modulazioni vi sono differenziabili.

Viceversa scegliere a,b con am−bn=1. Gli operatori
\[
 L_U f=e^{2\pi i(x/r-\alpha/n)} f,\qquad
 L_V f=f(x-1/n,\alpha-a)
\]
commutano con le due azioni destre. Per i termini misti le differenze degli esponenti sono rispettivamente 0 e (am−1)/n=b, mentre le due moltiplicazioni e le due traslazioni commutano separatamente. Preservano il prodotto interno perché sono unitari per il prodotto scalare tracciale (integrale e somma) e commutano con ogni monomio destro, che determina tutti i coefficienti del prodotto interno. Le coppie di commutatori con ∇₁⁰,∇₂⁰ sono (iL_U/r,0) e (0,iL_V/r). Realizzano quindi tutto il reticolo. Per (m,n)=(1,0) si usa direttamente la base Fourier delle moltiplicazioni sinistre, con r=1. Il sottospazio proprio per ciascuna frequenza è unidimensionale poiché moltiplicando per l'inverso dell'unitaria corrispondente si ottiene un parallelo scalare.

Una gauge fra somme di copie può avere elementi non nulli solo entro le classi di parametri modulo r^{-1}ℤ². Per unitarietà le molteplicità coincidono, come si vede prendendo la traccia sui due supporti di ciascun blocco rettangolare. Il viceversa si ottiene mediante permutazioni e le unitarie appena costruite. Fra pendenze distinte non esistono termini misti per covarianza della curvatura. Si ottiene così anche sui tori razionali lo spazio delle classi
\[
 \mathcal M_t(\pi)=\prod_l\operatorname{Sym}^{d_l}(\mathbb T^2),
\]
usando le coordinate normalizzate r_l(t)s modulo ℤ². La parametrizzazione è continua per scelta locale di sollevamenti e passaggio al quoziente. L'iniettività resta vera nella metrica d_t per il bootstrap delle gauge fra dati lisci. Compattezza del dominio e separazione della metrica danno l'omeomorfismo.

## 6. Valori critici, recupero esatto e metrica dei minimi

Per la partizione π del §4 il valore è
\[
 V_t(\pi)=\frac{1}{4\pi^2}\sum_l\frac{d_l n_l^2}{m_l+n_l t}.
\]
Il minimo è μ_t=ν²/(4π²r(t)) per la decomposizione ortogonale in curvatura scalare e parte a traccia nulla. La connessione canonica lo realizza. Per energia ≤M la lista delle partizioni possibili è finita uniformemente vicino a θ. Infatti Cauchy–Schwarz dà Σd_l |n_l|≤2π√(M r(t)), il tipo piatto è (1,0) con molteplicità ≤r(t), e 0<r_l(t)≤r(t) limita anche m_l. Fra le coppie residue nessuna ha dimensione limite zero per irrazionalità. Eliminare quelle di dimensione negativa. Applicare allora il §4 simultaneamente alle partizioni della lista. Nel caso di parametri irrazionali usare anche cor:YMAllCriticalStrata e la classificazione liscia del libro, con le stesse coordinate di periodo. 

Ne seguono i risultati seguenti.

1. Ogni successione di critici lisci a energia limitata ammette, dopo estrazione e gauge, convergenza di tutti i coefficienti in ogni ℓ¹ pesata verso un critico liscio. Infatti si estrae un tipo, si scelgono sollevamenti limitati dei parametri normalizzati e si usa la continuità delle frame e di V_t.
2. Ogni critico liscio limite ha recupero mediante critici esatti della stessa partizione, con convergenza liscia. Fissare i parametri normalizzati e sollevare la gauge liscia prescritta. Per un critico H¹ equivalente via G² a uno liscio usare densità delle gauge lisce in G² e diagonale in H¹. In particolare si recuperano con minimi esatti tutti i minimi lisci e, usando I §4 e II §8, anche i rappresentanti deboli del limite in L².
3. Per ogni soglia M estranea ai valori critici limite, la lista sotto M è infine esattamente quella limite. A una soglia critica bisogna verificare il segno di V_t−M. La formula non implica stabilità del sottolivello chiuso in quel caso. Le collisioni di valori non identificano tipi.
4. Su ogni lista finita si ha V_t−V_θ=O(|t−θ|), uniformemente, per derivazione delle funzioni razionali sui denominatori separati da zero. In particolare
\[
 |\mu_t-\mu_\theta|=\frac{|\nu|^3|t-\theta|}{4\pi^2r(t)r(\theta)}.
\]

**Metrica esatta sullo strato minimo.** Scrivere g=gcd(|m|,|ν|), (m₀,n₀)=(m,ν)/g e r₀(t)=r(t)/g. Per due configurazioni normalizzate x,z in Sym^g(𝕋²), con distanza euclidea quoziente sul toro unitario, vale
\[
 \boxed{\quad d_t(x,z)^2=
 \frac{1}{r_0(t)}\min_{\sigma\in S_g}
 \sum_{a=1}^g \operatorname{dist}_{\mathbb T^2}(x_a,z_{\sigma(a)})^2 .\quad} \tag{1}
\]
È la distanza orbitale **estrinseca** in L², consentendo tutte le gauge.

Per provarlo trasferire entrambe le connessioni alla somma di g copie primitive mediante la stessa isometria. I termini affini si cancellano nelle differenze e il coniugio preserva la traccia. Basta considerare gauge lisce per densità. Moltiplicando la differenza di connessioni a destra per la gauge, al posto (a,b) si misura la coppia
\[
 [\nabla_i^0,v_{ab}]+i(x_{a,i}-z_{b,i})v_{ab}/r_0 .
\]
Si usa una delle due parametrizzazioni inverse della gauge, che danno il medesimo infimo. Le due derivazioni su End(E₀) possiedono una base ortonormale congiunta nella completazione L². È la prova per l'operatore a risolvente compatta del §5 con F=E₀, che vale anche al limite irrazionale. Per i periodi già verificati ogni frequenza è in r₀^{-1}ℤ². Per Parseval il contributo è almeno ‖v_ab‖₂² dist(x_a,z_b)²/r₀². La matrice con entrate ‖v_ab‖₂²/r₀ è bistocastica per unitarietà. Decomporla in permutazioni come in lem:YMSpectralMatching. Questo dà la disuguaglianza inferiore. Per l'altra scegliere una permutazione ottima e in ciascun posto attivo una delle unitarie di frequenza che realizza il minimo sul reticolo. La matrice è unitaria, comprese le collisioni di caratteri. Si ottiene (1). 

Perciò le metriche dei minimi differiscono soltanto per un'omotetia di fattore √(r₀(θ)/r₀(t)). La corrispondenza identica sui parametri dà
\[
 d_{\mathrm{GH}}(\mathcal M_t^{\min},\mathcal M_\theta^{\min})
 =\tfrac12\sqrt{g/2}\,
 |r_0(t)^{-1/2}-r_0(\theta)^{-1/2}|.
\]
Infatti il diametro non riscalato è √(g/2), raggiunto da due configurazioni costanti antipodali. Il limite inferiore è metà della differenza dei diametri, quello superiore metà della distorsione della corrispondenza. Per i convergenti il risultato è O(q_j^{-2}). Per gli altri strati il §3 dà comunque convergenza uniforme delle distanze sulle coppie di parametri normalizzati per compattezza sequenziale. Non si presume che la distanza estrinseca fra blocchi di pendenza diversa sia una distanza prodotto.

## 7. Equicoercività locale uniforme nel parametro

**Teorema condizionato a II §4.** Per θ irrazionale, classe standard fissata e M finito, esistono un intorno J di θ e C tali che ogni connessione a parametro t∈J con E_t≤M ha una gauge G¹ con rappresentante di norma H¹≤C. Per dato H¹ la gauge è G². Pertanto ogni successione a energia limitata con t_j→θ ammette, modulo gauge ed estrazione, convergenza forte in H^s per s<1 e debole in H¹.

Il passaggio cruciale è un doppio limite. Non si sceglie un unico quoziente finito della fibra p_j/q_j sperando che conservi i suoi coefficienti ad alta frequenza.

Per assurdo prendere t_n→θ e a_n con E≤M per cui nessun rappresentante di orbita ha norma H¹≤n. A n fissato scegliere una successione interna di razionali ridotti s_{n,k}→t_n, con denominatori tendenti all'infinito e frame standard della stessa famiglia. Usare §2 e la consistenza liscia del capitolo 91 per produrre campi **finiti** u_{n,k} sulle griglie del libro a parametro s_{n,k}, convergenti in potenziali e curvature L² ad a_n,F(a_n). Più esplicitamente si approssima a_n nel grafico a t_n, poi per ciascun approssimante liscio si passa simultaneamente a s_{n,k} e alla periodizzazione. Le code pesate sono uniformi lungo la famiglia liscia così fissata. Una diagonale interna conclude. Per k grande l'energia è ≤M+1.

Per ciascun n, definitivamente in k nessuna gauge finita può rendere la norma H¹ del potenziale ≤n. In caso contrario si estrae a n fisso un limite debole H¹ e forte L² di rappresentanti di norma ≤n. La relazione di II §8 fra i due potenziali finiti,
\[
 (\beta_i^w v-v)/h_i=v A_i-B_i\beta_i^w v ,
\]
dà un limite unitario H¹ che porta a_n al limite ottenuto. Le stime usano soltanto i coefficienti lisci della proiezione e le differenze del polare, quindi valgono anche al limite interno razionale. Si contraddice la scelta di a_n. Scegliere allora k(n) abbastanza grande che il denominatore superi n, |s_{n,k(n)}−t_n|<1/n, il vincolo di energia valga e ogni gauge abbia norma del potenziale maggiore di n. La diagonale è una successione proprio del tipo di II §4 con limite esterno irrazionale θ, in contraddizione con quel risultato. Il bootstrap finale è quello del §3. □

Questa deduzione richiede II §4 per successioni ridotte arbitrarie convergenti all'irrazionale fissato. Le scale del TeX 49060–49097 sono formulate con tali quantificatori. La deduzione non sarebbe valida con un teorema ristretto a una singola successione prefissata di convergenti.

## 8. Palais–Smale uniforme nelle fibre continue

Nelle condizioni del §7 supporre a_j∈H¹, energie limitate e
\[
 \sup_{\|h\|_{1,a_j}\le1}|dE_{t_j}(a_j)h|\to0,\qquad
 \|h\|_{1,a}^2=\|h\|_2^2+\sum_{i,k}\|D_i^a h_k\|_2^2.
\]
Allora dopo gauge G² ed estrazione si ha convergenza forte H¹ verso un critico liscio e convergenza forte L² delle curvature. La dipendenza globale è il §7, quella di regolarità del limite è I §4.

Scegliere rappresentanti limitati in H¹ per il §7. La norma covariante è invariante trasformando simultaneamente connessione e variazione, per Leibniz e Hölder. Estrarre limite debole H¹ e forte H^s per 1/2<s<1. Le curvature F_j sono limitate L² con limite debole identificato dal §2. La prima variazione contro le due componenti delle variazioni compresse dà P_j δᵢF_j P_j+[a_{i,j},F_j]→0 in H^{-1} ambiente, poiché la compressione manda la palla unitaria H¹ in una palla uniforme della norma covariante per H¹⊂L⁴. I prodotti [a_{i,j},F_j] sono limitati in H^{-s} per Hölder con esponenti 4,2,4 e H^s⊂L⁴ uniforme. Le parti esterne delle derivate sono limitate L². L'immersione H^{-s}→H^{-1} è compatta sulla griglia comune. Dunque ogni δᵢF_j è precompatta in H^{-1}, come lo è F_j. Per l'identità
\[
 \|f\|_2^2=\|f\|_{H^{-1}}^2+\sum_i\|\delta_i f\|_{H^{-1}}^2
\]
si ha convergenza forte L². Testando contro polinomi compressi si ottiene stazionarietà del limite. Applicare I §4 e sollevare la gauge H² per approssimazione liscia diagonale. Si può scegliere la diagonale convergente in coefficienti H² per il sollevamento della singola gauge liscia a ogni passo. Le connessioni trasformate restano limitate H¹ per le stime uniformi H²⊂L∞, H¹⊂L⁴ e convergono in L² a un critico liscio c.

Per l'ultimo guadagno scegliere c_j recupero liscio di c come nel §2. A j fissato applicare il recupero finito interno del §7 simultaneamente alla connessione trasformata e al riferimento c_j. Minimizzare la distanza finita dal secondo. Per j grande la distanza prima della minimizzazione è definitivamente minore della soglia di II §4. La stima locale dà H¹ uniforme anche rispetto a j, poiché i c_j sono limitati in tutti i pesi e le proiezioni interne sono della stessa famiglia. Tornando a k→∞ a j fissato si ottengono rappresentanti b_j della stessa orbita G² per l'equazione delle gauge del §7, con
\[
 \|b_j-c_j\|_2\to0,\qquad \sum_i D_i^{c_j}(b_{i,j}-c_{i,j})=0 .
\]
Per la seconda identità la variazione della distanza finita annulla la divergenza aggiunta della parte antihermitiana del potenziale relativo. Questo differisce dalla differenza dei potenziali polari per la moltiplicazione a destra per wᵢcᵢ∗ tendente all'unità del corner. Spostare la differenza su test lisci compressi e usare la consistenza del trasporto. Le curvature di b_j convergono fortemente per il §2 e l'invarianza delle energie. Per interpolazione la differenza z_j=b_j−c_j tende a zero in H^s, quindi [z₁,z₂]→0 in L². Il curl covariante tende a zero sottraendo tale commutatore alla differenza delle curvature. Per integrazione per parti la somma dei quadrati di curl e divergenza differisce da ‖D^{c_j}z_j‖₂² per un termine limitato da C‖F(c_j)‖∞‖z_j‖₂², usando [D₁,D₂]=ad F. La costante del riferimento è uniforme. Ripristinare le parti esterne delle derivate per concludere H¹ forte. □

## 9. Flusso e compatibilità dei due limiti

Assumere il teorema di flusso di III §5 con l'estensione geometrica III §6. Qui t_j→θ può avere limite razionale o irrazionale. Usare s per il tempo. Se [a_j]→[a] in senso orbitale L² allora, per ogni T finito, i semiflussi sulle vere fibre continue convergono uniformemente in senso orbitale su [0,T]. Le energie convergono in L¹(0,T) e uniformemente sui compatti positivi. Nessun limite uniforme sulle energie iniziali è richiesto. Per rendere univoco l'enunciato scegliere la curva di rappresentanti b(s) della soluzione limite costruita tramite il flusso modificato di II §5 fino a un tempo positivo e poi il flusso temporale liscio da tale valore. È continua L² e liscia nello spazio a tempi positivi. La quantità che tende a zero è
\[
 \sup_{0\le s\le T}\inf_{v\in\mathcal G^1_{t_j}}
 \|\widehat{v\cdot a_j(s)}-\widehat{b(s)}\|_{\ell^2}.
\]
Su ogni compatto positivo si può prendere la differenza dei potenziali in H¹ usando rappresentanti lisci in ciascuna fibra e gauge G². Le curvature in tali gauge convergono fortemente L². Le gauge possono dipendere dal tempo.

**Prova diretta sulle fibre continue.** Questa prima via usa le stime paraboliche di II §§5–6 e il passo 1 di III §5. Per l'indipendenza dal rappresentante iniziale si può usare l'unicità orbitale in ciascuna singola fibra di III. La continuità parametrica delle soluzioni modificate non richiede una stima di convergenza dei link.

Scegliere rappresentanti iniziali convergenti forte ℓ². Lavorare nel calore ambiente exp(2sΔ) del punto fisso di II §5, che ha lo stesso moltiplicatore in tutte le fibre. I coefficienti lisci della parte di ordine inferiore sono uniformi poiché le proiezioni convergono in tutti i pesi. Le stime uniforme L²→L⁴ e duale seguono dalla disuguaglianza di Gagliardo–Nirenberg via Fourier indipendentemente da t. Le parti pesate
\[
 s^{1/4}\|b_j(s)\|_{4,t_j}+s^{1/2}\|b_j(s)\|_{H^1}
\]
del calore libero tendono uniformemente a zero per s↓0, per approssimazione dei dati con una finestra finita comune. Il punto fisso ha dunque tempo s₀>0 comune e le due parti pesate si annullano uniformemente anche per le soluzioni. Infatti, sulle restrizioni a tempi ≤s, il costo della sorgente nella norma del punto fisso è al più C(η²+η³)+Cs^{1/4}(1+η+η²) con η il supremo delle parti pesate. Assorbire nella palla piccola. La stessa stima dà
\[
 \lim_{s\downarrow0}\sup_j
 \|b_j(s)-e^{2s\Delta}a_j(0)\|_2=0 .
\]
Perciò le soluzioni tornano ai propri dati iniziali uniformemente in coefficienti L². Sui compatti interni di (0,s₀] le stime di ordine superiore di II §5 sono uniformi per la stessa induzione, poiché usano solo le costanti sui pesi delle proiezioni e i supremi appena controllati. L'equazione controlla anche le derivate temporali in ciascun H^k. Rellich e Ascoli sugli array, seguiti da diagonale, danno convergenza di sottosuccessioni in C H^k su tali compatti per ogni k. Il §2 identifica tutti i prodotti nell'equazione. La soluzione limite è mild fino a zero. Per vederlo scrivere Duhamel da ε>0 e mandare ε a zero, usando il costo della sorgente O(s^{-3/4}) in L^{4/3} e la continuità L² dimostrata sopra. Il limite appartiene alla palla di unicità del punto fisso per convergenza interna e annullamento uniforme delle parti pesate. È quindi il riferimento b. L'unicità elimina l'estrazione e la convergenza è uniforme in L² fino a zero.

Per proseguire da s₀ usare i flussi temporali lisci dai valori modificati a s₀. I dati convergono in ogni H^k. Le stime di II §6 danno norme H² uniformi fino a qualunque T fissato. Le costanti dipendono solo dalla curvatura iniziale in norma operatore e dalle norme di J,K al riavvio, dai pesi delle proiezioni e da T. Tutte sono uniformi qui. Su intervalli di lunghezza comune forniti dal punto fisso H² per l'equazione modificata, le stime tame propagano i limiti superiori di ogni ordine per dati lisci limitati in quell'ordine. Per passare alla gauge temporale occorre un ordine in più per il coefficiente dell'ODE v'=2v div₀ b. A ogni ordine intero k≥2, l'algebra H^k e Grönwall limitano v in H^k usando b in H^{k+1}, e il potenziale trasformato in H^k usa v in H^{k+1}. Per un numero finito di intervalli bastano ordini iniziali finiti più alti, disponibili a s₀. La stessa compattezza interna e l'unicità temporale liscia danno convergenza in tutti gli ordini. Questi rappresentanti, modificati prima del riavvio e temporali dopo, realizzano le orbite volute. 

Resta il controllo integrato al tempo iniziale. Nella stima di III §5, passo 1, scegliere f liscio nel corner limite e f_j la compressione liscia nelle fibre, con errore iniziale ≤ε per j abbastanza grande. Per la continuità uniforme in zero appena dimostrata si ha ‖b_j(s)−f_j‖₂≤2ε su un intervallo comune che può dipendere da f. Dopo assorbimento e integrazione della stima per il calore forzato risulta
\[
 \int_0^s\|\delta(b_j-f_j)\|_2^2\,dr\le C\varepsilon^2+C_f s .
\]
La costante C è indipendente da f. Gagliardo–Nirenberg e la formula di curvatura danno il medesimo tipo di limite superiore per l'integrale delle energie. Mandare prima s a zero e poi ε a zero. Questo conclude la prova diretta della convergenza L¹ temporale, senza supporre energie iniziali limitate. □

**Seconda prova e compatibilità per approssimazione diagonale.** Scegliere a_j(0) convergenti in coefficienti. A j fissato scegliere un'approssimazione interna finita di t_j e della sua proiezione P_j, con maglie del libro e dati iniziali finiti convergenti in L² per diagonale liscia. Se P_j non fa parte di una famiglia standard usare il §1 e la correzione di III §6. Per III §5 a parametro limite t_j il flusso finito interno si avvicina al flusso continuo di t_j nel senso precisato in III, e le energie convergono in L¹ e uniformemente su [1/j,T]. Scegliere k(j) con errori di energia ≤1/j, dati iniziali entro 1/j, parametro entro 1/j, denominatore ≥j e proiezioni entro 1/j nei primi j pesi. Il teorema III si applica anche alla diagonale con limite θ. Nella prova di III contano solo la convergenza pesata delle proiezioni, il controllo dei blocchi e la consistenza polare. Dunque le energie delle fibre continue convergono per triangolazione.

**Attenzione alle gauge.** Una triangolazione ingenua dei due errori orbitali userebbe gauge finite di dimensioni crescenti come se fossero gauge continue. Per evitarlo supporre per assurdo tempi s_j→s con errore orbitale ≥ε. Per ogni j fissato, scegliendo rappresentanti continui della fibra a quel tempo, vale
\[
 \liminf_{k\to\infty}
 \inf_{v\ \mathrm{finita}}\|\widehat{v\cdot u_{j,k}(s_j)}-\widehat{b(s_j)}\|_2
 \ \ge\
 \inf_{v\in\mathcal G^1_{t_j}}\|\widehat{v\cdot a_j(s_j)}-\widehat{b(s_j)}\|_2 .
\]
Infatti III §5 dà una prima scelta di gauge convergente forte L² alla soluzione della fibra j. Una seconda scelta con errore limitato rispetto all'array fisso b(s_j) ha potenziali limitati L². Il lemma di distanza di III §4, nel suo passaggio debole-forte, dà dopo estrazione un limite debole appartenente all'orbita continua della prima scelta. La semicontinuità rispetto all'array fisso conclude, senza supporre b(s_j) nel corner di t_j. Scegliere ora la diagonale anche con errore orbitale ≥ε/2. Si contraddice III §5 al limite θ. 

Per H¹ su [τ,T], τ>0, ripetere l'argomento con errore H¹ limitato. La seconda scelta è precompatta L² e debolmente compatta H¹. Il limite è nell'orbita G² del rappresentante liscio della fibra j per il bootstrap. Se l'errore inferiore diverge la disuguaglianza è immediata. Si ottiene la stessa contraddizione tramite la convergenza forte H¹ di III sui compatti positivi. La convergenza delle curvature segue dal §2, per tempi variabili usando la compattezza del riferimento in H¹. □

In particolare il limite diretto dei flussi su A_{p_j/q_j} e il limite dei flussi sui quozienti rettangolari B_j coincidono se i dati iniziali hanno la stessa classe limite. Ciò non afferma che la mappa di quoziente a j fissato intrecci i due flussi. Le derivazioni continue non discendono attraverso U^K=1, perché δ₁(U^K)=iK U^K. È proprio la convergenza delle differenze, e non un'identità dei generatori a livello finito, a rendere compatibili i due limiti.

## 10. Spazi metrici dei sottolivelli

Nelle ipotesi del §7 sia M un valore finito strettamente superiore al minimo e diverso da ogni valore critico liscio del limite. Allora gli spazi delle classi di energia ≤M, con la distanza L² di quoziente, sono compatti per t vicino a θ e convergono nella distanza di Gromov–Hausdorff allo spazio limite. Si assumono anche la regolarità dei critici deboli del supplemento I e la densità del supplemento II.

Infatti a t fissato il §7 e Rellich danno compattezza sequenziale, con chiusura per liminf. Per la famiglia variabile ogni successione ha sottosuccessione convergente a una classe limite del sottolivello. Viceversa per energia <M basta il recupero del §2. Per energia esattamente M scegliere un rappresentante H¹ tramite il §7. Esiste una variazione liscia con derivata prima negativa, altrimenti sarebbe un critico debole, quindi equivalente a uno liscio, contro la scelta di M. Piccole variazioni avvicinano la classe dall'interno. Diagonalizzare i recuperi. 

Per ε>0 prendere una ε-rete finita del limite e recuperarne tutti i punti nel sottolivello. Le distanze reciproche convergono per il §3. I punti recuperati formano infine una 2ε-rete, altrimenti una successione di punti mancanti ammetterebbe un limite entro ε da un centro, contraddicendo il §3. Accoppiare le reti e associare ogni altro punto al centro più vicino dà una corrispondenza di distorsione ≤6ε+o(1). Mandare ε a zero. □

Per la soglia minima mobile M_t=μ_t il risultato esatto è già (1). Una soglia fissa pari a μ_θ può invece produrre sottolivelli vuoti su un lato quando ν≠0, poiché μ_t è strettamente monotona in t. Questo è un ostacolo concreto alla formulazione per tutte le soglie fisse senza qualifiche.

## 11. Stato e controlli

Il risultato diretto sul dominio H¹, il calcolo degli strati lisci e la formula metrica (1) sono separabili dalla parte più delicata sulle olonomie finite. Per la Γ-convergenza massimale controllare II §7, in particolare la contrazione L¹ per il propagatore della curvatura. Per §§7–8 e 10 il punto di maggiore dipendenza è la prova di II §§1–4. Per la prima via del §9 controllare la teoria parabolica di II §§5–6 e l'unicità orbitale in III §5. La seconda via richiede la convergenza finita di III §§1–5. Nessuna conclusione qui copre uniformità su tempi infiniti, classificazione per limite razionale di tutti i tipi che degenerano in dimensione zero, o convergenza senza gauge di rappresentanti arbitrari. Non si rivendica priorità bibliografica.
