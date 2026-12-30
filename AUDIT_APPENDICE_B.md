# Ricontrollo completo dell’Appendice B dopo le correzioni

## Versione, perimetro e verdetto

**CORRETTA E RICONTROLLATA — nessun rilievo aperto fra B-01–B-08 e B-R01.**

- Sorgente: commit [e0e0e60d96aad26fc706e3f83b17f5ce121225bc](https://github.com/riccardo2323-cpu/C--Algebras/commit/e0e0e60d96aad26fc706e3f83b17f5ce121225bc), blob `37669a26102a5410289f885637ddc0da384956c2`.
- Perimetro integrale: `app:DifferentialGeometry`, sezioni B.1–B.7, 18 ambienti numerati e tutti i paragrafi intermedi. Controllato anche il raccordo nella prova di Theorem 83.3.1.
- PDF ricompilato: 869 pagine. Appendice B: **pp. 853–861**. I numeri sono quelli stampati nel PDF; le etichette sono rimaste stabili.
- Compilazione stabilizzata: nessun errore, warning LaTeX, riferimento indefinito, overfull o underfull. Ispezionate le nove pagine dell’appendice e la pagina 748 del raccordo Serre–Swan.
- La diagnosi precedente è conservata nella storia Git. Questo è il rapporto sul testo corretto, non una seconda lista di problemi già risolti.

Il ricontrollo ha coperto enunciati, prove, convenzioni, campi scalari, domini e dipendenze. Non sono emersi ulteriori errori nei passaggi esaminati. Il verdetto non pretende una garanzia assoluta di infallibilità.

Nota di aggiornamento: la verifica matematica di B resta quella effettuata su `7faa77f`. Il suo testo e il raccordo Serre–Swan non sono cambiati nella correzione del capitolo 1; qui sono aggiornati soltanto commit, blob, righe e pagine.

## Chiusura dei rilievi

| ID | Posizione riconoscibile nel PDF | Correzione e verifica |
|---|---|---|
| B-01 | Corollary B.6.4, p. 860 | Aggiunta M connessa. La propagazione del multiplo scalare per trasporto ora copre esattamente il dominio dell’enunciato. |
| B-02 | §B.6 e Theorem B.6.1, pp. 859–860 | Cammini e sezioni continui, lisci sui pezzi di una suddivisione finita. ODE imposta su ciascun pezzo; suddivisione raffinata nei punti angolosi e nelle carte. Esistenza globale sul pezzo e dipendenza liscia precisate. |
| B-03 | Prodotto L² in §B.2, p. 855 | Dominio delle forme lisce quadrato-integrabili; incluse quelle a supporto compatto. Su M compatta sono ammesse tutte le forme lisce. |
| B-04 | Ipotesi iniziali, B.1–B.2, pp. 853–855 | E complesso, TM e T*M reali, u(E) reale; derivazioni su funzioni reali, estensione complessa esplicita; convenzione hermitiana seconda-variabile e traduzione da Kobayashi–Nomizu dichiarate. |
| B-05 | B.1.1 e B.4.2, pp. 853–854, 857 | Definiti pr₁, mappe lisce/diffeomorfismi e parentesi dei campi. Forma locale A su U, cambio di frame esplicito, verifica dell’incollamento dell’estensione covariante. |
| B-06 | Proposition B.4.5, p. 858 | Provata la non-vuotezza con connessioni piatte nei frame unitari e partizione localmente finita. Provata localmente la rappresentazione delle differenze mediante 1-forme a valori in End(E). Nessun uso circolare di Serre–Swan. |
| B-07 | Orientazione, B.3.2 e B.5.1, pp. 855–859 | Dimensione n≥1 nel discorso orientazione/integrazione e in Stokes; formula dell’aggiunto per 1≤r≤n e aggiunto nullo in grado zero. Atlante orientato distinto dall’intero atlante liscio. |
| B-08 | Introduzione e citazioni locali | Precisati fonte, localizzatori e adattamenti: Lee per forme e partizioni, Kobayashi–Nomizu per connessioni/trasporto, Atiyah–Bott per l’aggiunto covariante. Esplicitata la normalizzazione del wedge. |
| B-R01 | Theorem 83.3.1, p. 748, righe 46947–46963 | La trivializzazione φⱼ non viene più moltiplicata come un vettore. Si usa vⱼ=pr₂∘φⱼ e si conserva la coordinata di base nell’immersione ι. Esplicitata la ripetizione del ricoprimento richiesta dalla partizione quadratica. |

## Secondo controllo matematico delle prove

- La partizione quadratica ha denominatore strettamente positivo; l’estensione per zero è liscia perché i supporti sono interni alle carte. Per il caso non compatto è richiamato esplicitamente il teorema generale di partizione localmente finita di Lee: è un prerequisito esterno ammesso in appendice.
- La prova di Stokes continua a usare soltanto il caso senza bordo dichiarato: somma finita, estensione per zero, Fubini e teorema fondamentale del calcolo.
- Per e′=eg si ha s′=g⁻¹s e A′=g⁻¹Ag+g⁻¹dg. La regola di prodotto mostra che le estensioni locali di d∇ coincidono su tutte le forme. Non si presume che ogni sezione globale sia un unico tensore elementare.
- La media delle connessioni locali soddisfa Leibniz perché la somma dei pesi vale uno. I pesi reali conservano la compatibilità hermitiana. La differenza fra due connessioni è C∞-lineare e quindi una forma tensoriale; il testo giustifica questo passaggio tramite cutoff e frame.
- Ricontrollati i segni di F=dA+A∧A, Bianchi e aggiunto graduato. Nell’aggiunto di Hodge la parità n(r+1)+1+(n−r+1)(r−1) coincide con r modulo 2. Sulle 2-forme di una superficie risulta −*d∇*.
- Nel trasporto parallelo il coefficiente dell’ODE è limitato su ciascun pezzo compatto; il limite esponenziale impedisce esplosioni. Unicità, concatenazione e inversione sono compatibili con le convenzioni adottate.
- Per gli endomorfismi paralleli, Φᵧ=Pγ T Pγ⁻¹ è indipendente dal cammino per la commutazione con l’olonomia. La scelta locale di segmenti radiali dà liscezza; l’identità lungo ogni cammino dà parallelità. Non è richiesta semplice connessione.
- Nel corollario irreducibile la diagonalizzazione di un endomorfismo skew-adjoint fornisce un solo autospazio; la connessione di M rende unico il valore scalare su tutta M.
- Ricontrollate trasformazione di gauge e variazione F∇₊ₜₐ=F∇+t d∇a+t²a∧a. Nessuna modifica alle formule centrali era necessaria.
- Nel raccordo Serre–Swan la nuova immersione ha valori nel fibrato banale e conserva il prodotto hermitiano perché Σρⱼ²=1. Non è stata modificata la conclusione del teorema.

## Inventario completo aggiornato

| Unità PDF | Pagina | Prima riga TeX | Esito |
|---|---:|---:|---|
| Definition B.1.1 — smooth complex vector bundle | 853–854 | 53128 | Verificata |
| Definition B.1.2 — Hermitian metric | 854 | 53167 | Verificata |
| Definition B.2.1 — Hodge star | 855 | 53238 | Verificata |
| Proposition B.2.2 — Elementary Hodge identities | 855 | 53252 | Enunciato e prova verificati |
| Lemma B.3.1 — Squared partitions of unity | 856 | 53306 | Enunciato e prova verificati |
| Theorem B.3.2 — Stokes for a closed manifold | 856 | 53354 | Enunciato e prova verificati |
| Definition B.4.1 — Connection | 857 | 53391 | Verificata |
| Proposition B.4.2 — Extension and local form | 857 | 53411 | Enunciato e prova verificati |
| Definition B.4.3 — Curvature | 857 | 53451 | Verificata |
| Proposition B.4.4 — Local curvature and Bianchi | 857–858 | 53461 | Enunciato e prova verificati |
| Proposition B.4.5 — Affine Hermitian connections | 858 | 53512 | Esistenza e struttura affine verificate |
| Theorem B.5.1 — Covariant Hodge-adjoint formula | 858–859 | 53549 | Enunciato e prova verificati |
| Theorem B.6.1 — Parallel transport | 859–860 | 53609 | Enunciato e prova verificati |
| Definition B.6.2 — Holonomy and irreducibility | 860 | 53652 | Verificata |
| Proposition B.6.3 — Parallel endomorphisms and holonomy | 860 | 53664 | Enunciato e prova verificati |
| Corollary B.6.4 — Irreducible holonomy | 860 | 53700 | Enunciato corretto e prova verificati |
| Definition B.7.1 — Gauge group | 860 | 53718 | Verificata |
| Proposition B.7.2 — Gauge covariance | 861 | 53728 | Enunciato e prova verificati |

Controllati anche tutti i paragrafi fuori dagli ambienti: varietà e derivazioni; frame e fibrati indotti; U(r) e u(r); algebra esterna e orientazione; integrazione e prodotto L²; esistenza delle metriche; connessione indotta sugli endomorfismi; riduzione dell’aggiunto alle superfici; sezioni lungo cammini; cambiamento del punto base; variazione della curvatura. Le sette sezioni conservano una progressione coerente. Il protocollo ora vieta ogni sottosezione nel libro.

## Fonti effettivamente confrontate

Consultati i passaggi pertinenti, non l’interezza dei trattati. Le scansioni di Kobayashi–Nomizu e Atiyah–Bott sono state lette sulle immagini delle pagine, senza usare un OCR come autorità. Verificati frontespizio e anno 1963 per Kobayashi–Nomizu; per Lee verificata la seconda edizione del 2013. Le due voci bibliografiche del libro sono corrette. Il secondo controllo aggiunge Atiyah–Bott come riscontro diretto per il formalismo covariante, usando il PDF già presente in Biblio.

| Fonte e localizzazione | Confronto effettuato |
|---|---|
| Lee, *Introduction to Smooth Manifolds*, 2nd ed., pp. 3–5, 12–14, 32–33, 54 | Varietà, atlante liscio massimale, mappe lisce, funzioni reali e derivazioni tangenti |
| Lee, pp. 42–44, Lemmas 2.21–2.22 e Theorem 2.23 | Cutoff e partizioni; B.3.1 è la variante finita normalizzata con somma dei quadrati |
| Lee, p. 186, Lemma 8.25 | Definizione e proprietà elementare della parentesi dei campi |
| Lee, pp. 249–258, Chapter 10 | Definizione e trivializzazioni di fibrato, variante complessa, sezioni e frame; proiezione sul primo fattore a p. 250 |
| Lee, pp. 352, 354–355, 363–366, Theorem 14.24; pp. 377–379, 382–383 | Normalizzazione del prodotto esterno, caratterizzazione della derivata esterna, orientazione e suo caso di dimensione zero |
| Lee, Theorem 16.11 e Corollary 16.13, pp. 411–415 | Stokes e caso senza bordo: confronto della riduzione locale e dell’integrazione per parti |
| Lee, Problems 16-18 e 16-22, pp. 437–439 | Hodge star, quadrato, prodotto integrale e aggiunto scalare; non attribuita alla fonte una prova covariante che il libro sviluppa da sé |
| Lee, Theorems D.1 e D.6, pp. 664 e 672 | Esistenza, unicità e dipendenza liscia per ODE; letto anche il passaggio dal sistema non autonomo a quello autonomo |
| Kobayashi–Nomizu I, II §§1–2, pp. 64–68, Proposition 1.4 e Theorem 2.1 | Cambi locali delle forme di connessione ed esistenza |
| Kobayashi–Nomizu I, I §3, pp. 24–28 e 33–35 | Tensori, alternazione normalizzata e convenzioni di algebra esterna; non identificate senza traduzione con quelle di Lee |
| Kobayashi–Nomizu I, II §§3–4, pp. 68–73 | Trasporto parallelo, concatenazione/inversione e coniugio dell’olonomia |
| Kobayashi–Nomizu I, II §5, pp. 75–78, Theorems 5.2 e 5.4 | Equazione di struttura e Bianchi, distinguendo il formalismo della fonte dai calcoli matriciali del libro |
| Kobayashi–Nomizu I, II §7, pp. 83–85 | Costruzioni locali mediante cammini e trasporto; confronto per la regolarità dell’argomento di B.6.3 |
| Kobayashi–Nomizu I, III §1, pp. 113–117 | Fibrati vettoriali, covariazione, metrica hermitiana lineare nella prima variabile e trasporto compatibile; traduzione esplicita in B-04 |
| Atiyah–Bott, *The Yang–Mills Equations over Riemann Surfaces*, §§3–4, pp. 545–552, in particolare (4.9) | Prodotto integrale, esistenza e struttura affine delle connessioni; formula e prova dell’aggiunto covariante. Le convenzioni di curvatura su fibrati principali non sono state assunte identiche per semplice confronto dei simboli |

Copie consultate: [Lee, PDF](https://julianchaidez.net/materials/reu/lee_smooth_manifolds.pdf); [Kobayashi–Nomizu, volume I, PDF](https://rexresearch1.com/GeometryLibrary/FoundationsDifferentialGeometry1Kobayashi.pdf). Per i dati editoriali di Lee: [pagina dell’autore](https://sites.math.washington.edu/~lee/Books/ISM/) e [DOI dell’edizione](https://doi.org/10.1007/978-1-4419-9982-5).

Non tutte le formule matriciali dell’appendice sono presenti in queste fonti nello stesso identico ordine e linguaggio. Dove il libro offre una deduzione diretta, ho verificato quella deduzione; non l’ho trasformata in una presunta citazione letterale.

Per Atiyah–Bott: PDF locale `Biblio/Atiyah Bott - The Yang-Mills Equations over Riemann Surfaces.pdf`; [DOI dell’articolo](https://doi.org/10.1098/rsta.1983.0017).


## Dipendenze e stato finale

Rimangono ammessi, secondo il protocollo delle appendici, gli enunciati generali citati di geometria differenziale e ODE. Gli argomenti presentati come prove nel testo corretto sono stati ricontrollati, non sostituiti da un semplice rinvio alla fonte. I richiami dal corpo del libro conservano ipotesi compatibili; il raccordo errato individuato, B-R01, è ora corretto.

Non restano azioni correttive aperte da questo audit dell’Appendice B.
