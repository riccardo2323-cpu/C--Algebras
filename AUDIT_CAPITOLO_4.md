# Audit del capitolo 4 — Crossed Products

## Versione, perimetro e verdetto

**Stato: CORREZIONI COMPLETATE E RICONTROLLATE. C4-01–C4-18 chiusi nella versione indicata.**

- Sorgente corretto: [50dac9c16983ca1b4f2b817e8301c06bc4a6986f](https://github.com/riccardo2323-cpu/C--Algebras/commit/50dac9c16983ca1b4f2b817e8301c06bc4a6986f).
- Blob di `C_-algebras.tex`: `22fe1f5f9d1643682c63a1fd579f115344b91851`.
- Capitolo alle righe **5602–7480**; otto sezioni, **42 unità numerate e 27 ambienti di dimostrazione**, oltre alle verifiche nella prosa.
- Compilazione locale del medesimo sorgente: **891 pagine**. Capitolo 4: pagine stampate **107–134**; I numeri coincidono con quelli del visualizzatore.
- Prerequisiti generali aggiunti in **Appendice A.10, pp. 872–873**. Nessuna sottosezione introdotta.
- Ricontrollati enunciati, prove, formule intermedie, esempi, convenzioni, riferimenti e raccordi successivi. La verifica matematica è distinta dalla compilazione e non è una certificazione formale automatizzata.
- Il [rapporto iniziale](https://github.com/riccardo2323-cpu/C--Algebras/blob/ce84c47/AUDIT_CAPITOLO_4.md), relativo al sorgente `44b0a1c`, resta nella cronologia. I suoi vecchi numeri non devono essere usati come locatori della versione corrente.

Non rimane aperto uno dei rilievi C4-01–C4-18. Le formulazioni corrette conservano la teoria standard delle fonti. Dove l'argomento della fonte richiedeva una correzione matematica, il testo ne identifica il motivo: non si attribuiscono a Pedersen le nuove giustificazioni come se fossero una trascrizione letterale.

## Fonti confrontate e convenzioni

- **P:** G. K. Pedersen, *C*-Algebras and Their Automorphism Groups*, seconda edizione, rivista da S. Eilers e D. Olesen, 2018. §§7.6.1–7.6.10, pp. 324–331; §§7.7.1–7.7.8, pp. 332–336; §§7.7.11–7.7.12, pp. 337–339; §§7.8.1–7.8.3, pp. 341–343; §§7.9.1–7.9.3, pp. 349–351. Controllate sulle pagine del PDF anche le affermazioni controverse di 7.6.6 e 7.7.5. Chiave bibliografica corretta: `Pedersen2018`.
- **W:** D. P. Williams, *Crossed Products of C*-Algebras*, **draft 3.1, 6 settembre 2006**, [PDF ufficiale](https://math.dartmouth.edu/~dana/cpcsa/draft3.1.pdf), in Biblio. Lemma 2.27 e Remark 2.28, p. 52; Lemma 2.31, pp. 52–53; Propositions 2.34 e 2.40, pp. 54–59; Lemmas 3.17–3.18 e Proposition 3.19, pp. 92–94; §7.1, pp. 190–197; Lemma 7.8 e Theorem 7.13, pp. 197–201. Appendix B, Proposition B.34, p. 343, e Lemma B.40/Theorem B.41, p. 346. Il capitolo cita `WilliamsDraft2006`; l'edizione 2007 resta una voce distinta, senza attribuirle l'URL del draft.
- **D:** K. R. Davidson, *C*-Algebras by Example*, 1996, VIII.1, pp. 216–219; VIII.3, p. 225. Costruzione discreta, rappresentazioni covarianti, rotazione e misura invariante.
- **F:** G. B. Folland, *A Course in Abstract Harmonic Analysis*, prima edizione, 1995, §4.2, pp. 98–100, Theorem 4.25; §4.3, pp. 101–103, Theorems 4.31–4.32. Misura duale, Plancherel, Pontryagin e inversione.

I PDF sono nella biblioteca locale. L'ordine algebra–gruppo del libro traduce quello gruppo–algebra di P. I prodotti interni sono lineari nella prima variabile; i fattori modulari non sono cambiati per adattare la notazione. Il segno della rotazione è raccordato al capitolo 5 tramite l'aggiunto del generatore del gruppo.

## Risoluzione dei rilievi

I numeri e le pagine seguenti sono quelli del **PDF corretto**. Le etichette LaTeX e l'inventario finale consentono di ritrovare i punti anche dopo modifiche precedenti al capitolo.

### C4-01 — Non degenerazione

**Definition 4.2.1, p. 108; Proposition 4.4.4, pp. 114–115;** `Petersen:764`.

La biezione è ora fra coppie covarianti non degeneri e rappresentazioni non degeneri della Banach *-algebra. Continuità forte e non degenerazione sono esplicite. Per il supremo universale si spiega perché una coppia degenere si restringe al sottospazio essenziale senza cambiare le norme. Il caso π=0 non contraddice più l'enunciato. Confronto: W 2.31 e 2.40.

### C4-02 — Caso discreto unitalizzato correttamente

**Propositions 4.3.1–4.3.2, p. 109.**

La copia dei generatori unitari nell'algebra discreta richiede esplicitamente A unitaria (e non nulla nella proposizione che li identifica). Il caso non unitario generale viene trattato nei moltiplicatori in §4.4, senza introdurre implicitamente un elemento 1 in A. Confronto: D VIII.1.

### C4-03 — Fondazione analitica e moltiplicatori

**§4.4, pp. 111–114; Lemmas 4.4.1–4.4.2;** `lem:CrossedMultiplierExtension`, `Petersen:763`.

Sono espansi convoluzione, supporto, continuità, associatività, involuzione, stime L1 e densità dei tensori con supporto compatto comune. Gli integrali di Bochner sono distinti dagli integrali di operatori definiti sui vettori. Il nuovo Lemma 4.4.1 prova le estensioni ai moltiplicatori e da un ideale; l'estensione delle automorfie è trattata nella topologia stretta. I centralizzatori sono limitati anche per misure finite generali. Prerequisiti generali: Theorem A.10.2. Confronto: P 7.6.1–7.6.3; W §2.3 e Appendix B.

### C4-04 — Ricostruzione della coppia covariante

**Lemma 4.4.3 e Proposition 4.4.4, pp. 114–115;** `lem:CrossedApproximateIdentity`, `Petersen:764`.

L'approssimante identità usa l'indice prodotto e controlla entrambi i lati della convoluzione ritorta. La prova dà i limiti sulla famiglia densa, la loro estensione limitata, gli aggiunti, moltiplicazione, covarianza, continuità forte e non degenerazione. Ricontrollata direttamente l'identità fra il centralizzatore di traslazione e il suo aggiunto. La stima della forma integrata usa ≤, non l'uguaglianza falsa per π non fedele. Confronto: P 7.6.4; W 2.27–2.40.

### C4-05 — Somma universale ed esattezza

**Definition 4.4.5, p. 115; Proposition 4.4.8, p. 117;** `prop:exactness-full-crossed-products`.

La somma universale è indicizzata da un insieme di rappresentazioni cicliche, con limite di cardinalità e decomposizione in sottospazi ciclici espliciti. La prova dell'esattezza usa il lemma interno di estensione delle rappresentazioni di ideali, ne verifica la covarianza, prova la suriettività mediante tensori compatti e identifica il nucleo mediante l'annullamento dell'ideale. Confronto: W 3.17–3.19.

### C4-06 — Inclusione falsa nel teorema universale

**Theorem 4.4.6 e Remark 4.4.7, p. 116;** `Petersen:766`.

L'inclusione nell'algebra generata dai soli unitari puntuali è sostituita dal corretto span chiuso di π(a)u(f), con f a supporto compatto. Sono provate l'inclusione nei moltiplicatori, l'iniettività di π e la fattorizzazione universale. Il remark spiega il difetto della formulazione di P 7.6.6 con l'esempio A=ℂ, G=𝕋: c0(ℤ) non è contenuta nell'algebra delle successioni quasi periodiche generata dagli unitari puntuali. Confronto indipendente: W 2.34 e 2.40.

### C4-07 — Funzionali sui moltiplicatori e GNS

**Lemma 4.4.9 e Proposition 4.4.10, pp. 118–121;** `lem:CrossedFunctionalExtension`, `Petersen:768`.

Il lemma prova l'estensione canonica e la formula mediante approssimanti identità. La proposizione contiene il GNS per L1(G,A): positività sui quadrati, Cauchy–Schwarz, invarianza dello spazio nullo, limitatezza della moltiplicazione a sinistra tramite la serie binomiale e vettore ciclico ottenuto dall'approssimante identità. Il passaggio da somme a integrali usa partizioni finite e pesi di Haar. Non si applica direttamente il solo GNS per C*-algebre. Confronto: P 7.6.7–7.6.8 e costruzione interna del capitolo 3.

### C4-08 — Topologia degli stati

**Proposition 4.4.12, p. 120;** `Petersen:7610`.

La prova passa ai coefficienti scalari di y* u(t)y, controlla separatamente masse positive e massa limite nulla, poi polarizza. L'elemento 1 viene preso in M(A⋊G), usando A+ℂ1; non si identifica erroneamente l'unitizzazione esterna con una sottoalgebra dei moltiplicatori quando A è già unitaria. Il verso inverso usa tensori compatti densi e norme degli stati uguali a uno. Confronto: P 7.6.10.

### C4-09 — Ciclicità della rappresentazione regolare

**Lemma 4.5.2, p. 121;** `Petersen:772`.

La prova usa l'invarianza del sottospazio ciclico sotto i moltiplicatori e un'approssimazione uniforme locale di campi vettoriali continui, ricomposta con una partizione finita. Evita il passaggio non giustificato da quasi ovunque a ovunque e non richiede una scelta simultanea di insiemi nulli. La densità in L2 viene da A.10.2. Confronto: P 7.7.2.

### C4-10 — Stati regolari e coefficienti

**Proposition 4.5.3 e Definition 4.5.4, pp. 122–123;** `Petersen:773`, `Petersen:774`.

Ricostruiti il vettore ξ_z, il suo prodotto interno e l'identità di intreccio; la normalizzazione è esplicita. L'approssimazione degli stati vettoriali è in norma dei funzionali. Corretto il fattore α nella formula dei coefficienti, precisati A_+ e A_+^1 e richiamato il teorema interno sul preduale. Confronto: P 7.7.3–7.7.4.

### C4-11 — Densità degli stati vettoriali

**Theorem 4.5.5, p. 123;** `Petersen:775`.

La prova usa l'inviluppo convesso degli stati vettoriali di π e l'amplificazione π⊗I su ℓ2. Hahn–Banach prova la densità debole-* dell'inviluppo convesso; i suoi elementi diventano stati vettoriali dell'amplificazione. Si normalizzano i coefficienti approssimanti e si dimostrano entrambe le inclusioni dei nuclei. Il testo segnala perché la sola densità degli stati vettoriali di π sarebbe falsa, già per M2. L'architettura a coefficienti di P 7.7.5 è conservata con questa correzione; confronto W 7.8.

### C4-12 — Coefficienti a supporto compatto

**Lemma 4.5.6, pp. 123–124;** `Petersen:776`.

Il campo vettoriale è scritto esplicitamente come P U_t*ξ, quindi è fortemente continuo e Bochner misurabile anche senza separabilità. Il passaggio al preduale usa convergenza in norma dei funzionali; la positività dell'estensione normale usa Kaplansky positivo, non una falsa densità in norma. Confronto: P 7.7.6.

### C4-13 — Amenabilità e separabilità

**Theorem 4.5.7 e Corollary 4.5.8, p. 125;** `Petersen:777`.

Sono esplicite le masse uno dei coefficienti approssimanti e la conclusione sul nucleo del quoziente pieno–ridotto. La realizzazione su Hilbert separabile richiede separatamente G a base numerabile e H separabile; è aggiunta la giustificazione della separabilità di L2(G,H). Confronto: P 7.7.7–7.7.8; W 7.13.

### C4-14 — Tensori compatti e stabilizzazione

**Definition 4.5.9, Proposition 4.5.10 e Theorem 4.5.11, pp. 125–128;** `def:CrossedCompactTensor`, `Petersen:7711`, `Petersen:7712`.

Il prodotto A⊗K è definito mediante rappresentazioni fedeli e giustificato per angoli finito-dimensionali. Continuità dell'azione sui compatti provata con operatori di rango uno; eliminato il lemma nascosto in nota. Nella stabilizzazione sono espliciti norma e inversa dell'unitario, trasformazione delle funzioni speciali, densità con supporto compatto comune e continuità dell'azione risultante. Non si richiama implicitamente una teoria generale dei prodotti tensoriali. Confronto: P 7.7.11–7.7.12; W 7.1.

### C4-15 — Fourier e doppia dualità

**§4.7, pp. 130–133; Lemma 4.7.1; Theorem A.10.4, p. 873;** `Petersen:792`, `thm:AppendixPontryaginPlancherel`.

La misura duale e il senso L2 dell'inversione sono dichiarati. Gli intrecci sono calcolati prima sui tensori integrabili, poi estesi per unitarietà. Sono giustificate densità e fedeltà necessarie per passare alle norme complete dei prodotti incrociati. Pontryagin e Plancherel sono enunciati come prerequisiti generali nell'appendice, secondo la regola del libro. Confronto: F 4.25, 4.31–4.32; P 7.9.1–7.9.2; W Lemmas 7.2–7.3.

### C4-16 — Stabilità e ipotesi su G

**Theorem 4.7.2, p. 133;** `theorem:Takai`, `Petersen:793`.

La formula generale di Takai resta senza ipotesi superflue. L'isomorfismo stabile con A è affermato per G a base numerabile. La stabilità del doppio prodotto per G infinito è giustificata dall'infinità della dimensione di L2(G); il caso finito è esplicitato come M_|G|(A). Definite anche stabilità e isomorfismo stabile. Non si identifica K(L2(G)) con K(ℓ2) nel caso non separabile. Confronto: P 7.9.3 e W 7.1–7.3.

### C4-17 — Formule locali e riferimenti

**Proposition 4.6.2, p. 129; Lemma 4.7.1, pp. 130–132;** `Petersen:783`, `Petersen:792`.

Ripristinato il vettore mancante nell'intertwining della dual action; distinti il centralizzatore e la funzione integrata. Corretti gli argomenti delle azioni nelle formule del doppio prodotto. Il richiamo `Petersen:791` è associato alla formula Fourier numerata; controllati i tipi dei rinvii e i riferimenti successivi. La sola conseguenza tipografica nel capitolo 5 è «Proposition» al posto di «Corollary» per l'etichetta conservata `corollary:344`.

### C4-18 — Struttura, fonti e inglese

**Intero capitolo, pp. 107–134.**

Eliminata la falsa dichiarazione di limitarsi al caso discreto. L'esercizio già svolto è un esempio; il lemma in nota è assorbito nella dimostrazione principale. La sezione sulla rotazione contiene una sola Proposition 4.8.1, invece di duplicare identità e spiegazioni; segue ora Exercise 4.8.1 sulle potenze centrali nel caso razionale. Uniformati operatori, prodotti interni e «non-degenerate». Le citazioni distinguono l'edizione Pedersen consultata e il draft Williams dalla successiva edizione a stampa. Le dimostrazioni mantenute non sono sostituite da rinvii esterni.

## Ricontrollo successivo e impaginazione

Il controllo successivo ha richiesto ulteriori precisazioni rispetto a
`049b7eb`: la continuità della convoluzione è provata uniformemente sul
compatto di integrazione; la non degenerazione della rappresentazione
regolare usa campi vettoriali densi e una stima in norma, senza convergenza
dominata per reti. Theorem 4.5.7 costruisce esplicitamente coefficienti
positivi definiti a supporto compatto e massa uno mediante Propositions
3.8.7 e 3.7.4. Corollary 4.5.8 usa un anello numerabile di insiemi di misura
finita, coefficienti razionali complessi e somme finite di tensori.

Aggiunti Exercises 4.5.1 e 4.8.1; eliminati il termine inutilizzato
«a-system», una nota ridondante e le formule editoriali «checked against».
Le dimostrazioni complete già presenti sono conservate.

Controllate visivamente le pagine dei primi quattro capitoli. Inserite
riserve locali di spazio per titoli, definizioni ed enunciati brevi;
rese indivisibili due brevi catene di uguaglianze. La definizione della
mappa Phi resta intera a p. 132, Takai con la prova a p. 133 e la sezione
4.8 a p. 134. Non sono cambiati caratteri, margini o struttura delle sezioni.
Il capitolo 5 continua a iniziare a p. 135. Compilazione completa di
891 pagine senza warning LaTeX, riferimenti irrisolti, overfull o underfull.

## Inventario completo della versione corretta

Le righe si riferiscono al commit indicato in testa; le pagine sono quelle di inizio dell'unità. Per le unità senza etichetta, usare numero PDF e sezione, non soltanto la riga.

| Unità PDF | Pagina | Riga | Contenuto / etichetta |
|---|---:|---:|---|
| Definition 4.1.1 | 107 | 5625 | Sistema dinamico |
| Example 4.1.2 | 107 | 5632 | Omeomorfismo e azione su C(X) |
| Example 4.1.3 | 107 | 5641 | Rotazione del cerchio |
| Example 4.1.4 | 107 | 5652 | Orbite della rotazione |
| Definition 4.2.1 | 108 | 5696 | Rappresentazione covariante |
| Lemma 4.2.2 | 108 | 5707 | Rappresentazione regolare discreta |
| Example 4.2.3 | 108 | 5726 | Misura invariante |
| Proposition 4.3.1 | 109 | 5779 | Copie di A e G |
| Proposition 4.3.2 | 109 | 5806 | Covarianza discreta |
| Lemma 4.3.3 | 110 | 5826 | Corrispondenza discreta |
| Definition 4.3.4 | 110 | 5894 | Norma universale discreta |
| Definition 4.3.5 | 111 | 5926 | Prodotto incrociato discreto |
| Lemma 4.4.1 | 112 | 5991 | `lem:CrossedMultiplierExtension` |
| Lemma 4.4.2 | 113 | 6067 | `Petersen:763` |
| Lemma 4.4.3 | 114 | 6099 | `lem:CrossedApproximateIdentity` |
| Proposition 4.4.4 | 114 | 6140 | `Petersen:764` |
| Definition 4.4.5 | 115 | 6218 | Somma universale |
| Theorem 4.4.6 | 116 | 6245 | `Petersen:766` |
| Remark 4.4.7 | 116 | 6314 | Controesempio agli unitari puntuali |
| Proposition 4.4.8 | 117 | 6333 | `prop:exactness-full-crossed-products` |
| Lemma 4.4.9 | 118 | 6438 | `lem:CrossedFunctionalExtension` |
| Proposition 4.4.10 | 118 | 6506 | `Petersen:768` |
| Corollary 4.4.11 | 120 | 6592 | `Petersen:769` |
| Proposition 4.4.12 | 120 | 6607 | `Petersen:7610` |
| Definition 4.5.1 | 121 | 6663 | `Petersen:771` |
| Lemma 4.5.2 | 121 | 6679 | `Petersen:772` |
| Proposition 4.5.3 | 122 | 6717 | `Petersen:773` |
| Definition 4.5.4 | 122 | 6765 | `Petersen:774` |
| Theorem 4.5.5 | 123 | 6798 | `Petersen:775` |
| Lemma 4.5.6 | 124 | 6865 | `Petersen:776` |
| Theorem 4.5.7 | 125 | 6920 | `Petersen:777` |
| Corollary 4.5.8 | 125 | 6948 | Fedeltà e separabilità |
| Definition 4.5.9 | 125 | 6972 | `def:CrossedCompactTensor` |
| Proposition 4.5.10 | 126 | 7000 | `Petersen:7711` |
| Theorem 4.5.11 | 126 | 7041 | `Petersen:7712` |
| Exercise 4.5.1 | 128 | 7162 | `ex:CrossedFiniteTranslation` |
| Definition 4.6.1 | 128 | 7182 | G-product e condizioni di Landstad |
| Proposition 4.6.2 | 129 | 7206 | `Petersen:783` |
| Lemma 4.7.1 | 130 | 7315 | `Petersen:792` |
| Theorem 4.7.2 | 133 | 7391 | `theorem:Takai`, `Petersen:793` |
| Proposition 4.8.1 | 134 | 7449 | `corollary:344` |

| Exercise 4.8.1 | 134 | 7472 | `ex:CrossedRationalCentre` |

## Verifiche finali e limiti del perimetro

- Ricontrollati i casi non unitario, degenere e non separabile; G finito/infinito; massa limite nulla; differenza fra stati vettoriali e loro inviluppo convesso.
- Ricontrollati coefficienti, aggiunti, cambi di variabile e fattori modulari. I controesempi M2 e A=ℂ, G=𝕋 sono usati per controllare che le formulazioni false non siano rientrate nella prova.
- Conservate le etichette usate da rotazione, esattezza, Thom e Pimsner–Voiculescu. I gruppi usati nei richiami alla stabilità sono a base numerabile. Questo controllo delle dipendenze non costituisce un nuovo audit completo di quei capitoli.
- Compilazione completa stabilizzata: nessun errore, riferimento o citazione irrisolta, warning LaTeX, overfull o underfull. Nessuna etichetta duplicata. Pagine del capitolo e aggiunte in appendice controllate visivamente.
- Gli strumenti generali di A.10 sono enunciati con fonti, come consentito per le appendici. Le prove specifiche dei prodotti incrociati sono nel capitolo.
- Nessun rilievo di questo audit è lasciato come promessa di completamento futuro.
