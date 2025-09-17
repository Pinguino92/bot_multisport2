# Multisport Bot con Download CSV da Google Drive (Edge > 0)

Questo bot:
- Legge automaticamente i CSV da `data/tennis`, `data/soccer`, `data/basketball`
- Scarica automaticamente i CSV da una cartella Google Drive usando `download_csv.py`
- Usa logiche di accuratezza avanzata (edge > 0, probabilità minime, filtro campione minimo)
- Invia pronostici via Telegram su eventi futuri (≥ 1h dall'inizio)
- Gira in background come worker su Render

## Setup
1. La cartella Google Drive è già configurata in `download_csv.py`.
2. Deploy su GitHub + Render come al solito.
3. Su Render, apri la **Shell** e lancia:
   ```bash
   python download_csv.py
   ```
4. I file CSV verranno scaricati e smistati automaticamente in `data/tennis`, `data/soccer`, `data/basketball`.
5. Avvia il bot (`python bot.py`) per ricevere i pronostici su Telegram.
