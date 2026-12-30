# Capitolo 1 — audit e correzioni successive

## Versione e portata

Sorgente: commit [`6712d42`](https://github.com/riccardo2323-cpu/C--Algebras/commit/6712d42c64bfa011e68f61d01cc077256ad7a4d4), blob `cbdf488366aec2704d3f7279f1eb5c04b533248c`.

Il capitolo contiene ora **87 ambienti numerati**, in **11 sezioni senza sottosezioni**, pp. **21–52**. L'audit integrale precedente e le correzioni C1-01–C1-07 sono documentati nella storia Git (`20f26f9`, sorgente `e0e0e60`). Il presente intervento verifica i nuovi rilievi dell'autore, i passaggi modificati e i loro raccordi: non è una nuova certificazione integrale dell'intero libro.

La precedente conclusione «nessun rilievo aperto» non aveva individuato la duplicazione della positività, l'uso ingiustificato del corner scalare nel lemma generale e il commento fuorviante sulla traccia. Questi rilievi sono fondati e ora corretti. Nessuno dei rilievi elencati sotto resta aperto.

Compilazione completa stabilizzata: **869 pagine**, senza errori, warning LaTeX, riferimenti indefiniti, overfull o underfull. Ispezionate le pagine 21–52 del PDF aggiornato. I localizzatori dell'inventario finale provengono dal sorgente e dal file AUX di questa compilazione.

## Correzioni successive all'audit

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
| Example 1.2.4 | 23 | `ch1:unit007` | 246 | Esempio e giustificazione verificati |
| Theorem 1.3.1 | 23 | `theorem:181` | 262 | Enunciato e prova verificati |
| Lemma 1.4.1 | 25 | `ch1:unit009` | 370 | Enunciato e prova verificati |
| Definition 1.4.2 | 25 | `ch1:unit010` | 396 | Definizione verificata |
| Remark 1.4.3 | 25 | `ch1:unit011` | 419 | Ricontrollato in questa revisione |
| Theorem 1.4.4 | 26 | `theorem:134` | 438 | Enunciato e prova verificati |
| Example 1.4.5 | 26 | `ex:UnilateralShiftSpectrum` | 464 | Ricontrollato in questa revisione |
| Theorem 1.4.6 | 27 | `theorem:135` | 507 | Enunciato e prova verificati |
| Theorem 1.4.7 | 27 | `theorem:136` | 542 | Ricontrollato in questa revisione |
| Corollary 1.4.8 | 27 | `cor:137` | 553 | Enunciato e prova verificati |
| Corollary 1.4.9 | 27 | `corollary:138` | 569 | Enunciato e prova verificati |
| Proposition 1.4.10 | 28 | `prop:UnitizationUnique` | 577 | Enunciato e prova verificati |
| Exercise 1.4.1 | 28 | `ch1:unit018` | 594 | Enunciato verificato |
| Exercise 1.4.2 | 28 | `ch1:unit019` | 608 | Enunciato verificato |
| Definition 1.5.1 | 29 | `ch1:unit020` | 674 | Definizione verificata |
| Lemma 1.5.2 | 29 | `lemma:142` | 677 | Enunciato e prova verificati |
| Lemma 1.5.3 | 30 | `ch1:unit022` | 707 | Enunciato e prova verificati |
| Lemma 1.5.4 | 30 | `lemma:144` | 722 | Ricontrollato in questa revisione |
| Lemma 1.5.5 | 30 | `ch1:unit024` | 747 | Enunciato e prova verificati |
| Theorem 1.5.6 | 30 | `theorem:146` | 760 | Enunciato e prova verificati |
| Proposition 1.5.7 | 31 | `ch1:unit026` | 795 | Enunciato e prova verificati |
| Definition 1.5.8 | 31 | `Petersen:118` | 817 | Definizione verificata |
| Corollary 1.5.9 | 31 | `corollary:149` | 826 | Ricontrollato in questa revisione |
| Lemma 1.5.10 | 32 | `lemma:125` | 848 | Enunciato e prova verificati |
| Corollary 1.5.11 | 32 | `corollary:1410` | 866 | Enunciato e prova verificati |
| Corollary 1.5.12 | 32 | `cor:FunctionalCalculusNaturality` | 878 | Enunciato e prova verificati |
| Theorem 1.5.13 | 32 | `theorem:184` | 895 | Enunciato e prova verificati |
| Corollary 1.5.14 | 33 | `Petersen:119` | 925 | Enunciato e prova verificati |
| Exercise 1.5.1 | 33 | `ex:142` | 949 | Enunciato verificato |
| Exercise 1.5.2 | 33 | `ch1:unit035` | 960 | Enunciato verificato |
| Exercise 1.5.3 | 34 | `ch1:unit036` | 977 | Enunciato verificato |
| Lemma 1.6.1 | 34 | `lemma:151` | 999 | Enunciato e prova verificati |
| Theorem 1.6.2 | 34 | `theorem:152` | 1015 | Enunciato e prova verificati |
| Theorem 1.6.3 | 35 | `theorem:153` | 1033 | Enunciato e prova verificati |
| Corollary 1.6.4 | 35 | `corollary:154` | 1048 | Enunciato e prova verificati |
| Exercise 1.6.1 | 35 | `ch1:unit041` | 1062 | Enunciato verificato |
| Lemma 1.7.1 | 35 | `lemma:161` | 1074 | Enunciato e prova verificati |
| Lemma 1.7.2 | 36 | `lemma:162` | 1104 | Enunciato e prova verificati |
| Proposition 1.7.3 | 36 | `prop:163` | 1125 | Enunciato e prova verificati |
| Lemma 1.7.4 | 36 | `lemma:164` | 1140 | Enunciato e prova verificati |
| Theorem 1.7.5 | 37 | `theorem:165` | 1162 | Enunciato e prova verificati |
| Corollary 1.7.6 | 37 | `ch1:unit047` | 1185 | Enunciato e prova verificati |
| Lemma 1.7.7 | 37 | `Petersen:131` | 1202 | Ricontrollato in questa revisione |
| Theorem 1.7.8 | 38 | `Petersen:133` | 1236 | Ricontrollato in questa revisione |
| Proposition 1.7.9 | 38 | `Petersen:135` | 1267 | Ricontrollato in questa revisione |
| Proposition 1.7.10 | 38 | `Petersen:136` | 1280 | Enunciato e prova verificati |
| Definition 1.7.11 | 38 | `ch1:unit052` | 1289 | Definizione verificata |
| Proposition 1.7.12 | 38 | `Petersen:137` | 1295 | Enunciato e prova verificati |
| Definition 1.7.13 | 39 | `ch1:unit054` | 1335 | Definizione verificata |
| Theorem 1.7.14 | 39 | `Petersen:142` | 1341 | Enunciato e prova verificati |
| Lemma 1.7.15 | 40 | `Petersen:144` | 1372 | Enunciato e prova verificati |
| Proposition 1.7.16 | 40 | `Petersen:145` | 1394 | Enunciato e prova verificati |
| Exercise 1.7.1 | 40 | `ch1:unit058` | 1414 | Enunciato verificato |
| Theorem 1.8.1 | 41 | `theorem:171` | 1437 | Enunciato verificato; prova conclusa dopo Theorem 1.8.9 |
| Definition 1.8.2 | 41 | `ch1:unit060` | 1445 | Definizione verificata |
| Lemma 1.8.3 | 41 | `ch1:unit061` | 1453 | Enunciato e prova verificati |
| Lemma 1.8.4 | 42 | `ch1:unit062` | 1502 | Enunciato e prova verificati |
| Lemma 1.8.5 | 42 | `lemma:175` | 1528 | Enunciato e prova verificati |
| Lemma 1.8.6 | 42 | `lemma:176` | 1544 | Enunciato e prova verificati |
| Lemma 1.8.7 | 43 | `lemma:177` | 1592 | Ricontrollato in questa revisione |
| Theorem 1.8.8 | 43 | `theorem:178` | 1614 | Enunciato e prova verificati |
| Theorem 1.8.9 | 45 | `theorem:179` | 1729 | Enunciato e prova verificati |
| Exercise 1.8.1 | 46 | `ch1:unit068` | 1771 | Enunciato verificato |
| Exercise 1.8.2 | 46 | `ch1:unit069` | 1779 | Enunciato verificato |
| Exercise 1.8.3 | 46 | `ch1:unit070` | 1795 | Enunciato verificato |
| Theorem 1.9.1 | 47 | `thm:NonunitalGelfand` | 1813 | Enunciato e prova verificati |
| Corollary 1.9.2 | 47 | `cor:NonunitalGelfand` | 1835 | Enunciato e prova verificati |
| Corollary 1.9.3 | 47 | `cor:NonunitalRealSpectrum` | 1855 | Ricontrollato in questa revisione |
| Exercise 1.9.1 | 47 | `ch1:unit073` | 1868 | Enunciato verificato |
| Exercise 1.9.2 | 47 | `ch1:unit074` | 1873 | Enunciato verificato |
| Lemma 1.10.1 | 48 | `ch1:unit075` | 1910 | Enunciato e prova verificati |
| Theorem 1.10.2 | 49 | `theorem:191` | 1937 | Enunciato e prova verificati |
| Definition 1.10.3 | 49 | `ch1:unit077` | 1978 | Definizione verificata |
| Exercise 1.10.1 | 50 | `ch1:unit078` | 1987 | Enunciato verificato |
| Exercise 1.10.2 | 50 | `ex:192` | 2000 | Enunciato verificato |
| Exercise 1.10.3 | 50 | `ch1:unit080` | 2012 | Enunciato verificato |
| Definition 1.11.1 | 50 | `ch1:unit081` | 2023 | Ricontrollato in questa revisione |
| Example 1.11.2 | 50 | `ch1:unit082` | 2041 | Esempio e giustificazione verificati |
| Theorem 1.11.3 | 50 | `theorem:1103` | 2045 | Enunciato e prova verificati |
| Theorem 1.11.4 | 52 | `ch1:unit084` | 2106 | Enunciato e prova verificati |
| Exercise 1.11.1 | 52 | `ch1:unit085` | 2123 | Ricontrollato in questa revisione |
