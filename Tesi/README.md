# Tesi

La mia tesi triennale del 2023, *VerifiedMovies: il cinema in piena sicurezza con l'uso della blockchain*, basata sul [template FIUP](https://github.com/FIUP/Thesis-template). Per regole e scadenze vedi la [guida alla tesi](../guida/6-tesi.md).

- [Tesi Gabriel Rovesti.pdf](Tesi%20Gabriel%20Rovesti.pdf): versione compressa, comoda da leggere
- [tesi.pdf](tesi.pdf): versione completa
- [Tesi di esempio Sync Lab](Tesi%20di%20esempio%20Sync%20Lab/): tre tesi del 2020 svolte nella stessa azienda

Nei sorgenti: `config/tesi-config.tex` contiene titolo, autore e metadati PDF/A; `capitoli/` il testo; `appendice/` bibliografia e glossario; `script/` i comandi per Windows.

## Problemi comuni con LaTeX

**La bibliografia non appare.** Cita almeno una voce, per esempio `\cite{site:scrum}`, e ricompila. Se compaiono ancora voci cancellate, elimina `.bbl` e `.bcf` dalla cartella `build`, fai una piccola modifica al testo della tesi (non al `.bib`) e ricompila. I comandi `addtocategory` in `tesi-config.tex` non sono indispensabili.

**Voglio citazioni numeriche.** In `config/packages.tex`:

```latex
\usepackage[backend=biber,style=numeric,hyperref,backref,defernumbers=true]{biblatex}
```

**Bibliografia o glossario non si aggiornano su Windows.** Usa `compile-bib.bat`, `compile-gloss.bat` o `compile-tesi.bat` in `script/`. Attenzione: `compile-tesi.bat` cancella **tutti i PDF** della cartella da cui lo lanci.

**Il PDF/A non viene generato.** Cancella i file `.xmpdata` e `.xmpi` e ricompila.

**Il PDF pesa troppo.** Con Ghostscript, dal prompt `cmd` (non PowerShell):

```bat
gswin64c -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 -dNOPAUSE -dQUIET -dBATCH -sOutputFile=tesi_compressa.pdf tesi.pdf
```

Il risultato può non essere più PDF/A: su Uniweb carica l'originale, fino a 40 MB.
