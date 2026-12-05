# Appunti di Inferenza Statistica

<p align="center">
  <a href="https://PiattaroJr.github.io/Appunti_Inferenza_Statistica/appunti_Inferenza.html">
    <img src="https://img.shields.io/badge/Apri%20gli%20appunti-Inferenza%20Statistica-1f3a5f?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Apri gli appunti">
  </a>
</p>

<p align="center">
  <a href="https://PiattaroJr.github.io/Appunti_Inferenza_Statistica/appunti_Inferenza.html">https:PiattaroJr.github.io/Appunti_Inferenza_Statistica/appunti_Inferenza.html</a>
</p>

Appunti interattivi del corso di Inferenza Statistica, scritti in R Markdown: formule dimostrate passo per passo, grafici ed esempi svolti con il codice R. Si leggono comodamente anche dal telefono.

## Contenuti

| Lezione | Argomento |
|:-:|:--|
| 1 | Variabili casuali multiple |
| 2 | Campioni casuali e distribuzioni campionarie |
| 3 | Teoria degli stimatori: proprietà |
| 4 | Metodi di costruzione degli stimatori |
| 5 | Intervalli di confidenza |
| 6 | Test delle ipotesi |
| 7 | Test non parametrici |

## Come usarli

- Premi il pulsante qui sopra per aprire gli appunti nel browser.
- Dal telefono puoi aggiungerli alla schermata Home dal menu del browser, così si aprono come un'app.
- I tasti **Code** mostrano o nascondono il codice R; l'indice laterale permette di saltare tra le sezioni.
- Le formule vengono caricate da internet: senza connessione non si vedono.

## Struttura del repository

```
.
├── index.html               # appunti pubblicati (risultato del knit)
├── appunti_inferenza.Rmd    # file principale
├── style.css                # grafica
└── lezioni/                 # una lezione per file
    ├── lezione_1_inferenza.Rmd
    ├── ...
    └── lezione_7_inferenza.Rmd
```

## Come aggiornarli

1. Modifica il file `.Rmd` della lezione in `lezioni/`.
2. In RStudio, apri `appunti_inferenza.Rmd` e premi **Knit**: si genera `appunti_inferenza.html`.
3. Rinomina il file in `index.html` e sostituisci quello nel repository.
4. Fai commit: dopo circa un minuto la pagina pubblicata è aggiornata.

## Pubblicazione su GitHub Pages

*Settings → Pages → Deploy from a branch → `main` → cartella `/ (root)`.*

> **Nota.** Prima di pubblicare, sostituisci `TUO-UTENTE` con il tuo nome utente GitHub (e `appunti-inferenza` con il nome del repository, se diverso) nei due link all'inizio di questo file.

