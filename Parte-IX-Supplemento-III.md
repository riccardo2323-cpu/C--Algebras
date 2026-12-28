# Parte IX, supplemento III — Flusso a energia iniziale infinita e Palais–Smale in norma duale

Nota di ricerca su `C_-algebras.tex`, 771bc72. I risultati sono proposti con dimostrazione, non certificati da una revisione esterna. Usiamo la geometria rettangolare del libro. I numeri dei paragrafi preceduti da II si riferiscono al supplemento II. Il nucleo dei §§1–3 è finito-dimensionale. In particolare non richiede la disuguaglianza di Nash, Palais–Smale o la compattezza globale di II.

## 1. La stima che elimina l'energia del campo da confrontare

Usiamo il prodotto reale tracciale, norme delle coppie in somma quadratica, e le notazioni della nota inglese. Sia c un riferimento ammissibile con estensioni unitarie ambienti Cᵢ=1+hᵢTᵢ, sia u un altro campo, senza ipotesi energetica. Scriviamo
\[
 R=\|Q(c)\|_2,\quad B=\sum_i\|T_i\|_4,\quad A=1+B^2+R.
\]
Le differenze D e le traslazioni β sono relative a c. Scegliere una gauge di u che minimizzi la distanza riscalata x da c e porre
\[
 g_i=u_i c_i^*=e+h_i z_i,\quad k_i=(z_i-z_i^*)/2,\quad
 x=\|z\|_2,\quad y=\|D_1 k_2-D_2 k_1\|_2.
\]
Esistono δ>0 e C uniformi per cui, se x≤δ,
\[
 \boxed{\quad\langle G(u)-G(c),k\rangle\ge y^2-C A^2 x^2,\qquad
 \|Q(u)-Q(c)\|_2\le C(y+Ax).\quad} \tag{1}
\]
Servono solo le stime uniformi di Fourier, Hölder e il limite superiore uniforme di η=max hᵢ√(pq²). Nel libro η tende a zero. In particolare nessun vincolo sul semicerchio della plaquette è richiesto.

**Prova.** Sia H=‖Dz‖₂ e Z₄=‖z‖₄. La variazione di gauge dà ΣDᵢ†kᵢ=0. La differenza fra D e la differenza ordinaria Δ applicata a z costa al più CBZ₄ in L² per
\[
 C_i\alpha_i(z)C_i^*-\alpha_i(z)
 =h_i(T_i\alpha_i(z)C_i^*+\alpha_i(z)T_i^*).
\]
Da Gagliardo–Nirenberg finita, (4.1) della nota inglese, segue
\[
 Z_4^2\le Cx(H+x+BZ_4)\le C'x(H+(1+B^2)x).
\]
Nell'identità di Hodge per k il commutatore misto costa al più CRZ₄². Infatti
\[
 [D_1^\dagger,D_2]=-\beta_1^{-1}[D_1,D_2]\beta_1^{-1},\quad
 [D_1,D_2]f=(\operatorname{Ad}P(c)-I)\beta_2\beta_1(f)/(h_1h_2).
\]
Si espande la differenza di coniugi in due termini, usando Hölder con esponenti 2,4,4 nell'accoppiamento. Inoltre zᵢ−kᵢ=−hᵢzᵢ∗zᵢ/2, quindi ‖D(z−k)‖₂≤CηxH. Assorbire per x piccolo e usare Young sul termine RxH. Risulta
\[
 H+\|\Delta z\|_2\le C(y+Ax),\qquad Z_4^2\le Cx(y+Ax). \tag{2}
\]
Qui BZ₄≤C(y+Ax) perché B²≤A.

Posti Z=g₁β₁(g₂), W=g₂β₂(g₁), l'identità di plaquette è
\[
 Q(u)W-ZQ(c)=\operatorname{curl}z+
 z_1\beta_1(z_2)-z_2\beta_2(z_1).
\]
Moltiplicare **prima** per W∗ a destra. Poiché ‖Z−e‖∞+‖W−e‖∞≤Cηx, sottraendo Q(c) e curl k si ottiene
\[
 \|Q(u)-Q(c)-\operatorname{curl} k\|_2
 \le C\{\eta x R+\eta xH+Z_4^2\}\le C(xy+Ax).
\]
Il curl di k è antihermitiano. Dunque la stessa stima vale con S=skew Q. In particolare ‖S(u)‖₂≤C(y+A). Per la variazione finita (4.5),
\[
 \langle G(u)-G(c),k\rangle
 =2\langle S(u)-S(c),\operatorname{curl}k\rangle+
 2\langle S(u),(\operatorname{curl}_u-\operatorname{curl})k\rangle .
\]
L'ultima differenza ha norma ≤CZ₄² espandendo Ad(gᵢ)−I. Il membro destro è pertanto almeno
\[
 2y^2-C(xy^2+Axy+A^2x^2).
\]
Ridurre δ, applicare Young e ottenere (1). Vale inoltre
\[
 \|k\|_{1,u}:=(\|k\|_2^2+\sum_{i,l}\|D_i^u k_l\|_2^2)^{1/2}
 \le C(y+Ax). \tag{3}
\]
Questo segue dalla medesima espansione. □

## 2. Dissipazione integrata senza controllo iniziale

Se u è il flusso finito e c è una curva di confronto con residuo di norma ρ dopo sottrazione di una direzione di gauge, dalla derivazione di II §9 segue, finché x≤δ,
\[
 \tfrac12(x^2)' +y^2\le CA^2 x^2+\rho x . \tag{4}
\]
La gauge minimizzante si congela al tempo di derivazione. L'ortogonalità alla direzione di gauge segue anche per il secondo argomento dall'isometria simultanea. L'infimo della distanza è localmente Lipschitz per la disuguaglianza triangolare. Le stime valgono per qualsiasi minimizzatore al tempo di differenziabilità. Per integrare si può sostituire y² con la sua minima scelta sul compatto dei minimizzatori, funzione semicontinua inferiormente.

Per un riferimento **statico** liscio recuperato a ogni livello, A e ρ=‖G(c)‖₂ sono limitati uniformemente per la consistenza del gradiente di II §9. Se x(0)≤δ/4, esiste τ>0 dipendente dal riferimento ma indipendente da j e dall'energia di u tale che per t≤τ
\[
 x(t)\le e^{C_c t}(x(0)+C_c t),\qquad
 \int_0^t\mathrm{YM}_j(u(r))\,dr\le C x(0)^2+C_c t . \tag{5}
\]
Infatti integrare (4), usare x≤δ, e stimare YM≤C(y²+A²) mediante (1). Il coefficiente di x(0)² nella seconda stima è indipendente dal riferimento. L'argomento per la prima stima usa la radice regolarizzata di x² e la continuità per escludere l'uscita.

Supponiamo che i potenziali iniziali convergano modulo gauge in coefficienti L² a un qualunque a₀ antihermitiano L² nel corner. Approssimare a₀ con campi lisci f a errore ε arbitrariamente piccolo e usare (5) con il recupero di f. Scriviamo d_j(u,a) per l'infimo sulle gauge finite della differenza L² in coefficienti fra potenziale e bersaglio a. Allora
\[
 \lim_{t\downarrow0}\limsup_j\sup_{r\le t}d_j(u_j(r),a_0)=0,\qquad
 \lim_{t\downarrow0}\limsup_j\int_0^t\mathrm{YM}_j(u_j(r))\,dr=0. \tag{6}
\]
L'ordine dei limiti è essenziale. Per f fissato mandare prima j all'infinito e poi t a zero, infine ε a zero. Non compare un prodotto fra l'errore di approssimazione e una norma alta di f. Per monotonia, in particolare,
\[
 \lim_{t\downarrow0}\limsup_j t\,\mathrm{YM}_j(u_j(t))=0 .
\]
L'energia è uniformemente limitata su ogni intervallo separato da zero.

## 3. Palais–Smale finito nella norma duale covariante

Definire
\[
 \gamma_j(u)=\sup_{X_i^*=-X_i,\ \|X\|_{1,u}\le1}
 |\langle G_j(u),X\rangle|.
\]
Questa quantità è gauge invariante ed è al più ‖G_j(u)‖₂. 

**Proposizione.** Per una successione con γ_j→0 basta una delle seguenti condizioni.

1. I potenziali ammettono una sottosuccessione convergente L² modulo gauge, anche senza una stima dell'energia.
2. Le energie sono limitate, assumendo il teorema di equicoercività di II §4.

Si ottiene dopo estrazione e gauge convergenza forte H¹ verso un critico liscio, con convergenza forte L² delle curvature. La regolarità liscia del limite usa il risultato sui critici deboli del primo supplemento.

**Prova.** Nel primo caso scegliere un riferimento liscio fisso entro δ/4 dal limite L². Nelle gauge minimizzanti (1) e (3) implicano
\[
 y^2\le CA^2x^2+C\gamma_j(y+Ax)+\|G(c)\|_2 x .
\]
Dunque y è limitato e così l'energia e la norma H¹ dei potenziali per (1), (2) e la conversione polare. Nel secondo caso la precompattezza richiesta viene da II §4, che usa soltanto la versione precedente in gradiente L², senza circolarità.

Estrarre limite debole H¹ e forte L² degli attuali potenziali, denotato b. La curvatura converge debolmente a F(b) per l'identificazione del capitolo 93. Per test antihermitiani lisci X recuperati per compressione, Dᵢ^u Xⱼ converge fortemente L² a Dᵢ^b X. Infatti nella carta polare espandere Ad(e+hᵢaᵢ) dopo il trasporto polare. I due termini lineari convergono per coefficienti L² contro moltiplicatori lisci e il termine quadratico è O(hᵢ‖aᵢ‖₄²). La parte simmetrica di Q tende a zero per Q+Q∗=−h₁h₂Q∗Q e la stima di blocco. Ne segue per (4.5) che b è stazionario, dato che le norme dei test in (3) sono limitate. Trasformarlo in critico liscio b' mediante una gauge H². Approssimando tale gauge con gauge lisce e poi sollevandole, la distanza x dal recupero di b' tende a zero. Ripetere la disuguaglianza visualizzata con questo riferimento. Ora y→0, e (1)–(2) danno le convergenze forti. □

In particolare la prima implicazione fino alla stazionarietà H¹ è indipendente dalla prova globale di Nash. La stima (1) è più forte del semplice controllo dell'energia in un intorno L² per campi quasi stazionari.

## 4. Il quoziente completo e il confronto tra fibre

Sia V lo spazio reale degli antihermitiani L² del corner in due componenti e G¹ il gruppo delle unitarie H¹ della chiusura tracciale del corner. Consideriamo
\[
 \mathcal X=V/\mathcal G^1,\qquad
 d([a],[b])=\inf_{v\in\mathcal G^1}\|v\cdot a-b\|_2 .
\]
Nessuna curvatura è richiesta. Le orbite sono chiuse. Infatti se v_n·a→b allora D⁰v_n=v_n a−(v_n·a)v_n è limitato in L². Rellich e le derivate esterne di P danno convergenza forte L² dopo estrazione, limite unitario per Hölder, e l'identità passa contro test lisci. Il limite è H¹. Il quoziente è completo perché da una successione di Cauchy si estrae una sottosuccessione a salti sommabili e si scelgono iterativamente rappresentanti con salti ancora sommabili. Le classi lisce sono dense per troncamento e compressione.

**Lemma di distanza.** Se due campi finiti convergono modulo gauge in coefficienti L² ad a,b∈V, la distanza orbitale finita fra loro converge a d([a],[b]). 

Per il limsup usare la densità delle gauge lisce in G¹ di II §8, la continuità dell'azione su ciascun potenziale L² e il sollevamento polare del capitolo 94. Per il liminf fissare rappresentanti A_j→a, B_j→b e gauge ottime v_j. Scrivere L_j per il potenziale trasformato di A_j. È limitato in L² perché ‖L_j−B_j‖₂≤‖A_j−B_j‖₂. La formula
\[
 D_i^w v_j=v_j A_{i,j}-L_{i,j}\beta_i^w(v_j)
\]
dà compattezza forte L² delle gauge come in II §8. Estrarre anche L_j debolmente convergente a L. Il prodotto col fattore debole passa poiché, contro un test polinomiale, l'altro fattore converge fortemente L². Infatti βᵢ^w(v_j)−v_j→0 in L² e i test agiscono per un numero finito di traslazioni a fasi convergenti. Si ricava L=v·a. La semicontinuità debole conclude. Il lemma vale anche lungo tempi variabili per bersagli convergenti. Nessuna energia entra nella dimostrazione.

## 5. Tutto L² come spazio iniziale

**Teorema proposto.** Su X esiste un unico semiflusso continuo che prolunga quello liscio. A ogni tempo positivo si ottiene una classe liscia. Per ogni T finito la mappa iniziale in C([0,T],X) è localmente lipschitziana. La convergenza dei flussi finiti vale per qualunque successione iniziale convergente modulo gauge in L², senza controllo sulle energie iniziali. Si ha convergenza uniforme orbitale su [0,T], convergenza delle energie in L¹(0,T) e uniforme sui compatti di (0,T]. Sui medesimi compatti positivi si ha inoltre convergenza forte H¹ dei potenziali e L² delle curvature nelle gauge di confronto con rappresentanti lisci.

Le dipendenze continue sono la costruzione locale L² di II §5 e la prosecuzione liscia di II §6. La prova non usa II §§1–4 né il teorema di recupero sul dominio massimale.

**Passo 1. Integrabilità del riferimento.** Prendere la soluzione modificata b da a₀∈V, liscia a tempi positivi e continua L² fino a zero. Si ha
\[
 \int_0^{T_0}\left(\|b\|_{H^1}^2+\|b\|_4^4+
                   \|F(b)\|_2^2\right)\,dt<\infty . \tag{7}
\]
Per v=b−f, con f liscio scelto vicino ad a₀, la norma L² di v è piccola su un primo intervallo. Usare l'espansione ambiente di (5) di II e testare con v a tempi positivi. Il laplaciano dà −2‖δv‖₂². I soli termini senza fattori fissati di ordine inferiore si maggiorano con
\[
 C\|v\|_4^2\|\delta v\|_2+C\|v\|_4^4 .
\]
Tutti gli altri hanno costo ≤ε‖δv‖₂²+C_{f,ε} per ‖v‖₂≤1. Infatti quelli con una derivata ed un solo v non derivato si stimano per Cauchy–Schwarz, e per i cubici nell'accoppiamento si usa ‖v‖₃³≤‖v‖₂‖v‖₄². Gagliardo–Nirenberg e la piccolezza di ‖v‖₂ assorbono i due termini principali, con soglia indipendente da f. Integrare da s>0 e mandare s a zero. Segue il controllo delle quarte potenze e quindi della curvatura. Dopo il primo intervallo usare la regolarità liscia.

**Passo 2. Confronto fino al bordo.** Su [s,T₀] recuperare b(t) con i link di II §9. Il residuo dopo sottrazione della tangente di gauge tende uniformemente a zero per s fissato. Le espansioni del trasporto e della plaquette in II §9 danno uniformemente su tale intervallo
\[
 A_j(t)\to A_b(t)=1+
 \left(\sum_i\|[P,\delta_iP]+b_i(t)\|_4\right)^2+\|F(b(t))\|_2 .
\]
Per le norme L⁴ basta la convergenza dei prodotti tracciati di quattro fattori, per troncamento in ℓ¹. Per (7), l'integrale di A_b² è finito fino a zero. La (4) implica pertanto, finché x≤δ,
\[
 \sup_{s\le t\le T_0}x_j(t)\le
 \exp\left(C\int_s^{T_0} A_j^2\right)
 \left(x_j(s)+\int_s^{T_0}\rho_j\right).
\]
Il limsup del fattore esponenziale ha maggiorante indipendente da s. Per (6) e b(s)→a₀ si ha lim_{s↓0} limsup_j x_j(s)=0. Prima scegliere s piccolo, poi j grande. L'uscita è esclusa e si ottiene convergenza su ogni intervallo interno. La (6) e la continuità di b danno l'uniformità fino a zero. Proseguire da T₀ in gauge temporale liscia usando b(T₀). Sui tratti sovrapposti a tempi positivi l'ODE di gauge liscia di II §6 identifica le orbite. Non occorre risolvere tale ODE fino a zero.

**Passo 3. Unicità e dipendenza dai dati.** La costruzione è indipendente dal rappresentante di a₀. Infatti ogni dato L² ha successioni iniziali finite convergenti per approssimazione liscia diagonale, e lo stesso campo finito converge modulo gauge ad ogni rappresentante della stessa classe per il sollevamento delle gauge lisce e II §8. Applicare il passo 2 due volte e il lemma di distanza per identificare gli esiti. Ripartire da tempi positivi e usare l'unicità liscia dà la proprietà di semiflusso.

Per dati vicini a₀ e a₀' confrontare la successione da a₀' col riferimento costruito da a₀. Al tempo s la distanza tende a quella dei due esiti per il lemma del §4. Per s↓0 questa tende a d([a₀'],[a₀]). L'argomento di non uscita funziona per tale distanza minore di δ diviso il doppio del maggiorante esponenziale, includendo il tratto liscio fino a T. Si ottiene
\[
 \sup_{0\le t\le T}d(S_t[a_0'],S_t[a_0])
 \le K(a_0,T)\,d([a_0'],[a_0]).
\]
Per la forma lipschitziana a due punti in un intero intorno serve uniformità rispetto al centro. Scegliere rappresentanti in una palla L² attorno ad a₀. Il punto fisso di II §5 ha tempo e costante di dipendenza uniformi dopo riduzione della palla. Nel passo 1 si può dunque scegliere lo stesso f, con la stessa piccolezza sul primo intervallo. Su un istante interno comune le norme H^k sono uniformi per l'induzione di II §5, ad esempio per k≤5. Le stime di prosecuzione di II §6 dipendono da queste norme iniziali e da T, dunque controllano uniformemente l'integrale di A_b² sul tratto temporale liscio (basta H¹ limitato). Ridurre ancora la palla affinché ogni coppia soddisfi la soglia. Ne segue la dichiarata proprietà locale. L'unicità fra prolungamenti continui segue per densità delle classi lisce. Anche una curva continua in X da a₀ che segue il flusso liscio su ogni intervallo interno coincide col semiflusso, ripartendo da s e passando a zero per la stima uniforme in tempo.

**Passo 4. Energie.** Su ogni intervallo interno la (4) dà ∫y²→0. La (1) implica convergenza forte delle curvature nello spazio-tempo in gauge minimizzante, quindi delle energie in L¹. La (6) e (7) danno L¹ fino a zero. La monotonia e la continuità del limite su tempi positivi danno convergenza uniforme delle energie lì, usando medie laterali ed estendendo l'intervallo finale. Per t_j→t>0 in una carta liscia il limite debole delle curvature è identificato dal capitolo 93. La convergenza delle norme lo rende forte. Dalla stima prima di (1) segue y≤‖Q(u)−Q(c)‖₂+Cxy+CAx, quindi y→0. La (2) e la formula polare di II §4 danno convergenza H¹. Per raccordare due carte si usano intervalli lisci sovrapposti e la gauge liscia sul raccordo. □

**Precisazione sulla convergenza iniziale.** La topologia è quella della distanza orbitale in coefficienti. La convergenza uniforme a tempo zero delle energie reali richiede ancora energie iniziali convergenti a un valore finito, come mostra il primo supplemento §7. L'energia a tempo zero come funzione a valori estesi si può invece definire con valore +∞ quando F(a₀) non appartiene a L², usando il rappresentante iniziale. Se restasse limitata lungo tempi decrescenti, la convergenza L² di b(t) e la convergenza distribuzionale del curl e del prodotto darebbero F(a₀)∈L². Per a₀ nel dominio energetico la continuità segue dal §7 di II. Ne consegue in ogni caso
\[
 \lim_{t\downarrow0}\mathrm{YM}(S_t[a_0])=\mathrm{YM}([a_0])
 \quad\text{in }[0,+\infty].
\]
L'invarianza del dominio energetico per G¹, applicata anche alla gauge inversa, è quella di II §8.

## 6. Quali ipotesi geometriche si possono eliminare

Per i §§1–2, 4–5 e per la parte locale del §3 non sono indispensabili né l'irrazionalità del limite né una frame di Heisenberg, né i due periodi particolari del libro. Ecco un modello più generale con prova delle interfacce che cambiano.

Sia θ reale qualsiasi, anche razionale o zero. Sia P una proiezione liscia arbitraria in M_b(A_θ), b finito. Si scelgano frazioni ridotte p_j/q_j→θ, anche costanti se consentito, e periodi
\[
 K_j=q_j M_j,\quad L_j=q_j N_j,\quad
 K_j,L_j\to\infty,\qquad
 \sup_j\frac{\max(M_j/N_j,N_j/M_j)}{q_j}<\infty .
\]
M_j,N_j sono interi positivi. Si mantengono le derivazioni, la traccia dei coefficienti, le automorfie e le maglie 2π/K, 2π/L. Sono ammessi ad esempio K=L=q per q→∞ e, a parametro razionale fisso, raffinamenti a rapporto limitato. Nessuna velocità di approssimazione di θ è imposta.

**Blocchi e stime.** Per C e S del lemma YMFiniteBlocks usare U_{ab}=exp(2πia/K)C, V_{ab}=exp(2πib/L)S, 0≤a<M, 0≤b<N. La relazione SC=exp(2πip/q)CS, i periodi e i valori centrali di U^q,V^q si verificano direttamente. Le proiezioni centrali isolano ogni coppia tramite Fourier finita, e C,S generano M_q poiché gli autovalori di C sono distinti e S li percorre ciclicamente. Per dimensione si ottiene la somma di MN blocchi. La traccia normalizzata media le tracce normalizzate dei blocchi, come si vede sui monomi. Vale perciò ‖x‖∞≤√(MNq)‖x‖₂ anche con traccia matriciale esterna non normalizzata. Il parametro η della dimostrazione di (1) è precisamente
\[
 2\pi\sqrt{\max(M/N,N/M)/q}.
\]
Basta che sia limitato. I conteggi per Gagliardo–Nirenberg sono superiori su tutta la griglia infinita e quindi uniformi anche su rettangoli. Nella stima della parte simmetrica conta h₁h₂√(MNq)→0.

**Proiezioni senza ipotesi di frame.** Periodizzare i coefficienti ordinati di P e simmetrizzare ottenendo d_j=d_j∗. In ogni norma ℓ¹ con peso (1+|k|)^s, s intero non negativo, d_j→P e d_j²−d_j→0. Infatti le fasi dei prodotti e dell'involuzione convergono su ogni finestra fissa, i pesi sono submoltiplicativi sui rappresentanti centrati e le code di P sono sommabili con ogni peso. Porre
\[
 e_j=\tfrac12\left[1+(2d_j-1)(1+4(d_j^2-d_j))^{-1/2}\right].
\]
Il prodotto che si somma a 1 è un'involuzione autoaggiunta per calcolo funzionale. La serie binomiale converge per j grande a ogni ordine fissato e dà e_j→P con tutti i pesi. Non occorre imporre la traccia a priori. La convergenza al peso zero implica quella delle tracce, e ‖αᵢ(e_j)−e_j‖∞=O(hᵢ) rende equivalenti i supporti. In particolare i ranghi coincidono lungo le traslazioni dei vertici che agiscono transitivamente.

**Trasporti e consistenza.** Per e=e_j, f=αᵢ(e) usare wᵢ parte polare unitaria ambiente di ef+(1−e)(1−f). L'operatore intreccia f ed e, il quadrato del modulo è 1−(e−f)². Pertanto
\[
 w_i=1+h_i[e,\Delta_i e]+O_{\ell^1_s}(h_i^2)
\]
per ogni s fissato. Infatti, posto X=(f−e)/hᵢ, il termine lineare iniziale è (2e−1)X e vale (2e−1)X−[e,X]=eX+Xe−X=−hᵢX². Si ottiene il limite [P,δᵢP] e il controllo trasversale usando un peso in più. Il trasporto di corner è wᵢ f. Per riferimento liscio b la moltiplicazione a sinistra per exp(hᵢ bᵢⱼ) nell'ambiente dà la stessa espansione con termine aggiunto bᵢ. La formula della differenza dei due cammini di II §9 verifica la consistenza della curvatura e della sua differenza aggiunta. Per campi con soli potenziali convergenti L² basta la stessa espansione distribuzionale. Precisamente usare l'identità di §1 con riferimento w. I termini quadratici convergono contro test per troncamento L², quelli lineari per spostamento della differenza aggiunta sul test, mentre Q(u)(W−e) tende a zero in L¹ per Hölder se Q(u) è limitata in L², poiché ‖W−e‖₂≤C max hᵢ x. Il risultato è F⁰+curl⁰ a+[a₁,a₂]. L'identificazione debole usata al §5 segue così senza condizioni aritmetiche sul limite. I sollevamenti di gauge lisce si costruiscono comprimendo e correggendo polarmente come sopra, con convergenza pesata delle differenze.

**Parte continua.** Le prove locali di II §§5–6 usano soltanto Fourier a fasi unitarie, P liscio, traccia fedele, derivazioni commutanti nell'ambiente e regola di Leibniz. La formula [D₁,D₂]=ad F nel corner si ottiene calcolando il commutatore delle connessioni compresse, indipendentemente dal centro. Per l'argomento di densità di II §8 il calore resta la media gaussiana delle stesse rotazioni dei due generatori. Questo verifica anche il caso commutativo. Si conclude che il teorema di flusso del §5 si estende al modello qui definito. Non si trasferisce con questo argomento la classificazione aritmetica dei critici del supplemento I né la prova globale di II §§1–4.

## 7. Classe variabile e limiti delle generalizzazioni

Nel modello originario c'è una rimozione parziale dell'ipotesi di classe fissa, utile proprio per la compattezza globale. Supporre date proiezioni a rango costante R_j nei blocchi e r_j=R_j/q_j≤C, con campi a energia ≤M. Sia t inverso di p modulo q. Dalla prova per determinante di prop:YMChargeCongruence, che usa soltanto il rango e la traccia, si ha per la carica principale κ_j
\[
 |\kappa_j|\le 2\pi(1+o(1))\sqrt{CM},\qquad
 \kappa_j\equiv tR_j\pmod {q_j}.
\]
Dunque ν_j=κ_j e m_j=(R_j−p_jκ_j)/q_j sono interi limitati. Dopo estrazione sono costanti. Se θ è irrazionale e i ranghi sono positivi, la dimensione limite è positiva. Le coppie così ottenute sono le **classi effettive**. Etichette a priori diverse che differiscono di multipli di (−p_j,q_j) non sono distinte dal rango finito.

Per passare alla frame standard di questa classe scegliere a ogni vertice un'isometria parziale rettangolare v con v∗v=e originale e vv∗=e standard, possibile per uguaglianza dei ranghi. Il trasporto uᵢ↦v uᵢ αᵢ(v∗) manda i due supporti in quelli prescritti, coniuga la plaquette e intreccia βᵢ sulle sezioni x↦vxv∗ per cancellazione di αᵢ(v∗v). Conserva la traccia sui corner e quindi distanze, energia e norma duale. Si applica II §4 o il §3 dopo questo cambio di frame. Non si deduce un controllo delle derivate di v nella frame originaria. In frame di dimensione esterna b fissa il vincolo r_j≤b è automatico.

**Due ostacoli effettivi.**

* Per la sola stazionarietà non si può chiedere compattezza forte H¹ senza controllo energetico o una condizione sostitutiva. Nel libero di rango uno con K,L pari, prendere u₁=1 e u₂=U^{K/2}. Allora α₁(u₂)=−u₂, la plaquette è −1, il gradiente è nullo e YM=4/(h₁h₂)² diverge. Sono disponibili sottosuccessioni con q pari scegliendo razionali ridotti a denominatore potenza di due. Un limite forte H¹ dei potenziali imporrebbe energia limitata per la formula della plaquette e l'immersione uniforme in L⁴. Il §3 esclude persino una sottosuccessione convergente L² modulo gauge per questo esempio.
* Per il flusso, la continuità in zero nella metrica orbitale impone convergenza iniziale in quella metrica se si chiede convergenza uniforme su [0,T]. Per vedere che l'assenza del limite di energia è sostanziale anche con dato limite liscio, nel libero porre u₁=1, u₂=exp(ih₂ N^{-1/2} cos(Nx₁)), con N→∞, Nh₁→0, 2N<K. Il potenziale tende a zero in L². L'argomento di plaquette è la differenza traslata dell'esponente reale, uniformemente O(h₁h₂√N). Per ortogonalità dei due monomi e sin(x)/x→1 l'energia è asintotica a N/2. Si applica comunque il §5.

**Conclusione di portata.** L'estensione al dato L² riguarda il semiflusso orbitale. Non dimostra che ogni possibile soluzione distribuzionale in gauge temporale sia unica, né che il potenziale originale sia liscio senza cambiare gauge. Non si impone al tempo iniziale una curvatura definita in L². La convergenza a tempi positivi e il controllo integrato sostituiscono precisamente la stima uniforme che manca al bordo.
