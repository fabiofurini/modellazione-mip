# Macchine con costo fisso di utilizzo

[:material-file-pdf-box: Dispensa (PDF)](pdf/dispensa-3-simbolici.pdf) · [:material-presentation: Slide (PDF)](pdf/slide-09-scheduling-1.pdf)

**Classe:** BIP · **Legami:** attivazione (aggregata) · **Script:** `python/fam07_2_costofisso.py`<br>
**Difficoltà:** ★★☆☆☆ · **Tempo:** 30–45 min
{ .scheda }

[![Apri in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fabiofurini/modellazione-mip/blob/main/notebooks/fam07_2_costofisso.ipynb)

!!! abstract "Problema 7.2"
    Un'azienda deve eseguire $n \in \mathbb{Z}_{\ge 1}$ lavori e dispone di
    $k \in \mathbb{Z}_{\ge 1}$ macchine. Per ogni lavoro $j \in \{1, 2, \dots, n\}$ e
    ogni macchina $m \in \{1, 2, \dots, k\}$, il valore $t_{jm} \in \mathbb{Q}_{>0}$ è il
    tempo di lavorazione in minuti. Per ogni macchina $m$, il valore
    $a_m \in \mathbb{Q}_{>0}$ è la disponibilità in minuti e il valore
    $c_m \in \mathbb{Q}_{>0}$ è il costo in euro se la macchina viene usata. Ogni
    macchina esegue un lavoro alla volta. L'azienda vuole assegnare tutti i lavori
    minimizzando il costo delle macchine usate.

**Il problema a parole.** *Decidiamo* quali macchine accendere e su quale
macchina eseguire ciascun lavoro. *L'obiettivo*: costo delle macchine accese.
*I vincoli*: ogni lavoro su esattamente una macchina; una macchina spenta non
esegue lavori; una macchina accesa non supera la sua disponibilità. Rispetto al
[problema 7.1](scheduling-1.md) il costo non sta più sugli assegnamenti ma sulle
macchine: servono variabili di **attivazione**.

## Modello

**Dati (input del modello).**

| Simbolo | Tipo | Significato |
|---|---|---|
| $n$ | $\in \mathbb{Z}_{\ge 1}$ | numero di lavori, $j \in \{1, 2, \dots, n\}$ |
| $k$ | $\in \mathbb{Z}_{\ge 1}$ | numero di macchine, $m \in \{1, 2, \dots, k\}$ |
| $t_{jm}$ | $\in \mathbb{Q}_{>0}$ | tempo di lavorazione del lavoro $j$ sulla macchina $m$ |
| $a_m$ | $\in \mathbb{Q}_{>0}$ | disponibilità della macchina $m$ |
| $c_m$ | $\in \mathbb{Q}_{>0}$ | costo fisso se la macchina $m$ è usata |

**Variabili decisionali.** Introduciamo le seguenti $n\,k + k$ variabili binarie:

$$
\begin{cases}
x_{jm} = 1 \text{ se il lavoro } j \text{ è eseguito dalla macchina } m,\ 0 \text{ altrimenti},\\
y_m = 1 \text{ se la macchina } m \text{ è usata},\ 0 \text{ altrimenti},
\end{cases}
\qquad \forall j \in \{1, 2, \dots, n\},\ \forall m \in \{1, 2, \dots, k\}.
$$

<!-- modello: 7.2 -->

$$
\begin{aligned}
\min ~~ \sum_{m=1}^{k} c_m\, y_m & & \\
\text{soggetto a} \quad \sum_{m=1}^{k} x_{jm} &= 1, & \forall j \in \{1, 2, \dots, n\}, \\
-\sum_{j=1}^{n} t_{jm}\, x_{jm} + a_m\, y_m &\ge 0, & \forall m \in \{1, 2, \dots, k\}, \\
x_{jm} &\in \{0, 1\}, & \forall j \in \{1, 2, \dots, n\},\ \forall m \in \{1, 2, \dots, k\}, \\
y_m &\in \{0, 1\}, & \forall m \in \{1, 2, \dots, k\}.
\end{aligned}
$$

<!-- modello: fine -->

Descrizione della funzione obiettivo e dei vincoli:

- la funzione obiettivo lineare minimizza il costo totale delle macchine usate;
- i vincoli di **assegnamento** assicurano che ogni lavoro sia assegnato a
  esattamente una macchina ($n$ vincoli lineari);
- i vincoli di **link** collegano le variabili di assegnamento con le variabili
  di utilizzo e impongono le restrizioni di capacità: se almeno un lavoro è
  assegnato a una macchina allora la macchina è usata, a una macchina non usata
  non è assegnato alcun lavoro e, se la macchina è usata, il tempo complessivo
  dei lavori non supera la disponibilità ($k$ vincoli lineari);
- i vincoli di dominio definiscono le variabili del modello.

!!! note "Legame fra le variabili"
    **Imposta dal vincolo.** Per ogni macchina $m$, se il tempo complessivo dei
    lavori assegnati è positivo, la macchina deve essere usata:

    $$\sum_{j=1}^{n} t_{jm} x_{jm} > 0 ~\Longrightarrow~ y_m = 1,
    \qquad\text{contronominale:}\qquad y_m = 0 ~\Longrightarrow~ \sum_{j=1}^{n} t_{jm} x_{jm} = 0.$$

    Il vincolo di link dà $\sum_j t_{jm} x_{jm} \le a_m y_m$: se il membro
    sinistro è positivo allora $a_m y_m > 0$, quindi $y_m > 0$ e, essendo binaria,
    $y_m = 1$. Viceversa, se $y_m = 0$ allora $\sum_j t_{jm} x_{jm} \le 0$ e, con
    $t_{jm} > 0$ e $x_{jm} \ge 0$, tutte le $x_{jm}$ sono nulle.

    **Imposta dall'ottimo.** Viceversa, se il tempo complessivo è nullo la
    macchina non è usata: $\sum_j t_{jm} x_{jm} = 0 \Longrightarrow y_m = 0$
    (contronominale: $y_m = 1 \Longrightarrow$ almeno un lavoro assegnato). *Non*
    è imposta dai vincoli ($y_m = 1$ senza lavori è ammissibile), ma segue
    dall'obiettivo in ogni ottimo: poiché $c_m > 0$, se $y_m = 1$ senza lavori,
    porre $y_m = 0$ mantiene i vincoli ($0 \ge 0$) e riduce il costo di $c_m$.

## Il modello in gurobipy

```python
m = gp.Model("costo_fisso");  m.Params.OutputFlag = 0
x = m.addVars(n, k, vtype=GRB.BINARY, name="x")
y = m.addVars(k, vtype=GRB.BINARY, name="y")
m.setObjective(gp.quicksum(c[mm] * y[mm] for mm in range(k)), GRB.MINIMIZE)
m.addConstrs((x.sum(j, "*") == 1 for j in range(n)), name="assegna")
m.addConstrs((-gp.quicksum(t[j][mm] * x[j, mm] for j in range(n))
              + a[mm] * y[mm] >= 0 for mm in range(k)), name="link")
m.optimize()
```

## L'istanza

$n = 3$ lavori, $k = 3$ macchine:

| $t_{jm}$ | $m=1$ | $m=2$ | $m=3$ |
|---|---:|---:|---:|
| $j=1$ | 6 | 5 | 3 |
| $j=2$ | 5 | 10 | 2 |
| $j=3$ | 20 | 13 | 10 |

| | $m=1$ | $m=2$ | $m=3$ |
|---|---:|---:|---:|
| $c_m$ | 8 | 7 | 5 |
| $a_m$ | 25 | 20 | 12 |

Il modello per l'istanza: obiettivo $\min\ 8y_1 + 7y_2 + 5y_3$; tre vincoli di
assegnamento; i tre vincoli di link
$-6x_{1,1} - 5x_{2,1} - 20x_{3,1} + 25y_1 \ge 0$,
$-5x_{1,2} - 10x_{2,2} - 13x_{3,2} + 20y_2 \ge 0$,
$-3x_{1,3} - 2x_{2,3} - 10x_{3,3} + 12y_3 \ge 0$.

Il modello scritto sui dati dell'istanza:

<!-- modello-esteso: fam07_2_primale -->

<div class="modello-esteso largo" markdown>

$$
\begin{array}{rrrrrrrrrrrrr c l}
\min &  &  &  &  &  &  &  &  &  & 8y_1 & +7y_2 & +5y_3 &  & \\
\text{soggetto a} & x_{1,1} & +x_{1,2} & +x_{1,3} &  &  &  &  &  &  &  &  &  & = & 1\\
 &  &  &  & x_{2,1} & +x_{2,2} & +x_{2,3} &  &  &  &  &  &  & = & 1\\
 &  &  &  &  &  &  & x_{3,1} & +x_{3,2} & +x_{3,3} &  &  &  & = & 1\\
 & -6x_{1,1} &  &  & -5x_{2,1} &  &  & -20x_{3,1} &  &  & +25y_1 &  &  & \ge & 0\\
 &  & -5x_{1,2} &  &  & -10x_{2,2} &  &  & -13x_{3,2} &  &  & +20y_2 &  & \ge & 0\\
 &  &  & -3x_{1,3} &  &  & -2x_{2,3} &  &  & -10x_{3,3} &  &  & +12y_3 & \ge & 0\\
 & x_{1,1}, & x_{1,2}, & x_{1,3}, & x_{2,1}, & x_{2,2}, & x_{2,3}, & x_{3,1}, & x_{3,2}, & x_{3,3} &  &  &  & \in & \{0, 1\}\\
 &  &  &  &  &  &  &  &  &  & y_1, & y_2, & y_3 & \in & \{0, 1\}
\end{array}
$$

</div>

<!-- modello-esteso: fine -->

## Euristica costruttiva: il bound primale

Il criterio del best-fit diventa il **tempo minimo** (non ci sono costi di
assegnamento: conviene consumare poca disponibilità).

- **Passo 1.** Lavoro 1: $ra = (25, 20, 12)$; tempi $6, 5, 3$: minimo sulla
  macchina 3, $x[1][3] = 1$, $ra[3] = 9$.
- **Passo 2.** Lavoro 2: tempi $5, 10, 2$: minimo sulla macchina 3,
  $x[2][3] = 1$, $ra[3] = 7$.
- **Passo 3.** Lavoro 3: la macchina 3 non basta ($10 > 7$); fra $20$ e $13$ il
  minimo è la macchina 2, $x[3][2] = 1$, $ra[2] = 7$.

Macchine usate 2 e 3: $\bar y = (0, 1, 1)$, valore $12$, quindi
$z(\text{MILP}) \le 12$. Next-fit, first-fit e le varianti «prima le
macchine già aperte» usano le macchine 1 e 2 (valore $15$).

## Rilassamento LP e duale: il bound duale

Con $\mu_j$ libere (assegnamento) e $\pi_m \ge 0$ (link, verso $\ge$ in un
minimo):

<!-- modello: 7.2-duale -->

$$
\begin{aligned}
\max ~~ \sum_{j=1}^{n} \mu_j & & \\
\text{soggetto a} \quad \mu_j - t_{jm}\, \pi_m &\le 0, & \forall j \in \{1, 2, \dots, n\},\ \forall m \in \{1, 2, \dots, k\}, \\
a_m\, \pi_m &\le c_m, & \forall m \in \{1, 2, \dots, k\}, \\
\mu_j &\gtreqless 0, & \forall j \in \{1, 2, \dots, n\}, \\
\pi_m &\ge 0, & \forall m \in \{1, 2, \dots, k\}.
\end{aligned}
$$

<!-- modello: fine -->

Lo stesso duale, scritto sui dati dell'istanza:

<!-- modello-esteso: fam07_2_duale -->

<div class="modello-esteso" markdown>

$$
\begin{array}{rrrrrrr c l}
\max & \mu_1 & +\mu_2 & +\mu_3 &  &  &  &  & \\
\text{soggetto a} & \mu_1 &  &  & -6\pi_1 &  &  & \le & 0\\
 & \mu_1 &  &  &  & -5\pi_2 &  & \le & 0\\
 & \mu_1 &  &  &  &  & -3\pi_3 & \le & 0\\
 &  & \mu_2 &  & -5\pi_1 &  &  & \le & 0\\
 &  & \mu_2 &  &  & -10\pi_2 &  & \le & 0\\
 &  & \mu_2 &  &  &  & -2\pi_3 & \le & 0\\
 &  &  & \mu_3 & -20\pi_1 &  &  & \le & 0\\
 &  &  & \mu_3 &  & -13\pi_2 &  & \le & 0\\
 &  &  & \mu_3 &  &  & -10\pi_3 & \le & 0\\
 &  &  &  & 25\pi_1 &  &  & \le & 8\\
 &  &  &  &  & 20\pi_2 &  & \le & 7\\
 &  &  &  &  &  & 12\pi_3 & \le & 5\\
 & \mu_1, & \mu_2, & \mu_3 &  &  &  & \gtreqless & 0\\
 &  &  &  & \pi_1, & \pi_2, & \pi_3 & \ge & 0
\end{array}
$$

</div>

<!-- modello-esteso: fine -->

**Una soluzione duale a mano.** $\bar\pi_m = c_m / a_m$ (il costo per minuto di
ogni macchina): $\tfrac{8}{25}, \tfrac{7}{20}, \tfrac{5}{12}$; poi
$\bar\mu_j = \min_m t_{jm}\bar\pi_m$:
$\bar\mu_1 = \min\{\tfrac{48}{25}, \tfrac{7}{4}, \tfrac{5}{4}\} = \tfrac{5}{4}$,
$\bar\mu_2 = \min\{\tfrac{8}{5}, \tfrac{7}{2}, \tfrac{5}{6}\} = \tfrac{5}{6}$,
$\bar\mu_3 = \min\{\tfrac{32}{5}, \tfrac{91}{20}, \tfrac{25}{6}\} = \tfrac{25}{6}$.
Valore $\tfrac{25}{4}$:

$$\tfrac{25}{4} ~\le~ z(\text{MILP}) ~\le~ 12.$$

Un bound debole: il costo fisso si paga per intero appena la macchina si usa,
ma il rilassamento lo spalma sui minuti.

**Quello che dice il solver.** $z(\text{LP}) = 25/4$: la soluzione a mano è
ottima per il duale. Con $y_m \le 1$ e $x_{jm} \le 1$ il rilassamento con i bound
vale $z(\text{LP}^+) = 1273/200 = 6{,}365$; con i link disaggregati
$x_{jm} \le y_m$ sale a $440/67 = 6{,}567$. Ottimo intero $12$: macchine 2 e 3
accese, $\tilde x_{1,2} = \tilde x_{2,3} = \tilde x_{3,3} = 1$.

| $UB$ | $LB$ (duale a mano) | $z(\text{LP})$ | $z(\text{LP}^+)$ | $z(\text{MILP})$ | gap euristica |
|---:|---:|---:|---:|---:|---:|
| 12 | $25/4$ | $25/4$ | $1273/200$ | 12 | $0{,}0\%$ |

![Soluzione ottima](img/cap07_costo_fisso_ottimo.png)

## Considerazioni aggiuntive

- $y_m \le 1$ e $x_{jm} \le 1$ sono valide; le prime rafforzano il rilassamento
  ($6{,}25 \to 6{,}365$).
- «Se almeno un lavoro è assegnato a $m$ allora $m$ è usata» è
  $(x_{1m} \,\mathtt{OR}\, \dots \,\mathtt{OR}\, x_{nm}) \Rightarrow y_m$; De Morgan
  e distributività danno la CNF $(\mathtt{NOT}\,x_{1m} \,\mathtt{OR}\, y_m) \,\mathtt{AND}\, \dots$,
  cioè i vincoli **disaggregati** $x_{jm} \le y_m$: implicati dal modello, ma non
  dal rilassamento — aggiunti, portano $z(\text{LP}^+)$ a $440/67$. Stesso
  insieme intero, rilassamento più stretto.
- Il verso opposto, $\sum_j x_{jm} \ge y_m$, non è valido ma si può aggiungere
  senza perdere l'ottimo.

## Domande di modellazione aggiuntive

??? question "7.2.1 — Utilizzo minimo di una macchina accesa"
    Ogni macchina usata deve lavorare almeno $\ell = 8$ minuti. Modellare e
    trovare il nuovo ottimo.

## Una variante svolta: legame fra due attivazioni

La macchina 3 condivide l'alimentazione con la macchina 1: se si usa la
macchina 1 si deve usare anche la 3.

È un'implicazione fra due variabili binarie, $y_1 \Longrightarrow y_3$, cioè
$\NOT y_1 \OR y_3$, che è già in CNF: il vincolo lineare è

$$
1 - y_1 + y_3 \ge 1 \quad\Longleftrightarrow\quad y_1 \le y_3
$$

(un vincolo lineare). Impone che $y_1 = 1$ forzi $y_3 = 1$ e, per
contronominale, che $y_3 = 0$ forzi $y_1 = 0$. Non impone il viceversa: la
macchina 3 può essere usata da sola ($y_3 = 1$, $y_1 = 0$ è ammissibile), e
$y_1 = y_3 = 0$ resta ammissibile. Sull'istanza il vincolo non cambia l'ottimo,
$12$, perché la soluzione ottima non usa la macchina 1; lo cambierebbe se
i costi rendessero conveniente la macchina 1 da sola.

Il legame «se si usa la macchina 1 si usa anche la 3» aggiunge al duale una
variabile $\rho \le 0$, che allenta la colonna di $y_1$ e stringe quella di
$y_3$. Sui dati dell'istanza non conviene muoverla: la macchina 3 è il minimo per
tutti i lavori, e abbassarne il prezzo abbasserebbe ogni $\mu_j$. Il certificato
resta quello del problema base — un legame fra *attivazioni* non tocca il
rilassamento, che può accendere mezza macchina. A crescere è l'ottimo intero, e
quindi il divario.

<!-- tabella-variante: fam07_2b_bound -->

|  | valore | che cos'è |
|---|---:|---|
| $\mathit{UB}$ | $12$ | soluzione euristica |
| $\mathit{LB}$ | $\frac{25}{4}$ | certificato duale costruito a mano |
| $z(\mathit{LP})$ | $\frac{25}{4}$ | rilassamento senza i bound |
| $z(\mathit{LP}^+)$ | $\frac{1273}{200}$ | rilassamento con i bound |
| $z(\mathit{MILP})$ | $12$ | ottimo del MILP |

<!-- tabella-variante: fine -->

## Codice

Script completo: [`python/fam07_2_costofisso.py`](https://github.com/fabiofurini/modellazione-mip/blob/main/python/fam07_2_costofisso.py);
notebook: [`notebooks/fam07_2_costofisso.ipynb`](https://github.com/fabiofurini/modellazione-mip/blob/main/notebooks/fam07_2_costofisso.ipynb).

<!-- script-incorporato: inizio (rigenerato da python/incorpora_codice.py) -->

??? example "Mostra lo script completo — `python/fam07_2_costofisso.py` (218 righe)"

    ```python
    """Problema 7.2 -- Macchine con costo fisso di utilizzo.

    Nasce la famiglia delle variabili di attivazione y_m: il legame con le
    variabili di assegnamento x_jm si dimostra nei due versi (uno imposto dal
    vincolo, l'altro dall'ottimo). Confronto fra rilassamento aggregato e
    disaggregato.
    """
    import gurobipy as gp
    import numpy as np
    import pandas as pd
    from gurobipy import GRB

    from euristiche import best_fit, first_fit, matrice, next_fit
    from mip import (ammissibile, dualita_forte, due_rilassamenti, frazione,
                     nuovo_modello, registra_bound, rilassamenti, rilassamento, risolvi,
                     stampa_soluzione, valuta)
    from stile import CICLO, ROSSO, intestazione, plt, salva_dati, salva_figura
    from esteso import salva_modello

    R = range

    # ---------- 1. MODELLO E ISTANZA ----------
    intestazione("2. Costo fisso per macchina usata: variabili di attivazione y_m")
    t2 = [[6, 5, 3], [5, 10, 2], [20, 13, 10]]
    c2 = [8, 7, 5]
    a2 = [25, 20, 12]
    salva_dati(pd.DataFrame([{"lavoro": j + 1, "macchina": m + 1, "t": t2[j][m]}
                             for j in R(3) for m in R(3)]), "fam07_2_lavori")
    salva_dati(pd.DataFrame({"macchina": R(1, 4), "c": c2, "a": a2}), "fam07_2_macchine")


    def modello_2(t, c, a):
        n, k = len(t), len(a)
        m = nuovo_modello("costo_fisso")
        x = m.addVars(n, k, vtype=GRB.BINARY, name="x")
        y = m.addVars(k, vtype=GRB.BINARY, name="y")
        m.setObjective(gp.quicksum(c[mm] * y[mm] for mm in R(k)), GRB.MINIMIZE)
        m.addConstrs((x.sum(j, "*") == 1 for j in R(n)), name="assegna")
        m.addConstrs((-gp.quicksum(t[j][mm] * x[j, mm] for j in R(n)) + a[mm] * y[mm] >= 0
                      for mm in R(k)), name="link")
        return m, x, y


    def duale_2(t, c, a):
        """max sum mu_j;  mu_j - t_jm pi_m <= 0;  a_m pi_m <= c_m;  pi >= 0, mu libere."""
        n, k = len(t), len(a)
        d = nuovo_modello("duale_costo_fisso")
        mu = d.addVars(n, lb=-GRB.INFINITY, name="mu")
        pi = d.addVars(k, name="pi")
        d.setObjective(mu.sum(), GRB.MAXIMIZE)
        d.addConstrs((mu[j] - t[j][mm] * pi[mm] <= 0 for j in R(n) for mm in R(k)), name="rc_x")
        d.addConstrs((a[mm] * pi[mm] <= c[mm] for mm in R(k)), name="rc_y")
        return d


    def valore_2(e, c):
        return sum(c[mm] * y for mm, y in enumerate(e.y))


    m2, x2, y2 = modello_2(t2, c2, a2)
    salva_modello(m2, "fam07_2_primale")

    # ---------- 2. IL RILASSAMENTO LP ----------
    zlp2, zlp2r, _ = rilassamenti(m2)

    # ---------- 3. IL DUALE DEL RILASSAMENTO (LOWER BOUND) ----------
    d2 = duale_2(t2, c2, a2)
    salva_modello(d2, "fam07_2_duale")
    mano = {f"pi[{mm}]": c2[mm] / a2[mm] for mm in R(3)}
    mano.update({f"mu[{j}]": min(t2[j][mm] * c2[mm] / a2[mm] for mm in R(3)) for j in R(3)})
    lb2, viol = valuta(d2, mano)
    assert viol <= 1e-9
    print("Soluzione duale a mano: pi_m = c_m/a_m = " + ", ".join(frazione(c2[mm] / a2[mm]) for mm in R(3))
          + ";  mu_j = min_m t_jm pi_m = " + ", ".join(frazione(mano[f"mu[{j}]"]) for j in R(3))
          + f"  ->  lb = {frazione(lb2)}")
    dualita_forte(d2, zlp2)

    # ---------- 4. EURISTICA COSTRUTTIVA (UPPER BOUND) ----------
    print("Euristiche costruttive:")
    eur2 = [("next-fit", next_fit(t2, a2)),
            ("first-fit", first_fit(t2, a2)),
            ("best-fit (tempo minimo)", best_fit(t2, a2, lambda j, mm, ra: t2[j][mm], "tempo")),
            ("first-fit sulle aperte", first_fit(t2, a2, solo_aperte=True)),
            ("best-fit sulle aperte (incastro)", best_fit(t2, a2, lambda j, mm, ra: ra[mm] - t2[j][mm],
                                                          "resto", solo_aperte=True))]
    for nome, e in eur2:
        print(f"  {nome:34s} ub = {valore_2(e, c2):3d}   macchine usate "
              + str([mm + 1 for mm, y in enumerate(e.y) if y]))
    print("Esecuzione passo-passo del best-fit a tempo minimo:")
    eur2[2][1].traccia.stampa()
    ub2 = min(valore_2(e, c2) for _, e in eur2)

    # ---------- 5. SOLUZIONE OTTIMA DEL MILP ----------
    z2 = risolvi(m2)
    print("Soluzione ottima del MILP:")
    stampa_soluzione(m2, solo_non_nulle=True)
    riga = registra_bound("2 costo fisso", ub2, lb2, zlp2, zlp2r, z2)
    salva_dati(pd.DataFrame([riga]), "fam07_2_bound")

    # ---------- 6. RILASSAMENTO CON I LINK DISAGGREGATI ----------
    # la stessa istanza con i vincoli di link disaggregati x_jm <= y_m: rilassamento più forte
    m2d, x2d, y2d = modello_2(t2, c2, a2)
    m2d.addConstrs((x2d[j, mm] <= y2d[mm] for j in R(3) for mm in R(3)), name="disaggregato")
    zlp2d, _, _ = rilassamento(m2d, rafforzato=True)
    print(f"Rilassamento con i bound con i link disaggregati x_jm <= y_m: z(LP+) = {frazione(zlp2d)} "
          f"(con il solo link aggregato: {frazione(zlp2r)}) — la formulazione disaggregata è più forte")

    # ---------- 7. DOMANDE DI MODELLAZIONE AGGIUNTIVE ----------


    varianti = {}


    def variante(nome, m):
        z = risolvi(m)
        print(f"  {nome:70s} z = {frazione(z)}")
        return z

    # 2a: una macchina usata deve lavorare almeno 8 minuti (link nel verso opposto)
    m, x, y = modello_2(t2, c2, a2)
    m.addConstrs((gp.quicksum(t2[j][mm] * x[j, mm] for j in R(3)) >= 8 * y[mm] for mm in R(3)), name="uso_minimo")
    varianti["2a"] = variante("2a. Una macchina usata lavora almeno 8 minuti (sum_j t_jm x_jm >= 8 y_m)", m)
    # 2b: se si usa la macchina 1 allora si usa anche la macchina 3 (legame fra attivazioni)
    m, x, y = modello_2(t2, c2, a2)
    m.addConstr(y[0] <= y[2], name="1_implica_3")
    varianti["2b"] = variante("2b. Se si usa la macchina 1 si usa anche la 3 (y_1 <= y_3)", m)
    salva_dati(pd.DataFrame({"variante": list(varianti), "z": list(varianti.values())}), "fam07_2_varianti")

    # ---------- 8. IL SANDWICH SULLA VARIANTE 2b ----------
    intestazione("2b. Il sandwich sulla variante: se si usa la macchina 1 si usa anche la 3")


    def modello_2b(t, c, a):
        mm_, xx, yy = modello_2(t, c, a)
        mm_.addConstr(yy[0] - yy[2] <= 0, name="1_implica_3")
        return mm_, xx, yy


    def duale_2b(t, c, a):
        """Al duale di 7.2 si aggiunge rho <= 0 per il vincolo y_1 - y_3 <= 0:
        compare nella colonna di y_1 con segno piu' e in quella di y_3 con segno
        meno. Il termine noto del vincolo e' zero, quindi l'obiettivo non cambia."""
        nn, kk = len(t), len(a)
        d = nuovo_modello("duale_costo_fisso_2b")
        mu = d.addVars(nn, lb=-GRB.INFINITY, name="mu")
        pi = d.addVars(kk, name="pi")
        rho = d.addVar(lb=-GRB.INFINITY, ub=0.0, name="rho")
        d.setObjective(mu.sum(), GRB.MAXIMIZE)
        d.addConstrs((mu[j] - t[j][mz] * pi[mz] <= 0 for j in R(nn) for mz in R(kk)), name="rc_x")
        d.addConstr(a[0] * pi[0] + rho <= c[0], name="rc_y0")
        d.addConstr(a[1] * pi[1] <= c[1], name="rc_y1")
        d.addConstr(a[2] * pi[2] - rho <= c[2], name="rc_y2")
        return d


    m2b, x2b, y2b = modello_2b(t2, c2, a2)
    salva_modello(m2b, "fam07_2b_primale")

    # -- euristica ammissibile: la stessa del problema base, riparata --
    print("Euristica costruttiva: si parte dalla soluzione del problema base e, se usa la")
    print("macchina 1 senza la 3, si accende anche la 3 (riparazione a costo noto).")
    e_base2 = min((e for _, e in eur2), key=lambda e: valore_2(e, c2))
    usate = sorted({mz for (_, mz) in e_base2.x})
    print(f"  soluzione base: macchine usate {[mz + 1 for mz in usate]}, costo "
          f"{frazione(sum(c2[mz] for mz in usate))}")
    usate_b = sorted(set(usate) | ({2} if 0 in usate else set()))
    ub2b = sum(c2[mz] for mz in usate_b)
    sol_2b = {f"x[{j},{mz}]": 1 for (j, mz) in e_base2.x} | {f"y[{mz}]": 1 for mz in usate_b}
    assert ammissibile(m2b, sol_2b), "la soluzione euristica della variante deve essere ammissibile"
    print(f"  dopo la riparazione: macchine {[mz + 1 for mz in usate_b]}  ->  ub = {frazione(ub2b)}")

    # -- certificato duale --
    d2b = duale_2b(t2, c2, a2)
    salva_modello(d2b, "fam07_2b_duale")
    mano_2b = {f"pi[{mz}]": c2[mz] / a2[mz] for mz in R(3)}
    mano_2b.update({f"mu[{j}]": min(t2[j][mz] * mano_2b[f"pi[{mz}]"] for mz in R(3)) for j in R(3)})
    mano_2b["rho"] = 0.0
    lb2b, viol_2b = valuta(d2b, mano_2b)
    assert viol_2b <= 1e-9, viol_2b
    print("Soluzione duale a mano: rho = 0 e la ricetta del problema base, pi_m = c_m / a_m,")
    print("  mu_j = min_m t_jm pi_m. Alzare pi_1 a spese di pi_3 non conviene: la macchina 3")
    print("  e' il minimo per tutti e tre i lavori, quindi abbassare pi_3 abbassa ogni mu_j.")
    print(f"  ->  lb = {frazione(lb2b)}")
    zlp2b, zlp2br, _ = due_rilassamenti(m2b, d2b)
    z2b = risolvi(m2b)
    riga_2b = registra_bound("2b macchina 1 implica macchina 3", ub2b, lb2b, zlp2b, zlp2br, z2b)
    salva_dati(pd.DataFrame([riga_2b]), "fam07_2b_bound")
    assert lb2b <= zlp2b <= z2b <= ub2b + 1e-9
    print("Il certificato non si muove rispetto al problema base: un legame fra attivazioni")
    print("non tocca il rilassamento, perche' il rilassamento puo' accendere mezza macchina.")
    print("Quello che cresce e' l'ottimo intero, quindi il divario.")

    # ---------- 9. FIGURE ----------


    def barre_macchine(assegn, t, a, titolo, nome):
        """Ogni macchina: barra dei tempi dei lavori assegnati e disponibilità."""
        k = len(a)
        fig, ax = plt.subplots(figsize=(7.2, 3.2))
        for mm in R(k):
            inizio = 0
            for (j, m2) in sorted(assegn):
                if m2 == mm:
                    ax.barh(mm, t[j][mm], left=inizio, color=CICLO[j % len(CICLO)], edgecolor="white")
                    ax.text(inizio + t[j][mm] / 2, mm, f"{j + 1}", ha="center", va="center", color="white",
                            fontsize=9, fontweight="bold")
                    inizio += t[j][mm]
            ax.plot([a[mm], a[mm]], [mm - 0.4, mm + 0.4], color=ROSSO, lw=2)
        ax.set_yticks(R(k))
        ax.set_yticklabels([f"macchina {mm + 1}" for mm in R(k)])
        ax.set_xlabel("tempo (minuti); in rosso la disponibilità $a_m$")
        ax.set_title(titolo)
        ax.invert_yaxis()
        salva_figura(fig, nome)

    ott2 = {(j, mm) for j in R(3) for mm in R(3) if x2[j, mm].X > 0.5}
    barre_macchine(ott2, t2, a2, f"Costo fisso: soluzione ottima (z = {frazione(z2)})", "cap07_costo_fisso_ottimo")
    print("Fine.")
    ```

<!-- script-incorporato: fine -->
