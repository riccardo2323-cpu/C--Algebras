# Audit del capitolo 4 — Crossed Products

## Versione, perimetro e verdetto

**Stato: AUDIT COMPLETO CON RILIEVI. Nessuna correzione al TeX effettuata.**

- Commit esaminato: `44b0a1c1ca24e7a9dfb804051628cfe3e7d757df`.
- Blob di `C_-algebras.tex`: `de5eeb20cca3cc156d17e1a8af8e2b9d914de55c`.
- Sorgente senza modifiche locali; capitolo alle righe 5597–6914.
- PDF della compilazione locale del medesimo sorgente: 885 pagine; capitolo 4 alle pagine stampate **107–129**, coincidenti con gli indici del visualizzatore. Pagina 130 bianca. Il PDF è stato controllato anche visivamente. Attenzione: il Lemma 4.5.10, collocato in una nota, è stampato a **p. 122**, non sulla pagina da cui parte la nota.
- Letti integralmente: otto sezioni, **39 unità numerate**, **27 ambienti di dimostrazione**, prosa intermedia, formule non numerate e nota dimostrativa. Controllati i richiami ai capitoli 2–3 e all'Appendice A, e i richiami espliciti successivi alle etichette del capitolo.

**Il capitolo non è ancora matematicamente a posto nella forma attuale.** Non si tratta soltanto di inglese: ci sono enunciati troppo generali, un'inclusione falsa e un'affermazione falsa dentro una prova fondamentale. Esistono anche dipendenze non importate e passaggi troppo compressi. Il nucleo della teoria — prodotto incrociato, rappresentazione regolare, uguaglianza per gruppi amenabili, dualità di Takai — è quello standard delle fonti; i problemi individuati non costituiscono controesempi a questi teoremi nella loro formulazione corretta.

Le priorità sono **C4-01, C4-06, C4-07, C4-11 e C4-15**. C4-16 corregge inoltre una conclusione realmente troppo generale. La conformità a Pedersen non risolve automaticamente i problemi: due dei passaggi matematici contestati sono già presenti nell'edizione consultata. Il rapporto distingue queste situazioni dai refusi del libro.

## Fonti effettivamente confrontate

1. **P — G. K. Pedersen, _C*-Algebras and Their Automorphism Groups_, edizione rivista da S. Eilers e D. Olesen, 2018**, PDF in `Biblio`. Riferimenti principali: §§7.4.1, 7.4.8; 7.6.1–7.6.10, pp. 324–331; 7.7.1–7.7.8, pp. 332–336; 7.7.11–7.7.12, pp. 337–339; 7.8.1–7.8.3, pp. 341–343; 7.9.1–7.9.3, pp. 349–351. Controllate sulle immagini, in particolare, le formule e le affermazioni controverse di 7.6.6 e 7.7.5. Le pagine indicate sono quelle stampate nell'edizione 2018, non quelle di un'altra edizione associata alla chiave bibliografica storica `PGK79`.
2. **W — D. P. Williams, _Crossed Products of C*-Algebras_, draft 3.1, 6 settembre 2006**, [PDF ufficiale dell'autore](https://math.dartmouth.edu/~dana/cpcsa/draft3.1.pdf), conservato in `Biblio/Williams - Crossed Products - draft 3.1 (2006).pdf`. Consultati: Lemma 2.27 e Remark 2.28, p. 52; Lemma 2.31, pp. 52–53; Propositions 2.34 e 2.40, pp. 54–59; Lemmas 3.17–3.18 e Proposition 3.19, pp. 92–94; §7.1, pp. 190–197; §7.2, specialmente Lemma 7.8 e Theorem 7.13, pp. 197–201. È un controllo indipendente autorevole, ma **non** una verifica della paginazione dell'edizione a stampa 2007 citata dal libro.
3. **D — K. R. Davidson, _C*-Algebras by Example_, 1996**, PDF in `Biblio`: VIII.1, pp. 216–219, costruzione discreta ed Example VIII.1.1; confronto della convenzione di rotazione e delle rappresentazioni covarianti.
4. **F — G. B. Folland, _A Course in Abstract Harmonic Analysis_, prima edizione, 1995**, PDF in `Biblio`: §4.2, normalizzazione della misura duale, pp. 98–100, Theorem 4.25; §4.3, Theorems 4.31–4.32, pp. 101–103. Servono per identificare con precisione i prerequisiti mancanti della sezione 4.7.

Per i prerequisiti vettoriali sono stati consultati anche W Appendix B, Proposition B.34, p. 343, e Lemma B.40/Theorem B.41, p. 346; per l'esempio da misura invariante, D VIII.3, p. 225.

Traduzione della notazione: il libro usa correttamente `A ⋊ G` dove P usa `G ⋉ A`, e `K(H)` dove P usa `C(H)`. I prodotti interni di P e quelli del libro sono lineari nella prima variabile; cambiare delimitatori non deve cambiare questa convenzione. D usa una relazione dei generatori con ordine diverso da quello fissato nel libro: il raccordo mediante l'aggiunto nel capitolo 5 è stato controllato, non dedotto dall'uguaglianza dei parametri.

Non manca una fonte indispensabile per formulare i rilievi seguenti. Dove si propone un'espansione futura, non la si dichiara già inserita o ricontrollata nel libro.

## Rilievi

### C4-01 — Non degenerazione: ipotesi assente nell'enunciato

**PDF:** Definition 4.2.1, p. 108; Proposition 4.4.2, pp. 112–114. **Tipo:** errore matematico nell'enunciato; certezza alta. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L5960), etichetta `Petersen:764`.

La definizione ammette una rappresentazione degenerata di A. La proposizione afferma invece che la sua forma integrata sia non degenere e che si ottenga una biezione con le rappresentazioni non degeneri di L1(G,A). Prendendo π=0 su uno spazio di Hilbert non nullo e U unitario, la forma integrata è zero: la conclusione è falsa.

**Correzione:** restringere la biezione alle rappresentazioni covarianti non degeneri; spiegare separatamente che quelle degeneri possono essere ammesse nel supremo della norma, passando al sottospazio essenziale. Non occorre imporre la non degenerazione a ogni rappresentazione del libro. W 2.31 e 2.40 fanno esattamente questa distinzione. P 7.4.8 e 7.6.4 non la esplicitano adeguatamente: non è un errore nuovo introdotto dalla trascrizione. La continuità forte di U è invece già compresa nella convenzione del capitolo 3: non la classifico come definizione assente.

### C4-02 — Unitarietà dell'algebra nel caso discreto

**PDF:** Proposition 4.3.2, p. 109, dopo Proposition 4.3.1. **Tipo:** ipotesi/oggetto mancante. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L5780).

Gli elementi u_s sono stati costruiti mediante 1_A soltanto sotto l'ipotesi che A sia unitaria. Questa ipotesi non è permanente nella sezione e manca nella proposizione successiva. Per A non unitaria, u_s non è un elemento di A[G].

**Correzione locale:** mantenere esplicitamente A unitaria in 4.3.2. Il caso generale sarà trattato nei moltiplicatori in §4.4; non anticiparlo implicitamente. Con questa ipotesi, il calcolo di covarianza è corretto. D VIII.1 distingue i due casi.

### C4-03 — Fondazione analitica di L1(G,A) e moltiplicatori

**PDF:** §4.3 prima di Proposition 4.3.1, pp. 108–109; §4.4 prima di Lemma 4.4.1, p. 111; Lemma 4.4.1, pp. 111–112. **Tipo:** dipendenze e verifiche da espandere, non formule di convoluzione confutate. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L5908).

La convoluzione e l'involuzione hanno i fattori modulari corretti. Mancano però una dichiarazione del significato degli integrali vettoriali, le stime che danno il completamento come algebra di Banach involutiva e la prova della densità delle somme f(t)a con supporti controllati. L'Appendice A attuale contiene gli strumenti scalari, non un enunciato generale sufficiente per tutti questi usi vettoriali. Gli integrali delle rappresentazioni fortemente continue vanno distinti dagli integrali di Bochner in norma in B(H): non si può presumere la continuità in norma degli unitari.

Inoltre R(x,μ) usa α_t(x) per x∈M(A), mentre α è stata definita soltanto su A. Occorre introdurre l'estensione canonica a M(A), senza pretendere che sia continua in norma sull'intero M(A). Il controllo L1 dei due operatori e il passaggio da misure a supporto compatto a misure finite generali vanno esplicitati. Le tre identità del Lemma 4.4.1, ricalcolate con il cambio di variabile destro, sono corrette.

**Intervento:** un breve blocco preliminare sugli integrali e sulle approssimazioni, poi verifiche di associatività, involuzione e norma; un lemma interno sull'estensione degli automorfismi ai moltiplicatori. Non riscrivere Haar, Fubini scalare o la teoria dei moltiplicatori già presenti. P 7.6.1–7.6.3 presuppone questi strumenti; W §2.3 e Appendix B chiariscono la distinzione fra integrazione vettoriale e integrali di rappresentazioni.

### C4-04 — Ricostruzione della coppia covariante e due errori locali

**PDF:** prova di Proposition 4.4.2, pp. 112–114. **Tipo:** prova da completare e formule errate. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L5977), `Petersen:764`.

- In `∫||π(y(t))u_t|| dt = ||y||1`, l'ultimo segno deve essere **≤**: π non è assunta fedele. Già π:C²→C, π(a,b)=a, e y(t)=(0,f(t)) danno un controesempio all'uguaglianza.
- Nell'identità per u_tπ(x)u_t*ρ(y), alla riga 6002 manca l'applicazione della composizione dei tre centralizzatori a **y**. Senza y l'argomento di ρ non appartiene a L1(G,A).
- La costruzione di un'approssimante identità x_i⊗f_j richiede l'indice prodotto e il controllo della torsione α; il rinvio a Proposition 2.5.4 (`Petersen:3123`) non basta da solo, perché quella proposizione tratta una C*-algebra concreta, non la Banach *-algebra L1(G,A). Vanno scritti esistenza e indipendenza dei limiti sulla famiglia densa ρ(y)ξ, la limitatezza, le identità degli aggiunti e la non degenerazione. L'essere un centralizzatore, da solo, non dimostra l'identità degli aggiunti.

P 7.6.4 contiene già la costruzione condensata e i due difetti locali; W 2.34–2.40 fornisce un controllo indipendente della formulazione corretta. Non serve cambiare architettura: serve completare il raccordo con i risultati effettivamente dimostrati nel libro.

### C4-05 — Somma universale ed estensioni usate nell'esattezza

**PDF:** Definition 4.4.3, p. 114; Theorem 4.4.4, pp. 114–115; Proposition 4.4.5, p. 115. **Tipo:** costruzione da precisare e dipendenze da dimostrare. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6035).

La somma diretta di **tutte** le rappresentazioni non degeneri non è letteralmente indicizzata da un insieme: sono ammesse molteplicità arbitrarie. Occorre scegliere una famiglia universale indicizzata da un insieme, per esempio rappresentanti delle rappresentazioni cicliche con un limite di cardinalità. Il metodo del capitolo 3 può essere riutilizzato. È distinto dal semplice supremo di numeri reali discusso da W Remark 2.28.

Il capitolo 2 ha costruito M(A), ma non ha ancora dimostrato nella forma generale qui usata l'estensione di una rappresentazione non degenere a M(A), né quella di una rappresentazione non degenere di un ideale I ad A. La formula della Proposition 4.4.5 è giusta, ma occorre provarne buona definizione, limitatezza e proprietà di *-rappresentazione. Un unico lemma interno può coprire entrambi gli usi.

L'architettura della prova di esattezza è corretta e coincide con W 3.17–3.19. Rendere espliciti anche: densità dell'immagine di C_C(G,A) in C_C(G,A/I) per approssimazioni a supporto compatto comune; suriettività per chiusura dell'immagine; equivalenza fra annullare C_C(G,I) e avere π(I)=0 mediante le forme integrate e l'approssimante identità. Non è stato trovato un controesempio all'esattezza del prodotto **pieno**.

### C4-06 — Inclusione falsa nel teorema universale

**PDF:** Theorem 4.4.4 e relativa prova, pp. 114–115. **Tipo:** errore matematico confermato. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6042), `Petersen:766`.

Con la definizione esplicita u_G={u_t:t∈G}, non vale in generale

\[
A\rtimes_\alpha G\subset C^*(\pi(A)\cup u_G).
\]

**Controesempio:** A=C, G=T, azione triviale. Nella rappresentazione di Fourier su ℓ²(Z), il prodotto incrociato è c0(Z), mentre u_t è la successione n↦t^n. L'algebra generata in norma dai singoli u_t consiste nelle approssimazioni uniformi di polinomi trigonometrici su Z e non contiene δ_0.

Infatti, per ogni polinomio P(n)=Σ_k c_k t_k^n esistono interi positivi arbitrariamente grandi n con tutti i t_k^n arbitrariamente vicini a 1: si applica compattezza alla successione delle potenze nel toro finito, sottraendo indici di una sottosuccessione convergente e sufficientemente distanti. Quindi P(n) ritorna arbitrariamente vicino a P(0). Se ||P−δ_0||∞<1/3, allora |P(0)|>2/3 ma |P(n)|<1/3 per n≠0, impossibile. D'altra parte δ_0 è proprio l'integrale di Haar degli u_t. L'integrale non appartiene necessariamente alla chiusura **in norma** generata dai valori dell'integrando.

**Origine:** P 7.6.6, pp. 327–328, contiene la medesima inclusione e il medesimo passaggio sugli integrali. W 2.34 e 2.40 non afferma questa inclusione. Il controesempio è riferito al significato esplicito adottato dal libro, non a una possibile ridefinizione di u_G.

**Correzione:** conservare le mappe canoniche in M(A⋊G), la proprietà universale e la formula corretta

\[
A\rtimes_\alpha G
=\overline{\operatorname{span}}\{\pi(a)u(f):a\in A,\ f\in C_C(G)\}.
\]

Togliere la falsa prima inclusione. Qui esiste un **vero motivo matematico** per discostarsi dalla formulazione della fonte.

### C4-07 — Funzionali sui moltiplicatori e GNS per L1(G,A)

**PDF:** fine di p. 115 e p. 116, formula (4.4); Proposition 4.4.6, pp. 116–117. **Tipo:** dipendenza strutturale e prova incompleta. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6170), `Petersen:767`, `Petersen:768`.

La formula Φ(t)(x)=φ(xu_t) valuta φ su un moltiplicatore, non necessariamente su un elemento del prodotto incrociato. L'estensione canonica deve essere costruita e dichiarata; la teoria dell'unitizzazione non basta. Per φ positiva si usa la GNS e l'estensione non degenere ai moltiplicatori; per i funzionali generali occorre precisare l'estensione lineare canonica. Il lemma di C4-05 può fornire questo raccordo.

La direzione (4)⇒(1) cita la prova della Proposition 3.6.14, che è stata completata per **L1(G)**. Non contiene automaticamente la costruzione per l'algebra di convoluzione **con coefficienti e azione** L1(G,A). La stima |φ(y)|≤||Φ||∞||y||1 è disponibile; vanno ancora scritti il pre-Hilbert GNS, la limitatezza della moltiplicazione a sinistra, il vettore ciclico nel caso non unitario e il passaggio alla norma universale. Non basta richiamare la GNS per C*-algebre prima di avere dimostrato la continuità per quella norma.

La fonte P 7.6.8 rinvia anch'essa a 7.1.9; secondo il protocollo del libro questo adattamento deve essere espanso. Le identità nei passaggi (2)⇒(3)⇒(4) sono compatibili con le convenzioni; esplicitare la discretizzazione con pesi positivi per passare dalla somma al doppio integrale. Eliminare inoltre il residuo `=\cdots` e usare coerentemente φ estesa, anziché introdurre `\widetilde\phi` e tornare subito a φ senza spiegazione.

### C4-08 — Topologia degli stati: unitizzazione e masse

**PDF:** Proposition 4.4.8, pp. 117–118. **Tipo:** prova da completare, enunciato non confutato. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6249), `Petersen:7610`.

La prova usa Φλ(t)(y*α_t(y)) per y∈Ã, mentre Φλ è stata definita solo su A. Inoltre i funzionali positivi ψλ di C*(G) non sono in generale stati, ma viene invocato il risultato del capitolo 3 formulato per stati. Occorre controllare la convergenza delle masse ψλ(e), non soltanto la convergenza debole-* sui coefficienti integrati.

**Raccordo necessario:** provare che una rete di stati convergente a uno stato converge sulle estensioni canoniche ai moltiplicatori; la dimostrazione usa un'approssimante identità e Cauchy–Schwarz. Quindi normalizzare ψλ quando la massa limite è positiva e trattare separatamente la massa limite zero. La polarizzazione scritta nel libro è corretta; il verso inverso per densità e limitatezza uniforme è corretto. P 7.6.10 contiene la stessa compressione della prova: non va trasformata in una critica all'enunciato.

### C4-09 — Ciclicità e passaggio da quasi ovunque a ovunque

**PDF:** Lemma 4.5.2, p. 118. **Tipo:** passaggio incompleto nella prova. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6301), `Petersen:772`.

La densità in L² dà l'annullamento quasi ovunque del coefficiente scalare. Dopo Lusin, la continuità su un compatto F arbitrario non implica l'annullamento in **ogni** punto di F: la misura ristretta a F può non avere supporto pieno. La conclusione simultanea per tutti gli x e tutti gli indici i non si ottiene unendo arbitrariamente insiemi nulli.

La prova si può riparare passando al supporto della misura finita ristretta a F, che ha complemento di misura nulla in F; ogni coefficiente continuo nullo quasi ovunque è nullo su questo stesso supporto. Bisogna dichiarare anche la versione vettoriale di Lusin, o dimostrare direttamente la densità con approssimazioni locali. P 7.7.2 contiene già la frase troppo rapida. Non è un controesempio alla ciclicità enunciata.

### C4-10 — Stati regolari: trascrizione, normalizzazione e rinvio

**PDF:** Proposition 4.5.3, p. 119; Definition 4.5.4, p. 119, e calcolo successivo a p. 120. **Tipo:** refuso matematico e precisazioni. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6327), `Petersen:773`, `Petersen:774`.

- Nell'enunciato scrivere **approximated in norm**, non «represented in norm». P 7.7.3 dice approssimazione.
- Nella prova esplicitare ||ξ_z||²=φ((z*×z)(e)) e la normalizzazione degli approssimanti: la densità dei vettori non fornisce automaticamente stati di norma uno.
- Alla riga 6383, nel secondo vettore del prodotto interno, **α_(t⁻¹)(z(s)) deve essere α_(s⁻¹)(z(s))**. P 7.7.4, p. 334, ha la variabile corretta. Le righe successive usano già quella corretta: è un errore di trascrizione localizzato.
- Il rinvio a Lemma 4.5.2 nella definizione del preduale è sbagliato: quel lemma riguarda ciclicità. Qui il risultato necessario è già enunciato nell'Appendice A, `thm:AppendixVonNeumann`, con la chiusura dell'immagine per restrizione. Non occorre duplicarlo. Definire A_+ e A_+^1 per questi spazi di coefficienti.

### C4-11 — Densità falsa degli stati vettoriali

**PDF:** Theorem 4.5.5, p. 120. **Tipo:** errore matematico nella prova, non nell'enunciato. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6390), `Petersen:775`.

La fedeltà di π non implica che i suoi stati vettoriali siano debolmente-* densi in S(A). Per A=M2(C), π la rappresentazione identità su C², questi stati hanno matrici densità di rango uno. Il loro insieme è compatto e non contiene la traccia normalizzata, la cui matrice densità è I/2. Quindi non è denso.

Non risolve il problema interpretare «contained» come «qualsiasi stato normale»: la prova usa poi che la GNS di ciascuno stato sia una **sottorappresentazione** di π, cosa falsa per la traccia di M2(C), la cui GNS ha dimensione quattro.

**Origine:** la prova di P 7.7.5, pp. 334–335, contiene lo stesso passaggio. W §7.2, formula (7.9) e Lemma 7.8 conferma l'enunciato attraverso un argomento diverso.

**Riparazione proposta, conservando il metodo:** usare l'inviluppo convesso degli stati vettoriali, oppure amplificare π in π⊗I su H⊗ℓ². Le combinazioni convesse finite diventano stati vettoriali dell'amplificazione; la rappresentazione regolare amplificata ha la stessa norma e lo stesso nucleo. Provare la densità per separazione, già nello stile del capitolo 3. Normalizzare inoltre i coefficienti approssimanti dividendo per φ_i((z*×z)(e)), che converge a 1 ma non è identicamente 1. La riparazione va svolta, non dichiarata fatta dall'audit.

### C4-12 — Coefficienti a supporto compatto: due raccordi analitici

**PDF:** Lemma 4.5.6, pp. 120–121. **Tipo:** prova incompleta. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6411), `Petersen:776`.

L'appartenenza a L²(G,Hψ) del campo ξ_t va giustificata senza sottintendere la separabilità di Hψ. Si può ottenere direttamente la continuità forte: nella GNS covariante di φ, identificando Hψ con la chiusura di π(A)ξ, il vettore costruito è P U_t*ξ, dove P è la proiezione su quel sottospazio. Questo rende trasparente la misurabilità e, con il supporto compatto e la limitatezza, l'integrabilità.

Il passaggio «y×f_j→y in L1, dunque φ(·f_j)→φ in norma» non segue dalla sola convergenza per ogni y. Per la convergenza in norma funzionale serve la stima uniforme ottenuta nella GNS:

\[
|\phi(yu(f_j)) - \phi(y)|
\leq \|y\|\,\|(U(f_j)-I)\xi\|\,\|\xi\|.
\]

Scegliere l'approssimante identità standard, per cui U(f_j)ξ→ξ. P 7.7.6 condensa questi passaggi; il libro li deve espandere. Richiamare la positività dell'estensione normale per concludere l'appartenenza al cono positivo, non soltanto allo spazio lineare A(A⋊G).

### C4-13 — Amenabilità e separabilità

**PDF:** Theorem 4.5.7 e Corollary 4.5.8, p. 121. **Tipo:** precisazioni dimostrative e ipotesi non definita. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6440).

L'argomento di amenabilità è quello di P 7.7.7 e il risultato è confermato da W 7.13. Vanno esplicitati: normalizzazione Ψ_i(e)=1, riduzione di Φ positiva non nulla alla norma uno, topologia della densità e conclusione sul nucleo del quoziente pieno→ridotto. Il capitolo 3 fornisce già gli approssimanti normalizzati: non serve un nuovo teorema di amenabilità.

L'espressione «(separable) C*-dynamical system» del corollario non è definita. Non confondere G separabile topologicamente con G a base numerabile. Formulare la clausola aggiuntiva con **G secondo numerabile e H separabile**, che garantisce L²(G,H) separabile, oppure dare prima una definizione precisa. La fedeltà senza la parentesi separabile resta l'immediata conseguenza dei risultati precedenti. P 7.7.8 usa una convenzione che il libro non ha importato.

### C4-14 — Prodotto tensoriale e densità nella stabilizzazione

**PDF:** Proposition 4.5.9, pp. 121–122; Lemma 4.5.10, nota a p. 122; Theorem 4.5.11, pp. 122–124. **Tipo:** definizione mancante e argomento di densità da espandere. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6458).

Il significato di A⊗K(L²(G)) come prodotto tensoriale spaziale e la sua indipendenza dalla realizzazione fedele non sono stati introdotti prima del primo uso. È sufficiente il caso con i compatti, costruito mediante operatori di rango finito e angoli matriciali; non occorre importare tutta la teoria dei prodotti tensoriali C*.

Nel Theorem 4.5.11 ho ricalcolato l'unitario w, i fattori Δ, l'operatore di rango uno v_fg e l'intreccio delle azioni. Queste formule sono corrette e corrispondono a P 7.7.12. Il testo deve però specificare che le approssimazioni uniformi si fanno con **supporti contenuti in un compatto comune**, così da controllare la norma L1 del prodotto incrociato. Va provata anche la densità del nucleo C_C(G×G,A) in C_C(G,C0(G,A)) nella topologia necessaria. Non basta una generica approssimazione uniforme su un gruppo non compatto.

Il Lemma 4.5.10 è corretto e ha una prova completa; la sua collocazione dentro una nota, spezzata fra pagine 121 e 122, è invece da eliminare. Portarlo nel testo prima della proposizione che lo usa, oppure incorporare il breve argomento nella prova.

### C4-15 — Fourier, misura duale e passaggio alla doppia dualità

**PDF:** §4.7, prima di Lemma 4.7.1, pp. 125–126; Lemma 4.7.1, pp. 126–128; Theorem 4.7.2, p. 128. **Tipo:** prerequisiti non dichiarati e passaggi di densità. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6714), `Petersen:791`, `Petersen:792`, `theorem:Takai`.

Il capitolo 3 costruisce il duale e l'identificazione C*(G)=C0(Ĝ), ma non ha dimostrato il teorema generale di Plancherel, fissato la **misura di Haar duale** e identificato topologicamente G con il doppio duale. Neppure l'Appendice A attuale enuncia questi risultati generali. Non si può introdurre il trasformato come «isometry onto» senza questo raccordo.

Fonti precise: F 4.25, pp. 99–100; 4.31, pp. 101–102; 4.32, pp. 102–103, con la normalizzazione a p. 98. Per i vettori di Hilbert si passa dapprima alle somme finite di tensori e poi alla chiusura. Il calcolo di intreccio delle convoluzioni va fatto sul nucleo integrabile, non trattando ogni integrale L² come un integrale puntuale assolutamente convergente.

Va inoltre esplicitata la densità delle trasformate in C0(G,A). Una volta forniti questi prerequisiti e la fedeltà regolare di C4-11, **il calcolo delle fasi di Lemma 4.7.1 è corretto**: il prodotto delle tre fasi è `overline((t,τ)) (t,σ)`, esattamente quello richiesto dall'unitario w. Le formule finali di equivarianza in Takai corrispondono a P 7.9.3 e W §7.1. Non è emerso un errore di segno nell'identificazione principale.

I teoremi generali di analisi armonica possono essere dichiarati con precisione fra i prerequisiti, secondo la regola delle appendici, oppure dimostrati prima dell'uso. La prova specialistica di Takai deve restare nel corpo del libro.

### C4-16 — «Stably isomorphic» richiede una precisazione

**PDF:** Theorem 4.7.2, p. 128. **Tipo:** conclusione troppo generale. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6793), `theorem:Takai`.

La formula con K(L²(G)) vale per G abeliano localmente compatto. La conclusione aggiunta «stably isomorphic to A», nel senso usuale della stabilizzazione con K(ℓ²(N)), non vale senza altre ipotesi. Prendere A=C e G un gruppo abeliano discreto non numerabile. K(ℓ²(G)) e la sua stabilizzazione sono non separabili; la stabilizzazione di C è separabile. Non possono essere isomorfe.

**Correzione:** mantenere il teorema generale e qualificare il corollario di isomorfismo stabile, per esempio assumendo G secondo numerabile. Definire prima «stable» e «stably isomorphic». La stabilità di A⊗K(H) quando H è infinito-dimensionale e la formula M_n(A) per G finito sono invece corrette. La frase contestata è un'aggiunta del libro rispetto a P 7.9.3. Le applicazioni successive a R, Z e T non incontrano questo controesempio.

### C4-17 — Identità locali e riferimenti da ripulire

**PDF e sorgente:**

| Posizione leggibile nel PDF | Rilievo | Puntamento |
|---|---|---|
| Proposition 4.6.2, p. 125, primo calcolo dopo (4.7) | Manca ξ nel membro sinistro `(uσ y u−σ)(t)`; il membro destro è una funzione vettoriale. Scrivere `(uσ y u−σ ξ)(t)`, come P 7.8.3. | [L6690](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6690) |
| Definition 4.6.1 e fine della Proposition 4.6.2, pp. 124–125 | Definire λ_f come forma integrata; dichiarare l'estensione dell'azione duale a M(B); specificare la continuità in norma nella terza condizione di Landstad. Il capitolo prova soltanto che A soddisfa le condizioni, non il teorema di ricostruzione di Landstad: non gli attribuire un obbligo di provare quest'ultimo. | [L6645](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6645) |
| Lemma 4.7.1, p. 127, righe intermedie dei due integrali doppi | β e l'azione duale vengono applicate a un coefficiente in A anziché alla funzione della variabile duale. Riscrivere l'azione sulla funzione, poi valutarla. Le formule espanse finali sono corrette. | [L6760](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6760) |
| Theorem 4.7.2, p. 128, «Regarding z as an element…» | `G×C0(G,A)` non è l'algebra ambiente: usare `C_C(G,C0(G,A))` o il prodotto incrociato appropriato. Il «cf. 4.7» deriva da un'etichetta nella prosa: riferirsi esplicitamente alla trasformazione definita all'inizio di §4.7. | [L6807](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6807) |

Il rinvio sbagliato al lemma di ciclicità è già registrato in C4-10; non è un secondo problema distinto. I rinvii a centralizzatori, prodotto di funzioni positive definite e approssimanti amenabili del capitolo 3 sono esistenti: le insufficienze di portata sono identificate in C4-04, C4-07 e C4-08.

### C4-18 — Struttura, fonti ed inglese

**Tipo:** interventi editoriali, con severità inferiore ai rilievi matematici.

| PDF | Intervento proposto | Sorgente |
|---|---|---|
| Exercise 4.1.1, p. 107 | È già interamente svolto: valutare la conversione in esempio. La classificazione dei sottogruppi chiusi del cerchio è invocata senza spiegazione; aggiungere il breve argomento con elementi di angolo arbitrariamente piccolo, oppure un rinvio interno effettivo. Non occorre importare un grande teorema. | [L5643](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L5643) |
| Fine di §4.2, p. 108 | Eliminare «In these notes, we will restrict … to … discrete groups»: contraddice §4.4 e il resto del capitolo. | [L5729](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L5729) |
| Lemma 4.3.3, p. 109 | «Defining … . we obtain» separa erroneamente la subordinata dalla principale. Scrivere «The formula … defines …». | [L5800](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L5800) |
| Proposition 4.4.6, p. 116 | «If φ is … . Let …» è un periodo incompleto; trasformare in «Let φ be …». | [L6200](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6200) |
| Definition 4.5.1, p. 118 | «for all … . We have» va unito correttamente alla formula. | [L6295](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6295) |
| Proposition 4.5.3, p. 119 | Eliminare la comma splice fra «is dense …» e «a short computation shows …». | [L6354](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6354) |
| §§4.4–4.7, pp. 111–128 | Attribuire esplicitamente a P le costruzioni e l'architettura delle prove. Le etichette `Petersen:...` non sono citazioni visibili. Conservare W come confronto indipendente, indicando correttamente la versione bibliografica. Uniformare prodotti interni a `\langle\cdot,\cdot\rangle`, `Aut` a operatore, Cauchy–Schwarz, qualifiche dei rinvii e punteggiatura finale delle formule. | [L5904](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L5904) |
| §4.8, pp. 128–129 | I quattro risultati numerati ripetono in quattro passi una sostituzione nella covarianza. Possibile riunirli in un unico esempio/proposizione svolta, mantenendo l'etichetta richiamata dal capitolo 5. È una proposta, non un errore matematico. | [L6829](https://github.com/riccardo2323-cpu/C--Algebras/blob/44b0a1c1ca24e7a9dfb804051628cfe3e7d757df/C_-algebras.tex#L6829) |

Le introduzioni del capitolo e delle sezioni sono già brevi e pertinenti. Non occorrono riempitivi né sottosezioni. La notazione C_C è una scelta deliberata da conservare. La ridondanza della definizione discreta seguita da quella generale è didatticamente sensata: basta esplicitare che le costruzioni coincidono nel caso discreto.

## Inventario completo

«Nessun rilievo autonomo» significa che il controllo non ha individuato un difetto ulteriore in quell'unità; non cancella le dipendenze aperte elencate sopra. Le pagine sono quelle **effettivamente stampate**, non una previsione ottenuta dalle sole righe TeX.

| Unità | PDF | Fonte/confronto | Esito |
|---|---:|---|---|
| Definition 4.1.1 | 107 | P 7.4.1; D VIII.1 | Corretta; `Aut` da uniformare. |
| Example 4.1.2 | 107 | D VIII.1 | Azione inversa e composizione corrette. |
| Example 4.1.3 | 107 | D VIII.1.1 | Corretto. |
| Exercise 4.1.1 con prova | 107 | Controllo diretto del sottogruppo del cerchio | C4-18, dettaglio elementare. |
| Definition 4.2.1 | 108 | P 7.4.8; W 2.31, 2.40 | C4-01 nel raccordo successivo. |
| Lemma 4.2.2 | 108 | Covarianza, calcolo diretto | Corretto. |
| Example 4.2.3 | 108 | D VIII.3, rappresentazione da misura invariante | Unitarietà e covarianza corrette. |
| Proposition 4.3.1 | 109 | D VIII.1 | Corretta per A unitaria; esplicitare la convenzione A≠0 quando si parla di una copia iniettiva del gruppo. |
| Proposition 4.3.2 | 109 | D VIII.1 | C4-02. |
| Lemma 4.3.3 | 109–110 | D VIII.1 | Calcoli corretti; C4-18. |
| Definition 4.3.4 e prova della norma | 110 | W 2.27; D VIII.1 | Separazione mediante δ_e⊗h e identità C* corrette. |
| Definition 4.3.5 | 110 | W 2.27 | Corretta; raccordo discreto/generale da esplicitare. |
| Lemma 4.4.1 | 111–112 | P 7.6.2–7.6.3 | Identità corrette, C4-03 per le premesse. |
| Proposition 4.4.2 | 112–114 | P 7.6.4; W 2.40 | C4-01, C4-04. |
| Definition 4.4.3 | 114 | P 7.6.5; W 2.28 | C4-05. |
| Theorem 4.4.4 | 114–115 | P 7.6.6; W 2.34, 2.40 | C4-05, C4-06. |
| Proposition 4.4.5 | 115 | W 3.17–3.19 | C4-05; architettura corretta. |
| Proposition 4.4.6 | 116–117 | P 7.6.8 | C4-07. |
| Corollary 4.4.7 | 117 | P 7.6.9; risultato interno sul prodotto di Schur | Corretto, subordinato a 4.4.6. |
| Proposition 4.4.8 | 117–118 | P 7.6.10 | C4-08. |
| Definition 4.5.1 | 118 | P 7.7.1; W §7.2 | Formula corretta; precisare gli spazi e C4-18. |
| Lemma 4.5.2 | 118 | P 7.7.2 | C4-09. |
| Proposition 4.5.3 | 119 | P 7.7.3 | C4-10. |
| Definition 4.5.4 e calcolo successivo | 119–120 | P 7.7.4; Appendice A | C4-10. |
| Theorem 4.5.5 | 120 | P 7.7.5; W 7.8 | C4-11. |
| Lemma 4.5.6 | 120–121 | P 7.7.6 | C4-12. |
| Theorem 4.5.7 | 121 | P 7.7.7; W 7.13 | C4-13 e dipendenze precedenti. |
| Corollary 4.5.8 | 121 | P 7.7.8 | C4-13. |
| Proposition 4.5.9 | 121–122 | P 7.7.11 | Azione corretta; C4-14. |
| Lemma 4.5.10 nella nota | 122 | Controllo diretto; argomento usato in P 7.7.11 | Prova corretta, collocazione da correggere. |
| Theorem 4.5.11 | 122–124 | P 7.7.12; W §7.1 | Intrecci corretti; C4-14 e C4-11. |
| Definition 4.6.1 | 124 | P 7.8.2 | C4-17, moltiplicatori e λ_f. |
| Proposition 4.6.2 | 124–125 | P 7.8.3 | Azione duale corretta; C4-17 e dipendenze. |
| Lemma 4.7.1 | 126–128 | P 7.9.2; W 7.2–7.3 | Intreccio corretto; C4-15, C4-17. |
| Theorem 4.7.2 | 128 | P 7.9.3; W 7.1 | Formula di Takai corretta; C4-15, C4-16. |
| Lemma 4.8.1 | 129 | D VIII.1.1, convenzione inversa esplicita | Corretto. |
| Proposition 4.8.2 | 129 | Covarianza | Corretta. |
| Corollary 4.8.3 | 129 | Calcolo diretto | Corretto. |
| Corollary 4.8.4 | 129 | Calcolo diretto; raccordo con §5.2 | Corretto; C4-18 soltanto editoriale. |

La prosa non numerata è coperta da C4-03 (algebre di convoluzione e integrazione), C4-07 (coefficienti), C4-10 (preduale e formula dei coefficienti), C4-15 (Fourier e azione triviale), C4-17–18 (notazione, riferimenti e raccordi). Non è stata esclusa dall'audit perché priva di un numero.

## Dipendenze successive e ordine di riparazione

I richiami espliciti successivi alle etichette del capitolo sono:

- §5.2, riga 6990: Corollary 4.8.4. Il segno è coerente: il capitolo 5 manda il generatore del toro nell'**aggiunto** W* dell'unitario del prodotto incrociato. Non cambiare il segno in §4.8.
- Costruzione della successione esatta per Thom, riga 11679: Proposition 4.4.5. L'esattezza piena è il risultato giusto; chiudere C4-05.
- Argomento Pimsner–Voiculescu, riga 11976: Theorem 4.7.2 e azione doppia. G=Z, dunque la precisazione di separabilità non indebolisce l'applicazione. Devono però essere chiuse le dipendenze dimostrative di Takai. È presente anche il richiamo testuale a Takai alla riga 11668.

Questi controlli riguardano il raccordo, non costituiscono un nuovo audit completo dei capitoli 5 e 12.

Ordine consigliato: (1) ipotesi e lemmi analitici/moltiplicatori; (2) ricostruzione e formulazione universale corretta; (3) GNS e topologia dei coefficienti; (4) ciclicità, fedeltà regolare e amenabilità; (5) prodotto tensoriale, Fourier e Takai; (6) revisione editoriale, compilazione e aggiornamento dei localizzatori.

**Controlli residui:** nessun segmento del capitolo è lasciato come campione non letto. Restano da effettuare le **correzioni** e il loro successivo ricontrollo; l'audit non li sostituisce. Il log della compilazione di riferimento è pulito, ma questo non certifica le prove. I PDF estranei all'audit presenti come file locali non tracciati non sono stati modificati né inclusi nella pubblicazione.
