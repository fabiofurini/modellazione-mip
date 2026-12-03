# Spedizioni in scatole

[:material-file-pdf-box: Dispensa (PDF)](pdf/dispensa-3-simbolici.pdf) · [:material-presentation: Slide (PDF)](pdf/slide-12-problemi-misti-2.pdf)

**Classe:** MILP · **Legami:** capacità con arrotondamento per eccesso · **Script:** `python/fam10_5_spedizioni.py`<br>
**Difficoltà:** ★★★★☆ · **Tempo:** 45–60 min
{ .scheda }

[![Apri in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fabiofurini/modellazione-mip/blob/main/notebooks/fam10_5_spedizioni.ipynb)

!!! abstract "Problema 10.5"
    Un'azienda deve organizzare le spedizioni dai suoi $n \in \mathbb{Z}_{\ge 1}$
    stabilimenti ai suoi $m \in \mathbb{Z}_{\ge 1}$ clienti. L'azienda produce
    $k \in \mathbb{Z}_{\ge 1}$ tipi di prodotto. I prodotti si spediscono in
    scatole: ogni scatola viaggia direttamente da uno stabilimento a un cliente e
    ha capacità massima $w \in \mathbb{Z}_{\ge 1}$, espressa come numero massimo
    di unità di prodotto trasportabili. Per ogni prodotto $p$ e ogni cliente $c$,
    il valore $d_{pc} \in \mathbb{Z}_{\ge 0}$ è il numero di unità ordinate. Per
    ogni prodotto $p$ e ogni stabilimento $s$, il valore
    $a_{ps} \in \mathbb{Z}_{\ge 0}$ è il numero di unità disponibili. L'azienda
    vuole un piano di spedizione che minimizzi il numero totale di scatole usate.

**Il problema a parole.** *Decidiamo* quante unità di ciascun prodotto spedire
da ciascuno stabilimento a ciascun cliente, e quante scatole servono su ciascuna
tratta. *L'obiettivo*: numero minimo di scatole. *I vincoli*: ogni ordine
soddisfatto esattamente, nessuno stabilimento oltre le proprie scorte, e su ogni
tratta abbastanza scatole per le unità spedite.

## Modello

Per brevità $P = \{1, 2, \dots, k\}$ è l'insieme dei prodotti, $S = \{1, 2, \dots, n\}$
quello degli stabilimenti e $C = \{1, 2, \dots, m\}$ quello dei clienti.

**Variabili.** $x_{psc} \in \mathbb{Z}_{\ge 0}$ unità del prodotto $p$ spedite
da $s$ a $c$; $y_{sc} \in \mathbb{Z}_{\ge 0}$ scatole spedite da $s$ a $c$.

<!-- modello: 10.5 -->

$$
\begin{aligned}
\min ~~ \sum_{s=1}^{n} \sum_{c=1}^{m} y_{sc} & & \\
\text{soggetto a} \quad \sum_{s=1}^{n} x_{psc} &= d_{pc}, & \forall p \in P,\ \forall c \in C, \\
\sum_{c=1}^{m} x_{psc} &\le a_{ps}, & \forall p \in P,\ \forall s \in S, \\
-\sum_{p=1}^{k} x_{psc} + w\, y_{sc} &\ge 0, & \forall s \in S,\ \forall c \in C, \\
x_{psc} &\in \Z_{\ge 0}, & \forall p \in P,\ \forall s \in S,\ \forall c \in C, \\
y_{sc} &\in \Z_{\ge 0}, & \forall s \in S,\ \forall c \in C.
\end{aligned}
$$

<!-- modello: fine -->

**Descrizione.** L'obiettivo conta le scatole usate su tutte le tratte. I
vincoli di **domanda**, uno per coppia prodotto–cliente, dicono che ogni ordine
è soddisfatto esattamente. I vincoli di **disponibilità**, uno per coppia
prodotto–stabilimento, non lasciano spedire più di quanto lo stabilimento abbia.
I vincoli di **capacità**, uno per tratta, dicono che le scatole spedite da $s$
a $c$ bastano a contenere le unità caricate.

!!! note "Il legame è un arrotondamento per eccesso"
    Il vincolo di capacità si legge

    $$\sum_{p=1}^{k} x_{psc} \;\le\; w\, y_{sc}
    \qquad\Longleftrightarrow\qquad
    y_{sc} \;\ge\; \frac{\sum_{p} x_{psc}}{w} ,$$

    e poiché $y_{sc}$ è intera e non negativa questo equivale a

    $$y_{sc} \;\ge\; \Bigl\lceil \frac{\sum_{p} x_{psc}}{w} \Bigr\rceil .$$

    Il tetto non compare mai nel modello: lo produce l'interezza. Lo stesso
    vincolo impone anche l'implicazione

    $$\sum_{p=1}^{k} x_{psc} > 0 \;\Longrightarrow\; y_{sc} \ge 1 ,$$

    cioè: se da uno stabilimento parte anche una sola unità verso un cliente,
    allora almeno una scatola deve viaggiare su quella tratta. La contronominale
    è più leggibile: se $y_{sc} = 0$ allora $\sum_p x_{psc} = 0$. Il verso
    opposto — se non si spedisce niente allora nessuna scatola — non è imposto
    dal vincolo ma segue dall'ottimalità, perché ogni scatola costa $1$.

## Il modello in gurobipy

```python
m = gp.Model("spedizioni")
x = m.addVars(nk, nn, nm, vtype=GRB.INTEGER, name="x")
y = m.addVars(nn, nm, vtype=GRB.INTEGER, name="y")
m.setObjective(y.sum(), GRB.MINIMIZE)
m.addConstrs((x.sum(p, "*", c) == d[p][c] for p in range(nk) for c in range(nm)),
             name="domanda")
m.addConstrs((x.sum(p, s, "*") <= a[p][s] for p in range(nk) for s in range(nn)),
             name="disponibilita")
m.addConstrs((w * y[s, c] - x.sum("*", s, c) >= 0 for s in range(nn) for c in range(nm)),
             name="capacita")
```

## L'istanza

$n = 2$ stabilimenti, $m = 2$ clienti, $k = 2$ prodotti, $w = 10$.

| $d_{pc}$ | $c=1$ | $c=2$ |
|---|---:|---:|
| $p=1$ | 5 | 0 |
| $p=2$ | 2 | 4 |

| $a_{ps}$ | $s=1$ | $s=2$ |
|---|---:|---:|
| $p=1$ | 8 | 6 |
| $p=2$ | 5 | 7 |

Le unità da spedire sono $5 + 0 + 2 + 4 = 11$ in tutto.

Il modello scritto sui dati dell'istanza:

<!-- modello-esteso: fam10_5_primale -->

<div class="modello-esteso largo" markdown>

$$
\begin{array}{rrrrrrrrrrrrr c l}
\min &  &  &  &  &  &  &  &  & y_{1,1} & +y_{1,2} & +y_{2,1} & +y_{2,2} &  & \\
\text{soggetto a} & x_{1,1,1} &  & +x_{1,2,1} &  &  &  &  &  &  &  &  &  & = & 5\\
 &  & x_{1,1,2} &  & +x_{1,2,2} &  &  &  &  &  &  &  &  & = & 0\\
 &  &  &  &  & x_{2,1,1} &  & +x_{2,2,1} &  &  &  &  &  & = & 2\\
 &  &  &  &  &  & x_{2,1,2} &  & +x_{2,2,2} &  &  &  &  & = & 4\\
 & x_{1,1,1} & +x_{1,1,2} &  &  &  &  &  &  &  &  &  &  & \le & 8\\
 &  &  & x_{1,2,1} & +x_{1,2,2} &  &  &  &  &  &  &  &  & \le & 6\\
 &  &  &  &  & x_{2,1,1} & +x_{2,1,2} &  &  &  &  &  &  & \le & 5\\
 &  &  &  &  &  &  & x_{2,2,1} & +x_{2,2,2} &  &  &  &  & \le & 7\\
 & -x_{1,1,1} &  &  &  & -x_{2,1,1} &  &  &  & +10y_{1,1} &  &  &  & \ge & 0\\
 &  & -x_{1,1,2} &  &  &  & -x_{2,1,2} &  &  &  & +10y_{1,2} &  &  & \ge & 0\\
 &  &  & -x_{1,2,1} &  &  &  & -x_{2,2,1} &  &  &  & +10y_{2,1} &  & \ge & 0\\
 &  &  &  & -x_{1,2,2} &  &  &  & -x_{2,2,2} &  &  &  & +10y_{2,2} & \ge & 0\\
 & x_{1,1,1}, & x_{1,1,2}, & x_{1,2,1}, & x_{1,2,2}, & x_{2,1,1}, & x_{2,1,2}, & x_{2,2,1}, & x_{2,2,2} &  &  &  &  & \in & \Z_{\ge 0}\\
 &  &  &  &  &  &  &  &  & y_{1,1}, & y_{1,2}, & y_{2,1}, & y_{2,2} & \in & \Z_{\ge 0}
\end{array}
$$

</div>

<!-- modello-esteso: fine -->

## Euristica costruttiva: il bound primale

Cliente per cliente: si cerca di servirlo da un solo stabilimento, quello che ha
tutto quello che serve; se nessuno basta si spezza l'ordine fra più
stabilimenti. Alla fine si conta $\lceil \cdot / w \rceil$ scatole per tratta.

Sull'istanza il cliente 1 chiede $5$ unità del prodotto 1 e $2$ del 2: lo
stabilimento 1 ha $8$ e $5$, quindi basta da solo. Il cliente 2 chiede $4$ unità
del prodotto 2: dopo la prima spedizione allo stabilimento 1 ne restano $3$,
allo stabilimento 2 ce ne sono $7$, quindi si spedisce da lì. Le tratte sono
due, con $7$ e $4$ unità: una scatola ciascuna.

$$z(\text{MILP}) \le \mathit{UB} = 2 .$$

## Rilassamento LP e duale: il bound duale

Si associano $\alpha_{pc}$ libera alla domanda, $\beta_{ps} \le 0$ alla
disponibilità e $\gamma_{sc} \ge 0$ alla capacità.

<!-- modello: 10.5-duale -->

$$
\begin{aligned}
\max ~~ \sum_{p=1}^{k}\sum_{c=1}^{m} d_{pc}\, \alpha_{pc} + \sum_{p=1}^{k}\sum_{s=1}^{n} a_{ps}\, \beta_{ps} & & \\
\text{soggetto a} \quad \alpha_{pc} + \beta_{ps} - \gamma_{sc} &\le 0, & \forall p \in P,\ \forall s \in S,\ \forall c \in C, \\
w\, \gamma_{sc} &\le 1, & \forall s \in S,\ \forall c \in C, \\
\alpha_{pc} &\gtreqless 0, & \forall p \in P,\ \forall c \in C, \\
\beta_{ps} &\le 0, & \forall p \in P,\ \forall s \in S, \\
\gamma_{sc} &\ge 0, & \forall s \in S,\ \forall c \in C.
\end{aligned}
$$

<!-- modello: fine -->

Lo stesso duale, scritto sui dati dell'istanza:

<!-- modello-esteso: fam10_5_duale -->

<div class="modello-esteso largo" markdown>

$$
\begin{array}{rrrrrrrrrrrrr c l}
\max & 5\alpha_{1,1} &  & +2\alpha_{2,1} & +4\alpha_{2,2} & +8\beta_{1,1} & +6\beta_{1,2} & +5\beta_{2,1} & +7\beta_{2,2} &  &  &  &  &  & \\
\text{soggetto a} & \alpha_{1,1} &  &  &  & +\beta_{1,1} &  &  &  & -\gamma_{1,1} &  &  &  & \le & 0\\
 &  & \alpha_{1,2} &  &  & +\beta_{1,1} &  &  &  &  & -\gamma_{1,2} &  &  & \le & 0\\
 & \alpha_{1,1} &  &  &  &  & +\beta_{1,2} &  &  &  &  & -\gamma_{2,1} &  & \le & 0\\
 &  & \alpha_{1,2} &  &  &  & +\beta_{1,2} &  &  &  &  &  & -\gamma_{2,2} & \le & 0\\
 &  &  & \alpha_{2,1} &  &  &  & +\beta_{2,1} &  & -\gamma_{1,1} &  &  &  & \le & 0\\
 &  &  &  & \alpha_{2,2} &  &  & +\beta_{2,1} &  &  & -\gamma_{1,2} &  &  & \le & 0\\
 &  &  & \alpha_{2,1} &  &  &  &  & +\beta_{2,2} &  &  & -\gamma_{2,1} &  & \le & 0\\
 &  &  &  & \alpha_{2,2} &  &  &  & +\beta_{2,2} &  &  &  & -\gamma_{2,2} & \le & 0\\
 &  &  &  &  &  &  &  &  & 10\gamma_{1,1} &  &  &  & \le & 1\\
 &  &  &  &  &  &  &  &  &  & 10\gamma_{1,2} &  &  & \le & 1\\
 &  &  &  &  &  &  &  &  &  &  & 10\gamma_{2,1} &  & \le & 1\\
 &  &  &  &  &  &  &  &  &  &  &  & 10\gamma_{2,2} & \le & 1\\
 & \alpha_{1,1}, & \alpha_{1,2}, & \alpha_{2,1}, & \alpha_{2,2} &  &  &  &  &  &  &  &  & \gtreqless & 0\\
 &  &  &  &  & \beta_{1,1}, & \beta_{1,2}, & \beta_{2,1}, & \beta_{2,2} &  &  &  &  & \le & 0\\
 &  &  &  &  &  &  &  &  & \gamma_{1,1}, & \gamma_{1,2}, & \gamma_{2,1}, & \gamma_{2,2} & \ge & 0
\end{array}
$$

</div>

<!-- modello-esteso: fine -->

**Descrizione.** $\alpha_{pc}$ è il valore di una unità del prodotto $p$
consegnata al cliente $c$, $\beta_{ps}$ il prezzo (non positivo) della
disponibilità e $\gamma_{sc}$ il prezzo di una unità di spazio sulla tratta da
$s$ a $c$. L'obiettivo valuta a quei prezzi gli ordini e le disponibilità. Il
primo gruppo di vincoli sono le colonne delle $x_{psc}$: spedire una unità vale
$\alpha_{pc} + \beta_{ps}$ e occupa una unità di spazio al prezzo $\gamma_{sc}$;
il saldo non può essere positivo, perché quelle variabili non compaiono
nell'obiettivo. Il secondo sono le colonne delle $y_{sc}$: una scatola offre $w$
unità di spazio, e il loro valore non può superare $1$.

**Ricetta.** Il vincolo sulle scatole limita $\gamma_{sc} \le 1/w$: si prende il
massimo, $\bar\gamma_{sc} = 1/w$. Con $\bar\beta = 0$ resta
$\alpha_{pc} \le 1/w$: si prende $\bar\alpha_{pc} = 1/w$. Il valore è

$$\mathit{LB} = \frac{1}{w} \sum_{p}\sum_{c} d_{pc} = \frac{11}{10} .$$

Ogni unità ordinata occupa $1/w$ di scatola: è il bound «volumetrico», e
coincide con $z(\text{LP})$.

## Un bound intero più forte

Il bound volumetrico ignora che una scatola non si divide fra due clienti. Ogni
cliente $c$ con almeno un'unità ordinata riceve almeno
$\lceil \sum_p d_{pc} / w \rceil$ scatole, e queste scatole sono diverse da
quelle degli altri clienti.

| Cliente | unità ordinate | scatole minime |
|---|---:|---:|
| 1 | 7 | 1 |
| 2 | 4 | 1 |
| **totale** | **11** | **2** |

$$z(\text{MILP}) \ge \mathit{LB} = 2 ,$$

quasi il doppio del bound volumetrico $11/10$.

## Soluzione ottima

Lo stabilimento 2 serve entrambi i clienti: al cliente 1 con una scatola
contenente $5$ unità del prodotto 1 e $2$ del 2, al cliente 2 con una scatola
contenente $4$ unità del prodotto 2.

| $LB$ (combinatorio) | $z(\text{LP})$ | $z(\text{LP}^+)$ | $z(\text{MILP})$ | $UB$ (euristica) | gap dell'euristica |
|---:|---:|---:|---:|---:|---:|
| 2 | $11/10$ | $11/10$ | 2 | 2 | $0\%$ |

![Piano ottimo](img/cap10_spedizioni_ottimo.png)

Il gap dell'euristica è nullo, e il bound intero certifica l'ottimalità. La
differenza $2 - 11/10 = 9/10$ è tutta dovuta all'interezza: il $45\%$ del valore
ottimo.

## Considerazioni aggiuntive

- Il modello è un flusso multiprodotto con costi solo sui contenitori. Se i
  costi fossero sul flusso (per unità trasportata) e non ci fossero scatole, il
  problema sarebbe un trasporto puro, risolvibile in tempo polinomiale e con
  rilassamento intero.
- Le variabili $x_{psc}$ potrebbero essere continue senza cambiare l'ottimo,
  perché i dati sono interi e la matrice del trasporto è totalmente unimodulare
  *a $y$ fissato*. Restano intere perché il problema parla di unità di prodotto.
- Il vincolo di capacità usa la stessa capacità $w$ su ogni tratta. Con scatole
  di dimensione diversa servirebbero più famiglie $y^{(t)}_{sc}$, una per tipo,
  come nel [problema 10.4](misti-4.md).

## Domande di modellazione aggiuntive

??? question "10.5.1 — Prodotti separati"
    Prodotti diversi non possono viaggiare nella stessa scatola. Come cambia il
    modello? Qual è il nuovo ottimo?

## Una variante svolta: scatole più piccole

Le scatole contengono $4$ unità invece di $10$.

Cambia solo il dato $w$. Sull'istanza l'ottimo sale da $2$ a $3$: il cliente 1,
che ordina $7$ unità, ne richiede ora almeno $\lceil 7/4 \rceil = 2$, e il
cliente 2 almeno $\lceil 4/4 \rceil = 1$. Il bound intero costruito sopra
diventa $2 + 1 = 3$ ed è di nuovo esatto.

Cambia la capacità della scatola, $4$ invece di $10$, non la struttura: la
ricetta resta $\beta = 0$ e $\gamma = \alpha = 1/w$, i vincoli duali restano
verificati per costruzione e il bound del rilassamento è sempre «unità ordinate
diviso capacità della scatola», cioè $11/4$ invece di $11/10$ — inversamente
proporzionale alla capacità, quindi scatole più piccole lo alzano. Come nel
problema base, però, il conteggio per cliente è più forte: ogni cliente riceve
almeno $\lceil (\text{sue unità}) / 4 \rceil$ scatole e le scatole non si
dividono fra clienti, quindi $\lb = 2 + 1 = 3$. L'euristica ne usa $3$: il
sandwich si chiude, e l'ottimo passa da $2$ a $3$.

<!-- tabella-variante: fam10_5a_bound -->

|  | valore | che cos'è |
|---|---:|---|
| $\mathit{UB}$ | $3$ | soluzione euristica |
| $\mathit{LB}$ | $3$ | conteggio delle scatole per cliente |
| $z(\mathit{LP})$ | $\frac{11}{4}$ | rilassamento senza i bound |
| $z(\mathit{LP}^+)$ | $\frac{11}{4}$ | rilassamento con i bound |
| $z(\mathit{MILP})$ | $3$ | ottimo del MILP |

<!-- tabella-variante: fine -->

## Codice

Script completo —
[`python/fam10_5_spedizioni.py`](https://github.com/fabiofurini/modellazione-mip/blob/main/python/fam10_5_spedizioni.py)
(riproducibile con `python3 python/fam10_5_spedizioni.py` dalla cartella
`python/`). Notebook —
[`notebooks/fam10_5_spedizioni.ipynb`](https://github.com/fabiofurini/modellazione-mip/blob/main/notebooks/fam10_5_spedizioni.ipynb)
— che si apre in Colab dal badge in cima alla pagina.

<!-- script-incorporato: inizio (rigenerato da python/incorpora_codice.py) -->

??? example "Mostra lo script completo — `python/fam10_5_spedizioni.py` (269 righe)"

    ```python
    """Problema 10.5 -- Spedizioni in scatole: flusso multiprodotto e conteggio dei
    contenitori.

    Le quantita' spedite sono un flusso a piu' prodotti fra stabilimenti e clienti;
    sopra ci sono le scatole, che sono un conteggio intero legato al flusso dalla
    capacita' (tecnica 6.4: y >= ceil(somma / w)). Il rilassamento lineare vede solo
    il rapporto fra unita' e capacita' e perde completamente il fatto che una scatola
    non si divide fra due clienti.
    """
    import gurobipy as gp
    import pandas as pd
    from gurobipy import GRB

    from mip import (ammissibile, dualita_forte, due_rilassamenti, frazione,
                     nuovo_modello, registra_bound, rilassamenti, risolvi, valuta)
    from stile import ARANCIO, BLU, GRIGIO, TEAL, intestazione, plt, salva_dati, salva_figura
    from esteso import salva_modello

    R = range


    def scatole(n):
        """"1 scatola" oppure "3 scatole"."""
        return f"{int(n)} scatola" if int(n) == 1 else f"{int(n)} scatole"

    # ---------- 1. MODELLO E ISTANZA ----------
    intestazione("10.5 Spedizioni in scatole: minimizzare il numero di scatole")
    d2 = [[5, 0],       # unita' del prodotto p ordinate dal cliente c
          [2, 4]]
    a2 = [[8, 6],       # unita' del prodotto p disponibili nello stabilimento s
          [5, 7]]
    w2 = 10             # capacita' di una scatola, in unita' di prodotto
    nk, nm, nn = len(d2), len(d2[0]), len(a2[0])   # prodotti, clienti, stabilimenti
    D2 = sum(d2[p][c] for p in R(nk) for c in R(nm))
    salva_dati(pd.DataFrame([{"prodotto": p + 1, "cliente": c + 1, "domanda": d2[p][c]}
                             for p in R(nk) for c in R(nm)]), "fam10_5_domanda")
    salva_dati(pd.DataFrame([{"prodotto": p + 1, "stabilimento": s + 1, "disponibilita": a2[p][s]}
                             for p in R(nk) for s in R(nn)]), "fam10_5_disponibilita")
    print(f"  Unita' da spedire in tutto: {D2}; capacita' di una scatola: {w2}.")


    def modello_2(d, a, w):
        nk, nm, nn = len(d), len(d[0]), len(a[0])
        m = nuovo_modello("spedizioni")
        x = m.addVars(nk, nn, nm, vtype=GRB.INTEGER, name="x")   # unita' p da s a c
        y = m.addVars(nn, nm, vtype=GRB.INTEGER, name="y")       # scatole da s a c
        m.setObjective(y.sum(), GRB.MINIMIZE)
        m.addConstrs((x.sum(p, "*", c) == d[p][c] for p in R(nk) for c in R(nm)), name="domanda")
        m.addConstrs((x.sum(p, s, "*") <= a[p][s] for p in R(nk) for s in R(nn)),
                     name="disponibilita")
        m.addConstrs((w * y[s, c] - x.sum("*", s, c) >= 0 for s in R(nn) for c in R(nm)),
                     name="capacita")
        return m, x, y


    def duale_2(d, a, w):
        """max sum_pc d_pc alpha_pc + sum_ps a_ps beta_ps

        alpha libera (domanda con =), beta <= 0 (disponibilita' con <=), gamma >= 0
        (legame con le scatole). Colonne:
          x_psc:  alpha_pc + beta_ps - gamma_sc <= 0
          y_sc:   w gamma_sc <= 1
        """
        nk, nm, nn = len(d), len(d[0]), len(a[0])
        dl = nuovo_modello("duale_spedizioni")
        alpha = dl.addVars(nk, nm, lb=-GRB.INFINITY, name="alpha")
        beta = dl.addVars(nk, nn, lb=-GRB.INFINITY, ub=0.0, name="beta")
        gamma = dl.addVars(nn, nm, name="gamma")
        dl.setObjective(gp.quicksum(d[p][c] * alpha[p, c] for p in R(nk) for c in R(nm))
                        + gp.quicksum(a[p][s] * beta[p, s] for p in R(nk) for s in R(nn)),
                        GRB.MAXIMIZE)
        dl.addConstrs((alpha[p, c] + beta[p, s] - gamma[s, c] <= 0
                       for p in R(nk) for s in R(nn) for c in R(nm)), name="rcx")
        dl.addConstrs((w * gamma[s, c] <= 1 for s in R(nn) for c in R(nm)), name="rcy")
        return dl


    m2, x2, y2 = modello_2(d2, a2, w2)
    salva_modello(m2, "fam10_5_primale")

    # ---------- 2. IL RILASSAMENTO LP ----------
    zlp2, zlp2r, _ = rilassamenti(m2)

    # ---------- 3. IL DUALE DEL RILASSAMENTO (LOWER BOUND) ----------
    dl2 = duale_2(d2, a2, w2)
    salva_modello(dl2, "fam10_5_duale")
    # ricetta: beta = 0, gamma_sc = 1/w (il massimo consentito da w gamma <= 1) e
    # alpha_pc = 1/w: ogni unita' ordinata occupa 1/w di scatola
    mano = ({f"gamma[{s},{c}]": 1 / w2 for s in R(nn) for c in R(nm)}
            | {f"alpha[{p},{c}]": 1 / w2 for p in R(nk) for c in R(nm)})
    lb_lp, viol = valuta(dl2, mano)
    assert viol <= 1e-9, viol
    print(f"  Duale a mano: beta = 0, gamma_sc = alpha_pc = 1/{w2}. I vincoli duali diventano")
    print(f"  1/{w2} + 0 - 1/{w2} = 0 <= 0 e {w2} * 1/{w2} = 1 <= 1: tutto verificato.")
    print(f"  lb = (unita' ordinate) / {w2} = {D2} / {w2} = {frazione(lb_lp)}")
    dualita_forte(dl2, zlp2)

    # ---------- 4. EURISTICA COSTRUTTIVA (UPPER BOUND) ----------
    # cliente per cliente: si cerca di servirlo da un solo stabilimento, quello che
    # ha tutto quello che serve; se nessuno basta si spezza l'ordine.
    def euristica(d, a, w):
        nk, nm, nn = len(d), len(d[0]), len(a[0])
        res = [[a[p][s] for s in R(nn)] for p in R(nk)]
        x = {(p, s, c): 0 for p in R(nk) for s in R(nn) for c in R(nm)}
        passi = []
        for c in R(nm):
            completi = [s for s in R(nn) if all(res[p][s] >= d[p][c] for p in R(nk))]
            if completi:
                s = completi[0]
                for p in R(nk):
                    x[p, s, c] = d[p][c]
                    res[p][s] -= d[p][c]
                passi.append(f"cliente {c + 1}: lo stabilimento {s + 1} ha tutto l'ordine, si "
                             f"spedisce da li'")
            else:
                for p in R(nk):
                    manca = d[p][c]
                    for s in R(nn):
                        preso = min(manca, res[p][s])
                        x[p, s, c] += preso
                        res[p][s] -= preso
                        manca -= preso
                    assert manca == 0, "ordine non soddisfacibile"
                passi.append(f"cliente {c + 1}: nessuno stabilimento basta da solo, l'ordine si "
                             f"spezza")
        y = {(s, c): -(-sum(x[p, s, c] for p in R(nk)) // w) for s in R(nn) for c in R(nm)}
        for s in R(nn):
            for c in R(nm):
                if y[s, c]:
                    passi.append(f"stabilimento {s + 1} -> cliente {c + 1}: "
                                 f"{sum(x[p, s, c] for p in R(nk))} unita' -> "
                                 f"{scatole(y[s, c])}")
        return x, y, passi


    x_eur, y_eur, passi = euristica(d2, a2, w2)
    for k, riga in enumerate(passi, 1):
        print(f"  Passo {k}. {riga}")
    ub2 = sum(y_eur.values())
    sol_eur = ({f"x[{p},{s},{c}]": x_eur[p, s, c] for p in R(nk) for s in R(nn) for c in R(nm)}
               | {f"y[{s},{c}]": y_eur[s, c] for s in R(nn) for c in R(nm)})
    assert ammissibile(m2, sol_eur), sol_eur
    print(f"  Scatole usate dall'euristica: {ub2}  ->  ub = {frazione(ub2)}")

    # ---------- 5. UN BOUND INTERO PIU' FORTE ----------
    intestazione("10.5 Il conteggio delle scatole per cliente")
    clienti_attivi = [c for c in R(nm) if any(d2[p][c] > 0 for p in R(nk))]
    lb2 = float(len(clienti_attivi))
    print(f"  Ogni cliente con almeno un'unita' ordinata riceve almeno una scatola, e le scatole")
    print(f"  non si dividono fra clienti diversi. I clienti con ordini sono {len(clienti_attivi)}:")
    print(f"  lb = {frazione(lb2)}, contro {frazione(lb_lp)} del rilassamento lineare.")
    print(f"  Piu' precisamente ogni cliente c riceve almeno ceil(sum_p d_pc / {w2}) scatole:")
    per_cliente = [-(-sum(d2[p][c] for p in R(nk)) // w2) for c in R(nm)]
    for c in R(nm):
        print(f"    cliente {c + 1}: {sum(d2[p][c] for p in R(nk))} unita' -> almeno "
              f"{scatole(per_cliente[c])}")
    lb2 = float(sum(per_cliente))
    print(f"  Sommando: lb = {frazione(lb2)}.")
    salva_dati(pd.DataFrame([{"argomento": "duale del rilassamento LP", "bound": lb_lp},
                             {"argomento": "scatole per cliente", "bound": lb2}]),
               "fam10_5_argomento")

    # ---------- 6. OTTIMO DEL MILP ----------
    z2 = risolvi(m2)
    for s in R(nn):
        for c in R(nm):
            if y2[s, c].X > 0.5:
                carico = ", ".join(f"{int(x2[p, s, c].X)} del prodotto {p + 1}" for p in R(nk)
                                   if x2[p, s, c].X > 0.5)
                print(f"  Stabilimento {s + 1} -> cliente {c + 1}: "
                      f"{scatole(y2[s, c].X)} con {carico}")
    riga = registra_bound("2 spedizioni", ub2, lb2, zlp2, zlp2r, z2)
    salva_dati(pd.DataFrame([riga]), "fam10_5_bound")
    assert lb2 <= z2 <= ub2 + 1e-9

    # ---------- 7. DOMANDE DI MODELLAZIONE AGGIUNTIVE ----------
    varianti = {}


    def variante(nome, m):
        z = risolvi(m)
        print(f"  {nome:70s} z = {frazione(z)}")
        return z


    # 2a: scatole piu' piccole
    m, x, y = modello_2(d2, a2, 4)
    varianti["2a"] = variante("2a. Le scatole contengono 4 unita' invece di 10", m)
    # 2b: prodotti diversi non possono viaggiare nella stessa scatola
    m = nuovo_modello("spedizioni_separate")
    x = m.addVars(nk, nn, nm, vtype=GRB.INTEGER, name="x")
    y = m.addVars(nk, nn, nm, vtype=GRB.INTEGER, name="y")
    m.setObjective(y.sum(), GRB.MINIMIZE)
    m.addConstrs((x.sum(p, "*", c) == d2[p][c] for p in R(nk) for c in R(nm)), name="domanda")
    m.addConstrs((x.sum(p, s, "*") <= a2[p][s] for p in R(nk) for s in R(nn)), name="disponibilita")
    m.addConstrs((w2 * y[p, s, c] - x[p, s, c] >= 0 for p in R(nk) for s in R(nn) for c in R(nm)),
                 name="capacita")
    varianti["2b"] = variante("2b. Prodotti diversi non possono viaggiare nella stessa scatola", m)
    salva_dati(pd.DataFrame({"variante": list(varianti), "z": list(varianti.values())}),
               "fam10_5_varianti")

    # ---------- 8. IL SANDWICH SULLA VARIANTE 2a ----------
    intestazione("10.5a Il sandwich sulla variante: scatole da 4 unita' invece di 10")
    W2A = 4

    # Cambia la capacita' della scatola, non la struttura: modello, duale, euristica
    # e ricetta sono gli stessi con w = 4. Il certificato si riscala da solo, ed e'
    # il punto: il bound e' «unita' ordinate diviso capacita' della scatola».
    m2a, x2a, y2a = modello_2(d2, a2, W2A)
    salva_modello(m2a, "fam10_5a_primale")
    dl2a = duale_2(d2, a2, W2A)
    salva_modello(dl2a, "fam10_5a_duale")

    # -- euristica ammissibile: la stessa regola, con la scatola piu' piccola --
    x_2a, y_2a, passi_2a = euristica(d2, a2, W2A)
    ub2a = sum(y_2a.values())
    sol_2a = ({f"x[{p},{s},{c}]": x_2a[p, s, c] for p in R(nk) for s in R(nn) for c in R(nm)}
              | {f"y[{s},{c}]": y_2a[s, c] for s in R(nn) for c in R(nm)})
    assert ammissibile(m2a, sol_2a), "la soluzione euristica della variante deve essere ammissibile"
    print(f"  Scatole usate dall'euristica: ub = {frazione(ub2a)}")

    # -- certificato duale: la stessa ricetta, con 1/w nuovo --
    mano_2a = ({f"gamma[{s},{c}]": 1 / W2A for s in R(nn) for c in R(nm)}
               | {f"alpha[{p},{c}]": 1 / W2A for p in R(nk) for c in R(nm)})
    lb2a, viol_2a = valuta(dl2a, mano_2a)
    assert viol_2a <= 1e-9, viol_2a
    print(f"Soluzione duale a mano: beta = 0, gamma_sc = alpha_pc = 1/{W2A}, come nel problema")
    print("  base. I vincoli duali restano verificati per costruzione, e il bound e' sempre")
    print(f"  «unita' ordinate diviso capacita'»: {D2} / {W2A} = {frazione(lb2a)}.")
    print(f"  Con scatole da {w2} era {frazione(D2 / w2)}: il bound e' inversamente"
          f" proporzionale alla capacita', quindi scatole piu' piccole lo alzano.")
    zlp2a, zlp2ar, _ = due_rilassamenti(m2a, dl2a)

    # -- bound intero: lo stesso conteggio per cliente del problema base, con w nuovo --
    per_cliente_2a = [-(-sum(d2[p][c] for p in R(nk)) // W2A) for c in R(nm)]
    comb_2a = float(sum(per_cliente_2a))
    print(f"  Ogni cliente c riceve pero' almeno ceil(sum_p d_pc / {W2A}) scatole, e le scatole non")
    print("  si dividono fra clienti: " + ", ".join(
        f"cliente {c + 1} almeno {scatole(per_cliente_2a[c])}" for c in R(nm)) + ".")
    print(f"  Sommando: lb = {frazione(comb_2a)}, meglio del bound del rilassamento.")
    lb2a_usato = max(lb2a, comb_2a)
    z2a_val = risolvi(m2a)
    riga_2a = registra_bound("2a scatole da 4", ub2a, lb2a_usato, zlp2a, zlp2ar, z2a_val,
                             certificato="conteggio delle scatole per cliente")
    salva_dati(pd.DataFrame([riga_2a]), "fam10_5a_bound")
    assert lb2a_usato <= z2a_val <= ub2a + 1e-9

    # ---------- 9. FIGURA ----------
    fig, ax = plt.subplots(figsize=(6.4, 3.0))
    for s in R(nn):
        for c in R(nm):
            n = int(y2[s, c].X)
            if n:
                ax.plot([0, 1], [nn - 1 - s, nm - 1 - c], color=TEAL, lw=1 + 2 * n)
                ax.annotate(scatole(n), (0.5, (nn - 1 - s + nm - 1 - c) / 2 + 0.06),
                            ha="center", fontsize=8, color=TEAL)
    for s in R(nn):
        ax.plot(0, nn - 1 - s, marker="s", color=BLU, ms=14)
        ax.annotate(f"stab. {s + 1}", (-0.06, nn - 1 - s), ha="right", va="center", fontsize=9)
    for c in R(nm):
        ax.plot(1, nm - 1 - c, marker="o", color=ARANCIO, ms=14)
        ax.annotate(f"cliente {c + 1}\n({sum(d2[p][c] for p in R(nk))} unita')",
                    (1.06, nm - 1 - c), ha="left", va="center", fontsize=9)
    ax.set_xlim(-0.45, 1.5)
    ax.set_ylim(-0.6, max(nn, nm) - 0.4)
    ax.axis("off")
    ax.set_title(f"10.5: piano ottimo con {frazione(z2)} scatole")
    salva_figura(fig, "cap10_spedizioni_ottimo")
    print("Fine.")
    ```

<!-- script-incorporato: fine -->
