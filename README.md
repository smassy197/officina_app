# Dashboard Docenti

Dashboard per la scuola secondaria di primo grado: sostituzioni, orientamento, progetti, uscite didattiche, promemoria riunioni, proposte per l'Open day, spot a comparsa e tema stagionale. Si può mostrare su LIM, PC e smartphone.

I dati stanno in un **Foglio Google**. La pagina è una **Web App di Google Apps Script**. Le mail partono da una seconda mini Web App, su un account Gmail separato.

Autore: Massimiliano Scarzella, 2027. Tutti i diritti riservati.

## Contenuto del repository

| File | A cosa serve |
|------|--------------|
| `Code.gs` | Script principale: legge e scrive il foglio, password, log, spot, musiche, proposte, backup |
| `index.html` | Pagina della dashboard (in Apps Script si chiama `index`) |
| `mail/Code.gs` | Mini Web App che invia le mail (notifica al sostituto e invio moduli) |

## Prima di usarla: cosa cambiare

Nel codice ci sono ancora i riferimenti della scuola originale. Vanno sostituiti:

1. `Code.gs`: la riga `const ID_FOGLIO = "..."` con l'ID del tuo foglio. L'ID è la parte lunga del link del foglio, tra `/d/` e `/edit`.
2. `index.html`: la riga `const SHEET_ID = "..."` con lo stesso ID (nella pagina non viene usato, ma va cambiato comunque).
3. `index.html`: il testo `Scuola Secondaria di Primo Grado — IC Li Punti` nell'intestazione.
4. `index.html`: l'elenco `timeSlots` con gli orari delle ore della tua scuola. Gli orari scritti nel foglio devono essere uguali a quelli dell'elenco.
5. `index.html`: l'elenco delle classi nel menu `filter-classe` (qui 1A-1E, 2A-2E, 3A-3G).
6. `mail/Code.gs`: i nomi dei mittenti (`Sostituzioni Scuola Secondaria`, `Modulistica Scuola Secondaria`).

Tieni il foglio **privato**: non condividerlo con "chiunque abbia il link".

## 1. Il foglio

1. Fai una copia del foglio modello (link di copia: _da inserire_).
2. La **prima scheda** contiene gli eventi. Le colonne sono:
   `ID, Data, Giorno, Ora / Fascia, Classe, Categoria, Docente Assente, Docente Sostituto, Docente, Docente 2, Dettaglio, Aula, Orario, Stato Presa Visione, Note`
   La colonna `Annullata` viene creata da sola alla prima riunione annullata.
3. Crea una scheda `Moduli`: colonna A = nome del modulo, colonna B = link. Serve al pulsante "Ricevi modulo".
4. Le schede `Log`, `Spot`, `Proposte` e `Musiche` vengono create da sole.
5. Le cartelle `Spot dashboard`, `Musiche dashboard` e `Backup dashboard` vengono create da sole nel Drive dell'account che usa lo script.

## 2. Lo script principale

1. Dal foglio vai in **Estensioni → Apps Script**.
2. Incolla `Code.gs` e crea un file HTML chiamato `index` con il contenuto di `index.html`.
3. In **Impostazioni progetto → Proprietà script** crea:

| Proprietà | Valore |
|-----------|--------|
| `PASSWORD_EVENTI` | La password per inserire, modificare ed eliminare eventi e per entrare in Impostazioni |
| `CHIAVE_MAIL` | Una chiave segreta lunga, uguale a `CHIAVE` dello script mail |
| `URL_MAIL` | Il link `/exec` della mini Web App delle mail (vedi sotto) |

Le altre proprietà (`SCADENZA_PROPOSTE`, `OPENDAY_PROPOSTE_ATTIVO`, `TEMA_NATALE`, `BANDA_ATTIVA`) si creano da sole dalla pagina Impostazioni.

4. Esegui una volta la funzione `provaPermessi` e poi `provaDrive`, per autorizzare l'accesso a Internet e a Drive.
5. Esegui una volta `creaAttivatoreBackup`: attiva il backup giornaliero del foglio, con 14 copie conservate.
6. **Distribuisci → Nuova distribuzione → App web**: esegui come **te stesso**, accesso a **chiunque**. Il link `/exec` è quello da dare ai colleghi (o da incorporare in Google Sites).

Quando modifichi il codice, aggiorna la distribuzione esistente con **Nuova versione**, così il link `/exec` non cambia.

## 3. Lo script delle mail

Serve a inviare le mail da un account Gmail dedicato, diverso dal tuo.

1. Con l'account Gmail mittente vai su script.google.com e crea un nuovo progetto.
2. Incolla `mail/Code.gs`.
3. In **Proprietà script** crea `CHIAVE` con lo stesso valore di `CHIAVE_MAIL` dello script principale.
4. **Distribuisci → App web**: esegui come te stesso, accesso a **chiunque**.
5. Copia il link `/exec` e mettilo in `URL_MAIL` nello script principale.

## Note

- Per cambiare la grafica o aggiungere funzioni, modifica `index.html`. Per i dati e la logica, modifica `Code.gs`.
- Le password e le chiavi non sono nel codice: stanno solo nelle Proprietà script.
- La cache dei dati dura 90 secondi: dopo una modifica diretta al foglio la pagina può metterci un po' ad aggiornarsi.