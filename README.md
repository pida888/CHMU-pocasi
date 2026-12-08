# ČHMÚ Počasí

![Python](https://img.shields.io/badge/Python-3.11+-e89b8f?style=flat-square&labelColor=130c0b) ![Source](https://img.shields.io/badge/Data-ČHMÚ-e89b8f?style=flat-square&labelColor=130c0b)

Skript pro stahování aktuálních dat o počasí a meteorologických výstrah z ČHMÚ do strukturovaného výstupu (JSON / text) pro další automatizace nebo widgety.

## Co to dělá

- Získává aktuální teplotu, srážky a vítr pro zvolenou obec / ORP.
- Filtruje aktivní výstrahy ČHMÚ podle regionu.
- Výstup je připravený pro napojení na MacroDroid, KLWP nebo Telegram.

## Instalace a spuštění

```bash
git clone https://github.com/pida888/chmu-pocasi.git
cd chmu-pocasi
pip install -r requirements.txt
python main.py
```

## Konfigurace

| Proměnná | Popis | Příklad |
| :--- | :--- | :--- |
| `LOCATION` | Název obce nebo kód ORP | `Holice` |
| `OUTPUT_FORMAT` | Formát výstupu (`json` nebo `text`) | `json` |
