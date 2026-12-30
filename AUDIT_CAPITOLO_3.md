# Capitolo 3 — Group C*-algebras

## Versione, perimetro ed esito

**Stato: AUDIT COMPLETO CON RILIEVI. Capitolo non ancora corretto.**

- Commit del sorgente: [`0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364`](https://github.com/riccardo2323-cpu/C--Algebras/commit/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364).
- Blob di `C_-algebras.tex`: `8a56250a49c2bac7a5e02c97512f2f0e3864025a`. Nessuna modifica locale al sorgente rispetto a questo commit durante la redazione del rapporto.
- Capitolo 3: righe **3262–4611**, PDF **pp. 71–94**. Pagine stampate e numerazione del visualizzatore coincidono. I localizzatori si riferiscono alla compilazione locale di questo sorgente, non a un PDF precedente presente su GitHub.
- Letti integralmente le **nove sezioni**, le **65 unità numerate** (incluse quelle senza label), i **38 ambienti di dimostrazione**, i **12 esercizi** e tutti i passaggi non numerati. Confrontate le fonti indicate sotto; controllati i richiami ai capitoli precedenti e quelli successivi alle label del capitolo.
- Il capitolo 3 è testualmente invariato rispetto al sorgente precedente `6186af8`: le modifiche del capitolo 2 spostano le righe, ma non costituiscono correzioni dei rilievi qui sotto.

**Verdetto:** il programma matematico è coerente e i principali teoremi sono risultati classici corretti nelle formulazioni appropriate. Il capitolo, però, **non soddisfa ancora la regola del libro sulle dimostrazioni complete**. La parte discreta richiede integrazioni prevalentemente locali; la parte localmente compatta importa parecchia teoria di Pedersen senza importarne i prerequisiti. Ci sono inoltre errori effettivi di formulazione e una disuguaglianza falsa nel contesto in cui è scritta. La dimostrazione di semplicità del gruppo libero dipende da un lemma di Powers attualmente citato, non dimostrato.

Questo è un controllo dell'intero capitolo, non una certificazione formale né una nuova verifica delle parti successive. «Nessun rilievo autonomo» nell'inventario significa che non è emerso un difetto ulteriore rispetto alle dipendenze esplicitamente registrate.


**Aggiornamento dei puntamenti:** rispetto all’audit del sorgente `f466eed`, il capitolo 3 e tutto il testo successivo sono stati confrontati integralmente e risultano identici. Le rifiniture e il corollario GNS non unitale nel capitolo 2 spostano le righe di +40 (incluse due righe per gli ultimi ritocchi tipografici); le pagine del capitolo 3 restano 71–94 e la numerazione dei suoi risultati non cambia. I riferimenti sono stati aggiornati alla nuova compilazione. Questo aggiornamento non è una nuova verifica bibliografica e non chiude alcun rilievo: il nuovo corollario riguarda C*-algebre, non L¹(G).

## Fonti confrontate

Le pagine sono quelle stampate nelle fonti. I passaggi delicati di Pedersen e Davidson sono stati controllati anche sulle immagini dei PDF, non soltanto sul testo estraibile.

| Sigla | Fonte effettivamente consultata | Perimetro e funzione |
|---|---|---|
| I | I. F. Putnam, *Lecture Notes on C*-algebras*, 3 gennaio 2019, PDF locale `Biblio/C_-algebras.pdf` | §§2.1–2.5, pp. 65–79, e §2.7, pp. 85–91: fonte diretta dei blocchi discreti, degli esercizi e del gruppo libero. |
| P | G. K. Pedersen, *C*-Algebras and Their Automorphism Groups*, seconda edizione, 2018, PDF locale `Biblio/Pedersen - C-star-algebras and their automorphism groups (Søren Eilers, Dorte Olesen etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf` | §§7.1.1–7.1.11, pp. 291–297; §§7.2.1–7.2.5, pp. 298–301; §§7.3.1–7.3.9, pp. 306–311. Fonte diretta della parte localmente compatta, dei coefficienti positivi e dell'amenabilità. |
| D | K. R. Davidson, *C*-Algebras by Example*, 1996, PDF locale `Biblio/736995336-C-algebras-by-example.pdf` | §VII.1, pp. 182–185; §VII.2, pp. 185–190; §VII.7, pp. 207–209. Controllo indipendente della costruzione delle algebre di gruppo, dell'amenabilità nel caso discreto e della stima di Powers. |

P e D non sono intercambiabili quanto a generalità: D VII.2.3 prova le proprietà di stabilità dell'amenabilità **per gruppi discreti**; D VII.2.5 dichiara esplicitamente di non provare lì il criterio completo per gruppi localmente compatti. Non lo si può usare come sostituto della prova generale di P 7.3.9.

L'articolo originale di Powers e la monografia di Greenleaf **non sono stati consultati direttamente in questo audit**. Non sono necessari per diagnosticare i punti riportati: la stima di Powers ha una dimostrazione completa in D VII.7.2–3, e le omissioni sull'amenabilità sono identificabili confrontando il testo con P. Eventuali future importazioni da Greenleaf richiederanno la lettura della fonte, non la sola citazione esistente nel libro.

## Rilievi

### C3-01 — Irriducibilità: caso nullo e classi di equivalenza

**Definizione 3.1.3, p. 72; Teorema 3.2.3, p. 73; Teorema 3.5.2, p. 79.** [Sorgente, definizione](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3314). Categoria: ipotesi mancante, effetto matematico certo.

La definizione ammette lo spazio di Hilbert nullo: i suoi soli sottospazi invarianti sono 0 e H, che coincidono. Nel capitolo 2, invece, una rappresentazione irriducibile deve essere non nulla. Pertanto la corrispondenza di irriducibilità del Teorema 3.2.3 ha un'eccezione non esclusa, e la descrizione mediante caratteri del Teorema 3.5.2 non comprende la rappresentazione su H=0. Occorre imporre **H≠0** nella definizione per gruppi.

Inoltre i caratteri identificano le rappresentazioni irriducibili **a meno di equivalenza unitaria**: uno spazio di Hilbert astratto unidimensionale non è letteralmente C. La prova del Teorema 3.5.2 rinvia a un esercizio del capitolo 2. Per il protocollo del libro va sostituito quel rinvio dimostrativo con la breve deduzione dal criterio di Schur già provato. I §§2.1 e 2.5 adottano le stesse abbreviazioni; P 7.1.6 e D VII.1 forniscono il controllo del risultato, non una giustificazione per lasciarle implicite.

### C3-02 — Rappresentazioni di ℓ¹(G): il verso inverso non è dimostrato

**Teorema 3.4.4, pp. 76–77**, label `theorem:244`; effetti su Definizione 3.4.5 e Teorema 3.4.6, p. 77. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3565). Categoria: prova incompleta, priorità alta.

La stima con la somma dei coefficienti dimostra che la rappresentazione costruita da un'unitaria di G si estende continuamente a ℓ¹(G). Non dimostra che **ogni** *-rappresentazione di ℓ¹(G), nel senso algebrico della Definizione 2.3.1, sia continua e coincida con quell'estensione. Questo è necessario per una corrispondenza biunivoca e per usare tutte le rappresentazioni nella norma universale.

Il risultato è vero. Nel caso unitalmente rappresentato si può esplicitare la catena

\[
\|\pi(a)\|^2=r(\pi(a^*a))\le r_{\ell^1(G)}(a^*a)\le\|a\|_1^2.
\]

L'inclusione degli spettri segue dal trasporto degli inversi; per una rappresentazione degenere si lavora sul sottospazio π(1)H e sul complemento nullo. Si ottiene così la continuità prima di usare la densità di CG. I 2.4.4 segue la stessa esposizione abbreviata. P 7.1.3, invece, introduce esplicitamente la **continuità** nelle rappresentazioni di un'algebra di Banach involutiva: quella convenzione non è stata importata nel libro. Va scelto e dimostrato un raccordo, non applicata tacitamente una nuova definizione.

### C3-03 — Piccole prove discrete e riferimenti da completare

**Proposizioni 3.1.5, 3.2.2 (p. 72), Teorema 3.2.3 (p. 73), Teoremi 3.3.1 (p. 74), 3.4.2 (pp. 75–76), 3.4.8 (p. 77).** [Inizio del blocco](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3326). Categoria: espansioni elementari e raccordi; non equiparare a C3-02 o C3-16.

- La Proposizione 3.1.5 dice soltanto che la prova è la stessa del caso algebrico: va scritta l'identità con u(g) e u(g⁻¹), poi la decomposizione ortogonale.
- La prova della Proposizione 3.2.2 espone la formula del prodotto, ma non conclude esplicitamente i due versi. L'indipendenza dei simboli di G dà il verso non immediato.
- Nel Teorema 3.2.3 moltiplicatività, involuzione e unicità dell'estensione lineare sono lasciate al lettore. Poche identità finite bastano; non occorre sostituire la prova.
- Il Teorema 3.3.1 richiama «the last theorem» per la fedeltà della rappresentazione regolare; il riferimento preciso è il **Teorema 3.2.5**, non il successivo risultato sulla traccia.
- Nel Teorema 3.4.2 la completezza di ℓ¹ è dichiarata standard e l'associatività della convoluzione infinita non è svolta. Per la seconda bastano la stima bilineare e la densità delle somme finite; la prima va provata o collegata a un prerequisito effettivamente enunciato.
- Il Teorema 3.4.8 invoca il lemma del capitolo 2 che norma gli **autoaggiunti**, mentre qui a è arbitrario. Esplicitare l'applicazione ad a*a e l'identità C*. Il risultato non è falso.

La fonte I conserva diverse di queste abbreviazioni. La regola interna del libro impone di espanderle. Sono state controllate anche le formule di 3.2.5 e 3.2.6: il libro ha già il coefficiente inverso e la coniugazione corretti; non vanno reintrodotti i refusi della fonte.

### C3-04 — Definizioni e prerequisiti all'ingresso del caso localmente compatto

**Dopo Definizione 3.1.1, p. 71; §3.6 prima della Proposizione 3.6.1, p. 81.** [Sorgente §3.6](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3842). Categoria: definizioni e dipendenze mancanti, priorità alta.

La definizione iniziale riguarda un gruppo discreto, dove la continuità è automatica. Nel passaggio ai gruppi localmente compatti occorre definire la rappresentazione fortemente continua e giustificare l'equivalenza con la continuità debole. La topologia **σ-debole** è menzionata senza definizione; l'Appendice A tratta le topologie debole e forte degli operatori, non introduce automaticamente tutto il preduale di B(H).

Si usano inoltre esistenza e unicità della misura di Haar, funzione modulare e formula d'inversione, struttura di Banach *-algebra di M(G), ideale L¹(G), continuità delle traslazioni e unità approssimate di L¹(G). Il testo le enuncia o le usa, ma non ne dà il fondamento interno. L'unità approssimata di una C*-algebra definita nel capitolo 1 non è, per definizione, un'unità approssimata di questa algebra di Banach.

P 7.1.1–3 e D VII.1 sono i punti di confronto: entrambi presuppongono teoria della misura e dell'integrazione sul gruppo. Per il nostro libro si possono enunciare in appendice i prerequisiti generali di misura, con fonte, ma le costruzioni specializzate impiegate nelle prove vanno svolte nel capitolo. Vanno anche definiti `unimodular` e Cᵇ(G).

La normalizzazione di Haar a massa uno per G compatto è legittima, ma per G finito differisce dalla misura di conteggio del primo blocco. Il raccordo è f↦|G|⁻¹∑f(g)g, non la semplice identificazione dei coefficienti. La convenzione sulla funzione modulare coincide con P: non c'è motivo di invertirla.

### C3-05 — Corrispondenza integrata e rappresentazione universale

**Proposizione 3.6.1, pp. 81–82; Definizione 3.6.2, p. 82**, label `Petersen:714`, `Petersen:715`. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3881). Categoria: prova incompleta e definizione non letteralmente valida.

Occorre verificare che l'integrale debole definisca un operatore limitato; moltiplicatività e involuzione mediante Fubini e Haar; convergenza forte delle unità approssimate nella rappresentazione non degenere. Nel verso inverso bisogna definire l'operatore sulle **somme finite** di vettori π(f)ξ, dimostrarne buona definizione e limite uniforme, poi continuità forte in s. Definirlo sui singoli vettori π(f)ξ non risolve da solo le relazioni lineari fra le diverse presentazioni. D, pp. 183–184, rende visibile il ruolo della convergenza forte; P 7.1.4 è più condensato.

La somma diretta di «tutte le rappresentazioni non degeneri» non è una costruzione su un insieme: comprende spazi di Hilbert di cardinalità arbitraria. Va scelta una famiglia rappresentativa di rappresentazioni cicliche con cardinalità controllata, o una costruzione equivalente mediante i funzionali positivi. P 7.1.5 usa la stessa abbreviazione, ma non la rende letteralmente corretta. Anche l'iniettività dell'inclusione di M(G) e l'estensione delle rappresentazioni alla chiusura universale vanno giustificate; la fedeltà della regolare su M(G) è in seguito soltanto affermata.

### C3-06 — Duale localmente compatto e teorema di Stone

**Proposizione 3.6.3 e Teorema 3.6.4, pp. 82–83**, label `Petersen:716`, `Petersen:717`. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3914). Categoria: dipendenze mancanti.

Il duale era stato definito solo per gruppi discreti. Qui occorrono i **caratteri continui** e la topologia appropriata, con il raccordo fra topologia compatta-aperta e quella indotta dai funzionali su L¹(G). Va anche giustificata l'identificazione del duale di R con R. Il teorema di Gelfand non unitalmente formulato è già disponibile nel capitolo 1: non è lui il risultato mancante.

La dimostrazione di Stone è più sviluppata di P 7.1.7, ma usa ancora come teoremi esterni la misura spettrale associata alla rappresentazione di C₀(R), il calcolo boreliano e il teorema spettrale per operatori autoaggiunti non limitati. L'Appendice A contiene il teorema spettrale **compatto autoaggiunto**, non questi tre risultati. La formula del dominio dell'operatore è appropriata; ciò che manca è la sua giustificazione nel sistema di dipendenze del libro. Non basta aver trasformato il rinvio in una formula per dichiarare completa la prova.

### C3-07 — Funzionali sui moltiplicatori e definizione di B₊(G)

**§3.6 dopo Stone e prima della Proposizione 3.6.5, p. 83**, formula (3.1), label `Petersen:718`; effetti su Proposizioni 3.6.6–7, pp. 84–85. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3961). Categoria: dominio e definizioni mancanti; un'affermazione falsa.

φ è inizialmente definito su C*(G), mentre δₜ appartiene in generale alla sua algebra dei moltiplicatori. Prima di scrivere φ(δₜ) occorre costruire l'estensione canonica appropriata, iniziando dai positivi e passando alle combinazioni lineari. La frase sulla continuità debole di φ su C*(G)'' presuppone inoltre l'estensione normale nella rappresentazione universale. Non è lecito affermare che un funzionale inizialmente definito su C*(G) sia già definito lì; «weak» va qualificato. Per la continuità sui δₜ basta il controllo sulla famiglia limitata di unitarie.

La definizione di B₊(G) omette le parole essenziali **immagine dei funzionali positivi**. P 7.1.8 le contiene: questa omissione è del libro. Serve poi la formula ||φ||=Φ(e) per positivi, usata nelle due proposizioni successive.

La frase «positive definite functions are precisely the Fourier transforms of bounded measures» è falsa senza **positive** davanti a measures. La trasformata della misura −δ₁ sul duale è la funzione costante −1, che non è positiva definita perché Φ(e)<0. La frase è già così in P 7.1.8, p. 294, verificato sul PDF. La conclusione B(G)=trasformate delle misure complesse finite rimane corretta: è la precedente identificazione di B₊ che va precisata.

### C3-08 — La GNS su L¹(G) non segue dalla GNS del capitolo 2

**Proposizione 3.6.5, pp. 83–84**, label `Petersen:719`. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3983). Categoria: prova incompleta, priorità alta.

Nel verso (4)⇒(1), L¹(G) non è una C*-algebra e può non avere unità. Il Teorema 2.4.1 riguarda invece una C*-algebra unitaria. Cauchy–Schwarz dà la forma positiva sul quoziente, ma **non** fornisce da sola la limitatezza della moltiplicazione sinistra o il vettore ciclico. Occorre una dimostrazione dedicata: ideale nullo, stima ||π(f)[g]||≤||f||₁||[g]||, non degenerazione, costruzione del vettore che realizza il funzionale e verifica del suo coefficiente su G. P 7.1.9 usa l'espressione «exactly as» per rinviare alla GNS; quel grado di condensazione non è sufficiente con le dipendenze presenti qui.

Nel verso (3)⇒(4), la riduzione della misura su un compatto a misure atomiche positive deve conservare massa e positività. Il richiamo a Krein–Milman va completato identificando gli estremi oppure sostituito con una quadratura mediante partizioni. Va anche giustificata la convergenza delle misure prodotto; si può usare Stone–Weierstrass sulle funzioni separabili. La formula finale alterna sᵢ e tᵢ senza introdurre due famiglie: uniformare l'indice, come registrato in C3-17.

Il punto ha effetti oltre il capitolo: la prova delle funzioni di tipo positivo per i prodotti incrociati richiama espressamente questo stesso passaggio. Non è sanato dall'avere reso completa la GNS unitaria nel capitolo 2.

### C3-09 — Coefficienti positivi e convergenza compatta: espansioni necessarie

**Proposizioni 3.6.6–7, pp. 84–85**, label `Petersen:7110`, `Petersen:7111`. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4029). Categoria: raccordi incompleti, non un nuovo controesempio ai teoremi.

Il calcolo del prodotto di Schur è valido e la decomposizione di Jordan ora è provata nel capitolo 2. Non va sostituito. Occorre però distinguere la norma di B(G), trasportata dal duale, dalla norma uniforme e provare l'identità di norma sul cono positivo, tramite C3-07.

Per 3.6.7, nel verso compatto-uniforme⇒debole-* la stima sull'intera coda della rete deriva dal valore in e; una rete convergente non è necessariamente globalmente limitata. Si può restringere a una coda. La convergenza degli integrali si prova dividendo G in un compatto e una coda di f in L¹, non usando senza spiegazione una convergenza dominata per reti. Nel verso inverso, la scelta di f e la valutazione di δₑ−f richiedono l'estensione del funzionale e l'unità approssimata. La convergenza uniforme finale segue da una copertura finita dell'immagine compatta t↦δₜ×f e dalla limitatezza dei funzionali: scrivere questo argomento al posto di «standard argument». P 7.1.10–11 conferma la struttura, che va conservata.

### C3-10 — Regolare, algebra di von Neumann e preduale

**§3.7, pp. 85–86**, Definizioni 3.7.1–2 e testo fino a «Define the map j», label `Petersen:722`. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4101). Categoria: dipendenze mancanti, priorità alta.

La regolare su M(G) è detta fedele senza prova; occorre recuperare la misura dalle convoluzioni con funzioni test. L'uguaglianza fra chiusura debole e bicommutante richiede il teorema del bicommutante: aver **definito** A'' nel capitolo 2 non lo dimostra. Né l'Appendice A.7, che tratta le topologie operatoriali e la compattezza della palla WOT, contiene questo teorema.

M(G) e l'algebra calligrafica 𝓜(G) vanno tenute distinte. Il simbolo 𝓜(G)\_* e le nozioni di funzionale normale e preduale entrano senza definizione adeguata. La chiusura in norma dei funzionali dati da somme di coefficienti, l'identificazione del loro cono positivo con somme di coefficienti diagonali e l'approssimazione in norma mediante funzioni di supporto compatto sono risultati, non definizioni automatiche. Sono usati nel seguito per A(G) e A₊(G). P 7.2.1–2 li usa dopo la propria teoria delle algebre di von Neumann, non dopo le sole definizioni.

Non ho rilevato un errore nella stima uniforme delle serie di coefficienti. Con il prodotto scalare lineare nella prima variabile va solo esplicitato, se si vogliono identificare le stesse coppie di vettori, il cambio di coniugazione e ordine. L'affermazione esistenziale che ogni elemento di A(G) sia una somma fₙ×f̃ₙ' non è confutata da quel cambio di convenzione.

### C3-11 — Dominio della convoluzione destra: qualificazione necessaria

**§3.7, p. 86, frase prima di «It is convenient to define»**, label `Petersen:723`. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4166). Categoria: affermazione non valida se letta con il dominio dichiarato Cᵇ(G).

ρ(Φ) è stato definito per jΦ∈L¹(G). Subito dopo si scrive che per Φ∈Cᵇ(G), ρ(Φ)≥0 equivale alla positività definita. Va conservata l'ipotesi di esistenza dell'operatore limitato, per esempio **Φ∈Cᵇ(G)∩jL¹(G)**, oppure precisare che si parla soltanto della forma quadratica.

Controesempio alla lettura senza restrizione: G=R, Φ=1. Φ è continua, limitata e positiva definita. Per g∈C_C(R) con integrale non nullo, g×Φ è una costante non nulla, quindi non appartiene a L²(R). Non esiste il preteso operatore limitato di convoluzione destra su L²(R). P 7.2.3 presenta la stessa frase nel contesto del dominio jL¹; va resa esplicita la restrizione contestuale. Le applicazioni successive a Φ di supporto compatto sono compatibili con questa correzione.

### C3-12 — Lemma della radice del coefficiente: tilde e limiti

**Lemma 3.7.3, p. 87**, label `Petersen:724`; conseguenza Proposizione 3.7.4. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4178). Categoria: refuso matematico certo e espansione della prova.

Nell'ultima formula il primo membro è ξ×ξ; deve essere **ξ×ξ̃**, come nell'enunciato. Infatti, con la convenzione del libro,

\[
(\xi\times\widetilde\xi)(t)=\int\xi(s)\overline{\xi(t^{-1}s)}\,ds
=\langle\xi,\lambda_t\xi\rangle.
\]

Il refuso compare anche nella pagina stampata 301 di P 7.2.4; è stato controllato sull'immagine. Non è un errore dell'estrazione del PDF.

La rete scelta deve essere un'unità approssimata positiva normalizzata con supporti che si restringono all'identità, così da giustificare il limite dei valori convoluti in e e in t. Esplicitare il controllo che rende ξλ di Cauchy, il passaggio al limite contro λ(f) e la convergenza dei coefficienti L². La dimostrazione per radice quadrata è quella della fonte e va mantenuta. La Proposizione 3.7.4 è poi corretta, una volta dimostrata anche la chiusura del cono in C3-10.

### C3-13 — Amenabilità: proprietà annunciate e densità degli stati

**Proposizioni 3.8.3–4 e testo intermedio, pp. 88–90**, label `Petersen:734`, `Petersen:737`. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4240). Categoria: prove incomplete, priorità alta per la catena generale.

Nel passaggio che costruisce una media topologicamente invariante occorre esplicitare ordine dei due limiti, limitatezza e indipendenza dalla funzione normalizzata ausiliaria. P 7.3.4 contiene la struttura, ma il libro non ha preparato tutti i fatti di convoluzione impiegati.

Dopo 3.8.3 si dichiarano amenabili i gruppi abeliani e compatti e si annunciano stabilità per sottogruppi chiusi, estensioni e unioni crescenti, senza dimostrazione. Sono risultati veri nelle ipotesi appropriate; non diventano risultati dimostrati perché riportati come prosa. D VII.2.1–2 fornisce una prova dell'amenabilità abeliana tramite punto fisso, da dimostrare a sua volta; D VII.2.3 tratta le chiusure solo nel caso discreto. P 7.3.5 rinvia invece alla letteratura per la generalità localmente compatta. L'affermazione sull'unicità della media di Haar va precisata nel suo dominio: l'unicità della misura invariante su C(G) non equivale automaticamente a qualunque nozione di media introdotta su altri spazi.

In 3.8.4 la densità debole-* degli stati normali non segue, in astratto, dalla sola frase «convex and separating». Serve un argomento di separazione che mostri che le densità positive L¹ normano i reali di L∞. Poi Hahn–Banach dà le approssimazioni finite simultanee; il passaggio ai compatti richiede continuità delle traslazioni e coperture finite. Precisare anche l'ordine dell'insieme diretto nell'ultimo verso. Si tratta di espandere la prova esistente di P 7.3.7, non di cambiare il criterio.

### C3-14 — La doppia disuguaglianza finale non vale per f complessa arbitraria

**Proposizione 3.8.5, pp. 90–91, ultima formula**, label `Petersen:738`. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4378). Categoria: errore matematico certo, correzione locale.

Nel primo verso si prende f=√g≥0; nel secondo si parte da f arbitraria e si pone g=|f|². Alla fine le due stime vengono unite come se valessero entrambe per la seconda scelta. Non è così.

Prendere G=Z/2={e,a}, Haar normalizzata, f(e)=1 e f(a)=−1. Allora ||f||₂=1, g=1 e λₐf=−f. Perciò

\[
|1-(f\times\widetilde f)(a)|^2=|1-(-1)|^2=4,
\qquad \|g-\lambda_ag\|_1=0.
\]

La prima disuguaglianza della catena finale direbbe 4≤0. **Il teorema resta valido**: i due versi sono già dimostrati separatamente con le scelte corrette. Basta mantenerli separati, oppure restringere esplicitamente la catena finale a f≥0. La precedente correzione dell'uguaglianza con |f+λₛf| è corretta e va conservata. P 7.3.8, p. 310, presenta anche la stessa unione impropria delle due stime: copiare la fonte non elimina il problema.

### C3-15 — Criterio di fedeltà della regolare: densità positiva da provare

**Teorema 3.8.6, p. 91**, label `Petersen:739`. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4385). Categoria: raccordo sostanziale incompleto.

Nel verso inverso, dalla fedeltà si ottiene che il preduale ristretto separa gli elementi, quindi una densità lineare debole-*. Non segue **solo da questa affermazione** la densità degli stati normali negli stati, con positività e norma uno. Il Teorema 3.6.7 si applica agli stati, non a una generica rete di funzionali del sottospazio lineare. Va provata la densità positiva normalizzata nella rappresentazione fedele tramite separazione e il fatto che i funzionali vettoriali positivi normano gli operatori autoaggiunti. Una formulazione unitaria evita problemi; nel caso non unitalmente rappresentato serve il raccordo con i moltiplicatori o l'unitizzazione.

Nel verso diretto, sostituendo Φᵢ con coefficienti di supporto compatto occorre rinormalizzare il valore in e, che tende a uno. La rinormalizzazione non distrugge l'approssimazione, ma va scritta. P 7.3.9 comprime entrambi i raccordi; D VII.2.5 non offre una prova alternativa generale. Questo rilievo non confuta il criterio classico: impedisce di chiamare già autonoma la prova presente nel libro.

### C3-16 — Powers è citato; le conseguenze dipendono da quella prova mancante

**Lemma 3.9.3 e Lemma 3.9.4, p. 93; Teoremi 3.9.5–6, pp. 93–94**, label `lemma:powers-averaging`, `lemma:277`, `theorem:272`, `theorem:273`. [Sorgente](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4498). Categoria: prova mancante, priorità alta.

Il Lemma 3.9.3 ha un ambiente proof, ma il contenuto è un rinvio alla stima di Powers. Non contiene la stima operatoriale che giustifica il limite. È precisamente una delle cose che il protocollo vieta nei capitoli ordinari.

La fonte utilizzabile è **D, Lemma VII.7.2 e Corollary VII.7.3, pp. 207–208**: decomposizione di ℓ²(F₂) secondo l'inizio delle parole, lemma matriciale a blocchi e stima 2/√M. Per una parola non appartenente a ⟨a⟩ si scrive w=aᵏw₀aˡ con w₀ che inizia e finisce con una lettera b o b⁻¹. La stima si applica a w₀; i fattori unitari fissi non cambiano la norma. Questo è il contenuto da importare con prova, non soltanto il suo nome. I 2.7.5–6 contiene la stessa strategia, ma D fornisce una versione più affidabile del calcolo a blocchi e della costante.

Il Lemma 3.9.4 ha già un argomento corretto di passaggio alle somme finite e poi alla chiusura; non ho trovato un ulteriore difetto nel limite congiunto. Semplicità e unicità della traccia seguono correttamente una volta inserito Powers. Nel Teorema 3.9.5 «no finite-dimensional representations» deve però diventare **no nonzero finite-dimensional representations**, e la conseguenza va dimostrata: una rappresentazione non nulla sarebbe iniettiva per semplicità, impossibile da un'algebra infinito-dimensionale in una matrice finita. La rappresentazione zero esiste sempre.

### C3-17 — Riferimenti, esercizi e bozze

Categoria: errori locali certi o ambiguità da eliminare. Nessuno richiede una nuova teoria.

| Punto nel PDF | Diagnosi e intervento |
|---|---|
| Example 3.3.3, p. 75 | `\thicksim =` non è il simbolo dell'isomorfismo: usare `\cong`. L'esito M₂(C)⊕C⊕C è corretto. |
| Exercise 3.3.1, p. 75 | Chiede una prova senza classi di coniugio ma rinvia proprio al teorema delle classi. Il rinvio utile è **Proposition 3.2.2**, che esclude l'algebra commutativa, insieme alla somma dei quadrati delle dimensioni. In I l'indicazione è 2.2.2, non 2.3.2: rinvio trascritto male. |
| Exercise 3.4.1, p. 78 | Nella formula della regolare correggere `δ_g h` in `δ_{gh}`. Definire S∞, specificando se si intende il gruppo delle permutazioni a supporto finito. |
| Proposition 3.5.4, p. 80 | Uniformare ξ/χ nel breve argomento sul carattere di Z; non sono due oggetti diversi. |
| Proposition 3.6.5, p. 84, (3)⇒(4) | La somma finita cambia sᵢ in tᵢ senza dichiararlo: usare un'unica famiglia. Anche P 7.1.9 presenta il cambio di lettera. |
| Proposition 3.6.6, p. 84 | Terminare la formula del prodotto di Schur con punteggiatura; rendere esplicita la somma su k. |
| Dopo Stone, p. 83; Lemma 3.7.3, p. 87 | Ci sono display seguiti da un punto e poi da «which» minuscolo: raccordare la frase, senza cambiare la formula. |
| Theorem 3.8.6, p. 91 | Manca il punto dopo «zero kernel in C*(G)». |
| §3.9, p. 92, presentazione del gruppo libero | Mettere e in matematica; esplicitare il lemma di riduzione delle parole e la proprietà universale, oppure dichiarare con precisione il prerequisito di teoria dei gruppi. La sola descrizione della cancellazione non è ancora una prova dell'unicità della parola ridotta. |
| Theorem 3.9.1, p. 92 | Esplicitare la deduzione dell'unicità dai generatori; nella costruzione matriciale trattare separatamente il caso n=1, in cui il disegno a più righe degenera. |
| Exercise 3.9.2, p. 94 | Precisare **τ=Tr/N** e scrivere τ(c)I_N. Con la traccia non normalizzata, c=e₁₁ dà a sinistra I_N/N e a destra I_N. La convenzione precedente del libro suggerisce la traccia normalizzata, ma «usual trace» la rende ambigua. |
| Exercise 3.9.3, p. 94 | `C*(G)` deve essere `C*(F₂)`. Per G arbitrario l'affermazione è falsa, ad esempio per il gruppo banale. Per F₂ i caratteri a↦z, b↦w danno stati traciali distinti. |

Nel capitolo convivono `<...>`, `\langle...\rangle` e `(f|g)`, oltre a `\hat`/`\widehat` e più grafie di non-degenerate. La convenzione di linearità è compatibile con le prove, ma va uniformata la notazione senza cambiarne il senso. Completare anche le attribuzioni a I per §§3.1–5 e 3.9 e a P per §§3.6–8: le label interne `Petersen:...` non sono citazioni bibliografiche. Le nove sezioni hanno una progressione sensata; non propongo sottosezioni né capitoli di riepilogo aggiuntivi.

## Inventario completo

**Legenda:** «OK» = nessun rilievo autonomo nel controllo, fatte salve le dipendenze registrate; «C3-xx» = rimando al rilievo, che contiene diagnosi ed evidenza. Le pagine indicano l'inizio dell'unità; le dimostrazioni possono continuare alla pagina seguente. I link sono fissati al commit esaminato. I simboli `—` nella colonna delle label indicano unità che il sorgente lascia senza etichetta: non sono state aggiunte label per eseguire l'audit.

| Unità e pagina PDF | Label e riga | Esito |
|---|---|---|
| Definition 3.1.1, p. 71 | —; [L3275](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3275) | C3-04 |
| Definition 3.1.2, p. 71 | —; [L3293](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3293) | OK; formule della regolare |
| Definition 3.1.3, p. 72 | —; [L3314](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3314) | C3-01 |
| Definition 3.1.4, p. 72 | —; [L3321](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3321) | OK; famiglia indicizzata da un insieme |
| Proposition 3.1.5, p. 72 | —; [L3326](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3326) | C3-03 |
| Definition 3.2.1, p. 72 | —; [L3340](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3340) | OK |
| Proposition 3.2.2, p. 72 | `prop:222`; [L3351](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3351) | C3-03 |
| Theorem 3.2.3, p. 73 | `theorem:223`; [L3363](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3363) | C3-01, C3-03 |
| Proposition 3.2.4, p. 73 | —; [L3392](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3392) | OK; formula finita |
| Theorem 3.2.5, p. 73 | `theorem:225`; [L3400](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3400) | OK; coefficiente inverso corretto |
| Theorem 3.2.6, p. 73 | —; [L3414](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3414) | OK; positività e ciclicità |
| Exercise 3.2.1, p. 74 | —; [L3437](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3437) | OK; completamento diretto, cfr. testo non numerato |
| Theorem 3.3.1, p. 74 | —; [L3448](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3448) | C3-03 |
| Theorem 3.3.2, p. 74 | `theorem:232`; [L3466](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3466) | OK; il confronto fra numero di classi e blocchi è presente |
| Example 3.3.3, p. 75 | `example:233`; [L3498](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3498) | C3-17 |
| Exercise 3.3.1, p. 75 | —; [L3506](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3506) | C3-17 |
| Exercise 3.3.2, p. 75 | —; [L3510](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3510) | OK; dimensioni 1,1,2,3,3 |
| Definition 3.4.1, p. 75 | —; [L3519](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3519) | OK |
| Theorem 3.4.2, p. 75 | —; [L3525](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3525) | C3-03 |
| Theorem 3.4.3, p. 76 | —; [L3556](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3556) | OK |
| Theorem 3.4.4, p. 76 | `theorem:244`; [L3565](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3565) | C3-02 |
| Definition 3.4.5, p. 77 | `def:245`; [L3604](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3604) | C3-02; definizione altrimenti corretta |
| Theorem 3.4.6, p. 77 | —; [L3610](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3610) | C3-02; completamento altrimenti corretto |
| Proposition 3.4.7, p. 77 | —; [L3624](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3624) | OK, con C3-02 |
| Theorem 3.4.8, p. 77 | —; [L3634](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3634) | C3-03 |
| Definition 3.4.9, p. 77 | —; [L3645](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3645) | OK |
| Theorem 3.4.10, p. 78 | `theorem:2410`; [L3652](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3652) | OK; esplicitare la suriettività quando usata |
| Theorem 3.4.11, p. 78 | —; [L3662](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3662) | OK; prolungamento della traccia |
| Exercise 3.4.1, p. 78 | —; [L3683](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3683) | C3-17; criterio ICC verificato |
| Exercise 3.4.2, p. 78 | —; [L3699](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3699) | OK; recupero dei coefficienti dalla regolare |
| Definition 3.5.1, p. 79 | —; [L3710](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3710) | OK nel caso discreto |
| Theorem 3.5.2, p. 79 | —; [L3716](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3716) | C3-01 |
| Theorem 3.5.3, p. 79 | —; [L3727](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3727) | OK; esplicitare continuità delle operazioni puntuali |
| Proposition 3.5.4, p. 80 | —; [L3780](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3780) | C3-17 |
| Theorem 3.5.5, p. 80 | `theorem:255`; [L3793](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3793) | OK, con C3-01–02 |
| Exercise 3.5.1, p. 80 | `ex:251`; [L3816](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3816) | OK; radici n-esime |
| Exercise 3.5.2, p. 80 | —; [L3820](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3820) | OK; idempotenti della trasformata finita |
| Exercise 3.5.3, p. 80 | —; [L3826](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3826) | OK; solenoide diadico |
| Exercise 3.5.4, p. 80 | —; [L3838](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3838) | OK; interi 2-adici |
| Proposition 3.6.1, p. 81 | `Petersen:714`; [L3881](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3881) | C3-04–05 |
| Definition 3.6.2, p. 82 | `Petersen:715`; [L3907](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3907) | C3-05 |
| Proposition 3.6.3, p. 82 | `Petersen:716`; [L3914](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3914) | C3-06 |
| Theorem 3.6.4, p. 82 | `Petersen:717`; [L3923](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3923) | C3-06 |
| Proposition 3.6.5, p. 83 | `Petersen:719`; [L3983](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L3983) | C3-07–08 |
| Proposition 3.6.6, p. 84 | `Petersen:7110`; [L4029](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4029) | C3-07, C3-09 |
| Proposition 3.6.7, p. 84 | `Petersen:7111`; [L4054](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4054) | C3-07, C3-09 |
| Definition 3.7.1, p. 85 | —; [L4119](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4119) | C3-05, C3-10 |
| Definition 3.7.2, p. 86 | —; [L4130](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4130) | C3-10 |
| Lemma 3.7.3, p. 87 | `Petersen:724`; [L4178](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4178) | C3-11–12 |
| Proposition 3.7.4, p. 87 | `Petersen:725`; [L4203](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4203) | C3-10–12 |
| Definition 3.8.1, p. 87 | —; [L4217](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4217) | OK; convenzioni delle traslazioni |
| Definition 3.8.2, p. 87 | —; [L4235](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4235) | OK; C3-13 per le equivalenze |
| Proposition 3.8.3, p. 88 | `Petersen:734`; [L4240](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4240) | C3-13 |
| Proposition 3.8.4, p. 89 | `Petersen:737`; [L4298](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4298) | C3-13 |
| Proposition 3.8.5, p. 90 | `Petersen:738`; [L4350](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4350) | C3-14 |
| Theorem 3.8.6, p. 91 | `Petersen:739`; [L4385](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4385) | C3-15 e dipendenze |
| Theorem 3.9.1, p. 92 | —; [L4437](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4437) | C3-17 |
| Theorem 3.9.2, p. 92 | `theorem:274`; [L4480](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4480) | OK; fedeltà della traccia |
| Lemma 3.9.3, p. 93 | `lemma:powers-averaging`; [L4498](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4498) | C3-16 |
| Lemma 3.9.4, p. 93 | `lemma:277`; [L4511](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4511) | OK condizionatamente a C3-16 |
| Theorem 3.9.5, p. 93 | `theorem:272`; [L4538](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4538) | C3-16 |
| Theorem 3.9.6, p. 93 | `theorem:273`; [L4551](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4551) | OK condizionatamente a C3-16 |
| Exercise 3.9.1, p. 94 | —; [L4561](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4561) | OK; media sulla diagonale |
| Exercise 3.9.2, p. 94 | —; [L4586](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4586) | C3-17 |
| Exercise 3.9.3, p. 94 | —; [L4608](https://github.com/riccardo2323-cpu/C--Algebras/blob/0b64fbf5eaaedf17c6cbd91c045f2e75a3fc9364/C_-algebras.tex#L4608) | C3-17 |

## Testo non numerato e dipendenze

| Blocco nel PDF | Controllo |
|---|---|
| Introduzione del capitolo e §3.1, p. 71 | Progressione coerente; continuità e topologie: C3-04. |
| §3.2, pp. 72–74 | Operazioni finite e traccia controllate; applicare la GNS nell'esercizio significa costruire direttamente il completamento ℓ² e gli operatori limitati, non applicare letteralmente il solo teorema per C*-algebre. |
| §3.3, pp. 74–75 | Classificazione finita coerente con il capitolo 1; nessuna necessità di importare teoria aggiuntiva dei caratteri. S₄ dà dimensioni 1,1,2,3,3. |
| §3.4, pp. 75–78 | Norma universale e ridotta coerenti, salva C3-02; la mappa canonica ha immagine chiusa e densa, quindi è suriettiva: rendere esplicito il fatto quando viene usato come quoziente. |
| §3.5, pp. 79–80 | Duale discreto compatto e trasformata di Gelfand verificati. Gli esercizi sui diadici descrivono il solenoide e, per il quoziente per Z, il gruppo degli interi 2-adici; nessuna richiesta impossibile individuata. |
| §3.6, pp. 81–85 | Haar, M(G), L¹(G), rappresentazione universale, moltiplicatori, B(G): C3-04–09. Il problema principale è la mancanza delle interfacce dimostrative, non la scelta di Δ. |
| §3.7, pp. 85–87 | Regolare, preduale, A(G), involuzione j e convoluzione destra: C3-10–12. La stima di Young e le identità di j sono compatibili con la convenzione di Haar della fonte; i cambi di variabile devono essere scritti. |
| §3.8, pp. 87–91 | Definizioni delle traslazioni e degli spazi uniformemente continui coerenti con P; medie, chiusure e densità: C3-13–15. |
| §3.9, pp. 91–94 | Parole ridotte e proprietà universale: C3-17; fedeltà della traccia, doppia media e conseguenze: C3-16. |

I richiami esterni alle label del capitolo sono stati cercati e letti nel loro contesto. Nel capitolo 4, alle righe **5245, 5260, 5274, 5281, 5462** di questa versione, ricorrono rispettivamente la GNS per funzioni di tipo positivo, il prodotto di Schur, il criterio di positività, la convergenza compatta dei coefficienti e l'approssimazione amenabile. Il primo e gli ultimi dipendono dalle interfacce aperte C3-08–15. Il calcolo del prodotto di Schur non ha invece un difetto autonomo. Questo controllo dei richiami non equivale a un audit delle prove del capitolo 4.

## Ordine di correzione suggerito

1. Correzioni certe e locali: C3-01, C3-07 (cono e misure positive), C3-11, C3-12 (tilde), C3-14 e C3-17.
2. Completare la parte discreta e Powers: C3-02–03 e C3-16. D offre già la prova necessaria per quest'ultimo, senza un nuovo risultato di ricerca.
3. Costruire le dipendenze localmente compatte nell'ordine Haar/L¹ → rappresentazioni integrate e GNS → coefficienti/preduale → amenabilità. Per Stone decidere dove collocare i prerequisiti spettrali generali: enunciati precisi in appendice sono ammessi, un rinvio non dichiarato nella prova no.
4. Ricontrollare le conseguenze richiamate nel capitolo 4 dopo la correzione; non segnarle come dimostrate per il solo fatto che il capitolo 2 è stato sistemato.

Non restano porzioni del capitolo escluse dal presente audit. Restano **le correzioni elencate**, che non sono state effettuate in questa consegna, e le dimostrazioni da aggiungere. Il libro completo compilato ha **871 pagine**; il log finale non contiene warning LaTeX, riferimenti indefiniti, overfull o underfull. La compilazione verifica il documento e i riferimenti; non certifica queste prove mancanti.
