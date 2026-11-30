# Filialanalyse einer Handelskette 🏬

> Management-Analyse einer US-Handelskette mit 30 Filialen (2024–2025): Welche Filialen, Sortimente und Aktionen treiben Umsatz und Marge – und wo verliert das Unternehmen Geld?

## 📊 Projektübersicht

**Problemstellung:**
Eine Handelskette mit 30 Filialen, 6 Warenkategorien und rund 49 Mio. $ Bruttoumsatz steuert ihr Geschäft bisher ohne systematische Datenanalyse. Die Geschäftsführung braucht belastbare Antworten darauf, wo Umsatz und Marge entstehen und wo sie verloren gehen.

**Ziel:**
Datenbasierte Entscheidungsgrundlagen für die Geschäftsführung schaffen. Das Projekt beantwortet folgende Geschäftsfragen:

1. **Filialperformance:** Welche Filialen tragen die Kette, welche bremsen sie?
2. **Sortiment & Marge:** Mit welchen Kategorien und Artikeln wird wirklich Geld verdient?
3. **Rabatte:** Lohnen sich Aktionstage wie Black Friday – Umsatzplus gegen Margenverlust?
4. **Saisonalität & Planung:** Wann werden Personal und Ware gebraucht?
5. **Retouren:** Wo geht nach dem Kauf Umsatz verloren?

**Methoden:**
Datenaufbereitung und Kennzahlenberechnung mit Python (pandas), SQL-Analysen mit DuckDB, Visualisierung mit matplotlib/seaborn, Management-Dashboard mit Power BI.

## 📁 Datenquelle

Shubho, Owes Quruny (2026), „A Synthetic Multi-Store Retail Point-of-Sale Transaction Dataset in Square POS Export Format“, Mendeley Data, V1, doi: [10.17632/39xdjxgnmf.1](https://doi.org/10.17632/39xdjxgnmf.1)

- 970.838 Verkaufspositionen, 30 Filialen, 32 Artikel / 67 SKUs, 6 Kategorien
- Zeitraum: 01.01.2024 – 31.12.2025
- Lizenz: CC BY 4.0
- **Hinweis:** Der Datensatz ist vollständig synthetisch (simuliert) und enthält keine echten Geschäfts- oder Kundendaten. Er bildet die Struktur realer Kassensystem-Exporte (Square POS) nach. Der Schwerpunkt dieses Projekts liegt daher auf Analyse und Geschäftsentscheidungen, nicht auf Datenbereinigung.

## ⚙️ Setup

Repository klonen
```bash
git clone https://github.com/mahir-guelabi/retail-filialanalyse.git
cd retail-filialanalyse
```

Installiere [uv](https://docs.astral.sh/uv/) (falls noch nicht installiert) und synchronisiere die Abhängigkeiten
```bash
uv sync
```

Daten von der oben genannten Mendeley-Seite herunterladen und alle Dateien in `data/raw/retail_pos/` ablegen.

### Ausführung

Notebooks in dieser Reihenfolge ausführen:
1. notebooks/01_exploration.ipynb

## 🛠️ Tools

Python · pandas · DuckDB (SQL) · matplotlib · seaborn · Power BI · Git · uv
