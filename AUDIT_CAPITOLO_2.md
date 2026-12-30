# Audit completo — Capitolo 2, Functionals and representations

## Versione, perimetro e verdetto

- Sorgente esaminata: commit [`141e85704cb62e0fafbb5966f493a1d91eaa1ad2`](https://github.com/riccardo2323-cpu/C--Algebras/commit/141e85704cb62e0fafbb5966f493a1d91eaa1ad2).
- File `C_-algebras.tex`, blob `0678270bba73961061d4a9327dc0d4351a963b0a`, righe **2133–2933**, label di capitolo `Petersen:chapter3`.
- PDF ricompilato da questa sorgente: **pp. 53–67**, p. 68 bianca; 869 pagine complessive. Numeri di pagina stampati, non una stima dalle righe.
- Copertura: **44 unità numerate**, tutte le prove presenti, tutti i sette esercizi, introduzioni, osservazioni non numerate e dipendenze impiegate. Inventario completo sotto. Nessun campionamento di sole proposizioni principali.
- Il capitolo 2 non è stato modificato. Le sole modifiche TeX del commit riguardano i tre dettagli del capitolo 1 richiesti dall'autore; il rapporto del capitolo 1 è stato eliminato su sua richiesta.

**Verdetto:** il capitolo contiene teoria standard valida, ma **non soddisfa ancora il requisito del libro di una trattazione completa e autonoma**. Ci sono errori locali nelle prove, tre enunciati senza prova, una convenzione di irriducibilità che rende falso un esercizio, dipendenze importate senza il loro contesto e duplicazioni. Non ho trovato una confutazione dei grandi teoremi GNS, Jordan o Gelfand–Naimark; questo non rende accettabili le lacune delle loro dimostrazioni attuali.

Le segnalazioni distinguono errore effettivo, formulazione ambigua, prova da completare e revisione editoriale. «Controllato» nell'inventario significa esaminato, non certificato senza riserve: i codici rimandano alle riserve precise. Una compilazione senza warning non verifica la matematica.

## Fonti effettivamente consultate

Le pagine indicate sono quelle stampate nelle fonti. I PDF locali sono stati letti anche visivamente nei passaggi matematici rilevanti; Murphy è una scansione senza testo estraibile utile.

| Sigla | Fonte e localizzatori | Uso nel controllo |
|---|---|---|
| P | G. K. Pedersen, *C*-Algebras and Their Automorphism Groups*, seconda edizione, 2018: §§3.1.1–3.1.6, pp. 53–55; §§3.2.1–3.2.6, pp. 56–58; §§3.3.1–3.3.7, pp. 59–61; §§3.12.1–3.12.4, pp. 98–99; Thm 3.13.2, pp. 107–108. Contesto: §§2.1.1–2.1.2, p. 27; §§2.2.1–2.2.5, pp. 30–31. | Fonte primaria della positività, di Jordan e dei moltiplicatori; controllo indipendente delle rappresentazioni e degli stati puri. PDF locale `Biblio/Pedersen - C-star-algebras and their automorphism groups (Søren Eilers, Dorte Olesen etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf`. |
| I | I. F. Putnam, *Lecture Notes on C*-algebras*, 3 gennaio 2019, §§1.11–1.12, pp. 46–60. | Fonte diretta di gran parte delle rappresentazioni, della GNS e degli esercizi. PDF locale `Biblio/C_-algebras.pdf`; non confonderlo con il libro nella cartella principale. Gli enunciati sostanziali sono stati confrontati anche con P/M. |
| M | G. J. Murphy, *C*-Algebras and Operator Theory*, 1990: §2.3, pp. 49, 52; Thms 3.3.1–3.3.10 e Corollaries 3.3.4–3.3.5, pp. 88–93; §3.4 e Thm 3.4.1, pp. 93–94. | Controllo indipendente della positività, delle estensioni, dell'identificazione reale del duale, dell'esistenza della decomposizione di Jordan e della GNS. La prova dell'unicità di Jordan resta quella di P; M la rinvia a P, quindi non la si conta come seconda prova indipendente. PDF `Biblio/Murphy.pdf`. |
| C | J. B. Conway, *A Course in Functional Analysis*, seconda edizione: Cor. IV.3.10, p. 111, e Thm V.7.4, pp. 142–143. | Forma corretta della separazione dei convessi e di Krein–Milman. PDF `Biblio/John B. Conway - A course in functional analysis second edition.pdf`. |
| NS | B. Nachtergaele e R. Sims, [*An Introduction to Quantum Spin Systems*, 2016](https://www.math.ucdavis.edu/~bxn/LectureNotes/JvN_lecture_notes_S2016_abcde.pdf), indice e §7.1/inizio §7.2, pp. 40–43. | Verifica del riferimento già presente nel Lemma 2.4.13: §7.2 tratta stati fondamentali/equilibrio, non la dimostrazione qui attribuita. Non è stato usato come sostituto della verifica su P/M. |

Le convenzioni principali sono compatibili con P/I/M: prodotto scalare lineare nella prima variabile; stati di norma uno; centralizzatore doppio ordinato come **destro, sinistro**. L'ordine di questa coppia non va invertito per abitudine. NS usa invece il prodotto scalare lineare nella seconda variabile: un eventuale importo richiederebbe una traduzione esplicita.

## Problemi da correggere

### C2-01 — Segno errato nella prova della caratterizzazione degli stati

[Sorgente fissata al commit](https://github.com/riccardo2323-cpu/C--Algebras/blob/141e85704cb62e0fafbb5966f493a1d91eaa1ad2/C_-algebras.tex#L2662).

**Proposition 2.4.7, p. 62; `prop:1122`, righe 2662–2683. Errore locale certo; enunciato vero.**

Si assume `Im φ(a)>r>0` e si considera il disco di centro `−is` e raggio `s+r`. La distanza dal centro è `|φ(a)+is|`, non `|φ(a)−is|`. La conclusione scritta `|φ(a)−is|>s+r` non segue. Per vedere l'errore geometrico basta prendere un numero `z=iβ` con `r<β<s`: `|z−is|=s−β<s+r`, mentre `|z+is|=s+β>s+r`. È una confutazione del passaggio geometrico, non un controesempio all'enunciato sugli stati.

**Origine:** lo stesso segno errato si trova in I, Proposition 1.12.2, pp. 52–53. Non è un errore introdotto dalla trascrizione. M, Corollary 3.3.4, p. 89, conferma il risultato tramite la caratterizzazione con unità approssimate.

**Riparazione:** se si conserva la prova geometrica, usare coerentemente `a+is1` e `φ(a)+is` e spiegare `||a+is1||=sqrt(||a||²+s²)=s+r`. Tuttavia il risultato è già conseguenza immediata della Proposition 2.1.4 con unità approssimata costante `1`: preferibile trasformarlo in un richiamo/corollario, evitando una seconda dimostrazione. Non presentare la prova attuale come già corretta.

### C2-02 — Scambiate le deduzioni sulle parti reale e immaginaria

[Sorgente fissata al commit](https://github.com/riccardo2323-cpu/C--Algebras/blob/141e85704cb62e0fafbb5966f493a1d91eaa1ad2/C_-algebras.tex#L2684).

**Lemma 2.4.8, p. 62, prova del punto 2; senza label, inizio «Let φ be a positive linear functional…», righe 2699–2703. Errore locale certo.**

Posti `z=φ(a)` e `w=φ(a*)`, con `b=1` la realtà dei termini centrali dà:

- per `λ=1`, `Im(w+z)=0`, quindi le parti immaginarie sono opposte;
- per `λ=i`, `Im(i(z−w))=0`, quindi le parti reali sono uguali.

Il testo attribuisce le due conclusioni alle scelte opposte. Basta scambiare le spiegazioni; l'enunciato resta vero. L'inversione è già in I, Lemma 1.12.3, p. 53. M, §3.3, pp. 88–89, e la Definizione 2.1.1 forniscono controlli indipendenti. Il resto della prova, inclusa la stima `φ(b*a*ab)≤||a||²φ(b*b)`, è corretto.

### C2-03 — Irriducibilità e rappresentazioni nulle

[Sorgente fissata al commit](https://github.com/riccardo2323-cpu/C--Algebras/blob/141e85704cb62e0fafbb5966f493a1d91eaa1ad2/C_-algebras.tex#L2332).

**Definition 2.2.10, p. 56, righe 2332–2335; Exercises 2.3.2, 2.3.3 e 2.3.5, p. 59, righe 2483–2530. Problema certo di ipotesi, con controesempio.**

La definizione ammette la rappresentazione nulla su `H=C`: gli unici sottospazi chiusi sono `0` e `H`. Essa è dunque irriducibile secondo il testo, ma nell'Exercise 2.3.5 dà `π(A)={0}≠B(C)`. Non basta aggiungere `H≠0` a quell'esercizio: bisogna escludere la rappresentazione nulla, oppure richiedere non degenerazione.

Inoltre il libro non esclude `H={0}`: è non degenere secondo la Definizione 2.2.6. Questo caso rende falsa la richiesta `π(e11)≠0` dell'Exercise 2.3.2 e la conclusione `dim H=1` dell'Exercise 2.3.3. Sono casi distinti dal precedente.

**Fonte:** I, Definition 1.11.10 ed Exercises 1.11.2–1.11.5, pp. 48–51, ha le stesse omissioni. P, Theorem 3.13.2, p. 107, assume esplicitamente una rappresentazione **nonzero**. Le Propositions 2.2.11–2.2.12 del libro hanno già l'ipotesi di non degenerazione e non sono confutate dal primo esempio.

**Riparazione:** adottare una convenzione esplicita di rappresentazione irriducibile non nulla, coerente con P, e specificare `H≠{0}` nell'esercizio sulle rappresentazioni non degeneri di matrici, oppure trattarne separatamente il caso nullo. Non imporre indiscriminatamente che tutte le rappresentazioni siano non degeneri: il Theorem 2.2.8 tratta proprio quelle degeneri.

### C2-04 — Tre risultati senza dimostrazione

[Sorgente fissata al commit](https://github.com/riccardo2323-cpu/C--Algebras/blob/141e85704cb62e0fafbb5966f493a1d91eaa1ad2/C_-algebras.tex#L2314).

| Localizzatore PDF | Sorgente | Situazione e contenuto da aggiungere |
|---|---|---|
| Proposition 2.2.7, p. 56 | righe 2314–2317, «A representation … of a unital *-algebra…» | Nessuna prova. Per `P=π(1)`, `P=P*=P²` e `π(a)(1−P)=0`; la non degenerazione forza `P=1`. Il converso usa direttamente `π(1)ξ=ξ`. |
| Theorem 2.2.8, p. 56 | righe 2318–2322, «Every representation…» | Nessuna prova. Porre `H0=∩a ker π(a)` e `H1=H0^⊥=closure span π(A)H`. Verificare che siano riducenti e che la restrizione a `H1` sia non degenere; dare l'unitaria della somma. |
| Theorem 2.4.11, p. 64 | righe 2771–2779, «Let A be a unital … cyclic vector…» | Nessuna prova. Positività e normalizzazione dello stato vettoriale; costruire `u(π(a)ξ)=a+Nφ`, verificarne ben definitezza e isometria mediante `φ(a*a)`, poi densità, suriettività, intreccio e immagine di `ξ`. |

Tutti e tre sono veri e dimostrabili con gli strumenti disponibili, ma non sono dimostrati nel testo. I, Proposition 1.11.7, Theorems 1.11.8 e 1.12.6, pp. 48 e 56, omette anch'esso le prove. La regola del libro richiede comunque di inserirle. Per l'ultimo, P, Proposition 3.3.7, p. 61, contiene esattamente l'argomento isometrico da importare con le convenzioni del libro.

### C2-05 — Il contesto dei moltiplicatori non è stato importato

[Sorgente fissata al commit](https://github.com/riccardo2323-cpu/C--Algebras/blob/141e85704cb62e0fafbb5966f493a1d91eaa1ad2/C_-algebras.tex#L2388).

**Section 2.3, pp. 57–58; `section:centralizers`, Definition 2.3.1 e Proposition 2.3.4 (`Petersen:3123`), righe 2388–2463. Dipendenza strutturale e notazione mancanti.**

1. `A''` compare senza una precedente definizione del commutante/bicommutante. Non è il duale secondo di Banach `A**`. Va definito come sottoinsieme di `B(H)`.
2. Nella Proposition 2.3.4 si invoca Banach–Alaoglu per un limite **weak-*** in `A''`, senza identificarne il preduale. In seguito si dice soltanto «weak limit point». La topologia debole di Banach, quella debole degli operatori e quella debole-* non sono intercambiabili senza precisazioni.
3. L'Appendice A.7 definisce WOT/SOT e la continuità separata del prodotto, ma non contiene il risultato di compattezza WOT della palla di `B(H)` necessario qui. Banach–Alaoglu per `X*` non è da solo quel risultato senza il raccordo.
4. Le uguaglianze limite devono specificare la sottorete convergente; il limite in norma di `ρ(yuλ,uλz)` è invece dell'intera rete. La non degenerazione giustifica le unicità tramite la densità di `AH`; è meglio esplicitare questo passaggio.
5. Si annuncia l'**algebra** dei moltiplicatori ma si definiscono solo i singoli moltiplicatori. Mancano `M(A)`, operazioni/norma, chiusura, unità e l'immersione di `A` come ideale. Il simbolo `M(A)` è poi usato nel raccordo ai prodotti incrociati, righe 4611 ss., con rinvio a questa sezione. Non va confuso con `mathcal M(A)`, spazio dei caratteri del capitolo 1.

**Origine:** P, §§3.12.1–3.12.3, pp. 98–99, usa la **weak operator topology**, già definita in §2.1.1, e la compattezza di §2.1.2; dispone anche di §§2.2.1–2.2.5 sul commutante e sulla chiusura. La dicitura «weak-* … by Banach-Alaoglu» è una modifica del libro, non la formulazione di P. La notazione per gli spazi di moltiplicatori è introdotta da P in §3.12.4, non importato qui.

**Riparazione indicata:** conservare la via WOT della fonte, con il lemma di compattezza della palla e la definizione di commutante. Non è necessario importare tutta la teoria dei von Neumann: per l'appartenenza dei moltiplicatori ad `A''` si possono scrivere direttamente i calcoli sui vettori `aξ`, densi per non degenerazione. Per i quasimoltiplicatori, verificare gli stessi commutatori dopo moltiplicazione a sinistra/destra per elementi di `A`. Poi completare la definizione di `M(A)` e la corrispondenza delle sue operazioni con i centralizzatori. Il Lemma 2.3.3 di limitatezza non è confutato da questa lacuna.

### C2-06 — Due prerequisiti convessi non presenti nell'appendice

[Sorgente fissata al commit](https://github.com/riccardo2323-cpu/C--Algebras/blob/141e85704cb62e0fafbb5966f493a1d91eaa1ad2/C_-algebras.tex#L2558).

**Lemma 2.4.2, p. 60 (`Petersen:322`, righe 2558–2580); Lemma 2.4.13, p. 66 (`lemma:1129`, righe 2861–2893). Dipendenze non chiuse.**

- Il primo applica Hahn–Banach come **separazione di un punto da un convesso weak-* compatto**, e identifica il funzionale separante con la valutazione in un elemento di `A_sa`. Il Corollary A.3.4 «Separation and distance» separa invece da un **sottospazio lineare chiuso**: non basta. Servono la forma localmente convessa della separazione e il fatto che i funzionali weak-* continui sul duale siano valutazioni. Fonte controllata: C, Corollary IV.3.10, p. 111; P, prova 3.2.2, pp. 56–57.
- Il secondo invoca **Krein–Milman**, assente come enunciato interno, anche nell'Appendice A. L'argomento sul volto `F={ψ:ψ(a)=λ0}` è matematicamente corretto, ma dipende da quel risultato. Fonte: C, Theorem V.7.4, pp. 142–143. Precisare anche «punto estremo» e «volto»; il criterio di estremalità è già descritto nel Theorem 2.4.12, mentre la proprietà di volto viene di fatto verificata senza previa definizione.

Secondo la distinzione concordata, questi sono legittimi **prerequisiti generali dell'appendice**, dove possono essere enunciati senza prova con fonte. Non serve nascondere risultati specialistici lì. In alternativa darne una prova interna. La correzione già presente rispetto a I, Lemma 1.12.9, è da conservare: fissare il **segno** `λ0` rende `F` convesso; la condizione con il solo valore assoluto della fonte non lo garantisce.

### C2-07 — Il corollario di Jordan va reso non ambiguo

[Sorgente fissata al commit](https://github.com/riccardo2323-cpu/C--Algebras/blob/141e85704cb62e0fafbb5966f493a1d91eaa1ad2/C_-algebras.tex#L2658).

**Corollary 2.4.6, p. 62; `Petersen:326`, righe 2658–2660. Formulazione letterale eccessiva; fonte ugualmente abbreviata.**

«Unique representation in Conv(S(A)∪(−S(A)))» non significa unicità di qualsiasi combinazione convessa di stati con segno. Per `A=C²`, lo stato `φ=(δ1+δ2)/2` è sia un singolo elemento di `S(A)` sia la combinazione convessa dei due stati distinti `δ1,δ2`.

Il fatto preciso che segue dal Theorem 2.4.5 è l'unicità dei **due addendi positivi** `φ+` e `φ−`, con somma delle norme uno. Scrivendo `φ=tρ−(1−t)σ`, si determinano `t` e gli stati dei termini di peso non nullo; quando un peso è zero, lo stato che lo moltiplica è arbitrario e deve essere omesso dalla rivendicazione di unicità. La prova usa il raggruppamento dei termini positivi/negativi e l'uguaglianza nella disuguaglianza triangolare.

La frase è identica in P, Corollary 3.2.6, p. 58: è una precisazione della lettura intesa, non un'accusa che Pedersen abbia confuso Jordan con un simplesso di stati. M, Theorem 3.3.10, pp. 92–93, formula la decomposizione tramite le due parti positive e la somma delle norme.

### C2-08 — Completare il nucleo della GNS e il passaggio forma–operatore

[Sorgente fissata al commit](https://github.com/riccardo2323-cpu/C--Algebras/blob/141e85704cb62e0fafbb5966f493a1d91eaa1ad2/C_-algebras.tex#L2722).

**Theorem 2.4.9, pp. 63–64 (`Petersen:333`, righe 2722–2766); Theorem 2.4.12, pp. 64–66 (`theorem:1127`, righe 2784–2860). Espansioni necessarie, non controesempi agli enunciati.**

Nel primo, la prova verifica chiusura e stabilità per moltiplicazione a sinistra di `Nφ`, ma non scrive che sia un sottospazio. Cauchy–Schwarz annulla i termini misti se `a,b∈Nφ`, quindi `φ((a+b)*(a+b))=0`; l'omogeneità è immediata. Questo va detto **prima** di formare il quoziente. Scrivere inoltre la stima `||πφ(a)[b]||²≤||a||²||[b]||²` prima dell'estensione.

Nel calcolo degli aggiunti compaiono `πφ(a*)b+Nφ` e `πφ(a)*b+Nφ`: formalmente `πφ` agisce sui vettori del quoziente/completamento, non su `b∈A`. Scrivere `πφ(a*)[b]`, `πφ(a)*[b]` oppure parentesi esplicite attorno a `b+Nφ`. È un difetto già nella notazione di I, Theorem 1.12.4, pp. 54–55; il libro ha correttamente sostituito «bilinear» della fonte con «sesquilinear».

Nel secondo, dalla forma limitata positiva si passa a `h` senza spiegare la costruzione. L'Appendice A.5.1 fornisce Riesz: applicarlo, con la convenzione lineare nella prima variabile, alla forma per un argomento fissato; verificare linearità, norma `≤1`, positività e unicità di `h`. Il resto del confronto dei due stati vettoriali è corretto, comprese le stime `C/(2||ξ_i||)≤1/2` (il testo ha già riparato quelle di I).

Controlli indipendenti: M, §3.4, pp. 93–94; P, Theorem 3.3.3, pp. 59–60, Proposition 3.3.5, pp. 60–61, e Theorem 3.13.2, pp. 107–108. La prova di irriducibilità non richiede una nuova teoria da inventare.

### C2-09 — Espansioni locali della positività e di Jordan

[Sorgente fissata al commit](https://github.com/riccardo2323-cpu/C--Algebras/blob/141e85704cb62e0fafbb5966f493a1d91eaa1ad2/C_-algebras.tex#L2147).

**Definition 2.1.1 e seguito, p. 53; Proposition 2.1.6, p. 55 (`Petersen:316`); Lemma 2.4.2 e Theorem 2.4.5, pp. 60–62 (`Petersen:322`, `Petersen:325`).**

Sono passaggi corretti, ma troppo compressi rispetto al protocollo:

1. L'isometria `(A*)_sa ≅ (A_sa)*` deve specificare la mappa di restrizione e l'inversa `f(a+ib)=f(a)+if(b)`, `a,b` autoaggiunti. Per la norma scegliere una fase che renda reale non negativo il valore e usare `Re(e^{it}x)`. M, p. 92, esplicita il confronto delle norme; P, §3.1.1, p. 53, lo lascia implicito. Precisare anche cosa significhi «skew-adjoint» per il funzionale.
2. La limitatezza sulla palla positiva implica quella su `A` usando quattro parti positive: se `|φ|≤M` sulla prima, `|φ(x)|≤4M||x||`. La serie nella nota del libro è valida e non presuppone continuità: si applica positività alla differenza tra la somma in norma e una somma parziale. Fonte M, p. 88. Il passaggio alla limitatezza globale è però saltato.
3. Nell'estensione ereditaria, giustificare `uλ tilde(A) uλ⊂B` con `0≤uλ x uλ≤||x||uλ²` per `x≥0`, poi linearità. Scrivere la stima di `ψ(x−uλxuλ)` come somma di due termini Cauchy–Schwarz, entrambi controllati da `ψ(1−uλ)^{1/2}`. M, Theorem 3.3.9, p. 91, sviluppa proprio questo passaggio; P, 3.1.6, lo condensa. Far partire l'unicità da **qualsiasi** estensione positiva che preservi la norma.
4. Per la compattezza di `K=Conv(Q∪−Q)`, specificare che è l'immagine di `[0,1]×Q×Q` mediante `(t,ρ,σ)↦tρ−(1−t)σ`. La sola compattezza di due insiemi, senza la loro convessità, non giustifica una simile conclusione automatica in dimensione infinita.
5. In Jordan, il passaggio all'unitizzazione preserva l'uguaglianza dei funzionali perché la norma è additiva sui positivi e `φ1+ψ2=ψ1+φ2`; preserva l'ortogonalità usando la restrizione per il limite inferiore della norma e la disuguaglianza triangolare per quello superiore. Scrivere almeno una delle quattro stime finali, per esempio `|ψ1(xz)|²≤||x||²||ψ1||ψ1(z)`. P, p. 58, la contiene; il libro l'ha omessa.
6. La Definition 2.4.4 rinvia a un lemma unital ma Jordan è enunciato per ogni `A`. Definire l'ortogonalità per tutti gli `A` mediante `||φ−ψ||=||φ||+||ψ||`. La variante non unital di separazione positiva, annunciata e non dimostrata, non è necessaria alla prova: o dimostrarla, oppure omettere la rivendicazione non usata, conservando la definizione per norma.

Queste integrazioni mantengono le prove delle fonti. Per Cauchy–Schwarz 2.1.3 il caso del denominatore nullo è già trattato; il passaggio dal quadratico non negativo al discriminante non positivo è un calcolo elementare, non una lacuna strutturale.

### C2-10 — L'algebra nulla nel lemma sulla palla duale

[Sorgente fissata al commit](https://github.com/riccardo2323-cpu/C--Algebras/blob/141e85704cb62e0fafbb5966f493a1d91eaa1ad2/C_-algebras.tex#L2558).

**Lemma 2.4.2, p. 60; `Petersen:322`, righe 2558–2580. Caso limite certo.**

Per `A={0}`, `S(A)=∅`, mentre la palla del duale è `{0}`. Con la consueta convenzione `Conv(∅)=∅`, l'enunciato non vale. Il capitolo non assume qui `A≠0`. Specificarlo, e trattare separatamente il funzionale nullo nell'esistenza di Jordan. Il risultato di Jordan sull'algebra nulla è invece vero con entrambe le parti nulle.

P, Lemma 3.2.2, usa tacitamente l'esistenza di stati. M, Theorem 3.3.6, p. 90, assume esplicitamente un'algebra non nulla nel risultato che produce uno stato normante. Non proporre una restrizione globale che elimini l'algebra nulla da tutti i quozienti del libro.

### C2-11 — Duplicazioni e collocazione delle sezioni

[Sorgente fissata al commit](https://github.com/riccardo2323-cpu/C--Algebras/blob/141e85704cb62e0fafbb5966f493a1d91eaa1ad2/C_-algebras.tex#L2388).

**Section 2.3, pp. 58–59; Section 2.4, pp. 60–63. Revisione editoriale sostanziale.**

- Gli Exercises 2.3.1–2.3.5 sono quelli sulle rappresentazioni di I, §1.11, e non trattano moltiplicatori. Spostarli alla fine della sezione sulle rappresentazioni, aggiornando i riferimenti; non introdurre sottosezioni.
- La Section 2.4 intitolata «The GNS construction» inizia con quasi due pagine di Jordan, inserite tra rappresentazioni/moltiplicatori e GNS. Una **sezione autonoma** su stati e Jordan, prossima ai funzionali positivi, renderebbe più chiara la successione della fonte P. È una proposta strutturale, non una necessità di validità matematica.
- La Definition 2.4.1 ridefinisce positività già introdotta in 2.1.2; conservare la sola definizione di stato e il richiamo all'equivalenza con `φ(1)=1`.
- Proposition 2.4.7 ripete il caso unital della 2.1.4. I punti 1–3 del Lemma 2.4.8 ripetono Cauchy–Schwarz, autoaggiuntezza e norma; il punto 4 serve realmente alla GNS. Riunire i richiami e provare quel punto senza duplicare tutte le prove.
- L'introduzione ai moltiplicatori parla di «largest natural ambient unital algebra». Senza specificare estensioni essenziali non è una proprietà massimale precisa. Sostituire con una descrizione concreta verificata oppure enunciare la proprietà universale corretta e dimostrarla.

### C2-12 — Notazione, rinvii e inglese

[Sorgente fissata al commit](https://github.com/riccardo2323-cpu/C--Algebras/blob/141e85704cb62e0fafbb5966f493a1d91eaa1ad2/C_-algebras.tex#L2224).

Interventi locali, da non confondere con gli errori precedenti:

| PDF e posizione | Righe / label | Intervento |
|---|---|---|
| Lemma 2.1.5, pp. 54–55 | 2224–2232, `Petersen:315` | `λ` è insieme indice della rete e scalare fissato. Usare ad esempio `u_ι` e scalare `λ`, rendendo visibile la variabile del limite. Collisione già in P 3.1.5. |
| Dopo Definition 2.1.2, pp. 53–54 | 2165–2170 | La nota definisce `A^1`, quindi **non** è un simbolo interamente privo di definizione. Esplicitare che la palla è chiusa, e che `A_+^1`/`A_sa^1` ne sono le intersezioni; uniformare la posizione degli indici. `Cauchy-Schwarz` → `Cauchy--Schwarz`. |
| Definition 2.2.2, p. 55 | 2269 | Mettere `a` in ambiente matematico. L'enunciato può essere dato per *-algebre, coerentemente con le equivalenze usate subito dopo; la somma diretta arbitraria 2.2.3 deve invece conservare l'ipotesi C*-algebra (o un'ipotesi di limitatezza uniforme). |
| Proposition 2.2.12, p. 57 | 2358–2359, 2379 | «non-empty» → «nonzero»: ogni sottospazio contiene zero. Mettere `h` in ambiente matematico; «it follows from 1.5.9» → «Corollary…». |
| Lemma 2.4.3, p. 61 | 2594–2600, `Petersen:323` | Da `≥` segue una stima `≤ε`, non `<ε`. La conclusione resta valida perché si divide per 2; scegliere subito un'approssimazione stretta oppure correggere il solo segno intermedio. Anche P 3.2.3 è abbreviato così. |
| Theorem 2.4.5, p. 61 | 2623 | «less or equal» → «less than or equal to». |
| Tra Theorems 2.4.11 e 2.4.12, p. 64 | 2780–2783 | La spezzatura sorgente «representa» / «tions» produce due parole nel PDF: ricomporre «representations». Sono gli **stati**, non le rappresentazioni, a essere punti estremi dello spazio degli stati; riscrivere il soggetto della frase. |
| Theorem 2.4.12, p. 65 | 2826 | «This completes the proof» conclude soltanto la prima implicazione; precisarlo. |
| Exercises 2.3.4 e 2.4.2, pp. 59 e 67 | 2513–2515, 2926–2931 | «lies is» → «lies in»; «representations» al plurale nell'ultimo punto di 2.3.4; punteggiatura della frase `C^N: π(a)…`; esplicitare che `ξ_j*` è il funzionale `η↦〈η,ξ_j〉` già usato per gli operatori di rango uno, non un nuovo tensor product completato. |
| Sections 2.2 e 2.4, pp. 56–67 | in particolare 2293, 2329, 2728, 2755–2760, 2775, 2803, 2816–2824, 2840–2843, 2851–2856 | Restano delimitatori `<…>` anziché `\langle…\rangle`. Uniformare e dimensionare solo quelli esterni alle espressioni alte. |
| Tutto il capitolo | rinvii `\ref` privi di tipo; 2228, 2606, 2707, 2713–2715, 2733, 2775, 2843 | Completare la punteggiatura delle formule secondo la frase; sostituire i ripetuti «last Lemma», «by 2.1.4», «using 1.7.9» con rimandi tipizzati. Non cambiare indiscriminatamente le virgole in punti. |

### C2-13 — Attribuzioni e riferimento NS

[Sorgente fissata al commit](https://github.com/riccardo2323-cpu/C--Algebras/blob/141e85704cb62e0fafbb5966f493a1d91eaa1ad2/C_-algebras.tex#L2886).

**Capitolo intero; in particolare Lemma 2.4.13, p. 66, riga 2886. Problema bibliografico certo.**

Il capitolo contiene un solo `\cite`, quello a NS. Le label `Petersen:…` non sono citazioni stampate. Aggiungere riferimenti effettivi a P e I nei blocchi importati, con i controlli M ove utili; mantenere l'attribuzione a Putnam anche quando si corregge una sua imprecisione.

Il rinvio già presente a NS **Section 7.2** non è pertinente al criterio stato puro/irriducibilità: quella sezione tratta stati fondamentali e di equilibrio. Per l'affermazione utilizzata qui il riferimento verificato è P, Theorem 3.13.2, pp. 107–108. Se si vuole conservare NS come riferimento aggiuntivo alla sola costruzione GNS, usarne §7.1, distinguendo le convenzioni. Non sostituire la dimostrazione interna con questa citazione.

## Inventario completo, con localizzatori PDF

Le righe sono ancorate al commit sopra; dopo altri interventi possono spostarsi. Per ritrovare un punto usare prima **tipo, numero e pagina PDF**, poi label o le parole iniziali riportate nei rilievi. «Regolare» non esclude gli interventi editoriali comuni C2-12/C2-13.

| Unità | Pagina PDF | Riga iniziale / label se presente | Fonte e risultato del controllo |
|---|---:|---|---|
| Definition 2.1.1 | 53 | 2147 | P 3.1.1; involuzione corretta. Identificazione del duale nel seguito: C2-09. |
| Definition 2.1.2 | 53 | 2161 | P 3.1.2, M p. 88; regolare, continuità nel seguito da espandere: C2-09. |
| Theorem 2.1.3 | 54 | 2172, `Petersen:313` | P 3.1.3; controllati fase, caso nullo e quadratico. Regolare. |
| Proposition 2.1.4 | 54 | 2186, `Petersen:314` | P 3.1.4 / M 3.3.3; prova valida. L'unità approssimata del libro è crescente per definizione; il commutatore ha il segno corretto. |
| Lemma 2.1.5 | 54–55 | 2218, `Petersen:315` | P 3.1.5 / M 3.3.8; confronto delle norme corretto, collisione di indice C2-12. |
| Proposition 2.1.6 | 55 | 2235, `Petersen:316` | P 3.1.6 / M 3.3.8–3.3.9; esistenza corretta, espandere unicità: C2-09. |
| Definition 2.2.1 | 55 | 2261 | I 1.11.1 / P 3.3.1; regolare. |
| Definition 2.2.2 | 55 | 2267 | I 1.11.2 / P 3.3.6; regolare, portata e typo C2-12. |
| Definition 2.2.3 | 55 | 2273 | I 1.11.3 / P 3.3.1 / M §3.4; la restrizione del libro alle C*-algebre è corretta. Esplicitare `Σ||π_i(a)ξ_i||²≤||a||²Σ||ξ_i||²` per la ben definitezza. |
| Definition 2.2.4 | 55 | 2282 | I 1.11.4; regolare, la chiusura viene richiesta dove necessaria. |
| Proposition 2.2.5 | 56 | 2287, `prop:1115` | I 1.11.5; prova corretta tramite aggiunto. Nel seguito esplicitare l'unitaria `ξ↦(P_Nξ,P_Nperp ξ)` se si mantiene la formula di equivalenza per *-algebre. |
| Definition 2.2.6 | 56 | 2309 | I 1.11.6 / P 2.2.4; regolare. Non esclude `H=0`: C2-03. |
| Proposition 2.2.7 | 56 | 2314 | I 1.11.7; vera, nessuna prova: C2-04. |
| Theorem 2.2.8 | 56 | 2318 | I 1.11.8 / P 2.2.4; vero, nessuna prova: C2-04. |
| Definition 2.2.9 | 56 | 2323 | I 1.11.9 / P 3.3.2; regolare; verificata la prova successiva «ciclica ⇒ non degenere». |
| Definition 2.2.10 | 56 | 2332 | I 1.11.10 / P 3.13.2; convenzione insufficiente: C2-03. |
| Proposition 2.2.11 | 56 | 2336, `prop:11111` | I 1.11.11 / P 3.13.2(v); corretta con ipotesi scritte. |
| Proposition 2.2.12 | 57 | 2349, `prop:111112` | I 1.11.12 / P 3.13.2; corretta via calcolo funzionale continuo, non occorre importare proiezioni spettrali Borel. Typos C2-12. |
| Definition 2.3.1 | 57 | 2394 | P 3.12.1; definizione corretta, seguito incompleto: C2-05. |
| Definition 2.3.2 | 58 | 2407 | P 3.12.1; corretti ordine destro/sinistro e identità del centralizzatore doppio. |
| Lemma 2.3.3 | 58 | 2414, `Petersen:3122` | P 3.12.2; valido. `Σx_n x_n*` converge; applicare 1.7.16 a `x_n*` e poi aggiungere * per ottenere l'ordine scritto. Caso destro già espanso; Banach–Steinhaus interno disponibile. |
| Proposition 2.3.4 | 58 | 2435, `Petersen:3123` | P 3.12.3; risultato vero, contesto e topologia non chiusi: C2-05. |
| Exercise 2.3.1 | 58–59 | 2465 | I 1.11.1; verificato: ciclicità ⇔ indipendenza lineare di `ξ_1,…,ξ_K`; possibile ⇔ `K≤n`; irriducibile ⇔ `K=1`. Collocazione C2-11. |
| Exercise 2.3.2 | 59 | 2483 | I 1.11.2; verificati i sette punti tramite unità matriciali e decomposizione `Σπ(e_ii)=1`. Occorre il caso `H≠0`: C2-03. |
| Exercise 2.3.3 | 59 | 2506, `ex:1113` | I 1.11.3 / P 3.13.2; vero per rappresentazione irriducibile non nulla. Caso nullo C2-03. |
| Exercise 2.3.4 | 59 | 2510 | I 1.11.4; verificato: vettore ciclico ⇔ non nullo quasi ovunque; rappresentazione fedele; nessun sottospazio unidimensionale invariante non nullo per moltiplicazione per `x`; valutazioni su un denso numerabile danno la somma fedele. Typos C2-12. |
| Exercise 2.3.5 | 59 | 2526 | I 1.11.5 / P 3.13.2(iii); falso per la rappresentazione nulla su `C`: C2-03. Nel caso non nullo segue dalla classificazione finito-dimensionale già interna. |
| Definition 2.4.1 | 60 | 2537 | P 3.2.1 e I 1.12.1; stato definito correttamente anche non unital. Duplicazione C2-11. |
| Lemma 2.4.2 | 60 | 2558, `Petersen:322` | P 3.2.2; C2-06, C2-09 e caso nullo C2-10. |
| Lemma 2.4.3 | 60–61 | 2582, `Petersen:323` | P 3.2.3; conclusione e due direzioni corrette; segno stretto intermedio C2-12. |
| Definition 2.4.4 | 61 | 2611 | P 3.2.4; chiarire portata non unital: C2-09. |
| Theorem 2.4.5 | 61–62 | 2618, `Petersen:325` | P 3.2.5 / M 3.3.10 per esistenza; impianto e stime corretti, espansioni C2-09 e dipendenza C2-06. |
| Corollary 2.4.6 | 62 | 2658, `Petersen:326` | P 3.2.6; formulazione ambigua e prova da esplicitare: C2-07. |
| Proposition 2.4.7 | 62 | 2662, `prop:1122` | I 1.12.2 / M 3.3.4; errore di segno C2-01 e duplicazione C2-11. |
| Lemma 2.4.8 | 62–63 | 2684 | I 1.12.3 / M 3.3.2–3.3.7; C2-02, C2-11. Punto 4 corretto. |
| Theorem 2.4.9 | 63–64 | 2722, `Petersen:333` | I 1.12.4 / P 3.3.3 / M §3.4; C2-08. La label richiama P, ma la prova a cinque punti segue I e va attribuita come tale. |
| Definition 2.4.10 | 64 | 2767 | I 1.12.5 / P 3.3.4; regolare. |
| Theorem 2.4.11 | 64 | 2771 | I 1.12.6 / P 3.3.7; vero, prova mancante C2-04. |
| Theorem 2.4.12 | 64–66 | 2784, `theorem:1127` | I 1.12.7 / P 3.13.2; argomento verificato in entrambe le direzioni, raccordo forma–operatore C2-08 e inglese C2-12. |
| Lemma 2.4.13 | 66 | 2861, `lemma:1129` | I 1.12.9 corretto nel libro con volto a segno fissato; dipendenza C2-06 e citazione C2-13. |
| Theorem 2.4.14 | 66–67 | 2895, `theorem:1128` | I 1.12.8 / M 3.4.1; somma isometrica corretta una volta chiuse le dipendenze. Esplicitare la chiusura dell'immagine per completezza di `A`. |
| Remark 2.4.15 | 67 | 2907 | M 3.4.1 vale già in generale; la riduzione per unitizzazione è corretta ma solo annunciata. Scrivere la restrizione della rappresentazione fedele di `tilde A` ad `A`; è il raccordo non unital usato successivamente. |
| Exercise 2.4.1 | 67 | 2910 | I 1.12.1 corretto nel libro / P 3.4.1; verificato: misura positiva di massa 1, `Hφ=L²(μ)`, rappresentazione per moltiplicazione, `Nφ=ker πφ`. Riesz–Markov A.5.3 è pertinente. La densità di `C(X)` in `L²(μ)` non è enunciata in A.5.3: fa parte della soluzione richiesta per identificare il completamento, mediante regolarità e approssimazione delle funzioni indicatrici. Non scambiarla per una conseguenza già esplicitata in quell'enunciato. |
| Exercise 2.4.2 | 67 | 2924 | I 1.12.2 / M §3.4; verificato: `Nτ=0`, norma Hilbert–Schmidt normalizzata, somma di `N` copie della rappresentazione definente sulle colonne. C2-12 per la notazione del rango uno. |

## Dipendenze e controlli trasversali

- **Rinvii esistenti:** tutti i `\ref` del capitolo risolvono. Verificati in particolare Proposition 1.7.16 per la fattorizzazione, Proposition 1.7.9 per la monotonia della norma, Corollary 1.5.9 per spettro singleton, Lemma 1.7.2 per la stima su `||a||1−a`, Theorems 1.8.1 e 1.8.9 per l'esercizio finito-dimensionale, Theorem 1.11.3 per la traccia normalizzata, A.4.2 per limitatezza uniforme, A.5.1 per Riesz e A.5.3 per le misure.
- **Somme dirette:** l'ipotesi C*-algebra di 2.2.3 assicura la limitatezza uniforme delle rappresentazioni. I la formula per *-algebre arbitrarie senza tale ipotesi; non allargare silenziosamente l'enunciato del libro. Per le somme finite di restrizioni si può dare direttamente l'unitaria, senza quel problema.
- **Convenzione unitale:** il capitolo 1 ha fissato l'algebra unital con unità non nulla; non si aggiunge un falso problema `1=0` ai lemmi unitali. Il caso `A=0` di C2-10 è invece in un enunciato non unital generale.
- **Ordine e positività:** la chiusura del cono, il calcolo funzionale e le unità approssimate vengono dal capitolo 1; nessuna necessità di usare anticipatamente la GNS per dimostrare la loro applicabilità qui.
- **GNS e stati puri:** le stime con `tφ0≤φ`, la discesa della forma al quoziente, i due componenti non nulli del vettore ciclico e la separazione finale degli stati sono corretti. Il problema è l'esplicitazione del raccordo e delle dipendenze, non un'inversione della convenzione del prodotto scalare.
- **Richiami esterni al capitolo:** ricercati tutti quelli alle sue label. Righe 3004, 3315 e 3393 richiamano rispettivamente l'invarianza dell'ortogonale, l'esistenza di rappresentazioni irriducibili normanti e l'esercizio commutativo. Righe 3720 e 4609–4681 usano Jordan e i centralizzatori: le correzioni devono conservarne la portata e i nomi delle label. A righe 3687–3688 la GNS viene annunciata «exactly as» 2.4.9 per `L¹(G)`: **quel richiamo non è coperto dall'enunciato attuale**, limitato a stati su C*-algebre unitali. Per l'uso su una Banach *-algebra eventualmente non unital occorre una verifica dedicata di limitatezza, completamento e vettore ciclico. È un'interfaccia da non dichiarare chiusa con la sola riparazione tipografica di 2.4.9; non costituisce qui un audit dell'intero capitolo successivo.
- **Controlli di falsificazione:** algebra nulla, rappresentazione nulla su uno spazio non nullo, Hilbert nullo, funzionale nullo, pesi `0/1` in Jordan, stato misto su `C²`, fase immaginaria nel disco, algebre non unitali nelle estensioni, famiglie infinite di rappresentazioni. Gli esercizi sono stati risolti per controllarne enunciati e suggerimenti; non sono classificati come prove mancanti solo perché esercizi.
- **Inglese e struttura:** letto tutto il testo intermedio. Quattro sezioni, nessuna sottosezione; segnalate duplicazioni/collocazioni e refusi concreti, senza richiedere una riscrittura ornamentale. Tutte le pagine del capitolo sono state ispezionate anche nel PDF.

## Ordine consigliato per la correzione

1. Correggere C2-01–C2-03 e precisare C2-07/C2-10: sono gli enunciati o passaggi che non vanno lasciati così.
2. Chiudere C2-04–C2-06 e C2-08–C2-09, usando le fonti individuate e mantenendo interne le prove specialistiche.
3. Riordinare sezioni/esercizi, eliminare le duplicazioni effettive e aggiungere le attribuzioni; rifare a quel punto la numerazione PDF dell'audit.
4. Applicare C2-12, ricompilare e ricontrollare le prove modificate, non soltanto l'impaginazione.

Non manca una fonte indispensabile per questi interventi. L'audit è completo nel perimetro dichiarato; **i rilievi sono aperti**, non corretti implicitamente da questo rapporto.
