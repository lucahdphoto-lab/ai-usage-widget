# 📱 PROGETTO: WIDGET (AI Usage Widget)

## 📌 Panoramica del Progetto
**WIDGET (AI Usage Widget)** è un widget web autonomo e leggero progettato per monitorare le finestre di utilizzo **5 ore** e **settimanali (7 giorni)** dei principali assistenti AI:
- **Gemini** (`gemini.google.com`)
- **Grok** (`grok.com`)
- **Meta AI** (`meta.ai`)

Include barre di avanzamento con avviso cromatico sopra l'85%, controlli rapidi (`−` / `+`, slider), preset istantanei (`25%`, `50%`, `75%`, `90%`), countdown in tempo reale fino al reset, impostazione personalizzata della data/ora di reset e pulsanti di azzeramento singolo o globale. È ottimizzato per essere aperto su **iPhone** tramite Safari e salvato sulla schermata Home.

---

## 🌐 Link e Riferimenti Ufficiali
- **Applicazione Online (GitHub Pages):** [https://lucahdphoto-lab.github.io/ai-usage-widget/](https://lucahdphoto-lab.github.io/ai-usage-widget/)
- **Repository GitHub:** [https://github.com/lucahdphoto-lab/ai-usage-widget](https://github.com/lucahdphoto-lab/ai-usage-widget)

---

## 🛠️ Stack Tecnologico & Struttura
- **Frontend:** HTML5, CSS3, JavaScript vanilla (file unico autonomo, zero dipendenze esterne).
- **Persistenza Dati:** `localStorage` del browser (chiave `ai_usage_widget_v3_5h_wk`).
- **Hosting:** GitHub Pages (deploy statico da branch `main`, cartella `/ (root)`, con `.nojekyll`).

```text
widget/
├── GEMINI.md       # Regole e documentazione di progetto per Antigravity
├── README.md       # Guida utente e comandi principali
├── .gitignore      # Esclusioni Git
├── .nojekyll       # Disabilita Jekyll su GitHub Pages
└── index.html      # Applicazione completa (HTML + CSS + JS)
```

---

## 🚀 Comandi Principali
- **Anteprima locale:**
  ```bash
  python3 -m http.server 8080
  # Apre su http://localhost:8080
  ```
- **Deploy su GitHub Pages:**
  ```bash
  git add .
  git commit -m "messaggio"
  git push origin main
  # Pubblica automaticamente la nuova versione su GitHub Pages (main / root)
  ```

---

## 🔒 Privacy & Dati Locali
- Nessun dato utente (percentuali d'uso, orari di reset o impostazioni) viene inviato a server esterni o salvato su GitHub.
- Tutte le informazioni restano esclusivamente nel `localStorage` locale di ciascun dispositivo e browser che apre il widget.

---

## 📋 Regola Obbligatoria di Chiusura Risposte
Al termine di qualsiasi richiesta, sviluppo, correzione bug o modifica su questo progetto, concludere **SEMPRE** la risposta con la sezione:

### 🌐 Deploy di Produzione Verificato
- **Programma:** WIDGET (AI Usage Widget)
- **Versione:** [Release attuale, es. v1.0]
- **Applicazione Online:** [https://lucahdphoto-lab.github.io/ai-usage-widget/](https://lucahdphoto-lab.github.io/ai-usage-widget/)
- **Repository GitHub:** [https://github.com/lucahdphoto-lab/ai-usage-widget](https://github.com/lucahdphoto-lab/ai-usage-widget) (con hash commit)
- **Verifica & Stato:** [Verifica risposta HTTP 200 OK e build GitHub Pages]
