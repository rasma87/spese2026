# Spese 2026 — regole per chi modifica l'app

L'app è un solo file, `index.html`, pubblicato su GitHub Pages dal branch `main`.
I dati dell'utente esistono SOLO nel localStorage del suo telefono: non c'è un server
e non c'è un'altra copia. Una modifica sbagliata li cancella per sempre.

## Mesi

`MONTHS[0]` = Giugno 2026, poi un mese dopo l'altro (7 = Gennaio 2027, 18 = Dicembre 2027…).
Nei dati ogni mese è la chiave con il suo indice; l'elenco arriva fino a Dicembre dell'anno
in corso (almeno il 2027) e si allunga da solo: i mesi nuovi si aggiungono, gli indici
esistenti non cambiano mai. `MONTH_YEARS[i]` dà l'anno; `monthLabel()` il nome con l'anno.

## Regole sui dati (obbligatorie)

1. **Non cambiare mai la chiave `spese2026` né il formato salvato.** Si possono solo
   AGGIUNGERE campi. Rinominare, spostare o eliminare un campo è vietato.
   Se un nuovo formato è indispensabile, `loadState()` deve continuare a leggere tutti
   i formati precedenti (vedi la migrazione da `spese2026b`).
2. **Non scartare mai ciò che non si conosce.** `loadState()` conserva in `S.extra`, nei
   mesi e in `cats` tutti i campi e le categorie sconosciuti, e `persist()` li riscrive.
   Rimuovere una categoria da `CATEGORIES` non deve far sparire le sue voci.
3. **Non toccare le chiavi di backup** `spese2026-backup-*`, `spese2026b`,
   `spese2026-illeggibile`: si possono solo leggere.
4. **Il backup all'avvio (`makeBackup` prima di `loadState`) deve restare la prima cosa
   eseguita**, prima di qualunque scrittura.
5. **Prima di ogni modifica dei dati chiamare `syncFromStorage()`**: con più finestre
   aperte, una copia vecchia non deve mai sovrascrivere dati più nuovi.
6. **Ogni salvataggio passa da `persist()`**, che scrive sia localStorage sia la memoria
   di riserva IndexedDB (db `spese2026`, store `dati`, chiave `main`) tramite
   `idbWriteMain()`. Motivo: Chrome scrive localStorage su disco fino a ~1 minuto dopo;
   se Android chiude l'app prima, le modifiche si perdono (dimostrato con chiusure
   forzate). Non scrivere mai `main` in IndexedDB con `idbPut` diretto.
7. **La revisione (`rev`) non torna mai indietro**: `persist()` usa
   `max(S.rev, revSeen) + 1`. All'avvio `chooseCopy()` decide tra localStorage e
   IndexedDB; la copia scartata, se più recente e con dati, va sempre tra le copie
   (`keepCopy` / backup `x`) e viene proposta all'utente. Mai buttare una copia più recente.
8. **All'avvio si aspetta la risposta di IndexedDB** prima di sbloccare l'app
   (`body.booting`). Se la lettura dà errore si riprova (`bootRead`); dopo 8 s si parte
   senza solo se le letture falliscono, altrimenti si continua ad aspettare mostrando il
   pulsante "Apri senza aspettare". Mai sbloccare da soli con la copia di localStorage
   mentre la memoria di riserva sta ancora rispondendo: potrebbe essere vecchia.
9. **La vista (mese, scheda, categorie aperte, scorrimento) è separata dai dati**: chiave
   `spese2026-vista` in sessionStorage (ogni azione) e, quando si lascia l'app, anche in
   localStorage e in IndexedDB (`vista`). Si ripristina se l'utente è uscito da meno di 2 ore
   (`VIEW_MAX_AGE`), altrimenti si riparte dal mese di oggi. Il mese non cambia mai da solo
   per assenze brevi. Non scrivere localStorage all'avvio (ritarda il salvataggio su disco).
10. **Registro eventi**: `logEv()` annota in IndexedDB (`log`, ultimi 200) avvii, uscite,
   ritorni, ripristini, avvisi. Finisce in "Copia questi dati": se l'utente segnala un
   problema, chiedere quel testo prima di fare ipotesi.

## Test di regressione

Gli script dei collaudi sono nella scratchpad della sessione (`confirm-*/`, `t*.mjs`,
`tkill*.mjs`): coprono chiusure forzate, più finestre, versione precedente aperta,
memoria di riserva lenta, localStorage svuotato/bloccato/rovinato, falsi allarmi.

## Prima di pubblicare su `main`

- Salvare con la versione ATTUALMENTE su `main` un insieme di dati realistico
  (saldo iniziale, entrate e voci in più mesi), poi caricare la nuova versione sulla
  stessa origine e verificare che tutti i valori siano ancora presenti e uguali.
- Verificare che nessun errore JavaScript compaia (pageerror) e che il file non contenga
  `<\/script>` o altri escape rotti.
- Chromium: `/opt/pw-browsers/chromium`; playwright-core: `/opt/node-tools/node_modules/playwright-core/index.mjs`
  (in ambienti più vecchi: `/opt/node22/lib/node_modules/playwright/node_modules/playwright-core/index.mjs`).
