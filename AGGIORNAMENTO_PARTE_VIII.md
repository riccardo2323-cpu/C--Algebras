# Aggiornamento della Parte VIII

Data: 19 dicembre 2026.

## Esito della revisione del Capitolo 80

La precedente versione di **Finite Heisenberg Modules and Modular
Convergence** non dimostrava il teorema conclusivo. I problemi non erano
soltanto refusi:

1. introduceva Laplaciani e filtri del calore non definiti dalla `D`-norma a
   massimo;
2. sottraeva mappe con codomini differenti;
3. trattava una concatenazione di ponti come un singolo ponte;
4. non controllava il bridge seminorm dei prodotti interni;
5. soprattutto, confrontava le differenze finite di Grassmann con la
   connessione canonica senza il termine di ordine zero del frame.

Il blocco invalido è stato rimosso e il capitolo è stato riscritto come
**Connection Coordinates and the Finite Modular Problem**.

## Risultati ora dimostrati

Per un frame di Parseval liscio `g_1,...,g_r`, con proiezione
`p=(<g_i,g_k>)`, il capitolo prova

```text
T nabla_j T^{-1} = p delta_j + omega_j,
omega_j = -p(<nabla_j g_i,g_k>)p.
```

Prova inoltre che, su ogni finestra Fourier fissa, le differenze finite
compresse convergono alla sola connessione di Grassmann `p delta_j`. Questo
spiega esattamente perché il vecchio argomento non poteva concludere.

È stata definita la connessione discreta corretta

```text
nabla_{n,j}^{corr} xi
 = e_n Delta_{n,j} xi + omega_{n,j} alpha_{n,j}(xi),
```

insieme alla sua regola di Leibniz intrecciata e alla `D`-norma direzionale
compatibile con quella continua.

## Stato scientifico corretto

La convergenza modulare finito-irrazionale non è ancora un teorema del libro.
Per ottenerla restano da dimostrare:

1. l'esistenza di potenziali finiti nei corner corretti con controllo
   uniforme;
2. l'approssimazione uniforme delle palle per le `D`-norme corrette;
3. un vero modular trek per eliminare i blocchi centrali.

Il capitolo contiene una proposizione di riduzione: questi tre controlli
implicano la convergenza modulare qualitativa mediante il criterio degli
anchor già provato nel Capitolo 75.

## Verifiche

La sorgente deve essere compilata fino alla stabilizzazione dei riferimenti.
Le pagine del nuovo Capitolo 80 devono poi essere controllate visivamente.
La questione è indipendente dal problema quantitativo `4/5` della Parte VII.
