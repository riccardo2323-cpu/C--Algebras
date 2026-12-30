# Capitolo 2 — correzione e ricontrollo completo

## Versione e perimetro

- Sorgente: commit [`6186af8`](https://github.com/riccardo2323-cpu/C--Algebras/commit/6186af8778c8f7186f1f5b409b620f773b49ea0d), blob `e08b13afdc111280247929e4645f4ff7f443e713`.
- `C_-algebras.tex`, capitolo `Petersen:chapter3`, righe **2133–3167**; PDF **pp. 53–69**, p. 70 bianca. Il libro completo ha **871 pagine**.
- Rilette tutte le **46 unità numerate**, le **23 prove** dei risultati, i **sette esercizi** e il testo intermedio. I localizzatori PDF nell'inventario sono ricavati dall'AUX della compilazione finale e verificati sulle pagine, non dedotti dalle righe.
- Il [rapporto originario con i controesempi e i 13 rilievi](https://github.com/riccardo2323-cpu/C--Algebras/blob/5286713d5d9f23dbcdb7579c7032eef16ffa517b/AUDIT_CAPITOLO_2.md) resta nella cronologia. I suoi vecchi numeri non descrivono il capitolo riordinato.

**Esito:** i rilievi C2-01–C2-13 relativi al capitolo 2 sono corretti. Nel ricontrollo matematico delle prove e delle dipendenze impiegate non ho individuato un punto ancora aperto nel perimetro del capitolo. Questa è una revisione documentata, non una certificazione formale né una nuova verifica di tutto il libro. L'interfaccia con la GNS su `L¹(G)` nel capitolo 3 resta separatamente aperta, come precisato in fondo.

La struttura è ora: **2.1 Positive functionals; 2.2 States and the Jordan decomposition; 2.3 Representations; 2.4 The GNS construction; 2.5 Multipliers**. I moltiplicatori seguono la costruzione delle rappresentazioni fedeli, così la loro realizzazione concreta non richiede un risultato futuro. Non sono state introdotte sottosezioni. Tutte le label preesistenti sono conservate; le unità prima prive di label hanno ora un identificatore stabile.

## Fonti effettivamente consultate

Le pagine indicate sono quelle stampate nelle fonti. I PDF locali sono stati letti anche visivamente nei passaggi matematici rilevanti; Murphy è una scansione senza testo estraibile utile.

| Sigla | Fonte e localizzatori | Uso nel controllo |
|---|---|---|
| P | G. K. Pedersen, *C*-Algebras and Their Automorphism Groups*, seconda edizione, 2018: §§3.1.1–3.1.6, pp. 53–55; §§3.2.1–3.2.6, pp. 56–58; §§3.3.1–3.3.7, pp. 59–61; §§3.12.1–3.12.4, pp. 98–99; Thm 3.13.2, pp. 107–108. Contesto: §§2.1.1–2.1.2, p. 27; §§2.2.1–2.2.5, pp. 30–31. | Fonte primaria della positività, di Jordan e dei moltiplicatori; controllo indipendente delle rappresentazioni e degli stati puri. PDF locale `Biblio/Pedersen - C-star-algebras and their automorphism groups (Søren Eilers, Dorte Olesen etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf`. |
| I | I. F. Putnam, *Lecture Notes on C*-algebras*, 3 gennaio 2019, §§1.11–1.12, pp. 46–60. | Fonte diretta di gran parte delle rappresentazioni, della GNS e degli esercizi. PDF locale `Biblio/C_-algebras.pdf`; non confonderlo con il libro nella cartella principale. Gli enunciati sostanziali sono stati confrontati anche con P/M. |
| M | G. J. Murphy, *C*-Algebras and Operator Theory*, 1990: §2.3, pp. 49, 52; Thms 3.3.1–3.3.10 e Corollaries 3.3.4–3.3.5, pp. 88–93; §3.4 e Thm 3.4.1, pp. 93–94. | Controllo indipendente della positività, delle estensioni, dell'identificazione reale del duale, dell'esistenza della decomposizione di Jordan e della GNS. La prova dell'unicità di Jordan resta quella di P; M la rinvia a P, quindi non la si conta come seconda prova indipendente. PDF `Biblio/Murphy.pdf`. |
| C | J. B. Conway, *A Course in Functional Analysis*, seconda edizione: Cor. IV.3.10, p. 111, e Thm V.7.4, pp. 142–143. | Forma corretta della separazione dei convessi e di Krein–Milman. PDF `Biblio/John B. Conway - A course in functional analysis second edition.pdf`. |
| NS | B. Nachtergaele e R. Sims, [*An Introduction to Quantum Spin Systems*, 2016](https://www.math.ucdavis.edu/~bxn/LectureNotes/JvN_lecture_notes_S2016_abcde.pdf), indice e §7.1/inizio §7.2, pp. 40–43. | Verifica del riferimento nel Lemma 2.4.13 della versione originaria, ora Lemma 2.4.6: §7.2 tratta stati fondamentali/equilibrio, non la dimostrazione lì attribuita. Il rinvio è stato corretto; NS non sostituisce la verifica su P/M. |

Le convenzioni principali sono compatibili con P/I/M: prodotto scalare lineare nella prima variabile; stati di norma uno; centralizzatore doppio ordinato come **destro, sinistro**. L'ordine di questa coppia non va invertito per abitudine. NS usa invece il prodotto scalare lineare nella seconda variabile: un eventuale importo richiederebbe una traduzione esplicita.

## Chiusura dei rilievi

| Rilievo | Intervento verificato | Localizzatore attuale |
|---|---|---|
| C2-01 | Eliminata la prova geometrica duplicata con segno errato: il criterio degli stati è dedotto dal criterio già provato sulle unità approssimate. Putnam resta citato. | [Proposition 2.2.2, p. 56](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2324) |
| C2-02 | Eliminate le tre prove duplicate, compresa la deduzione reale/immaginaria invertita. La stima necessaria alla GNS è ora provata separatamente con il funzionale positivo ausiliario di Murphy 3.3.7. | [Lemma 2.1.7, p. 55](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2299) |
| C2-03 | Irriducibilità richiede una rappresentazione non nulla. Precisato anche H≠0 nei due criteri e nell’esercizio sulle matrici; dimostrato che irriducibile implica non degenere. | [Definition 2.3.10, p. 60](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2615) |
| C2-04 | Inserite le prove di π(1)=1, della decomposizione non degenere/nulla e dell’unicità della GNS. Unitarie, domini densi e intreccio sono espliciti. | [Theorem 2.4.3, p. 64](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2806) |
| C2-05 | Definiti commutante e bicommutante; usata compattezza WOT con sottoreti e densità di AH. Definita M(A), provati struttura C*, essenzialità e indipendenza dalla realizzazione mediante centralizzatori. | [Proposition 2.5.5, p. 69](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L3135) |
| C2-06 | Aggiunti in A.3 definizioni di convessità/volti, separazione di convessi e Krein–Milman come prerequisiti enunciati con fonte Conway, più la prova del duale debole-*. La compattezza WOT è dimostrata in A.7. | [Theorem A.3.6, p. 847](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L52888) |
| C2-07 | Precisata l’unicità delle parti pesate positive/negative. I termini con peso zero sono omessi; non si rivendica unicità di combinazioni convesse arbitrarie. | [Corollary 2.2.7, p. 58](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2490) |
| C2-08 | Espansi linearità dell’ideale nullo, discesa del prodotto scalare, stime degli operatori e aggiunti. Nella prova di purezza è costruito h tramite Riesz ed è giustificata la sua positività spettrale. | [Theorem 2.4.1, p. 63](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2748) |
| C2-09 | Espansi duale reale, continuità dei positivi, unicità dell’estensione ereditaria, compattezza di K, unitizzazione nell’unicità di Jordan e tutte e quattro le stime Cauchy–Schwarz. Ortogonalità definita per ogni A. | [Theorem 2.2.6, p. 57](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2425) |
| C2-10 | Esclusa esplicitamente l’algebra nulla nel lemma sulla palla duale; trattato il funzionale nullo in Jordan. Non è introdotta una restrizione globale sui quozienti del libro. | [Lemma 2.2.3, p. 56](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2351) |
| C2-11 | Riordinate le cinque sezioni; gli esercizi di rappresentazioni sono in 2.3. Rimossi duplicazioni e linguaggio di massimalità non formalizzato. | [Section 2.5, p. 67](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L3015) |
| C2-12 | Corretti collisione λ/indice, palla chiusa, tipi dei rimandi, prodotti scalari, punteggiatura e inglese segnalati. Aggiunte label stabili per tutte le unità. | [Lemma 2.1.5, p. 55](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2241) |
| C2-13 | Aggiunte le attribuzioni a Pedersen, Putnam e Murphy nei blocchi importati. Il rinvio NS §7.2 è sostituito dal riferimento pertinente a Pedersen 3.13.2, mantenendo la prova interna. | [Lemma 2.4.6, p. 66](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2932) |

L'origine dei due errori locali eliminati resta registrata nel rapporto storico: il segno del disco era già in Putnam Proposition 1.12.2; l'inversione delle spiegazioni reale/immaginaria era già nel suo Lemma 1.12.3. Il riordino li elimina usando risultati precedenti, anziché introdurre dimostrazioni alternative non necessarie. La precisazione del corollario di Jordan scioglie una formulazione abbreviata anche nella fonte Pedersen; non confuta il suo teorema di decomposizione.

## Inventario completo attuale

Ogni collegamento punta al commit fissato sopra. Il numero di pagina è quello stampato nel PDF. P/I/M/C sono le fonti della tabella precedente. Tutte le unità sotto sono state ricontrollate; per gli esercizi il controllo riguarda la correttezza dell'enunciato e la sua risolvibilità con gli strumenti disponibili, non l'aggiunta di una soluzione nel libro.

| Unità PDF | Pagina iniziale | Label stabile / riga | Verifica |
|---|---:|---|---|
| Definition 2.1.1 | 53 | [`def:FunctionalAdjoint`, L2149](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2149) | P 3.1.1; involuzione e isometria del duale reale esplicitate. |
| Definition 2.1.2 | 53 | [`def:PositiveFunctional`, L2174](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2174) | P 3.1.2 / M p. 88; continuità senza assumerla nella serie. |
| Theorem 2.1.3 | 54 | [`Petersen:313`, L2194](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2194) | P 3.1.3; controllati fase e caso del denominatore nullo. |
| Proposition 2.1.4 | 54 | [`Petersen:314`, L2208](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2208) | P 3.1.4 / M 3.3.3; rete crescente, stima del commutatore e positività. |
| Lemma 2.1.5 | 55 | [`Petersen:315`, L2241](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2241) | P 3.1.5 / M 3.3.8; unitizzazione esterna e norma preservata. |
| Proposition 2.1.6 | 55 | [`Petersen:316`, L2258](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2258) | P 3.1.6 / M 3.3.8–9; ereditarietà e due stime CS complete. |
| Lemma 2.1.7 | 55 | [`lemma:PositiveMultiplicationBound`, L2299](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2299) | M 3.3.7; norma di ψ(c)=φ(b*cb) mediante unità approssimata. |
| Definition 2.2.1 | 56 | [`def:State`, L2320](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2320) | P 3.2.1; norma additiva, stati e quasistati. |
| Proposition 2.2.2 | 56 | [`prop:1122`, L2324](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2324) | I 1.12.2 / M 3.3.4; deduzione dal criterio interno 2.1.4. |
| Lemma 2.2.3 | 56 | [`Petersen:322`, L2351](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2351) | P 3.2.2; A≠0, stati normanti, compattezza e separazione reale debole-*. |
| Lemma 2.2.4 | 57 | [`Petersen:323`, L2389](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2389) | P 3.2.3; due implicazioni, disuguaglianze strette coerenti. |
| Definition 2.2.5 | 57 | [`def:OrthogonalFunctionals`, L2418](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2418) | P 3.2.4; definizione per norma valida anche senza unità. |
| Theorem 2.2.6 | 57 | [`Petersen:325`, L2425](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2425) | P 3.2.5; esistenza, caso zero, trasporto all’unitizzazione e unicità espansi. |
| Corollary 2.2.7 | 58 | [`Petersen:326`, L2490](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2490) | P 3.2.6 precisato; unicità delle parti pesate, inclusi pesi 0 e 1. |
| Definition 2.3.1 | 58 | [`ch2:unit015`, L2515](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2515) | I §1.11 / P §3.3; enunciato, convenzioni e argomento verificati. |
| Definition 2.3.2 | 59 | [`ch2:unit016`, L2521](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2521) | I §1.11 / P §3.3; enunciato, convenzioni e argomento verificati. |
| Definition 2.3.3 | 59 | [`ch2:unit017`, L2527](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2527) | I §1.11 / P §3.3; enunciato, convenzioni e argomento verificati. |
| Definition 2.3.4 | 59 | [`ch2:unit018`, L2543](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2543) | I §1.11 / P §3.3; enunciato, convenzioni e argomento verificati. |
| Proposition 2.3.5 | 59 | [`prop:1115`, L2548](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2548) | I 1.11.5; ortogonale invariante e unitaria della decomposizione. |
| Definition 2.3.6 | 59 | [`ch2:unit020`, L2571](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2571) | I §1.11 / P §3.3; enunciato, convenzioni e argomento verificati. |
| Proposition 2.3.7 | 59 | [`prop:NondegenerateUnital`, L2576](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2576) | I 1.11.7; prova interna tramite la proiezione π(1). |
| Theorem 2.3.8 | 60 | [`thm:NondegenerateDecomposition`, L2586](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2586) | I 1.11.8 / P 2.2.4; kernel comune e spazio essenziale. |
| Definition 2.3.9 | 60 | [`ch2:unit023`, L2606](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2606) | I §1.11 / P §3.3; enunciato, convenzioni e argomento verificati. |
| Definition 2.3.10 | 60 | [`ch2:unit024`, L2615](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2615) | I 1.11.10 / P 3.13.2; convenzione nonzero e conseguenze provate. |
| Proposition 2.3.11 | 60 | [`prop:11111`, L2624](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2624) | I 1.11.11 / P 3.13.2; escluso Hilbert nullo. |
| Proposition 2.3.12 | 60 | [`prop:111112`, L2637](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2637) | I 1.11.12 / P 3.13.2; calcolo funzionale continuo, non proiezioni Borel. |
| Exercise 2.3.1 | 61 | [`ch2:unit027`, L2676](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2676) | I §1.11, esercizio corrispondente; enunciato e soluzione ricontrollati. |
| Exercise 2.3.2 | 62 | [`ch2:unit028`, L2694](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2694) | I Ex. 1.11.2; H≠0, controllati i sette passaggi sulle unità matriciali. |
| Exercise 2.3.3 | 62 | [`ex:1113`, L2716](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2716) | I Ex. 1.11.3 / P 3.13.2; irriducibilità non nulla. |
| Exercise 2.3.4 | 62 | [`ch2:unit030`, L2720](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2720) | I §1.11, esercizio corrispondente; enunciato e soluzione ricontrollati. |
| Exercise 2.3.5 | 62 | [`ch2:unit031`, L2736](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2736) | I §1.11, esercizio corrispondente; enunciato e soluzione ricontrollati. |
| Theorem 2.4.1 | 63 | [`Petersen:333`, L2748](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2748) | I 1.12.4 / P 3.3.3 / M §3.4; quoziente, stima, rappresentazione e vettore. |
| Definition 2.4.2 | 63 | [`ch2:unit033`, L2802](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2802) | I §1.11 / P §3.3; enunciato, convenzioni e argomento verificati. |
| Theorem 2.4.3 | 64 | [`thm:GNSUniqueness`, L2806](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2806) | I 1.12.6 / P 3.3.7; isometria densa, estensione unitaria e intreccio. |
| Definition 2.4.4 | 64 | [`def:PureState`, L2834](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2834) | Estremalità nello spazio degli stati, non delle rappresentazioni. |
| Theorem 2.4.5 | 64 | [`theorem:1127`, L2843](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2843) | I 1.12.7 / P 3.13.2; operatore h via Riesz, spettro positivo e due direzioni. |
| Lemma 2.4.6 | 66 | [`lemma:1129`, L2932](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2932) | I 1.12.9 con volto a segno fissato; Krein–Milman e purezza. |
| Theorem 2.4.7 | 66 | [`theorem:1128`, L2967](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2967) | I 1.12.8 / M 3.4.1; somma isometrica, immagine chiusa. |
| Remark 2.4.8 | 67 | [`ch2:unit039`, L2980](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2980) | M 3.4.1; riduzione non unital e restrizione non degenere fedeli. |
| Exercise 2.4.1 | 67 | [`ch2:unit040`, L2989](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L2989) | I Ex. 1.12.1 / P 3.4.1; densità C(X) in L² da regolarità nella soluzione. |
| Exercise 2.4.2 | 67 | [`ch2:unit041`, L3003](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L3003) | I Ex. 1.12.2 / M §3.4; GNS della traccia, rango uno definito. |
| Definition 2.5.1 | 67 | [`ch2:unit042`, L3033](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L3033) | P 3.12.1; bicommutante e densità definiti prima dell’uso. |
| Definition 2.5.2 | 68 | [`ch2:unit043`, L3053](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L3053) | P 3.12.1; ordine della coppia: destro, sinistro. |
| Lemma 2.5.3 | 68 | [`Petersen:3122`, L3060](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L3060) | P 3.12.2; fattorizzazione applicata a x_n*, poi aggiunto; UB per quasi. |
| Proposition 2.5.4 | 68 | [`Petersen:3123`, L3084](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L3084) | P 3.12.3; sottoreti WOT e unicità per densità, per tutti e quattro i tipi. |
| Proposition 2.5.5 | 69 | [`prop:MultiplierAlgebra`, L3135](https://github.com/riccardo2323-cpu/C--Algebras/blob/6186af8778c8f7186f1f5b409b620f773b49ea0d/C_-algebras.tex#L3135) | P 3.12.3–4; M(A) per A≠0, operazioni sui centralizzatori e isometria. |

## Dipendenze generali aggiunte all’appendice A

- Definition A.3.5, p. 847: convessità, punti estremi e volti.
- Theorem A.3.6, p. 847: separazione di un punto da un convesso chiuso, da Conway IV.3.10, p. 111; enunciato come prerequisito generale.
- Theorem A.3.7, p. 847: Krein–Milman, da Conway V.7.4, pp. 142–143; enunciato come prerequisito generale.
- Lemma A.3.8, p. 847: funzionali continui per σ(X*,X), con prova per fattorizzazione attraverso finitissime valutazioni.
- Proposition A.7.2, pp. 852–853: compattezza WOT della palla di B(H), con prova tramite prodotto dei coefficienti, Tychonoff e Riesz. Il risultato è registrato in Pedersen §2.1.2, p. 27; la prova rende esplicito il passaggio di compattezza senza importare una teoria del preduale.

Le dimostrazioni specialistiche di estensione, Jordan, GNS, purezza e moltiplicatori restano nel capitolo. Non sono state spostate in appendice per lasciarle senza prova.

## Secondo controllo matematico e limiti

Ricontrollati separatamente: algebra nulla; rappresentazione nulla su C; Hilbert nullo; funzionale nullo; pesi estremi della decomposizione; unitizzazione di algebre già unitali; ordine destro/sinistro dei centralizzatori; topologia effettiva dei limiti; variabile lineare del prodotto scalare; densità e limitatezza nei completamenti. Il controllo ha portato, prima della versione finale, a precisare anche H≠0 nei criteri di irriducibilità e A≠0 nell’enunciato che chiama M(A) unital, coerentemente con la convenzione 1≠0 del capitolo 1.

Tutte le label del vecchio capitolo sono conservate. I richiami nei capitoli successivi continuano a risolvere, ma questo non certifica le loro applicazioni. In particolare, nel capitolo 3 il passaggio GNS per **L¹(G)**, formulato come «exactly as» il teorema qui unital, resta **OPEN**: richiede una verifica propria per la Banach *-algebra non unital, inclusi limitatezza e vettore ciclico. È una dipendenza del capitolo 3, non una conclusione provata aggiungendo le prove della GNS unital.

## Verifica editoriale e compilazione

Compilazione integrale con riferimenti stabilizzati: **871 pagine; nessun errore, riferimento o citazione indefiniti, warning LaTeX, overfull o underfull**. Ispezionati visivamente l’indice interessato, tutte le pagine 53–69 e le pagine aggiunte o reimpaginate dell’appendice A. La compilazione verifica il documento, non sostituisce il controllo matematico sopra. I sette esercizi restano esercizi; tutti i 23 risultati con dimostrazione attesa hanno ora la loro prova.
