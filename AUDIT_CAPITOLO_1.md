# Capitolo 1 — correzioni e ricontrollo completo

## Versione, copertura e risultato

**C1-01–C1-07 corretti e ricontrollati. Nessun rilievo aperto nel perimetro di questo audit.**

- Sorgente: commit [`e0e0e60`](https://github.com/riccardo2323-cpu/C--Algebras/commit/e0e0e60d96aad26fc706e3f83b17f5ce121225bc); blob `37669a26102a5410289f885637ddc0da384956c2`.
- Letto il capitolo integralmente: **85 ambienti numerati**, esercizi compresi, tutte le prove e i paragrafi intermedi. Ora comprende **11 sezioni, nessuna sottosezione**, pp. **21–51** del PDF. La tabella finale identifica ciascuna unità con numero PDF, pagina, etichetta e riga del sorgente verificato.
- Compilazione completa stabilizzata: **869 pagine**, nessun errore, warning LaTeX, riferimento indefinito, overfull o underfull. Ispezionate le pagine 21–52 e 850–852; le ultime includono i nuovi prerequisiti dell'Appendice A e la pagina bianca prima di B.
- La diagnosi precedente, relativa a `7faa77f`, resta nella storia Git. Questo rapporto la sostituisce per il testo corrente.

Il controllo distingue la validità dei singoli argomenti dalle loro dipendenze: non basta che ogni riga sia plausibile se usa un teorema che dipende a sua volta dalla conclusione. La catena fondativa ora parte dalla costruzione della norma nell'unitizzazione, indipendente dalle unità approssimate. Non si estende questo verdetto ai capitoli successivi non riesaminati in questo intervento.

## Chiusura dei rilievi

| ID | Risultati riconoscibili nel PDF | Correzione e controllo |
|---|---|---|
| C1-01 | Theorem 1.3.1, pp. 23–24; Proposition 1.4.9, p. 27; Theorem 1.7.14, p. 39 | Unitizzazione anticipata, norma mediante moltiplicazione sinistra e componente scalare. Provate equivalenza con la norma somma, completezza, isometria dell'involuzione e identità C*. Non usa unità approssimate. Unicità dimostrata separatamente dopo la contrattività, senza rinvio circolare all'isometria degli omomorfismi iniettivi. |
| C1-02 | Theorems 1.4.4–1.4.5, p. 26; Corollaries 1.4.7–1.4.8, p. 27; Lemma 1.5.5 e Proposition 1.5.7, pp. 30–31 | Inserite integralmente le prove di spettro non vuoto/compatto, formula del raggio spettrale, contrattività generale, unicità della norma, omeomorfismo di valutazione e permanenza commutativa. Nessuna di queste prove è sostituita da una citazione. |
| C1-03 | §1.1, pp. 21–22; Examples 1.2.1–1.2.3, pp. 22–23; §1.7, pp. 35–38; A.8.1–A.8.4, pp. 850–851 | Esplicitati algebra di Banach, involuzione, unità non nulla, invertibile, ideale, *-omomorfismo e sottoalgebra generata. Ripristinati C₀(X), B(H), Mₙ(C) e completezza della somma c₀. Definiti A₊, parti positive/negative e ordine. Enunciati in appendice i prerequisiti generali mancanti; prove di quoziente Banach e Dini incluse. |
| C1-04 | Exercise 1.5.2, p. 33; Corollary 1.7.6, p. 37; Theorem 1.7.14, p. 39; Theorem 1.8.8, pp. 43–45; Exercise 1.8.3, p. 46; §1.10, p. 47 | Span dyadico dichiarato *-algebra, non C*-algebra; limite sinistro escluso in zero; aggiunta continuità di f; ripristinato u nella formula dell'unità approssimata; corretta la fattorizzazione apₖa′=(apₖ)((a′)*pₖ)*; richiesta proiezione comune non nulla; esempi non chiusi formulati su ℓ²(N) e R. |
| C1-05 | Lemma 1.7.15, pp. 39–40; Lemma 1.8.6 e Theorem 1.8.8, pp. 42–45 | Specificati α,β>0 nella fattorizzazione, sufficienti per le applicazioni presenti. Provata esistenza di proiezioni minimali anche senza unità, tramite unitizzazione e spettro finito. Esplicitati centralità dell'unità di un ideale, minimalità in A di una proiezione minimale dell'ideale ortogonale, positività del prodotto scalare e compatibilità di πₖ con l'aggiunto. Esclusa A=0 dagli enunciati che richiedono K>0. |
| C1-06 | Corollaries 1.5.9, 1.5.11–1.5.12, pp. 31–32; Theorem 1.5.13, p. 32; Lemmas 1.8.3 e 1.8.5, pp. 41–42; Theorem 1.9.1 e Corollary 1.9.2, pp. 46–47; Theorem 1.11.4, p. 51 | Completati calcolo funzionale e naturalità, caso non unitale, sei identità dei ranghi uno, ordine sulle proiezioni, Gelfand non unitale e formula rango/traccia. Espansa anche la dimostrazione di tutte le proprietà di fα. Nel quoziente esplicitate entrambe le disuguaglianze C* e i polinomi senza termine costante. |
| C1-07 | Exercise 1.4.2, p. 28; §1.3, p. 23; Exercise 1.5.3, p. 33; Lemma 1.6.1, p. 34; Theorem 1.6.2, p. 34 | Eliminata formula ripetuta; corretta citazione RLL 1.1.6; sostituito rinvio residuo all'appendice di Pedersen con Lemma 1.7.4; ripristinato valore assoluto; rinvio alla naturalità effettiva; isometria degli omomorfismi iniettivi provata anche senza unità. Uniformato lo spazio dei caratteri a 𝓜. |

Ulteriori precisazioni emerse nel ricontrollo: il caso I=A nell'esercizio sugli ideali di C(X); il punto aggiunto isolato quando X è già compatto nell'esercizio sull'unitizzazione; N≥M nella coda della serie geometrica; dimensione positiva nei risultati sulla traccia normalizzata; due `\cstar\.` che producevano un accento invece del punto. Il teorema di classificazione ha ora anche un ambiente di prova conclusivo esplicito, dopo i lemmi preparatori.

## Fedeltà alle fonti e verifiche indipendenti

| Blocco | Fonte della costruzione nel libro | Riscontro indipendente e differenze motivate |
|---|---|---|
| Assiomi, esempi, contrattività | Putnam §§1.1–1.3 | Murphy §§2.1.1–2.1.7, pp. 36–40. La prova generale passa alle unitizzazioni; non si applica direttamente l'argomento unitale a mappe non unitali. |
| Unitizzazione | Marcoux 9.31 e 9.32, p. 167; mappe di RLL 1.1.6, pp. 4–5 | Murphy Lemma 2.1.3 e §§2.1.4–2.1.6, pp. 38–40; Pedersen 1.1.3. La componente scalare resta nella norma perché il libro usa l'unitizzazione esterna anche per A unitale. Il cambio di prova elimina un ciclo reale; non è una riscrittura per preferenza stilistica. |
| Spettro e raggio spettrale | Murphy 1.2.3–1.2.7, pp. 7–10 | Conway VII.3, soprattutto 3.6 e la discussione analitica precedente, p. 196. Usati soltanto risolventi scalari dopo composizione con funzionali; Hahn–Banach e uniforme limitatezza sono interni all'Appendice A. |
| Gelfand, permanenza, calcolo funzionale | Putnam §1.4; RLL 1.2.5 per continuità | Murphy 2.1.8–2.1.15, pp. 40–44. Conservato l'argomento commutativo di Putnam per la permanenza, senza usare il teorema generale successivo. Il caso non unitale usa funzioni nulle in zero e polinomi senza termine costante. |
| Positività, ordine e unità approssimate | Putnam §1.6; Pedersen 1.3.1–1.3.7 e 1.4.1–1.4.5 | Murphy 2.2.1–2.2.5, pp. 45–47, e 3.1.1, pp. 78–79. Conservato il fattore 2 corretto nella prova della positività di b*b. La continuità di f è necessaria anche se omessa in Putnam. |
| Classificazione finito-dimensionale | Putnam §1.7, con prove dei passaggi omessi | Davidson Lemma I.10.1 e Theorem III.1.1, pp. 36–37 e 74; letto anche il contesto I.10.2–I.10.8, pp. 37–39. Il libro conserva la costruzione con Apₖ: non importa la catena rappresentativa di Davidson. La proiezione spettrale non nulla e la discesa nei corner sono verificate direttamente prima del loro uso. |
| Ideali, quozienti e traccia | Putnam §§1.9–1.10 | Murphy 3.1.3–3.1.5, pp. 79–80, per autoaggiuntezza, quoziente e isometria; identità della traccia controllate direttamente sulle unità matriciali. Non è attribuita a Murphy una prova diversa da quella effettivamente seguita. |
| Prerequisiti generali | Conway III.4.2, pp. 70–71; V.8.1, p. 145; VII.3, p. 196 | Completezza del quoziente espansa seguendo la sottosuccessione di rappresentanti; Stone–Weierstrass e analisi complessa enunciati come prerequisiti ammessi in appendice. Dini ha una prova interna mediante ricoprimento aperto crescente. |

Sono stati consultati i passaggi indicati, non dichiarata una lettura integrale di tutti i trattati. Putnam resta citato come fonte principale dell'esposizione. Gli errori della fattorizzazione finito-dimensionale e delle ipotesi su f e sulle unità matriciali sono presenti anche nelle dispense: la coincidenza con esse non è stata usata come argomento di correttezza. Le verifiche nelle scansioni di Murphy, RLL e Davidson sono state effettuate sulle immagini delle pagine.

## Controllo delle dipendenze e dei casi limite

1. **Nessun ciclo unitizzazione/unità approssimate.** La norma N usa solo la norma di A, il suo C*-assioma e moltiplicazione sinistra. Dalla disuguaglianza N(x)²≤N(x*x) e dalla submoltiplicatività si ricava l'isometria dell'involuzione; solo dopo si conclude il C*-assioma. L'unicità è collocata dopo la contrattività, che usa soltanto l'esistenza già dimostrata.
2. **Permanenza non circolare.** Prima del calcolo funzionale si usa Gelfand e una funzione continua concentrata dove â si annulla. La permanenza generale compare dopo naturalità e isometria iniettiva.
3. **Caso non unitale.** La funzione continua nulla in zero viene approssimata da polinomi senza termine costante. Ciò garantisce appartenenza ad A e, nella prova sui quozienti, all'ideale I prima di sapere che I è autoaggiunto.
4. **Caso finito non unitale.** Si parte da x*x≠0, con spettro finito nell'unitizzazione. Una funzione indicatrice spettrale nulla in zero produce una proiezione in A; non si assume già la conclusione che A abbia un'unità. La proiezione nell'ideale ortogonale è minimale anche in A per compressione.
5. **Falsificazione locale.** Il vecchio span dyadico non completo approssima uniformemente la coordinata; la vecchia formula dell'unità approssimata fallisce per u=1/2; la vecchia fattorizzazione fallisce già con a=p=1, a′=i. Le nuove formule superano questi controlli e hanno le prove generali scritte. Il caso nullo è distinto dove si divide per una norma o si normalizza una traccia.
6. **Quozienti e ordine.** Verificati entrambi gli ordini nell'inversa di λ−ba; entrambe le disuguaglianze nel C*-assioma del quoziente; compatibilità dell'ordine pq=q con l'ordine positivo; prodotti scalari lineari nella prima variabile nelle formule dei ranghi uno e nella rappresentazione di Apₖ.

Gli esercizi non sono teoremi lasciati senza prova: sono compiti al lettore, i cui enunciati sono stati controllati. Nessun passaggio necessario delle prove del capitolo è affidato soltanto a un esercizio. I risultati specialistici sono dimostrati nel capitolo; l'Appendice A raccoglie soltanto i prerequisiti generali dichiarati.

## Inventario completo del testo corretto

Le etichette `ch1:unit...` sono ancore stabili aggiunte agli ambienti prima privi di etichetta: non vanno rigenerate quando cambia la numerazione. Numeri e pagine della tabella provengono dal file ausiliario della compilazione verificata, non da una numerazione ricostruita a mano.

| Unità nel PDF | Pagina | Etichetta stabile | Riga TeX | Esito |
|---|---:|---|---:|---|
| Definition 1.1.1 | 21 | `ch1:unit001` | 139 | Definizione verificata |
| Proposition 1.1.2 | 22 | `ch1:unit002` | 152 | Enunciato e prova verificati |
| Definition 1.1.3 | 22 | `ch1:unit003` | 161 | Definizione verificata |
| Example 1.2.1 | 22 | `ex:BasicFunctionAlgebras` | 180 | Esempio e giustificazione verificati |
| Example 1.2.2 | 22 | `ex:BasicOperatorAlgebras` | 195 | Esempio e giustificazione verificati |
| Example 1.2.3 | 23 | `example:125` | 214 | Esempio e giustificazione verificati |
| Example 1.2.4 | 23 | `ch1:unit007` | 241 | Esempio e giustificazione verificati |
| Theorem 1.3.1 | 23 | `theorem:181` | 257 | Enunciato e prova verificati |
| Lemma 1.4.1 | 25 | `ch1:unit009` | 365 | Enunciato e prova verificati |
| Definition 1.4.2 | 25 | `ch1:unit010` | 391 | Definizione verificata |
| Remark 1.4.3 | 25 | `ch1:unit011` | 414 | Affermazioni verificate |
| Theorem 1.4.4 | 26 | `theorem:134` | 431 | Enunciato e prova verificati |
| Theorem 1.4.5 | 26 | `theorem:135` | 457 | Enunciato e prova verificati |
| Theorem 1.4.6 | 27 | `theorem:136` | 492 | Enunciato e prova verificati |
| Corollary 1.4.7 | 27 | `cor:137` | 503 | Enunciato e prova verificati |
| Corollary 1.4.8 | 27 | `corollary:138` | 519 | Enunciato e prova verificati |
| Proposition 1.4.9 | 27 | `prop:UnitizationUnique` | 527 | Enunciato e prova verificati |
| Exercise 1.4.1 | 27 | `ch1:unit018` | 544 | Enunciato verificato |
| Exercise 1.4.2 | 28 | `ch1:unit019` | 558 | Enunciato verificato |
| Definition 1.5.1 | 29 | `ch1:unit020` | 624 | Definizione verificata |
| Lemma 1.5.2 | 29 | `lemma:142` | 627 | Enunciato e prova verificati |
| Lemma 1.5.3 | 29 | `ch1:unit022` | 657 | Enunciato e prova verificati |
| Lemma 1.5.4 | 29 | `lemma:144` | 672 | Enunciato e prova verificati |
| Lemma 1.5.5 | 30 | `ch1:unit024` | 697 | Enunciato e prova verificati |
| Theorem 1.5.6 | 30 | `theorem:146` | 710 | Enunciato e prova verificati |
| Proposition 1.5.7 | 30 | `ch1:unit026` | 745 | Enunciato e prova verificati |
| Definition 1.5.8 | 31 | `Petersen:118` | 767 | Definizione verificata |
| Corollary 1.5.9 | 31 | `corollary:149` | 776 | Enunciato e prova verificati |
| Lemma 1.5.10 | 31 | `lemma:125` | 798 | Enunciato e prova verificati |
| Corollary 1.5.11 | 32 | `corollary:1410` | 816 | Enunciato e prova verificati |
| Corollary 1.5.12 | 32 | `cor:FunctionalCalculusNaturality` | 828 | Enunciato e prova verificati |
| Theorem 1.5.13 | 32 | `theorem:184` | 845 | Enunciato e prova verificati |
| Corollary 1.5.14 | 32 | `Petersen:119` | 875 | Enunciato e prova verificati |
| Exercise 1.5.1 | 33 | `ex:142` | 899 | Enunciato verificato |
| Exercise 1.5.2 | 33 | `ch1:unit035` | 910 | Enunciato verificato |
| Exercise 1.5.3 | 33 | `ch1:unit036` | 927 | Enunciato verificato |
| Lemma 1.6.1 | 34 | `lemma:151` | 949 | Enunciato e prova verificati |
| Theorem 1.6.2 | 34 | `theorem:152` | 965 | Enunciato e prova verificati |
| Theorem 1.6.3 | 34 | `theorem:153` | 983 | Enunciato e prova verificati |
| Corollary 1.6.4 | 34 | `corollary:154` | 998 | Enunciato e prova verificati |
| Exercise 1.6.1 | 35 | `ch1:unit041` | 1012 | Enunciato verificato |
| Lemma 1.7.1 | 35 | `lemma:161` | 1024 | Enunciato e prova verificati |
| Lemma 1.7.2 | 35 | `lemma:162` | 1054 | Enunciato e prova verificati |
| Proposition 1.7.3 | 36 | `prop:163` | 1075 | Enunciato e prova verificati |
| Lemma 1.7.4 | 36 | `lemma:164` | 1090 | Enunciato e prova verificati |
| Theorem 1.7.5 | 36 | `theorem:165` | 1112 | Enunciato e prova verificati |
| Corollary 1.7.6 | 37 | `ch1:unit047` | 1135 | Enunciato e prova verificati |
| Lemma 1.7.7 | 37 | `Petersen:131` | 1152 | Enunciato e prova verificati |
| Theorem 1.7.8 | 37 | `Petersen:133` | 1182 | Enunciato e prova verificati |
| Proposition 1.7.9 | 38 | `Petersen:135` | 1221 | Enunciato e prova verificati |
| Proposition 1.7.10 | 38 | `Petersen:136` | 1233 | Enunciato e prova verificati |
| Definition 1.7.11 | 38 | `ch1:unit052` | 1242 | Definizione verificata |
| Proposition 1.7.12 | 38 | `Petersen:137` | 1248 | Enunciato e prova verificati |
| Definition 1.7.13 | 39 | `ch1:unit054` | 1288 | Definizione verificata |
| Theorem 1.7.14 | 39 | `Petersen:142` | 1294 | Enunciato e prova verificati |
| Lemma 1.7.15 | 39 | `Petersen:144` | 1325 | Enunciato e prova verificati |
| Proposition 1.7.16 | 40 | `Petersen:145` | 1347 | Enunciato e prova verificati |
| Exercise 1.7.1 | 40 | `ch1:unit058` | 1367 | Enunciato verificato |
| Theorem 1.8.1 | 41 | `theorem:171` | 1390 | Enunciato verificato; prova conclusa dopo Theorem 1.8.9 |
| Definition 1.8.2 | 41 | `ch1:unit060` | 1398 | Definizione verificata |
| Lemma 1.8.3 | 41 | `ch1:unit061` | 1406 | Enunciato e prova verificati |
| Lemma 1.8.4 | 42 | `ch1:unit062` | 1455 | Enunciato e prova verificati |
| Lemma 1.8.5 | 42 | `lemma:175` | 1481 | Enunciato e prova verificati |
| Lemma 1.8.6 | 42 | `lemma:176` | 1497 | Enunciato e prova verificati |
| Lemma 1.8.7 | 43 | `lemma:177` | 1545 | Enunciato e prova verificati |
| Theorem 1.8.8 | 43 | `theorem:178` | 1564 | Enunciato e prova verificati |
| Theorem 1.8.9 | 45 | `theorem:179` | 1679 | Enunciato e prova verificati |
| Exercise 1.8.1 | 46 | `ch1:unit068` | 1721 | Enunciato verificato |
| Exercise 1.8.2 | 46 | `ch1:unit069` | 1729 | Enunciato verificato |
| Exercise 1.8.3 | 46 | `ch1:unit070` | 1745 | Enunciato verificato |
| Theorem 1.9.1 | 46 | `thm:NonunitalGelfand` | 1763 | Enunciato e prova verificati |
| Corollary 1.9.2 | 47 | `cor:NonunitalGelfand` | 1785 | Enunciato e prova verificati |
| Exercise 1.9.1 | 47 | `ch1:unit073` | 1805 | Enunciato verificato |
| Exercise 1.9.2 | 47 | `ch1:unit074` | 1810 | Enunciato verificato |
| Lemma 1.10.1 | 48 | `ch1:unit075` | 1847 | Enunciato e prova verificati |
| Theorem 1.10.2 | 48 | `theorem:191` | 1874 | Enunciato e prova verificati |
| Definition 1.10.3 | 49 | `ch1:unit077` | 1915 | Definizione verificata |
| Exercise 1.10.1 | 49 | `ch1:unit078` | 1924 | Enunciato verificato |
| Exercise 1.10.2 | 49 | `ex:192` | 1937 | Enunciato verificato |
| Exercise 1.10.3 | 49 | `ch1:unit080` | 1949 | Enunciato verificato |
| Definition 1.11.1 | 50 | `ch1:unit081` | 1960 | Definizione verificata |
| Example 1.11.2 | 50 | `ch1:unit082` | 1972 | Esempio e giustificazione verificati |
| Theorem 1.11.3 | 50 | `theorem:1103` | 1976 | Enunciato e prova verificati |
| Theorem 1.11.4 | 51 | `ch1:unit084` | 2037 | Enunciato e prova verificati |
| Exercise 1.11.1 | 51 | `ch1:unit085` | 2054 | Enunciato verificato |
