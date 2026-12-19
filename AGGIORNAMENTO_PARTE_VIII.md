# Aggiornamento della Parte VIII

Data: 19 dicembre 2026.

## Stato raggiunto

È stato aggiunto il Capitolo 80, **Finite Heisenberg Modules and Modular
Convergence**, dopo il Capitolo 79 e prima dell'appendice.

Il capitolo contiene:

1. la decomposizione centrale della rappresentazione ciclica finita;
2. la media centrale verso la copia diagonale di `M_q(C)`;
3. il controllo `O(q^{-1})` della perdita dovuta ai blocchi centrali;
4. la composizione con il ponte fuzzy già costruito per
   `M_q(C) -> A_theta`;
5. la troncatura di Jackson delle palle finite per la `D`-norma;
6. la compattezza uniforme delle graph-balls;
7. la costruzione degli anchor e co-anchor;
8. la conclusione

   ```text
   Lambda^mod(Omega_{p_n,q_n}^{fin}, Omega_theta^{m,nu}) -> 0.
   ```

Il teorema è qualitativo. Non usa e non dichiara il tasso `4/5`, che resta
un problema separato della Parte VII.

## Dipendenze esplicite

Il Capitolo 80 usa soltanto:

- il ponte fuzzy `thm:ExplicitFuzzyBridge`;
- la continuità su finestre Fourier finite `thm:FiniteWindowContinuity`;
- il bound pesato sulle proiezioni finite del Capitolo 79;
- la convergenza `S_0^{(1)}` dei generatori del Capitolo 79;
- la definizione della modular propinquity e dei suoi bridge.

Le dipendenze sono richiamate nel testo e non lasciate implicite.

## Controlli ancora da eseguire

- compilazione LaTeX completa nell'ambiente TeX del repository;
- controllo visuale delle pagine aggiunte;
- verifica finale delle identificazioni dei blocchi centrali con le convenzioni
  clock--shift usate nei Capitoli 76--79;
- controllo bibliografico delle fonti già citate nei capitoli precedenti.

L'ambiente di lavoro corrente non dispone del formato `pdflatex.fmt`, quindi
la compilazione locale non è stata eseguita qui.

## Status scientifico

La Parte VIII non deve essere presentata come una dimostrazione di un tasso
quantitativo ottimale. Il risultato conclusivo è la convergenza modulare
qualitativa dei moduli finiti verso il modulo irrazionale, sotto le
identificazioni e le seminorme costruite nei Capitoli 76--80.
