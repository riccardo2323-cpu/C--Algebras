# Audit completo del capitolo 1

## Versione, copertura e verdetto

**AUDIT COMPLETO CON RILIEVI. Il capitolo non è ancora autosufficiente nel senso richiesto per il corpo principale.**

- Sorgente: commit [`7faa77f0b647f08ac0b292a1a60f59a37e9e10e5`](https://github.com/riccardo2323-cpu/C--Algebras/commit/7faa77f0b647f08ac0b292a1a60f59a37e9e10e5), blob `dab56e2d85cbc559b64be0efaa916e48f1b7db64`.
- Perimetro: capitolo 1 integralmente, righe 109–1666; dieci sezioni, una sottosezione, 82 ambienti numerati, inclusi gli esercizi e tutti i paragrafi intermedi. PDF: pp. 21–48. I numeri indicati sono quelli stampati nel PDF, non quelli della fonte.
- Letti e confrontati Putnam §§1.1–1.10, Pedersen nei passaggi importati, Murphy per i fondamenti spettrali, Rørdam–Larsen–Laustsen per il calcolo funzionale e Marcoux per l'unitizzazione. L'inventario finale copre ogni ambiente; gli esiti locali non eliminano le dipendenze aperte elencate qui.
- La sola modifica al capitolo effettuata in questo turno è l'attribuzione a Putnam e Pedersen nell'introduzione, richiesta dall'autore. Le correzioni matematiche qui proposte **non sono ancora applicate**.
- La compilazione dell'intero libro produce 863 pagine, senza errori, warning LaTeX, riferimenti indefiniti, overfull o underfull. Questo è un controllo tipografico, non la prova della correttezza matematica.

I problemi principali sono una dipendenza circolare nella costruzione dell'unitizzazione, dimostrazioni fondamentali assenti e alcune formule/enunciati realmente errati. Non è giustificato chiamare falso l'intero capitolo: molti argomenti sono corretti, e diverse correzioni pregresse migliorano effettivamente le fonti.

## C1-01 — Unitizzazione e unità approssimate: dipendenza circolare

**PDF:** Theorem 1.8.1, pp. 41–42; Theorem 1.6.14, pp. 34–35; Lemma 1.6.7 e Theorem 1.6.8, pp. 32–33. Etichette `theorem:181`, `Petersen:142`, `Petersen:131`, `Petersen:133`. Sorgente: 763–822, 866–890, 1246–1326, in particolare 1298–1304.

La prova del C*-assioma nella unitizzazione usa un'unità approssimata per dimostrare l'uguaglianza delle norme delle moltiplicazioni a destra e a sinistra. Ma l'esistenza dell'unità approssimata viene provata tramite ordine, inverse di `1+a` e calcolo funzionale nel caso non unitale; questi sono introdotti proprio mediante la unitizzazione ancora da costruire. Non è un semplice rinvio in avanti: le due prove dipendono l'una dall'altra.

**Confronto:** Pedersen costruisce l'unitizzazione in 1.1.3, pp. 1–2, prima del calcolo funzionale e di §1.4. Marcoux, Theorem 9.31 e Observation 9.32, p. 167, usa la rappresentazione per moltiplicazione sinistra senza unità approssimate. Putnam, pp. 36–38, non contiene l'attuale argomento con l'unità approssimata. La circolarità appartiene al raccordo del libro, non a quelle costruzioni.

**Riparazione proposta:** costruire prima l'unitizzazione con un argomento indipendente dalle unità approssimate, verificando internamente il C*-assioma, e solo dopo sviluppare il caso non unitale del calcolo funzionale, l'ordine e le unità approssimate. Conservare la convenzione del libro dell'unitizzazione esterna anche per A unitale: la convenzione di Marcoux non coincide automaticamente con essa. Riordinare senza sostituire la prova circolare non basta.

## C1-02 — Prove fondamentali mancanti

**PDF:** Theorems 1.3.4–1.3.5, p. 23; Corollaries 1.3.7–1.3.8, p. 24; Lemma 1.4.5 e Proposition 1.4.7, p. 27. Sorgente: 237–267, 417–421, 456–461.

1. Compattezza e non-vuotezza dello spettro sono soltanto enunciate. Murphy, Theorems 1.2.3–1.2.5, pp. 7–9, fornisce i passaggi: apertura degli invertibili, limitatezza dello spettro e argomento con risolvente e Liouville. Putnam 1.3.4 omette la prova: questa scelta delle dispense non soddisfa la regola del libro.
2. La formula del raggio spettrale rinvia soltanto a Murphy 1.2.7. La prova della fonte, p. 10, usa funzioni analitiche scalari e uniforme limitatezza. Va riportata e vanno esplicitati i prerequisiti di analisi complessa che utilizza.
3. Contrattività dei *-omomorfismi e unicità della norma non hanno prova. Putnam dimostra entrambi, pp. 13–14, ma nell'argomento per la contrattività tratta direttamente mappe unitali: per la formulazione generale occorre il raccordo alle unitizzazioni, dopo aver risolto C1-01. Non copiare quella prova come se già coprisse il caso non unitale.
4. L'omeomorfismo fra spazio dei caratteri dell'algebra generata e spettro non ha prova. Putnam 1.4.5, pp. 17–18, la dà: continuità e suriettività già note, iniettività sui generatori e compattezza/Hausdorff.
5. La permanenza spettrale della sottoalgebra commutativa non ha prova. Putnam 1.4.7, pp. 19–20, contiene l'argomento necessario. È usata per definire il calcolo funzionale. Richiamare il successivo Theorem 1.5.3 creerebbe un ulteriore circolo, perché quel teorema usa il calcolo funzionale.

Questi sono risultati specialistici centrali: non vanno trasferiti in appendice per evitare le prove.

## C1-03 — Fondamenti e convenzioni non introdotti

**PDF:** Definition 1.1.1, p. 21; §1.2, p. 22; §1.4, pp. 25–28; §1.6, pp. 32–35; §1.7, p. 36; §1.9, p. 44. Sorgente: 123–183, 347–348, 445, 495, 792–821, 906, 930, 960–986, 1454–1462.

- La definizione usa «complex Banach *-algebra» senza definirne gli assiomi. Ripristinare gli assiomi di algebra normata, completezza e involuzione, come in Putnam Definition 1.1.1, p. 7, oppure dare immediatamente la definizione preliminare. Precisare *-omomorfismo, unità e sottoalgebra C* prima del loro uso. Per i risultati sullo spettro va fissata la convenzione `1≠0`.
- Mancano gli esempi fondamentali che introducono le operazioni/norme di `M_n(C)`, `B(H)`, `C(X)` e `C_0(X)`. Putnam li dà in §1.2, pp. 9–10; il libro li usa come già presentati. In particolare, la frase sullo spettro di una funzione in C(X), nella prova di Corollary 1.5.4, non rimanda a un calcolo svolto: occorre mostrare che f−λ è invertibile esattamente quando non si annulla.
- `A_+`, la relazione `x≤y` e le parti `x_+,x_-` entrano nella sezione di positività senza definizioni esplicite adeguate. In Pedersen queste stanno in 1.1.10, 1.3.2 e 1.3.4. Importarle con la convenzione già adottata per la positività, senza ridefinizioni incompatibili.
- Il capitolo usa Stone–Weierstrass e Dini senza enunciato interno; la completezza del quoziente Banach è rinviata a un testo qualunque. Non ho trovato questi enunciati nell'Appendice A corrente. Sono prerequisiti generali appropriati per l'appendice, dove è ammessa la citazione; occorrono formulazioni e rimandi precisi. La completezza del quoziente è già usata nella prova di Lemma 1.4.4, prima di §1.9.
- Le formule dei ranghi uno usano il prodotto scalare lineare nella prima variabile: va dichiarato qui. La convenzione diversa per i prodotti hermitiani dell'Appendice B non è di per sé un errore, purché siano distinte.

Queste omissioni non invalidano automaticamente identità standard; impediscono però di leggere il capitolo come sviluppo autonomo dei propri strumenti.

## C1-04 — Errori verificabili nelle formule e negli enunciati

### a. Algebra di funzioni a gradini

**PDF:** Exercise 1.4.2, p. 29; righe 540–555.

Lo span algebrico delle funzioni indicatrici dyadiche non è una C*-algebra: non è completo. Le approssimazioni a gradini della funzione x convergono uniformemente a x, che non è una combinazione finita di quelle indicatrici. Sostituire «C*-algebra» con «*-algebra» al punto 1; la chiusura del punto 2 è la C*-algebra. Putnam Exercise 1.4.3, p. 22, dice correttamente *-algebra: è un errore di trascrizione del libro.

Al punto 3, Q contiene 0 e il limite sinistro in 0 non è definito sul dominio [0,1]. Chiedere entrambi i limiti per s>0 e solo quello destro in 0. Questa imprecisione è già nella fonte.

### b. Continuità di f

**PDF:** Corollary 1.6.6, p. 32; righe 751–758.

Manca «continuous». Il calcolo funzionale continuo non definisce f(a) per una funzione reale arbitraria. Per A=C([0,1]), a(x)=x e f indicatrice di un sottointervallo, la funzione risultante non appartiene ad A. Anche Putnam Corollary 1.6.6, p. 27, omette l'aggettivo; l'ipotesi va comunque aggiunta.

### c. Formula dell'unità approssimata

**PDF:** Theorem 1.6.14, p. 34, formula per f₁(a); righe 872–878.

Nel primo fattore manca u. La formula corretta è

`[1+(1-u)^(-1)u]^(-1)[(1-u)^(-1)u]=u`.

La formula stampata senza quell'u dà 1/3 per u=1/2, anziché 1/2. Pedersen 1.4.2, p. 16, contiene la formula corretta: trascrizione errata nel libro. La correzione locale non risolve da sola C1-01.

### d. Fattorizzazione nel teorema finito-dimensionale

**PDF:** Theorem 1.7.8, p. 39; riga 1144.

`ap_k a'=(ap_k)(a'p_k)*` è falso: in C, p_k=a=1 e a'=i danno i=−i. Scrivere `(ap_k)((a')*p_k)*`. L'errore è presente anche in Putnam p. 34. La conclusione sullo span dei prodotti bc* resta corretta con questa riparazione.

### e. Unità matriciali nulle

**PDF:** Exercise 1.7.3, p. 41; righe 1231–1239.

Le ipotesi ammettono tutti gli a_i nulli, mentre l'esercizio precedente richiede un sistema non nullo di unità matriciali. Aggiungere che la proiezione comune a_i*a_i sia non nulla. Il caso nullo è ammesso anche dall'enunciato di Putnam Exercise 1.7.3, p. 36; non è una nuova trascrizione sbagliata.

### f. Esempi di ideali non chiusi

**PDF:** inizio §1.9, p. 44; righe 1450–1453.

Gli operatori di rango finito sono un ideale non chiuso solo se H è infinito-dimensionale. Inoltre «X localmente compatto e non compatto» non basta a rendere C_C(X) non chiuso in C_0(X). Controesempio: X=[0,ω₁), con topologia d'ordine. Ogni compatto è limitato da un ordinale numerabile; per f∈C_0(X), i compatti {|f|≥1/n} sono tutti contenuti in un unico segmento compatto, perché il sup di una successione di ordinali numerabili è numerabile. Quindi supp f è compatto e C_C(X)=C_0(X).

Correzione semplice, senza aggiungere questa digressione al libro: usare H infinito-dimensionale e l'esempio specifico X=R. Il paragrafo attuale generalizza indebitamente l'esempio.

## C1-05 — Esponenti nella fattorizzazione e caso finito-dimensionale

**PDF:** Lemma 1.6.15, p. 35; Theorem 1.7.8, pp. 38–39. Righe 892–912, 1076–1165.

Il lemma di fattorizzazione dichiara solo α+β>1, ma usa a^α e a^β per a≥0 eventualmente non invertibile. Per α<0 tali potenze possono non essere definite. Esplicitare α,β>0, sufficienti per l'applicazione successiva, oppure formulare separatamente il caso invertibile e le convenzioni per l'esponente zero. Pedersen 1.4.4, pp. 16–17, ha la stessa ipotesi abbreviata: non è sufficiente conservarla senza una convenzione. Con α,β>0 il passaggio con Dini e la maggiorazione della norma sono corretti.

Nel teorema finito-dimensionale, il passaggio «q⊥ non nullo implica che contiene una proiezione minimale non nulla» applica a un'algebra non dichiarata unitaria un'esistenza fin lì dimostrata solo nel caso unitale (Lemma 1.7.6(3)). Occorre dimostrare l'esistenza per ogni C*-algebra finito-dimensionale non nulla, prima di usarla. Una via, dopo aver costruito correttamente l'unitizzazione, usa un elemento positivo non nullo, lo spettro finito e un polinomio che vale 0 in 0 e 1 in un punto spettrale non nullo; quindi discesa dimensionale nei corner. Non basta dire che l'algebra finito-dimensionale è unitaria: è parte della conclusione da ottenere. Putnam presenta lo stesso salto, pp. 32–34.

Esplicitare inoltre che q è centrale, essendo l'unità di un ideale bilatero, e che una proiezione minimale del suo ideale ortogonale è minimale in A. Sono raccordi brevi, distinti dall'esistenza precedente. La costruzione di π_k è corretta; aggiungere la verifica dell'aggiunto rispetto al prodotto scalare definito e della positività di quel prodotto. Il caso A=0 va escluso dall'enunciato con K positivo oppure ammesso mediante somma vuota.

## C1-06 — Completamenti brevi, distinti dalle lacune strutturali

**PDF:** Corollaries 1.4.9, 1.4.11–1.4.12, p. 28; Lemmas 1.7.3 e 1.7.5, pp. 36–37; Corollary 1.8.3, p. 43; Theorem 1.10.4, p. 48.

- Il primo corollario sul calcolo funzionale è in gran parte la conclusione della definizione tramite Gelfand: bastano il raccordo esplicito e le proprietà del generatore. Non richiede una nuova teoria.
- I corollari «autoaggiunto se e solo se spettro reale» e «naturalità» non hanno prova. Putnam pp. 20–21 le contiene: coniugazione della funzione coordinata e approssimazione polinomiale, rispettivamente.
- I sei calcoli del lemma sui ranghi uno e la verifica dell'ordine sulle proiezioni sono omessi; nella fonte sono lasciati al lettore. Per la richiesta attuale del corpo principale vanno scritti, ma sono completamenti elementari, non risultati dubbi.
- Il corollario non unitale di Gelfand segue dal teorema precedente e dall'estensione per zero nel punto rimosso; esplicitare anche l'equivalenza compattezza/unità. Le prove chiamate «Sketch» in Theorems 1.8.2 e 1.8.4 contengono già il nucleo dell'argomento: completare i raccordi, non classificarle arbitrariamente come prove assenti.
- In Theorem 1.10.4 «We omit the remaining computation» si chiude con `τ(p)=n⁻¹ Σ_i〈pξ_i,ξ_i〉=k/n`. Precisare n≥1 anche in Theorem 1.10.3. L'omissione è ereditata da Putnam p. 46.
- Per la somma c₀ di Example 1.2.1 esplicitare che è chiusa nel prodotto con norma sup, quindi completa; nel quoziente di Theorem 1.9.2 esplicitare anche l'altra disuguaglianza del C*-assioma. Non sono controesempi agli enunciati.

Gli esercizi non sono trattati come teoremi privi di prova: ne sono stati controllati gli enunciati. Un esercizio usato nella catena dimostrativa del corpo principale richiede invece una soluzione interna o un lemma provato.

## C1-07 — Riferimenti, trascrizioni e provenienza

- **Exercise 1.3.2, p. 24, righe 307–310:** il primo passaggio della formula per la norma è ripetuto identico; la notazione del sup va resa come sup di un insieme. Il calcolo sostanziale è corretto e dà `(t+sqrt(t²+4))/2` per t≥0. Anche la soluzione di Exercise 1.3.1 è corretta, leggendo N≥M nella stima della coda.
- **Inizio §1.8, p. 41, riga 1245:** «Paragraph A.1.2» di Rørdam–Larsen–Laustsen è un localizzatore errato. La costruzione richiamata è **Paragraph 1.1.6, Adjoining a unit, pp. 4–5**, verificato sul PDF; contiene le mappe scalari, la successione scissa e la funtorialità, ma rinvia a Murphy per la costruzione della norma.
- **Theorem 1.6.8, p. 33, riga 816:** il rinvio letterale «(A.1, Appendix)» è residuo di Pedersen e non identifica il risultato necessario nella nostra Appendice A. Il risultato sugli spettri di ab e ba è Lemma 1.6.4: usare l'etichetta interna.
- **Lemma 1.5.1, p. 30:** la naturalità deve rinviare a Corollary 1.4.12, non alla sola esistenza del calcolo funzionale in Corollary 1.4.9. Analogamente i rinvii al calcolo unitalizzato in §1.6 vanno fatti al risultato non unitale effettivamente provato, dopo C1-01.
- **Exercise 1.4.3, p. 29, riga 563:** ripristinare `|1-x|/2`. La disuguaglianza attuale non è falsa, ma perde il controllo voluto per x>1. Putnam Exercise 1.4.4, p. 22, contiene il valore assoluto.
- **Exercise 1.9.3, p. 46:** il suggerimento rimanda a un teorema di isometria formulato per mappe unitali. Esplicitare l'estensione alle unitizzazioni per l'iniettiva A/kerρ→B. La conclusione è vera.
- **§1.8 e Exercise 1.8.2:** mantenere `\mathcal M` per lo spazio dei caratteri, anche dove compare `M`. L'amplificazione matriciale della mappa scalare è algebricamente corretta, ma non anticipare proprietà C* di M_n(A) non ancora costruite.
- **Lemma 1.4.2:** «ideals do not contain invertible elements» vale per ideali propri. Specificare che kerφ è proprio e che φ(1)=1 per φ non nullo; correggere le parentesi nella verifica dell'involuzione.

La fonte principale è Putnam, non una raccolta indifferenziata di riferimenti. L'attribuzione è ora presente nell'introduzione. Pedersen fornisce gli innesti su ordine, unità approssimate, fattorizzazione e sottalgebre ereditarie; Rørdam–Larsen–Laustsen fornisce il lemma di continuità del calcolo funzionale. Queste provenienze vanno mantenute riconoscibili anche nella futura revisione.

## Controlli positivi e correzioni da conservare

- La prova del raggio spettrale per un autoaggiunto usa correttamente le potenze dyadiche, una volta disponibile Theorem 1.3.5.
- La prova di Gelfand è corretta sotto i prerequisiti identificati. Banach–Alaoglu è disponibile nell'Appendice A; il problema non è quello.
- Il lemma di continuità del calcolo funzionale segue effettivamente Rørdam–Larsen–Laustsen 1.2.5; la successiva continuità per normali si ottiene con polinomi in z e z̄ su un compatto comune.
- Nella prova di Theorem 1.6.5 il fattore 2 davanti a f(a)² è corretto: non ripristinare il coefficiente errato che si legge nelle note di Putnam.
- Le prove dell'inversione dell'ordine e della monotonia di f_α sono corrette; non reintrodurre una disuguaglianza stretta nel punto zero.
- Nella fattorizzazione il fattore y ora compare correttamente nella successione. Resta da precisare solo l'ipotesi sugli esponenti, oltre alle dipendenze.
- Theorem 1.8.4 usa correttamente polinomi privati del termine costante. La correzione già presente è necessaria.
- Lemma 1.9.1 usa correttamente una soglia quadratica in ε per il controllo in norma; non tornare al valore insufficiente della fonte.
- La formula per gli elementi del centro in Theorem 1.7.9 e i calcoli della traccia sono coerenti con il prodotto scalare lineare nella prima variabile; non copiare il relativo asterisco errato di Putnam.

## Struttura

Le dieci sezioni hanno un contenuto pertinente. La sottosezione isolata sul caso commutativo non unitale non costituisce di per sé un errore. La priorità strutturale è risolvere la sequenza logica unitizzazione/calcolo funzionale/ordine, non aggiungere sottosezioni per simmetria. La sezione di esempi è troppo ridotta rispetto agli oggetti usati subito dopo: recuperare gli esempi fondativi dalla fonte ha una funzione matematica precisa.

## Fonti controllate

| Fonte | Passaggi letti e uso nel controllo |
|---|---|
| I. F. Putnam, *Lecture Notes on C*-Algebras*, 3 gennaio 2019, PDF locale `Biblio/C_-algebras.pdf` | §§1.1–1.10, pp. 7–46 integralmente; confronto di definizioni, enunciati, prove, esercizi e passaggi omessi. Immagini controllate per le formule e le trascrizioni contestate. |
| G. K. Pedersen, *C*-Algebras and Their Automorphism Groups*, edizione estesa 2018 disponibile localmente | §§1.1.1–1.1.10, 1.3.1–1.3.7, 1.4.1–1.4.5, 1.5.1; pp. 1–4, 8–10, 15–17, 20. La numerazione qui usata corrisponde ai passaggi classici citati dal libro; non si attribuiscono al 1979 le aggiunte editoriali del 2018. |
| G. J. Murphy, *C*-Algebras and Operator Theory*, 1990 | §§1.2.1–1.2.7, pp. 7–10, lette sulle immagini: risultati spettrali e loro dipendenze. |
| M. Rørdam, F. Larsen, N. J. Laustsen, *An Introduction to K-Theory for C*-Algebras*, 2000 | §§1.1–1.2, in particolare 1.1.6, pp. 4–5, e 1.2.4–1.2.5, pp. 8–9; unitizzazione, mappe e prova del lemma di continuità controllati sulle immagini. |
| L. W. Marcoux, *An introduction to Banach algebras and operator algebras*, 2021 | Theorem 9.31 e Observation 9.32, p. 167; confronto della costruzione dell'unitizzazione. PDF pubblico scaricato in Biblio, già citato nel libro. |

Non manca una fonte per documentare i rilievi. «Audit completo» indica che il perimetro è stato letto e controllato integralmente; non significa che le correzioni proposte siano già inserite o che il capitolo sia privo di errori.

## Inventario di tutte le unità

Le pagine sono localizzatori nel PDF del libro. «Locale OK» significa che non è emerso un ulteriore errore nell'argomento, **subordinatamente alle dipendenze C1-01–C1-03**. Gli ambienti con lo stesso numero ma tipo diverso sono distinti: gli esercizi hanno un contatore proprio.

| Unità PDF | Pagina | Riga | Esito |
|---|---:|---:|---|
| Definition 1.1.1 | 21 | 123 | C1-03: assiomi e convenzioni |
| Proposition 1.1.2 | 21 | 127 | Locale OK |
| Definition 1.1.3 | 21 | 135 | Locale OK |
| Example 1.2.1 | 22 | 154 | C1-06: completezza da esplicitare |
| Example 1.2.2 | 22 | 172 | Locale OK |
| Lemma 1.3.1 | 22 | 185 | Locale OK |
| Definition 1.3.2 | 23 | 209 | Locale OK |
| Remark 1.3.3 | 23 | 220 | Locale OK |
| Theorem 1.3.4 | 23 | 237 | C1-02: prova assente |
| Theorem 1.3.5 | 23 | 240 | C1-02: solo rinvio a Murphy |
| Theorem 1.3.6 | 23 | 248 | Locale OK |
| Corollary 1.3.7 | 24 | 259 | C1-02: prova generale assente |
| Corollary 1.3.8 | 24 | 264 | C1-02: prova assente |
| Exercise 1.3.1 | 24 | 268 | Enunciato e soluzione verificati |
| Exercise 1.3.2 | 24 | 281 | Soluzione corretta; refuso C1-07 |
| Definition 1.4.1 | 25 | 347 | Locale OK |
| Lemma 1.4.2 | 25 | 350 | C1-07: ideale proprio e parentesi |
| Lemma 1.4.3 | 26 | 381 | Locale OK |
| Lemma 1.4.4 | 26 | 396 | C1-03: quoziente Banach |
| Lemma 1.4.5 | 27 | 417 | C1-02: prova assente |
| Theorem 1.4.6 | 27 | 422 | Locale OK; Stone–Weierstrass C1-03 |
| Proposition 1.4.7 | 27 | 456 | C1-02: prova assente |
| Definition 1.4.8 | 27 | 464 | Locale OK |
| Corollary 1.4.9 | 28 | 473 | C1-06: raccordo breve |
| Lemma 1.4.10 | 28 | 484 | Locale OK |
| Corollary 1.4.11 | 28 | 502 | C1-06: prova assente |
| Corollary 1.4.12 | 28 | 506 | C1-06: prova assente |
| Corollary 1.4.13 | 28 | 516 | Locale OK; caso non unitale C1-01 |
| Exercise 1.4.1 | 29 | 529 | Enunciato verificato |
| Exercise 1.4.2 | 29 | 540 | C1-04a: enunciato falso e bordo 0 |
| Exercise 1.4.3 | 29 | 557 | C1-07: valore assoluto |
| Lemma 1.5.1 | 30 | 579 | Locale OK; rimando C1-07 |
| Theorem 1.5.2 | 30 | 595 | Locale OK |
| Theorem 1.5.3 | 30 | 608 | Locale OK |
| Corollary 1.5.4 | 30 | 623 | Locale OK; spettro in C(X), C1-03 |
| Exercise 1.5.1 | 30 | 637 | Enunciato verificato |
| Lemma 1.6.1 | 31 | 649 | Locale OK |
| Lemma 1.6.2 | 31 | 674 | Locale OK |
| Proposition 1.6.3 | 31 | 695 | Locale OK |
| Lemma 1.6.4 | 32 | 710 | Locale OK |
| Theorem 1.6.5 | 32 | 728 | Locale OK |
| Corollary 1.6.6 | 32 | 751 | C1-04b: continuità mancante |
| Lemma 1.6.7 | 32 | 763 | Locale OK; unitizzazione C1-01 |
| Theorem 1.6.8 | 33 | 792 | C1-03 e C1-07: definizioni e rinvio |
| Proposition 1.6.9 | 33 | 823 | Locale OK |
| Proposition 1.6.10 | 34 | 831 | Locale OK |
| Definition 1.6.11 | 34 | 840 | Locale OK |
| Proposition 1.6.12 | 34 | 846 | Locale OK |
| Definition 1.6.13 | 34 | 860 | Locale OK |
| Theorem 1.6.14 | 34 | 866 | C1-01 e C1-04c |
| Lemma 1.6.15 | 35 | 892 | C1-05: esponenti |
| Proposition 1.6.16 | 35 | 914 | Locale OK; Dini C1-03 |
| Exercise 1.6.1 | 35 | 934 | Enunciato verificato |
| Theorem 1.7.1 | 36 | 952 | Dimostrato tramite 1.7.8: C1-05 |
| Definition 1.7.2 | 36 | 960 | C1-03: linearità del prodotto scalare |
| Lemma 1.7.3 | 36 | 967 | C1-06: calcoli omessi |
| Lemma 1.7.4 | 36 | 988 | Locale OK |
| Lemma 1.7.5 | 37 | 1011 | C1-06: verifica omessa |
| Lemma 1.7.6 | 37 | 1016 | Locale OK |
| Lemma 1.7.7 | 38 | 1057 | Locale OK |
| Theorem 1.7.8 | 38 | 1076 | C1-04d e C1-05 |
| Theorem 1.7.9 | 40 | 1167 | Locale OK |
| Exercise 1.7.1 | 40 | 1207 | Enunciato verificato |
| Exercise 1.7.2 | 40 | 1215 | Enunciato verificato |
| Exercise 1.7.3 | 41 | 1231 | C1-04e: caso nullo |
| Theorem 1.8.1 | 41 | 1246 | C1-01: circolarità |
| Theorem 1.8.2 | 43 | 1387 | C1-06: raccordi brevi |
| Corollary 1.8.3 | 43 | 1401 | C1-06: prova breve mancante |
| Theorem 1.8.4 | 43 | 1406 | C1-06: completare raccordi dello sketch |
| Exercise 1.8.1 | 44 | 1435 | Enunciato verificato |
| Exercise 1.8.2 | 44 | 1440 | C1-07: notazione caratteri |
| Lemma 1.9.1 | 44 | 1468 | Locale OK |
| Theorem 1.9.2 | 45 | 1495 | C1-06: esplicitare seconda disuguaglianza |
| Definition 1.9.3 | 46 | 1532 | Locale OK |
| Exercise 1.9.1 | 46 | 1541 | Enunciato verificato |
| Exercise 1.9.2 | 46 | 1553 | Enunciato verificato |
| Exercise 1.9.3 | 46 | 1565 | C1-07: suggerimento non unitale |
| Definition 1.10.1 | 46 | 1576 | Locale OK |
| Example 1.10.2 | 47 | 1588 | Locale OK |
| Theorem 1.10.3 | 47 | 1592 | Locale OK; n≥1 esplicito C1-06 |
| Theorem 1.10.4 | 48 | 1653 | C1-06: calcolo finale omesso |
| Exercise 1.10.1 | 48 | 1661 | Enunciato verificato |

**Testo fuori dagli ambienti:** controllati la premessa e l’attribuzione (pp. 21–22), le definizioni di spettro/raggio e invertibilità (pp. 22–25), la costruzione del calcolo funzionale (pp. 27–28), la definizione di positività e l’ordine (pp. 31–35), la costruzione dei corner e delle rappresentazioni finite (pp. 36–40), le mappe scalari e la funtorialità dell’unitizzazione (pp. 42–43), gli ideali e la norma quoziente (pp. 44–46), la normalizzazione delle tracce (pp. 46–48). I rilievi pertinenti sono C1-01–C1-07; non restano sezioni del capitolo da leggere.
