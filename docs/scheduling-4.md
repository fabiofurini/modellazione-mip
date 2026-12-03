# Lavori in parallelo: il tempo di lavorazione come massimo

[:material-file-pdf-box: Dispensa (PDF)](pdf/dispensa-3-simbolici.pdf) · [:material-presentation: Slide (PDF)](pdf/slide-09-scheduling-1.pdf)

**Classe:** MILP · **Legami:** variabile di massimo · **Script:** `python/fam07_4_parallelo.py`<br>
**Difficoltà:** ★★★☆☆ · **Tempo:** 30–45 min
{ .scheda }

[![Apri in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fabiofurini/modellazione-mip/blob/main/notebooks/fam07_4_parallelo.ipynb)

!!! abstract "Problema 7.4"
    Un'azienda deve eseguire $n$ lavori con $k$ macchine. Per ogni lavoro $j$ e
    macchina $m$, $t_{jm} \in \mathbb{Q}_{>0}$ è il tempo di lavorazione. Ogni
    macchina $m$ può eseguire al più $p_m \in \mathbb{Z}_{\ge 1}$ lavori, in
    parallelo: tutti i lavori assegnati alla stessa macchina partono insieme.
    Minimizzare la somma dei tempi di lavorazione delle macchine, dove il tempo di
    una macchina è il tempo del lavoro più lungo fra quelli assegnati.

**Il problema a parole.** *Decidiamo* su quale macchina va ogni lavoro.
*L'obiettivo*: somma dei tempi di lavorazione delle macchine, ciascuno pari al
**massimo** dei tempi dei lavori assegnati. *I vincoli*: ogni lavoro a una
macchina; al più $p_m$ lavori sulla macchina $m$. Un massimo non è lineare, ma
si linearizza con una variabile continua e $n$ vincoli «$\ge$» per macchina.

## Modello

| Simbolo | Tipo | Significato |
|---|---|---|
| $n$ | $\in \mathbb{Z}_{\ge 1}$ | numero di lavori |
| $k$ | $\in \mathbb{Z}_{\ge 1}$ | numero di macchine |
| $t_{jm}$ | $\in \mathbb{Q}_{>0}$ | tempo del lavoro $j$ sulla macchina $m$ |
| $p_m$ | $\in \mathbb{Z}_{\ge 1}$ | numero massimo di lavori sulla macchina $m$ |

**Variabili.** $n\,k$ binarie $x_{jm}$ (lavoro $j$ sulla macchina $m$) e $k$
continue non negative $y_m$ = tempo di lavorazione della macchina $m$.

<!-- modello: 7.4 -->

$$
\begin{aligned}
\min ~~ \sum_{m=1}^{k} y_m & & \\
\text{soggetto a} \quad \sum_{m=1}^{k} x_{jm} &= 1, & \forall j \in \{1, 2, \dots, n\}, \\
\sum_{j=1}^{n} x_{jm} &\le p_m, & \forall m \in \{1, 2, \dots, k\}, \\
-t_{jm}\, x_{jm} + y_m &\ge 0, & \forall j \in \{1, 2, \dots, n\},\ \forall m \in \{1, 2, \dots, k\}, \\
x_{jm} &\in \{0, 1\}, & \forall j \in \{1, 2, \dots, n\},\ \forall m \in \{1, 2, \dots, k\}, \\
y_m &\ge 0, & \forall m \in \{1, 2, \dots, k\}.
\end{aligned}
$$

<!-- modello: fine -->

- l'obiettivo minimizza la somma dei tempi di lavorazione;
- i vincoli di **assegnamento** ($n$) e di **cardinalità** ($k$);
- i vincoli di **massimo** collegano assegnamenti e tempi: se il lavoro $j$ è
  sulla macchina $m$, il tempo della macchina è almeno $t_{jm}$ ($n\,k$ vincoli
  lineari);
- i vincoli di dominio definiscono le variabili.

!!! note "Legame fra le variabili: la variabile di massimo in tre passi"
    1. **Dal vincolo.** $x_{jm} = 1 \Rightarrow y_m \ge t_{jm}$ e, per
       contronominale, $y_m < t_{jm} \Rightarrow x_{jm} = 0$: il vincolo dà
       $y_m \ge t_{jm} x_{jm}$; se $x_{jm} = 1$, $y_m \ge t_{jm}$; se
       $y_m < t_{jm}$, $x_{jm}$ non può valere $1$. Valendo per ogni $j$:
       $y_m \ge \max_j t_{jm} x_{jm}$.
    2. **Dall'ottimo.** $\sum_j x_{jm} = 0 \Rightarrow y_m = 0$: non imposta dai
       vincoli (si riducono a $y_m \ge 0$), segue dall'obiettivo perché $y_m$ ha
       coefficiente $1 > 0$: abbassarla a $0$ resta ammissibile e riduce
       l'obiettivo.
    3. **Sintesi.** In ogni ottimo $y_m = \max_j t_{jm} x_{jm}$: se $y_m$
       superasse il massimo, porla uguale al massimo manterrebbe tutti i
       vincoli e ridurrebbe l'obiettivo.

## Il modello in gurobipy

```python
m = gp.Model("parallelo");  m.Params.OutputFlag = 0
x = m.addVars(n, k, vtype=GRB.BINARY, name="x")
y = m.addVars(k, name="y")                                   # continue, >= 0
m.setObjective(y.sum(), GRB.MINIMIZE)
m.addConstrs((x.sum(j, "*") == 1 for j in range(n)), name="assegna")
m.addConstrs((x.sum("*", mm) <= p[mm] for mm in range(k)), name="cardinalita")
m.addConstrs((-t[j][mm] * x[j, mm] + y[mm] >= 0
              for j in range(n) for mm in range(k)), name="massimo")
m.optimize()
```

## L'istanza

| $t_{jm}$ | $m=1$ | $m=2$ | $m=3$ |
|---|---:|---:|---:|
| $j=1$ | 6 | 5 | 3 |
| $j=2$ | 5 | 10 | 2 |
| $j=3$ | 20 | 13 | 10 |

| | $m=1$ | $m=2$ | $m=3$ |
|---|---:|---:|---:|
| $p_m$ | 1 | 2 | 2 |

Il modello scritto sui dati dell'istanza:

<!-- modello-esteso: fam07_4_primale -->

<div class="modello-esteso largo" markdown>

$$
\begin{array}{rrrrrrrrrrrrr c l}
\min &  &  &  &  &  &  &  &  &  & y_1 & +y_2 & +y_3 &  & \\
\text{soggetto a} & x_{1,1} & +x_{1,2} & +x_{1,3} &  &  &  &  &  &  &  &  &  & = & 1\\
 &  &  &  & x_{2,1} & +x_{2,2} & +x_{2,3} &  &  &  &  &  &  & = & 1\\
 &  &  &  &  &  &  & x_{3,1} & +x_{3,2} & +x_{3,3} &  &  &  & = & 1\\
 & x_{1,1} &  &  & +x_{2,1} &  &  & +x_{3,1} &  &  &  &  &  & \le & 1\\
 &  & x_{1,2} &  &  & +x_{2,2} &  &  & +x_{3,2} &  &  &  &  & \le & 2\\
 &  &  & x_{1,3} &  &  & +x_{2,3} &  &  & +x_{3,3} &  &  &  & \le & 2\\
 & -6x_{1,1} &  &  &  &  &  &  &  &  & +y_1 &  &  & \ge & 0\\
 &  & -5x_{1,2} &  &  &  &  &  &  &  &  & +y_2 &  & \ge & 0\\
 &  &  & -3x_{1,3} &  &  &  &  &  &  &  &  & +y_3 & \ge & 0\\
 &  &  &  & -5x_{2,1} &  &  &  &  &  & +y_1 &  &  & \ge & 0\\
 &  &  &  &  & -10x_{2,2} &  &  &  &  &  & +y_2 &  & \ge & 0\\
 &  &  &  &  &  & -2x_{2,3} &  &  &  &  &  & +y_3 & \ge & 0\\
 &  &  &  &  &  &  & -20x_{3,1} &  &  & +y_1 &  &  & \ge & 0\\
 &  &  &  &  &  &  &  & -13x_{3,2} &  &  & +y_2 &  & \ge & 0\\
 &  &  &  &  &  &  &  &  & -10x_{3,3} &  &  & +y_3 & \ge & 0\\
 & x_{1,1}, & x_{1,2}, & x_{1,3}, & x_{2,1}, & x_{2,2}, & x_{2,3}, & x_{3,1}, & x_{3,2}, & x_{3,3} &  &  &  & \in & \{0, 1\}\\
 &  &  &  &  &  &  &  &  &  & y_1, & y_2, & y_3 & \ge & 0
\end{array}
$$

</div>

<!-- modello-esteso: fine -->

## Euristica costruttiva: il bound primale

Next-fit sulle cardinalità: si riempie la macchina 1 fino a $p_1$ lavori, poi la
2, e così via.

- **Passo 1.** Lavoro 1 sulla macchina 1: $y[1] = 6$.
- **Passo 2.** La macchina 1 è piena ($p_1 = 1$): lavoro 2 sulla macchina 2,
  $y[2] = 10$.
- **Passo 3.** Lavoro 3 sulla macchina 2: $y[2] = \max(10, 13) = 13$.

$\bar y = (6, 13, 0)$, valore $19$: $z(\text{MILP}) \le 19$.

## Rilassamento LP e duale: il bound duale

Con $\mu_j$ libere (assegnamento), $\pi_m \le 0$ (cardinalità) e
$\lambda_{jm} \ge 0$ (massimo):

<!-- modello: 7.4-duale -->

$$
\begin{aligned}
\max ~~ \sum_{j=1}^{n} \mu_j + \sum_{m=1}^{k} p_m\, \pi_m & & \\
\text{soggetto a} \quad \mu_j + \pi_m - t_{jm}\, \lambda_{jm} &\le 0, & \forall j \in \{1, 2, \dots, n\},\ \forall m \in \{1, 2, \dots, k\}, \\
\sum_{j=1}^{n} \lambda_{jm} &\le 1, & \forall m \in \{1, 2, \dots, k\}, \\
\mu_j &\gtreqless 0, & \forall j \in \{1, 2, \dots, n\}, \\
\pi_m &\le 0, & \forall m \in \{1, 2, \dots, k\}, \\
\lambda_{jm} &\ge 0, & \forall j \in \{1, 2, \dots, n\},\ \forall m \in \{1, 2, \dots, k\}.
\end{aligned}
$$

<!-- modello: fine -->

Lo stesso duale, scritto sui dati dell'istanza:

<!-- modello-esteso: fam07_4_duale -->

<div class="modello-esteso largo" markdown>

$$
\begin{array}{rrrrrrrrrrrrrrrr c l}
\max & \mu_1 & +\mu_2 & +\mu_3 & +\pi_1 & +2\pi_2 & +2\pi_3 &  &  &  &  &  &  &  &  &  &  & \\
\text{soggetto a} & \mu_1 &  &  & +\pi_1 &  &  & -6\lambda_{1,1} &  &  &  &  &  &  &  &  & \le & 0\\
 & \mu_1 &  &  &  & +\pi_2 &  &  & -5\lambda_{1,2} &  &  &  &  &  &  &  & \le & 0\\
 & \mu_1 &  &  &  &  & +\pi_3 &  &  & -3\lambda_{1,3} &  &  &  &  &  &  & \le & 0\\
 &  & \mu_2 &  & +\pi_1 &  &  &  &  &  & -5\lambda_{2,1} &  &  &  &  &  & \le & 0\\
 &  & \mu_2 &  &  & +\pi_2 &  &  &  &  &  & -10\lambda_{2,2} &  &  &  &  & \le & 0\\
 &  & \mu_2 &  &  &  & +\pi_3 &  &  &  &  &  & -2\lambda_{2,3} &  &  &  & \le & 0\\
 &  &  & \mu_3 & +\pi_1 &  &  &  &  &  &  &  &  & -20\lambda_{3,1} &  &  & \le & 0\\
 &  &  & \mu_3 &  & +\pi_2 &  &  &  &  &  &  &  &  & -13\lambda_{3,2} &  & \le & 0\\
 &  &  & \mu_3 &  &  & +\pi_3 &  &  &  &  &  &  &  &  & -10\lambda_{3,3} & \le & 0\\
 &  &  &  &  &  &  & \lambda_{1,1} &  &  & +\lambda_{2,1} &  &  & +\lambda_{3,1} &  &  & \le & 1\\
 &  &  &  &  &  &  &  & \lambda_{1,2} &  &  & +\lambda_{2,2} &  &  & +\lambda_{3,2} &  & \le & 1\\
 &  &  &  &  &  &  &  &  & \lambda_{1,3} &  &  & +\lambda_{2,3} &  &  & +\lambda_{3,3} & \le & 1\\
 & \mu_1, & \mu_2, & \mu_3 &  &  &  &  &  &  &  &  &  &  &  &  & \gtreqless & 0\\
 &  &  &  & \pi_1, & \pi_2, & \pi_3 &  &  &  &  &  &  &  &  &  & \le & 0\\
 &  &  &  &  &  &  & \lambda_{1,1}, & \lambda_{1,2}, & \lambda_{1,3}, & \lambda_{2,1}, & \lambda_{2,2}, & \lambda_{2,3}, & \lambda_{3,1}, & \lambda_{3,2}, & \lambda_{3,3} & \ge & 0
\end{array}
$$

</div>

<!-- modello-esteso: fine -->

Il secondo vincolo è il costo ridotto di $y_m$: il coefficiente $1$
nell'obiettivo primale limita la somma dei $\lambda_{jm}$.

**Una soluzione duale a mano.** $\bar\lambda_{jm} = 1/3$, $\bar\pi_m = 0$,
$\bar\mu_j = \min_m t_{jm}/3$: $1, \tfrac{2}{3}, \tfrac{10}{3}$, valore $5$:
$5 \le z(\text{MILP}) \le 19$.

**Quello che dice il solver.** $z(\text{LP}) = 520/49 = 10{,}61$. Ottimo
intero $15$: il lavoro 1 sulla macchina 2, i lavori 2 e 3 sulla macchina 3,
$\tilde y = (0, 5, 10)$. La ripartizione uniforme dei $\lambda$ è la prima che
viene in mente, non la migliore.

| $UB$ | $LB$ (duale a mano) | $z(\text{LP})$ | $z(\text{MILP})$ | gap euristica |
|---:|---:|---:|---:|---:|
| 19 | 5 | $520/49$ | 15 | $26{,}7\%$ |

## Considerazioni aggiuntive

- Con $\bar t_m = \max_j t_{jm}$, i vincoli $\bar t_m \sum_j x_{jm} - y_m \ge 0$
  forzano $y_m = 0$ a macchina vuota: **non** sono validi (il modello ammette
  $y_m > 0$ a macchina vuota) ma **preservano l'ottimo**. La distinzione fra
  «valido» e «preserva l'ottimo» è la stessa fra i due passi del legame.

## Domande di modellazione aggiuntive

??? question "7.4.1 — Costo fisso se la macchina lavora"
    Accendere una macchina costa $g_m = 4$ euro, un minuto costa $1$ euro.
    Quale legame serve e qual è il big-M più piccolo?

## Una variante svolta: minimizzare il tempo della macchina più lenta

Le macchine lavorano tutte insieme e l'azienda vuole finire il prima possibile:
minimizzare il *massimo* dei tempi di lavorazione delle macchine
(il makespan), non la somma.

Un secondo livello di massimo: una variabile $w \ge 0$ con i vincoli

$$
w \ge y_m, \qquad \forall m \in \{1, 2, \dots, k\}
$$

($k$ vincoli lineari) e obiettivo $\min w$. Il pattern è lo stesso del
legame di massimo: i vincoli impongono $w \ge \max_m y_m$ e la minimizzazione
forza $w = \max_m y_m$ all'ottimo. Attenzione: ora le $y_m$ non hanno più
coefficiente positivo nell'obiettivo, quindi l'argomento «$y_m = $ massimo dei
$t_{jm} x_{jm}$ in ogni ottimo» cade — $y_m$ può gonfiarsi fino a $w$ senza
costo. Resta vero che *esiste* un ottimo in cui $y_m$ è il massimo:
basta abbassarla, i vincoli restano soddisfatti e $w$ non cresce. Sull'istanza
il makespan ottimo è $10$: il lavoro 3 richiede almeno $10$ minuti su
qualunque macchina, quindi nessuna soluzione scende sotto $10$; la soluzione
ottima lo mette sulla macchina 3 e sistema gli altri due senza superare $10$
(per esempio il lavoro 2 con lui sulla macchina 3 e il lavoro 1 sulla
macchina 1).

Minimizzare il *massimo* dei tempi invece della somma toglie il costo alle
$y_m$ e aggiunge una famiglia $\nu_m \ge 0$ per i vincoli $w \ge y_m$, con la
colonna di $w$ che impone $\sum_m \nu_m \le 1$. Conviene valutare un lavoro solo,
il più lungo: il $\nu$ che massimizza $\min_m t_{jm}\nu_m$ rende quel prodotto
costante, cioè $\nu_m$ proporzionale a $1/t_{jm}$, e il bound è la media armonica
dei tempi di quel lavoro. La ricetta risulta *ottima* per il rilassamento.

<!-- tabella-variante: fam07_4a_bound -->

|  | valore | che cos'è |
|---|---:|---|
| $\mathit{UB}$ | $13$ | soluzione euristica |
| $\mathit{LB}$ | $\frac{260}{59}$ | certificato duale costruito a mano |
| $z(\mathit{LP})$ | $\frac{260}{59}$ | rilassamento senza i bound |
| $z(\mathit{LP}^+)$ | $\frac{260}{59}$ | rilassamento con i bound |
| $z(\mathit{MILP})$ | $10$ | ottimo del MILP |

<!-- tabella-variante: fine -->

## Codice

Script completo: [`python/fam07_4_parallelo.py`](https://github.com/fabiofurini/modellazione-mip/blob/main/python/fam07_4_parallelo.py);
notebook: [`notebooks/fam07_4_parallelo.ipynb`](https://github.com/fabiofurini/modellazione-mip/blob/main/notebooks/fam07_4_parallelo.ipynb).

<!-- script-incorporato: inizio (rigenerato da python/incorpora_codice.py) -->

??? example "Mostra lo script completo — `python/fam07_4_parallelo.py` (200 righe)"

    ```python
    """Problema 7.4 -- Lavori in parallelo: il tempo di lavorazione come massimo.

    Il pattern della variabile di massimo, in tre passi: imposta dal vincolo (un
    lato), imposta dall'ottimo (l'altro lato), sintesi che caratterizza y_m come
    il massimo dei tempi dei lavori assegnati.
    """
    import gurobipy as gp
    import numpy as np
    import pandas as pd
    from gurobipy import GRB

    from euristiche import best_fit, first_fit, matrice, next_fit
    from mip import (ammissibile, dualita_forte, due_rilassamenti, frazione,
                     nuovo_modello, registra_bound, rilassamenti, risolvi,
                     stampa_soluzione, valuta)
    from stile import CICLO, ROSSO, intestazione, plt, salva_dati, salva_figura
    from esteso import salva_modello

    R = range

    # ---------- 1. MODELLO E ISTANZA ----------
    intestazione("4. Lavori in parallelo: y_m = massimo dei tempi dei lavori assegnati")
    t4 = [[6, 5, 3], [5, 10, 2], [20, 13, 10]]
    p4 = [1, 2, 2]
    salva_dati(pd.DataFrame([{"lavoro": j + 1, "macchina": m + 1, "t": t4[j][m]}
                             for j in R(3) for m in R(3)]), "fam07_4_lavori")
    salva_dati(pd.DataFrame({"macchina": R(1, 4), "p": p4}), "fam07_4_macchine")


    def modello_4(t, p):
        n, k = len(t), len(p)
        m = nuovo_modello("parallelo")
        x = m.addVars(n, k, vtype=GRB.BINARY, name="x")
        y = m.addVars(k, name="y")
        m.setObjective(y.sum(), GRB.MINIMIZE)
        m.addConstrs((x.sum(j, "*") == 1 for j in R(n)), name="assegna")
        m.addConstrs((x.sum("*", mm) <= p[mm] for mm in R(k)), name="cardinalita")
        m.addConstrs((-t[j][mm] * x[j, mm] + y[mm] >= 0 for j in R(n) for mm in R(k)), name="massimo")
        return m, x, y


    def duale_4(t, p):
        """max sum mu_j + sum p_m pi_m;  mu_j + pi_m - t_jm lam_jm <= 0;  sum_j lam_jm <= 1."""
        n, k = len(t), len(p)
        d = nuovo_modello("duale_parallelo")
        mu = d.addVars(n, lb=-GRB.INFINITY, name="mu")
        pi = d.addVars(k, lb=-GRB.INFINITY, ub=0.0, name="pi")
        lam = d.addVars(n, k, name="lam")
        d.setObjective(mu.sum() + gp.quicksum(p[mm] * pi[mm] for mm in R(k)), GRB.MAXIMIZE)
        d.addConstrs((mu[j] + pi[mm] - t[j][mm] * lam[j, mm] <= 0 for j in R(n) for mm in R(k)), name="rc_x")
        d.addConstrs((lam.sum("*", mm) <= 1 for mm in R(k)), name="rc_y")
        return d


    def euristica_4(t, p):
        """Next-fit sul numero di lavori: si riempie una macchina fino a p_m lavori, poi la successiva."""
        n, k = len(t), len(p)
        x, y, cm, cnt, passi = {}, [0.0] * k, 0, 0, []
        for j in R(n):
            if cnt == p[cm]:
                if cm == k - 1:
                    return None
                cm, cnt = cm + 1, 0
            x[(j, cm)] = 1
            cnt += 1
            y[cm] = max(y[cm], t[j][cm])
            passi.append(f"Lavoro {j + 1} sulla macchina {cm + 1} (lavori assegnati {cnt} <= p = {p[cm]}): "
                         f"y[{cm + 1}] = max(y[{cm + 1}], t[{j + 1}][{cm + 1}] = {t[j][cm]}) = {y[cm]:g}.")
        return x, y, passi


    m4, x4, y4 = modello_4(t4, p4)
    salva_modello(m4, "fam07_4_primale")

    # ---------- 2. IL RILASSAMENTO LP ----------
    zlp4, zlp4r, _ = rilassamenti(m4)

    # ---------- 3. IL DUALE DEL RILASSAMENTO (LOWER BOUND) ----------
    d4 = duale_4(t4, p4)
    salva_modello(d4, "fam07_4_duale")
    mano = {f"lam[{j},{mm}]": 1 / 3 for j in R(3) for mm in R(3)}
    mano.update({f"mu[{j}]": min(t4[j][mm] / 3 for mm in R(3)) for j in R(3)})
    lb4, viol = valuta(d4, mano)
    assert viol <= 1e-9
    print("Soluzione duale a mano: lam_jm = 1/3, pi = 0, mu_j = min_m t_jm/3 = "
          + ", ".join(frazione(mano[f"mu[{j}]"]) for j in R(3)) + f"  ->  lb = {frazione(lb4)}")
    dualita_forte(d4, zlp4)

    # ---------- 4. EURISTICA COSTRUTTIVA (UPPER BOUND) ----------
    xe, ye, passi = euristica_4(t4, p4)
    print("Euristica next-fit sulle cardinalità:")
    for i, s in enumerate(passi, 1):
        print(f"  Passo {i}. {s}")
    ub4 = sum(ye)
    print(f"  ub = {frazione(ub4)}")

    # ---------- 5. SOLUZIONE OTTIMA DEL MILP ----------
    z4 = risolvi(m4)
    print("Soluzione ottima del MILP:")
    stampa_soluzione(m4, solo_non_nulle=True)
    riga = registra_bound("4 parallelo", ub4, lb4, zlp4, zlp4r, z4)
    salva_dati(pd.DataFrame([riga]), "fam07_4_bound")

    # ---------- 6. DOMANDE DI MODELLAZIONE AGGIUNTIVE ----------


    varianti = {}


    def variante(nome, m):
        z = risolvi(m)
        print(f"  {nome:70s} z = {frazione(z)}")
        return z

    # 4a: minimizzare il makespan (massimo dei tempi delle macchine)
    m, x, y = modello_4(t4, p4)
    w = m.addVar(name="w")
    m.addConstrs((w >= y[mm] for mm in R(3)), name="makespan")
    m.setObjective(w, GRB.MINIMIZE)
    varianti["4a"] = variante("4a. Minimizzare il massimo dei tempi (min-max: w >= y_m)", m)
    # 4b: costo fisso se una macchina lavora (y_m > 0 => v_m = 1, big-M = max_j t_jm)
    g4 = [4, 4, 4]
    m, x, y = modello_4(t4, p4)
    vv = m.addVars(3, vtype=GRB.BINARY, name="v")
    m.addConstrs((y[mm] <= max(t4[j][mm] for j in R(3)) * vv[mm] for mm in R(3)), name="attiva")
    m.setObjective(y.sum() + gp.quicksum(g4[mm] * vv[mm] for mm in R(3)), GRB.MINIMIZE)
    varianti["4b"] = variante("4b. Costo fisso 4 se la macchina lavora (y_m <= M_m v_m)", m)
    salva_dati(pd.DataFrame({"variante": list(varianti), "z": list(varianti.values())}), "fam07_4_varianti")

    # ---------- 7. IL SANDWICH SULLA VARIANTE 4a ----------
    intestazione("4a. Il sandwich sulla variante: minimizzare il massimo dei tempi")


    def modello_4a(t, p):
        mm_, xx, yy = modello_4(t, p)
        ww = mm_.addVar(name="w")
        mm_.addConstrs((ww - yy[mz] >= 0 for mz in R(len(p))), name="minmax")
        mm_.setObjective(ww, GRB.MINIMIZE)
        return mm_, xx, yy, ww


    def duale_4a(t, p):
        """Rispetto al duale di 7.4 cambiano due cose: y_m non ha piu' costo, e
        arriva nu_m >= 0 per il vincolo w - y_m >= 0. Le colonne diventano
        x_jm: mu_j + pi_m - t_jm lam_jm <= 0;  y_m: sum_j lam_jm - nu_m <= 0;
        w: sum_m nu_m <= 1."""
        nn, kk = len(t), len(p)
        d = nuovo_modello("duale_parallelo_4a")
        mu = d.addVars(nn, lb=-GRB.INFINITY, name="mu")
        pi = d.addVars(kk, lb=-GRB.INFINITY, ub=0.0, name="pi")
        lam = d.addVars(nn, kk, name="lam")
        nu = d.addVars(kk, name="nu")
        d.setObjective(mu.sum() + gp.quicksum(p[mz] * pi[mz] for mz in R(kk)), GRB.MAXIMIZE)
        d.addConstrs((mu[j] + pi[mz] - t[j][mz] * lam[j, mz] <= 0
                      for j in R(nn) for mz in R(kk)), name="rc_x")
        d.addConstrs((lam.sum("*", mz) - nu[mz] <= 0 for mz in R(kk)), name="rc_y")
        d.addConstr(nu.sum() <= 1, name="rc_w")
        return d


    m4a, x4a, y4a, w4a = modello_4a(t4, p4)
    salva_modello(m4a, "fam07_4a_primale")

    # -- euristica ammissibile: la stessa assegnazione, letta col nuovo obiettivo --
    print("Euristica costruttiva: l'assegnazione del problema base e' ammissibile anche qui;")
    print("cambia solo come la si valuta, perche' adesso conta il massimo e non la somma.")
    assegnazione = sorted(xe)
    carichi = [max([t4[j][mz] for (j, q) in assegnazione if q == mz] + [0]) for mz in R(3)]
    ub4a = max(carichi)
    sol_4a = ({f"x[{j},{mz}]": 1 for (j, mz) in assegnazione}
              | {f"y[{mz}]": carichi[mz] for mz in R(3)} | {"w": ub4a})
    assert ammissibile(m4a, sol_4a), "la soluzione euristica della variante deve essere ammissibile"
    print(f"  tempi per macchina {carichi}  ->  ub = {frazione(ub4a)}")

    # -- certificato duale: tutto il peso sul lavoro piu' lungo --
    d4a = duale_4a(t4, p4)
    salva_modello(d4a, "fam07_4a_duale")
    # con un solo lavoro valutato, lam_jm = nu_m e mu_j <= min_m t_jm nu_m: il nu che
    # massimizza quel minimo rende t_jm nu_m costante, cioe' nu_m proporzionale a 1/t_jm
    lungo = max(R(3), key=lambda j: min(t4[j]))
    somma_inversi = sum(1 / t4[lungo][mz] for mz in R(3))
    nu_b = {mz: (1 / t4[lungo][mz]) / somma_inversi for mz in R(3)}
    mano_4a = {f"nu[{mz}]": nu_b[mz] for mz in R(3)}
    mano_4a.update({f"lam[{lungo},{mz}]": nu_b[mz] for mz in R(3)})
    mano_4a[f"mu[{lungo}]"] = 1 / somma_inversi
    lb4a, viol_4a = valuta(d4a, mano_4a)
    assert viol_4a <= 1e-9, viol_4a
    print(f"Soluzione duale a mano: si valuta il solo lavoro {lungo + 1}, il piu' lungo su ogni")
    print("  macchina. Con lam_jm = nu_m il vincolo della colonna di w da' sum_m nu_m <= 1, e")
    print("  il nu che massimizza min_m t_jm nu_m rende quel prodotto costante: nu_m e'")
    print("  proporzionale a 1/t_jm. Il bound e' la media armonica dei tempi di quel lavoro,")
    print(f"  1 / sum_m (1/t_jm) = {frazione(lb4a)}.")
    zlp4a, zlp4ar, _ = due_rilassamenti(m4a, d4a)
    z4a = risolvi(m4a)
    riga_4a = registra_bound("4a min-max dei tempi", ub4a, lb4a, zlp4a, zlp4ar, z4a)
    salva_dati(pd.DataFrame([riga_4a]), "fam07_4a_bound")
    assert lb4a <= zlp4a <= z4a <= ub4a + 1e-9


    print("Fine.")
    ```

<!-- script-incorporato: fine -->
