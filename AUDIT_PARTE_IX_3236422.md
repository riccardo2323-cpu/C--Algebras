# Audit matematico della Parte IX

## Versione, perimetro e verdetto

Sorgente: `C:\LaTeX\C_-algebras.tex`, commit sorgente `b920cbf`, HEAD `3236422` (aggiornamento automatico del PDF). SHA-256 del TeX: `80d2946051cb151ca145490e42493b26da682d8ccc770661c05c2b75f3c67e4e`.

Ho esaminato tutta la Parte IX: introduzione e capitoli 83–96, righe 46242–50470, comprese le 66 dimostrazioni delimitate da `proof`, gli argomenti nei remark, esempi, definizioni e conclusioni. I riferimenti per label sono gli identificatori stabili; i numeri di riga valgono per questa versione.

**Verdetto:** il nucleo finito dei capitoli 89–96 supera questo controllo, compreso il passaggio a ogni classe non primitiva fissata. Non ho trovato una contraddizione o una stima falsa nella correzione a molteplicità fissata, nella distribuzione sui link o nella stabilità uniforme. Non approverei però ancora l'affermazione «ogni dimostrazione della Parte IX è completamente espansa e autosufficiente»: restano tre raccordi analitici nel blocco classico, descritti sotto. Si tratta di passaggi completabili, non di controesempi ai teoremi. Due precisazioni di formulazione evitano inoltre affermazioni troppo generali.

Distinguo rigorosamente:

- **errore di formulazione:** una frase ha un significato matematico inesatto;
- **raccordo da espandere:** l'argomento indicato è plausibile o ricostruibile, ma il testo non contiene il passaggio necessario con i suoi domini/topologie;
- **nessun errore individuato:** la verifica svolta non ha trovato un difetto; non è una garanzia assoluta di infallibilità.

Non ho modificato il libro né GitHub. Non sto certificando nuovamente tutti i capitoli precedenti: ho controllato gli enunciati e le interfacce delle dipendenze impiegate dalla Parte IX, approfondendo quelle critiche. Una revisione della Parte IX non equivale a una revisione integrale degli 82 capitoli che la precedono.

## 1. Raccordi necessari nel blocco classico

### A1 — Lemma 86.2.1: regolarità degli autovettori e domini delle potenze

**Dove:** `lem:YMSmoothBoundedCCRNormalForm`, in particolare righe 47887–47889 e 47908–47925.

Il lemma sostituisce deliberatamente l'integrazione delle relazioni di Heisenberg e il teorema di Stone–von Neumann usati da Connes–Rieffel. Questa sostituzione è dichiarata; non va però trattata come una trascrizione della prova della fonte.

La parte algebrica e l'indice hanno il verso corretto: con la scelta del testo si ha `[a,a*]=1`, l'indice è `dim K` e `ker a*=0`. Il problema di completezza è successivo: per applicare le relazioni di scala agli autovettori di `N=a*a`, occorre sapere che appartengano a Schwartz. Il testo rinvia a un'induzione sulle norme di grafo, ma non ne scrive né la stima né il passaggio dalle identità su Schwartz ai domini chiusi.

Questo è particolarmente importante perché dedurre prima la base di autovettori regolari e poi usarla per giustificare la regolarità sarebbe circolare.

**Completamento matematico da inserire prima della scala:** porre `N0=a0*a0` e usare la scala dell'oscillatore

\[
\mathcal H^s=\operatorname{Dom}(1+N_0)^{s/2}.
\]

Le ipotesi sui commutatori devono essere utilizzate per dimostrare esplicitamente che la perturbazione bounded `b=a-a0` e il suo aggiunto preservano ogni livello intero della scala. Su Schwartz,

\[
N=N_0+T,\qquad T=a_0^*b+b^*a_0+b^*b,
\qquad T:\mathcal H^{s+1}\longrightarrow\mathcal H^s.
\]

Il primo passaggio richiede la stima relativa di ordine inferiore e l'identificazione dell'operatore chiuso con dominio `H^2`. Poi, se `Nu` ha regolarità `H^s`, l'identità `N0u=Nu-Tu` permette il bootstrap di un ordine alla volta. Si ottiene

\[
\operatorname{Dom}(1+N)^k=\mathcal H^{2k}
\]

con equivalenza delle norme. Solo a questo punto gli autovettori di `N` sono Schwartz e la scala algebrica può essere applicata.

L'indice si può trattare più semplicemente considerando `a_t` come operatore bounded dal dominio fisso con norma di grafo a `L^2`; non serve affidare il raccordo alla frase sull'equivalenza fra topologia gap e bounded transforms.

**Giudizio:** non ho trovato un controesempio al lemma; manca l'espansione analitica che rende autosufficiente la prova alternativa del libro. La classificazione algebrica dei minimi e il recupero finale di ogni minimo liscio dipendono da questo lemma.

### A2 — Lemma 86.5.1: la continuità non segue ancora dal solo Duhamel

**Dove:** `lem:YMNormalFormQuotientTopology`, righe 48158–48181.

La formula delle olonomie magnetiche ha i segni corretti. Anche la stima di Duhamel è corretta. Essa dà però continuità in norma degli operatori sullo spazio di Hilbert infinito fissato. Le matrici di molteplicità sono ottenute dopo una forma normale CCR che dipende dalla connessione. Nel testo non è costruita un'identificazione continua di questi spazi finito-dimensionali.

Non basta dire «quindi la classe di coniugio della coppia finita è continua». In una rappresentazione con molteplicità infinita, la sola informazione sullo spettro degli operatori non registra automaticamente le molteplicità finite dei caratteri. È precisamente una questione da non ignorare nel caso non primitivo.

**Riparazione concreta:** usare il numero `N_∇=a_∇*a_∇`. Dopo A1, il suo spettro è `N_0` e la proiezione sul livello zero ha rango `|n0| d`. La dipendenza continua delle forme chiuse su dominio comune fornisce continuità in norma della risolvente e quindi della proiezione di Riesz `P_∇` sullo zero. Per proiezioni vicine, il polar di

\[
P_\nabla P_{\nabla_*}+(1-P_\nabla)(1-P_{\nabla_*})
\]

identifica localmente e continuamente i due spazi. Le olonomie commutano con `N_∇`; si possono dunque restringere a questo spazio di dimensione fissa e trasportare con il polar. Le loro potenze `|n0|`-esime formano una coppia commuting continua di matrici. Ogni carattere è ripetuto `|n0|` volte; dividere questa molteplicità costante restituisce il multinsieme dei `d` caratteri. La continuità ora è una questione finito-dimensionale, comprese le collisioni.

Un'alternativa interna è anticipare il lemma di chiusura delle orbite del capitolo 94, aggiungendo il bootstrap liscio quando entrambe le connessioni sono lisce. Questo rende Hausdorff il quoziente liscio e permette l'argomento compatto–Hausdorff dalla slice. Non occorre cambiare il teorema di Connes–Rieffel.

**Giudizio:** lacuna topologica localizzata nella prova scritta, non falsità della classificazione. Riguarda l'asserzione di omeomorfismo, non la classificazione finita del capitolo 92.

### A3 — Lemma 87.2.1: raccordare l'ellitticità sul modulo proiettivo

**Dove:** `lem:YMCriticalCurvatureFiniteSpectrum`, righe 48401–48406.

Il capitolo 45 ammette simboli matriciali, ma la sua definizione di ellitticità richiede invertibilità nell'intera algebra matriciale. Il simbolo compresso `p σ(D) p` non è invertibile nell'algebra ambiente quando `p≠1`. Il lemma usa correttamente l'idea di ellitticità sul modulo proiettivo, ma non scrive il raccordo necessario con il teorema interno effettivamente enunciato.

**Completamento diretto:** per `D=δ1−iδ2` e `K=pDp+ω` sulla componente `p`, aggiungere l'operatore complementare:

\[
\widetilde K=pDp+\omega+(1-p)D(1-p)
=D+(2p-1)[D,p]+\omega.
\]

Il simbolo principale è ora quello scalare di `D`, moltiplicato per l'identità matriciale, dunque è invertibile fuori da zero. Il capitolo 45 si applica a `K̃` e al suo aggiunto. Entrambi preservano le componenti `p` e `1-p`; restringendo si ottengono la stima di grafo, la regolarità, il carattere Fredholm di `K` e la compattezza del risolvente di `K*K`. Le relazioni di scala successive possono quindi essere applicate ai vettori lisci.

Ho ricontrollato i segni delle relazioni: `K*K−KK*=−2H`, `[N,K]=−2HK`, `[N,K*]=2HK*` sono corretti. Per `h<0` la scala termina in `ker K*`, non in `ker K`; il testo usa il caso giusto.

**Giudizio:** raccordo breve ma necessario con le ipotesi della dipendenza interna. Non è un errore nella conclusione di spettro finito per il toro irrazionale.

## 2. Precisazioni matematiche ed editoriali

### B1 — «Noncentral part» non è il termine corretto

**Dove:** riga 47484, dopo `thm:YMTopologicalEnergyDecomposition`.

La formula del teorema è corretta, ma il resto è `F−iλI`, cioè la deviazione dalla curvatura scalare media, non in generale la parte non centrale. Nel caso commutativo di un fibrato in rette una curvatura variabile è centrale e può avere energia strettamente maggiore del minimo. Per esempio, sul toro con derivazioni coordinate, `a1=0`, `a2=i sin x` dà `F=i cos x`, centrale e di media nulla, ma con energia positiva.

Proposta: «the squared tracial L² norm of the deviation from the scalar mean curvature». Evita anche l'ambiguità di «trace norm», che normalmente indica una norma di tipo L¹.

### B2 — Portata astratta della stratificazione nel capitolo 88

**Dove:** `thm:YMMoritaCovariance`, riga 48885 e soprattutto riga 48900.

Il trasporto di connessioni, energie e punti critici è corretto nelle ipotesi scritte. La frase finale della prova parla però di spettro finito per algebre differenziali astratte, mentre la finitezza è stata dimostrata per il toro irrazionale. Non segue dalle sole ipotesi astratte del capitolo 88.

Per vedere la distinzione, considerare una famiglia costante di moduli di Heisenberg su un parametro centrale `s∈[1,2]`, con derivazioni `δ_j=s δ_j^0` e connessione `∇_j=s∇_j^0`. La curvatura è `iκ s² I`, è parallela per queste derivazioni e ha spettro infinito. L'integrazione della traccia canonica rispetto a `s` è fedele e invariante. Ciò non contraddice il trasporto: mostra che l'aggettivo «finite» non è giustificato in tale generalità.

Precisare: il trasporto conserva le proiezioni spettrali disponibili; nel caso delle algebre di rotazione e delle connessioni critiche del capitolo 87 questo dà la stratificazione finita già costruita. Le applicazioni ai tori non cambiano.

### B3 — Esposizione e fonti

- La sezione «What has been established» del capitolo 83 ripete il contenuto immediatamente precedente. Può diventare un breve paragrafo di raccordo; non è un difetto matematico.
- Il capitolo 89 è molto breve e svolge essenzialmente un solo esempio-proposizione. Non c'è incoerenza logica, ma si può valutare di usarlo come sezione iniziale del blocco finito.
- I capitoli 86–87 non sono copie delle prove delle fonti: sostituiscono risultati di integrazione delle rappresentazioni con argomenti di scala/ellitticità e sostituiscono la cancellazione citata da Rieffel con una prova attraverso il modello AT. Le sostituzioni sono motivate dall'autosufficienza, ma devono restare riconoscibili e portano l'onere di A1–A3.
- Il cambio di parametro del gauge `u↔u*` è dichiarato correttamente. Le fonti Connes–Rieffel lavorano già con moduli destri e prodotto interno lineare nella seconda variabile: questi due aspetti non sono innovazioni del libro.

## 3. Controllo speciale: il caso non primitivo

### 3.1 La molteplicità è quella giusta

Con `R=mq+νp`, `pt−qk=1`, `s=tm+kν`, la trasformazione da `(m,ν)` a `(R,s)` è unimodulare. Quindi

\[
\gcd(R,s)=g=\gcd(|m|,|\nu|),\qquad d=R/g.
\]

La fase `ω=exp(−2πis/R)` ha ordine esattamente `d`, non necessariamente `R`. La prova mantiene questa distinzione. Per `ν=0`, si ha `g=m`, `d=q`; il caso libero è incluso, senza confondere il rango del modulo con la dimensione delle matrici.

### 3.2 Classificazione delle coppie esatte

La proposizione 92.3.1 decompone prima per `X^d,Y^d`. Solo dentro uno di questi autospazi congiunti usa un autospazio di `X` e le sue traslate tramite `Y`. Questo è essenziale: il solo autospazio di `X` non basterebbe a fissare `Y^d`.

Le dimensioni dei blocchi irriducibili sono `d`; il loro numero, contando ripetizioni, è `g`. I caratteri coincidenti non sono esclusi. La conclusione `Sym^g(T²)` è corretta.

### 3.3 Correzione del teorema 95.3.1

Ho verificato la catena seguente sulle quantità originali, non usando il risultato da dimostrare:

1. Il matching produce costo al più `Nδ²`; la stima angolo–corda dà `Σ ε_s²≤π²Nδ²/4`.
2. Se un ciclo non ha lunghezza divisibile per `d`, la somma degli angoli ha modulo almeno `2π/d`. Il bound superiore `(π/2)Nδ` è incompatibile con `δ≤10⁻⁶g⁻⁴/d²`. Le lunghezze sono quindi `k_l d`, con `Σ k_l=g`.
3. La prima correzione spettrale costa al più `a=(π/2)gdδ`. Il raggruppamento dei caratteri a scala `ρ=d√δ` sposta le griglie di al più `gρ/d`.
4. Per componenti diverse il gap **prima** della correzione è almeno `(2/π)ρ/d−2a≥ρ/(2d)`. Dentro una componente, i livelli sbagliati hanno gap almeno `4/d−2(a+gρ/d)≥3/d`, per `d≥2`. Quando `d=1` non ci sono livelli sbagliati interni.
5. Ne segue `||Y−Z||₂≤2√δ`. Ogni blocco mantenuto è quadrato, con la stessa dimensione `μ_c` su sorgente e destinazione. Il completamento del polar è quindi lecito anche se il blocco è singolare.
6. La somma degli errori quadrati aggiunti è controllata dalla massa scartata: `||Y−Y0||₂²≤8δ`. La relazione di Weyl è esatta.

Il punto decisivo è il quarto: il testo non sostituisce indebitamente il difetto originario con il difetto della matrice già arrotondata. Non occorre una separazione uniforme dei caratteri centrali.

### 3.4 Distribuzione e scale

Nel lemma 96.2.1 l'identità del difetto d'angolo è corretta:

\[
R(1)-T(1)=Y_0X_0(\omega Y^*X^*-X^*Y^*).
\]

Il suo costo resta `δ`; non viene sostituito con `t` quando si stima il bordo superiore. L'interpolazione è fatta sui logaritmi e poi esponenziata: non richiede logaritmi commuting. I valori sui quattro lati coincidono con quelli prescritti.

Le stime dei link sono `Ct/p` e `Ct/q+Cδ` sul bordo superiore. Dopo la media e la divisione per le mesh, il costo è

\[
C\sqrt{r_j}\,(qt+q^{3/2}\delta).
\]

Il difetto `δ` riguarda solo una frazione `1/q` dei link verticali. È questo che evita di reintrodurre un fattore `√q` sul termine principale `qt`.

Con `F≤C√E`, `δ≤Cq⁻²√E` e `t≤Cq⁻¹E^{1/4}`, il termine principale è `CE^{1/4}`. L'errore in norma operatore di `Y` è solo `O(q⁻¹/²E^{1/4})`, ma basta a definire i logaritmi uniformemente per `j` grande. Non viene scambiata la norma Hilbert–Schmidt normalizzata con quella operatore.

Nel caso primitivo si usa la correzione più forte `t≤Cq⁻¹√E`, ottenendo `C√E`.

### 3.5 Trasporto e conclusione

Il lemma 96.4.1 usa cancellazione e una vera isometria parziale rettangolare, non soltanto uguaglianza delle tracce. Il polar parametrico controlla entrambi i supporti. La trasformazione del potenziale comprende il termine indispensabile

\[
Va_iV^*+V\delta_i(V^*)\Pi.
\]

Le differenze fra campi sono trasportate con un'isometria L² esatta, quindi non vengono differenziati gli errori arbitrari della successione quasi-minimizzante.

Nel teorema 96.5.1, le fasi delle `g` componenti percorrono tutti i caratteri centrali perché `d p h1=d q h2=2πr0,j`. Rimangono in un compatto uniforme. Non serve scegliere un ordinamento continuo quando i caratteri collidono: basta un ordinamento qualsiasi e un'estrazione in dimensione `2g` fissata.

**Conclusione specifica:** non ho trovato un difetto nel passaggio ai non primitivi. La generalità provata è «ogni classe positiva fissata», non «uniformemente su classi con molteplicità crescente».

## 4. Altri controlli del blocco finito

- **90:** numero dei blocchi, rango `R`, coefficienti della traccia, stima norma operatore/L², supporti dei link e orientazione del plaquette verificati.
- **91:** gli errori delle espansioni hanno differenze trasverse controllate. Dopo divisione per `h1h2` non resta un rapporto incontrollato fra le mesh. La compressione del commutatore del trasporto polare dà il segno necessario alla curvatura di Grassmann.
- **92:** integrità della carica, congruenza modulo `q`, sua stabilizzazione su sublivelli fissati e Jensen sull'arco piccolo sono compatibili. Il minimo è globale per `j` sufficientemente grande, non soltanto un minimo locale. La stima del difetto di curvatura non contiene errore additivo.
- **93:** il liminf non richiede bounds operatore sui potenziali. Il fattore `h_i` compensa la conversione L²→operatore; gli errori quadratici sono usati contro test bounded, come errori L¹, non falsamente come errori L². L'identificazione finale usa Bessel su finestre finite.
- **94:** recovery H¹, bootstrap H² dei gauge, lift dei gauge e apertura della proiezione sul quoziente sono coerenti. La Γ-convergenza è sullo spazio H¹ con topologia relativa L². Il testo non dichiara recovery sull'intero dominio distribuzionale L².
- **96:** la compattezza delle quasi-minimizzanti è provata separatamente e non dedotta da una Γ-convergenza priva di equicoercività. Il limite è liscio per la forma esplicita della famiglia di confronto. L'errore sui minimi è `O(|θ−p/q|+q⁻⁸)`, con la normalizzazione corretta.

## 5. Fonti effettivamente confrontate

1. **Atiyah–Bott, The Yang–Mills Equations over Riemann Surfaces:** lettura delle pagine originali pertinenti, in particolare pp. 539–540 (gruppo di gauge), 545–552 (§§3–4, funzionale, variazione della curvatura, Lemma 4.5 e Proposizione 4.6), 553–554 per il raccordo alla superficie. Il capitolo 83 è una riformulazione nel linguaggio dei fibrati vettoriali/projective modules, non una trascrizione della costruzione tramite fibrati principali. Le formule di prima variazione e i fattori sono stati controllati indipendentemente.
2. **Connes–Rieffel, Yang–Mills for Non-Commutative Two-Tori:** pagine originali 241–262, con controllo diretto del Teorema 2.1 e Lemma 2.2, della prova della Proposizione 3.1, del Teorema 4.1 e dei Lemmi/Proposizioni 5.1–5.5. Il segno del gauge è tradotto mediante `u↔u*`; la normalizzazione delle derivazioni è dichiarata nel libro. Il lemma CCR alternativo e il raccordo topologico richiedono un controllo proprio, non sono automaticamente coperti dalla fonte. Disponibile anche nella [copia sul sito di Rieffel a Berkeley](https://math.berkeley.edu/~rieffel/papers/yang_mills.pdf).
3. **Rieffel, Critical Points of Yang–Mills for Noncommutative Two-Tori:** §§1–4, Teoremi 1.1, 2.1, 4.1 e Proposizioni 3.1–3.4, pp. 535–545. Confrontati equazione critica, decomposizione finita, formula dei valori, finitezza dei tipi sotto una soglia e degenerazione aritmetica. La prova analitica del libro è alternativa a quella che integra la rappresentazione nella fonte.
4. **Ambjørn–Makeenko–Nishimura–Szabo:** §4.2, formule (4.27)–(4.32), controllate per link, plaquette e gauge. Non contiene il teorema di Γ-convergenza nella specifica topologia del libro: non è stata usata per certificarlo per citazione.
5. **Griguolo–Seminara:** §4, in particolare (4.1)–(4.20) e la classificazione con molteplicità. Conferma il contesto delle coppie di Weyl e dei caratteri; non sostituisce la prova quantitativa a fase variabile del capitolo 95.

Glebsky è un confronto metodologico citato nel testo, non una dipendenza della dimostrazione del capitolo 95. Analogamente le disuguaglianze di Sobolev utilizzate nel capitolo 93 sono provate lì; il rinvio a Xiong–Xu–Yin è bibliografico. Non ho attribuito a queste fonti risultati quantitativi del libro senza verificarne l'enunciato.

Dipendenze interne controllate per le applicazioni: cancellazione via modello AT e rappresentanti lisci; formule dell'azione sinistra del capitolo 71; normalizzazione di curvatura/Chern; dati di proiezione e convergenza pesata del capitolo 81; ipotesi dell'ellitticità matriciale del capitolo 45. La differenza fra quest'ultima e il caso compresso è A3.

## 6. Verifiche riproducibili

- Tutti i riferimenti `ref/eqref/pageref` della Parte IX hanno una label presente nel sorgente.
- Il sorgente in `part9-build` è byte per byte uguale al TeX esaminato. Il log corrispondente conclude con 838 pagine e non contiene warning, overfull o underfull. Ho verificato la corrispondenza e il log; non ho eseguito una nuova compilazione di un sorgente invariato.
- Rieseguiti i 16 test di falsificazione della correzione a molteplicità fissata e i 9 test della distribuzione sui link: tutti passano. Includono caratteri coincidenti, vicini, distinti e perturbazioni non commuting. Sono controlli finiti delle implementazioni, non prove né verifiche di tutti i possibili cicli.
- Repository lasciato invariato. Gli untracked preesistenti non sono stati cancellati o incorporati.

## 7. Quale generalizzazione affrontare dopo questi raccordi

Non chiamerei «versione generale» una sola estensione indistinta. Ci sono problemi diversi:

1. **Togliere “smooth” dal recupero di tutti i minimi nel dominio H¹.** È il passo più vicino al risultato attuale. Occorre un lemma di compattezza dei gauge finiti: se `A_j→a`, `B_j→b` fortemente L² e `B_j` è ottenuto da `A_j` tramite `v_j`, l'identità esatta

   \[
   \frac{\beta_i(v_j)-v_j}{h_i}=v_jA_{i,j}-B_{i,j}\beta_i(v_j)
   \]

   controlla le differenze prime di `v_j` in L². Per rappresentanti centrati,

   \[
   \left|\frac{e^{ikh}-1}{h}\right|\geq\frac2\pi|k|,
   \qquad |kh|\leq\pi,
   \]

   quindi si ottiene compattezza Fourier L². Il limite è un gauge unitario debole; l'equazione limite `Dv=va−bv` e il bootstrap già usato nel capitolo 94 lo portano in H² quando `a,b∈H¹`. Applicato al recovery di un minimo H¹ e alla compattezza del teorema 96.5.1, questo dovrebbe identificare ogni minimo H¹ con un minimo liscio modulo H²-gauge. La catena è concreta; prima di promuoverla a nuovo teorema vanno scritti il limite unitario fra algebre variabili e l'equazione debole con i supporti.
2. **Recovery per tutto il dominio L² con curvatura distribuzionale L².** Non segue dal calore: prodotti di due fattori L² convergono in L¹, non necessariamente in L². Serve una regolarizzazione che controlli la curvatura, probabilmente dopo una scelta di gauge. Non è dimostrato dal capitolo 94.
3. **Compattezza di tutti i sublivelli di energia.** È più forte della compattezza delle quasi-minimizzanti e richiede un controllo di gauge globale. La stabilità attuale, che usa `E≤E0`, non lo dà.
4. **Uniformità per classi variabili o molteplicità crescente.** Le costanti del capitolo 95 dipendono esplicitamente da `g`. Non c'è oggi tale uniformità; non si può eliminare la dipendenza per sola notazione.

Prima completare A1–A3. Poi il punto 1 è l'estensione da verificare per prima. I punti 2–4 non sono conseguenze già ottenute né promesse di fattibilità.

## 8. Inventario delle unità esaminate

La tabella seguente copre tutte le unità numerate e i remark/esempi della Parte IX. “Regge” significa che non è emerso un errore nel controllo locale; “dipendenza” segnala un raccordo precedente che va espanso, non un nuovo errore nel calcolo dell'unità. Le transizioni e le formule fuori ambiente sono incluse nel controllo per capitolo e nei rilievi sopra.

| Riga | Unità / label stabile | Esito |
|---:|---|---|
| 46298 | 83.1.1 definition; `def:ClassicalBundleConnection` | Definizione coerente con le formule e le applicazioni. |
| 46322 | 83.1.2 definition; `def:ClassicalCurvature` | Definizione coerente con le formule e le applicazioni. |
| 46342 | 83.1.3 example — The abelian case; `ex:ClassicalAbelianConnection` | Controllato insieme al contesto: nessun ulteriore errore individuato. |
| 46354 | 83.1.4 definition; `def:ClassicalGaugeGroup` | Definizione coerente con le formule e le applicazioni. |
| 46406 | 83.2.1 definition; `def:ClassicalYangMillsFunctional` | Definizione coerente con le formule e le applicazioni. |
| 46417 | 83.2.2 theorem — First variation and Yang--Mills equation; `thm:ClassicalYangMillsEquation` | Regge: variazione e integrazione per parti; nessun bordo. |
| 46470 | 83.2.3 corollary — Yang--Mills on a surface; `cor:ClassicalYangMillsSurfaceParallelCurvature` | Regge: Hodge star in dimensione due. |
| 46494 | 83.2.4 proposition — The irreducible case; `prop:ClassicalIrreducibleYangMillsCentralCurvature` | Regge: endomorfismo parallelo e irriducibilità. |
| 46528 | 83.3.1 theorem — Smooth Serre--Swan correspondence; `thm:SmoothSerreSwanYangMills` | Regge: immersione mediante partizione quadratica e proiezione liscia. |
| 46599 | 83.3.2 proposition — The differential-geometric dictionary; `prop:ClassicalProjectiveModuleDictionary` | Regge: localizzazione delle sezioni e Leibniz. |
| 46858 | 84.1.1 definition; `def:CRCompatibleConnection` | Definizione coerente con le formule e le applicazioni. |
| 46880 | 84.1.2 proposition — Existence and affine structure; `prop:CRConnectionsAffineSpace` | Regge: differenze A-lineari skew e connessione di Grassmann. |
| 46932 | 84.2.1 definition; `def:CREndomorphismTrace` | Definizione coerente con le formule e le applicazioni. |
| 46940 | 84.2.2 proposition; `prop:CREndomorphismTraceProperties` | Regge: formula matriciale, rango uno, indipendenza della realizzazione. |
| 46976 | 84.2.3 lemma — Covariant invariance of the trace; `lem:CRCovariantTraceInvariance` | Regge: termini della proiezione e traccia dei commutatori. |
| 47021 | 84.3.1 definition; `def:CRCurvature` | Definizione coerente con le formule e le applicazioni. |
| 47030 | 84.3.2 proposition; `prop:CRCurvatureProperties` | Regge: A-linearità, skew-adjointness, Bianchi. |
| 47078 | 84.3.3 definition; `def:CRYangMillsFunctional` | Definizione coerente con le formule e le applicazioni. |
| 47095 | 84.3.4 theorem — Gauge invariance; `thm:CRYangMillsGaugeInvariance` | Regge: coniugazione della curvatura e traccia. |
| 47131 | remark — Comparison with the source convention | Controllato insieme al contesto: nessun ulteriore errore individuato. |
| 47148 | 84.4.1 lemma — Curvature of an affine variation; `lem:CRCurvatureAffineVariation` | Regge: termine quadratico e bracket della Lie algebra. |
| 47179 | 84.4.2 lemma — Covariant adjoint identity; `lem:CRCovariantAdjointIdentity` | Regge: segno dell’aggiunto e costanti di struttura. |
| 47206 | 84.4.3 theorem — First variation and Yang--Mills equation; `thm:CRYangMillsEquation` | Regge: variazione arbitraria e fedeltà della traccia. |
| 47280 | example — The free module | Controllato insieme al contesto: nessun ulteriore errore individuato. |
| 47355 | 85.1.1 definition; `def:YMTraceCurvatureCharge` | Definizione coerente con le formule e le applicazioni. |
| 47370 | 85.1.2 proposition — Trace-Chern invariance; `prop:YMTraceCurvatureChargeInvariant` | Regge: invarianza rispetto alla connessione nel caso abeliano. |
| 47402 | remark — Relation with the first Chern number | Controllato insieme al contesto: nessun ulteriore errore individuato. |
| 47425 | 85.2.1 theorem — Topological decomposition of the Yang--Mills energy; `thm:YMTopologicalEnergyDecomposition` | Formula e prova reggono; correggere la prosa successiva B1. |
| 47486 | 85.2.2 corollary — Connes--Rieffel minimum theorem; `cor:YMConnesRieffelMinimum` | Regge: esistenza del campo scalare è un’ipotesi esplicita. |
| 47505 | remark — Attainment is an additional assertion | Controllato insieme al contesto: nessun ulteriore errore individuato. |
| 47514 | 85.2.4 corollary — Minimizers solve the field equation; `cor:YMConstantCurvatureSolvesFieldEquation` | Regge: curvatura scalare covariantemente costante. |
| 47564 | example — The free module | Controllato insieme al contesto: nessun ulteriore errore individuato. |
| 47591 | 85.4.1 proposition — Weighted slope defect; `prop:YMWeightedSlopeDefect` | Regge: identità di varianza pesata; non inferisce indebitamente l’attainment. |
| 47632 | example — Two Heisenberg summands | Controllato insieme al contesto: nessun ulteriore errore individuato. |
| 47664 | 85.5.1 proposition — Classical topological bound; `prop:YMClassicalSurfaceTopologicalBound` | Regge: traccia integrata e area. |
| 47798 | 86.2.1 lemma — Smooth bounded CCR normal form; `lem:YMSmoothBoundedCCRNormalForm` | A1: espandere regolarità, norme di grafo e domini chiusi. |
| 47933 | remark | Controllato insieme al contesto: nessun ulteriore errore individuato. |
| 47943 | 86.3.1 proposition — Diagonal normal form; `prop:YMDiagonalNormalForm` | Riduzione finita e gauge reggono; dipende da A1. |
| 48054 | 86.4.1 proposition — Residual gauge relation; `prop:YMResidualGaugeRelation` | Regge: coefficienti Fourier e matching via traccia. |
| 48122 | 86.5.1 lemma — Topology of the normal-form quotient; `lem:YMNormalFormQuotientTopology` | A2: manca l’identificazione continua dello spazio di molteplicità. |
| 48212 | 86.5.2 theorem — Connes--Rieffel moduli space; `thm:YMConnesRieffelModuliSpace` | Enunciato conforme alla fonte; dipende da A1–A2. |
| 48231 | example — The primitive case | Controllato insieme al contesto: nessun ulteriore errore individuato. |
| 48245 | remark — Exact scope | Controllato insieme al contesto: nessun ulteriore errore individuato. |
| 48283 | 87.1.1 lemma — Cancellation for the irrational rotation algebra; `lem:YMIrrationalRotationCancellation` | Regge sotto il modello AT interno; Schur complement e polar liscio. |
| 48352 | 87.1.2 definition — Arithmetic partition; `def:YMCriticalArithmeticPartition` | Definizione coerente con le formule e le applicazioni. |
| 48381 | 87.2.1 lemma — Finite-spectrum curvature; `lem:YMCriticalCurvatureFiniteSpectrum` | A3: completare il raccordo ellittico; scala e segni verificati. |
| 48457 | 87.2.2 theorem — Rieffel's critical-point decomposition; `thm:YMCriticalPointDecomposition` | Riduzione algebrica regge; dipende da A3. |
| 48498 | 87.3.1 theorem — Arithmetic classification of critical values; `thm:YMCriticalValues` | Formula regge; usa la decomposizione precedente. |
| 48533 | 87.3.2 corollary — The minimum inequality; `cor:YMCriticalPartitionInequality` | Regge: Cauchy–Schwarz con pesi positivi. |
| 48555 | 87.3.3 proposition — Discreteness below a fixed energy; `prop:YMCriticalValuesLocallyFinite` | Regge: bounds interi su cariche, molteplicità e ranghi. |
| 48577 | remark — Arithmetic degeneracy | Controllato insieme al contesto: nessun ulteriore errore individuato. |
| 48606 | 87.4.1 theorem — Nonflat critical strata; `thm:YMNonflatCriticalStratum` | Classificazione regge; dipende da A1–A3. Espandere la trivializzazione locale delle proiezioni per la topologia. |
| 48655 | definition | Definizione coerente con le formule e le applicazioni. |
| 48678 | 88.2.1 proposition — Tensor-product connection; `prop:YMTensorProductConnection` | Regge: bilanciamento, inner product e termini misti. |
| 48739 | 88.3.1 lemma — Dual differential connection; `lem:YMDualDifferentialConnection` | Regge: azioni coniugate e identità dei prodotti interni. |
| 48780 | 88.3.2 theorem — Invertibility and gauge equivariance of transport; `thm:YMMoritaTransportBijection` | Regge: tensore duale, endomorfismi e gauge. |
| 48823 | 88.4.1 proposition — Trace and energy under transport; `prop:YMMoritaEnergyTransform` | Regge: fattore di traccia e termine incrociato. |
| 48874 | 88.4.2 theorem — Morita covariance of Yang--Mills theory; `thm:YMMoritaCovariance` | Trasporto regge; precisare la portata dello spettro finito (B2). |
| 48912 | 88.5.1 theorem — Minimizing moduli for an arbitrary projective module; `thm:YMArbitraryProjectiveModuli` | Caso libero e orientazione Morita coerenti; dipendenze A1–A2. |
| 48954 | 88.5.2 corollary — Critical-stratum moduli; `cor:YMAllCriticalStrata` | Riduzione regge; eredita i raccordi della classificazione. |
| 48992 | 89.1.1 proposition; `prop:YMGraphCurvatureObstruction` | Regge: energia esatta e confronto delle palle grafiche. |
| 49034 | remark | Controllato insieme al contesto: nessun ulteriore errore individuato. |
| 49045 | example | Controllato insieme al contesto: nessun ulteriore errore individuato. |
| 49103 | 90.1.1 lemma; `lem:YMFiniteBlocks` | Regge: pq blocchi, rango mq+νp e traccia. |
| 49137 | 90.2.1 definition; `def:YMFiniteAction` | Definizione coerente con le formule e le applicazioni. |
| 49153 | 90.2.2 proposition; `prop:YMFiniteGauge` | Regge: supporti, trasporti unitari e compattezza finita. |
| 49180 | 90.2.3 definition; `def:YMPolarChart` | Definizione coerente con le formule e le applicazioni. |
| 49213 | 91.1.1 lemma; `lem:YMFourierComparison` | Regge: troncamento, fasi, no-wrap e code. |
| 49239 | 91.1.2 lemma; `lem:YMPolarExpansion` | Regge: identità esatte e differenze del resto. |
| 49269 | 91.2.1 proposition; `prop:YMSmoothConsistency` | Regge: derivazioni trasverse, compressione e segni. |
| 49343 | example | Controllato insieme al contesto: nessun ulteriore errore individuato. |
| 49371 | 92.1.1 lemma; `lem:YMReferenceFlux` | Regge: coniugazioni di wrap e fase residua. |
| 49396 | 92.1.2 proposition; `prop:YMChargeCongruence` | Regge: determinante ordinario/ridotto e stabilizzazione della carica. |
| 49447 | 92.2.1 lemma; `lem:YMScalarPlaquette` | Regge: quattro tipi di plaquette, senza primitività. |
| 49473 | 92.2.2 theorem; `thm:YMExactFiniteMinimum` | Regge: minimizzatore globale nel sublivello controllato e Jensen. |
| 49498 | 92.2.3 corollary; `cor:YMExcessControlsCurvature` | Regge: carica fissata, Taylor e nessun errore additivo. |
| 49521 | 92.3.1 proposition; `prop:YMFiniteMinModuli` | Regge anche per caratteri ripetuti; decomposizione congiunta prima della scala. |
| 49558 | example | Controllato insieme al contesto: nessun ulteriore errore individuato. |
| 49578 | 93.1.1 theorem; `thm:YML2Liminf` | Regge: forte L², remainder L¹ contro test e Bessel. |
| 49671 | 93.2.1 lemma; `lem:YMSobolevTools` | Regge: convoluzione, Hölder, prodotto L⁴×L⁴ e code. |
| 49723 | 94.1.1 proposition; `prop:YMH1Recovery` | Regge: smoothing H¹ e scelta diagonale. |
| 49752 | definition | Definizione coerente con le formule e le applicazioni. |
| 49763 | 94.2.2 proposition; `prop:YMGaugeClosedOrbits` | Regge: gauge H², limite unitario e bootstrap. |
| 49814 | 94.2.3 lemma; `lem:YMGaugeLift` | Regge: polar, termine affine derivativo, diagonale H². |
| 49857 | 94.3.1 lemma; `lem:YMQuotientSequences` | Regge: saturazioni aperte e scelta di rappresentanti. |
| 49879 | definition | Definizione coerente con le formule e le applicazioni. |
| 49887 | 94.3.3 theorem; `thm:YMGammaH1` | Regge nello spazio dichiarato, non nel dominio distribuzionale maggiore. |
| 49908 | remark | Controllato insieme al contesto: nessun ulteriore errore individuato. |
| 49935 | 95.1.1 lemma; `lem:YMSpectralMatching` | Regge: decomposizione bistocastica con argomento interno. |
| 49966 | 95.2.1 lemma; `lem:YMPrimitiveCorrection` | Regge: un solo ciclo, gap originale e polar scalare. |
| 50005 | 95.3.1 theorem; `thm:YMMultiplicityCorrection` | Regge: controllo dettagliato nella sezione 3 del report. |
| 50090 | 95.3.2 remark; `rem:YMCorrectionOperatorNorm` | Corretto: distingue norma operatore e Hilbert–Schmidt. |
| 50109 | 96.1.1 lemma; `lem:YMAxialEstimates` | Regge: conteggio delle plaquette, medie e mesh. |
| 50148 | 96.2.1 lemma; `lem:YMDistributedGauge` | Regge: logaritmi, lati e residuo δ al solo bordo superiore. |
| 50237 | 96.3.1 theorem; `thm:YMUniformStability` | Regge: soglie uniformi per classe fissata e due moduli di stabilità. |
| 50281 | 96.4.1 lemma; `lem:YMSmoothFrameTransport` | Regge sotto le dipendenze interne controllate; entrambi i supporti e termine derivativo. |
| 50354 | 96.5.1 theorem; `thm:YMAllClassQuasiMinCompactness` | Catena finita regge. Recupero di tutti i minimi lisci usa la classificazione con A1; non richiede la topologia A2. |
| 50426 | 96.5.2 corollary; `cor:YMVariationalConclusion` | Combinazione corretta nelle portate dichiarate; eredita A1 per il recupero generale liscio. |
| 50460 | remark | Controllato insieme al contesto: nessun ulteriore errore individuato. |
