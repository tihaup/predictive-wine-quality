# 🍷 Predictive Wine Quality & Assortment Optimization

Dieses Repository enthält ein praxisnahes Data-Science-Projekt zur datengestützten Sortimentsoptimierung im Lebensmitteleinzelhandel (LEH). Ziel des Projekts ist es, die Qualität von Rotweinen anhand objektiver chemischer Parameter vorherzusagen, um den Einkaufsprozess effizienter zu gestalten.

---

## 📈 Projektübersicht & Business Case

Im Lebensmitteleinzelhandel ist die Auswahl der richtigen Lieferantenprodukte entscheidend für Umsatz und Kundenbindung. Traditionell basiert die Weinselektion auf subjektiven und zeitaufwändigen Verkostungen. 

**Die Lösung:** Dieses Projekt nutzt Machine Learning, um eine zweistufige, objektive Vorfilterung zu etablieren:
1. **Automatisches Screening:** Erkennung von Premium-Weinen ("Herausragend", Qualität $\ge 7$) direkt bei der Einreichung von Laborzertifikaten.
2. **Ressourcenoptimierung:** Teure Sommelier-Verkostungen werden gezielt nur noch für Weine mit hohem algorithmischen Potenzial eingesetzt.

---

## 📊 Datensatz & Methodik

Verwendet wurde der bekannte *UCI Wine Quality Dataset* (1.599 rote Weine) mit 11 physikalisch-chemischen Merkmalen (u. a. Alkoholgehalt, Säuregehalt, Sulfate, pH-Wert).

### Data Engineering & Modellierung:
* **Target Engineering:** Da die mittleren Qualitätsstufen (5 und 6) den volatilen Massenmarkt abbilden, wurde ein binärer Fokus auf die Identifikation der Premium-Klasse ($\ge 7$) gesetzt.
* **Klassenungleichgewicht:** Nur ca. 13,5 % der Weine im Datensatz sind als "Herausragend" klassifiziert. Dem wurde bei der Datenaufteilung durch einen **stratifizierten Train-Test-Split** Rechnung getragen.
* **Modell-Exploration:** Evaluiert wurden verschiedene Algorithmen (K-Nearest Neighbors, Multilayer Perceptron, Random Forest sowie ein Soft-Voting-Ensemble). Der **Random Forest** zeigte die stabilste Performance.

---

## 🏆 Modellergebnisse (Random Forest)

Da der Datensatz unbalanciert ist, wurde das Modell primär auf den **ROC-AUC-Wert** und die **Precision** der Premium-Klasse optimiert:

* **Gesamt-Accuracy:** ~94,4 %
* **ROC-AUC Score:** 0,955
* **Präzision (Premium-Weine):** ~93 %  
  *(Bedeutet: Wenn das Modell einen Wein als Premium einstufe, ist dieser in 93 % der Fälle tatsächlich herausragend. Das minimiert Fehllistungen im Einkauf.)*

---

## 💡 Wichtigste Erkenntnisse & Business-Nutzen

Durch die Analyse der *Feature Importance* konnten die wichtigsten Treiber für hohe Weinqualität identifiziert werden:
1. **Alkoholgehalt:** Der stärkste positive Prädiktor für hohe Qualitätsbewertungen.
2. **Flüchtige Säure (Volatile Acidity):** Ein hoher Anteil (Essignote) korreliert stark mit schlechten Bewertungen und dient als perfekter Ausschlussfaktor.
3. **Sulfate:** Ein gesunder Mindestanteil wirkt stabilisierend auf die Weinqualität.

### Strategische Handlungsempfehlung für den Einkauf:
* **Etablierung eines chemischen Mindestprofils:** Vorab-Filterung im Lieferantenportal für Weine mit: *Alkohol $\ge$ 11%*, *Flüchtige Säure < 0,45 g/dm³* und *Sulfate $\ge$ 0,65 g/dm³*.
* **Skalierbarkeit:** Das Modell ermöglicht es der Einkaufsabteilung, die Anzahl der zu verkostenden Weine um über 60 % zu reduzieren, ohne dabei Premium-Produkte zu übersehen.

---

## 🛠️ Verwendete Technologien

* **Sprache:** Python 3.x
* **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn
* **Modelle:** Random Forest Classifier, K-Neighbors Classifier, MLP Classifier, Voting Classifier

---

## 📂 Projektstruktur

* `wine_quality_analysis.ipynb` - Das vollständige Jupyter Notebook (Datenbereinigung, EDA, Modellierung, Evaluierung).
* `winequality-red.csv` - Der zugrundeliegende Datensatz.
* `Retail_Wine_Strategy_Presentation.pdf` - Die Management-Präsentation mit den Business-Handlungsempfehlungen.