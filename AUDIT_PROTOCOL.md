# Protocollo di audit del libro

## Autorità e scopo

Questo documento registra le regole concordate con l'autore. Si applica capitolo per capitolo e alle appendici. L'audit produce diagnosi documentate; non autorizza modifiche al TeX. Le correzioni richiedono una richiesta distinta e un successivo ricontrollo. Una compilazione riuscita non verifica la matematica.

## 1. Priorità

1. Validità matematica di definizioni, enunciati e dimostrazioni.
2. Aderenza verificabile alle fonti, comprese convenzioni e dipendenze.
3. Introduzione tempestiva e coerente di oggetti e notazione.
4. Struttura di un libro matematico e qualità espositiva.

## 2. Fedeltà alle fonti

Una prova tratta da una fonte autorevole deve conservarne l'architettura matematica, le ipotesi e i passaggi. Sono ammesse espansioni di passaggi impliciti e la trasformazione dei risultati richiamati nella fonte in lemmi interni. La fedeltà matematica non richiede una riproduzione letterale della prosa.

Una modifica strutturale richiede un VERO motivo, esplicito e verificabile. Senza tale motivo la deviazione è un possibile errore di trascrizione o ricostruzione da investigare, non un miglioramento presunto. Eleganza, brevità o apparente equivalenza non bastano. Restrizioni di portata, cambi di convenzione e correzioni alla fonte devono essere dichiarati e controllati nelle applicazioni. Non estendere ipotesi o conclusioni silenziosamente.

Per ogni risultato importato registrare fonte, edizione, teorema/sezione/pagina, corrispondenza dell'enunciato e della prova, traduzione della notazione e deviazioni motivate. Distinguere ricostruzione fedele, modernizzazione, sintesi di fonti e argomento sviluppato nel libro. La novità scientifica richiede una ricerca distinta: non si deduce dall'assenza di una fonte trovata.

## 3. Corpo principale e appendici

Nel corpo principale i risultati usati devono essere dimostrati internamente, oppure essere prerequisiti esplicitamente enunciati nelle appendici. Una citazione esterna da sola non sostituisce una dimostrazione. Controllare che la catena delle dipendenze non sia circolare.

La regola vale anche quando la fonte originale omette la prova o lascia un passaggio al lettore: il corpo principale deve completare le dimostrazioni che usa. Distinguere nel rapporto il calcolo elementare da espandere dalla lacuna strutturale; gli esercizi assegnati al lettore non sono automaticamente prove mancanti, salvo quando un risultato necessario viene affidato soltanto a essi.

Le appendici possono enunciare teoremi senza prova e usare teoremi esterni nelle dimostrazioni. Occorrono comunque enunciati precisi, ipotesi complete, convenzioni compatibili e fonti con localizzatori verificati. Una prova abbozzata non diventa completa perché una prova completa esiste altrove: scegliere esplicitamente fra prova, schema dichiarato ed enunciato citato. Non trasferire risultati specialistici nelle appendici al solo scopo di eludere l'obbligo di dimostrarli.

## 4. Definizioni e notazione

Ogni oggetto, strumento o simbolo non elementare deve essere definito prima dell'uso o appartenere ai prerequisiti dichiarati. Distinguere definizione assente, definizione precedente ma non richiamata, cambio di convenzione e autentico prerequisito.

In caso di omissione tornare prima alla fonte: cercare definizioni, ipotesi permanenti e lemmi precedenti che non siano stati importati. Non inventare una definizione riparatrice per far funzionare il testo.

La notazione può essere moderna e diversa da quella storica, ma deve avere un precedente autorevole verificabile. Non richiedere una citazione a ogni occorrenza di simboli elementari; registrare la fonte delle convenzioni specialistiche e la traduzione coerente fra le fonti. Controllare campi scalari, linearità, lati dei moduli, segni, normalizzazioni, domini, completamenti e significati concorrenti.

## 5. Struttura e voce del libro

Il libro usa parti, capitoli e sezioni, mai sottosezioni o sottosottosezioni. È una regola esplicita dell'autore: non introdurre `\subsection` o `\subsubsection`, neppure per rendere simmetrici capitoli diversi. Organizzare il contenuto tramite sezioni omogenee e ambienti matematici, secondo le dipendenze effettive; nessuna ristrutturazione automatica basata sulla lunghezza.

Quando la fonte principale è Putnam, confrontare i passaggi sostanziali anche con una fonte autorevole indipendente: non assumere che una formula sia corretta soltanto perché coincide con le dispense. Conservare l'attribuzione a Putnam e distinguere gli errori della fonte dagli errori di trascrizione del libro.

Valutare le sezioni «What has been established» e analoghe: distinguere ripetizione, sintesi matematica utile e raccordo. Non eliminarle né convertirle in teoremi automaticamente. Evitare resoconti del lavoro svolto, promesse di certificazione e metacommenti privi di funzione matematica. Conservare il susseguirsi di definizioni, lemmi, teoremi ed esempi; evitare riempitivi. Gli esempi commutativi/non commutativi sono utili quando chiariscono un punto preciso.

## 6. Metodo di verifica

Fissare commit e stato del sorgente, includendo eventuali modifiche non committate. Usare etichette stabili e righe di quella versione. Il TeX corrente prevale sui vecchi rapporti. Rapporti e risposte precedenti sono indizi da verificare, non autorità.

Leggere integralmente il blocco assegnato, inclusi testo fra gli ambienti, ipotesi permanenti e conclusioni non numerate. Inventariare ogni unità matematica. Effettuare un passaggio costruttivo e uno di falsificazione: casi nulli, estremi, non primitivi, reti/successioni, segni e convenzioni. Le identificazioni richiedono mappe esplicite e verifica delle strutture effettivamente usate.

Confrontare direttamente le fonti disponibili; per formule in scansioni controllare le immagini, senza fidarsi ciecamente dell'OCR. Separare fonte consultata, localizzatore suggerito e fonte non disponibile. La presenza di un PDF non equivale alla sua lettura. Non attribuire alla fonte un errore introdotto nel libro.

## 7. Rapporto utilizzabile

Un solo rapporto per blocco, con:

- versione e perimetro esatti;
- verdetto sintetico e problemi prioritari;
- rilievi non duplicati: posizione, affermazione, motivo, evidenza e correzione proposta;
- inventario compatto di tutte le unità esaminate, incluse quelle senza rilievi;
- fonti effettivamente confrontate e controlli residui.

Categorie: errore matematico; prova incompleta; definizione/dipendenza mancante; deviazione dalla fonte; notazione; struttura; lingua. Distinguere severità e certezza. «Non verificato» non significa «falso»; «riparabile» non significa «già dimostrato». Un dettaglio elementare omesso non va equiparato a una lacuna sostanziale. Non pretendere la massima generalità della fonte se il caso ristretto è quello necessario al libro.

Non produrre una matrice, poi un elenco, poi un secondo rapporto che ripetano gli stessi rilievi. Le prove e i controesempi necessari si scrivono una volta e si richiamano per identificatore.

## 8. Persistenza e completamento

Mantenere uno stato per ogni blocco: NON ESAMINATO; IN CORSO; LETTURA INTERNA COMPLETA / FONTI PARZIALI; AUDIT COMPLETO CON RILIEVI; CORRETTO; RICONTROLLATO. Separare copertura della lettura, confronto bibliografico e risoluzione dei problemi.

**Regola di consegna: tutto il blocco assegnato, non un audit parziale.** Gli stati intermedi servono soltanto a conservare il lavoro e a comunicarne l'avanzamento; non sono una consegna finale. Completare lettura integrale, controllo matematico, confronto delle fonti, inventario delle definizioni e verifica dei riferimenti pertinenti prima di consegnare il rapporto. Non interrompere il lavoro per la sola lunghezza del testo, per esaurimento di un primo giro di lettura o perché sono già emersi alcuni errori.

Se manca davvero una fonte indispensabile, cercarla prima nei materiali disponibili e nelle risorse accessibili. Se non è recuperabile, indicare autore, titolo, edizione e capitoli/pagine o risultati necessari, precisando quale controllo è impedito e perché non basta quanto disponibile. Completare nel frattempo tutti i controlli indipendenti. Non dichiarare completo il confronto mancante e non sostituirlo con una ricostruzione attribuita alla fonte. La richiesta della fonte è un blocco documentato, non un audit parziale presentato come risultato conclusivo.

«Audit completo con rilievi» significa che il controllo concordato è stato svolto su tutto il blocco: può e deve elencare errori e correzioni ancora da fare. Non significa che il testo sia già corretto. La correzione e il ricontrollo successivo rimangono fasi distinte.

Non dichiarare auditato tutto il libro sulla base di campioni. Non dedurre la completezza dal numero di pagine o dalle ricerche automatiche. A ogni ripresa leggere questo protocollo e il rapporto del blocco, verificare la versione e riprendere dal primo controllo residuo.

Dopo correzioni autorizzate: rileggere i passaggi modificati e le dipendenze coinvolte, compilare fino a riferimenti stabili e controllare il log. Registrare quali rilievi sono risolti e quali restano aperti. Il completamento dell'audit non è una garanzia assoluta di assenza di errori.

## 9. Aggiornamento dei puntamenti e validità nel tempo

**Localizzatore PDF obbligatorio per ogni rilievo e ogni unità dell’inventario.** Indicare tipo e numero esatti stampati nel libro, per esempio «Lemma A.5.2 (Positive representation lemma)», e pagina della versione controllata. Per un passaggio non numerato indicare sezione, posizione rispetto al risultato numerato più vicino e poche parole identificative. Per rilievi su più passi elencare tutti i localizzatori pertinenti. Il lettore deve poter trovare il punto usando soltanto il PDF: righe TeX, etichette interne e codici del rapporto non bastano. Verificare i numeri nel PDF o negli ausiliari di una compilazione del medesimo sorgente, controllando la corrispondenza col PDF; non ricostruirli a memoria. Distinguere pagina stampata e indice del visualizzatore quando differiscono. Aggiornare questi riferimenti dopo rinumerazioni o variazioni d’impaginazione.

Ogni rapporto deve registrare commit completo del repository, blob Git del sorgente e stato delle modifiche locali. Per ogni rilievo usare un identificatore stabile (per esempio A-01), etichetta LaTeX quando presente, titolo del risultato o sezione e collegamento alle righe fissato al commit esaminato. Le righe da sole non sono un identificatore stabile. Non aggiungere etichette al TeX senza autorizzazione soltanto per aggiornare un audit.

A ogni aggiornamento confrontare integralmente il blocco con la versione auditata. Se il contenuto è identico, documentare tale identità e aggiornare i puntamenti senza dichiarare falsamente una nuova verifica bibliografica o un problema risolto. Se il contenuto cambia, riesaminare enunciati, prove e dipendenze coinvolti prima di trasferire i verdetti. Ricercare nuovamente tutti i richiami esterni alle etichette del blocco, compresi quelli a capitolo e sezioni, e controllarne il contesto.

Le aggiunte anteriori al blocco possono spostare tutte le righe senza cambiare la matematica. I commit automatici che aggiornano soltanto il PDF non invalidano di per sé il controllo del sorgente: confrontare i blob, non dedurre modifiche matematiche dal solo hash del commit. La versione di riferimento del rapporto resta quella effettivamente controllata, anche se la pubblicazione del rapporto crea un commit successivo.

## Stato del primo ciclo

L’Appendice A è stata corretta e ricontrollata nel commit
`27b3c0eb555719b994ad8fc5a105f01146cae75d`. Sono stati rimossi i due schemi
dimostrativi sulle misure, lasciando enunciati precisi e riferimenti a Folland;
sono stati corretti gli altri rilievi, comprese le prove di separazione e del
teorema spettrale e le definizioni mancanti. Il controllo include il raccordo
dell’Esercizio 2.4.1. Il PDF verificato ha 838 pagine e il log finale non contiene
errori, riferimenti indefiniti, overfull o underfull.

Su richiesta dell’autore, il rapporto dell’Appendice A è stato eliminato dopo
le correzioni; il presente protocollo resta valido per i prossimi blocchi.
La sua eliminazione non estende il controllo ad altre parti del libro e non
costituisce una certificazione assoluta di assenza di errori.

## Stato del ricontrollo delle appendici

L’Appendice A è stata nuovamente controllata integralmente. I tre rilievi
residui sono stati corretti nel commit
`86118ba45ca6e60b31d6768f8aee8f373c18f13a`: qualifica del riferimento a
Conway IV.2.1, riferimento a Munkres per la compattezza sequenziale metrica,
e formulazione della topologia debole-star senza il termine «predual» non
definito. Stato: **RICONTROLLATO**. La compilazione locale finale è pulita;
il libro ha 861 pagine. L’action GitHub è riuscita e ha aggiornato il PDF
nel commit `2009615`.

L’Appendice B è stata esaminata integralmente sul medesimo sorgente:
18 unità numerate, paragrafi non numerati, fonti e richiami esterni.
Stato: **AUDIT COMPLETO CON RILIEVI**. Il rapporto unico è
[AUDIT_APPENDICE_B.md](AUDIT_APPENDICE_B.md), con localizzatori PDF,
etichette e puntamenti fissati alla versione controllata. L’appendice non
è stata modificata: le correzioni proposte sono una fase successiva.
