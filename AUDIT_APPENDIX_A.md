# Audit dell'Appendice A

## Versione, copertura e verdetto

Versione di riferimento aggiornata: [`e808997`](https://github.com/riccardo2323-cpu/C--Algebras/commit/e808997c5863f7f64802b51aa61278208348ca55), verificata anche su `origin/main`.
Sorgente: `C_-algebras.tex`, righe [50473](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50473)–[51102](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L51102). Nessuna modifica al TeX durante questo audit.
Protocollo: [AUDIT_PROTOCOL.md](AUDIT_PROTOCOL.md).

### Aggiornamento rispetto al controllo precedente

Il confronto integrale con `f185741db8cb77a0311f7bfdaa35042080e0a0f2` mostra che il testo dell’Appendice A è identico: nessuna definizione, ipotesi o prova è stata corretta nel frattempo. Lo spostamento è di **+3371 righe**. Il blob Git del sorgente corrente è `fea29c8fe77d16fa6fc354dd6e208ef032167f09`. Il blocco da `\appendix` fino a prima dell’Appendice B, normalizzato con terminatori LF, ha SHA-256 `1d8701c6cb18d10ba07721d09c3d594f7abbf14457c57aab60b0cb43b078e611` in entrambe le versioni.

Questo aggiornamento conserva il confronto bibliografico già svolto, ricontrolla i rilievi sul testo corrente e aggiorna tutti i localizzatori. Non finge una nuova consultazione delle fonti né la risoluzione dei problemi rimasti invariati. Sono state ricercate nuovamente tutte le citazioni esplicite delle etichette dell’Appendice A: ai sei richiami a risultati e definizioni si aggiunge un settimo richiamo generale alla convenzione di linearità, omesso dal precedente inventario.

I collegamenti alle righe sottostanti sono fissati al commit esaminato; le etichette LaTeX e i titoli nell’inventario permettono di ritrovare i passi nelle versioni future. I rilievi **A-01–A-10 restano aperti**, compresi quelli editoriali; nessun esito «corretto» nell’inventario chiude un rilievo associato.


Stato: **AUDIT COMPLETO CON RILIEVI**. Tutte le sette sezioni, i 23 ambienti matematici e i raccordi non numerati sono stati letti e controllati, con confronto delle fonti indicato nell'inventario. Sono stati controllati anche i sette richiami espliciti dal corpo principale verso questa appendice, senza estendere il verdetto agli interi capitoli che li contengono. Non rimangono fonti indispensabili da chiedere all'autore per questo audit. Restano da eseguire le correzioni del libro: audit completo non significa testo già corretto.

Verdetto: l'appendice è recuperabile con interventi locali. La sezione sulle misure richiede un intervento sostanziale: campo scalare, contenuto effettivo delle prove, controllo di norma e passaggio a C_0(X). Non emerge una confutazione dei teoremi standard correttamente formulati. Diverse prove brevi sono valide; non è giustificato chiamarle tutte incomplete soltanto perché sintetiche.

## Fonti effettivamente consultate

- Conway, *A Course in Functional Analysis*, seconda edizione, PDF locale in `Biblio/John B. Conway - A course in functional analysis second edition.pdf`. Letti i passaggi citati sotto mediante estrazione del testo; controllate anche visivamente le pagine stampate 48, 79, 95 e 106 per segni, ipotesi e divergenze decisive. La numerazione dei teoremi segue i capitoli di Conway.
- Folland, *Real Analysis*, capitolo 7: immagini fornite dall'autore, pagine stampate 204–225. Confrontati direttamente 7.2 e la prova, 7.5–7.6, 7.9–7.10, 7.15–7.18 e le note pertinenti. Queste immagini sono la fonte primaria di questo confronto, non il precedente rapporto di referee.
- Munkres, *Topology: A First Course*, edizione con sezioni numerate 5-1 e 7-7: [PDF del MIT](https://math.mit.edu/~hrm/palestine/munkres-topology.pdf). Controllati visivamente l'enunciato di Tychonoff, §5-1, Theorem 1.1, p. 232, e Baire, §7-7, Theorem 7.2 e Lemma 7.3, pp. 294–295. Non confondere questi numeri con quelli della seconda edizione di *Topology*.
- Trèves, *Topological Vector Spaces, Distributions and Kernels*, Academic Press, 1967: [PDF consultato](https://rexresearch1.com/TopologyLibrary/TopologicalVectorSpacesTreves.pdf). Definizione 19.2 e Proposizione 19.2, p. 197; Esempio IV, p. 198 (duale forte e notazione E'_b, controllata anche sull'immagine); Proposizione 32.5 e prova, pp. 340–341 (convergenza puntuale e uniforme sui compatti per famiglie equicontinue).
- Bruce–Ibarguengoytia–Poncin, *The Schwarz–Voronov Embedding of Z_2^n-Manifolds*, SIGMA 16 (2020), 002: [PDF della rivista](https://sigma-journal.com/2020/002/sigma20-002.pdf), Definizione B.5, p. 42, come precedente della definizione di algebra di Fréchet con moltiplicazione congiuntamente continua. Il controllo riguarda questa definizione; non si importa la successiva affermazione di equivalenza con la convenzione localmente m-convessa.
- Fragoulopoulou, *Automatic Continuity of *-Morphisms Between Non-Normed Topological *-Algebras*, Pacific J. Math. 147 (1991), [PDF della rivista](https://msp.org/pjm/1991/147-1/pjm-v147-n1-p05-s.pdf), §2, pp. 58–59: confronto fra terminologia con involuzione continua e semplicemente involutiva. Le ipotesi localmente m-convesse di alcuni risultati della fonte non sono aggiunte alla definizione generale del libro.
- Il vecchio audit è stato usato come elenco di dubbi. Le sue conclusioni non sono state assunte come verificate.

Le undici immagini fornite di Folland sono state conservate, senza alterazioni, nella cartella locale `Biblio/Folland - Chapter 7 - supplied scans/`, con nomi `pp-204-205.png` fino a `pp-224-225.png`. Il confronto non dipende quindi dalla permanenza degli allegati nella cartella temporanea. Anche i quattro PDF aggiuntivi scaricati per questo audit sono conservati in `Biblio/`. La disponibilità locale delle fonti è distinta dalla pubblicazione di questo rapporto: i PDF aggiuntivi non vengono inclusi nel commit dei due documenti di audit.

## Come ritrovare i punti nel PDF

Ogni rilievo indica anzitutto il numero stampato nel libro (per esempio **Lemma A.5.2**), poi la pagina. La colonna «Nel PDF» dell’inventario copre anche i passaggi senza numero, identificati mediante sezione e posizione rispetto al risultato vicino. I numeri sono stati confrontati con il PDF corrente di 838 pagine e con i riferimenti della compilazione dello stesso identico sorgente. In questa versione l’Appendice A occupa le pagine **815–823**; qui pagina stampata e posizione nel visualizzatore coincidono. Le pagine valgono per questa versione; numero, titolo e contesto restano i riferimenti principali.

## Rilievi prioritari

### A-01 — Campo scalare del lemma positivo

**Nel PDF:** Lemma A.5.2 (Positive representation lemma), p. 820: enunciato.

**Categoria:** enunciato ambiguo/mal tipizzato. **Priorità:** alta. **Posizione:** riga [50854](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50854), `lem:AppendixPositiveRiesz`.

Si scrive `L:C(X)->R`, mentre nel contesto delle C*-algebre `C(X)` è complesso. La linearità non è neppure esplicitata nell'enunciato. Una mappa complessa lineare positiva deve avere codominio C; la versione reale deve partire da C(X,R). L'identità di integrazione dichiarata per ogni f complessa non è compatibile con un codominio reale.

Se si tentasse di interpretare la mappa come reale-lineare sullo spazio delle funzioni complesse, la positività sulle funzioni reali non negative non basterebbe: L(f)=Im f(x_0) è reale-lineare, continua e nulla su tutte le funzioni reali, ma non è rappresentabile dalla misura positiva richiesta. Questo confuta quell'interpretazione, non il teorema standard.

**Fonte:** Folland 7.2, p. 205, e 7.15, p. 215, dove la distinzione C_0(X,R) è esplicita. **Intervento proposto:** qui usare la versione reale `L:C(X,R)->R`, lineare e positiva; poi passare esplicitamente al caso complesso nel teorema successivo.

### A-02 — La costruzione della misura è uno schema, non la prova di Folland espansa

**Nel PDF:** Lemma A.5.2, p. 820: dimostrazione.

**Categoria:** prova incompleta e compressione sostanziale della fonte. **Priorità:** alta. **Posizione:** righe [50864](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50864)–[50894](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50894), prova di `lem:AppendixPositiveRiesz`.

La definizione di mu sugli aperti e l'infimo mu* non bastano a produrre una misura. Il richiamo al «usual Caratheodory argument» omette proprio la verifica delle sue ipotesi. Folland 7.2, pp. 206–208, separa quattro passaggi: mu* è una misura esterna; gli aperti sono misurabili; la formula sui compatti; l'identificazione dell'integrale. La prova del libro non svolge questi passaggi e non indica un teorema preciso che li sostituisca. La frase sui «disjoint compact cores» non è una condizione matematica definita nel testo. Anche «uniform continuity of the scalar range» non descrive una prova dell'identità di integrazione.

**Intervento proposto:** dato il permesso per le appendici, enunciare il risultato e citare precisamente Folland 7.2, con 7.5/7.6 per la regolarità su tutti i Borel nel caso finito. Se si conserva una prova, riprendere i quattro passaggi della fonte. Non aggiungere una diversa costruzione della misura senza necessità.

### A-03 — Prova complessa: addendi, unicità e isometria

**Nel PDF:** Teorema A.5.3 (Riesz–Markov–Kakutani), p. 821: dimostrazione.

**Categoria:** errore locale e passaggi mancanti. **Priorità:** alta. **Posizione:** riga [50897](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50897), `thm:AppendixRieszMarkov`, soprattutto [50917](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50917)–[50931](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50931).

Scrivendo L=A+iB, A e B sono reali sulle funzioni reali; i due addendi A e iB non lo sono. La frase «Both summands are real» è falsa letteralmente. Esempio: L(f)=i f(x_0); il secondo addendo non è reale sulle funzioni reali.

La sola approssimazione di conjugate(h) in L^1(|mu|) non produce test nella palla unitaria di C(X): manca il vincolo sup-norm <=1. Folland 7.17, p. 216, usa Lusin (7.10) con controllo uniforme. È il passaggio da reinserire se si mantiene la prova. Un'alternativa corretta sarebbe troncare radialmente gli approssimanti al disco unitario, ma il protocollo suggerisce di conservare l'argomento della fonte.

La decomposizione positiva è vera, ma «lattice operations» omette il calcolo di Folland 7.15: per 0<=g<=f_1+f_2 si usa g_1=min(g,f_1), g_2=g-g_1; queste due funzioni danno la subadditività opposta alla superadditività immediata. Non è un errore del risultato.

L'unicità della misura complessa richiede ridurre una differenza di misure segnate a due misure positive con gli stessi integrali, quindi usare il lemma positivo. «Applied to real and imaginary parts» è troppo condensato per identificare esattamente questo passaggio.

**Intervento proposto:** A e B definiti separatamente; decomposizione seguendo 7.15; isometria seguendo 7.17; unicità esplicitata. Oppure enunciato citato senza prova, legittimo in appendice.

### A-04 — Passaggio non giustificato a C_0(X)

**Nel PDF:** § A.5, p. 821: paragrafo «For a locally compact Hausdorff space» dopo la prova del Teorema A.5.3.

**Categoria:** rinvio dimostrativo non valido. **Priorità:** alta. **Posizione:** righe [50934](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50934)–[50937](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50937).

Il risultato è vero, ma non segue dalla «same proof»: la prova compatta usa 1 e L(1), che non esistono in C_0(X) quando X non è compatto. Folland procede direttamente sul localmente compatto: 7.15, 7.17 e poi 7.18 come conseguenza compatta. L'inversione dell'ordine nel libro ha perso questo raccordo.

**Intervento proposto:** enunciare precisamente l'isomorfismo isometrico C_0(X)^* = M(X), con M(X) spazio delle misure complesse di Radon di variazione totale finita, e citare 7.17. È inutile introdurre una prova nuova. Per misure positive finite la regolarità su tutti i Borel segue da 7.5/7.6; non trasferire questa conclusione indistintamente alle misure localmente finite infinite.

### A-05 — Continuità presupposta nel teorema del grafico chiuso

**Nel PDF:** Introduzione all’Appendice A, p. 815, e Teorema A.4.5 (Closed graph theorem), p. 819.

**Categoria:** conflitto di ipotesi/convenzioni. **Priorità:** media. **Posizione:** riga [50482](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50482) e riga [50806](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50806), `thm:AppendixClosedGraph`.

La convenzione iniziale assume continui tutti gli operatori lineari fra normati salvo eccezione. Il teorema deve invece partire da T lineare non previamente continuo. Così scritto non è un teorema falso, ma la convenzione ne svuota la direzione sostanziale.

**Fonte:** Conway III.12.6, p. 91. **Intervento:** aggiungere «not assumed continuous» o restringere la convenzione iniziale. La prova mediante il grafico, la proiezione e l'inversa limitata è corretta.

### A-06 — WOT e topologia debole: eccezione finito-dimensionale

**Nel PDF:** § A.7, p. 823: paragrafo finale «The weak-operator topology», dopo la Proposizione A.7.1.

**Categoria:** sovraaffermazione. **Priorità:** media. **Posizione:** righe [51097](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L51097)–[51098](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L51098).

La frase «is not the Banach-space weak topology» è assoluta; in dimensione finita le topologie coincidono. La relazione sempre valida è WOT <= sigma(B(H),B(H)^*), poiché i coefficienti matriciali sono funzionali normo-continui. Scrivere che in generale l'inclusione è stretta, senza negare l'uguaglianza in tutti i casi. Una verifica dell'eccezione non richiede alcuna fonte controversa: su uno spazio vettoriale finito-dimensionale tutte queste topologie vettoriali Hausdorff coincidono. In dimensione infinita la distinzione è reale: le proiezioni sui sottospazi finito-dimensionali convergono fortemente a I, ma un funzionale continuo che annulla K(H) e vale 1 su I impedisce la convergenza debole di Banach. Tale funzionale esiste per Hahn–Banach sul quoziente B(H)/K(H).

La proposizione precedente parla correttamente di SUCCESSIONI convergenti per dedurre limitatezza uniforme, e la proposizione sulle reti fortemente convergenti assume già limitatezza uniforme. Non esiste qui l'errore di estendere automaticamente Banach–Steinhaus a una rete convergente arbitraria.

### A-07 — Teorema spettrale: ricostruire il passaggio della fonte

**Nel PDF:** Teorema A.6.4 (Spectral theorem for compact self-adjoint operators), p. 822.

**Categoria:** prova da espandere e casi degeneri. **Priorità:** media. **Posizione:** riga [51013](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L51013), `thm:AppendixCompactSpectral`.

La strategia corrisponde a Conway II.5.9 e alla prova di II.5.1, pp. 48–49. Nel libro il caso T=0 non è separato prima della scelta di vettori unitari e dell'estrazione di un autovettore; H={0} è un ulteriore caso da trattare immediatamente. Scrivere lambda=+/-||T|| preserva il segno originale senza sostituire tacitamente T con -T.

La ricorsione deve scegliere l'intero autospazio dell'autovalore di modulo massimo della restrizione. L'identità determinante della fonte è

`||T - sum_{k<=N} lambda_k P_k|| = ||T|_(E_1+...+E_N)^perp|| = |lambda_(N+1)| -> 0`.

Questa formula chiarisce contemporaneamente esaurimento e convergenza in norma operatoriale, più forte della formula puntuale scritta nel libro. La prova corrente è riconoscibile e riparabile; non emerge una confutazione dell'enunciato. Va richiamato anche il risultato sulla norma numerica autoaggiunta che Conway tratta in II.2.13, invece di attribuire tutta la conclusione alla sola parola «polarization».

### A-08 — Definizioni e prerequisiti da rendere espliciti

**Nel PDF:** Definizioni A.1.1 e A.1.4 (pp. 815–816); Teorema A.3.1 (p. 817); Teorema A.5.1 e Lemma A.5.2 (p. 820); § A.6 (pp. 821–822). I singoli punti sotto precisano quale nozione manca.

**Categoria:** definizioni/dipendenze. **Priorità:** media.

- Riga [50546](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50546): «absorbs B» non è spiegato; aggiungere la condizione di scala per gli intorni (Conway IV.2.5, p. 106). La caratterizzazione tramite seminorme è corretta.
- Riga [50631](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50631): «sublinear» non è definito nell'appendice; la ricerca nel sorgente non ha trovato una definizione precedente. Conway III.6.1, pp. 77–78, lo definisce prima dell'enunciato. Servono subadditività e omogeneità positiva per scalari reali non negativi; non positività dei valori.
- Riesz-Hilbert, compatti e teorema spettrale usano proiezione ortogonale, Bessel, basi ortonormali e proprietà dell'aggiunto. Sono prerequisiti standard, ma il loro statuto va dichiarato: Conway I.2.5–2.7, pp. 9–10; I.4.7–4.10, p. 15, e successiva teoria delle basi in I.4; II.2.4, II.2.6–2.7, pp. 31–32. Il testo usa una proiezione già a riga [1882](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L1882), senza che questo uso costituisca il teorema generale di esistenza. Non serve ricostruire tutta la teoria di Hilbert in appendice: basta dichiarare il livello d'ingresso e rinviare precisamente.
- Total boundedness, reti/sottoreti e variazione totale compaiono come nozioni note. La ricerca nel sorgente ne ha trovato usi, non un blocco preliminare che le definisca sistematicamente. Per reti e convergenza: Conway, Appendice A, §2, pp. 371–373; la fonte stessa non sviluppa la definizione di sottorete. Si può evitare il problema usando la sua caratterizzazione della compattezza mediante punti di accumulazione (A.2.6), oppure definire anche le sottoreti. Per la totale limitatezza basta la definizione tramite reti finite; per la variazione totale e la regolarità di una misura complessa, Conway Appendice C, C.3–C.4 e C.9–C.10, pp. 378–380, e Folland 7.16. Nel libro è definita esplicitamente solo la regolarità positiva: precisare che quella complessa si riferisce a |mu|.
- Il primo ambiente costruisce una topologia mediante seminorme, ma non dà la definizione generale di spazio vettoriale topologico localmente convesso, usata subito dopo. Aggiungere una frase sugli intorni convessi di zero e sulla continuità delle operazioni, oppure dichiarare esplicitamente queste nozioni preliminari: Conway IV.1.1–1.2, pp. 99–100. Non è un errore della costruzione tramite seminorme.
- **Dubbio risolto:** `E'_b` non è una notazione inventata. Trèves, p. 198, Esempio IV, usa esattamente questo simbolo. Le seminorme del libro descrivono la stessa topologia della Definizione 19.2 e della Proposizione 19.2, p. 197. Aggiungere il riferimento; non cambiare simbolo.

### A-09 — Due espansioni brevi, senza problema strutturale

**Nel PDF:** Corollario A.3.4 (Separation and distance), p. 818; Teorema A.4.2 (Uniform boundedness principle), p. 819.

**Categoria:** giustificazione locale. **Priorità:** bassa.

Separazione, riga [50703](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50703): la prova mostra ||g||<=1, ma deve giustificare l'uguaglianza richiesta. Con d=dist(x,M)>0 e ||x-m_n||->d, si ha g(x-m_n)=d e ||g||>=d/||x-m_n||->1. Conway III.6.8, pp. 79–80, usa invece il quoziente X/M e controlla esplicitamente la norma. Per fedeltà si può tornare alla prova della fonte; mantenere l'estensione sulla retta è una variante da motivare, non una trascrizione identica.

Uniforme limitatezza, riga [50752](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50752): E_n è già dichiarato chiuso. Il punto x_0+rx con ||x||=1 può stare sul bordo della palla aperta, ma appartiene a E_n per chiusura. Basta dirlo o usare r/2. Non è un errore della prova. Inoltre questa prova via Baire è proposta in Conway III.14, esercizio 1; il precedente audit aveva confrontato soltanto la diversa prova principale di III.14.1.

### A-10 — Attribuzione, notazione e struttura

**Nel PDF:** Introduzione, p. 815; Lemma A.1.2 e Definizione A.1.3, pp. 815–816; § A.7 e Proposizione A.7.1, p. 823; struttura complessiva §§ A.1–A.7.

**Categoria:** provenienza/editoria. **Priorità:** bassa o bibliografica.

La definizione di Fréchet adottata include convessità locale; Conway IV.2.4 usa una convenzione più ampia ma segnala espressamente la variante scelta dal libro. Non c'è errore matematico e non occorre importare la convenzione più ampia. Va dichiarata la scelta.

La restrizione a seminorme crescenti nel lemma di metrizzazione è innocua; Conway IV.2.1 non la richiede. Non c'è obbligo di generalizzare il lemma. La monotonia non è necessaria nemmeno per la prova: ogni singolo termine della serie controlla la seminorma corrispondente.

L'introduzione rinvia a Conway I–VI, ma WOT/SOT sono confrontabili con IX.1.2–1.3, pp. 256–257. Occorrono localizzatori per blocchi e una descrizione bibliografica esatta. La frase introduttiva sulle prove va resa compatibile con l'eventuale scelta di enunciare risultati esterni.

Le proprietà operatoriali finali sono una sintesi di definizioni, uniforme limitatezza e identità elementari, non la trascrizione di un unico teorema di Conway. Questo è matematicamente legittimo; la provenienza va descritta senza fingere una corrispondenza uno-a-uno. La convenzione più ampia di algebra di Fréchet (continuità congiunta, senza assumere seminorme submoltiplicative) ha un precedente esplicito nella Definizione B.5 di Bruce–Ibarguengoytia–Poncin. Dichiararla, senza confonderla con la convenzione localmente m-convessa adottata da altri autori.

Le sette sezioni dell'appendice hanno funzioni riconoscibili. L'assenza di sottosezioni qui non è un difetto automatico; la sezione sui due Riesz potrebbe essere divisa in due sottosezioni se si mantengono entrambe le prove estese. Non ci sono sezioni «What has been established» in questo blocco.

## Inventario della lettura e del confronto

Le righe sono quelle della versione dichiarata. «Corretto» indica l'esito del controllo effettuato, non una garanzia assoluta. I dettagli dei rilievi sono scritti una sola volta sopra.

| Nel PDF | Riga TeX | Unità | Esito e confronto effettivo |
|---|---|---|---|
| Introduzione all’Appendice A, p. 815 | [50475](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50475) | Introduzione e convenzioni | A-05, A-10. |
| Definizione A.1.1, p. 815 | [50488](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50488) | Seminorme e famiglia separante | Corretto; confronto completato con Conway IV.1.1–1.4, pp. 99–101. A-08 per la nozione generale di localmente convesso. |
| Lemma A.1.2, pp. 815–816 | [50506](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50506) | Metrizzazione — `lem:FrechetMetrizationCriterion` | Corretto; confronto Conway IV.2.1, pp. 105–106. A-10. Il confronto delle basi di intorni può essere reso esplicito, non occorre cambiare la metrica. |
| Definizione A.1.3, p. 816 | [50536](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50536) | Fréchet, algebra, *-algebra | Definizioni coerenti; Conway IV.2.4, p. 106; Bruce–Ibarguengoytia–Poncin B.5, p. 42; confronto terminologico con Fragoulopoulou §2. A-10. |
| Definizione A.1.4, p. 816 | [50544](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50544) | Limitatezza e duale forte — `def:StrongDualTopology` | Corretto; Conway IV.2.5; Trèves 19.2 ed Esempio IV, pp. 197–198. A-08 per la parola absorbs. |
| § A.2, apertura, p. 816 | [50561](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50561) | Debole e debole-* | Corretto; confronto completato con Conway IV.1.7–1.8 e V.1.1, pp. 124–125. Non è identificato tacitamente un duale con un preduale diverso. |
| § A.2, paragrafo prima del Teorema A.2.1, p. 816 | [50580](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50580) | Prerequisiti topologici e di misura | Ammessi in appendice; Zorn, Urysohn, Caratheodory e decomposizione polare sono dichiarati. A-08 per le altre nozioni presupposte; A-02 impedisce di scambiare il richiamo a Caratheodory per la verifica delle sue ipotesi. La decomposizione polare è confrontata anche con Conway C.9. |
| Teorema A.2.1, p. 816 | [50586](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50586) | Tychonoff — `thm:AppendixTychonoff` | Corretto; enunciato confrontato visivamente con Munkres §5-1, Theorem 1.1, p. 232. Prova assente legittimamente. |
| Teorema A.2.2, pp. 816–817 | [50591](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50591) | Banach–Alaoglu — `thm:AppendixBanachAlaoglu` | Prova corretta; confronto Conway V.3.1, pp. 130–131. Indicizzazione su tutto X invece che sulla palla: variante esplicita e valida, evita l'estensione omogenea necessaria nella fonte. |
| § A.2, dopo la prova del Teorema A.2.2, p. 817 | [50618](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50618) | Altre palle duali e compattezza | Corretto per palle normiche chiuse, anche traslate. «Compactness for nets» va sostituito dalla caratterizzazione per sottoreti; non è una confutazione del teorema. |
| Teorema A.3.1, p. 817 | [50630](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50630) | Hahn–Banach reale — `thm:AppendixHahnBanachReal` | Argomento corretto di estensione unidimensionale e Zorn; confronto III.6.2 e III.6.9–6.11. A-08 per sublinearità. |
| Teorema A.3.2, pp. 817–818 | [50662](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50662) | Hahn–Banach normato — `thm:AppendixHahnBanach` | Corretto; confronto III.6.3–6.5, pp. 78–79. La norma della parte reale non supera \|\|f\|\|, sufficiente per la fase usata. |
| Corollario A.3.3, p. 818 | [50689](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50689) | Funzionale normante — `cor:AppendixNormingFunctional` | Corretto; III.6.7. Per x=0 l'identità del supremo è immediata; l'enunciato di esistenza è già limitato a x diverso da zero. Nessun errore sostanziale. |
| Corollario A.3.4, p. 818 | [50703](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50703) | Separazione e distanza — `cor:AppendixSeparation` | Risultato vero; A-09. |
| Teorema A.4.1, p. 818 | [50728](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50728) | Baire — `thm:AppendixBaire` | Corretto; stessa struttura di Munkres §7-7, Theorem 7.2 e Lemma 7.3, pp. 294–295. Il libro specializza al caso metrico e incorpora il lemma nella prova; ragione precisa della variazione: non occorre il caso compatto Hausdorff generale. La prova funziona anche con punti isolati. |
| Teorema A.4.2, p. 819 | [50752](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50752) | Uniforme limitatezza — `thm:AppendixUniformBoundedness` | Prova corretta con esplicitazione del bordo; fonte via Baire individuata nell'esercizio III.14.1. A-09. |
| Teorema A.4.3, p. 819 | [50774](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50774) | Applicazione aperta — `thm:AppendixOpenMapping` | Prova valida; struttura confrontata con III.12.1–12.4, pp. 90–91. Somma delle norme strettamente <1: il primo addendo è strettamente <1/2 e la coda <=1/2. Riscalature sintetiche ma giustificabili senza lemma nuovo. |
| Corollario A.4.4, p. 819 | [50798](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50798) | Inversa limitata — `cor:AppendixBoundedInverse` | Corretto; III.12.5. |
| Teorema A.4.5, p. 819 | [50806](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50806) | Grafico chiuso — `thm:AppendixClosedGraph` | Prova corretta; conflitto di convenzioni A-05. III.12.6. |
| Teorema A.5.1, p. 820 | [50825](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50825) | Riesz-Hilbert — `thm:AppendixRieszHilbert` | Formula del vettore corretta per linearità nel primo argomento; confronto I.3.4, p. 13. Se f non nullo, z in ker(f)^perp non nullo implica f(z) non nullo. Caso f=0 già trattato. A-08 per proiezione. |
| § A.5, paragrafo prima del Lemma A.5.2, p. 820 | [50849](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50849) | Regolarità della misura positiva finita | Definizione corretta sul compatto; Folland p. 205 e 7.5/7.6. |
| Lemma A.5.2, p. 820 | [50854](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50854) | Rappresentazione positiva — `lem:AppendixPositiveRiesz` | A-01 e A-02; confronto diretto Folland 7.2, pp. 205–208. |
| Teorema A.5.3, p. 821 | [50897](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50897) | Riesz–Markov complesso — `thm:AppendixRieszMarkov` | Enunciato standard corretto; prova A-03. Folland 7.15–7.18, pp. 215–217. |
| § A.5, paragrafo dopo il Teorema A.5.3, p. 821 | [50934](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50934) | Versione C_0(X) | A-04. |
| § A.6, apertura, p. 821 | [50941](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50941) | Definizione di compatto | Coerente; immagine della palla chiusa relativamente compatta. |
| Proposizione A.6.1, p. 821 | [50946](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50946) | Proprietà dei compatti — `prop:AppendixCompactBasic` | Corretto; Conway II.4.4, pp. 41–42. La fonte usa una base del range chiuso, il libro una rete finita: variante valida, da dichiarare. Proprietà dell'aggiunto in II.2.6–2.7. Per rango finito: se ran(T) è contenuto in un sottospazio finito E con proiezione P, T=PT e T*=T*P, quindi anche T* ha rango finito. |
| Proposizione A.6.2, p. 822 | [50970](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50970) | Compatti e successioni deboli — `prop:AppendixCompactWeakNorm` | Enunciato corretto per Hilbert; confronto VI.3.2–3.3, p. 173. La fonte usa riflessività, il libro diagonalizzazione: variante da rendere esplicita. Espandere Bessel e passaggio dalla base a tutti i vettori se si mantiene questa prova. |
| Proposizione A.6.3, p. 822 | [50992](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L50992) | Convergenza forte su compatti — `prop:AppendixStrongCompact` | Corretto; Trèves 32.5, pp. 340–341, dà esattamente il principio generale e il medesimo argomento per coperture finite. Applicarlo alla famiglia {T_i,T}, equicontinua perché uniformemente limitata. Seconda conclusione corretta via aggiunti. |
| Teorema A.6.4, p. 822 | [51013](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L51013) | Spettrale compatto — `thm:AppendixCompactSpectral` | A-07; confronto II.5.1 e II.5.9, pp. 46–49. |
| § A.7, apertura, p. 823 | [51054](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L51054) | Definizione WOT/SOT | Corretta; confronto IX.1.2–1.3. |
| Proposizione A.7.1, p. 823 | [51066](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L51066) | Proprietà topologie operatoriali — `prop:AppendixOperatorTopologies` | Corretto; Conway IX.1.3 per convergenza e insiemi totali, III.14 per uniforme limitatezza; II.2.10, pp. 32–33, per shift e aggiunto. Moltiplicazione e aggiunto sono conseguenze dirette delle identità già scritte, verificate con entrambe le convenzioni di linearità. Non è una trascrizione di un singolo teorema: A-10. Lo shift è già definito nel libro a riga [8183](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L8183); basta un richiamo se si vuole autonomia dell'appendice. |
| § A.7, paragrafo finale dopo la Proposizione A.7.1, p. 823 | [51097](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L51097) | WOT contro debole di Banach | A-06. |

## Richiami, notazione e controllo editoriale conclusivo

I sette richiami esterni all'Appendice A sono stati localizzati e letti nel loro contesto immediato:

- Riga [386](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L386): Banach–Alaoglu applicato alla palla duale per lo spettro dei caratteri. Ipotesi compatibili; la prova verifica anche phi(1)=1, quindi non perde la non nullità del carattere.
- Riga [1957](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L1957): uniforme limitatezza per la famiglia di centralizzatori. Il dominio A è Banach, ogni operatore è già stato mostrato limitato e la limitatezza puntuale segue dal centralizzatore nell'altra variabile. Il richiamo ha le ipotesi richieste.
- Riga [2439](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L2439): esercizio su Riesz–Markov. **Precisazione da correggere nel punto d'uso:** scrivere funzionale lineare continuo e misura complessa regolare; la convenzione di continuità dell'Appendice A è limitata all'appendice, non autorizza qui «every linear functional». Per i successivi punti GNS specificare che si assume la condizione di stato del punto 1. Questo è un rilievo sul raccordo, non una confutazione di Riesz–Markov.
- Riga [8136](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L8136): compatti come chiusura dei rango finito. Il risultato è effettivamente dimostrato nella prova di `prop:AppendixCompactBasic`, anche se non è esplicitato nell'enunciato. Conviene inserirvelo. La vicina affermazione sull'unicità dell'ideale chiuso non è provata da questa proposizione e non va attribuita ad essa.
- Riga [36658](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L36658): richiamo generale ad `app:FunctionalAnalysis` per la linearità del prodotto scalare di Hilbert nel primo argomento. Compatibile con `thm:AppendixRieszHilbert`; il testo distingue esplicitamente la convenzione dei moduli destri. Questo settimo richiamo era assente dall’inventario precedente.
- Righe [20591](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L20591) e [21055](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L21055): richiami alla sezione sugli spazi di Fréchet per metrizzazione e duale forte. Le definizioni richiamate coincidono; non si è cambiata la convenzione sul duale.

Le etichette richiamate all'interno dell'appendice sono presenti e non duplicate; la dipendenza fra Hahn–Banach, Baire, uniforme limitatezza, inversa limitata e compatti non forma un ciclo. Le citazioni Conway1990 e Folland1999 corrispondono alle voci bibliografiche della seconda edizione dichiarata. Il confronto delle fonti aggiuntive non modifica automaticamente la bibliografia TeX: i localizzatori sono pronti per la correzione autorizzata.

Sul piano editoriale non emergono refusi inglesi indipendenti più importanti delle formulazioni già segnalate. Non si aggiungono sottosezioni per raggiungere una quota. Nessuna riscrittura di voce o ristrutturazione generale è necessaria per risolvere i rilievi.

## Chiusura e interventi successivi

L’aggiornamento dell’audit completo dell’Appendice A alla versione indicata è concluso. Le fonti necessarie sono disponibili; non resta una richiesta di PDF pendente. Il rapporto non dichiara corrette le prove contestate: per renderle definitive occorre applicare A-01–A-10 e la precisazione nell'esercizio a riga [2439](https://github.com/riccardo2323-cpu/C--Algebras/blob/e808997c5863f7f64802b51aa61278208348ca55/C_-algebras.tex#L2439), scegliendo in particolare fra una prova fedele e completa di Riesz–Markov e un enunciato citato, consentito in appendice.

Non è stata eseguita una nuova compilazione: questo turno modifica soltanto il protocollo e il rapporto, non il TeX. Non si attribuisce alla vecchia compilazione alcun valore di verifica matematica. Dopo le correzioni del libro serviranno ricontrollo delle parti modificate e compilazione con riferimenti stabili.

Il resto del libro rimane NON ESAMINATO da questo audit, salvo il controllo locale dei sette richiami sopra elencati. Non sono stati modificati il sorgente, il PDF o i vecchi registri che dichiaravano globalmente le parti «proved».
