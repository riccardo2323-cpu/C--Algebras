# Audit completo dell’Appendice B

## Versione, perimetro e verdetto

Stato: **AUDIT COMPLETO CON RILIEVI — non ancora corretto**.

- Commit del sorgente: [`86118ba45ca6e60b31d6768f8aee8f373c18f13a`](https://github.com/riccardo2323-cpu/C--Algebras/commit/86118ba45ca6e60b31d6768f8aee8f373c18f13a).
- Blob di `C_-algebras.tex`: `b057987b576a18ae33c4ee880aaf59050ed6cfb5`.
- Perimetro: `app:DifferentialGeometry`, righe 52602–53193; sezioni B.1–B.7, **18 ambienti numerati**, tutte le formule e tutti i paragrafi non numerati. Controllati anche i richiami esterni alle etichette dell’appendice.
- PDF ricompilato da questo sorgente: 861 pagine; Appendice B alle **pagine stampate 847–854**, coincidenti con gli indici del visualizzatore a partire da 1. Numerazione verificata nel PDF e nel relativo `.aux`.
- Al momento della verifica il sorgente coincide con il commit indicato. I PDF bibliografici locali non tracciati non sono modifiche al libro e non sono stati aggiunti al commit.
- Ultima compilazione locale: nessun errore, riferimento indefinito, warning LaTeX, overfull o underfull. Ispezionate visivamente tutte le otto pagine dell’appendice.
- Anche l’[action GitHub](https://github.com/riccardo2323-cpu/C--Algebras/actions/runs/52723634404) è riuscita; il commit automatico `2009615` aggiorna soltanto il PDF. Scaricato e controllato anche quel PDF: 861 pagine, Appendice B sempre a pp. 847–854. Il blob del sorgente auditato non cambia.

**Verdetto.** L’appendice contiene una costruzione matematica sostanzialmente corretta, ma non è ancora corretta in ogni formulazione. Tre problemi richiedono un’ipotesi o un dominio espliciti: B-01, B-02 e B-03. Ci sono inoltre convenzioni reali/complesse da distinguere, definizioni omesse e due raccordi dimostrativi da completare. Le formule centrali di curvatura, Bianchi, aggiunto di Hodge, trasformazione di gauge e variazione della curvatura hanno superato il controllo diretto.

Il confronto bibliografico è stato svolto, non soltanto proposto. Non manca una fonte indispensabile per concludere questo audit. Non sono state apportate modifiche all’Appendice B. «Completo» riguarda la copertura del controllo, non una garanzia assoluta di assenza di errori.

## Rilievi

### B-01 — Nel corollario sull’olonomia manca la connessione della varietà

**PDF:** Corollary B.6.4, *Irreducible holonomy*, p. 854; da leggere con Definition B.6.2 e Proposition B.6.3, p. 853. Etichetta: `cor:AppendixIrreducibleHolonomyScalar`. [Sorgente, righe 53130–53143](https://github.com/riccardo2323-cpu/C--Algebras/blob/86118ba45ca6e60b31d6768f8aee8f373c18f13a/C_-algebras.tex#L53130-L53143).

**Categoria:** errore nell’enunciato per ipotesi mancante; confermato.

L’enunciato conclude che un endomorfismo parallelo skew-adjoint sia `iλ I_E` con un’unica costante reale. Le ipotesi permanenti dell’appendice non assumono che `M` sia connessa. B.6.3 lo assume espressamente, ma B.6.4 non ripete l’ipotesi né dichiara di mantenerla. La definizione di irriducibilità riguarda l’olonomia in un punto fissato.

**Controesempio:** `M=S¹ ⊔ S¹`, fibrato in rette complesso banale, connessione piatta su entrambe le componenti. L’olonomia sulla fibra di dimensione uno è irriducibile. L’endomorfismo uguale a `iI` sulla prima componente e a `2iI` sulla seconda è liscio, parallelo e skew-adjoint, ma non è un unico multiplo costante dell’identità su tutto `M`.

**Correzione:** aggiungere «Assume that M is connected» al corollario. Per una versione non connessa occorre invece formulare ipotesi e conclusione componente per componente. La prova attuale è corretta con l’ipotesi aggiunta. Kobayashi–Nomizu, I, II §4, distingue il confronto dei gruppi di olonomia attraverso cammini; non autorizza il salto fra componenti diverse.

**Effetto sul corpo del libro:** il capitolo 83 assume già `M` connessa e la propria prova richiama esplicitamente la connessione. Questo rilievo non confuta quella applicazione.

### B-02 — Cammino liscio a tratti e sezione globalmente liscia non sono compatibili

**PDF:** inizio di §B.6, p. 852, «Let γ … be a piecewise-smooth path»; Theorem B.6.1, *Parallel transport*, p. 853. Etichetta: `thm:AppendixParallelTransport`. [Righe 53037–53083](https://github.com/riccardo2323-cpu/C--Algebras/blob/86118ba45ca6e60b31d6768f8aee8f373c18f13a/C_-algebras.tex#L53037-L53083).

**Categoria:** definizione scorretta nella regolarità dichiarata; confermato.

Il testo definisce una sezione lungo un cammino liscio a tratti come una mappa liscia nell’intero intervallo. Ma se `s:[a,b]→E` è liscia e `π∘s=γ`, allora anche `γ` deve essere liscia. Per esempio, sul fibrato banale `R×C→R`, con connessione piatta e `γ(t)=|t|`, il sollevamento parallelo con coordinata di fibra 1 è `s(t)=(|t|,1)`: continuo e liscio a tratti, non liscio globalmente.

**Correzione:** definire le sezioni considerate come continue e lisce su ciascun tratto liscio di `γ`; imporre l’equazione differenziale su quei tratti. Nella prova scegliere la suddivisione compatibile sia con i punti di non regolarità sia con le carte trivializzanti. Le formule di composizione, inversione e unitarietà restano valide. Kobayashi–Nomizu, I, II §3, pp. 68–71, tratta espressamente il trasporto lungo curve lisce a tratti.

### B-03 — Il prodotto L² non è definito su tutte le forme lisce di una varietà non compatta

**PDF:** §B.2, p. 849, paragrafo «For Hermitian E, the pointwise metrics combine to give», dopo (B.1). [Righe 52779–52786](https://github.com/riccardo2323-cpu/C--Algebras/blob/86118ba45ca6e60b31d6768f8aee8f373c18f13a/C_-algebras.tex#L52779-L52786).

**Categoria:** dominio mancante; confermato.

L’integrale viene presentato come prodotto interno sulle forme a valori negli endomorfismi, senza ipotesi di compattezza o integrabilità. Su `M=R` euclidea e sul fibrato in rette banale, la 0-forma skew-adjoint costante `α=i` ha integrale quadratico infinito.

**Correzione:** definirlo inizialmente sulle forme lisce a supporto compatto, oppure sulle forme lisce quadrato-integrabili; precisare che su una varietà compatta ogni forma liscia rientra nel dominio. Non occorre imporre la compattezza a tutta l’appendice. Il Theorem B.5.1 la assume già: il suo uso dell’integrazione non soffre di questo problema. Lee, problema 16-22, pp. 438–439, formula il corrispondente prodotto interno nel caso compatto.

### B-04 — La convenzione «tutti i fibrati sono complessi» contraddice gli oggetti reali successivi

**PDF:** introduzione e §B.1, p. 847; Definition B.1.2 e §B.2, p. 848. [Righe 52613–52632](https://github.com/riccardo2323-cpu/C--Algebras/blob/86118ba45ca6e60b31d6768f8aee8f373c18f13a/C_-algebras.tex#L52613-L52632), [52672–52713](https://github.com/riccardo2323-cpu/C--Algebras/blob/86118ba45ca6e60b31d6768f8aee8f373c18f13a/C_-algebras.tex#L52672-L52713).

**Categoria:** convenzioni incoerenti; confermato, senza errore nei calcoli una volta adottata la lettura usuale.

`TM`, `T*M` e `u(E)` sono fibrati reali. In particolare gli endomorfismi skew-adjoint non costituiscono un sottospazio complesso. Inoltre la definizione `D:C∞(M)→R` presuppone funzioni reali, mentre il corpo del libro usa anche `C∞(M)` per l’algebra complessa delle sezioni e delle matrici di proiezioni.

**Correzione:** riservare la convenzione complessa al fibrato ausiliario `E`; dichiarare reali tangente, cotangente e `u(E)`. Scrivere `C∞(M,R)` nella definizione di derivazione, e precisare quando si passa a `C∞(M,C)` e alle forme complesse. Per `E⊗Λ^kT*M` dichiarare l’interpretazione reale del secondo fattore, o usare la sua complessificazione. Lee distingue esplicitamente funzioni reali, fibrati reali e variante complessa; Kobayashi–Nomizu, I, III §1, considera separatamente i due campi.

**Rettifica del precedente rapporto:** Kobayashi–Nomizu, p. 117, usa il prodotto hermitiano **lineare nella prima variabile**, come mostra la formula `Σ ξⁱ overline(ηⁱ)`. Il libro lo vuole lineare nella seconda. La precedente affermazione di coincidenza era un errore dell’audit, non un errore del libro. La traduzione è `h_libro(v,w)=h_KN(w,v)`. Scambiando gli argomenti nella compatibilità metrica si ottiene esattamente la compatibilità adottata nel libro. L’aggiunto di un endomorfismo, il gruppo unitario e la condizione locale `A*+A=0` restano gli stessi: in un frame unitario del libro `h(v,w)=v*w`, e la regola di compatibilità equivale direttamente a tale condizione. Non occorre cambiare i segni delle formule per questo motivo; occorre dichiarare la convenzione e non attribuirla erroneamente alla fonte.

### B-05 — Definizioni e localizzazioni da completare, senza cambiare la teoria

**PDF:** Definition B.1.1, pp. 847–848; Proposition B.4.2 e Definition B.4.3, p. 851; inizio di §B.6, p. 852. Etichette ove presenti: `prop:AppendixConnectionExtensionLocalForm`. [Righe 52634–52655](https://github.com/riccardo2323-cpu/C--Algebras/blob/86118ba45ca6e60b31d6768f8aee8f373c18f13a/C_-algebras.tex#L52634-L52655), [52883–52919](https://github.com/riccardo2323-cpu/C--Algebras/blob/86118ba45ca6e60b31d6768f8aee8f373c18f13a/C_-algebras.tex#L52883-L52919), [53037–53045](https://github.com/riccardo2323-cpu/C--Algebras/blob/86118ba45ca6e60b31d6768f8aee8f373c18f13a/C_-algebras.tex#L53037-L53045).

**Categoria:** definizioni omesse e notazione locale; confermato.

- `pr₁` è standard, ma non viene definita: aggiungere `pr₁(y,v)=y`. Lee esplicita la proiezione sul primo fattore a p. 250, denotandola `π_U`. Non occorre inventare una notazione alternativa.
- La parentesi di Lie dei campi vettoriali in B.4.3 non è introdotta geometricamente. Aggiungere `[X,Y]f=X(Yf)−Y(Xf)` e il fatto che definisce un campo liscio; Lee, p. 186, Lemma 8.25. Le parentesi astratte di una Lie algebra usate altrove non sostituiscono questo raccordo.
- In B.4.2 la matrice locale è dichiarata `A∈Ω¹(M,M_r(C))`. In generale vive su **U**, dominio del frame, non su tutto `M`. Sostituire con `Ω¹(U,M_r(C))` e leggere le formule locali su `U`.
- In B.6 si invoca «the transformation law for A» senza averla scritta. Se il frame cambia da `e` a `e'=eg`, i coefficienti delle sezioni cambiano in `s'=g⁻¹s` e `A'=g⁻¹Ag+g⁻¹dg`. Scrivere questo calcolo in B.4.2: rende esplicita l’indipendenza del frame e l’incollamento dell’estensione. La formula di gauge B.7.2 arriva dopo e riguarda un automorfismo unitario; non è un sostituto testuale del cambio di frame generale. Confronto: Kobayashi–Nomizu, I, II Proposition 1.4, p. 66.

Per il lettore al quale è destinata questa appendice sarebbe inoltre utile una frase che definisca la liscezza di una mappa in carte e un diffeomorfismo come mappa liscia invertibile con inversa liscia. È un completamento espositivo, non un nuovo errore matematico.

### B-06 — La prova dello spazio affine non ne dimostra la non-vuotezza

**PDF:** Proposition B.4.5, *The affine space of Hermitian connections*, p. 852; collegamento con Lemma B.3.1 e il paragrafo successivo, pp. 849–850. Etichetta: `prop:AppendixAffineHermitianConnections`. [Righe 52973–52990](https://github.com/riccardo2323-cpu/C--Algebras/blob/86118ba45ca6e60b31d6768f8aee8f373c18f13a/C_-algebras.tex#L52973-L52990).

**Categoria:** prova incompleta in un punto elementare ma necessario; teorema vero.

La sottrazione di due connessioni e la descrizione delle traslazioni sono corrette. Manca l’esistenza di almeno una connessione hermitiana. Non è lecito desumerla dalla sola descrizione delle differenze. Inoltre il lemma di partizione interno è limitato al caso compatto, mentre B.4.5 non lo è.

**Completamento proposto:** scegliere frame locali unitari e le rispettive connessioni piatte locali `∇ᵃ`; per una partizione liscia localmente finita `ψₐ` subordinata porre `∇=Σₐ ψₐ∇ᵃ`. La somma è localmente finita, la regola di Leibniz segue da `Σψₐ=1`, e la compatibilità hermitiana si conserva perché i pesi sono reali. Sul compatto si usano direttamente `ψₐ=ρₐ²` di B.3.1. Nel caso generale si può enunciare e citare il teorema di partizione: Lee, Theorem 2.23, pp. 43–44; oppure citare il teorema di esistenza di connessioni di Kobayashi–Nomizu, I, II Theorem 2.1, pp. 67–68. Le appendici ammettono questo uso di risultati esterni.

La frase che identifica una mappa `C∞(M)`-lineare con una forma a valori in `End E` può essere spiegata localmente in un frame. Eviterei di far dipendere la generalità non compatta dal solo rinvio a Proposition 83.3.2, che è nel contesto compatto.

### B-07 — Estremi dimensionali e di grado lasciati impliciti

**PDF:** orientazione in §B.2, p. 848; Theorem B.3.2, p. 850; Theorem B.5.1 e formula (B.3), p. 852. [Righe 52715–52721](https://github.com/riccardo2323-cpu/C--Algebras/blob/86118ba45ca6e60b31d6768f8aee8f373c18f13a/C_-algebras.tex#L52715-L52721), [52995–53027](https://github.com/riccardo2323-cpu/C--Algebras/blob/86118ba45ca6e60b31d6768f8aee8f373c18f13a/C_-algebras.tex#L52995-L53027).

**Categoria:** convenzioni minori da esplicitare; non altera le applicazioni alle superfici.

La descrizione dell’orientazione mediante due classi di basi vale in dimensione positiva. In dimensione zero la base vuota non ha due classi: Lee tratta separatamente le orientazioni `±1` dei punti. Anche Stokes usa qui forme di grado `n−1`. Basta limitare questa trattazione a `n≥1`, oppure spiegare le convenzioni di grado negativo e dimensione zero.

Per l’aggiunto di Hodge specificare `1≤r≤n`, e `d∇* = 0` sulle 0-forme. È esattamente il trattamento di Lee, problema 16-22. Il segno in (B.3) è corretto; non va cambiato. Nell’orientazione, «maximal atlas» va inteso massimale fra le carte compatibili con l’orientazione scelta, non come l’intero atlante liscio massimale.

### B-08 — La provenienza è troppo generica e nasconde una riscrittura di formalismo

**PDF:** introduzione, p. 847, e risultati delle sezioni B.3–B.7, pp. 849–854. Etichetta: `app:DifferentialGeometry`. [Righe 52605–52611](https://github.com/riccardo2323-cpu/C--Algebras/blob/86118ba45ca6e60b31d6768f8aee8f373c18f13a/C_-algebras.tex#L52605-L52611).

**Categoria:** aderenza alle fonti e tracciabilità; non è un’accusa di errore nelle identità.

Lee e Kobayashi–Nomizu sono citati, ma solo globalmente, salvo il rinvio a Chapter 10 per B.1.1. Le prove sulle connessioni non sono trascrizioni quasi letterali di Kobayashi–Nomizu: quella fonte sviluppa prima connessioni su fibrati principali e poi la covariazione sui fibrati associati; il libro lavora direttamente con matrici locali e forme a valori negli endomorfismi. È una riorganizzazione significativa, con un motivo valido — evitare una lunga teoria dei fibrati principali — che va dichiarato e controllato come tale.

**Correzione proposta:** localizzare i riferimenti secondo la tabella delle fonti sotto; dichiarare che si usa il formalismo dei fibrati vettoriali, con le convenzioni per forme differenziali di Lee. Non sostituire automaticamente i coefficienti delle formule con quelli del formalismo originario di Kobayashi–Nomizu. In particolare, per forme di gradi `k,l`, Lee, p. 355, usa `α∧β=((k+l)!/(k!l!)) Alt(α⊗β)`, mentre Kobayashi–Nomizu, I, p. 28, usa `Alt(α⊗β)`. Qui `Alt` è l’alternazione normalizzata. La normalizzazione del libro va esplicitata, per esempio indicando che `dx¹∧dx²(∂₁,∂₂)=1`. Il fattore `1/2` nell’equazione di struttura di Kobayashi–Nomizu, II Theorem 5.2, p. 77, non è un coefficiente da trasferire isolatamente nel libro.

Per B.5.1 distinguere la formula scalare di Lee dalla sua estensione covariante. Quest’ultima ha anche un controllo esterno diretto: Atiyah–Bott, §4, formula (4.9), p. 552, scrive e dimostra `d_A*=(-1)^{m+mp+1} * d_A *` sulle `p`-forme. Ponendo `m=n` e `p=r` si ottiene il segno del libro. L’argomento usa il prodotto invariante reale sulla fibra, la regola di derivazione covariante e l’integrazione per parti; si applica qui a `u(E)` con il prodotto `−tr(XY)`. La prova interna è stata controllata anche direttamente. Per B.6.3 indicare invece che si presenta il consueto argomento di trasporto, senza attribuirgli un numero di proposizione della fonte che non è stato identificato.

Le dimostrazioni presenti non sono state accettate perché «standard»: i calcoli locali sono stati verificati direttamente. Le dipendenze esterne dalle ODE e dalle partizioni sono ammesse in appendice, ma vanno localizzate. Lee, Theorem D.6, p. 672, fornisce esistenza, unicità e dipendenza liscia per le ODE non autonome. Per la dipendenza da parametri aggiuntivi si aggiungono equazioni con derivata nulla per quei parametri; per prolungare la soluzione lineare su un tratto compatto si usa il controllo esponenziale della norma con il coefficiente limitato. Sono i raccordi elementari necessari al suo uso qui.

### B-R01 — Raccordo esterno: nella prova di Serre–Swan si usa la trivializzazione intera come una coordinata di fibra

**PDF:** Theorem 83.3.1, *Smooth Serre–Swan correspondence*, p. 744, formula per `ι`; richiamato da §B.1, p. 848, tramite Proposition 83.3.2, p. 745. Etichetta: `thm:SmoothSerreSwanYangMills`. [Righe 46548–46570](https://github.com/riccardo2323-cpu/C--Algebras/blob/86118ba45ca6e60b31d6768f8aee8f373c18f13a/C_-algebras.tex#L46548-L46570).

**Categoria:** errore di tipo/notazione in una dipendenza controllata; confermato. Non è un audit generale del capitolo 83.

Il testo definisce `φⱼ:E|Uⱼ→Uⱼ×Cʳ`, poi scrive `ρⱼ(x)φⱼ(v)` come vettore di `Cʳ`. La prima componente della coppia è un punto della varietà: l’espressione non è quella richiesta. Definire `vⱼ=pr₂∘φⱼ` e usare `ρⱼ(x)vⱼ(v)`; come mappa di fibrati, scrivere anche la componente di base `x`. Il calcolo isometrico che segue è allora corretto. Se si ripetono gli aperti per applicare B.3.1, dichiarare la rinumerazione del ricoprimento prima di tornare a usare `l` per il numero dei termini. Nessuna nuova idea dimostrativa è necessaria.

## Controlli matematici superati

Sono stati ricostruiti i calcoli, compresi i seguenti punti sensibili:

- La funzione cutoff di B.3.1 ha denominatore positivo per `0<r<R`; è piatta sul bordo esterno. La normalizzazione con la somma dei quadrati è liscia e non si annulla. Le palle vanno scelte con chiusura interna alla carta, come previsto all’inizio della prova.
- In Stokes, `Σd(ρₐ²η)=dη`. L’estensione per zero e Fubini sono leciti per i coefficienti a supporto compatto nelle carte. Il caso senza bordo richiesto è provato, non soltanto annunciato.
- Per la convenzione di aggiunto adottata, `(α∧β)*=(-1)^{kl}β*∧α*` è corretta. Non c’è un errore di segno nell’uguaglianza `(A∧A)*=−A∧A` per `A*=-A`.
- La formula indotta `d∇Φ=dΦ+A∧Φ−(-1)^kΦ∧A` soddisfa la regola di Leibniz con l’azione sulle sezioni. Sviluppando Bianchi, i termini `dA∧A` e `A∧dA` si cancellano; quelli cubici si cancellano anch’essi.
- Nella formula dell’aggiunto di Hodge il controllo di parità è `n(r+1)+1+(n-r+1)(r-1) ≡ r mod 2`, coerente con l’integrazione per parti. Su una superficie e sulle 2-forme si ottiene realmente `−*d∇*`.
- In B.6.3 la formula `Φ_y=P_γ T P_γ⁻¹` è indipendente dal cammino perché `P_γ'⁻¹P_γ` appartiene all’olonomia in `x`. Per la liscezza si possono fissare un cammino fino al centro di una carta e poi segmenti radiali nella carta; la dipendenza liscia delle ODE dà la liscezza in `y`. La parallelità lungo ogni cammino segue dall’indipendenza già provata. Non occorre ipotizzare la semplice connessione.
- Le formule `Aᵘ=u*Au+u*du`, `F∇ᵘ=u*F∇u` e `F∇ₜ=F∇+t d∇a+t²a∧a` sono corrette. L’azione sulle connessioni è la convenzione di azione destra; non è un errore di ordine.

Non ho classificato come lacune sostanziali la diagonalizzazione di una matrice skew-adjoint, il Gram–Schmidt liscio, il calcolo locale della regola di Leibniz o la possibilità di scegliere cammini radiali in una carta. Sono passaggi elementari identificabili. La non-vuotezza in B-06 è diversa: è una conclusione necessaria non ancora ottenuta dalla prova scritta.

## Inventario completo

Le righe sono quelle del commit indicato. «Verificato» significa che non è emerso un rilievo ulteriore, tenendo conto delle convenzioni e correzioni trasversali elencate sopra.

| Unità nel PDF | Pagina | Righe TeX | Esito |
|---|---:|---:|---|
| Definition B.1.1 — smooth complex vector bundle | 847–848 | 52634–52656 | Struttura corretta; B-05 per `pr₁` |
| Definition B.1.2 — Hermitian metric | 848 | 52672–52680 | Verificata; `u(E)` reale, B-04 |
| Definition B.2.1 — Hodge star | 849 | 52728–52740 | Verificata con distinzione reale/complesso |
| Proposition B.2.2 — Elementary Hodge identities | 849 | 52742–52766 | Enunciato e prova verificati |
| Lemma B.3.1 — Squared partitions of unity | 849–850 | 52793–52826 | Enunciato e prova verificati |
| Theorem B.3.2 — Stokes for a closed manifold | 850 | 52833–52859 | Prova verificata; convenzione dimensionale B-07 |
| Definition B.4.1 — Connection | 850 | 52863–52881 | Verificata; campo degli scalari B-04 |
| Proposition B.4.2 — Extension and local form | 851 | 52883–52910 | Calcoli verificati; dominio locale e cambio frame B-05 |
| Definition B.4.3 — Curvature | 851 | 52912–52920 | Formula corretta; parentesi dei campi B-05 |
| Proposition B.4.4 — Local curvature and Bianchi | 851 | 52922–52971 | Enunciato, segni e prova verificati |
| Proposition B.4.5 — Affine Hermitian connections | 852 | 52973–52991 | Differenze corrette; esistenza B-06 |
| Theorem B.5.1 — Covariant Hodge-adjoint formula | 852 | 52995–53028 | Prova e segno verificati; grado zero B-07 |
| Theorem B.6.1 — Parallel transport | 853 | 53047–53084 | Corretto dopo precisazione della regolarità B-02 |
| Definition B.6.2 — Holonomy and irreducibility | 853 | 53086–53092 | Corretta al punto base fissato |
| Proposition B.6.3 — Parallel endomorphisms and holonomy | 853 | 53098–53128 | Enunciato e prova verificati, con la connessione assunta |
| Corollary B.6.4 — Irreducible holonomy | 854 | 53130–53144 | Ipotesi mancante, B-01 |
| Definition B.7.1 — Gauge group | 854 | 53148–53156 | Verificata |
| Proposition B.7.2 — Gauge covariance | 854 | 53158–53180 | Enunciato e prova verificati |

| Passaggi non numerati / equazioni | Pagina | Righe TeX | Esito |
|---|---:|---:|---|
| Introduzione e ipotesi permanenti | 847 | 52605–52615 | B-04 e B-08 |
| Varietà, derivazioni, tangente, cotangente, campi | 847 | 52619–52632 | Definizioni geometriche corrette; scalari B-04 |
| Frame, fibrati duali/tensoriali/End e rinvio al dizionario | 848 | 52658–52670 | Verificati; raccordo esterno B-R01 |
| `U(r)`, `u(r)`, derivata ed esponenziale | 848 | 52682–52690 | Calcolo verificato; natura reale B-04 |
| Forme, prodotto esterno, caratterizzazione di d | 848 | 52694–52713 | Verificati nella convenzione di Lee |
| Orientazione, integrazione, metrica e volume | 848 | 52715–52726 | B-07; costruzione standard identificata |
| Aggiunto graduato, equazione (B.1) | 849 | 52768–52777 | Segno verificato |
| Prodotto L² dopo (B.1) | 849 | 52779–52786 | Dominio B-03 |
| Metrica hermitiana via partizione e frame unitari | 850 | 52828–52831 | Verificato nel caso compatto dichiarato |
| Connessione indotta, equazione (B.2) | 851 | 52940–52949 | Formula e regola di Leibniz verificate |
| Riduzione dell’aggiunto alle superfici | 852 | 53030–53032 | Segno verificato |
| Sezioni lungo cammini e derivata covariante | 852 | 53037–53045 | B-02 e cambio frame B-05 |
| Coniugio dell’olonomia cambiando punto base | 853 | 53094–53096 | Corretto con connessione dichiarata |
| Variazione della curvatura, equazione (B.4), e chiusa | 854 | 53182–53193 | Sviluppo verificato; raccordo a Chapter 83 pertinente |

## Fonti effettivamente confrontate

Consultati i passaggi pertinenti, non l’interezza dei trattati. Le scansioni di Kobayashi–Nomizu e Atiyah–Bott sono state lette sulle immagini delle pagine, senza usare un OCR come autorità. Verificati frontespizio e anno 1963 per Kobayashi–Nomizu; per Lee verificata la seconda edizione del 2013. Le due voci bibliografiche del libro sono corrette. Il secondo controllo aggiunge Atiyah–Bott come riscontro diretto per il formalismo covariante, usando il PDF già presente in Biblio.

| Fonte e localizzazione | Confronto effettuato |
|---|---|
| Lee, *Introduction to Smooth Manifolds*, 2nd ed., pp. 3–5, 12–14, 32–33, 54 | Varietà, atlante liscio massimale, mappe lisce, funzioni reali e derivazioni tangenti |
| Lee, pp. 42–44, Lemmas 2.21–2.22 e Theorem 2.23 | Cutoff e partizioni; B.3.1 è la variante finita normalizzata con somma dei quadrati |
| Lee, p. 186, Lemma 8.25 | Definizione e proprietà elementare della parentesi dei campi |
| Lee, pp. 249–258, Chapter 10 | Definizione e trivializzazioni di fibrato, variante complessa, sezioni e frame; proiezione sul primo fattore a p. 250 |
| Lee, pp. 352, 354–355, 363–366, Theorem 14.24; pp. 377–379, 382–383 | Normalizzazione del prodotto esterno, caratterizzazione della derivata esterna, orientazione e suo caso di dimensione zero |
| Lee, Theorem 16.11 e Corollary 16.13, pp. 411–415 | Stokes e caso senza bordo: confronto della riduzione locale e dell’integrazione per parti |
| Lee, Problems 16-18 e 16-22, pp. 437–439 | Hodge star, quadrato, prodotto integrale e aggiunto scalare; non attribuita alla fonte una prova covariante che il libro sviluppa da sé |
| Lee, Theorems D.1 e D.6, pp. 664 e 672 | Esistenza, unicità e dipendenza liscia per ODE; letto anche il passaggio dal sistema non autonomo a quello autonomo |
| Kobayashi–Nomizu I, II §§1–2, pp. 64–68, Proposition 1.4 e Theorem 2.1 | Cambi locali delle forme di connessione ed esistenza |
| Kobayashi–Nomizu I, I §3, pp. 24–28 e 33–35 | Tensori, alternazione normalizzata e convenzioni di algebra esterna; non identificate senza traduzione con quelle di Lee |
| Kobayashi–Nomizu I, II §§3–4, pp. 68–73 | Trasporto parallelo, concatenazione/inversione e coniugio dell’olonomia |
| Kobayashi–Nomizu I, II §5, pp. 75–78, Theorems 5.2 e 5.4 | Equazione di struttura e Bianchi, distinguendo il formalismo della fonte dai calcoli matriciali del libro |
| Kobayashi–Nomizu I, II §7, pp. 83–85 | Costruzioni locali mediante cammini e trasporto; confronto per la regolarità dell’argomento di B.6.3 |
| Kobayashi–Nomizu I, III §1, pp. 113–117 | Fibrati vettoriali, covariazione, metrica hermitiana lineare nella prima variabile e trasporto compatibile; traduzione esplicita in B-04 |
| Atiyah–Bott, *The Yang–Mills Equations over Riemann Surfaces*, §§3–4, pp. 545–552, in particolare (4.9) | Prodotto integrale, esistenza e struttura affine delle connessioni; formula e prova dell’aggiunto covariante. Le convenzioni di curvatura su fibrati principali non sono state assunte identiche per semplice confronto dei simboli |

Copie consultate: [Lee, PDF](https://julianchaidez.net/materials/reu/lee_smooth_manifolds.pdf); [Kobayashi–Nomizu, volume I, PDF](https://rexresearch1.com/GeometryLibrary/FoundationsDifferentialGeometry1Kobayashi.pdf). Per i dati editoriali di Lee: [pagina dell’autore](https://sites.math.washington.edu/~lee/Books/ISM/) e [DOI dell’edizione](https://doi.org/10.1007/978-1-4419-9982-5).

Non tutte le formule matriciali dell’appendice sono presenti in queste fonti nello stesso identico ordine e linguaggio. Dove il libro offre una deduzione diretta, ho verificato quella deduzione; non l’ho trasformata in una presunta citazione letterale.

Per Atiyah–Bott: PDF locale `Biblio/Atiyah Bott - The Yang-Mills Equations over Riemann Surfaces.pdf`; [DOI dell’articolo](https://doi.org/10.1098/rsta.1983.0017).

### Esito del secondo controllo sulle fonti

Ricontrollati tutti i 18 ambienti numerati e i passaggi non numerati dell’inventario, includendo quelli già giudicati corretti. Il confronto conferma i rilievi B-01–B-08 e B-R01, con le precisazioni sopra. Il rapporto precedente conteneva però un’attribuzione sbagliata della convenzione hermitiana di Kobayashi–Nomizu e un localizzatore impreciso per la proiezione in Lee: entrambi sono corretti in questa versione. Sono stati esplicitati il cambio di convenzione hermitiana, la diversa normalizzazione del prodotto esterno e il riscontro covariante di Atiyah–Bott. Non sono emersi ulteriori errori nelle identità centrali dell’appendice. Questo aggiornamento riguarda soltanto l’audit: il sorgente matematico resta invariato e i rilievi sul libro restano da correggere.

## Dipendenze, struttura e conclusione operativa

Ricercati e letti i richiami a B.4.2, B.4.4, B.4.5, B.5.1, B.7.2, B.3.1 e all’appendice nel suo complesso. I richiami nei confronti commutativi, nei frame e nelle connessioni discrete hanno funzione pertinente. Il capitolo 83 usa già varietà compatte, connesse e orientate: non gli vanno attribuiti automaticamente i difetti di generalità dell’appendice. Il rinvio inverso alla Proposition 83.3.2 è identificabile, ma va mantenuta chiara la distinzione tra il suo contesto compatto e le formulazioni generali di B. Il raccordo concreto errato trovato è B-R01.

Le sette sezioni hanno una progressione sensata: oggetti geometrici, forme e integrazione, connessioni, aggiunto, trasporto e gauge. Non servono un capitolo riassuntivo o sottosezioni aggiunte per simmetria. La densità da correggere è locale: definizioni B-04/B-05 e passaggio di esistenza B-06. Non ho trovato refusi inglesi rilevanti ulteriori rispetto alle formulazioni matematiche segnalate.

La prossima fase è correggere i rilievi, ricontrollare i raccordi indicati e ricompilare. Non occorre riscrivere da zero l’appendice, né cambiare le formule centrali che il controllo ha confermato.
