# National League Analytics

Quanto si può prevedere prima di una partita di hockey? Usiamo i dati della National League svizzera per stimare chi vince e quanti gol segnano le due squadre nei 60 minuti regolamentari.

Progetto di Machine Learning di **Michea Colautti e Claudia Grigorean**, SUPSI DTI, classe I3B, anno accademico 2026/2027. Consegna il 18 dicembre 2026.

## Come eseguire il notebook

Apri [Consegna_Finale_National_League.ipynb](src/Consegna_Finale_National_League.ipynb) in VS Code con le estensioni **Python** e **Jupyter**. Puoi creare l'ambiente da terminale con Anaconda.

```bash
conda create -n sports_sihf python=3.12 pip -y
conda activate sports_sihf
python -m pip install pandas numpy scipy matplotlib scikit-learn ipykernel
python -m ipykernel install --user --name sports_sihf --display-name "Python (sports_sihf)"
```

Per visualizzare anche i grafici SHAP e UMAP, installa `shap` e `umap-learn` nello stesso ambiente.

Seleziona il kernel **Python (sports_sihf)** ed esegui le celle dall'alto verso il basso. Il notebook cerca i CSV in `national_league_data/` a partire dalla cartella di esecuzione, che deve quindi essere `src/`. Le tabelle e i grafici vengono mostrati nel notebook.

## Dati

I CSV si trovano in `src/national_league_data/`. Il calendario e i risultati provengono dalla Swiss Ice Hockey Federation (SIHF) e sono stati raccolti con SportsDataverse. I file coprono le stagioni dal 2021/22 al 2026/27, per quanto disponibile nel calendario salvato.

| File usato dal notebook | Contenuto |
| --- | --- |
| `matches.csv` | Calendario, squadre, stato delle partite, risultati e gol per periodo. |
| `ml_dataset.csv` | Una riga per partita con gli indicatori delle due squadre e, per le partite concluse, i risultati da prevedere. |

Nel dataset, `home` indica la squadra di casa e `away` quella ospite. Una cella vuota indica un dato mancante. I gol segnati e subiti nelle ultime cinque partite si riferiscono ai 60 minuti, mentre la quota di vittorie include supplementari e rigori. I tiri derivano dalla voce SIHF `SOG Total`, che comprende anche gli eventuali supplementari.

Per il significato delle colonne e delle sigle SIHF, consulta la [guida ai CSV](docs/Guida_dataset_National_League_SIHF.pdf).

## Come facciamo le previsioni

Prima di ogni partita guardiamo la forma nelle ultime cinque gare, il riposo e la forza relativa delle squadre misurata con il rating Elo. Aggiorniamo il rating dopo aver calcolato le stime per tutte le partite della giornata, così ogni stima usa soltanto risultati già disponibili.

Confrontiamo i classificatori con due riferimenti semplici, la frequenza storica delle vittorie in casa e la probabilità ricavata direttamente dall'Elo. Per i gol proviamo Ridge, Poisson, Random Forest e una media delle loro previsioni. Teniamo il 20% delle giornate più recenti per il test e usiamo le giornate precedenti per scegliere gli iperparametri con una validazione in ordine cronologico.

Alla fine riaddestriamo i modelli su tutte le partite concluse e li applichiamo alla prima giornata ancora da giocare nel calendario salvato. Il notebook mostra le probabilità di vittoria, i gol attesi e il punteggio più probabile nei tempi regolamentari. Per analizzare una giornata più recente servono CSV aggiornati.

## Come leggere i risultati

Sul test, l'Elo puro ottiene la log loss più bassa per la vittoria finale. Per i gol, il miglioramento rispetto alla media storica è contenuto. Tiri, formazioni e statistiche dei portieri sono presenti per poche partite e rimangono fuori dai modelli.

La probabilità di vittoria comprende anche supplementari e rigori. La stima del punteggio riguarda i 60 minuti e si basa sui gol attesi delle due squadre. Anche il punteggio più probabile rappresenta uno solo dei tanti risultati possibili.

## Riferimenti

- [Swiss Ice Hockey Federation (SIHF)](https://www.sihf.ch/)
- [SportsDataverse Python](https://github.com/sportsdataverse/sportsdataverse-py)
- [scikit-learn](https://scikit-learn.org/)
