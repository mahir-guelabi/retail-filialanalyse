# Filialanalyse einer Handelskette 🏬

> Management-Analyse einer US-Handelskette mit 30 Filialen (2024–2025): Welche Filialen, Sortimente und Aktionen treiben Umsatz und Marge – und wo verliert das Unternehmen Geld?

## 📊 Projektübersicht

**Problemstellung:**
Eine Handelskette mit 30 Filialen, 6 Warenkategorien und rund 49 Mio. $ Bruttoumsatz steuert ihr Geschäft bisher ohne systematische Datenanalyse. Die Geschäftsführung braucht belastbare Antworten darauf, wo Umsatz und Marge entstehen und wo sie verloren gehen.

**Ziel:**
Datenbasierte Entscheidungsgrundlagen für die Geschäftsführung schaffen. Das Projekt beantwortet folgende Geschäftsfragen:

1. **Filialperformance:** Welche Filialen tragen die Kette, welche bremsen sie?
2. **Sortiment & Marge:** Mit welchen Kategorien und Artikeln wird wirklich Geld verdient?
3. **Rabatte:** Wie viel Ertrag kosten Rabatte – und lohnen sie sich?
4. **Saisonalität & Planung:** Wann werden Personal und Ware gebraucht?
5. **Retouren:** Wo geht nach dem Kauf Umsatz verloren?

**Methoden:**
Datenaufbereitung und Kennzahlenberechnung mit Python (pandas), SQL-Analysen mit DuckDB, Visualisierung mit matplotlib/seaborn, Management-Dashboard mit Power BI.

## 💡 Zentrale Ergebnisse

### 1. Filialperformance – Frequenz entscheidet, nicht Verkaufsleistung
- Drei klar getrennte Filialgruppen: 6 große (Ø 2,86 Mio. USD), 12 mittlere (Ø 1,58 Mio. USD), 12 kleine Filialen (Ø 0,87 Mio. USD).
- Großfilialen haben **327 % der Transaktionen** einer kleinen Filiale – bei **identischem Durchschnittsbon (≈ 81 $)** und identischer Marge (≈ 55 %).
- Wachstum 2024 → 2025: **+5,5 %**, unabhängig von der Filialgröße. Spanne von +9,8 % (Baltimore) bis −0,1 % (Miami – einzige schrumpfende Filiale).

![Nettoumsatz je Filiale](reports/figures/01_umsatz_je_filiale.png)

➡️ **Empfehlung:** Kleine Filialen über Standort, Sichtbarkeit und lokales Marketing stärken statt über Preis oder Verkaufsschulungen. Miami gezielt prüfen.

### 2. Sortiment & Marge – Umsatz und Ertrag laufen auseinander
- **Footwear** bringt 30,7 % des Umsatzes, aber nur 27,0 % des Rohertrags (Marge 48,7 %).
- **Beauty, Accessories, Home Goods** haben 64–68 % Marge, aber zusammen nur rund 20 % Umsatzanteil.
- **Wireless Earbuds:** 2,5 Mio. $ Umsatz bei der niedrigsten Marge im Sortiment (41,7 %).

![Umsatz-Marge-Matrix der Artikel](reports/figures/02_umsatz_marge_matrix.png)

➡️ **Empfehlung:** Umsatzmix in Richtung margenstarker Kategorien verschieben (Platzierung, Cross-Selling, Bundles), Einkaufspreise der Volumenbringer nachverhandeln.

### 3. Rabatte – größter Hebel des Projekts
- **2,67 Mio. $ Rabatt** in zwei Jahren = **10,3 % des Rohertrags**.
- Rabatte werden nach dem Gießkannenprinzip vergeben: in allen Kategorien und Filialen nahezu identisch (≈ ein Drittel der Positionen, ≈ 16,5 % Nachlass).
- **Kein messbarer Mehrabsatz:** Bei gleicher Bongröße ist die Stückzahl mit und ohne Rabatt identisch, der Rohertrag je Bon liegt aber 9–14 $ niedriger. Der scheinbar größere Warenkorb rabattierter Bons ist ein statistisches Artefakt.

![Rohertrag je Bon mit und ohne Rabatt](reports/figures/03_rabatt_rohertrag_je_bon.png)

➡️ **Empfehlung:** Rabatte gezielt und an Bedingungen geknüpft einsetzen (z. B. Bundle- oder Mengenrabatte). Eine Halbierung würde rechnerisch rund 1,3 Mio. $ Rohertrag sichern – vorher per Filialtest absichern.

### 4. Saisonalität & Planung – stabiles, planbares Muster
- Dezember bringt **12,0 %** des Jahresumsatzes, Januar nur **6,4 %**.
- Freitag bis Sonntag erwirtschaften **54 %** des Wochenumsatzes; Kernzeit 12–16 Uhr.
- Faktor 6 zwischen Spitzenstunde (Samstag 14 Uhr) und schwächster Stunde (werktags 19 Uhr).
- **Super Saturday** (letzter Samstag vor Weihnachten) ist mit dem 4,5-fachen Umsatz der stärkste Tag – deutlich vor Black Friday (2,8-fach). Cyber Monday bringt im Laden nichts (0,99).

![Heatmap Umsatz nach Wochentag und Uhrzeit](reports/figures/04_heatmap_wochentag_stunde.png)

➡️ **Empfehlung:** Personaleinsatz an der Wochentag-Stunden-Heatmap ausrichten, Super Saturday als höchste Planungsstufe behandeln. Hinweis: Die Stundenwerte sind wegen des synthetischen Datensatzes ein Richtwert (siehe Datenqualität).

### 5. Retouren – kein vorrangiges Handlungsfeld
- Retourenquote **0,80 %**, verlorener Rohertrag rund 229.000 $ – weniger als ein Zehntel der Rabattkosten.
- Keine auffällige Kategorie oder Filiale; einziges Muster: Dezember mit fast doppelter Quote (1,24 %).

➡️ **Empfehlung:** Retourenkapazität Ende Dezember bis Mitte Januar einplanen; prüfen, ob rabattierte Ware zum vollen Preis erstattet wird.

### Priorisierung für die Geschäftsführung
| Priorität | Handlungsfeld | Hebel |
|---|---|---|
| 1 | Rabattsteuerung | bis zu ~1,3 Mio. $ Rohertrag in 2 Jahren |
| 2 | Sortimentsmix & Einkauf | Margenverbesserung bei Volumenbringern |
| 3 | Personalplanung | Stunden von schwachen in starke Zeitfenster verlagern |
| 4 | Frequenz kleiner Filialen | Standort- und Marketingmaßnahmen |
| 5 | Retouren | Prozessprüfung, saisonale Kapazität |

## 🔍 Datenqualität

Da der Datensatz synthetisch ist, wurde er vor der Analyse systematisch geprüft (Notebook 01): Duplikate, Rechenlogik aller Beträge, Wertebereiche, Stammdaten, Bonstruktur sowie Zeit- und Kundenlogik. Ergebnis: keine Zeile musste entfernt werden. Bekannte Eigenschaften des Generators, die bei der Interpretation berücksichtigt wurden:

- Alle Filialen sind auf die Zeitzone CST gebucht.
- Kunden kaufen im Schnitt in 8 verschiedenen Filialen ein – Kundenanalysen wurden deshalb nicht durchgeführt.
- Auffällige Uhrzeitmuster (gleichverteilte Minuten, Delle um 10 Uhr) – stundenbasierte Aussagen sind ein Richtwert.
- Retouren sind nicht dem Originalkauf zuordenbar.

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
1. `notebooks/01_datenaufbereitung.ipynb` – Laden, Prüfen, Aufbereiten, Speichern als Parquet
2. `notebooks/02_filialperformance.ipynb`
3. `notebooks/03_sortiment_marge.ipynb`
4. `notebooks/04_rabatte.ipynb`
5. `notebooks/05_saisonalitaet_planung.ipynb`
6. `notebooks/06_retouren.ipynb`

## 🛠️ Tools

Python · pandas · DuckDB (SQL) · matplotlib · seaborn · Power BI · Git · uv
