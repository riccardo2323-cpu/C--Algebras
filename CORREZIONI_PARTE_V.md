# Parte V — Correzioni proposte e verifica delle fonti

Data della revisione: 5 dicembre 2026.

**Stato al 9 dicembre 2026.** Le proposte sono state ricontrollate contro le
fonti primarie e applicate al libro. La stima energetica è stata inoltre
estesa, con una dimostrazione separata, al toro fuzzy: ciò migliora anche il
costo finito del pivot da ordine `R²/M` a ordine `R/M`. Questo documento resta
come traccia della revisione; le formule definitive sono quelle del sorgente
corrente.

## Scopo e versione esaminata

Questo documento serve come consegna operativa per revisionare la Parte V del libro, capitoli 29–30, senza ricostruire la conversazione precedente. Distingue correzioni necessarie, miglioramenti facoltativi dimostrati e lavoro quantitativo ancora aperto.

- Repository: <https://github.com/riccardo2323-cpu/C--Algebras>
- Sorgente: `C_-algebras.tex`.
- SHA del **blob del file** esaminato: `1b7d2d035c4d96a0ce38129bbedca0d031fd3203` (non è uno SHA di commit).
- Parte V: circa righe 17823–18302. I numeri di riga sono indicativi e possono cambiare; cercare soprattutto le etichette LaTeX riportate sotto.
- La revisione riguarda i due capitoli e i passaggi della Parte IV necessari a interpretarli. Non certifica l'intero libro né l'originalità dei risultati.

Al momento della revisione originaria non erano state applicate modifiche al
libro. Esse sono state successivamente verificate e implementate. Il testo del
libro resta in inglese.

## 1. Risultati da conservare

Le dimostrazioni e le costanti seguenti sono state ricontrollate direttamente. Le costanti non sono dichiarate ottimali.

| Etichetta | Esito |
| --- | --- |
| `lem:ExplicitFejerMoment` | Corretta la stima del primo momento, con misura normalizzata `dt/(2π)` |
| `prop:QuantitativeFejerSmoothing` | Corretti il fattore continuo `2 I_N`, la contrattività e il termine discreto `4π(N+1)/q²`, sotto `q>2N` |
| `lem:JacksonMoment` | Corretti normalizzazione e limite superiore del primo momento |
| `thm:JacksonSmoothing` | Corretti errore continuo, contrattività e termine discreto `12π(m+1)/q²`, sotto `q>4m` |
| `prop:LipFourierCoefficientBounds` | Corrette le stime continue e finite con le ipotesi indicate |
| `prop:QuantitativePivotCost` | Le maggiorazioni originarie erano valide ma sono state sostituite dalle stime energetiche di ordine `R/M`, nel caso continuo e in quello finito |
| `prop:TwistedConvolutionDefect` | Corretta la stima non stretta generale; correggere il caso degenere nella versione stretta per i convergenti |
| `eq:LipBallConvolutionDefect` | La stima originaria era valida ma è stata migliorata a `32πR²H_R/(q_n q_{n+1})` |

Controlli utili per chi modifica il testo:

$$
c_m=\int_{\mathbb T}F_m^2\,dm
=1+\frac{m(2m+1)}{3(m+1)}\geq\frac{m+1}{3}.
$$

Nel calcolo discreto si usa

$$
\sum_{\ell\ne0}(|\ell|-1/2)^{-2}=\pi^2.
$$

Per Fejér la somma dei coefficienti è `N+1`; per Jackson è

$$
J_m(1)=\frac{(m+1)^2}{c_m}\leq3(m+1).
$$

Queste identità danno rispettivamente gli errori discreti unidimensionali `2π(N+1)/q²` e `6π(m+1)/q²`. In due dimensioni compare il fattore 2.

## 2. Correzioni necessarie

### C1. Disuguaglianza stretta nel caso nullo

**Dove:** `eq:ConvergentTwistedConvolutionDefect`, circa righe 18225–18229.

L'enunciato ammette `f=0` oppure `g=0`. In questi casi la disuguaglianza stretta scritta nel testo diventa `0<0`.

**Intervento consigliato:** sostituire `<` con `\leq` nella stima generale:

```latex
\|f*_\theta g-f*_{p_n/q_n}g\|_1
  \leq \frac{2\pi R^2}{q_nq_{n+1}}\,
          \|f\|_1\|g\|_1.
```

Si può aggiungere che la disuguaglianza è stretta se `f` e `g` sono entrambe non nulle. Non è necessario cambiare per questo motivo `eq:LipBallConvolutionDefect`: lì il membro destro è una costante positiva anche se uno dei polinomi è nullo.

### C2. Dichiarare intero il raggio della finestra

**Dove:** apertura del capitolo 30, circa riga 18084, e `lem:WindowCollisionThresholds`.

La definizione attuale assume soltanto `R≥1`, ma usa successivamente

$$
S_R+S_R=S_{2R}.
$$

Questa uguaglianza non vale per tutti i raggi reali: per `R=3/2` il primo insieme è `S_2`, mentre il secondo è `S_3`.

**Intervento consigliato:** scrivere:

```latex
Throughout this chapter, let \(R\in\mathbb N\), \(R\geq1\), and write
\[
  S_R=\{h\in\mathbb Z^2:|h|_1\leq R\}.
\]
```

Con `R` intero, l'uguaglianza segue dividendo un cammino reticolare di lunghezza al più `2R` in due tratti di lunghezza al più `R`. Le soglie `q>2R` e `q>4R` restano corrette. Alternativa: mantenere raggi reali, usare l'inclusione al posto dell'uguaglianza e gestire sistematicamente le parti intere; non è necessario complicare così il testo.

### C3. Raccordare quadrato di Jackson e finestra a norma uno

**Dove:** conclusione del capitolo 29, circa righe 18072–18074, e impiego dei risultati nel capitolo 30.

Lo smoothing di Jackson ha supporto nel quadrato `[-2m,2m]^2`, mentre il capitolo 30 usa il rombo `S_R` definito da `|h|_1≤R`. Vale

$$
[-2m,2m]^2\cap\mathbb Z^2\subseteq S_{4m},
$$

non l'inclusione in `S_{2m}`.

**Intervento consigliato:** conservare i due teoremi e sostituire il raccordo con una frase esplicita, per esempio:

```latex
The Fourier support is contained in the square \([-2m,2m]^2\),
and hence in the \(\ell^1\)-window \(S_{4m}\) used in the next chapter.
Taking \(R=4m\) therefore gives an \(O(R^{-1})\) smoothing error
and an additional \(O(Rq^{-2})\) finite-grid error.
```

Aggiornare le costanti e le ipotesi nelle applicazioni combinate. Con questa scelta, `q>4m` basta per il teorema di smoothing; i risultati successivi che richiedono `q≥4R` o `q>4R` impongono rispettivamente `q≥16m` o `q>16m`. Sono condizioni sufficienti della costruzione combinata, non condizioni nuove da imporre al teorema isolato di Jackson.

### C4. Allineare i rinvii alla versione bibliografica citata

**Dove:** i passaggi della Parte IV richiamati dalla Parte V, in particolare `thm:FiniteWindowContinuity` e `prop:FuzzyBridgeReach`.

Il testo cita la pubblicazione di Latrémolière del 2015 ma usa numerazioni diverse da quelle della versione pubblicata. Per la versione pubblicata [F1]:

- continuità delle norme: Theorem 4.10 e Corollary 4.15;
- continuità delle Lip-norms sulle finestre finite: Theorem 4.16;
- costruzione degli stati a supporto finito: Claim 5.13;
- controllo dell'altezza: Claim 5.14;
- controllo finale della reach/lunghezza: Claim 5.15.

Il rinvio attuale a `Claim 5.2.8` in `prop:FuzzyBridgeReach` va allineato al Claim 5.15 se si cita l'articolo pubblicato. Per gli altri rinvii verificare il contenuto, non effettuare una sostituzione numerica indiscriminata. Se si preferisce citare un preprint, identificarne esattamente versione e numerazione.

## 3. Miglioramenti facoltativi, con dimostrazione

Questi miglioramenti riguardano il toro continuo e non rendono false le stime più deboli del libro. Non attribuirli testualmente a una fonte che non li enuncia e non rivendicarne l'originalità. Sono deduzioni elementari dalle definizioni, dalla traccia e da Cauchy–Schwarz. Le fonti [F2] sostengono il quadro di Fourier e delle derivazioni.

### M1. Stima energetica dei coefficienti

Assumere `R∈N`, `R≥1`, e un polinomio

$$
a=\sum_{h\in S_R}a_hW_\theta^h.
$$

Usare la traccia canonica normalizzata `τ` e le derivazioni angolari

$$
\delta_j(W_\theta^h)=ih_jW_\theta^h.
$$

**Attenzione alle convenzioni:** [F2] usa derivazioni `∂_j` con fattore `2π`; qui `δ_j=∂_j/(2π)`, coerentemente con la lunghezza geodetica angolare del libro. Per polinomi non autoaggiunti si usa l'estensione complessa della seminorma definita dalla medesima formula dell'azione.

Per ciascun asse, la definizione di `L_θ` dà

$$
\|\delta_j a\|
=\lim_{s\to0}\left\|\frac{\gamma_{\exp(ise_j)}(a)-a}{s}\right\|
\leq L_\theta(a).
$$

I monomi sono ortonormali per il prodotto scalare `τ(x* y)`: infatti `τ((W^h)*W^k)=0` per `h≠k` ed è 1 per `h=k`. Pertanto, per le somme finite considerate,

$$
\sum_h|h|_2^2|a_h|^2
=\sum_{j=1}^2\|\delta_j a\|_{2,\tau}^2
\leq\sum_{j=1}^2\|\delta_j a\|^2
\leq2L_\theta(a)^2.
$$

Non serve assumere regolarità di elementi generali: tutti gli elementi di questa dimostrazione sono polinomi di Fourier.

### M2. Migliorare il commutatore continuo da ordine R²/M a ordine R/M

Il lemma sul pivot fornisce

$$
\|[\omega_{N,M},\pi_\theta(a)]\|
\leq\frac1M\sum_{h\ne0}|a_h||h|_1.
$$

Per Cauchy–Schwarz e M1,

$$
\sum_{h\ne0}|a_h||h|_1
\leq
\left(\sum_h|h|_2^2|a_h|^2\right)^{1/2}
\left(\sum_{h\in S_R\setminus\{0\}}
\frac{|h|_1^2}{|h|_2^2}\right)^{1/2}.
$$

Poiché `|h|_1²/|h|_2²≤2` e `#(S_R\{0})=2R(R+1)`, segue

$$
\boxed{\quad
\|[\omega_{N,M},\pi_\theta(a)]\|
\leq\frac{2\sqrt{2R(R+1)}}{M}L_\theta(a).
\quad}
$$

Il coefficiente scalare non contribuisce. Si può mantenere `a_0=0` per coerenza con il testo.

**Implementazione:** M1 è stata introdotta prima di
`prop:QuantitativePivotCost`. Per il caso finito non basta copiare questa
dimostrazione: nel libro è stato aggiunto l'argomento separato richiesto,
usando una traslazione elementare dell'azione duale, l'ortogonalità per la
traccia normalizzata e la disuguaglianza del seno. Esso dà
`Σ|h|₂²|b_h|²≤(π²/2)L_{p,q}(b)²` e quindi un costo finito di ordine `R/M`.

### M3. Migliorare il budget dei coefficienti continui

Assumere `a_0=0` e porre

$$
H_R=\sum_{k=1}^R\frac1k.
$$

Il guscio `|h|_1=k` contiene `4k` punti e soddisfa `|h|_2²≥k²/2`. Quindi

$$
\sum_{0<|h|_1\leq R}\frac1{|h|_2^2}
\leq\sum_{k=1}^R4k\frac2{k^2}=8H_R.
$$

Applicando Cauchy–Schwarz e M1 si ottiene

$$
\boxed{\quad \sum_{h\ne0}|a_h|\leq4\sqrt{H_R}\,L_\theta(a).\quad}
$$

È una maggiorazione `O(sqrt(log R))`, al posto del budget elementare `O(R)`. Si può aggiungerla dopo il budget elementare, conservando quest'ultimo come stima immediata.

### M4. Conseguenza per il difetto di moltiplicazione

Nelle ipotesi dell'esempio `eq:LipBallConvolutionDefect`, cioè `f(0)=g(0)=0`, supporti in `S_R` e

$$
L_\theta(W_\theta(f)),\ L_\theta(W_\theta(g))\leq1,
$$

M3 dà `||f||_1 ||g||_1≤16H_R`. Dalla stima generale della convoluzione segue

$$
\boxed{\quad
\|f*_\theta g-f*_{p_n/q_n}g\|_1
\leq\frac{32\pi R^2H_R}{q_nq_{n+1}}.
\quad}
$$

La scrittura non stretta evita eccezioni inutili. È una stima per coefficienti provenienti dalla Lip-palla **continua**, non una comparazione già dimostrata delle Lip-palle continua e finita. Il difetto di moltiplicazione non è da solo una stima della propinquity.

## 4. Precisare ciò che resta aperto per un tasso di propinquity

**Dove:** sezione `The remaining obstruction` e roadmap commentata del capitolo 31, circa righe 18259–18301.

Il problema dell'altezza è correttamente individuato: il ragionamento per compattezza non dà un limite esplicito per il supporto `N` degli stati approssimanti.

Tuttavia, la costruzione della reach in `prop:FuzzyBridgeReach` usa ancora una scelta qualitativa dell'intorno dei parametri per controllare simultaneamente:

$$
|L_\theta(W_\theta(f))-L_{p,q}(W_{p/q}(f))|
$$

e

$$
\|\bigl(\pi_\theta(W_\theta(f))
-\pi_{p,q}(W_{p/q}(f))\bigr)\omega_{N,M}\|.
$$

Questi passaggi sono visibili anche in [F1], Theorem 4.16 e Claim 5.15, specialmente pp. 92–93. La sola stima della differenza dei cocicli su `S_R×S_R` non costituisce una dimostrazione di un modulo per la differenza delle Lip-norms.

**Intervento proposto:** chiarire che la roadmap deve quantificare anche tali confronti, o sostituirli con un'altra costruzione quantitativa. Per esempio:

```latex
An explicit height estimate is a necessary missing ingredient in the
present construction. A quantitative version of the reach argument also
requires explicit control of the finite-window Lip-norm comparison and
of the representations on the support of the pivot, or an alternative
argument replacing those continuity steps. The estimates established
above do not by themselves provide these controls.
```

La roadmap dovrebbe quindi richiedere: un controllo degli stati/supporti; un controllo quantitativo della reach; verifica congiunta delle condizioni su `R,N,M,q`; solo successivamente ottimizzazione e formulazione del tasso.

**Limite della critica:** il libro non afferma letteralmente che l'altezza sia l'unico ostacolo. La proposta serve a rendere completa la roadmap, non a confutare la convergenza qualitativa né a sostenere che un tasso esplicito sia impossibile.

## 5. Fonti controllate e uso corretto

### [F1] Latrémolière — convergenza e costruzione dei ponti

Frédéric Latrémolière, *Convergence of fuzzy tori and quantum tori for the quantum Gromov–Hausdorff propinquity: An explicit approach*, Münster Journal of Mathematics **8** (2015), 57–98. DOI: `10.17879/65219678202`.

- [PDF della versione pubblicata](https://noah.nrw/ulbmshsnoah/download/pdf/4283321)
- Riferimenti pertinenti: Theorem 4.16, p. 82; Claims 5.13–5.15, pp. 90 e seguenti.
- Uso: continuità sulle finestre finite e struttura del controllo di altezza/reach. Non attribuire a questa fonte le nuove costanti proposte in M1–M4.

### [F2] Xiong–Xu–Yin — analisi di Fourier e derivazioni

Xiao Xiong, Quanhua Xu, Zhi Yin, *Sobolev, Besov and Triebel–Lizorkin spaces on quantum tori*. Versione consultata: arXiv:1507.01789v2, 14 marzo 2018.

- [PDF della versione consultata](https://arxiv.org/pdf/1507.01789v2)
- Sezione 1.2, p. 9: traccia canonica, coefficienti di Fourier, azione del toro.
- Sezione 2.1, pp. 14–15: derivazioni e loro rapporto con l'azione.
- Uso: fondamenti di M1. Le costanti di M2–M4 sono dedotte nel presente documento, non citate come teoremi testuali della monografia.

### [F3] Drucker–de Wolf — kernel di Jackson

Andrew Drucker, Ronald de Wolf, *Uniform Approximation by (Quantum) Polynomials*, versione datata 10 agosto 2010.

- [PDF degli autori](https://homepages.cwi.nl/~rdewolf/publ/qc/jackson-qic.pdf)
- Sezione 5, formula (12) nella versione pubblicata: kernel di Jackson come
  quadrato normalizzato del kernel di Fejér, grado e approssimazione.
- Uso: documentare il carattere classico della costruzione. Le costanti specifiche del capitolo 29 restano dimostrate dai calcoli del libro.

## 6. Consegna operativa per la chat che applicherà le modifiche

1. Leggere le istruzioni correnti del repository e verificare la versione del sorgente. Non assumere che i numeri di riga siano ancora validi.
2. Applicare C1–C3; allineare i rinvii C4 consultando la versione effettivamente citata.
3. Integrare una citazione per il carattere classico del kernel di Jackson.
4. Se si adottano M1–M4, inserirne le dimostrazioni complete in inglese, esplicitando la normalizzazione angolare e il loro ambito continuo.
5. Aggiornare le formule riepilogative; l'estensione finita richiede e ora
   possiede un argomento separato basato sull'azione duale a un passo e sulla
   traccia normalizzata.
6. Precisare la roadmap secondo la sezione 4. Non promuovere il capitolo 31 commentato a risultato dimostrato.
7. Ricontrollare etichette, rinvii, bibliografia e tutte le condizioni congiunte sui parametri; compilare il documento e controllare il rendering delle formule modificate.
8. Riportare quali interventi sono stati applicati e quali questioni restano aperte. Non inventare dimostrazioni mancanti e non presentare una stima locale come tasso globale di propinquity.

Il risultato atteso è una Parte V più precisa e, se si scelgono M1–M4, con stime continue migliori. Non è ancora una dimostrazione di un tasso quantitativo finale.
