# Audit del capitolo 5 — The Noncommutative Torus

## Versione, perimetro e verdetto

**Stato: AUDIT COMPLETO CON RILIEVI. Il capitolo non è stato modificato.**

- Commit esaminato: [30a6b358da7a237946bc427bab543fa3336f8d4a](https://github.com/riccardo2323-cpu/C--Algebras/commit/30a6b358da7a237946bc427bab543fa3336f8d4a).
- Blob di `C_-algebras.tex`: `22fe1f5f9d1643682c63a1fd579f115344b91851`.
- Sorgente: righe **7481–7920**. PDF corrente: **891 pagine**; capitolo 5 alle **pp. 135–140**, numerazione stampata coincidente con quella del visualizzatore.
- Quattro sezioni, **13 unità numerate e 9 ambienti di dimostrazione**, nessun esercizio. Letti integralmente anche introduzioni, definizioni non numerate e costruzione della media di gauge.
- Nessuna modifica locale al TeX all'inizio o alla fine del controllo. I sei PDF non tracciati già presenti in Biblio non sono parte dell'intervento.

Gli enunciati esaminati sono corretti, con le convenzioni precisate sotto.
**Il capitolo non soddisfa però ancora la regola delle dimostrazioni interne:**
esistenza dell'algebra universale e semplicità irrazionale sono rinviate alle
fonti; due ulteriori fatti standard sono usati senza la breve giustificazione
interna necessaria. Non ho trovato un errore nei segni del prodotto incrociato
o nella prova della traccia fedele. Il problema principale è la catena delle
dimostrazioni, non la verità dei risultati.

## Fonti effettivamente confrontate

- **D:** K. R. Davidson, *C*-Algebras by Example*, AMS, 1996. Introduzione a
  VI.1, pp. **166–167**: costruzione universale e azione di gauge;
  Theorem VI.1.1 e Corollary VI.1.2, pp. **167–169**: medie, fedeltà e traccia;
  Proposition VI.1.3 e Theorem VI.1.4, p. **169**: unicità e semplicità;
  apertura di VI.2, p. **170**: confronto con il toro commutativo;
  Example VIII.1.1, pp. **218–219**: identificazione col prodotto incrociato.
  PDF locale `Biblio/736995336-C-algebras-by-example.pdf`; corrispondenti
  pagine PDF 181–185 e 233–234. Letti i passaggi completi e controllate
  visivamente le formule nelle scansioni, non soltanto il testo estratto.
- **R:** M. A. Rieffel, *C*-algebras associated with irrational rotations*,
  Pacific J. Math. 93 (1981), **p. 415**, seconda pagina del PDF locale.
  Questa pagina definisce il modello dinamico, dà la formula della traccia
  e ricorda semplicità e unicità come fatti già noti: **non ne contiene le
  dimostrazioni**. Il rinvio è utile storicamente, non sostituisce D VI.1.
- **W:** per il rinvio a Williams 2007 è stato verificato
  l'[indice ufficiale dell'edizione a stampa](https://math.dartmouth.edu/~dana/cpcsa/surv-134-toc.pdf):
  §2.2 *Covariant Representations*, §2.3 *The Crossed Product*, §2.6
  *Universal Property*. Sono sezioni pertinenti, non numeri inventati.
  Non si dichiara qui un confronto integrale di quelle sezioni dell'edizione
  2007: la prova specifica è confrontata direttamente con D VIII.1.1 e con
  il capitolo 4 del libro. Il draft Williams 2006 in Biblio resta un'edizione
  distinta. Nessuna fonte indispensabile manca per le correzioni proposte.

**Dizionario dei segni.** Davidson usa `U_D V_D = exp(2πiθ) V_D U_D`;
il libro usa `VU = exp(2πiθ) UV`. La traduzione è
`U_D = U`, `V_D = V*`. Nel prodotto incrociato per la rotazione inversa
l'implementante W corrisponde quindi a **V***, non a V. Questa traduzione
è effettivamente rispettata nella prova del Theorem 5.2.1 e nel richiamo
successivo del capitolo 13. Le fasi del prodotto dei monomi e delle
coniugazioni sono state ricalcolate nella convenzione del libro.

## Rilievi e correzioni proposte

### C5-01 — Esistenza universale citata ma non costruita

**Definition 5.1.2 e Remark 5.1.3, p. 135**, soprattutto
[righe 7519–7524](https://github.com/riccardo2323-cpu/C--Algebras/blob/30a6b358da7a237946bc427bab543fa3336f8d4a/C_-algebras.tex#L7519).
Categoria: prova mancante; priorità alta, rilievo certo.

La proprietà universale è formulata correttamente. La frase «follows from
the standard construction» non dimostra però l'esistenza e la non nullità
dell'oggetto. Theorem 5.2.1 usa già la proprietà universale di Aθ per
costruire la prima mappa: nella forma attuale non è una costruzione autonoma
che colmi retroattivamente questa omissione.

**Correzione consigliata:** conservare la scelta del libro di partire dai
generatori e riportare la costruzione di D, pp. 166–167, espandendo il punto
insiemistico. Le rappresentazioni cicliche di un'algebra generata da due
unitari sono separabili; si possono quindi scegliere le coppie su spazi
modello di dimensione finita o numerabile, formando un insieme. La somma
diretta delle coppie irriducibili ha generatori limitati di norma uno.
Il Lemma 2.4.7, applicato a `p(u,v)*p(u,v)`, giustifica il confronto delle
norme dei polinomi e l'estensione della mappa universale. Non applicarlo
direttamente a un polinomio non autoaggiunto: nel libro il lemma è enunciato
per elementi autoaggiunti.

La consistenza delle relazioni per ogni θ si verifica già su ℓ²(Z): con
λ = exp(2πiθ), porre `u e_k = λ^(-k)e_k` e `v e_k = e_(k+1)`.
Allora `vu = λuv`. Unicità dell'oggetto e delle mappe segue controllando
le composizioni sui generatori. Non occorre importare una teoria generale
di tutte le algebre universali.

### C5-02 — La semplicità non ha una dimostrazione interna

**Theorem 5.3.3, p. 138**, etichetta `thm:IrrationalTorusSimple`,
[righe 7734–7740](https://github.com/riccardo2323-cpu/C--Algebras/blob/30a6b358da7a237946bc427bab543fa3336f8d4a/C_-algebras.tex#L7734).
Categoria: prova mancante e descrizione inesatta dell'argomento della fonte;
priorità alta, rilievo certo.

L'ambiente Proof contiene soltanto due citazioni. D VI.1.4 prova il risultato
mediante medie di coniugazioni e traccia fedele, **non** come conseguenza
immediata della realizzazione come prodotto incrociato. La sola
realizzazione vale anche per θ razionale e non implica semplicità.
Rieffel p. 415 richiama il risultato, senza provarlo.

**Raccordo consigliato:** collocare la costruzione della traccia prima
della semplicità, senza duplicarla. Seguire D VI.1.1–VI.1.4, conservando
gli attuali calcoli corretti della traccia. Per le medie

\[
 M_N^U(a)=\frac1{2N+1}\sum_{j=-N}^N U^jaU^{-j},\qquad
 M_N^V(a)=\frac1{2N+1}\sum_{j=-N}^N V^jaV^{-j},
\]

le fasi sui monomi sono rispettivamente `exp(-2πiθjn)` e
`exp(2πiθjm)`. Per θ irrazionale le somme geometriche danno i limiti
`δ_(n,0) U^m` e `δ_(m,0) V^n`. Le medie sono contrazioni, quindi la
convergenza in norma si estende dai polinomi a ogni elemento. I limiti
ΦU e ΦV preservano ogni ideale chiuso e la loro composizione è la media
E del §5.4. Se `0 ≠ a ∈ I_+`, la fedeltà dà
`E(a) = τ(a)1 ∈ I` con `τ(a)>0`; dunque `1 ∈ I` e `I=Aθ`.
Questa chiude la prova con gli strumenti disponibili, dopo il riordino.

La lacuna è effettivamente usata a valle: i richiami espliciti alle
righe 39187 e 39843 deducono rispettivamente fedeltà di una rappresentazione
e pienezza del modulo dalla semplicità. Non sono nuovi controesempi a quei
risultati, ma ne manca al momento questa dipendenza interna.

### C5-03 — Universalità del toro commutativo assunta nel passo inverso

**Proposition 5.3.1, pp. 137–138**, frase «Conversely, C(T²) is the
universal…», [righe 7688–7696](https://github.com/riccardo2323-cpu/C--Algebras/blob/30a6b358da7a237946bc427bab543fa3336f8d4a/C_-algebras.tex#L7688).
Categoria: dipendenza da espandere; priorità media, rilievo certo.

Il fatto è vero, ma non è stato dimostrato precedentemente nella forma
usata. Il calcolo funzionale per un solo elemento normale non basta come
rinvio implicito al calcolo congiunto. Non è un errore dell'enunciato né
una ragione per cambiare il modello del toro.

Il passo si completa con il Theorem 1.5.6 già provato. Per due unitari
commutanti u,v, l'algebra `B=C*(1,u,v)` è commutativa. Sul suo spazio dei
caratteri X la mappa continua `χ ↦ (χ(u),χ(v))` prende valori in T².
Il pullback `f ↦ [χ ↦ f(χ(u),χ(v))]`, seguito dall'inverso della trasformata
di Gelfand, è l'omomorfismo richiesto `C(T²) → B`. È unico perché le due
coordinate e i loro aggiunti generano C(T²), per Stone–Weierstrass.
Applicarlo a U,V fornisce Ψ senza assumere la conclusione universale.
Il confronto con D p. 170 conferma il risultato; il dettaglio interno
va espanso dal Gelfand già disponibile, non attribuito come prova scritta
per esteso in quella pagina di Davidson.

### C5-04 — Centro di un'algebra semplice: manca il breve lemma generale

**Proposition 5.3.2 e Corollary 5.3.4, p. 138**, etichetta
`prop:rationalTheta` per la proposizione,
[righe 7730–7749](https://github.com/riccardo2323-cpu/C--Algebras/blob/30a6b358da7a237946bc427bab543fa3336f8d4a/C_-algebras.tex#L7730).
Categoria: dipendenza breve non esplicitata; priorità media.

Il centro scalare di una C*-algebra semplice unitaria non nulla è usato
due volte. Il capitolo 1 dimostra il caso delle matrici e il capitolo 2
contiene gli ingredienti generali, ma non ho trovato prima del capitolo 5
l'enunciato con questa giustificazione completa.

Si può inserirla una sola volta prima della Proposition 5.3.2: il
Lemma 2.4.7 applicato a 1 dà una rappresentazione irriducibile non nulla π.
La semplicità rende `ker π=0`. Per z positivo e centrale, π(z) è scalare
per Proposition 2.3.12; per iniettività lo è anche z. Ogni elemento
centrale è combinazione lineare di quattro elementi centrali positivi,
tramite parti reale/immaginaria e calcolo funzionale. Dunque `Z(A)=C1`.
È una conseguenza breve di risultati già provati, non una nuova teoria
da importare. Il successivo argomento di gauge che esclude `U^q ∈ C1`
è corretto, anche per q=1; esplicitare `p∈Z`, `q≥1`.

### C5-05 — Citazioni, prosa e presentazione locale

Categoria: fonte/notazione/lingua/impaginazione; priorità bassa, senza
conseguenze sugli enunciati.

- **Theorem 5.2.1, pp. 136–137, righe 7552 e 7617:** «Let z in» va
  corretto; «coordinate function» è più preciso di «identity function»,
  benché la formula `z(λ)=λ` sia inequivocabile. `id` nelle composizioni
  va scritto `\operatorname{id}`. Citare direttamente D Example VIII.1.1
  per la prova concreta; il rinvio generale a Williams non è falso.
- **Definition 5.1.1, p. 135, riga 7495:** «Let θ in R» → «Let θ∈R».
  Dichiarare B unitaria rende esplicito l'ambiente dei due unitari.
- **Proposition 5.3.2 e Corollary 5.3.4, p. 138, righe 7726–7749:**
  uniformare «center» a «centre». «A simple ... has trivial center,
  therefore ...» contiene una comma splice: separare le proposizioni.
- **Proposition 5.2.2, p. 137, e §5.4, pp. 139–140:** precisare i
  localizzatori Davidson: pp. 166–167 per gauge; VI.1.1–VI.1.3 per medie,
  fedeltà e traccia. Rieffel p. 415 può restare come contesto storico.
  In §5.4 la media unica su T² è il prodotto delle due medie di D per
  Fubini: è una presentazione coerente, non una prova radicalmente diversa.
  La fedeltà per ogni θ è dimostrata dal testo; le medie *interne* e
  l'unicità della traccia richiedono invece l'irrazionalità.
- **Theorem 5.2.1, pp. 136–137, e Proposition 5.3.1, pp. 137–138:**
  l'eccesso di display separati spezza le definizioni delle mappe prima
  delle formule sui generatori. Raggruppare mappa e valori in un unico
  blocco e tenere unita la breve definizione. Tutte le sei pagine sono
  state viste: non emergono formule tagliate lateralmente o sovrapposte.
  Questa è una revisione locale di leggibilità, non una richiesta di
  margini o caratteri diversi.

## Inventario completo

I numeri sono letti nel PDF corrente; le righe indicano l'inizio
dell'ambiente nel blob sopra fissato. «Corretto» riguarda il risultato
locale, subordinatamente all'esistenza universale C5-01, e non significa
che il capitolo sia già stato corretto.

| Unità PDF | Pagina | Riga | Contenuto, fonte e giudizio |
|---|---:|---:|---|
| Definition 5.1.1 | 135 | 7494 | Coppia θ-commutante; D VI.1, con V_D=V*. C5-05. |
| Definition 5.1.2 | 135 | 7502 | Proprietà universale corretta; esistenza C5-01. |
| Remark 5.1.3 | 135 | 7519 | Costruzione universale rinviata a D pp. 166–167. C5-01. |
| Remark 5.1.4 | 136 | 7526 | Commutatività per θ=0; conseguenza corretta dei generatori. |
| Theorem 5.2.1 | 136 | 7539 | `theorem:noncommutativeTorusCrossedProduct`; D VIII.1.1. Entrambe le mappe e i segni corretti; C5-01, C5-05. |
| Proposition 5.2.2 | 137 | 7620 | `prop:gaugeAction`; D p. 167. Inversa, legge di gruppo, continuità corretti. |
| Proposition 5.3.1 | 137 | 7663 | A0=C(T²); D p. 170 e Gelfand interno. C5-03. |
| Proposition 5.3.2 | 138 | 7705 | `prop:rationalTheta`; argomento centrale/gauge corretto; C5-04, C5-05. |
| Theorem 5.3.3 | 138 | 7734 | `thm:IrrationalTorusSimple`; D VI.1.4. Prova assente: C5-02. |
| Corollary 5.3.4 | 138 | 7741 | Centro scalare; dipende da C5-02 e C5-04. |
| Proposition 5.4.1 | 139 | 7791 | `prop:uniqueFourierPolynomial`; estrazione dei caratteri, unicità corretta per ogni θ. |
| Theorem 5.4.2 | 140 | 7830 | `thm:canonicalTraceRotationAlgebra`; D VI.1.1–VI.1.2. Positività, normalizzazione, tracialità e fedeltà corrette. |
| Corollary 5.4.3 | 140 | 7885 | `cor:uniqueTraceIrrationalRotation`; D VI.1.3. Argomento sui monomi corretto. |

Controllata anche la prosa non numerata del §5.4 (righe 7769–7789 e
7813–7828): definizione di Aθ calligrafica, P_(k,l), E, τ e misura di Haar.
La norma-integrabilità deriva da continuità e compattezza, usando
Theorem A.10.2. Positività della media usa la chiusura del cono positivo;
la sua immagine scalare segue dalla densità dei polinomi. Nella prova di
fedeltà, Haar ha supporto pieno e gli stati separano gli elementi positivi.
Questi ingredienti sono disponibili nei capitoli 1–3 e nell'appendice A;
non occorre ricrearli nel capitolo 5.

## Controllo avverso e dipendenze

- θ=0: i monomi restano indipendenti in C(T²), la traccia canonica è
  l'integrazione di Haar e resta fedele; l'unicità della traccia fallisce,
  correttamente esclusa dall'ipotesi del Corollary 5.4.3.
- θ=p/q, incluso q=1 e p negativo: la centralità di U^q non implica
  `U^q=1`. Il gauge esclude che sia scalare. Non si confonde il toro
  razionale con una singola rappresentazione matriciale.
- Per tutti gli interi m,n,p,q, la fase del prodotto è `exp(2πiθnp)`;
  nel termine costante di entrambi gli ordini è `exp(-2πiθmn)`.
  L'aggiunto del monomio riordinato è
  `(U^m V^n)* = exp(2πiθmn) U^(-m)V^(-n)`:
  i termini diagonali di a*a hanno coefficiente `|a_(m,n)|²`.
- La fedeltà sui soli polinomi non è usata come prova della fedeltà sul
  completamento: il testo dà correttamente un argomento separato mediante
  tutti gli stati. Non occorre assumere la semplicità per costruire τ,
  quindi il riordino proposto in C5-02 non crea una circolarità.
- Tutti i richiami alle sette etichette del capitolo sono stati cercati e
  letti nel contesto: capitoli 13, 14, 36, 46, 47, 70 e 71. Verificato anche
  il richiamo non etichettato alla proiezione Fourier nel capitolo 36.
  Le convenzioni dei richiami sono compatibili; quelli alla semplicità
  ereditano C5-02. Questo non è un audit completo dei capitoli successivi.

## Esito operativo

Le fonti necessarie sono disponibili. Si può correggere il capitolo senza
modificare le convenzioni del toro: costruzione universale da Davidson,
due brevi raccordi da Gelfand e Schur già interni, traccia prima della
semplicità e prova di Davidson sulle medie interne. Conservare le etichette
per non rompere i rinvii successivi. La fase di correzione dovrà essere
seguita da ricompilazione, controllo delle nuove pagine e aggiornamento
dei localizzatori di questo rapporto.

Questo audit non ha cambiato il TeX né il PDF e non dichiara una nuova
compilazione: esamina il PDF di 891 pagine generato dall'action e già
sincronizzato con il sorgente. Nessun controllo matematico richiesto per
questo capitolo è lasciato come campione o demandato a una fonte mancante.
