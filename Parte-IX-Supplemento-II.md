# Parte IX, supplemento II — Compattezza, flusso e dominio massimale

Nota di ricerca, base 771bc72. Le proposizioni che seguono sono proposte di dimostrazione, da sottoporre a revisione indipendente. Si usano le frame, i quozienti razionali, le normalizzazioni e le approssimanti effettive della Parte IX. Nessuna uniformità per classe variabile. Le gauge finite si scrivono a sinistra. Per Palais–Smale uso il gradiente nella metrica dei link divisi per i rispettivi passi, come in (4.5) della nota inglese. La topologia continua debole di regolarità più bassa sarà specificata nel §8.

## 1. Un lemma di non concentrazione per due olonomie

Scrivo N=R=mq+νp, N comparabile a q, tr=Tr/N, norme di Schatten normalizzate salvo HS che indica la norma euclidea non normalizzata. Siano X,Y unitari e ω di ordine d=N/g con g fissato,
\[
 \|XY-\omega YX\|_2\le C q^{-2}.
\]
Pongo U₁=Ad X, U₂=Ad Y, Dᵢ=q(Uᵢ−1), L=Σ Dᵢ∗Dᵢ (qui ∗ sull'operatore indica l'aggiunto hilbertiano), E(f)=Σ‖Dᵢf‖₂². Allora uniformemente
\[
 \|f\|_2^4\le C'(\mathcal E(f)+\|f\|_2^2)\|f\|_1^2. \tag{1}
\]

**Dimostrazione.** Per il matching del capitolo 95, gli autovalori di X lungo ciascun ciclo di lunghezza k distano al più C₁/q dalla progressione λω^b. Infatti la somma dei moduli degli errori angolari su tutto il matching è ≤πN‖XY−ωYX‖₂/2. Un ciclo di lunghezza non divisibile per d consuma almeno 2π/d di tale somma. Quelli divisibili sono al più g. Pertanto ogni arco di lunghezza 1/q contiene un numero limitato di autovalori con molteplicità, anche per cicli corti. Ne segue
\[
 \sup_{|z|=1}\sum_r(1+q^2|\lambda_r-z|^2)^{-1}\le C_2 .
\]
Per una base ortonormale propria e\_r di X, le colonne v\_b=Y^b e\_r, 0≤b<m≤cq, hanno costante di Bessel uniforme, con c piccolo fisso. Infatti sia B la norma al quadrato della matrice di queste colonne e A=XY−ωYX. Per telescopaggio
\[
 \|(X-\lambda_r\omega^b)v_b\|^2
 \le m\sum_{l<m}\|A v_l\|^2\le m B\|A\|_{\mathrm{HS}}^2\le C_3 mB/q^3 .
\]
Nella riga s della matrice delle colonne applicare Cauchy–Schwarz alla somma contro coefficienti ξ\_b con pesi w\_{sb}=1+q²|λ\_s−λ\_rω^b|². La somma in b dei reciproci è limitata per la spaziatura della progressione (c scelto con cq≤d). Sommando in s si trova B≤C₄(1+C₃mB/q). Assorbire scegliendo c abbastanza piccolo. Vale anche per Y^{-b}, sostituendo ω con il suo inverso.

Per scalari z\_r si ha
\[
 \sum_{a<m}|\sum_r z_r\lambda_r^a|^2\le C q\sum_r|z_r|^2 .
\]
Infatti maggiorare la finestra con il doppio dei pesi triangolari 1−|a|/(2m) per |a|≤2m. Il nucleo di Fejér è limitato da C m/(1+m²|λ\_r−λ\_s|²), le somme di riga sono O(q) per il conteggio sugli archi, quindi applicare Schur. Con z\_r dati dalle componenti di w e Y^b v nella base di X, la stima di Bessel per Y^{-b}e\_r dà
\[
 \sum_{a,b<m}|\langle w,X^aY^b v\rangle|^2\le Cq\|w\|^2\|v\|^2 .
\]
Per decomposizione in valori singolari la media M\_m degli Ad(X^aY^b) manda L¹ in norma operatore con norma ≤C(q/m)² (per un termine di rango uno usare Cauchy–Schwarz sui due coefficienti matriciali). Inoltre ‖f−M\_m f‖₂≤2(m/q)√E(f) per telescopaggio. Accoppiare f con la somma dei due termini. Scegliere m come parte intera di cq‖f‖₂/(‖f‖₂+√E), riducendo c per assorbire. Se l'argomento è <2 usare direttamente ‖f‖₂≤√N‖f‖₁ e √E+‖f‖₂≥cq‖f‖₂/2. Si ottiene (1). □

## 2. Dal quasi parallelismo a proiezioni ben controllate

**Lemma.** Se T=T∗ ha norma L² limitata ed E(T)→0, dopo estrazione esistono numeri reali distinti t\_l e una partizione dell'unità in proiezioni P\_l con
\[
 \|T-\sum_l t_l P_l\|_2=o(1),\quad
 \liminf\operatorname{tr}P_l>0,\quad
 \sum_i\|D_iP_l\|_4=o(1). \tag{2}
\]

**Prova.** Il semigruppo exp(−sL) è media di automorfismi, per la serie esponenziale di q²Σ(Uᵢ+Uᵢ^{-1}) con fattore scalare. È contrattivo in L¹ ed L∞. Applicando (1) a f\_s=exp(−s(1+L))f si ha (‖f\_s‖₂²)'≤−c‖f\_s‖₂⁴/‖f‖₁². Integrare e dualizzare per ottenere
\[
 \|e^{-sL}\|_{2\to\infty}\le C s^{-1/2},\quad 0<s\le1.
\]
Pongo B=exp(−L)T. È limitato in norma operatore, ‖B−T‖₂+√E(B)+‖LB‖₂→0 per il calcolo spettrale. Inoltre per ogni Z
\[
 \|Z\|_\infty\le C(s^{-1/2}\|Z\|_2+\sqrt s\,\|LZ\|_2) \tag{3}
\]
integrando Le^{-tL}Z. 

Dettaglio essenziale sulle differenze seconde. Pongo Y²=Σ‖DᵢDₖB‖₂² e W²=Σ‖DᵢB‖₄². Per f=DᵢB autoaggiunto,
\[
 \|f\|_4^4=\langle B,D_i^*(f^3)\rangle
 \le3\|B\|_\infty\|f\|_4^2\|D_i^* f\|_2 .
\]
Qui si espande la differenza all'indietro sui tre fattori. Quindi W²≤C‖B‖∞Y. D'altra parte
\[
 Y^2\le\|LB\|_2^2+C W^2+C\|B\|_\infty Y.
\]
Infatti espandere ‖LB‖₂² come somma di
\(\langle D_k D_i^*D_iB,D_kB\rangle\).
Scambiare Dₖ con Dᵢ∗ a costo ≤C‖DᵢB‖₄‖DₖB‖₄, poi spostare Dᵢ∗ e scambiare DₖDᵢB con DᵢDₖB a costo ≤C‖B‖∞‖DᵢDₖB‖₂. I due costi seguono da Hölder, poiché ogni commutatore delle differenze è q² volte la differenza di due coniugi i cui implementatori, a fase vicino, distano O(q^{-2}) in L², anche invertendo un generatore. Dunque Y e W sono limitati.

Estrarre una misura spettrale limite di B per la traccia normalizzata, su un intervallo compatto. Per ogni polinomio reale f, E(f(B))→0 per Leibniz. La (1) implica nel limite ‖f‖₂≤C‖f‖₁, anche per funzioni continue per densità uniforme. Approssimando gli indicatori, ogni insieme di misura positiva ha misura ≥C^{-2}. Quindi la misura ha supporto finito {t\_l}. Per F(x)=∏(x−t\_l) si ha ‖F(B)‖₂→0 e ‖LF(B)‖₂ limitata. Infatti due differenze sullo stesso fattore costano Y, su fattori distinti W², e le traslazioni preservano le norme. La (3), prima a s fissato e poi per s↓0, esclude autovalori lontani anche di molteplicità uno.

Le proiezioni spettrali sui gruppi disgiunti hanno E(P\_l)→0 e differenze seconde limitate in L². Integrare su cerchi fissi la risolvente R(z)=(z−B)^{-1}, usando DᵢR=(UᵢR)(DᵢB)R e la regola del prodotto. Se una differenza colpisce UᵢR si usa Dₖ(UᵢR)=DₖR+q^{-1}DₖDᵢR, oppure direttamente la differenza di inversi con Dₖ(UᵢB). In quest'ultimo caso Dₖ(UᵢB)=DₖB+q^{-1}DₖDᵢB ha norma L⁴ limitata per ‖x‖₄≤N^{1/4}‖x‖₂. 

Per ottenere il piccolo o in L⁴, applicare più precisamente l'identità di Hodge precedente a P=P\_l. Per proiezioni P, la parte diagonale di LP rispetto a P è controllata dalle differenze al quadrato, ma questo da solo non dà piccolezza. Usiamo invece la seguente conseguenza diretta di (1) per f=DᵢP. 
L'interpolazione elementare ‖x‖₄²≤‖x‖∞‖x‖₂ dà ‖exp(−sL)‖\_{2→4}≤Cs^{-1/4}. Nella decomposizione di f in exp(−sL)f e l'integrale di exp(−tL)Lf, spezzare il semigruppo a metà. Il secondo fattore costa Ct^{-1/2}√E(f) per il teorema spettrale. Segue
\[
 \|f\|_4\le C s^{-1/4}\|f\|_2+C s^{1/4}\sqrt{\mathcal E(f)}.
\]
Qui ‖f‖₂→0 e E(f) è limitata. Questo conclude (2). □

## 3. Palais–Smale per i campi finiti

**Enunciato.** Se YM\_j≤M e ‖G\_j‖₂→0, esistono critici finiti esatti di un tipo fisso dopo estrazione, a distanza riscalata L² modulo gauge tendente a zero. Anche le energie differiscono di o(1).

**Prova.** Nella gauge ad albero di lem:YMAxialEstimates pongo C\_{ab}=Im(P\_{ab})/H con Im P=(P−P∗)/(2i). Le medie sui vertici delle norme matriciali L² al quadrato di C sono limitate. Per (4.5) della nota inglese, la somma sui lati delle differenze covarianti non divise per il passo, al quadrato in L² matriciale, è o(q^{-2}) poiché pq=O(q²) e hᵢ=O(q^{-2}). Inoltre
\[
 \sum_{ab}\|P_{ab}-1\|_2=O(q^{-2}),\qquad
 \sum_{ab}\|P_{ab}-1\|_\infty=O(q^{-3/2}).
\]
Il secondo segue moltiplicando per √N. Per la ricorsione dell'albero, rispetto ai link con soli avvolgimenti X,Y e interni identici, su ciascuna riga la somma degli errori orizzontali in norma operatore è O(q^{-3/2}), e lo stesso vale su ogni colonna per i verticali. Infatti si sommano le plaquette della striscia sotto la riga, mentre il solo lato verticale superiore usa un rettangolo di plaquette. Si applica la ricorsione con fase interna 1, conservando il flusso ζ^t all'angolo.

Scegliere una riga e una colonna con somme dei quadrati degli errori covarianti rispettivi o(q^{-3}) per media. Lungo ciascuna il costo totale è o(q^{-1}) per Cauchy–Schwarz. Fra due vertici arbitrari il costo lungo un cammino semplice di lunghezza O(q) è o(q^{-1/2}). Poiché esiste un vertice con ‖C‖₂ limitata, tutte le norme sono limitate. Sia T il valore all'intersezione. Percorrere i due cicli buoni a partire dall'intersezione. Per telescopaggio i trasporti sono X,Y a O(q^{-3/2}) in norma operatore. Quindi ‖[X,T]‖₂+‖[Y,T]‖₂=o(q^{-1}). Lungo cammini interni orizzontali e verticali senza avvolgimento si ha inoltre sup‖C\_{ab}−T‖₂=o(1).

Scrivendo ζ=exp(2πi/q), pt−qk=1 e h=pqH=4π²/q², segue
\[
 \zeta^t XYX^*Y^*=1+ihT+o_{L^2}(q^{-2}). \tag{4}
\]
Per esplicitare l'ordine dei fattori, porre B\_a=G₁(a,0), A\_a=G₁(a,q−1), V\_a=G₂(a,q−1). Allora \(A_a=P_{a,q-2}^*\cdots P_{a,0}^* B_a\) e \(A_a V_{a+1}=P_{a,q-1}V_a B_a\) per a<p−1. Qui B\_a=1 salvo B\_{p−1}=X, V₀=Y. All'ultima colonna ζ^t A\_{p−1}Y=P\_{p−1,q−1}V\_{p−1}X. Sostituendo, il membro sinistro di (4) è un prodotto delle pq plaquette, ciascuna una sola volta con segno positivo. I termini oltre il primo ordine costano O(q^{-3/2}q^{-2}) in L² per telescopaggio. La parte reale di P−1 è −(P−1)∗(P−1)/2, con lo stesso controllo sommato. Questo prova (4). In particolare vale l'ipotesi del §1 con ω=ζ^{-t}exp(ihν/(2πr\_j)), di ordine N/g.

Applicare (2). Per X e Y gli elementi fuori blocco hanno norma L⁴ o(q^{-1}). Le compressioni diagonali si correggono polarmente in unitari X\_l,Y\_l con errore L² o(q^{-2}) perché il difetto del quadrato del modulo è il prodotto di due elementi fuori blocco. L'invertibilità segue da ‖x‖∞≤N^{1/4}‖x‖₄. Comprimendo (4), ogni termine che esce e torna contiene almeno due elementi fuori blocco. I pesi dei blocchi sono separati da zero. Ne segue nelle norme normalizzate dei blocchi di rango N\_l
\[
 \|\zeta^t X_lY_lX_l^*Y_l^*-e^{iht_l}I\|_2=o(q^{-2}).
\]
Il determinante, usando gli argomenti principali dell'errore unitario e Cauchy–Schwarz, dà
\[
 n_l\equiv tN_l\pmod q,\qquad
 |n_l-2\pi (N_l/q)t_l|=o(1).
\]
Infatti la somma degli errori angolari è o(N\_l/q²), da moltiplicare per q/(2π). Dunque n\_l è intero limitato, a\_l=(N\_l−pn\_l)/q è intero limitato. Estrarre valori costanti. Σn\_l≡ν mod q implica Σn\_l=ν infine, Σa\_l=m. I ranghi limite r\_l=a\_l+θn\_l sono positivi e t\_l=n\_l/(2πr\_l).

Sostituire t\_l con n\_l/(2π(N\_l/q)) nell'esponenziale, a costo o(q^{-2}). La fase relativa ha ordine N\_l/gcd(a\_l,n\_l) per l'identità unimodulare del capitolo 92. thm:YMMultiplicityCorrection produce coppie esatte a distanza o(q^{-1}) in L². La somma X₀,Y₀ dista quindi o(q^{-1}) in L² e o(1) in norma operatore da X,Y. Nella dimostrazione di lem:YMDistributedGauge l'unico difetto d'angolo necessario è
\[
 \|X_0Y_0 Y^*X^*-Y_0X_0X^*Y^*\|_2=O(q^{-2}).
\]
Infatti i due commutatori di gruppo distano O(q^{-2}) da ζ^{-t}I, si scrive X₀Y₀=(X₀Y₀X₀∗Y₀∗)Y₀X₀ e Y∗X∗=X∗Y∗(XYX∗Y∗)∗. Le quattro curve, la correzione logaritmica del vertice e l'estensione interna del lemma operano quindi con \(t_{\mathrm{dist}}=o(q^{-1})\) ed errore O(q^{-2}). Si confrontano qui modelli con soli avvolgimenti, senza fasi interne. La stima è o(1) dopo divisione per le maglie. Il campo originale dista O(q^{-1/2}) dal primo modello per la ricorsione assiale, e il campo esatto a fasi di blocco dista altrettanto dal secondo (le fasi interne hanno argomenti O(q^{-3}), quelle sul bordo superiore O(q^{-2})). Quest'ultimo è critico per la variazione finita. Infine YM\_j= r\_j tr(T²)+o(1) per la stima sulla parte reale e l'uniformità ai vertici. La (2) dà il medesimo limite dell'energia critica. □

## 4. Compattezza su ogni sottolivello

**Lemma locale.** Esiste δ>0 indipendente dalla connessione liscia c tale che ogni successione a energia limitata a distanza orbitale riscalata ≤δ dal recupero liscio c\_j ammette gauge con potenziali uniformemente limitati in H¹. Il limite superiore della norma può dipendere da c e dall'energia.

Infatti nelle gauge minimizzanti della nota COMPATTEZZA, §§3–6, scrivere zᵢ=(uᵢcᵢ∗−e)/hᵢ, x=‖z‖₂, Y=‖Dz‖₂ per il trasporto c. Con B costante del riferimento in (4.2) della nota inglese, le stime in ordine di applicazione sono
\[
 \|z\|_4^2\le C x(Y+(1+B)x),\qquad
 \|\operatorname{div}z\|_2\le C\eta_j xY,\qquad
 Y\le\|\operatorname{curl}z\|_2+\|\operatorname{div}z\|_2+C\sqrt B x ,
\]
con η\_j=max hᵢ√(pq²)→0. La prima usa (4.1) e (4.3), la seconda la stazionarietà per skew z e z−skew z=−hᵢzᵢ∗zᵢ/2. L'identità (4.10) dà ‖curl z‖₂≤√M+‖Q(c)‖₂+C‖z‖₄². Il coefficiente di xY è assoluto per la frame fissata. Assorbire, poi usare la (6.4) della nota italiana. Rellich sui coefficienti dà compattezza forte L² con limite H¹. Se invece x→0 e Q(u) converge fortemente alla curvatura del riferimento, anche Y→0 per (4.10) poiché i due fattori unitari relativi tendono all'identità in norma operatore. 

**Teorema.** Ogni successione a energia limitata ammette gauge e sottosuccessione convergente forte L² con limite H¹, con controllo H¹ uniforme sulla sottosuccessione. Equivalentemente esistono C(M), j₀(M) tali che ogni campo del sottolivello per j≥j₀ ammette una gauge con norma H¹≤C(M).

Per i critici esatti limitati vale la compattezza L² per il §2 e §5 del primo supplemento, usando solo la parte L² del capitolo 96 sui blocchi. Vale quindi anche per le successioni del §3, con limite liscio. Le curvature nelle gauge convergenti convergono fortemente per identificazione debole del capitolo 93 e convergenza delle energie. Il lemma locale con riferimento il limite liscio dà persino H¹ forte per Palais–Smale, scegliendo gauge minimizzanti contro il recupero del limite (il liminf identifica nuovamente la curvatura in queste gauge).

Fissare M>0. Per il §3 esiste ε>0 tale che per j grande, YM≤M e ‖G‖₂≤ε implicano distanza <δ/4 dall'insieme dei critici esatti con energia ≤M+1. Altrimenti scegliere j crescenti ed ε→0. Far scorrere ciascun campo per tempo τ>0 con √(Mτ)<δ/4. Il flusso finito esiste globalmente per compattezza e la lunghezza riscalata è ≤√(Mτ) per dissipazione. Se in tale intervallo si incontra ‖G‖₂≤ε, il campo iniziale è entro δ/2 da un critico, quindi dopo estrazione entro δ dal recupero di un unico limite liscio. Altrimenti l'energia diminuisce di almeno τε².

Iterare per un numero fissato di intervalli maggiore di M/(τε²). Dopo estrazione il primo intervallo buono è fisso. Al suo inizio si ha compattezza per il lemma locale. Per risalire di un intervallo, approssimare il limite H¹ ottenuto con una connessione liscia entro δ/4 in L². Il suo recupero dista infine meno di δ/2 dal campo finale nelle gauge scelte, dunque meno di δ da quello iniziale. Ripetere un numero finito di volte. Le distanze fra link divise per hᵢ coincidono con quelle dei potenziali polari nella frame fissa. Il controllo uniforme segue per assurdo selezionando campi con infimo della norma H¹ dopo gauge divergente. Il caso M=0 segue per inclusione. □

**Precisazione.** Non si conclude compattezza forte H¹ su ogni sottolivello. L'esempio oscillante del primo supplemento la esclude. Si ottiene invece compattezza forte in H^s per s<1 per interpolazione, e la stessa equicoercività nel quoziente del libro.

## 5. Flusso modificato a dato L²

P=Π è la proiezione liscia continua, D⁰ la derivazione del corner, D=D⁰+ad b. Uso la convenzione (1.2) della nota inglese. Posti F=F(b), Y=(−2D₂F,2D₁F), d=ΣDᵢ⁰bᵢ, considero
\[
 b'=Y+2Dd. \tag{5}
\]
Per ogni dato antihermitiano L² nel corner si ha una soluzione locale continua L², liscia a tempi positivi, dipendente continuamente dal dato nello spazio di contrazione sotto definito. Per ogni intero k≥1
\[
 t^{k/2}\|b(t)\|_{H^k}\longrightarrow0. \tag{6}
\]

**Costruzione.** Per \(\mathsf P x=PxP\) usare il laplaciano diagonale della nota inglese §3, con coefficiente 2. La differenza da 2Δ è del primo ordine liscio. Infatti le parti fuori diagonale sono commutatori di Δ con la proiezione seguiti da proiezioni. Nell'espansione di Y+2Dd i termini misti di secondo ordine si cancellano fino a [D₁⁰,D₂⁰], di ordine zero. Estendere il resto mediante compressione dell'argomento e del valore. Rimangono costanti lisce, termini lineari di ordine ≤1 e prodotti di tipo b∂b, b², b³ con fattori lisci, in tutti gli ordini necessari. In formula mild usare il calore ambiente S(t)=exp(2tΔ). La componente complementare della soluzione distribuzionale soddisfa il problema lineare omogeneo diagonale a dato nullo, unico per la stessa stima integrabile sotto indicata. Anche l'involuzione negativa preserva il problema.

Per 0<t≤1, S(t) manda L² in L² con k derivate a costo C\_k t^{-k/2}, per Fourier. La disuguaglianza ‖x‖₄²≤C‖x‖₂‖x‖\_{H¹} segue come in (4.1) della nota inglese sulla griglia infinita. Per dualità e spezzamento del tempo, il costo da L^{4/3} a L² con k derivate è C\_k t^{-1/4-k/2}. Usare la norma
\[
 \sup_{0<t\le T}\{\|b(t)\|_2+t^{1/4}\|b(t)\|_4+
 t^{1/2}\|b(t)\|_{H^1}\}
\]
con continuità in zero in L² e annullamento dei due termini pesati. Il calore libero ha queste proprietà per densità. Se la parte pesata è ≤η, i prodotti quadratici con derivata e cubici costano C(η²+η³)t^{-3/4} in L^{4/3}. I termini inferiori costano C(1+η+η²)t^{-1/2} nella stessa norma. Nella convoluzione per i tre termini della norma i nuclei hanno esponenti rispettivamente 1/4, 1/2, 3/4. L'integrale di (t−s)^{-α}s^{-β} vale una costante finita per t^{1−α−β}. Dunque il costo pesato e non pesato è ≤C(η²+η³)+CT^{1/4}(1+η+η²), la costante di Lipschitz ≤C(η+η²)+CT^{1/4}(1+η). Scegliere prima η poi T e una palla attorno al calore libero. L'annullamento si conserva usando i supremi ristretti a (0,t]. La costruzione vale uniformemente su un intorno del dato.

Per chiarire il guadagno di ordini, lavorare dapprima con dati lisci vicini. A ordine k≥2 ripartire da t/2. Al termine libero applicare una derivata in più. Sulla sorgente porre k−1 derivate e lasciare al calore il costo (t−s)^{-3/4}. Nei prodotti differenziati b∂b di ordine totale k porre il fattore di ordine maggiore in L² e l'altro in L⁴, nei cubici di ordine totale k−1 tutti in L⁴. Per gli ordini r usare \(\|\partial^r b\|_4\le C\|b\|_{H^r}^{1/2}\|b\|_{H^{r+1}}^{1/2}\). Il costo massimo in s è s^{-k/2-1/4}. Più precisamente, posto M\_r(t)=sup\_{s≤t}s^{r/2}‖b(s)‖\_{H^r}, il solo termine lineare in M\_k senza potenza positiva di t è C\_k η M\_k per il fattore non derivato in L⁴. Quando k=2 e i due ordini sono 1,1 si ha M₁^{3/2}M₂^{1/2}. Nei cubici al più un fattore coinvolge M\_k^{1/2}. Tutti i coefficienti dei termini sublineari tendono a zero per induzione, usando anche il peso L⁴ di ordine zero. Il termine lineare di primo ordine costa C\_k t^{1/4}M\_k. Si assorbe restringendo T per ciascun k. Per proseguire lontano da zero la norma H¹ è già limitata su ogni intervallo interno. Sul breve intervallo successivo la stessa induzione traslata usa η reso piccolo dalla limitatezza H¹. Questo esclude perdita di regolarità prima di T per i dati lisci (l'esistenza locale liscia segue anche dal §6). Passare al limite per compattezza su intervalli interni, usando l'equazione per le derivate temporali. L'annullamento è uniforme per una successione di dati convergente per la stima del punto fisso e l'induzione. Questo prova (6).

Per dati H¹ si ha inoltre b∈C H¹ e
\[
 \sup_{0<t\le T}t^{(k-1)/2}\|b(t)\|_{H^k}<\infty\quad(k\ge1).
\]
Infatti la sorgente manda localmente H¹ in L^{4/3} in modo lipschitziano, e il nucleo verso H¹ ha esponente 3/4. Nella precedente induzione partire da M₁ non pesato e usare i pesi (k−1)/2. Un fattore di ordine r≥1 in L⁴ costa s^{-(r-1)/2-1/4}, quello di ordine zero è limitato. I prodotti costano al più s^{-(k-1)/2} e l'integrazione guadagna t^{1/4}. Inoltre b∈L²\_t H². Infatti ‖b‖∞≤C‖b‖\_{H^{3/2}}≤Ct^{-1/4}, dunque b∂b∈L²\_t L² e b³∈L²\_t L² per H¹⊂L⁶ (sommare le corone Fourier con interpolazione L²–L∞). Testare il calore forzato con −Δb, prima per dati lisci e poi per limite. 

## 6. Prosecuzione globale e gauge temporale H¹

Per dati lisci il ritorno da (5) è dato da v'=2vd, v(0)=P e a=v·b. Infatti la derivata del cambio di gauge sottrae D^a(v'v∗). La derivata della curvatura in gauge temporale è 2ΣDᵢ²F. L'ODE unitaria preserva il corner e si risolve a ogni ordine intero >1 per l'algebra di Sobolev. L'esistenza liscia locale su tempo dipendente soltanto da H² segue dalla stessa diagonalizzazione del §5 col nucleo H^{s−1}→H^s di esponente 1/2. Nei prodotti b∂b distribuire il peso di ordine s−1 e la derivata alla frequenza maggiore come in (3.3) della nota inglese, controllando l'altra in ℓ¹ con H². Per i cubici scegliere la frequenza massima. La contrazione H² e l'assorbimento su intervalli con C\_s(1+sup‖b‖\_{H²})²√τ piccolo propagano ogni ordine sul tempo H².

Riporto il controllo di prosecuzione per chiarire quali stime della nota inglese entrano qui. Scrivere C=−iF, Jᵢ=DᵢC, Kᵢₗ=DᵢJₗ, L'=DK. La derivata di τ(C^{2n}) è non positiva poiché il rapporto incrementale di x^{2n−1} è positivo nella misura spettrale sinistra/destra contro DᵢC. Dunque ‖C‖∞≤M₀=‖C(0)‖∞. Con ε₁₂=1 e ε antisimmetrico, [Dᵢ,Dₗ]=iεᵢₗ ad C e [∂\_t,Dᵢ]=−2iΣ εᵢₗ ad Jₗ danno
\[
 (\partial_t-2\sum D_l^2)J_i=4i\sum_l\epsilon_{il}[C,J_l],
\]
\[
 (\partial_t-2\sum D_l^2)K_{ij}
 =4i\sum_l(\epsilon_{il}[C,K_{lj}]
 +\epsilon_{jl}[C,K_{il}]+\epsilon_{jl}[J_i,J_l]).
\]
Nella seconda formula i termini con [J\_l,J\_j] dalla derivata temporale e dal commutatore col laplaciano si cancellano. Integrando per parti τ(J\_i⁴)=−τ(C Dᵢ(J\_i³)) si ha ‖J\_i‖₄²≤3M₀‖Kᵢᵢ‖₂. Accoppiando le due equazioni con J,K si ricava per Z=J,K
\[
 (\|Z\|_2^2)'+4\|DZ\|_2^2\le C M_0\|Z\|_2^2.
\]
Su ogni intervallo finito sono quindi limitati J,K in L² spaziale e J in L⁴ spaziale, mentre L' è quadrato integrabile nello spazio-tempo. Dall'equazione per a, sostituendo D⁰=D−ad a, segue prima (‖a‖\_{H¹})'≤C\_T(1+‖a‖\_{H¹}) usando ‖aJ‖₂≤‖a‖₄‖J‖₄. A ordine due i termini sono L', aK, (D⁰a)J, a²J in entrambi gli ordini di prodotto. Usare rispettivamente L², L∞·L², L⁴·L⁴, L∞·L⁴·L⁴ con H¹ già limitato. Risulta (‖a‖\_{H²})'≤C\_T(1+‖a‖\_{H²})+C‖L'‖₂ nelle norme definite da D⁰. Grönwall e il tempo locale H² escludono un estremo finito.

**La gauge per dato H¹.** Qui una stima t^{-1} in H³ non è integrabile. Dalle stime del §5 si ha d∈C L²∩L² H¹, con ‖d‖∞+‖D⁰d‖₄≤Ct^{-3/4} (interpolare H² e H³ di b per il primo termine, usare Gagliardo–Nirenberg per il secondo). L'ODE da zero dà v continua in norma operatore, D⁰v continua in L⁴ per differenziazione della serie integrale, v unitaria. Per la derivata seconda usare ΣDᵢYᵢ=0, conseguenza di [F,F]=0. Segue
\[
 d'=2\Delta_0 d+R,\qquad
 R=-\sum_i[b_i,Y_i]+2\sum_i[b_i,D_i^0d],\quad \Delta_0=\sum_i(D_i^0)^2 .
\]
Il termine Σ[Dᵢ⁰bᵢ,d] è nullo. Si ha R∈L¹ L² perché b∈L² L∞, Y e D⁰d in L² L² per il §5. Per dati lisci si ottiene
\[
 (\Delta_0v-vd)'=2(\Delta_0v-vd)d+
 4\sum_i(D_i^0v)(D_i^0d)-vR .
\]
Il dato iniziale è −d(0). Tutti i termini forzanti sono integrabili in L². Per giustificare il limite si può risolvere l'ODE di v da ε con valore P. L'equazione visualizzata parte da −d(ε), e le soluzioni convergono uniformemente su [ε,T] a quella da zero per la continuità di d in L² e le maggiorazioni integrabili. La chiusura di Δ₀ e la stima ellittica ‖v‖\_{H²}≤C(‖Δ₀v‖₂+‖v‖₂) danno v∈C H². Quest'ultima stima segue espandendo Δ₀ nel corner come Δ più termini del primo ordine con coefficienti lisci e assorbendo H¹ per Fourier. Quindi a=v·b appartiene a C H¹, con a'=Ad(v)Y in L² L². Per tempi positivi è liscia modulo una gauge H². Da qualunque istante interno si prosegue globalmente applicando il flusso liscio a b e la gauge fissa di quell'istante.

**Unicità in C H¹ con derivata L² L².** Per z=a−b ora differenza fra due flussi temporali, porre U=D₁^b z₂−D₂^b z₁, V=[z₁,z₂]. L'identità (3.5) della nota inglese, per test H¹ e densità, diventa
\[
 \tfrac12(\|z\|_2^2)'=-2\|U\|_2^2-6\langle U,V\rangle
 -4\|V\|_2^2-4\langle F_b,V\rangle .
\]
Prendere per b la soluzione costruita. ‖F\_b‖∞ è integrabile al bordo iniziale per i pesi H¹ del §5 applicati alla curvatura prima della gauge (una derivata di b in H^{3/2} costa t^{-3/4}). Inoltre ‖V‖₂²≤C‖z‖₂²‖z‖\_{H¹}². Young e Grönwall danno unicità. La dissipazione esatta si ottiene a tempi positivi per gauge fissa e poi in zero per continuità H¹.

## 7. Recupero sul dominio distribuzionale intero

Sia a₀ antihermitiano nel corner L² e
\[
 F_0=F^0+D_1^0a_{0,2}-D_2^0a_{0,1}+[a_{0,1},a_{0,2}]\in L^2
\]
nel senso delle distribuzioni. **Esistono b\_n lisci con b\_n→a₀ e F(b\_n)→F₀ entrambi fortemente in L².**

Per prima cosa comprimere nel corner lo smussamento termico ambiente di a₀, ottenendo a\_n. La parte lineare del curl prima della compressione appartiene a L¹. Infatti le parti esterne di δᵢaₖ sono (δᵢP)aₖ+aₖδᵢP, e la parte interna del curl è F₀−F⁰−[a₀,₁,a₀,₂]. Il calore commuta con δ, converge in L¹ ed L², e le derivate della compressione esterna danno nel limite i termini con P(δP)P=0 dopo ricompressione. Il prodotto quadratico converge in L¹. Quindi F(a\_n)=F₀+r\_n, ‖r\_n‖₁→0.

Far evolvere a\_n mediante (5) sul tempo comune del §5. Per la curvatura la stessa equazione lineare a coefficienti fissati b\_n(t) è
\[
 Z'=2\sum_i D_i^2 Z+2[Z,d].
\]
Il propagatore è contrattivo in L² e in L¹ per dati antihermitiani. Per L² integrare per parti. Per L¹ scrivere W=−iZ e derivare τφ(W) con φ(x)=√(x²+ε²). Il termine di commutatore ha traccia nulla e si ottiene −2Στ(Dᵢφ'(W)DᵢW)≤0 per positività del rapporto incrementale di φ'. Per giustificare la formula approssimare φ e le prime due derivate uniformemente sull'intervallo spettrale tramite polinomi (approssimare φ'' e integrare due volte). Per polinomi la formula segue espandendo e usando le moltiplicazioni sinistra e destra commutanti per W su L². Mandare ε a zero. Il propagatore per dati lisci esiste per calore ambiente diagonale e perturbazioni lineari di primo ordine lisce, con iterazione su ogni intervallo compatto. Estenderlo per densità, coerentemente nelle due norme.

Fissato t>0, la parte propagata da F₀ ha norma L²≤‖F₀‖₂ e quella da r\_n tende a zero in L¹. Per il §5, F(b\_n(t)) converge distribuzionalmente a F(b(t)). Quindi ‖F(b(t))‖₂≤‖F₀‖₂. Quando t↓0, b(t)→a₀ in L² implica convergenza distribuzionale delle curvature per Hölder. Il limite debole L² e la maggiorazione delle norme danno convergenza forte. Prendere b(t\_n) per t\_n↓0. □

Applicando il recupero liscio del capitolo 91 e diagonalizzando su tutti gli indici j si ottengono link ammissibili con potenziali e curvature fortemente convergenti L². Con thm:YML2Liminf ne segue la Γ-convergenza in coefficienti L² sul dominio massimale, con valore +∞ fuori da esso (per il recupero a valore infinito basta approssimare i potenziali antihermitiani mediante lisci). La traccia topologica passa anch'essa al limite. Nessuna piccolezza dell'energia è stata usata nel §7.

## 8. Quale gruppo di gauge usare sul dominio massimale

Sia G¹ il gruppo delle unitarie H¹ del corner nella chiusura tracciale. L'azione è v·a=vav∗+vD⁰(v∗). Una unitaria H¹ è limitata e le derivate dei prodotti sono L². 

**Densità delle gauge lisce in G¹.** Estendere v con 1−P all'unitaria ambiente u. Con S\_s=exp(sΔ) si ha
\[
 1-(S_su)^*S_su=2\int_0^s S_{s-r}\sum_i(\delta_iS_ru)^*(\delta_iS_ru)\,dr .
\]
Vale prima per lisci con S\_s(u∗u) al posto di 1 e poi per limite H¹ in L¹. Più precisamente il difetto di varianza a destra per ogni x∈H¹ ha norma operatore ≤C‖δx‖₂². Su [0,s/2] usare ‖S\_t‖\_{1→∞}≤C/t per Fourier, su [s/2,s] usare ‖δS\_rx‖∞≤Cr^{-1/2}‖δx‖₂ e la contrazione L∞ del calore (media dell'azione torica). Per x liscio tende a zero, dunque anche per u, decomponendo in parte liscia e resto piccolo e usando (A+B)∗(A+B)≤2A∗A+2B∗B. Lo stesso vale per uu∗. Inoltre [P,S\_su]→0 in norma operatore perché [P,u]=0 e la media delle traslazioni ha errore ≤2‖u‖∞ volte la media di ‖P−σ\_yP‖∞, che tende a zero.

Pertanto z\_s=P(S\_su)P ha entrambi i difetti piccoli in norma operatore nel corner e converge in H¹ a v. I difetti convergono anche in H¹. Infatti fattori uniformemente limitati convergenti in L² moltiplicano fortemente ogni elemento L² per approssimazione con polinomi limitati, e si usa Leibniz. La serie binomiale dà (z\_s∗z\_s)^{-1/2}→P in H¹, derivando ciascuna potenza con costo n volte la norma L² della derivata del difetto per la norma operatore del difetto alla n−1 (usare D⁰ nel corner). Il fattore polare liscio converge quindi in H¹. □

Per densità, la covarianza della curvatura si estende a G¹ sul dominio massimale. Prima applicare una gauge liscia e approssimare il potenziale come al §7, poi approssimare la gauge. I potenziali convergono in L², le curvature coniugate in L², e l'identificazione distribuzionale è unica. 

**Regolarizzazione mediante cambio di gauge.** Applicare il §4 al recupero del §7. I potenziali iniziali A\_j convergono in L² ad a₀ e quelli trasformati B\_j convergono dopo estrazione in L² a b₀∈H¹. Per le gauge finite v\_j, nella carta polare,
\[
 (\beta_i v_j-v_j)/h_i=v_j A_{i,j}-B_{i,j}\beta_i(v_j).
\]
Il lato destro è limitato in L². Le espansioni del trasporto polare danno un limite uniforme H¹ delle norme, dunque Rellich dà convergenza forte L² dopo estrazione. L'unitarietà si legge testando v\_j∗v\_j e v\_jv\_j∗ contro polinomi, approssimando ciascun fattore in L² e usando Hölder e la convergenza delle fasi a indici fissi. Lo stesso passaggio nell'equazione dà Dᵢ⁰v=va₀,ᵢ−b₀,ᵢv (il termine di connessione del polare è ad[P,δᵢP], come in §9). Dunque v∈G¹ e b₀=v·a₀. Questo è il lemma 2.2 della nota 09 arrestato prima del bootstrap H².

Fra due rappresentanti H¹ la stessa identità dà D⁰v∈L⁴ e poi v∈H² per Leibniz come in prop:YMGaugeClosedOrbits. Ogni orbita massimale incontra dunque il dominio H¹ in una sola orbita G². Le metriche quoziente L² coincidono perché sia G¹ sia G² contengono le gauge lisce dense per l'azione G¹ su L². Si tratta di una isometria biunivoca dei quozienti. 

Per il flusso di a₀ prendere il flusso temporale del §6 da b₀ e applicare la gauge fissa v∗. La scelta è irrilevante per il bootstrap appena provato, la covarianza e l'unicità H¹. Si ottiene una curva C L² con derivata L² nel tempo e nello spazio, curvatura C L², equazione debole e dissipazione esatta. La covarianza dell'equazione a tempi positivi segue per la rappresentazione liscia con gauge fissa G¹ su intervalli interni, derivando il prodotto di una gauge H¹ con curvatura liscia. L'unicità qui è nella classe delle soluzioni trasformabili mediante una gauge fissa G¹ in una soluzione del §6. Non si presume unicità in ogni possibile nozione distribuzionale priva di condizioni energetiche.

## 9. Convergenza dei flussi finiti

**Enunciato.** Su ogni intervallo [0,T], per dati finiti a energia uniformemente limitata con potenziali dopo gauge convergenti forte L² verso un dato del §7, i flussi convergono uniformemente in distanza orbitale L² alla soluzione del §8. A tempi separati da zero le energie convergono uniformemente, e nelle gauge di confronto con rappresentanti lisci si ha convergenza uniforme H¹ dei potenziali e L² delle curvature. La conclusione sulle energie si estende a zero se convergono quelle iniziali. Senza limite iniziale assegnato si applica il §4 e si estrae una sottosuccessione.

Per precisare la distanza a un bersaglio continuo a(t) si prende l'infimo sulle gauge finite della norma ℓ² fra il potenziale trasformato esteso per zero e i coefficienti di a(t). L'annullamento uniforme di tale quantità è indipendente dai cambi di gauge continui in G¹. Infatti per gauge liscia fissa usare il sollevamento polare di lem:YMGaugeLift, con formula A'ᵢ=z\_j Aᵢ z\_j∗ Kᵢ+(Kᵢ−e)/hᵢ e convergenza dei moltiplicatori e della parte affine. Per una gauge G¹ approssimare con gauge lisce del §8. L'errore sul bersaglio si controlla per continuità L² dell'azione. Uniformemente lungo una curva compatta di dati e gauge, bastano finiti approssimanti per ricoprimento. La stessa argomentazione vale in H¹ per gauge G² con moltiplicatori lisci sollevati, usando un peso in più e continuità G²×H¹→H¹. Questo non attribuisce regolarità H¹ al rappresentante originale di un dato solamente L².

**Riferimento.** Ridurre al rappresentante iniziale b₀∈H¹. Sul primo breve intervallo usare b(t) del §5. Su [s,T₀], s>0 fissato, applicare il recupero liscio
\(c_i=\exp_e(h_i b_{i,j})w_i\)
con b\_{i,j} parte antihermitiana della periodizzazione compressa. Per il trasporto polare wᵢ usare l'estensione unitaria ambiente del libro. Scrivendo Cᵢ=(1−e+exp\_e(hᵢ b\_{i,j}))wᵢ=1+hᵢ Tᵢⱼ si ha Tᵢⱼ→[P,δᵢP]+bᵢ in ℓ¹ con due pesi. Infatti le espansioni del polare sono serie binomiali vicino all'unità, le differenze finite costano un peso, e le proiezioni di frame convergono in ogni peso fisso. Per i prodotti basta troncare in ℓ¹ pesata, poi usare la fase ordinata exp(2πi(p/q)k₂l₁) per U^{k₁}V^{k₂}U^{l₁}V^{l₂}. Gli avvolgimenti non aumentano la lunghezza centrata. La convergenza è uniforme sui compatti lisci per le stesse stime. 

Sottrarre i due prodotti ambienti C₁α₁(C₂), C₂α₂(C₁), dividere per H, moltiplicare a destra per l'aggiunto del secondo e comprimere. La differenza divisa è Δ₁T₂−Δ₂T₁+T₁α₁T₂−T₂α₂T₁. Il limite compresso è F(b) con un peso. Infatti per Rᵢ=[P,δᵢP] si ha [δᵢ+Rᵢ,P]=0 e P(δᵢ+Rᵢ)P=Pδᵢ sul modulo. Inoltre per S=skew Q(c)
\[
 D_i^*S=(\alpha_i^{-1}S-S)/h_i+
 \alpha_i^{-1}(T_i^*S+ST_i+h_iT_i^*ST_i)\to-D_i^b F(b).
\]
Qui Tᵢ indica il coefficiente ambiente finito nella formula. La derivata temporale sinistra di c divisa per hᵢ tende a b'ᵢ per la formula integrale dell'esponenziale. Pertanto il residuo Y^c+G(c) converge a 2D^b d. Per una gauge infinitesima ξ il vettore tangente sinistro diviso è −Dᵢ^c ξ. Sottrarre il vettore tangente con ξ periodizzazione compressa antihermitiana di −2d. La norma ρ\_j del residuo restante tende uniformemente a zero su [s,T₀]. Questo vettore tangente ha accoppiamento nullo con la variazione della distanza minimizzata, poiché si può minimizzare anche rispetto al secondo campo per l'isometria simultanea.

**Stime con costanti al bordo.** Pongo B₁=max ‖Tᵢⱼ‖∞, B₂=‖Q(c)‖∞, A=1+B₁+√B₂. Per j abbastanza grande a s fissato, 
\[
 B_1\le C(1+t^{-1/4}),\qquad B_2\le C(1+t^{-3/4})
\]
con C indipendente da s. Infatti ℓ¹ è controllata da H^{3/2}, il §5 controlla b in H^{3/2} e H^{5/2}, e per il prodotto quadratico basta il quadrato della norma ℓ¹. Usare infine la convergenza uniforme sul compatto con errore ≤1.

In gauge minimizzante uᵢ=(e+hᵢzᵢ)cᵢ, k=skew z, x=‖z‖₂, y=‖D₁k₂−D₂k₁‖₂. La variazione di gauge dà ΣDᵢ∗kᵢ=0. L'identità di Hodge per k del §4 dà ‖Dk‖₂≤y+C√B₂ x. Poiché zᵢ−kᵢ=−hᵢzᵢ∗zᵢ/2,
\[
 \|D(z-k)\|_2\le C\eta_j x\|Dz\|_2,\quad
 \|Dz\|_2\le C(y+Ax),\quad \|z\|_4^2+\|k\|_4^2\le Cx(y+Ax),
\]
per x≤δ, η\_j=max hᵢ√(pq²). Scrivere gᵢ=e+hᵢzᵢ, Z=g₁β₁(g₂), W=g₂β₂(g₁). Allora
\[
 Q(u)W-ZQ(c)=\operatorname{curl}z+z_1\beta_1z_2-z_2\beta_2z_1 .
\]
Per sostituire W,Z con e si pagano Cη\_j x√M e C max hᵢ B₂ x usando rispettivamente norma operatore e L² delle differenze. Prendendo la parte antihermitiana e usando max hᵢ B₂≤1 (j grande a s fisso) segue
\[
 \|S(u)-S(c)-\operatorname{curl}k\|_2
 \le C_M(xy+Ax^2+x).
\]
Inoltre ‖(Dᵢ^u−Dᵢ)kₗ‖₂≤C x(y+Ax) espandendo gᵢβᵢ(kₗ)gᵢ∗−βᵢ(kₗ) in due termini. Dalla prima variazione si ottiene
\[
 \langle G(u)-G(c),k\rangle
 \ge 2y^2-C_M\{xy^2+Ax^2y+xy+Ax^2\}
 \ge y^2-C'_M(1+A^2)x^2
\]
per δ piccolo indipendente da s. Infatti si accoppia due volte S(u)−S(c) con curl k e due volte S(u) con la differenza dei curl. La sola piccolezza imposta a x assorbe xy², mentre Young tratta Ax²y. Ora 1+A² è dominato da C(1+t^{-3/4}), integrabile.

Congelando una gauge minimizzante al tempo di derivazione, la derivata di metà della distanza quadrata per tale gauge è l'accoppiamento della differenza delle velocità sinistre divise con k. Si vede derivando −Re τ(gᵢ)/hᵢ². Il minimo è localmente Lipschitz e il vettore tangente del riferimento non contribuisce. Quindi quasi ovunque
\[
 \tfrac12(x^2)' +y^2\le C(1+t^{-3/4})x^2+\rho_j x . \tag{7}
\]
A s fissato il limsup di x(s) non supera √(Ms)+‖b(s)−b₀‖₂, per lunghezza del flusso finito e convergenza iniziale modulo gauge. Grönwall applicato a √(x²+ε²) ha fattore indipendente da s. Scegliere prima s piccolo, poi j grande per evitare l'uscita dalla palla δ. Passando prima a j→∞, poi a s↓0, si ha la convergenza uniforme richiesta, anche su [0,s] per la stima di lunghezza e la continuità di b. Da T₀ si riparte con il flusso liscio globale, residuo senza correzione di gauge e costante limitata su ogni compatto. Il ritorno alla soluzione temporale è giustificato dall'argomento sulle gauge all'inizio del paragrafo.

Su ogni intervallo interno (7) dà ∫y²→0 e le stime precedenti danno convergenza delle curvature in L² spazio-tempo. La parte simmetrica è o(1) uniformemente in L² per Q+Q∗=−HQ∗Q e la stima di blocco. Le energie convergono quindi in L¹ temporale, anche fino a zero per limitatezza. La monotonia e la continuità del limite danno convergenza uniforme lontano da zero, estendendo se necessario l'intervallo oltre T per avere due medie laterali. Se le energie iniziali convergono vale lo stesso in zero. Infine per t\_j→t>0 nel singolo tratto liscio, il liminf del libro identifica il limite debole delle curvature in gauge minimizzante e la convergenza delle norme lo rende forte. La stima del curl riassorbe Cxy, perciò y→0 e la formula della carta polare dà H¹ forte uniforme. Per un bersaglio temporale H¹ la medesima conclusione su intervalli interni segue sollevando gauge H² per approssimazione liscia. □

## 10. Palais–Smale continuo in norma duale covariante

Per una connessione a di classe H¹ porre
\[
 \|h\|_{1,a}^2=\|h\|_2^2+\sum_{i,k}\|D_i^a h_k\|_2^2.
\]
Questa norma sulle variazioni è gauge invariante trasformando simultaneamente a e h. È equivalente a H¹ per a fissato. Infatti si controlla il commutatore con C‖a‖₄‖h‖₄ e si assorbe la parte con derivata usando la disuguaglianza di Gagliardo–Nirenberg. 

**Proposizione.** Su un sottolivello continuo fissato ogni orbita H¹ ammette un rappresentante con norma H¹ uniformemente limitata. Se inoltre la prima variazione tende a zero nella norma duale di quella visualizzata, dopo gauge G² ed estrazione si ha convergenza forte H¹ a un critico liscio.

Per la prima asserzione applicare a ogni singolo a il recupero del §7 e la stima uniforme C(M+1) del §4. Il limite debole H¹ delle configurazioni trasformate è equivalente ad a per il §8, con gauge G² poiché entrambi sono H¹. Il limite conserva il controllo uniforme per semicontinuità.

Scelti tali rappresentanti a_n, estrarre limite debole H¹ e forte L⁴ (per compattezza L² e Gagliardo–Nirenberg). Le curvature F_n convergono debolmente in L² a F(a). La prima variazione è due volte l'accoppiamento di F_n con il curl covariante della variazione. Dall'equivalenza uniforme delle norme, le due componenti di D^{a_n}F_n tendono a zero in H^{-1} del corner. Anche come distribuzioni ambienti basta comprimere i test per questi termini. I commutatori [a_n,F_n] sono limitati in L^{4/3}, che si immerge compattamente in H^{-1} per dualità. Le parti esterne delle derivate di F_n sono prodotti di F_n con derivate fisse di P, quindi precompatte in H^{-1}. Così entrambe le derivate ordinarie di F_n sono precompatte in H^{-1}. L'identità di Fourier
\[
 \|x\|_2^2=\|x\|_{H^{-1}}^2+\sum_i\|\delta_i x\|_{H^{-1}}^2
\]
dà convergenza forte L² delle curvature. Il limite è critico per la convergenza nei prodotti.

Il §4 del primo supplemento rende liscio il limite mediante una gauge fissa G². La sua dipendenza dalla regolarità dei minimi H¹ si ottiene anche direttamente dai §§3–4 e 8 qui sopra. Infatti per un minimo H¹ il recupero ha eccesso tendente a zero, thm:YMAllClassQuasiMinCompactness dà un limite liscio dopo gauge, e l'identità del §8 dà una gauge G² fra i limiti. Applicare la gauge fissa all'intera successione, ottenendo convergenza L² verso il critico liscio c ed energie convergenti a YM(c).

Per il guadagno finale considerare per ciascun n una successione di recupero finita di a_n (nella nuova gauge), e minimizzare rispetto al recupero liscio c_j. Per n grande e j sufficientemente grande a n fissato vale il lemma locale del §4. Estrarre in j un limite b_n debole H¹, equivalente ad a_n mediante G² per il §8, con
\[
 \|b_n-c\|_2\le\|a_n-c\|_2,\qquad
 \sum_i D_i^c(b_{n,i}-c_i)=0 .
\]
Per la seconda identità passare nella stazionarietà finita contro test lisci compressi. Il campo zᵢ=(uᵢcᵢ∗−e)/hᵢ è la differenza dei potenziali polari moltiplicata a destra per wᵢcᵢ∗, che tende all'unità del corner in norma operatore. Il limite è antihermitiano e le differenze covarianti sui test convergono come al §9. I b_n sono limitati in H¹ indipendentemente da n perché il riferimento c è fisso. Quindi b_n→c in L⁴, F(b_n) converge debolmente a F(c) e le norme convergono per invarianza dell'energia. Il curl covariante di b_n−c tende a zero in L² sottraendo il prodotto quadratico. La divergenza covariante è già nulla. Espandere le due norme al quadrato e integrare per parti. Il termine misto residuo è limitato da C‖F(c)‖∞‖b_n−c‖₂² poiché il commutatore delle derivazioni è ad F(c). Ne segue la convergenza forte H¹ richiesta. □

## 11. Verifica delle dipendenze e punti sensibili

- Il percorso logico è §§1–3 → §4 e separatamente §5 → §7. Il §8 unisce §4 e §7, poi usa §6. Il §9 usa §5–8. Il §4 non utilizza il flusso continuo né un teorema di compattezza globale preesistente. Per i critici esatti vi basta la riduzione per blocchi e il risultato L² del libro. 
- Il §3 usa il gradiente L² riscalato. Una condizione di Palais–Smale con derivata piccola soltanto nel duale di H¹ richiederebbe un ulteriore argomento. Le stime non sono uniformi per molteplicità crescente.
- Il §7 riguarda curvatura nel senso delle distribuzioni, con il prodotto ordinato degli elementi L² in L¹. La lisciatura lineare da sola non fornisce la convergenza della curvatura in L². L'uso di un propagatore contrattivo per l'errore L¹ evita questo passaggio.
- Il §9 è un risultato orbitale su tempi compatti. Non seleziona gauge finite continue nel tempo, non dà convergenza uniforme fino a tempo infinito e non implica convergenza dell'energia iniziale in presenza di oscillazioni.
- Fonti interne per una revisione puntuale: C\_-algebras.tex, 49351–49565 (flusso d'angolo e carica), 49578–49662 (identificazione distribuzionale), 49763–49807 (bootstrap), 49920–50098 (matching e correzione), 50109–50225 (albero e gauge distribuita), 50300–50380 (trasporto e compattezza). Appunti 09 §2, COMPATTEZZA §§3–7 e yang-mills-flow-smooth-proof-en §§1–5. Il primo supplemento contiene la classificazione dei critici esatti e i riferimenti Rieffel e Griguolo–Seminara. Le stime specifiche dei §§1–3 e la chiusura proposta dei §§4–9 sono argomenti di questa nota, senza attribuzione di priorità.
