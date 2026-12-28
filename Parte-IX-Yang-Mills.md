# Parte IX — Strati critici, regolarità debole e stabilità ottimale

Nota di ricerca per Riccardo Moz. Base di confronto C\_-algebras.tex, 771bc72. Uso le successioni e le frame ammesse dal libro, θ irrazionale, classe fissa (m,ν), r=m+νθ>0, g=gcd(m,ν)>0. Gauge nella parametrizzazione inversa. Tutti i limiti forti tra fibre usano coefficienti centrati estesi per zero. Le dimostrazioni qui proposte sono separate dal testo certificato. Non rivendico priorità.

## 1. Il punto di partenza

- Capitoli 83–88. La prima variazione in dimensione due rende parallela la curvatura critica. La decomposizione liscia, la cancellazione e il trasporto di Morita danno anche il fattore piatto (cor:YMAllCriticalStrata). Fermarsi a thm:YMNonflatCriticalStratum perderebbe questo caso.
- Capitoli 89–94. Il controllo dei soli potenziali in L² non esclude oscillazioni della curvatura. Il modello rettangolare dà carica, minimo e moduli esatti, liminf forte L² e recupero sul dominio H¹. Il quoziente continuo usa gauge H² (prop:YMGaugeClosedOrbits).
- Capitoli 95–96. thm:YMUniformStability e thm:YMAllClassQuasiMinCompactness danno stabilità e compattezza L² per eccesso tendente a zero, con recupero esatto dei minimi lisci. La stima è uniforme nelle collisioni dei caratteri.
- COMPATTEZZA\_GAUGE\_H1\_PARTE\_IX.md §§2–7 propone di scegliere un riferimento liscio e minimizzare la distanza lungo la gauge. Ottiene compattezza debole H¹ e forte L² su un piccolo sottolivello fisso, forte H¹ per eccesso infinitesimo e recupero esatto forte H¹. Il termine da assorbire nella (6.3) contiene la distanza L².
- 09-minimi-h1-e-recupero.md, lemma 2.2, chiude il grafico delle gauge fra due successioni fortemente convergenti. L'identità è Dᵢv=vAᵢ−Bᵢβᵢ(v). Le differenze ordinarie sono limitate in L² per l'espansione polare, dunque Rellich dà un limite unitario (passaggio dei prodotti contro polinomi per approssimazione L² e Cauchy–Schwarz). Il bootstrap di eq:YMGaugeBootstrap dà H². Applicato prima e dopo la compattazione del recupero di un minimo H¹, dà un rappresentante liscio. Il recupero esatto H¹ richiede ancora il passo forte della nota precedente.
- yang-mills-flow-smooth-proof-en.md §§2–7 distingue stime a priori, prosecuzione DeTurck, confronto finito locale in distanza a energia limitata, consistenza e principio del massimo. Uso direttamente la variazione finita, poi formulo separatamente ciò che segue dalle sue stime di confronto.

## 2. Tutti i critici finiti a energia limitata

**Teorema.** Fissato M finito, per j abbastanza grande i critici di azione ≤ M sono classificati da partizioni aritmetiche della classe totale. Raggruppare le pendenze uguali e scrivere (a\_l,n\_l) per la classe totale di un gruppo, d\_l=gcd(a\_l,n\_l), r\_l(x)=a\_l+n\_l x. Le classi hanno r\_l(θ)>0. Il tipo appartiene a un elenco finito indipendente da j. Per ogni tipo fisso il quoziente è
\[
 \prod_l\operatorname{Sym}^{d_l}(\mathbb T^2),\qquad
 V_j=\sum_l\frac{4r_l(p/q)}{H^2}
       \sin^2\!\left(\frac{H n_l}{4\pi r_l(p/q)}\right)
 \longrightarrow V=\sum_l\frac{n_l^2}{4\pi^2 r_l(\theta)}.
\]
Ogni tipo continuo fisso è realizzato per j grande con questa azione. Sul sottolivello si tiene precisamente V\_j≤M. Se M non è un valore critico continuo, l'elenco coincide infine con quello continuo sotto M.

**Prova.** Sopprimo j, K=pq, L=q², H=4π²/(KL), R=mq+νp, ζ=exp(2πi/q), pt−qk=1. Scrivo P per la plaquette, βᵢ per il trasporto aggiunto del campo. Per variazioni sinistre exp(thᵢXᵢ)uᵢ, con Xᵢ antihermitiano, derivare i quattro fattori dà
\[
 \dot P=h_1(X_1P-P\beta_2 X_1)+h_2(\beta_1 X_2 P-PX_2).
\]
Poiché YM=2τ(e−Re P)/H², la ciclicità dà
\(2\langle (P-P^*)/(2H),D_1X_2-D_2X_1\rangle\)
con Dᵢ=(βᵢ−1)/hᵢ e prodotto reale. L'annullamento equivale all'invarianza della parte antihermitiana per entrambe le β. Per prop:YMChargeCongruence la stima di blocco dà
\(\|P-e\|_\infty\le H\sqrt{pq^2M}\to0\).
Sul semicerchio destro il seno è iniettivo. Per calcolo funzionale P e tutte le sue proiezioni spettrali sono parallele. Il viceversa segue dalla variazione.

Nelle coordinate di lem:YMReferenceFlux le β sono traslazioni con coniugio. Ogni proiezione ha rango costante R\_l sui pq vertici per connessione del reticolo. Una gauge indipendente a ogni vertice porta simultaneamente tutte le proiezioni a blocchi coordinati. I link relativi Gᵢ rispettano allora questi blocchi poiché Gᵢ trasporta la proiezione del vertice successivo su quella corrente. Sul blocco l la plaquette fisica è exp(iφ\_l)I. Moltiplicando i determinanti sui vertici, ogni link si cancella con il suo inverso e resta il flusso d'angolo ζ^{tR\_l}. Quindi
\[
 n_l=\frac{pq^2R_l\phi_l}{2\pi}\in tR_l+q\mathbb Z,\quad
 a_l=(R_l-pn_l)/q\in\mathbb Z,\quad
 \phi_l/H=\frac{n_l}{2\pi(R_l/q)}.
\]
La carica globale è ν, dunque Σn\_l=ν e Σa\_l=m. Il peso di un blocco costante è R\_l/q. Questo prova la formula di V\_j. Inoltre |sin(φ/2)|≥|φ|/π sulla branca principale implica
\[
 \sum_l n_l^2/r_l(p/q)\le \pi^4 M.
\]
Poiché Σr\_l(p/q)=r\_j resta limitata, Cauchy–Schwarz limita Σ|n\_l|. Un blocco a carica zero ha a\_l intero positivo. Ne seguono limiti uniformi sul numero di blocchi e su |a\_l|. Fra le coppie residue nessuna non nulla può avere dimensione limite zero per irrazionalità. Eliminando quelle infine negative si ottiene l'elenco finito. L'uguaglianza di due pendenze equivale a n\_l a\_s=n\_s a\_l, indipendentemente da p/q.

Viceversa per ogni partizione fissata R\_l=qa\_l+pn\_l è infine positivo. Usare eq:YMAxialModel su ogni blocco con λ\_l=exp(iφ\_l) e
\[
 \omega_l=\lambda_l^{pq}\zeta^{-t}
 =\exp(-2\pi i(t a_l+k n_l)/R_l).
\]
La matrice di righe (q,p),(t,k) ha determinante −1, dunque l'ordine è R\_l/d\_l. La relazione XY=ω\_l YX ammette d\_l copie dell'orologio e traslazione di quell'ordine. La formula assiale produce esattamente λ\_l anche all'angolo. La somma è critica. La riduzione sull'albero di prop:YMFiniteMinModuli lascia solo coniugio simultaneo su ciascun blocco, perché le fasi distinte impediscono mescolamenti. Le potenze centrali classificano con molteplicità anche in caso di collisione. Il prodotto dei quozienti compatti va per somma diretta continuamente e biunivocamente nel quoziente Hausdorff dello strato, dunque omeomorficamente. La finitezza locale continua (prop:YMCriticalValuesLocallyFinite) e la convergenza di ciascun valore provano l'asserzione sulla soglia. □

**Conseguenze.** Esiste un intervallo uniforme sopra μ\_j senza altri valori critici, prendendo metà del minimo scarto positivo fra i tipi non minimali in una finestra fissa attorno al minimo limite (se vuota basta restringere la finestra). La disuguaglianza delle pendenze è stretta per ogni partizione con almeno due pendenze. Non serve separare tipi diversi di uguale energia. Inoltre su ciascun elenco finito
\[
 V_j=V(p/q)-\frac{H^2}{192\pi^4}\sum_l n_l^4/r_l(p/q)^3+O(H^4),
\]
dove V(x) sostituisce θ con x. Il segno della correzione di reticolo è negativo, mentre lo spostamento aritmetico può avere entrambi i segni.

## 3. L'esponente di stabilità è ottimale in ogni classe

**Proposizione.** Nella distanza di thm:YMUniformStability nessun esponente maggiore di 1/4 funziona per g≥2, né maggiore di 1/2 per g=1. L'ostruzione vale già per ogni j sufficientemente grande fissato.

**Prova.** Prendere un minimo f somma di g copie identiche di un minimo primitivo, nelle coordinate del §2. Le βᵢ di f fissano l'algebra costante M\_g⊗I. Siano A,B antihermitiani in essa con [A,B]≠0, ad esempio i volte le matrici di Pauli prima e terza su due copie, zero altrove. Porre
\(u_i(s)=\exp(s h_i A_i)f_i\), (A₁,A₂)=(A,B).
La plaquette divisa per λ è il commutatore di gruppo, il cui logaritmo è s²H[A,B]+O\_j(s³) per moltiplicazione delle serie. Ha traccia zero per il determinante e la continuità in zero. Espandendo la parte reale segue
\[
 E_j(u(s))=s^4\operatorname{Re}\lambda\,\|[A,B]\|_2^2+O_j(s^5).
\]
Se la distanza fosse o(s) lungo una successione positiva, assorbire la gauge nel minimo esatto w e scrivere wᵢ=(e+hᵢzᵢ)fᵢ. Allora zᵢ/s→Aᵢ in L². La plaquette scalare comune impone esattamente
\[
 D_1 z_2-D_2 z_1+z_1\beta_1 z_2-z_2\beta_2 z_1=0.
\]
Accoppiare con [A,B], fisso per le due β. La parte lineare sparisce. Dividere per s² e passare al limite per Hölder dà ‖[A,B]‖₂²=0, assurdo. In realtà il limite inferiore è uniforme in j per questa famiglia. I pesi delle copie convergono a r/g, il test resta limitato in norma operatore e l'errore dei prodotti in L¹ è al più Cδ+δ² se δ=‖z/s−(A,B)‖₂. Anche E≤Cs⁴ uniformemente, poiché il commutatore differisce dall'unità di O(s²H) per doppia integrazione delle esponenziali unitarie e il logaritmo resta a traccia zero.

Per g=1 fissare j e variare solo il primo link con un generatore A non fisso per β₂ (basta una funzione scalare dei vertici dipendente da b). La derivata della plaquette è λh₁(A−β₂A)≠0. La mappa plaquette è Lipschitz a j fissato per telescopaggio e tutti i minimi hanno la stessa immagine. La distanza è dunque almeno c\_j|s|, mentre la stazionarietà dà E=O\_j(s²). Questo esclude ogni esponente superiore anche se la costante dipende da j. □

## 4. Critici deboli H¹

**Teorema proposto.** Assumere il risultato sui minimi H¹ della nota 09, teorema 2.1, per ogni classe positiva con le frame del libro. Allora ogni punto stazionario H¹ rispetto alle variazioni lisce è equivalente mediante gauge H² a un critico liscio. Le classi di ciascun tipo, nella metrica quoziente L², formano il prodotto del §2.

**Dimostrazione.** Sia Π la proiezione liscia. Scrivere T=−iF autoaggiunto L², esteso per zero sul complemento. La variazione è continua nelle direzioni H¹ per H¹⊂L⁴. Integrando per parti contro test lisci si ha Πδᵢ(T)Π+[aᵢ,T]=0 distribuzionalmente. Differenziando ΠTΠ=T si ottiene nell'algebra ambiente
\[
 \delta_iT=[B_i,T],\qquad B_i=[\delta_i\Pi,\Pi]-a_i\in H^1.
\]
Infatti ΠδᵢΠΠ=0, e i due termini fuori dal corner sono (δᵢΠ)T e TδᵢΠ. Il membro destro è in L^{4/3}.

Lavorare nella chiusura tracciale di von Neumann. Poniamo R=(T−i1)^{-1}. Per la traslazione σ\_s nella direzione i il quoziente incrementale di T converge in L^{4/3} a [Bᵢ,T], integrando σ\_t della derivata distribuzionale (prima sui polinomi regolarizzati col calore, poi per densità). L'identità dei risolventi dà
\[
 (\sigma_sR-R)/s=-(\sigma_sR)((\sigma_sT-T)/s)R.
\]
L'identità vale nell'algebra degli operatori misurabili per moltiplicazione dei due inversi. I risolventi hanno norma ≤1. Per un fattore fisso in L^{4/3} il passaggio a sinistra da σ\_sR a R segue approssimando il fattore con elementi limitati e usando continuità L². Dunque δᵢR=−R[Bᵢ,T]R=[Bᵢ,R], dato TR=RT=1+iR. In particolare le derivate sono in L⁴. La seconda derivazione dà prodotti di δB in L² con R limitato e di B e δR in L⁴, quindi R∈H². La regola debole segue per smussamento come in prop:YMGaugeClosedOrbits.

Lo spazio degli X limitati che risolvono δᵢX=[Bᵢ,X] per i=1,2 è un'algebra involutiva unitaria, per il medesimo bootstrap e la regola del prodotto. È finito dimensionale. Infatti
\[
 \|\delta X\|_2\le C\|B\|_4\|X\|_4,\qquad
 \|X\|_4\le\epsilon\|X\|_{H^1}+C_\epsilon\|X\|_2.
\]
Per la seconda stima, una corona di frequenze di raggio 2^k ha norma operatore ≤C2^k volte la norma L² per Cauchy–Schwarz sui coefficienti. Interpolando con L² il fattore diventa C2^{k/2}. Sommando sopra k=N si ottiene C2^{-N/2}‖X‖\_{H¹}, sotto N una costante per ‖X‖₂. Assorbendo, la palla L² unitaria dei paralleli è limitata in H¹ e precompatta in L², impossibile per una successione ortonormale infinita.

R ha dunque spettro finito. Il suo nucleo è nullo, perciò zero non è un valore spettrale in questa algebra finito dimensionale. T=i1+R^{-1} è limitato e parallelo. Anche Π è parallela per la formula di B. Prendere le proiezioni spettrali nel corner, includendo il blocco nullo interno senza aggiungere il complemento. Sono parallele H² e sommano a Π.

Per renderle lisce con una sola gauge, approssimare in H² la somma delle proiezioni pesate con numeri reali distinti mediante autoaggiunti lisci compressi. Su cerchi disgiunti attorno ai pesi, la serie di Neumann in H² assicura convergenza dei risolventi, e il calcolo funzionale liscio dà proiezioni lisce Q\_l convergenti alle P\_l, con somma Π (vicinanza in norma operatore). La parte polare di ΣQ\_l P\_l, vicina a Π in H², è unitaria H² e intreccia simultaneamente le due famiglie perché il quadrato del modulo commuta con ogni P\_l.

La connessione trasformata preserva Q\_l. Rispetto alla Grassmanniana di Q\_l il potenziale ristretto è la compressione del potenziale trasformato. La curvatura è la restrizione di F trasformata per parallelismo, applicando la regola del prodotto H¹×H¹→L² per i termini quadratici. Ogni blocco ha curvatura scalare. La traccia topologica passa per densità H¹ e continuità della curvatura in L², quindi ogni blocco è minimale nella propria classe. Portarlo nella frame standard con l'isometria liscia di cancellazione del capitolo 87 (la derivata dell'isometria è liscia). Applicare il teorema 2.1 della nota 09 e riportare le gauge sui blocchi. La loro somma rende liscia tutta la connessione, dato che i blocchi sono preservati.

Fra due rappresentanti lisci una gauge H² è liscia per eq:YMGaugeBootstrap iterata. La parametrizzazione liscia dei blocchi passa dunque a una biezione continua dal prodotto compatto dei simmetrici al quoziente metrico, quindi a un omeomorfismo. □

## 5. Compattezza e recupero dei critici esatti

**Conseguenza con dipendenze esplicite.** Ogni successione di critici finiti a energia limitata ammette, dopo estrazione e gauge, limite liscio critico forte L². Ogni critico liscio ammette recupero mediante critici finiti esatti con convergenza delle azioni. Per queste due conclusioni basta il capitolo 96 insieme al §2. Assumendo i teoremi 7.2–7.3 di COMPATTEZZA\_GAUGE\_H1\_PARTE\_IX.md si ha convergenza forte H¹ in entrambi i versi. Con il §4 il recupero forte si estende a ogni critico debole H¹.

**Prova.** Estrarre un tipo costante. Nella somma delle frame delle classi (a\_l,n\_l), ogni blocco è un minimo esatto per thm:YMExactFiniteMinimum. Per trasferire alla frame totale scegliere V liscio con V∗V=P somma delle proiezioni e VV∗=Π per cancellazione. La costruzione di lem:YMSmoothFrameTransport (TeX 50300–50350) usa solo questi supporti e convergenza pesata delle frame. Per la somma finita quest'ultima segue componente per componente. Comprimere V valutato a p/q tra le due proiezioni, correggere polarmente nel dominio e usare l'invertibilità del secondo prodotto nel codominio per la suriettività. Il quoziente razionale dà v\_j. Il trasporto uᵢ↦v\_j uᵢ αᵢ(v\_j∗) coniuga la plaquette e intreccia β sui corner, cancellando αᵢ(v\_j∗v\_j) fra i fattori. Ogni critico del tipo è ottenuto così modulo gauge, per la classificazione al §2 o scegliendo basi nei sottospazi spettrali a ogni vertice.

Applicare il risultato sui minimi a ciascun blocco, con estrazione comune, oppure recuperare separatamente i blocchi prescritti. Per il recupero scegliere V direttamente sui sottospazi della connessione bersaglio. Con w\_P,w\_e trasporti polari,
\[
 K_i=v_jw_P\alpha_i(v_j^*)w_e^*,\qquad
 A'_i=v_j A_i v_j^*K_i+(K_i-e_j)/h_i.
\]
Il secondo addendo converge a Vδᵢ(V∗)Π anche con un peso Fourier, espandendo i due w come nel lemma con un ordine pesato in più (resto quadratico controllato dalla serie binomiale). I moltiplicatori del primo addendo convergono in ℓ¹ con un peso. La convoluzione ritorta agisce uniformemente su ℓ² con un peso per la disuguaglianza triangolare degli indici centrati e Young. La convergenza segue troncando prima tutti i fattori, poiché per frequenze fisse non vi è avvolgimento e le fasi convergono. Questo prova il trasferimento H¹ anche se A\_i non ha stime pesate ℓ¹. Per il bersaglio debole approssimare la gauge H² del §4 con gauge lisce secondo prop:YMGaugeClosedOrbits, usare continuità H²×H¹→H¹ dell'azione e diagonalizzare come in 09 §4. Le azioni dipendono solo dal tipo. □

## 6. Flusso — che cosa si guadagna conservando il termine positivo

**Corollario condizionale di confronto.** Su [0,T] assumere un flusso continuo liscio, riferimenti c\_j del §5 della nota inglese con convergenza uniforme H¹ dei potenziali e L² delle curvature, residuo ρ\_j→0 in L¹ temporale, e le stime (4.7)–(4.13), (4.15) di quella nota. Per flussi finiti con energia iniziale limitata e distanza orbitale iniziale x\_j(0)→0, si ottengono, nelle gauge minimizzanti, convergenza forte L² nel tempo a valori H¹ dei potenziali e L² spazio-tempo delle curvature. Le azioni convergono uniformemente su [τ,T] per ogni τ>0. Anche potenziali H¹ e curvature L² convergono uniformemente lì. Si può prendere τ=0 se convergono le energie iniziali.

**Prova.** Scrivere x=x\_j, k=skew z, zᵢ=(uᵢcᵢ∗−e)/hᵢ dopo gauge, h=max hᵢ, Y=‖curl\_c k‖₂. Prima di (4.14) il termine inferiore è
\(2Y^2-CxY^2-CxY-Cx^2\).
A distanza piccola è ≥Y²−C'x² per Young. Per (4.15), al punto di differenziabilità del minimo, congelando qualsiasi gauge minimizzante, si ha
\[
 \tfrac12(x^2)' + Y^2\le C'x^2+\rho_j x.
\]
La distanza è localmente Lipschitz per la disuguaglianza triangolare e la regolarità delle curve finite. Grönwall come in (4.16) esclude l'uscita e dà sup x→0. Integrando si ottiene ∫Y²→0. Si possono scegliere minimizzatori misurabili per il teorema di selezione di Kuratowski–Ryll-Nardzewski (grafo chiuso in un prodotto compatto metrico, le intersezioni con aperti nel secondo fattore hanno proiezioni Fσ). Per (4.9) e la conversione (6.4) della nota italiana la differenza dei potenziali in H¹ è ≤C(Y+x). Per (4.11) vale lo stesso per la differenza delle parti antihermitiane delle curvature. La parte simmetrica di Q è −HQ∗Q/2, di norma L² ≤HN\_j‖Q‖₂²/2=o(1) uniformemente, N\_j=√(pq²). Segue anche convergenza L¹ temporale delle energie.

Le energie finite sono decrescenti. Su intervalli interni le medie a sinistra e destra danno convergenza puntuale al limite continuo. All'estremo T la media sinistra dà il limsup e thm:YML2Liminf il liminf grazie alla convergenza uniforme L² dei potenziali. Una griglia finita e la continuità del limite danno uniformità su [τ,T]. In zero occorre il dato energetico aggiuntivo.

Infine per qualsiasi successione t\_j→t nell'intervallo di uniformità, i potenziali convergono fortemente L² al valore liscio in t. L'identificazione debole della curvatura nella prova di thm:YML2Liminf e la convergenza delle norme danno convergenza forte L² delle curvature. Da (4.11)
\(Y\le\|S(u)-S(c)\|_2+Cx(Y+x)+o(1)\),
quindi Y→0 per assorbimento. Il criterio sequenziale su un compatto conclude. Per l'identità di dissipazione anche gli integrali delle norme quadrate delle velocità sullo stesso intervallo convergono, per differenza delle energie agli estremi. □

## 7. Limiti della conclusione e controlli

- L'argomento spettrale richiede stazionarietà esatta. Una piccola derivata della plaquette non dà proiezioni quasi parallele senza controllo delle lacune spettrali. L'equicoercività di tutti i sottolivelli e la compattezza per gradienti infinitesimi restano problemi distinti.
- La piccolezza dell'eccesso non forza compattezza H¹ forte su un sottolivello fisso. Nel libero di rango uno prendere u₁=1, u₂=exp(ih₂ ε cos(Nx₁)/N), dove il coseno è (U^N+U^{-N})/2, N→∞ e Nh₁→0 con 2N<K. Il potenziale tende a zero in L². La plaquette è l'esponenziale della differenza dei due coseni moltiplicata per ih₂ε/N, con argomento O(Hε). Per ortogonalità YM→ε²/2. Un limite forte H¹ dopo gauge avrebbe curvatura di quella norma per la formula di plaquette e H¹→L⁴ uniforme, ma sarebbe equivalente a zero per il lemma 2.2 di 09. Questo verifica anche l'ostruzione all'uniformità energetica in t=0.
- Il §6 non risolve la prosecuzione globale a dati H¹. Per il problema liscio va controllato il generatore diagonale della (3.4) nella formula mild. Una via è estendere la non linearità come P N(Pa), con P(x)=ΠxΠ, e applicare 1−P all'equazione distribuzionale ottenuta. La componente complementare risolve un problema lineare omogeneo con dato nullo, unico per la stessa stima integrabile del calore. La sola invarianza formale del corner non basta a farlo preservare da ogni iterazione col calore ambiente.
- Riferimenti consultati in Biblio. M. A. Rieffel, Critical Points of Yang–Mills for Noncommutative Two-Tori, J. Differential Geometry 31 (1990), 535–546, teoremi 2.1 e 4.1 per la struttura continua. L. Griguolo e D. Seminara, Classical Solutions of the TEK Model and Noncommutative Instantons in Two Dimensions, §§4–5 per i blocchi di tipo I e II e il limite. Qui l'esclusione dell'altra branca del seno discende dalla specifica stima di blocco del libro. Non ho identificato il modello TEK con quello rettangolare.
