# Aggiornamento della Parte VIII

Data: 5 ottobre 2026.

## Esito della revisione del Capitolo 80

La prima versione del capitolo conclusivo non dimostrava la convergenza
modulare: usava filtri non definiti, confrontava mappe con codomini diversi,
trattava una concatenazione come un solo ponte e, soprattutto, dimenticava il
termine di ordine zero della connessione canonica in coordinate di frame.
Quel blocco e stato sostituito integralmente.

Il capitolo si intitola ora **Connection Coordinates and Finite Modular
Convergence** e chiude la Parte VIII.

## Struttura della dimostrazione

Per un frame di Parseval liscio `g_1,...,g_r`, con proiezione
`p=(<g_i,g_k>)`, si prova anzitutto

```text
T nabla_j T^{-1} = p delta_j + omega_j,
omega_j = -p(<nabla_j g_i,g_k>)p.
```

Le differenze finite di Grassmann convergono soltanto a `p delta_j`; per
ottenere la connessione canonica vengono quindi introdotti i potenziali
espliciti

```text
omega_{n,j}^{+-} = e_n P_n(omega_j) alpha_{n,j}^{+-}(e_n)
```

e la connessione corretta

```text
nabla_{n,j}^{+-,corr} xi
 = e_n Delta_{n,j}^{+-} xi
   + omega_{n,j}^{+-} alpha_{n,j}^{+-}(xi).
```

La prova procede poi in quattro passaggi.

1. Le stime pesate del Capitolo 79 danno controllo uniforme dei potenziali,
   delle proiezioni e delle loro differenze.
2. Le connessioni corrette soddisfano stime modulo e prodotto interno con
   costanti `(G_0,H_0)` indipendenti dalla dimensione.
3. La convoluzione con polinomi di Fejer, seguita dalla proiezione `e_n`,
   approssima uniformemente l'intera palla della `D`-norma corretta. La prova
   include il calcolo completo del commutatore tra smoothing e connessione e
   usa le cancellazioni derivanti da `Delta(e_n^2)=Delta(e_n)`.
4. Il teorema generale sui fuzzy tori confronta direttamente l'intera algebra
   finita `B_n` con `A_theta`; non si passa a una singola fibra matriciale.
   Le palle troncate ai due estremi sono parametrizzate dallo stesso insieme
   compatto di coefficienti Fourier. Una rete finita in tale insieme produce
   ancore e co-ancore comuni; le stime pesate controllano i prodotti interni e
   fanno tendere a zero il modular reach.

Ne segue il teorema qualitativo

```text
Lambda^mod((E_n,D_n^corr,B_n,L_n^E), Omega_theta^{m,nu}) -> 0.
```

## Precisazioni scientifiche

Il teorema riguarda le connessioni finite **corrette**. Non afferma che le
connessioni nude di Grassmann del Capitolo 78 convergano alla connessione
canonica: il loro limite e `p delta_j`, mentre il limite richiesto e
`p delta_j + omega_j`.

La geometria di base usa inoltre la Lip-norma euclidea dell'azione finita.
La seminorma coordinata a differenze resta uno strumento ausiliario ed e
uniformemente equivalente, ma avrebbe come limite la norma cotangente a
massimo anziche quella euclidea.

La conclusione della Parte VIII e qualitativa. Non interviene sul problema
quantitativo indipendente degli esponenti `4/5` e `2/3` della Parte VII.

## Verifiche

La sorgente e stata compilata fino alla stabilizzazione dei riferimenti. Non
rimangono citazioni o riferimenti indefiniti, ne box `Overfull` o `Underfull`.
Le pagine del Capitolo 80 sono state renderizzate e controllate visivamente.
