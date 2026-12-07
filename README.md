# 🏥 Ambulant vor stationär: Auswirkungen auf das Spitalpersonal in der Schweiz

**Wie wirkt sich die zunehmende Ambulantisierung auf die Personalstruktur und die Bettenauslastung in Schweizer Spitälern aus?**

[![Präsentation](https://img.shields.io/badge/Präsentation-PDF-red)](docs/Presentation.pdf)
[![Vorstudie](https://img.shields.io/badge/Vorstudie-PDF-orange)](docs/Preliminary_Study.pdf)
![R](https://img.shields.io/badge/R-R%20Markdown-276DC3?logo=r&logoColor=white)
![Data](https://img.shields.io/badge/Daten-BFS%20Open%20Data-lightgrey)

*English summary: An R analysis of how the shift from inpatient to outpatient care affects staffing and bed occupancy in Swiss hospitals. It combines three public datasets from the Swiss Federal Statistical Office (staff, beds, cases; 2010–2024) at canton, hospital-type and year level and tests three hypotheses with Gamma and logistic GLMs. A random forest and ARIMA forecasts up to 2030 complement the analysis.*

![Stationäre Fälle vs. ambulante Patientenkontakte](img/case_trend.png)

---

## Hintergrund

Die Schweiz behandelt seit 2017 politisch gewollt mehr Fälle ambulant als stationär. Mit der Einführung von **TARDOC** stellt sich die Frage, welche Folgen das für das Spitalpersonal hat. Historische Daten zeigen, wie sich die Personalressourcen schon vor der Reform verändert haben.

## Hypothesen und Ergebnisse

| | Hypothese | Modell | Ergebnis |
|---|---|---|---|
| **H1** | Höherer ambulanter Anteil → weniger Spitalpersonal | Gamma-GLM (Log-Link), je für Pflege, Ärzteschaft und Administration | ✅ **Gestützt.** Beide Fallarten erhöhen den Personalbedarf, ambulante Kontakte aber deutlich schwächer als stationäre Fälle. Bei gleichem Gesamtvolumen senkt die Verlagerung also den Personalbedarf. Die Modelle erklären 71–76 % der Devianz. |
| **H2** | Höherer ambulanter Anteil → höherer Anteil spezialisierter Fachkräfte | Logistisches GLM (Anteile) | ❌ Keine signifikanten Effekte |
| **H3** | Höherer ambulanter Anteil → tiefere Bettenauslastung | Logistisches GLM mit Kantons-Fixed-Effects | ❌ Nicht signifikant (p > 0.05) |

![Gamma-GLM: Vergleich der Personalressourcen](img/model_summary.png)

**Zusätzlich:**
- **Random Forest:** Spitaltyp und das Volumen stationärer Fälle sind die stärksten Prädiktoren für den Pflegebedarf.
- **ARIMA-Prognose bis 2030:** Die Vollzeitäquivalente steigen weiter. Ein Strukturbruch durch TARDOC 2026 ist allerdings zu erwarten; die Prognose ist daher mit Vorsicht zu lesen.

## Daten

Drei öffentliche Datensätze des **Bundesamts für Statistik (BFS)**, Krankenhausstatistik:

| Datei | Inhalt | Quelle |
|---|---|---|
| `Data/DSHC_Funktionen.csv` | Personal nach Funktion, Spitaltyp und Kanton | [px-x-1404010100_103](https://www.pxweb.bfs.admin.ch/pxweb/de/px-x-1404010100_103/-/px-x-1404010100_103.px/) |
| `Data/Dataset Betten NEU.csv` | Betten, Bettenbelegung, Standorte nach Spitaltyp und Kanton | [px-x-1404010100_102](https://www.pxweb.bfs.admin.ch/pxweb/de/px-x-1404010100_102/-/px-x-1404010100_102.px/) |
| `Data/DSHC_Anz_Faelle_Patienten.csv` | Stationäre Fälle und ambulante Kontakte nach Spitaltyp, Kanton, Alter und Geschlecht | [px-x-1404010100_106](https://www.pxweb.bfs.admin.ch/pxweb/de/px-x-1404010100_106/-/px-x-1404010100_106.px/) |

Die Datensätze werden über **Kanton, Spitaltyp und Jahr** verknüpft.

**Limitationen:** Einige Kantone (z. B. Basel-Landschaft, Wallis) veröffentlichen das Personal nach Funktion aus Datenschutzgründen nicht. Die Patientenstatistik (ambulant) ist erst ab 2016 verfügbar.

## Vorgehen

1. **Datenaufbereitung:** Import mit `X` als NA, Bereinigung der BFS-Hierarchien (Grossregion/Kanton, Spitaltyp), Transformation ins Long-Format
2. **Explorative Analyse:** Ambulantisierungstrend, Top-10-Kantone, Entwicklung von Bettenkapazität und Personal, Deep Dive Kanton Bern
3. **Hypothesentests:** Gamma-GLMs mit erklärter Devianz, logistisches GLM, GLM mit Kantons-Effekten, Effektplots mit `ggeffects`
4. **Ergänzend:** Random Forest (Feature Importance), ARIMA-Forecast (`forecast::auto.arima`)

![Entwicklung des Spitalpersonals](img/personal_trend.png)

## Repository-Struktur

```
├── analysis.Rmd     # komplette Analyse (R Markdown)
├── analysis.html    # gerenderter Bericht (im Browser öffnen)
├── Data/            # BFS-Rohdaten
├── img/             # vom Skript erzeugte Grafiken
└── docs/            # Vorstudie und Abschlusspräsentation
```

## Reproduzieren

```r
install.packages(c("tidyverse", "stringi", "DT", "mgcv", "randomForest", "forecast",
                   "ggeffects", "scales", "lmtest", "sandwich", "lme4", "fixest",
                   "modelsummary", "webshot2"))
```

`analysis.Rmd` in RStudio öffnen, das Working Directory auf den Ordner des Skripts setzen und **Knit → HTML** ausführen. Die Grafiken in `img/` werden dabei neu erzeugt.

## Team

Pascal Ingold · Timon Reichmuth · Michael Nguyen

*Data Science in Healthcare, MSc Applied Information and Data Science, Hochschule Luzern (HSLU), 2026. Generative KI wurde unterstützend für Sprache, Übersetzung, Klärung statistischer Konzepte und Code-Debugging eingesetzt.*
