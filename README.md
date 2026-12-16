# National League Predictions

Si può prevedere una partita di hockey prima che inizi? Con i dati della National League svizzera stimiamo **chi vince** (classificazione) e **quanti gol segnano** la squadra di casa e quella ospite nei 60 minuti regolamentari (regressione).

Progetto di Machine Learning di **Michea Colautti e Claudia Grigorean**, SUPSI DTI, classe I3B, anno accademico 2026/2027.

## Contenuto della repository

| Percorso | Contenuto |
| --- | --- |
| `src/National League Predictons - Colautti Grigorean.ipynb` | Notebook finale da consegnare, eseguito e commentato (20 capitoli) |
| `src/grafici/` | I 12 grafici del notebook in PNG a 300 dpi, rigenerati a ogni esecuzione |
| `src/national_league_data/` | CSV dei dati SIHF; il notebook usa `matches.csv` e `ml_dataset.csv` |
| `docs/National League Predictions - ColauttiGrigorean.pptx` | Presentazione (circa 10 minuti), con la versione PDF accanto |
| `docs/Consegne.pdf` | Consegna del progetto |
| `docs/Guida_dataset_National_League_SIHF.pdf` | Significato delle colonne e delle sigle SIHF |
| `src/old/`, `docs/old/` | Versioni precedenti (Elo, Poisson, Markov, SHAP…) e notebook di aggiornamento dei dati; non fanno parte della consegna |

## Come eseguire il notebook

Serve Python 3.12 con pandas, numpy, matplotlib e scikit-learn. Con Anaconda:

```bash
conda create -n sports_sihf python=3.12 pip -y
conda activate sports_sihf
python -m pip install pandas numpy matplotlib scikit-learn ipykernel
python -m ipykernel install --user --name sports_sihf --display-name "Python (sports_sihf)"
```

Apri il notebook in VS Code o Jupyter, seleziona il kernel **Python (sports_sihf)** ed esegui tutte le celle dall'alto. La cartella di lavoro deve essere `src/`, perché il notebook legge `national_league_data/` e scrive i grafici in `grafici/`. L'esecuzione completa richiede pochi minuti. Il seme casuale è fisso (`SEED`), quindi i numeri sono riproducibili.

## Dati

Calendario e risultati provengono dalla Swiss Ice Hockey Federation (SIHF), scaricati con SportsDataverse. Coprono le stagioni dal 2021/22 al 2026/27; l'ultima partita giocata nei CSV è del **13.11.2026**. Per aggiornarli si usa `src/old/01_Aggiorna_Dataset.ipynb`, poi si riesegue il notebook finale.

Dopo la pulizia (partite rinviate o con risultato incompleto escluse) restano **2173 partite giocate**. La squadra di casa vince il 58,4% delle volte; i gol medi nei 60' sono 2,94 in casa e 2,43 in trasferta.

## Metodo

**Feature (8, tutte note prima della partita).** Per la squadra di casa e per quella ospite: quota di vittorie, media dei gol fatti e media dei gol subiti nelle ultime 5 partite, giorni di riposo dalla partita precedente nella stessa stagione. Sono calcolate su una tabella con una riga per squadra e partita, con `groupby`, `shift(1)` e `rolling(5)`: lo `shift(1)` esclude la partita da prevedere, quindi non c'è leakage. Un controllo nel notebook le confronta con `ml_dataset.csv`.

**Target.** `home_win` (1 se vince la casa, supplementari e rigori compresi) per la classificazione; `goals_60_home` e `goals_60_away` per la regressione, con un modello per ciascuno.

**Validazione.**
- Split cronologico 80/20: training 1738 partite (09.2021 – 10.2025), test 435 partite (10.2025 – 11.2026), usato una sola volta alla fine.
- `TimeSeriesSplit` a 5 fold costruito sulle giornate, così le partite della stessa sera non finiscono in fold diversi.
- `GridSearchCV` con griglie piccole: ROC AUC per la classificazione, MAE per la regressione.
- `Pipeline` con `SimpleImputer` (mediana) e `StandardScaler` solo per KNN e Logistic Regression; la Random Forest non ne ha bisogno perché gli alberi confrontano le feature con soglie.

**Modelli.**

| Problema | Baseline | Modelli |
| --- | --- | --- |
| Chi vince | `DummyClassifier` (vince sempre la casa) | KNN, Logistic Regression, Random Forest |
| Quanti gol | `DummyRegressor` (media del training) | KNN Regressor, Random Forest Regressor |

La Random Forest è un ensemble di tipo bagging e copre il requisito di ensemble della consegna.

## Risultati sul test (435 partite)

| Classificazione | Accuracy | ROC AUC |
| --- | --- | --- |
| Baseline | 0,572 | 0,500 |
| KNN (k = 201) | 0,572 | 0,507 |
| Logistic Regression (C = 10) | 0,549 | 0,515 |
| Random Forest (profondità 3) | 0,575 | 0,539 |

| Regressione, MAE in gol | Casa | Ospite |
| --- | --- | --- |
| Baseline (media) | 1,410 | 1,237 |
| KNN | 1,428 | 1,224 |
| Random Forest | 1,431 | 1,227 |

I modelli battono la baseline di pochissimo e prevedono quasi sempre la vittoria della squadra di casa; per i gol l'R² è ≤ 0. Il modello scelto in cross-validation (Logistic Regression) è il peggiore sul test: lo riportiamo senza cambiarlo, perché scegliere guardando il test non sarebbe corretto. Con la sola forma recente il segnale è debole (correlazioni con i target sotto 0,11).

Il notebook chiude con un esempio pratico sulla giornata del 14.11.2026: probabilità di vittoria e gol attesi per ogni partita.

## Limitazioni

- Dati fermi al 13.11.2026.
- La forma nelle ultime 5 partite non misura la forza di una squadra a lungo termine; mancano portieri, infortuni e quote.
- Le vittorie includono supplementari e rigori, i gol solo i 60 minuti.
- Il test ha 435 partite: le differenze tra i modelli non sono statisticamente significative.

## Riferimenti

- [Swiss Ice Hockey Federation (SIHF)](https://www.sihf.ch/)
- [SportsDataverse Python](https://github.com/sportsdataverse/sportsdataverse-py)
- [scikit-learn](https://scikit-learn.org/)
