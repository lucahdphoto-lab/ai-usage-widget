# 📱 AI Usage Widget (5h & Settimanale)

Widget web autonomo per tenere sotto controllo il consumo dei limiti **5 ore** e **settimanali (7 giorni)** di **Gemini**, **Grok** e **Meta AI**, con countdown live e salvataggio interamente locale nel browser.

## 🌐 Link Online
- **App su GitHub Pages:** [https://lucahdphoto-lab.github.io/ai-usage-widget/](https://lucahdphoto-lab.github.io/ai-usage-widget/)
- **Repository GitHub:** [https://github.com/lucahdphoto-lab/ai-usage-widget](https://github.com/lucahdphoto-lab/ai-usage-widget)

## ✨ Funzionalità
- **3 modelli integrati** con link diretto: Gemini, Grok e Meta AI.
- **Doppia finestra per ogni modello:** Finestra **5 ore** e Limite **Settimanale (7g)**.
- **Controlli rapidi:** slider continuo, pulsanti `−` / `+` da 5% e preset istantanei (`25%`, `50%`, `75%`, `90%`).
- **Avviso visivo:** la barra cambia colore automaticamente al raggiungimento dell'**85%**.
- **Countdown live al reset:** aggiornamento ogni secondo, personalizzazione della durata in ore (`Ore`), selezione manuale data/ora (`Reset`) e pulsanti `Azzera` / `Reset 5h` / `Reset 7g`.
- **Salvataggio privato locale:** tutti i dati restano nel `localStorage` del browser (`ai_usage_widget_v3_5h_wk`), senza backend né invio di dati a server esterni.

## 📲 Aggiungere alla Schermata Home su iPhone
1. Apri [https://lucahdphoto-lab.github.io/ai-usage-widget/](https://lucahdphoto-lab.github.io/ai-usage-widget/) in **Safari**.
2. Tocca l'icona **Condividi** in basso al centro.
3. Seleziona **Aggiungi a schermata Home**.

## 💻 Sviluppo Locale e Aggiornamenti
```bash
# Avvia un server statico locale
python3 -m http.server 8080
# Poi apri http://localhost:8080
```

Per pubblicare eventuali modifiche su GitHub Pages:
```bash
git add .
git commit -m "descrizione modifica"
git push origin main
```

Il file `.nojekyll` disabilita Jekyll su GitHub Pages garantendo un deploy statico rapido e diretto di `index.html`.
