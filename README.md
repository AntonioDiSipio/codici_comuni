# 🇮🇹 Codici Belfiore e ISTAT dei Comuni Italiani (Auto-Update)

Repository per la mappatura e la consultazione sempre aggiornata dei dati amministrativi, ISTAT e dei **Codici Belfiore (Catastali)** dei Comuni d'Italia.

I dati vengono estratti automaticamente dalla fonte ufficiale **ISTAT** (permalink in formato Excel) tramite uno script Python e mantenuti sincronizzati settimanalmente attraverso un workflow di **GitHub Actions**.

---

## 📅 Automazione e Fonte Dati

* **Frequenza di aggiornamento:** Ogni lunedì alle 04:00 UTC (tramite GitHub Actions `cron`).
* **Esecuzione manuale:** Abilitata tramite il pulsante `workflow_dispatch` nella scheda Actions.
* **Pagina Ufficiale ISTAT:** [ISTAT - Codici delle unità amministrative](https://www.istat.it/it/archivio/6777)
* **Permalink Diretto File XLSX:** `https://www.istat.it/storage/codici-unita-amministrative/Elenco-comuni-italiani.xlsx`

---

## 📁 File Generati nel Repository

All'interno del repository sono disponibili due formati per la massima interoperabilità:

1. **`comuni_belfiore.json`**: Formato JSON strutturato, ideale per web app, API, script JavaScript o Python.
2. **`comuni_belfiore.csv`**: Formato CSV (codifica UTF-8), pronto per l'importazione in database (PostgreSQL/PostGIS, SQLite, MySQL) o software GIS (QGIS, ArcGIS).

---

## 🛠️ Struttura Dati

Ogni record contiene i seguenti campi:

```json
{
  "codice_belfiore": "A001",
  "nome": "Abano Terme",
  "provincia": "PD",
  "regione": "Veneto",
  "codice_istat": "028001"
}
```

---

## 📄 Licenza

Il codice di questo repository è distribuito con licenza **GNU General Public License v3.0 (GPL-3.0)** — vedi il file [`LICENSE`](LICENSE) per i dettagli.

I dati originali dei comuni italiani sono estratti dalla fonte ufficiale **ISTAT** e sono soggetti alla relativa licenza open data ([CC BY](https://www.istat.it/it/note-legali)).

---

## ⚠️ Disclaimer

I dati e i file presenti in questo repository sono forniti **"così come sono" (*as is*)**, a mero scopo informativo e senza alcuna garanzia, esplicita o implicita, di esattezza, completezza, aggiornamento o idoneità a uno scopo specifico.

Sebbene i dati vengano estratti automaticamente dalla fonte ufficiale ISTAT, l'autore e i contributori non assumono alcuna responsabilità per eventuali errori, omissioni, ritardi di aggiornamento o malfunzionamenti derivanti dalla fonte originale o dal processo di elaborazione automatica, né per eventuali danni diretti o indiretti causati dall'utilizzo dei file o degli script contenuti nel repository.

Per utilizzi ufficiali, legali, fiscali o amministrativi si raccomanda di verificare sempre i dati direttamente sui portali istituzionali ufficiali (**ISTAT** e **Agenzia delle Entrate**).

_Ultimo controllo automatico: 2026-12-07 14:33:19 UTC_
