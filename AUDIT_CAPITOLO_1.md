# Capitolo 1 — audit e correzioni successive

## Versione e portata

Sorgente: commit [`73b6bdc`](https://github.com/riccardo2323-cpu/C--Algebras/commit/73b6bdc3f217c0803ea675e0f54fdbf1e2029899), blob `aa2d1a595e5de56ec7c5a0831865c4e46eb4a792`.

Il capitolo contiene ora **87 ambienti numerati**, in **11 sezioni senza sottosezioni**, pp. **21–51** (p. 52 bianca prima del capitolo 2). L'audit integrale precedente e le correzioni C1-01–C1-07 sono documentati nella storia Git (`20f26f9`, sorgente `e0e0e60`). Le correzioni successive e la revisione editoriale verificano i rilievi dell'autore, i passaggi modificati e i loro raccordi: non è una nuova certificazione integrale dell'intero libro.

La precedente conclusione «nessun rilievo aperto» non aveva individuato la duplicazione della positività, l'uso ingiustificato del corner scalare nel lemma generale e il commento fuorviante sulla traccia. Questi rilievi sono fondati e ora corretti. Nessuno dei rilievi elencati sotto resta aperto.

Compilazione completa stabilizzata: **869 pagine**, senza errori, warning LaTeX, riferimenti indefiniti, overfull o underfull. Ispezionate le pagine 21–52 del PDF aggiornato. I localizzatori dell'inventario finale provengono dal sorgente e dal file AUX di questa compilazione.

## Ulteriori correzioni editoriali e convenzioni

- **Lemma 1.8.6, pp. 42–43**, `lemma:176`: corretta la sintassi sul corner;
  esplicitata la decomposizione di b in due autoaggiunti e precisato che
  lo spettro è in pAp, con unità p. La finitezza dello spettro richiama
  Lemma 1.8.4; l'iniettività del calcolo funzionale prova q diverso da 0 e p.
- **Theorem 1.8.8, p. 43**, `theorem:178`: eliminata la ripetizione
  «define ... defined by»; variabili a riportate in ambiente matematico.
- **Proposition 1.7.12, p. 38**, `Petersen:137`: raccordo esplicito alla
  costruzione delle unità approssimate. Uniformati i quattro intervalli
  con parentesi rovesciate alla notazione tonda prevalente nel libro.
- **Lemma 1.5.4, p. 29**, `lemma:144`: frase sul richiamo a Lemma 1.5.2
  riscritta in inglese diretto.
- **Exercise 1.9.1, p. 47**, `ch1:unit073`: sostituita la richiesta
  ridondante della formula dell'isomorfismo con le immagini di iota_A(1_A),
  della sezione scalare e dell'unità dell'unitizzazione. Verificate le
  risposte: (0,1_A), (lambda,lambda 1_A) e (1,1_A), rispettivamente.
- Controllata la punteggiatura delle formule in display del capitolo 1:
  punti terminali e virgole seguono la sintassi, non il semplice a capo.
  **Theorem 1.11.3, p. 51**, `theorem:1103`: adattati alla somma i
  delimitatori esterni del prodotto interno annidato, senza cambiare
  quelli interni. Regole registrate nel protocollo; convenzione degli
  intervalli registrata anche in MATHEMATICAL_CONVENTIONS.md.

Verificati direttamente i raccordi matematici modificati; nessun nuovo
teorema o nuova attribuzione bibliografica. Sorgente dal capitolo 2 in poi
invariato. Compilazione completa: 869 pagine, senza warning LaTeX, overfull,
underfull o riferimenti indefiniti. Controllate visivamente le pagine
modificate; inventario aggiornato dagli ausiliari della stessa compilazione.

## Revisione editoriale autorizzata del capitolo 1

La revisione selettiva corregge la frase introduttiva della somma diretta,
uniforma riferimenti con il tipo di risultato e delimitatori dei prodotti
interni, ed elimina formulazioni grammaticalmente incomplete. Conserva
l'introduzione, la successione delle sezioni e le convenzioni matematiche.
Il preambolo e il sorgente dal capitolo 2 in poi sono identici alla versione
precedente; non sono stati introdotti pacchetti, macro o sottosezioni.

- **Example 1.4.11, p. 28**, `ch1:unit019`: l'esercizio matriciale già
  interamente svolto diventa un esempio. Restano spettro, autovalori di
  a*a e norma; il calcolo è riordinato senza cambiare il risultato.
- **Theorem 1.5.6, p. 30**, `theorem:146`: distinti omomorfismo, isometria
  e suriettività. Esplicitati i riferimenti per il calcolo del supremo;
  la separazione dei caratteri precede l'applicazione di Stone–Weierstrass.
- **Corollary 1.6.4, p. 34**, `corollary:154`: indicata l'algebra ambiente
  in ciascuno dei tre spettri e ricordato il criterio puntuale in C(X).
- **Proposition 1.7.10, p. 38**, `Petersen:136`: espanso il medesimo
  argomento di congruenza e norma, ponendo z=x^(1/2)y^(-1/2).
  Ricontrollati ordine dei fattori, uso di zz* e positività invertibile.
- **Proof of Theorem 1.8.1, p. 46**, `theorem:171`: conclusione riscritta
  tramite i due punti del teorema precedente e unicità esplicitata usando
  le proiezioni centrali e la dimensione dei summandi.
- **Lemma 1.10.1 e Theorem 1.10.2, pp. 48–49**, `ch1:unit075`,
  `theorem:191`: sostituito il rinvio a un calcolo elementare con la
  disuguaglianza (t−epsilon²)² ≥ 0; chiarito perché non si applica ancora
  il calcolo funzionale direttamente dentro l'ideale.
- **Theorem 1.11.3, pp. 50–51**, `theorem:1103`: corretta la sintassi
  dell'enunciato e uniformati i prodotti interni. Restano linearità nella
  prima variabile e unicità fra tutte le tracce normalizzate.

Ricontrollati i passaggi riscritti, compresi t=0 nell'esempio e ordine dei
fattori nelle prove non commutative. Non è stato svolto un nuovo confronto
bibliografico integrale: restano le attribuzioni e i riscontri dell'audit
precedente. Le regole editoriali sono ora registrate in AUDIT_PROTOCOL.md.
Compilazione stabilizzata: 869 pagine, senza warning LaTeX, overfull,
underfull o riferimenti indefiniti; ispezione visiva delle pp. 21–52.

## Correzioni successive all'audit

I localizzatori in questa sezione e nella successiva documentano la versione
storica `6712d42`. Per i numeri e le pagine correnti usare l'inventario finale.


- **Theorem 1.7.8, p. 38**, `Petersen:133`: eliminata l'equivalenza tautologica con la definizione di positività e il secondo argomento spettrale. Restano chiusura, stabilità per somma e scalari non negativi, convessità e proprietà di cono proprio. La prova della proprietà di cono proprio usa il criterio spettrale già dimostrato e la formula della norma autoaggiunta. La deduzione dell'ordine richiama questa proprietà, senza ripeterla.
- **Lemma 1.8.7, p. 43**, `lemma:177`: enunciato per proiezioni non nulle ortogonali, senza minimalità né dimensione finita. La moltiplicazione per ciascun p_i prova direttamente l'indipendenza lineare. La definizione separata di famiglia minimale «independent» conserva p_i A p_j = 0, necessaria alla classificazione seguente. Non è sostituita dalla sola ortogonalità.
- La lacuna sul corner non va risolta affermando in generale che una proiezione minimale nell'ordine abbia corner scalare: in C([0,1]) l'identità è l'unica proiezione non nulla (per connessione), ma il suo corner è tutta C([0,1]). Il nuovo lemma evita completamente questa falsa generalizzazione.
- **Definition 1.11.1, p. 50**, `ch1:unit081`: «trace» significa esplicitamente «tracial state» in questa sezione. Eliminata la frase che presenta ciclicità come più forte della positività. I due esempi su M₂(C), con calcoli espliciti, dimostrano l'indipendenza delle due proprietà. Nessun cambiamento alle normalizzazioni successive.
- **Remark 1.4.3, pp. 25–26**, `ch1:unit011`: circoscritta l'affermazione sul determinante agli operatori limitati arbitrari; precisata la distinzione fra iniettività, suriettività e invertibilità. Iniettività e suriettività insieme danno un inverso limitato per il teorema dell'applicazione aperta.
- **Theorem 1.4.7, p. 27**, `theorem:136`: l'indice dell'induzione soddisfa k ≥ 0.
- **Lemma 1.5.4, p. 30**, `lemma:144`: corretti gli articoli inglesi davanti a «direct consequence» e «Zorn's lemma».
- **Corollary 1.5.9, pp. 31–32**, `corollary:149`: esplicitati Lemma 1.5.5 e Proposition 1.5.7 al posto di «the preceding lemma».
- **Lemma 1.7.7, pp. 37–38**, `Petersen:131`: la formula della norma degli elementi normali rinvia all'isometria del calcolo funzionale, Corollary 1.5.9. Il rinvio errato alla Definition 1.5.8 per le parti positive/negative scompare con la prova duplicata eliminata; le parti restano definite dopo Lemma 1.7.1.
- **Corollary 1.9.3, p. 47**, `cor:NonunitalRealSpectrum`: enunciata e dimostrata l'estensione non unitale del criterio di spettro reale per elementi normali. L'introduzione della sezione annuncia ora esattamente i risultati che seguono.
- **Exercise 1.11.1, p. 52**, `ch1:unit085`: indicati esplicitamente l'unicità in Theorem 1.11.3 e la semplicità in Exercise 1.10.2(3).

## Esposizione ed esempio aggiunto

L'introduzione pone la domanda della ricostruzione della norma dalla struttura algebrica e dall'involuzione, anticipa la formula ||a||² = r(a*a) e il passaggio allo spazio dei caratteri. Non modifica assiomi o convenzioni.

**Example 1.4.5, pp. 26–27**, `ex:UnilateralShiftSpectrum`, tratta lo shift su ℓ²(N₀). La prova calcola aggiunto, prodotti S*S e SS*, assenza di autovalori di S, autovalori di S* e spettro di entrambi. Fonte controllata direttamente: Conway, *A Course in Functional Analysis*, Proposition VII.6.5 e Corollary VII.6.6, pp. 209–210; anche la formula dell'aggiunto in II.2.10, pp. 32–33. Il libro specializza a ℓ² l'argomento sulle coordinate e sugli autovettori dell'aggiunto; non importa senza prova la teoria dello spettro approssimato o del codimensionale.

Ricontrollo: il vettore usato contro l'invertibilità di S−λ ha coordinate (1, conjugate(λ), conjugate(λ)², …); il coniugio è necessario. I valori sul bordo del disco provengono dalla chiusura dello spettro, non da autovettori in ℓ². Il caso λ=0 è trattato separatamente nella prova dell'assenza di autovalori di S.

## Provenienza e limiti del controllo

Restano le fonti della revisione precedente: Putnam per l'impianto, Murphy per teoria spettrale e positività, Pedersen per ordine e unità approssimate, Rørdam–Larsen–Laustsen per il calcolo funzionale, Marcoux per l'unitizzazione e Davidson per il riscontro finito-dimensionale. I localizzatori dettagliati del confronto precedente restano nel rapporto al commit `20f26f9`. Le nuove correzioni elementari non sono attribuite a una fonte come se fossero teoremi esterni. Conway è citato direttamente nell'esempio aggiunto.

L'inventario conserva l'esito del controllo precedente per le unità invariate e registra i nuovi controlli per quelle modificate. La compilazione verifica il documento, non sostituisce la verifica delle prove. Gli esercizi sono controllati come enunciati, non presentati come teoremi senza dimostrazione.

## Inventario con localizzatori aggiornati

Le etichette sono ancore stabili; i numeri e le pagine possono cambiare dopo ulteriori modifiche.

| Unità PDF | Pagina | Etichetta stabile | Riga TeX | Esito |
|---|---:|---|---:|---|
| Definition 1.1.1 | 21 | `ch1:unit001` | 144 | Definizione verificata |
| Proposition 1.1.2 | 22 | `ch1:unit002` | 157 | Enunciato e prova verificati |
| Definition 1.1.3 | 22 | `ch1:unit003` | 166 | Definizione verificata |
| Example 1.2.1 | 22 | `ex:BasicFunctionAlgebras` | 185 | Esempio e giustificazione verificati |
| Example 1.2.2 | 22 | `ex:BasicOperatorAlgebras` | 200 | Esempio e giustificazione verificati |
| Example 1.2.3 | 23 | `example:125` | 219 | Esempio e giustificazione verificati |
| Example 1.2.4 | 23 | `ch1:unit007` | 244 | Esempio e giustificazione verificati |
| Theorem 1.3.1 | 23 | `theorem:181` | 260 | Enunciato e prova verificati |
| Lemma 1.4.1 | 25 | `ch1:unit009` | 368 | Enunciato e prova verificati |
| Definition 1.4.2 | 25 | `ch1:unit010` | 394 | Definizione verificata |
| Remark 1.4.3 | 25 | `ch1:unit011` | 417 | Ricontrollato in questa revisione |
| Theorem 1.4.4 | 26 | `theorem:134` | 436 | Enunciato e prova verificati |
| Example 1.4.5 | 26 | `ex:UnilateralShiftSpectrum` | 462 | Ricontrollato in questa revisione |
| Theorem 1.4.6 | 27 | `theorem:135` | 505 | Enunciato e prova verificati |
| Theorem 1.4.7 | 27 | `theorem:136` | 540 | Ricontrollato in questa revisione |
| Corollary 1.4.8 | 27 | `cor:137` | 551 | Enunciato e prova verificati |
| Corollary 1.4.9 | 27 | `corollary:138` | 567 | Enunciato e prova verificati |
| Proposition 1.4.10 | 28 | `prop:UnitizationUnique` | 575 | Enunciato e prova verificati |
| Exercise 1.4.1 | 28 | `ch1:unit018` | 592 | Enunciato verificato |
| Example 1.4.11 | 28 | `ch1:unit019` | 606 | Convertito in esempio; calcolo ricontrollato |
| Definition 1.5.1 | 29 | `ch1:unit020` | 638 | Definizione verificata |
| Lemma 1.5.2 | 29 | `lemma:142` | 641 | Enunciato e prova verificati |
| Lemma 1.5.3 | 29 | `ch1:unit022` | 671 | Enunciato e prova verificati |
| Lemma 1.5.4 | 29 | `lemma:144` | 686 | Ricontrollato in questa revisione |
| Lemma 1.5.5 | 30 | `ch1:unit024` | 712 | Enunciato e prova verificati |
| Theorem 1.5.6 | 30 | `theorem:146` | 725 | Enunciato e prova verificati |
| Proposition 1.5.7 | 30 | `ch1:unit026` | 758 | Enunciato e prova verificati |
| Definition 1.5.8 | 31 | `Petersen:118` | 780 | Definizione verificata |
| Corollary 1.5.9 | 31 | `corollary:149` | 789 | Ricontrollato in questa revisione |
| Lemma 1.5.10 | 31 | `lemma:125` | 811 | Enunciato e prova verificati |
| Corollary 1.5.11 | 31 | `corollary:1410` | 829 | Enunciato e prova verificati |
| Corollary 1.5.12 | 32 | `cor:FunctionalCalculusNaturality` | 841 | Enunciato e prova verificati |
| Theorem 1.5.13 | 32 | `theorem:184` | 858 | Enunciato e prova verificati |
| Corollary 1.5.14 | 32 | `Petersen:119` | 888 | Enunciato e prova verificati |
| Exercise 1.5.1 | 32 | `ex:142` | 912 | Enunciato verificato |
| Exercise 1.5.2 | 33 | `ch1:unit035` | 923 | Enunciato verificato |
| Exercise 1.5.3 | 33 | `ch1:unit036` | 940 | Enunciato verificato |
| Lemma 1.6.1 | 33 | `lemma:151` | 962 | Enunciato e prova verificati |
| Theorem 1.6.2 | 34 | `theorem:152` | 978 | Enunciato e prova verificati |
| Theorem 1.6.3 | 34 | `theorem:153` | 996 | Enunciato e prova verificati |
| Corollary 1.6.4 | 34 | `corollary:154` | 1011 | Enunciato e prova verificati |
| Exercise 1.6.1 | 34 | `ch1:unit041` | 1030 | Enunciato verificato |
| Lemma 1.7.1 | 35 | `lemma:161` | 1042 | Enunciato e prova verificati |
| Lemma 1.7.2 | 35 | `lemma:162` | 1072 | Enunciato e prova verificati |
| Proposition 1.7.3 | 35 | `prop:163` | 1093 | Enunciato e prova verificati |
| Lemma 1.7.4 | 36 | `lemma:164` | 1108 | Enunciato e prova verificati |
| Theorem 1.7.5 | 36 | `theorem:165` | 1130 | Enunciato e prova verificati |
| Corollary 1.7.6 | 36 | `ch1:unit047` | 1152 | Enunciato e prova verificati |
| Lemma 1.7.7 | 37 | `Petersen:131` | 1169 | Ricontrollato in questa revisione |
| Theorem 1.7.8 | 37 | `Petersen:133` | 1203 | Ricontrollato in questa revisione |
| Proposition 1.7.9 | 38 | `Petersen:135` | 1234 | Ricontrollato in questa revisione |
| Proposition 1.7.10 | 38 | `Petersen:136` | 1247 | Enunciato e prova verificati |
| Definition 1.7.11 | 38 | `ch1:unit052` | 1267 | Definizione verificata |
| Proposition 1.7.12 | 38 | `Petersen:137` | 1273 | Enunciato e prova verificati |
| Definition 1.7.13 | 39 | `ch1:unit054` | 1313 | Definizione verificata |
| Theorem 1.7.14 | 39 | `Petersen:142` | 1319 | Enunciato e prova verificati |
| Lemma 1.7.15 | 39 | `Petersen:144` | 1350 | Enunciato e prova verificati |
| Proposition 1.7.16 | 40 | `Petersen:145` | 1372 | Enunciato e prova verificati |
| Exercise 1.7.1 | 40 | `ch1:unit058` | 1392 | Enunciato verificato |
| Theorem 1.8.1 | 40 | `theorem:171` | 1415 | Enunciato verificato; prova conclusa dopo Theorem 1.8.9 |
| Definition 1.8.2 | 41 | `ch1:unit060` | 1423 | Definizione verificata |
| Lemma 1.8.3 | 41 | `ch1:unit061` | 1432 | Enunciato e prova verificati |
| Lemma 1.8.4 | 41 | `ch1:unit062` | 1481 | Enunciato e prova verificati |
| Lemma 1.8.5 | 42 | `lemma:175` | 1507 | Enunciato e prova verificati |
| Lemma 1.8.6 | 42 | `lemma:176` | 1523 | Enunciato e prova verificati |
| Lemma 1.8.7 | 43 | `lemma:177` | 1581 | Ricontrollato in questa revisione |
| Theorem 1.8.8 | 43 | `theorem:178` | 1603 | Enunciato e prova verificati |
| Theorem 1.8.9 | 45 | `theorem:179` | 1721 | Enunciato e prova verificati |
| Exercise 1.8.1 | 46 | `ch1:unit068` | 1768 | Enunciato verificato |
| Exercise 1.8.2 | 46 | `ch1:unit069` | 1776 | Enunciato verificato |
| Exercise 1.8.3 | 46 | `ch1:unit070` | 1792 | Enunciato verificato |
| Theorem 1.9.1 | 46 | `thm:NonunitalGelfand` | 1810 | Enunciato e prova verificati |
| Corollary 1.9.2 | 47 | `cor:NonunitalGelfand` | 1832 | Enunciato e prova verificati |
| Corollary 1.9.3 | 47 | `cor:NonunitalRealSpectrum` | 1852 | Ricontrollato in questa revisione |
| Exercise 1.9.1 | 47 | `ch1:unit073` | 1865 | Enunciato verificato |
| Exercise 1.9.2 | 47 | `ch1:unit074` | 1874 | Enunciato verificato |
| Lemma 1.10.1 | 48 | `ch1:unit075` | 1908 | Enunciato e prova verificati |
| Theorem 1.10.2 | 48 | `theorem:191` | 1936 | Enunciato e prova verificati |
| Definition 1.10.3 | 49 | `ch1:unit077` | 1978 | Definizione verificata |
| Exercise 1.10.1 | 49 | `ch1:unit078` | 1987 | Enunciato verificato |
| Exercise 1.10.2 | 49 | `ex:192` | 2000 | Enunciato verificato |
| Exercise 1.10.3 | 49 | `ch1:unit080` | 2012 | Enunciato verificato |
| Definition 1.11.1 | 50 | `ch1:unit081` | 2023 | Ricontrollato in questa revisione |
| Example 1.11.2 | 50 | `ch1:unit082` | 2041 | Esempio e giustificazione verificati |
| Theorem 1.11.3 | 50 | `theorem:1103` | 2045 | Enunciato e prova verificati |
| Theorem 1.11.4 | 51 | `ch1:unit084` | 2107 | Enunciato e prova verificati |
| Exercise 1.11.1 | 51 | `ch1:unit085` | 2124 | Ricontrollato in questa revisione |
