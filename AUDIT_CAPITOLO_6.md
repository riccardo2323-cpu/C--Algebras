# Capitolo 6 — Projections and Unitary Elements

**Stato: CORRETTO E RICONTROLLATO. Tutti i rilievi C6-01–C6-10 sono chiusi nel perimetro descritto sotto.**

## Versione e perimetro

- Sorgente e PDF corretti: commit [96c5279](https://github.com/riccardo2323-cpu/C--Algebras/commit/96c52795468c50a6fe70676662ca5b16a0ed1054).
- Blob TeX: `ef6e296fa50762808a064497504cdb04bb982503`.
- Capitolo 6: **pp. 143–157**, quattro sezioni, **30 unità numerate**. Numeri stampati e pagine del visualizzatore coincidono.
- Il rapporto originario con i rilievi è conservato nella [versione a746f82](https://github.com/riccardo2323-cpu/C--Algebras/blob/a746f82/AUDIT_CAPITOLO_6.md).
- Letto integralmente il capitolo, confrontati enunciati e architettura delle prove con le fonti, ricontrollate le correzioni e viste tutte le pagine del capitolo. Controllati anche indice e pagine interessate dai rinvii successivi.
- Le modifiche esterne al capitolo riguardano il raccordo nella Proposition 7.1.8 e i riferimenti al rango e all'ortogonalità nei capitoli 7, 8 e 10. Non costituiscono un audit completo di tali capitoli.

## Rifinitura successiva alla critica esterna

La critica riferita al commit `b93c730` è stata valutata per singoli argomenti, senza adottarne i voti come evidenza matematica.

- **Accolta la stima esatta:** nella Proposition 6.2.7, `z-1=(2p-1)(q-p)` e `(2p-1)^2=1` danno `||z-1||=||p-q||`. La prova locale usa ora la soglia 1; la catena finita e l'ordine degli aggiunti restano gli stessi. Non cambia l'enunciato globale.
- **Precisato il monoide:** le proiezioni nulle di dimensioni diverse sono equivalenti mediante la matrice rettangolare nulla; la loro classe è l'identità additiva.
- **Aggiunto Example 6.3.5 con prova completa**, invece di lasciare la cancellazione a un esercizio. Controllato che una proiezione non nulla non sia equivalente neppure stabilmente a zero. La conseguenza per ogni mappa additiva in un gruppo segue cancellando l'immagine di [1].
- **Accolte le rifiniture linguistiche e tipografiche.** La prova esponenziale conserva entrambi i prodotti unitari e aggiunge la stima uniforme `||f_t-f_s|| <= |t-s| ||h||`; non omette una dipendenza dimostrativa.
- **Non aggiunti** il secondo controesempio soltanto citato e l'esercizio sull'ottimalità che richiede il winding number. Restano coerenti i confini dimostrativi stabiliti nell'audit.
- Ricompilato l'intero libro; controllate visivamente le quindici pagine del capitolo e il raccordo con la Parte II. Aggiornati tutti i localizzatori dell'inventario.

## Esito dei rilievi

| Rilievo | Localizzatore nel PDF corretto | Correzione e verifica |
|---|---|---|
| C6-01 | Lemma 6.1.12, p. 148, `CN1`, `CN2` | Ripristinata l'ipotesi di C*-algebra unitaria della fonte. Richiamata la serie già provata nel Lemma 1.4.1; dimostrata la stima della norma usando la normalizzazione dell'unità. La falsa generalizzazione a Banach non rimane. |
| C6-02 | Lemma 6.2.2, p. 149, `ex:25`; Lemma 6.3.2, p. 154 | Dimostrate prima dell'uso le identità delle isometrie parziali, tramite `(v-vp)*(v-vp)=0`. L'applicazione rettangolare è giustificata mediante un blocco quadrato. |
| C6-03 | Proposition 6.3.3, pp. 154–155; Propositions 6.4.1–6.4.2, pp. 156–157 | Provati integralmente ortogonalità, rango, traccia, classificazione di D(C), equivalenza unitaria e omotopia nello stesso spazio di matrici. Gli esercizi necessari sono diventati risultati dimostrati, conservando le etichette `ex:24` e `ex:Lars29`. |
| C6-04 | Example 6.2.10, p. 153, `example:529` | Chiuso **restringendo l'annuncio**, non fingendo di aver dimostrato il secondo controesempio. Rimane il controesempio MvN-equivalenti ma non unitariamente equivalenti, con prova completa e richiamo allo shift già costruito nell'Example 1.4.5. Il secondo controesempio della fonte richiede dipendenze topologiche non usate qui e non è importato. |
| C6-05 | Lemma 6.2.4 e Proposition 6.2.5, pp. 150–151 | Specificati spettro, unità e inverso nell'unitizzazione esterna. Il quoziente scalare e f(0)=0 dimostrano che il cammino costruito mediante calcolo funzionale torna nell'algebra non unitaria. |
| C6-06 | Definizione in prosa dopo Definition 6.1.9, p. 146; Proposition 6.1.10, p. 147 | Definiti retrazione e retrazione per deformazione forte; mantenuta e verificata l'omotopia congiunta. Uniformati A_+ e il dominio positivo della stima di continuità. |
| C6-07 | Lemma 6.1.6; Propositions 6.1.7, 6.2.3, 6.2.7, 6.2.9; Lemma 6.3.2 | Espansi gli altri cammini di Whitehead, la connessione per archi, i termini misti delle isometrie parziali, la catena finita delle coniugazioni, i prodotti a blocchi e l'appartenenza alla corretta unitizzazione. Conservata l'architettura della fonte. |
| C6-08 | Introduzione p. 143; Proposition 6.2.7, p. 151 | Attribuzione complessiva a RLL §§2.1–2.3 ed Exercises 2.4, 2.5, 2.9. RLL 2.2.6 è la fonte immediata della prova sulle proiezioni vicine; Blackadar resta un confronto secondario. |
| C6-09 | Tutto il capitolo, pp. 143–157 | Sistemati inglese, punteggiatura, trattini, formulazione del passaggio a K_0 nel caso unitario e salti di pagina degli enunciati. La sezione finale ora è “Orthogonality and rank”. Nessuna sottosezione. |
| C6-10 | Proposition 7.1.8, p. 165, `prop:618` | Scritti entrambi i passaggi di stabilizzazione: equivalenza unitaria in M_(2n), poi omotopia in M_(4n). Ripristinato il pedice h nella conclusione utilizzata dall'invarianza per omotopia. |

## Inventario completo e fonti

RLL = M. Rørdam, F. Larsen, N. J. Laustsen, *An Introduction to K-Theory for C*-Algebras*, Cambridge, 2000.

Le righe si riferiscono esclusivamente al commit fissato sopra; i numeri PDF identificano i risultati nella copia compilata. Per i risultati senza etichetta, numero, titolo e pagina sono il localizzatore stabile per il lettore.

| Unità PDF | Pagine | Riga TeX | Fonte e controllo |
|---|---:|---:|---|
| Definition 6.1.1 | 143 | 8060 | RLL 2.1.1, p. 15; omotopia nella norma. |
| Proposition 6.1.2 | 143 | 8067 | Espansione di RLL 2.1.1; cammini costante, inverso e concatenato, continuità al punto di giunzione. |
| Definition 6.1.3 | 144 | 8085 | RLL 2.1.2, p. 16. |
| Lemma 6.1.4 | 144 | 8091 | RLL 2.1.3, p. 16; esponenziale e ramo dell'argomento, soglia 2. |
| Corollary 6.1.5 | 144 | 8130 | RLL 2.1.4, p. 16; connessione per archi, `cor:MatrixUnitaryPaths`. |
| Lemma 6.1.6 (Whitehead) | 144–145 | 8136 | RLL 2.1.5, p. 17; tutti gli estremi e concatenamenti esplicitati. |
| Proposition 6.1.7 | 145 | 8214 | RLL 2.1.6, pp. 17–18; nessuna circolarità nell'identificazione della componente. |
| Lemma 6.1.8 | 146 | 8256 | RLL 2.1.7, pp. 18–19; tutti e tre i sollevamenti, anche quello matriciale. |
| Definition 6.1.9 | 146 | 8292 | RLL p. 19; seguono le definizioni topologiche necessarie. |
| Proposition 6.1.10 | 147 | 8311 | RLL 2.1.8, pp. 19–20; continuità e omotopia forte esplicitata. |
| Definition 6.1.11 | 147 | 8349 | RLL 2.1.9, p. 20; decomposizione polare e unicità. |
| Lemma 6.1.12 | 148 | 8357 | RLL 2.1.10, p. 20; ipotesi C* ripristinata. |
| Proposition 6.1.13 | 148 | 8386 | RLL 2.1.11, pp. 20–21; stima e segmento di invertibili. |
| Definition 6.2.1 | 149 | 8416 | RLL 2.2.1, pp. 21–22. |
| Lemma 6.2.2 | 149 | 8428 | RLL (2.3) ed Exercise 2.5, p. 31; ora prova interna completa. |
| Proposition 6.2.3 | 149–150 | 8459 | RLL 2.2.2, p. 22; unitizzazione esterna e termini misti espliciti. |
| Lemma 6.2.4 | 150 | 8497 | RLL 2.2.3, p. 22; ambiente spettrale precisato. |
| Proposition 6.2.5 | 150–151 | 8522 | RLL 2.2.4, p. 23; ritorno nell'ideale mediante quoziente scalare. |
| Proposition 6.2.6 | 151 | 8546 | RLL 2.2.5, p. 23; commutazione e calcolo funzionale. |
| Proposition 6.2.7 | 151 | 8565 | RLL 2.2.6, pp. 23–24; prodotto ordinato degli unitari della catena. |
| Proposition 6.2.8 | 152 | 8603 | RLL 2.2.7, p. 24; le due implicazioni. |
| Proposition 6.2.9 | 152–153 | 8616 | RLL 2.2.8, pp. 24–25; prodotti a blocchi e due unitizzazioni distinte. |
| Example 6.2.10 | 153 | 8692 | Prima costruzione di RLL 2.2.9, pp. 25–26; nessun annuncio della seconda. |
| Definition 6.3.1 | 153 | 8713 | RLL 2.3.1, pp. 28–29; unione dichiaratamente disgiunta. |
| Lemma 6.3.2 | 154 | 8744 | Espansione di RLL 2.3.1; transitività rettangolare giustificata in matrici quadrate. |
| Proposition 6.3.3 | 154–155 | 8772 | RLL 2.3.2, pp. 29–30; tutti i cinque punti provati. |
| Definition 6.3.4 | 155 | 8818 | RLL 2.3.3, p. 30; operazione ben definita sul quoziente. |
| Example 6.3.5 | 155 | 8839 | Conseguenza interna dello shift (Example 1.4.5) e di Proposition 6.3.3; mancata cancellazione provata, anche dopo stabilizzazione. |
| Proposition 6.4.1 | 156 | 8867 | RLL Exercise 2.4, p. 31; suggerimento sviluppato in prova per coppie e famiglie finite. |
| Proposition 6.4.2 | 157 | 8906 | RLL Exercise 2.9, pp. 32–33; rango, traccia, semigruppo e cammino unitario dimostrati. |

## Verifiche matematiche e delle dipendenze

Ricontrollati gli estremi dei cammini di Whitehead, l'ordine dei fattori nelle coniugazioni e l'aggiunto nel verso finale della Proposition 6.2.7. Ricalcolati i prodotti delle matrici u, w, wu della stabilizzazione: wu-I ha entrate in A, quindi appartiene alla corretta unitizzazione delle matrici; il secondo cammino resta in M_2(A) perché questo è un ideale.

Controllati i casi p=0, p=1_A, p=q, rango zero e matrici rettangolari di dimensioni diverse. L'inverso spettrale è calcolato nell'unitizzazione esterna anche quando A è unitario; il test p=1_A non produce più la precedente ambiguità. Per il rango, l'isometria fra le immagini è estesa per zero, e nel caso di eguale dimensione ambientale è completata sulle immagini ortogonali per ottenere l'unitario.

Verificate le dipendenze precedenti su positività, spettro, calcolo funzionale, serie di Neumann e shift unilaterale. Non duplicata la costruzione dello shift del capitolo 1. Le etichette degli esercizi trasformati in risultati sono conservate, mentre i richiami ora dicono “Lemma” o “Proposition” secondo il nuovo ambiente.

## Fonti effettivamente consultate

1. **RLL, capitolo 2, pp. 15–33**, pagine PDF 25–43 della copia locale. La scansione è stata letta visivamente, comprese continuazioni ed esercizi. Nella revisione delle correzioni sono stati riaperti in particolare Whitehead, decomposizione polare/Neumann, proiezioni, stabilizzazione, controesempio e semigruppo.
2. **Blackadar, K-Theory for Operator Algebras, seconda edizione, 1998**, Proposition 4.6.6 e Theorem 4.6.7, p. 24 (PDF 38), già confrontati nell'audit e mantenuti come fonte secondaria. Il confronto non sostituisce la fonte immediata RLL.
3. **Risultati interni precedenti**, verificati nel loro contesto per le dipendenze indicate. Non si dichiara qui un nuovo audit integrale dei capitoli 1–5.

Non manca una fonte necessaria per le correzioni adottate. Le prove degli esercizi della fonte sono sviluppate nel libro: non vengono attribuite alla fonte come dimostrazioni che essa stamperebbe integralmente.

## Compilazione e controllo editoriale

- Eseguito latexmk fino alla stabilizzazione dei riferimenti.
- PDF di **895 pagine**; nessun errore LaTeX, warning, overfull o underfull nel log finale.
- Viste tutte le pagine 143–157, l'indice pertinente e le pagine dei rinvii modificati.
- Gli enunciati di Neumann, ortogonalità e classificazione per rango non sono spezzati fra due pagine. La frase sul calcolo funzionale comincia intera a p. 151; il Lemma 6.3.2 è interamente a p. 154. La Proposition 6.3.3 prosegue a p. 155 con i punti (4) e (5), senza una riga isolata. La Parte II inizia a p. 159 e il capitolo 7 a p. 161.
- Controllato `git diff --check`. Le cancellazioni dei vecchi audit 3–5 effettuate dall'autore sono conservate; non sono correzioni matematiche a quei capitoli.

**Conclusione:** le dieci osservazioni dell'audit sono state trattate e ricontrollate. La chiusura di C6-04 è una delimitazione esplicita del contenuto. Non restano dipendenze dimostrative aperte individuate da questo audit del capitolo 6; questo giudizio non estende automaticamente la verifica al resto del libro.
