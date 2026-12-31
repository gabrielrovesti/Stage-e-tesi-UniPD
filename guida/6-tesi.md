# 6. Tesi

[Indice](../README.md) · Precedente: [Domanda di laurea](5-domanda-di-laurea.md) · Successiva: [Discussione e proclamazione](7-discussione-e-proclamazione.md)

*Verificato il 31/12/2026.*

La tesi è la relazione finale dello stage: racconta il problema, le scelte fatte e i risultati. Le indicazioni del tuo relatore vengono prima di qualsiasi consiglio qui sotto.

## Con cosa scriverla

- [Template LaTeX FIUP](https://github.com/FIUP/Thesis-template), il più usato
- [Template Pandoc FIUP](https://github.com/FIUP/pandoc-thesis-template)
- Word, se preferisci

Problemi con bibliografia, glossario o compilazione? Vedi i [consigli LaTeX](../Tesi/README.md).

**Esempi:** [la mia tesi](../Tesi/Tesi%20Gabriel%20Rovesti.pdf), [altre tesi](../Tesi/Tesi%20di%20esempio%20Sync%20Lab/), l'[archivio su SIAGAS](https://siagas.math.unipd.it/siagas/visione_tesi.php). Usali per la struttura: l'Ateneo ha strumenti antiplagio.

## Struttura e lunghezza

Una struttura tipica: azienda e contesto, progetto di stage, tecnologie, analisi e progettazione, realizzazione, verifica, conclusioni.

Non risulta una lunghezza obbligatoria. Come riferimento pratico: minimo 45-50 pagine, spesso 75-80. La mia ne ha circa 90 e il PDF completo pesa meno di 15 MB, ben sotto il limite.

## Checklist

**Frontespizio**
- [ ] "Dipartimento di Matematica «Tullio Levi-Civita»" e "Corso di Laurea in Informatica", senza "Triennale"
- [ ] Titolo **identico** a quello della domanda di laurea

**Contenuto**
- [ ] Ogni figura e tabella ha una didascalia ed è citata nel testo
- [ ] Le immagini non tue hanno la fonte
- [ ] Nessun dato riservato dell'azienda e nessun dato personale: la tesi può diventare pubblica
- [ ] Ortografia ricontrollata

**Accessibilità**
- [ ] Titoli strutturati e indice cliccabile
- [ ] Testo alternativo per le immagini
- [ ] Buon contrasto; nessuna informazione affidata solo al colore

## Caricarla su Uniweb

**Scadenza:** ore 12:00 del lunedì della settimana prima di quella di laurea.

| Requisito | Valore |
|---|---|
| Formato | PDF/A |
| Dimensione | Massimo 40 MB |
| Nome del file | `Cognome_Nome.pdf` |
| Nome dell'allegato | `Cognome_Nome` |

1. Ottieni l'**ok del relatore** sul testo definitivo.
2. Su Uniweb, in "Conseguimento titolo", scegli **Completamento tesi**.
3. Controlla abstract e modalità di consultazione, poi carica il file.
4. **Avvisa il relatore**, che deve approvarlo.

Dopo la conferma non puoi sostituire il file. Se c'è un errore e il relatore non ha ancora approvato, può rifiutarlo e farti ricaricare; se ha già approvato, contatta la segreteria didattica.

### Chi potrà leggerla?

| Modalità | Su [thesis.unipd.it](https://thesis.unipd.it/) |
|---|---|
| Libera consultazione | Testo completo |
| Riservato | Solo titolo, parole chiave, abstract e relatore |
| Non inviata | Nulla |

L'embargo esiste solo per alcuni corsi. Se l'azienda ha vincoli di riservatezza, parlane prima con il relatore.

### Creare e controllare il PDF/A

- **LaTeX**: il template FIUP lo genera; i metadati si impostano in `tesi-config.tex`.
- **Word**: *File > Esporta > Crea PDF/XPS > Opzioni*, poi "Conforme a PDF/A" e "Crea segnalibri usando: Intestazioni".

  ![Opzioni PDF di Word con la casella "Conforme a PDF/A" selezionata](img/word-pdfa.png)

- **Controllo**: [veraPDF](https://demo.verapdf.org/). È un servizio esterno: se la tesi è riservata, usa la [versione da installare](https://verapdf.org/).
- **Guida ufficiale**: "Istruzioni per produrre un documento PDF/A accessibile" in [Manuali Uniweb](https://www.unipd.it/manuali-uniweb).

Comprimere il PDF con Ghostscript può fargli perdere la conformità PDF/A: su Uniweb carica l'originale.
