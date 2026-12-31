# Capitolo 5 — correzione e ricontrollo completo

**Stato: CORRETTO E RICONTROLLATO. C5-01–C5-05 sono chiusi.**

## Versione e perimetro

- Sorgente e PDF: commit [7b6595fa2ed5f23a595d6dceacf2eedf25054bae](https://github.com/riccardo2323-cpu/C--Algebras/commit/7b6595fa2ed5f23a595d6dceacf2eedf25054bae).
- Blob TeX: `e7e1e679c3062391d89eae97552503acc774c7c7`.
- Capitolo: righe **7481–8007**, pp. **135–141** del PDF di **893 pagine**. La pagina 142 è il verso bianco prima del capitolo 6; numerazione stampata e del visualizzatore coincidono.
- Quattro sezioni, **15 unità numerate e 12 dimostrazioni**. Riletti integralmente enunciati, prove e prosa intermedia dopo le modifiche.
- Il rapporto originario con i rilievi è conservato nel commit `5608e9c`. Il presente rapporto lo sostituisce e usa i nuovi numeri del PDF.

La parte precedente e quella successiva del TeX sono identiche alla versione
prima della correzione. Sono conservate tutte le sette etichette originarie
del capitolo; le tre nuove etichette identificano i lemmi/proposizioni aggiunti.
Le sei fonti PDF non tracciate già presenti in Biblio non sono state incluse.

## Correzioni e confronto con le fonti

### C5-01 — Esistenza universale: chiuso

**Proposition 5.1.3, pp. 135–136**, `prop:UniversalTorusExistence`,
[riga 7519](https://github.com/riccardo2323-cpu/C--Algebras/blob/7b6595fa2ed5f23a595d6dceacf2eedf25054bae/C_-algebras.tex#L7519).

Sostituito il remark che si limitava a citare la costruzione con una prova
completa. Fonte: **Davidson, C*-Algebras by Example, pp. 166–167**,
scansioni corrispondenti alle pagine PDF 181–182. Conservati modello
concreto, somma diretta delle coppie irriducibili, confronto delle norme,
estensione della sostituzione e unicità.

Espansioni necessarie: la famiglia è un insieme di coppie su spazi modello
finiti o separabili; la separabilità segue dalla generazione mediante due
unitari e dalla ciclicità delle rappresentazioni irriducibili (Proposition
2.3.11). Il Lemma 2.4.7 viene applicato ad a*a, non al polinomio a, perché
nel libro è enunciato per elementi autoaggiunti. Sono esplicite la non
nullità, la limitatezza delle somme e la buona definizione della mappa.

Il modello usa la traslazione t -> t+theta, inversa di quella di Davidson:
vu = exp(2 pi i theta) uv, come nel libro. La costruzione vale anche per
theta razionale; questa estensione rispetto al contesto irrazionale della
fonte è esplicitata e ogni passaggio è verificato senza irrazionalità.

### C5-02 — Traccia, medie interne e semplicità: chiuso

**Theorem 5.3.2, p. 139; Lemma 5.3.3, pp. 139–140; Corollary 5.3.4,
p. 140; Theorem 5.4.4, p. 141**.
Etichette: `thm:canonicalTraceRotationAlgebra`, `lem:TorusInnerAverages`,
`cor:uniqueTraceIrrationalRotation`, `thm:IrrationalTorusSimple`.
[Prova di semplicità, riga 7980](https://github.com/riccardo2323-cpu/C--Algebras/blob/7b6595fa2ed5f23a595d6dceacf2eedf25054bae/C_-algebras.tex#L7980).

Fonte: **Davidson VI.1.1–VI.1.4, pp. 167–169**, lette anche nelle scansioni
(PDF 182–184). La traccia precede ora la semplicità, come richiede la prova.
La prova già completa della traccia fedele è conservata. La media su T²
è il prodotto delle due medie circolari della fonte; la norma-integrabilità
richiama Theorem A.10.2. L'irrazionalità interviene solo nelle medie interne
e nell'unicità, non nella costruzione/fedeltà della traccia canonica.

Il nuovo lemma sviluppa le due fasi di coniugazione, il limite delle somme
geometriche, l'estensione in norma dai polinomi tramite la contrattività,
la composizione uguale a E e la preservazione degli ideali chiusi.
L'unicità della traccia usa ora queste medie, esattamente secondo VI.1.3;
è un riordino per condividere l'argomento della fonte, non una nuova prova
attribuita a Davidson. La semplicità è provata con a=x*a nonzero nell'ideale:
E(a)=tau(a)1 appartiene all'ideale e tau(a)>0 implica che vi appartenga 1.

**Rieffel 1981, p. 415**, seconda pagina del PDF locale, è stato ricontrollato:
è conservato come riferimento alla formula della traccia, non come fonte
di una dimostrazione di semplicità che quella pagina non contiene.

### C5-03 — Toro commutativo: chiuso

**Proposition 5.4.1, pp. 140–141**, [riga 7887](https://github.com/riccardo2323-cpu/C--Algebras/blob/7b6595fa2ed5f23a595d6dceacf2eedf25054bae/C_-algebras.tex#L7887).

La proprietà universale di C(T²) è ora dimostrata usando il Gelfand interno
(Theorem 1.5.6): per B=C*(1,u,v) commutativa, si costruisce la mappa continua
chi -> (chi(u),chi(v)) dal suo spazio dei caratteri a T² e si prende il
pullback seguito dall'inverso di Gelfand. Si verifica il valore sulle due
coordinate; Stone–Weierstrass dà l'unicità. Le due mappe per A0 sono inverse
sui generatori. **Davidson p. 170** conferma il risultato; il dettaglio
del pullback è un'espansione dai risultati interni, non una prova scritta
per esteso in quella pagina della fonte.

### C5-04 — Centro scalare: chiuso

**Lemma 5.4.2, p. 141**, `lem:SimpleUnitalScalarCentre`,
[riga 7931](https://github.com/riccardo2323-cpu/C--Algebras/blob/7b6595fa2ed5f23a595d6dceacf2eedf25054bae/C_-algebras.tex#L7931).
Applicazioni: **Proposition 5.4.3 e Corollary 5.4.5**, stessa pagina.

Dimostrazione interna esplicita: Lemma 2.4.7 applicato a 1 dà una
rappresentazione irriducibile nonzero; semplicità rende nullo il nucleo;
Proposition 2.3.12 rende scalari gli operatori positivi nel commutante.
Si passa ai centrali generali mediante parti reale/immaginaria e positive/
negative. Questi due risultati del capitolo 2 sono stati riletti, comprese
le ipotesi e le prove: non si invoca un lemma esterno non dimostrato.
Il caso razionale specifica p intero e q positivo e usa il gauge per
escludere che U^q sia scalare, senza confondere U^q centrale con U^q=1.

### C5-05 — Citazioni e presentazione: chiuso

**Definition 5.1.1, p. 135; Theorem 5.2.1 e Proposition 5.2.2, p. 137;
§5.3, pp. 138–140; §5.4, pp. 140–141.**

Corretti grammatica, ambiente unitario e grafia britannica centre.
Le definizioni delle mappe nel prodotto incrociato e nel toro commutativo
sono raggruppate con i valori sui generatori. La funzione z è chiamata
coordinate function; è esplicita la restrizione di f allo spettro di U.
Le composizioni inverse sono controllate sui generatori.

Fonte concreta del prodotto incrociato: **Davidson Example VIII.1.1,
pp. 218–219** (PDF 233–234). La formula sulla scansione è stata confrontata
con il testo: Davidson usa U_D V_D = exp(2 pi i theta) V_D U_D;
il libro usa U_D=U, V_D=V*. L'implementante W corrisponde quindi a V*.
La prova vale per ogni theta, come dichiarato; non assume che una singola
rappresentazione razionale sia fedele. Il generico rimando a Williams è
sostituito con quello alla prova concreta di Davidson.

## Inventario del PDF corretto

| Unità | Pagina | Riga TeX | Controllo |
|---|---:|---:|---|
| Definition 5.1.1 | 135 | 7494 | Coppia theta-commutante; algebra ambiente unitaria. |
| Definition 5.1.2 | 135 | 7502 | Proprietà universale, seguita dalla costruzione. |
| Proposition 5.1.3 | 135–136 | 7519 | Davidson pp. 166–167; prova completa e ampliata. |
| Remark 5.1.4 | 136 | 7586 | Commutatività per theta=0. |
| Theorem 5.2.1 | 137 | 7599 | Davidson VIII.1.1; mappe e convenzioni controllate. |
| Proposition 5.2.2 | 137 | 7657 | Davidson p. 167; inversa, gruppo e continuità. |
| Proposition 5.3.1 | 138 | 7716 | Ortogonalità dei caratteri e unicità dei coefficienti. |
| Theorem 5.3.2 | 139 | 7755 | Davidson VI.1.1–2; positività, tracialità e fedeltà. |
| Lemma 5.3.3 | 139–140 | 7810 | Davidson VI.1.1; convergenza in norma e ideali. |
| Corollary 5.3.4 | 140 | 7861 | Davidson VI.1.3; unicità mediante medie interne. |
| Proposition 5.4.1 | 140–141 | 7887 | Davidson p. 170; proprietà universale provata da Gelfand. |
| Lemma 5.4.2 | 141 | 7931 | Conseguenza interna di Lemma 2.4.7 e Proposition 2.3.12. |
| Proposition 5.4.3 | 141 | 7951 | Centralità e gauge; q=1 incluso. |
| Theorem 5.4.4 | 141 | 7980 | Davidson VI.1.4; nessun rinvio sostitutivo della prova. |
| Corollary 5.4.5 | 141 | 7996 | Semplicità e lemma del centro. |

## Secondo controllo matematico e dipendenze

- Universalità: nonzero modello per ogni theta; insieme di spazi modello;
  somme limitate; rappresentazioni unitarie non degeneri; norm comparison
  su a*a; indipendenza dall'espressione polinomiale; estensione e unicità.
- Fasi: coniugazione con U^j dà exp(-2 pi i theta j n); con V^j dà
  exp(2 pi i theta j m). La moltiplicazione dei monomi dà exp(2 pi i theta n p).
  Le fasi della traccia nei due ordini coincidono sul termine costante.
- Estensione delle medie: convergenza prima sui polinomi, poi Cauchy in
  norma per ogni elemento; nessuna convergenza uniforme in frequenza assunta.
  La preservazione degli ideali usa chiusura in norma, non invarianza sotto
  l'intero gauge, che sarebbe una diversa ipotesi.
- theta=0 e theta razionale: la traccia canonica resta fedele; l'eliminazione
  dei modi tramite medie interne e l'unicità non sono estese a questi casi.
  La non semplicità razionale vale anche per q=1 e p negativo.
- Fedeltà: la prova sul completamento usa tutti gli stati e la continuità
  della loro funzione sull'orbita di gauge; non deduce la fedeltà globale
  dal solo calcolo sui polinomi. Haar ha supporto pieno.
- Centro: ipotesi nonzero e unitaria esplicite; si usa Schur per operatori
  positivi e si giustifica il passaggio a elementi centrali arbitrari.
- Ricercati e riletti i richiami esterni alle etichette nei capitoli 13, 14,
  36, 46, 47, 70 e 71. Restano compatibili; i richiami alla semplicità hanno
  ora la dipendenza interna che mancava. Ciò non equivale a un nuovo audit
  integrale di quei capitoli. Nessun rinvio letterale ai vecchi numeri del
  capitolo 5 richiede correzione.

## Verifica editoriale e compilazione

Compilazione integrale con pdflatex/MiKTeX, ripetuta fino a stabilizzazione
di indice e riferimenti: **893 pagine**, nessun errore, warning, riferimento
o citazione indefiniti, overfull o underfull nel log finale.
Tutte le pagine 135–142 sono state renderizzate e viste; nessuna formula
tagliata o sovrapposizione. La pagina 142 è volutamente bianca per l'inizio
del capitolo successivo sulla pagina dispari.

Le prove sono state confrontate con le fonti disponibili e ricontrollate
separatamente nei passaggi sopra elencati. Non restano rilievi aperti nel
perimetro C5-01–C5-05. Questo giudizio riguarda il capitolo corretto e i
suoi raccordi verificati, non una certificazione formale dell'intero libro.
