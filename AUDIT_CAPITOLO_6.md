# Capitolo 6 — Projections and Unitary Elements

**Stato: AUDIT COMPLETO CON RILIEVI. Il TeX non è stato modificato.**

## Versione, perimetro e metodo

- Commit esaminato: `81f369e7c03b740b901824d7c7b750024a0f6d4d`.
- Blob di `C_-algebras.tex`: `50c46773945303b32ed5e61d1b199467613675e1`.
- Sorgente: righe 8045–8822; la Parte II comincia alla riga 8833.
- PDF corrente: 893 pagine. Capitolo 6: **pp. 143–155**; p. 156 bianca. I numeri stampati coincidono con quelli del visualizzatore.
- Quattro sezioni, **29 unità numerate**, comprese tre esercitazioni; **19 ambienti proof, dei quali uno contiene soltanto un suggerimento**.
- Letti integralmente enunciati, prove, esercizi e raccordi. Confrontate le fonti originali disponibili; per Rørdam–Larsen–Laustsen sono state lette direttamente le immagini della scansione, priva di testo estraibile. Viste tutte le tredici pagine del capitolo nel PDF.
- Sorgente e PDF erano puliti rispetto a Git. I sei PDF non tracciati in Biblio sono preesistenti e non fanno parte di questo intervento.

I collegamenti seguenti fissano le righe alla versione esaminata. Le etichette LaTeX e i numeri PDF consentono di ritrovare i risultati dopo spostamenti di righe.

## Verdetto

Il capitolo conserva in larga misura la struttura matematica del capitolo 2 di Rørdam–Larsen–Laustsen. I risultati centrali su omotopia degli unitari, decomposizione polare, perturbazioni di proiezioni e stabilizzazione hanno argomenti corretti, con alcune espansioni necessarie. Non occorre riscriverli con dimostrazioni alternative.

Non è però ancora un capitolo interamente autosufficiente secondo il protocollo: usa risultati lasciati come esercizi e annuncia un controesempio che non costruisce. Inoltre la stima di Neumann è falsa nella generalità di Banach dichiarata. Le correzioni di questi punti non richiedono di cambiare i teoremi centrali sulle C*-algebre.

## Rilievi

### C6-01 — La stima di Neumann richiede la normalizzazione dell'unità

**Errore matematico certo nell'enunciato; priorità alta.**

**Lemma 6.1.12, p. 147**, equazioni (6.1)–(6.2), etichette `CN1`, `CN2`, [riga 8362](https://github.com/riccardo2323-cpu/C--Algebras/blob/81f369e7c03b740b901824d7c7b750024a0f6d4d/C_-algebras.tex#L8362).

La serie e l'invertibilità sono corrette, ma la stima `||a^{-1}|| <= (1-||1-a||)^{-1}` presuppone `||1||=1`. La definizione di algebra di Banach all'inizio del capitolo 1 impone completezza e submoltiplicatività, non tale normalizzazione.

Controesempio: su C porre `||z||'=2|z|`. È una norma completa e submoltiplicativa. Per `a=1`, l'ipotesi è soddisfatta, mentre (6.2) darebbe `2<=1`. Anche la maggiorazione della serie nella prova trascura la norma del termine di indice zero.

**Fonte verificata:** RLL, paragrafo 2.1.10, p. 20, enuncia il risultato per una **C*-algebra unitaria**. La generalizzazione non qualificata a Banach appartiene al libro, non alla fonte.

**Correzione proposta:** ripristinare il caso C* della fonte, oppure aggiungere `||1||=1`. Poiché la serie è già dimostrata nel **Lemma 1.4.1, p. 25**, è preferibile richiamarlo e dimostrare soltanto la stima aggiuntiva. Non perdere le etichette usate da Proposition 6.1.13. Quest'ultima è enunciata per C*-algebre e resta valida.

### C6-02 — Identità delle isometrie parziali affidate a un esercizio

**Dipendenza dimostrativa mancante; priorità alta, riparazione elementare.**

**Definition 6.2.1 e formula (6.3), p. 148**, `eq:23`, [riga 8432](https://github.com/riccardo2323-cpu/C--Algebras/blob/81f369e7c03b740b901824d7c7b750024a0f6d4d/C_-algebras.tex#L8432); **Exercise 6.4.2, p. 154**, `ex:25`.

Il fatto che `vv*` sia una proiezione e le identità `v=vp=qv=qvp` sono rinviati all'esercizio, ma vengono subito usati nella transitività, nelle proiezioni complementari e nella stabilizzazione. La definizione precedente di isometria parziale nel capitolo 1 non dimostra queste identità.

**Fonte:** RLL, Definition 2.2.1 e (2.3), p. 21, rinvia effettivamente a Exercise 2.5, p. 31. È una scelta didattica della fonte incompatibile con la regola adottata per le dipendenze del corpo principale, non un errore della fonte.

La riparazione è controllata: posto `p=v*v` e `d=v-vp`, si ha `d*d=p-2p²+p³=0`; dunque `v=vp`. Ne seguono `qv=vv*v=vp=v`, `q²=vpv*=q` e `q*=q`. La stessa verifica per matrici rettangolari si svolge in un'algebra di matrici quadrate, inserendo la matrice rettangolare in un blocco. Inserire questa prova prima del primo uso; non lasciarla soltanto come esercizio.

### C6-03 — Due ulteriori esercizi sono usati come risultati acquisiti

**Dipendenze da completare; priorità media.**

**Proposition 6.3.3(4), p. 153**, `prop:232`, [riga 8744](https://github.com/riccardo2323-cpu/C--Algebras/blob/81f369e7c03b740b901824d7c7b750024a0f6d4d/C_-algebras.tex#L8744); **Exercises 6.4.1 e 6.4.3, pp. 154–155**, `ex:24`, `ex:Lars29`.

Per la somma ortogonale bastano `(p+q)*=p+q` e `(p+q)²=p+q`, perché `qp=(pq)*=0`. Scriverlo nella proposizione elimina il rinvio necessario all'esercizio. Il simbolo `m` nella frase «If n=m» non appartiene alle ipotesi del punto (4): sostituire con l'ipotesi effettiva `p,q in P_n(A)`.

L'esercizio sul rango è matematicamente corretto, ma viene usato come unica giustificazione nell'**Example 7.3.2, p. 168**, e nella prova della **Proposition 8.2.1, pp. 171–173 (passaggio a p. 172)**, per identificare proiezioni scalari di uguale rango. Pertanto la sua parte necessaria deve diventare un risultato dimostrato prima di tali usi.

Verifica indipendente: se `p=v*v`, `q=vv*`, la restrizione di `v` è un'isometria suriettiva da `ran(p)` a `ran(q)`. Viceversa un'isometria fra i due spazi, estesa per zero su `ran(p)^perp`, dà `v`. La diagonalizzazione di una proiezione dà `Tr(p)=rank(p)`. Per matrici della stessa dimensione si completano le basi ortonormali e si ottiene un unitario che coniuga `p` in `q`; Corollary 6.1.5 fornisce il cammino. L'argomento rettangolare classifica anche `D(C)` mediante il rango e rispetta la somma diretta.

Per Exercise 6.4.1 è stato controllato anche il verso non immediato: `p+q<=1` implica `0<=pqp<=0`, quindi `qp=0` e `pq=0`. Se la somma è una proiezione, è compresa fra 0 e 1. Per una famiglia finita si usa `p_i+p_j <= sum p_k <=1`. Nessun controesempio agli esercizi.

**Fonte:** RLL, Proposition 2.3.2, pp. 29–30; Exercises 2.4 e 2.9, pp. 31–33. L'ambiente `proof` dopo Exercise 6.4.1 contiene un semplice hint e produce un quadratino improprio: presentarlo come suggerimento, non come prova.

### C6-04 — Manca il secondo controesempio annunciato

**Prova assente / importazione incompleta; priorità alta rispetto alla completezza.**

**Example 6.2.9, pp. 151–152**, `example:529`, [riga 8633](https://github.com/riccardo2323-cpu/C--Algebras/blob/81f369e7c03b740b901824d7c7b750024a0f6d4d/C_-algebras.tex#L8633), e il raccordo dopo **Proposition 6.2.6, p. 150**.

Il testo annuncia che nessuna delle due implicazioni inverse vale. Dimostra correttamente soltanto che Murray–von Neumann equivalenza non implica equivalenza unitaria, usando un'isometria non unitaria. Per equivalenza unitaria senza omotopia termina dicendo che l'esempio è più complicato, senza costruirlo.

**Confronto diretto:** RLL, Example 2.2.9, pp. 25–26, prosegue dopo questa frase: introduce un unitario in `M_2(B)` non omotopo a nessun `diag(v,1)`, rinvia per la sua esistenza a Example 11.3.4 e costruisce le due proiezioni. Questa continuazione è assente dal libro. Il rinvio esterno, da solo, non soddisferebbe comunque il protocollo.

**Proposta:** conservare l'esempio effettivamente dimostrato e restringere entrambe le frasi introduttive; oppure importare l'intera costruzione, incluse le sue dipendenze topologiche. La seconda opzione non va descritta come un ritocco di due righe. Questo controesempio non è necessario alle prove successive del capitolo: la restrizione espositiva non indebolisce i risultati utilizzati.

Lo shift è già costruito e studiato nell'**Example 1.4.5, pp. 26–27**, `ex:UnilateralShiftSpectrum`. Qui basta richiamarlo, conservando il nuovo argomento sulle equivalenze; evitare una seconda costruzione con diversa indicizzazione N/N_0.

### C6-05 — Precisare l'ambiente spettrale e il ritorno nell'algebra non unitaria

**Ambiguità di convenzione e passaggio da espandere; priorità media.**

**Lemma 6.2.3 e Proposition 6.2.4, p. 149**, `lemma:523`, `prop:Lars224`, [riga 8485](https://github.com/riccardo2323-cpu/C--Algebras/blob/81f369e7c03b740b901824d7c7b750024a0f6d4d/C_-algebras.tex#L8485).

Nella prova del lemma l'inverso è calcolato in `tilde A`, ma lo spettro nella formula della sua norma non porta un indice. Il capitolo 1 usa per default lo spettro in A quando A è unitario, e l'unitizzazione esterna aggiunge 0. Le due letture della formula non coincidono.

Test: `A=C`, `p=1_A`, `a=p`, `t=1/4`. Nell'unitizzazione esterna la norma dell'inverso è 4; il massimo sul solo spettro intrinseco `{1}` è 4/3. Non è un controesempio al lemma: la maggiorazione corretta `<=1/d` resta valida. Esplicitare `spec_{tilde A}(p)` e `1_{tilde A}` risolve la formula, concludendo poi per inclusione anche per lo spettro intrinseco. Il caso `p=0` mostra inoltre perché è corretto mantenere una disuguaglianza e non un'uguaglianza automatica con `1/d`.

Nella proposizione il Lemma 1.5.10 è enunciato per algebre unitarie. Applicarlo esplicitamente in `tilde A` e spiegare che `f(a_t)` appartiene ad A: il quoziente scalare manda `a_t` in 0 e dunque `f(a_t)` in `f(0)=0`, per naturalità del calcolo funzionale. È precisamente il punto che impedisce di ottenere soltanto un cammino nella unitizzazione. La prova attuale ha gli ingredienti corretti, ma non scrive questo raccordo.

**Fonte:** RLL, Lemma 2.2.3 e Proposition 2.2.4, pp. 22–23. La formula del libro con il massimo sullo spettro è già una modifica rispetto alla fonte; va coordinata con la convenzione esplicita del capitolo 1.

### C6-06 — Deformazione retrattile e positività: definizione e dominio

**Definizione mancante e imprecisione locale; priorità media.**

**Proposition 6.1.10, pp. 146–147**, `prop:5111`, [riga 8318](https://github.com/riccardo2323-cpu/C--Algebras/blob/81f369e7c03b740b901824d7c7b750024a0f6d4d/C_-algebras.tex#L8318).

«Strong deformation retract» e «retraction» non sono definiti prima dell'uso, né nelle appendici. La prova fornisce però un'omotopia congiuntamente continua corretta: `H(z,t)=omega(z)((1-t)|z|+t1)`, fissando gli unitari. Non manca un teorema topologico profondo: basta definire esplicitamente i requisiti `H(x,0)=x`, `H(x,1)=r(x)` e `H(y,t)=y` per y nel sottospazio.

RLL, p. 19, definisce la retrazione prima di Proposition 2.1.8; nel libro questa definizione è stata omessa. Il libro esplicita un rafforzamento valido (deformazione forte) rispetto alla formulazione per punti della fonte: conservarlo con la definizione e la formula già presenti.

Nella prova sostituire `A^+` con `A_+`, introdotto nel capitolo 1, e «each bounded subset of A» con «each bounded subset of A_+». Un insieme arbitrario, per esempio `{-1_A}`, non è contenuto nell'insieme degli autoaggiunti con spettro in `[0,R]`. Il contesto precedente già restringe Omega ai positivi, quindi è una correzione locale, non una confutazione della continuità. La stessa abbreviazione contestuale compare in RLL p. 20.

### C6-07 — Espansioni elementari delle prove, senza cambiarne l'architettura

**Completezza espositiva; priorità media/bassa. Non nuovi lemmi di ricerca.**

- **Lemma 6.1.6, pp. 144–145**, `lemma:516`, [riga 8238](https://github.com/riccardo2323-cpu/C--Algebras/blob/81f369e7c03b740b901824d7c7b750024a0f6d4d/C_-algebras.tex#L8238): il primo cammino di Whitehead è corretto; gli altri sono lasciati alla frase «in a similar way», come in RLL Lemma 2.1.5. Fissato un cammino F_t dal flip all'identità, `F_t diag(u,v) F_t*` scambia i blocchi; applicare la prima formula a (v,u) e concatenare. Porre v=u* per l'ultima conclusione. Scrivere questi passaggi.
- **Proposition 6.1.7, p. 145**, `prop:517`: chiarire che U_0 è connesso per archi perché ogni punto di ciascun cammino da 1 è ancora collegato a 1 dalla restrizione del cammino. L'inclusione G in U_0 usa anche Lemma 6.1.4(1), non soltanto la chiusura del gruppo. Non c'è circolarità una volta esplicitato questo fatto.
- **Proposition 6.2.2, p. 149**, `prop:522`, [riga 8464](https://github.com/riccardo2323-cpu/C--Algebras/blob/81f369e7c03b740b901824d7c7b750024a0f6d4d/C_-algebras.tex#L8464): esplicitare la componente A di `z*z=zz*=1` per ricavare `u*u=uu*=1_A`; nell'ultimo verso usare `v*q=v*`, `w=(1-q)w` per annullare `v*w` e analogamente gli altri termini misti. Si ottiene `z*z=zz*=1_A+f`, non soltanto un'affermazione di calcolo diretto.
- **Proposition 6.2.6, p. 150**, `prop:526`, [riga 8542](https://github.com/riccardo2323-cpu/C--Algebras/blob/81f369e7c03b740b901824d7c7b750024a0f6d4d/C_-algebras.tex#L8542): la catena finita viene dall'uniforme continuità del cammino. Se `p_{j+1}=u_j p_j u_j*`, il prodotto `u_{n-1}...u_0` coniuga p in q e appartiene a U_0. Il verso finale con l'aggiunto è già corretto. La prova coincide con RLL Proposition 2.2.6, pp. 23–24.
- **Proposition 6.2.8, p. 151**, `prop:528`: i prodotti a blocchi sono corretti, compresa la formula di wu. Esplicitare che `wu-I_2` ha tutte le entrate in A; non sostituire erroneamente `M_2(tilde A)` con `tilde(M_2(A))`. Nel secondo punto usare che `M_2(A)` è un ideale per giustificare l'appartenenza di e_t. La distinzione fra le due unitizzazioni è già definita nel capitolo 1.
- **Lemma 6.3.2 e Proposition 6.3.3, pp. 152–153**: aggiungere la giustificazione rettangolare di C6-02 e sostituire «Proof is trivial» con l'uguaglianza comune `diag(p,q,r)`. I blocchi rettangolari della commutatività hanno già le dimensioni corrette.

### C6-08 — Attribuzione complessiva della fonte

**Aderenza bibliografica; priorità media.**

**Introduzione, p. 143**, [riga 8045](https://github.com/riccardo2323-cpu/C--Algebras/blob/81f369e7c03b740b901824d7c7b750024a0f6d4d/C_-algebras.tex#L8045), e **Proposition 6.2.6, p. 150**.

Il capitolo riprende sistematicamente RLL §§2.1–2.3 e gli Exercises 2.4, 2.5, 2.9, ma le citazioni sono episodiche. Aggiungere una dichiarazione iniziale con quel perimetro e mantenere i localizzatori puntuali dove servono.

Blackadar 4.6.6–4.6.7, p. 24, è un confronto pertinente per proiezioni vicine e sezioni locali unitarie, ma non è la fonte immediata della prova scritta di Proposition 6.2.6: lo è RLL 2.2.6. Citarlo come confronto secondario, senza sostituire l'attribuzione principale. Non è stato trovato un errore nei risultati di Blackadar richiamati.

### C6-09 — Inglese, punteggiatura e impaginazione

**Rifiniture editoriali; priorità bassa.**

Localizzatori e proposte:

- **Definition 6.1.1 e Proposition 6.1.2, p. 143**, righe 8058 e 8076–8079: mettere X in ambiente matematico; correggere il periodo sospeso «If ... via functions ... . Define»; usare «continuous on [0,1]»; completare la punteggiatura del display a casi.
- **Proposition 6.1.7, p. 145**, righe 8255, 8258, 8267: «then so do ...»; punto dopo la conclusione del primo punto; «by Lemma ...» anziché numero nudo. La terminologia right cosets per Gu è corretta.
- **Proposition 6.2.8, p. 151**, riga 8619: «the claim is proved». Uniformare Murray--von Neumann nei punti in cui rimane il trattino singolo.
- **Definition 6.3.1, p. 152**, righe 8678 e 8684–8685: «obtained by transposing ...»; il display della somma diretta deve proseguire con una virgola, non con un punto seguito da «so that». L'unione dichiaratamente disgiunta non è un errore e non va trasformata silenziosamente in un limite induttivo.
- **Exercise 6.4.3, p. 155**, riga 8819: `''` in matematica produce doppi apici/prime, non virgolette tipografiche. Preferire due formule senza virgolette.
- **Introduzione, p. 143**: precisare che da D(A) si ottiene K_0 per completamento di Grothendieck; non identificare il semigruppo con il gruppo.

Non ci sono sottosezioni, intervalli con estremi aperti in parentesi quadre o riferimenti irrisolti nel capitolo. Il PDF non presenta sovrapposizioni o formule tagliate. Sono migliorabili le divisioni dell'enunciato di Lemma 6.1.8 fra pp. 145–146 e di Exercise 6.4.3 fra pp. 154–155; il secondo lascia una coda breve sulla pagina finale. Valutare i salti soltanto dopo le correzioni matematiche, che cambieranno l'impaginazione. Non forzare preventivamente pagine vuote.

### C6-10 — Un richiamo successivo perde il pedice dell'omotopia

**Raccordo esterno al capitolo, identificato nel controllo dei riferimenti.**

**Proposition 7.1.8 (Universal property of K_0), pp. 162–163**, `prop:618`, [riga 9037](https://github.com/riccardo2323-cpu/C--Algebras/blob/81f369e7c03b740b901824d7c7b750024a0f6d4d/C_-algebras.tex#L9037).

La prova invoca Proposition 6.2.8 e scrive soltanto `p' op 0_{3n} ~ q' op 0_{3n}`, poi usa l'invarianza di nu per omotopia. Occorre `~_h`. Il risultato più forte è effettivamente fornito da due applicazioni di Proposition 6.2.8 (prima equivalenza unitaria in M_2, poi omotopia in M_4); il pedice va ripristinato. Non è una confutazione del teorema e non equivale a un audit completo del capitolo 7.

## Inventario completo e corrispondenza con la fonte

RLL indica Rørdam–Larsen–Laustsen (2000). «Corretto» riguarda l'enunciato e l'argomento, fatte salve le dipendenze trasversali C6-02 e le rifiniture indicate.

| Unità PDF | Pagine | Riga TeX | Fonte verificata / esito |
|---|---:|---:|---|
| Definition 6.1.1 | 143 | 8057 | RLL 2.1.1, p. 15; corretta. |
| Proposition 6.1.2 | 143 | 8064 | Espansione interna di RLL 2.1.1; cammini costante, inverso e concatenato corretti. |
| Definition 6.1.3 | 144 | 8082 | RLL 2.1.2, p. 16; corretta. |
| Lemma 6.1.4 | 144 | 8088 | RLL 2.1.3, p. 16; esponenziale, ramo dell'argomento e soglia 2 corretti. |
| Corollary 6.1.5 | 144 | 8166 | RLL 2.1.4, p. 16; corretto, anzi connessione per archi. |
| Lemma 6.1.6 (Whitehead) | 144–145 | 8172 | RLL 2.1.5, p. 17; C6-07. |
| Proposition 6.1.7 | 145 | 8240 | RLL 2.1.6, pp. 17–18; C6-07 e C6-09. |
| Lemma 6.1.8 | 145–146 | 8277 | RLL 2.1.7, pp. 18–19; tutti e tre i sollevamenti corretti. |
| Definition 6.1.9 | 146 | 8310 | RLL p. 19, prima di 2.1.8; corretta. |
| Proposition 6.1.10 | 146–147 | 8318 | RLL 2.1.8, pp. 19–20, con omotopia congiunta esplicitata; C6-06. |
| Definition 6.1.11 | 147 | 8356 | RLL 2.1.9, p. 20; unicità da u=z|z|^{-1}. |
| Lemma 6.1.12 (Neumann series) | 147 | 8362 | RLL 2.1.10, p. 20; generalizzazione errata, C6-01. |
| Proposition 6.1.13 | 148 | 8403 | RLL 2.1.11, pp. 20–21; stima e segmento di invertibili corretti nel caso C*. |
| Definition 6.2.1 e raccordo (6.3) | 148 | 8432 | RLL 2.2.1, pp. 21–22; C6-02. |
| Proposition 6.2.2 | 149 | 8456 | RLL 2.2.2, p. 22; corretta, calcoli da espandere C6-07. |
| Lemma 6.2.3 | 149 | 8476 | RLL 2.2.3, p. 22; tesi corretta, C6-05. |
| Proposition 6.2.4 | 149 | 8495 | RLL 2.2.4, p. 23; C6-05 per il caso non unitario. |
| Proposition 6.2.5 | 150 | 8514 | RLL 2.2.5, p. 23; commutazione con |z|² e suo calcolo funzionale corretta. |
| Proposition 6.2.6 | 150 | 8533 | RLL 2.2.6, pp. 23–24; C6-07 e C6-08. |
| Proposition 6.2.7 | 150–151 | 8559 | RLL 2.2.7, p. 24; le due implicazioni sono provate. |
| Proposition 6.2.8 | 151 | 8571 | RLL 2.2.8, pp. 24–25; matrici corrette, C6-07. |
| Example 6.2.9 | 151–152 | 8633 | RLL 2.2.9, pp. 25–26; importazione troncata, C6-04. |
| Definition 6.3.1 | 152 | 8660 | RLL 2.3.1, pp. 28–29; convenzione disgiunta e rettangolare coerente. |
| Lemma 6.3.2 | 152–153 | 8691 | Espansione del fatto dichiarato in RLL 2.3.1; C6-02/C6-07. |
| Proposition 6.3.3 | 153 | 8711 | RLL 2.3.2, pp. 29–30; tutti i cinque punti verificati; C6-03/C6-07. |
| Definition 6.3.4 | 154 | 8755 | RLL 2.3.3, p. 30; somma ben definita, associativa e commutativa. |
| Exercise 6.4.1 | 154 | 8770 | RLL Exercise 2.4, p. 31; vero, C6-03. |
| Exercise 6.4.2 | 154 | 8790 | RLL Exercise 2.5, p. 31; vero, C6-02. |
| Exercise 6.4.3 | 154–155 | 8795 | RLL Exercise 2.9, pp. 32–33; vero, C6-03/C6-09. |

## Controllo delle dipendenze e passaggio di falsificazione

Controllate le definizioni del capitolo 1 di algebra di Banach, unitizzazione esterna, spettro, positività e calcolo funzionale, il Lemma 1.5.10 sulla continuità e lo shift già dimostrato. Le omotopie sono nella norma, non nella topologia forte degli operatori. Nel caso non unitario la coniugazione rimane nell'ideale A; la differenza fra unitizzazione delle matrici e matrici sulla unitizzazione è essenziale e correttamente rispettata nella costruzione di wu.

Sono stati ricomputati i prodotti a blocchi delle Propositions 6.2.8 e 6.3.3, con dimensioni anche diverse; gli estremi dei cammini; l'ordine del prodotto nella catena di coniugazioni; il ricorso all'aggiunto nel verso finale di Proposition 6.2.6. Provati i casi p=q, p=0, p=1_A, matrici rettangolari e rango zero. Per A=0 le affermazioni non unitarie e il semigruppo si riducono correttamente al caso nullo. Le affermazioni per algebre unitarie usano la convenzione 1 diverso da 0 del capitolo 1.

I rinvii alle etichette del capitolo sono stati cercati in tutto il sorgente e letti nel loro contesto: capitoli 7–10 e 40. Emergono l'uso necessario dell'esercizio sul rango (C6-03) e il pedice mancante (C6-10). Gli altri impieghi esaminati di sollevamento, polarizzazione, soglia 2 per unitari e soglia 1 per proiezioni sono compatibili con gli enunciati. Non si estende questo giudizio alle intere dimostrazioni dei capitoli richiamanti.

## Fonti effettivamente lette e limiti della consegna

1. **M. Rørdam, F. Larsen, N. J. Laustsen, An Introduction to K-Theory for C*-Algebras, Cambridge, 2000**, capitolo 2, pp. 15–33 (pagine PDF 25–43 della copia locale). Confrontati tutti i risultati importati, incluse le continuazioni a pagina successiva e gli esercizi. La parte 2.2.10 sui sollevamenti generali non è importata nel capitolo e non è una lacuna per il solo fatto di essere omessa.
2. **B. Blackadar, K-Theory for Operator Algebras, seconda edizione, 1998**, Proposition 4.6.6 e Theorem 4.6.7, p. 24 (PDF 38), confrontati con la citazione attuale. Letto anche il richiamo alla retrazione polare in §8.1, p. 59 (PDF 73).
3. **Fonti interne:** i risultati precedenti indicati sopra sono stati controllati nel sorgente corrente e nei numeri del PDF/AUX corrispondenti. Non si attribuisce al presente audit una nuova verifica integrale dei capitoli 1–5.

Non manca un PDF indispensabile per concludere questo audit. L'eventuale importazione del secondo controesempio richiede un lavoro ulteriore sulle dipendenze di RLL 11.3.4; il rapporto non lo presenta come già svolto o come correzione già acquisita.

Non è stata eseguita una nuova compilazione: TeX e PDF sono rimasti identici alla versione compilata dall'action e sincronizzata prima dell'audit. Sono stati controllati il PDF corrente e i suoi localizzatori, non usata la compilazione come prova matematica. **I rilievi C6-01–C6-10 restano aperti; nessuna correzione al libro è inclusa in questa consegna.**
