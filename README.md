# TD Stonati per Windows e Mac

<img src="screenshots/icona.png" alt="" width="96" align="right">

**Il karaoke sul computer: basi MIDI e KAR con i suoni di una vera tastiera, testo che si colora mentre canti, a tutto schermo sulla TV.** Si collega a una cassa con i microfoni e via. Niente abbonamenti, niente cloud: funziona anche senza Internet.

[**Scarica l'ultima versione**](../../releases/latest) · Windows 10 e 11 a 64 bit · Mac con processore Apple e Mac Intel · 7 giorni di prova

![La finestra principale](screenshots/principale.png)

## Cosa fa

- **Suona le tue basi.** File `.mid`, `.midi` e `.kar` con un banco di suoni completo già incluso: pianoforte, batteria, archi, fiati, tutti gli strumenti General MIDI.
- **Mette in ordine la libreria da solo.** Scegli la cartella delle basi e TD Stonati legge anche le sottocartelle, dividendo i brani per artista e album. Le scansioni dopo la prima rileggono solo i file nuovi, e i brani che non vuoi li togli uno per uno o svuoti tutto.
- **Mostra il testo a tempo.** La riga in corso si colora sillaba per sillaba e sotto compare quella successiva, così chi canta non si perde.
- **Porta il testo sulla TV.** Una finestra apposta, che sposti sul secondo schermo e metti a tutto schermo con un tasto. La libreria resta sul computer.
- **Colora i duetti.** Cantante 1, Cantante 2 e parti insieme, ognuna con il suo colore e il suo nome sopra la riga.
- **Si adatta ai tuoi gusti.** Tema chiaro o scuro, colore del programma, colori, carattere, dimensione e ombra del testo si cambiano al volo.

## Come si collega

Collega l'uscita cuffie del computer all'ingresso **AUX** della cassa con un cavo jack 3,5. I microfoni restano collegati alla cassa, che li mescola con la base e aggiunge l'eco da sola. Se vuoi il testo grande per chi canta, collega anche la TV con un cavo HDMI.

Con il Bluetooth funziona lo stesso, ma la musica arriva con un po' di ritardo rispetto al testo: con il cavo è sempre a tempo.

## Il testo sulla TV

![Il testo a tutto schermo](screenshots/tv.png)

Premi **Apri la finestra del testo**, poi **Sposta su un altro schermo** finché non è sulla TV, poi **Tutto schermo**. Dalla tastiera: `F` per il tutto schermo, `S` per cambiare schermo, `Esc` per uscire.

## I duetti

| Cantante 1 | Cantante 2 |
| --- | --- |
| ![Tocca al cantante 1](screenshots/duetto-lui.png) | ![Tocca al cantante 2](screenshots/duetto-lei.png) |

Sopra ogni riga compare chi la canta, «Cantante 1», «Cantante 2» o «Insieme», nel colore della sua voce: chi deve entrare lo vede già dalla riga successiva. TD Stonati riconosce i duetti dalle indicazioni a inizio riga nel testo, come `[Lui]`, `[Lei]`, `[Insieme]`, `U:`, `D:`, e dai file che hanno il testo diviso su due tracce.

## Aspetto

![Aspetto](screenshots/impostazioni.png)

Da **Aspetto** scegli il tema, scuro, chiaro o come il sistema, e il colore del programma. Per il testo: colori del cantato, del testo da cantare, della riga successiva e dello sfondo, colori dei due cantanti dei duetti, carattere, dimensione e ombra intorno alle lettere. Ogni modifica si vede subito, anche sulla TV, e resta salvata.

![Il tema chiaro con un altro colore](screenshots/tema-chiaro.png)

## Installazione su Windows

1. Scarica `TD-Stonati-<versione>.msi` dalla pagina [Releases](../../releases/latest).
2. Aprilo e segui l'installazione: trovi TD Stonati nel menu Start e sul desktop.
3. Se Windows mostra l'avviso di SmartScreen: **Ulteriori informazioni**, poi **Esegui comunque**.

Gli aggiornamenti si installano sopra la versione precedente; libreria e impostazioni restano in `%LOCALAPPDATA%\TD Stonati`.

## Installazione su Mac

1. Scarica il file giusto: `TD-Stonati-<versione>-mac-AppleSilicon.dmg` per i Mac con processore Apple (M1 e successivi), `TD-Stonati-<versione>-mac-Intel.dmg` per i Mac Intel. Lo vedi in menu Apple, **Informazioni su questo Mac**.
2. Aprilo e trascina **TD Stonati** nella cartella **Applicazioni**.
3. Aprilo dalle Applicazioni. Se macOS dice che non può verificare lo sviluppatore: **Impostazioni di Sistema**, **Privacy e sicurezza**, in fondo alla pagina **Apri comunque**. Si fa una volta sola.

Per controllare che i file siano quelli pubblicati, confronta la loro impronta con i file `.sha256` allegati al rilascio:

```powershell
Get-FileHash -Algorithm SHA256 .\TD-Stonati-<versione>.msi
```

```bash
shasum -a 256 TD-Stonati-<versione>-mac-AppleSilicon.dmg
```

Nel rilascio c'è anche il **manuale** in PDF: collegamento, libreria, testo sulla TV, duetti, aspetto, licenza e domande frequenti.

## Prova e licenza

TD Stonati funziona per **7 giorni** senza licenza. Poi libreria, testi e impostazioni restano, ma per far partire i brani serve la licenza.

La licenza è legata al computer, Windows o Mac. Dalla finestra **Licenza** copi il codice d'installazione, lo mandi a [Tastiere Digitali](https://tastieredigitali.it) e ricevi una riga che inizia con `TDSN1.` da incollare nella stessa finestra.

![La licenza](screenshots/licenza.png)

## Domande frequenti

**Serve Internet?** No. Serve solo per scaricare il programma e, una volta al giorno se c'è, per aggiornare lo stato della licenza.

**Contiene delle canzoni?** No. Le basi le scegli tu: TD Stonati le suona e ne mostra il testo.

**Il testo non compare.** Il file non lo contiene: succede con molte basi MIDI «solo musica». Cerca la versione KAR dello stesso brano.

**I microfoni non si sentono.** Passano dalla cassa, non dal computer: controlla che la cassa sia accesa e il volume dei microfoni alzato.

**Posso usarlo in un locale?** Sì. I diritti sui brani suonati in pubblico, per esempio verso la SIAE, sono a carico di chi organizza la serata.

## Diritti

© Tastiere Digitali S.r.l.s. Tutti i diritti riservati. Non è consentito copiare, rivendere o distribuire il programma,
né aggirare o togliere il controllo della licenza. Le componenti di terzi e le loro licenze, compreso il banco di suoni
GeneralUser GS, sono in [`TERZE-PARTI.txt`](TERZE-PARTI.txt).

Tastiere Digitali S.r.l.s. — Via Latina 276, 00179 Roma — P.IVA 17462291000 — [tastieredigitali.it](https://tastieredigitali.it)
