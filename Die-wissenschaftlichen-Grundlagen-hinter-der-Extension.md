Willkommen im offiziellen Wiki von CheckGPT. Diese Seite dokumentiert die Methodik, mit der wir den Energieverbrauch eines (durchschnittlichen) Prompts von ChatGPT messen und in verständliche Alltagsmetriken übersetzen.

# 1. Berechnungsmethodik

Da Anbieter wie OpenAI keine Echtzeit-Daten über den Stromverbrauch ihrer Server bereitstellen, nutzt CheckGPT validierte Schätzwege, um Transparenz zu schaffen.

### A. Akademische Schätzung (Standard)

> 2,9 Wh pro Prompt

Check GPT berechnet den Energieverbrauch auf der Grundlage eines durchschnittlichen Wertes von 2,9 Wh Energie pro Prompt [[1]](#[1]), [[2]](#[2]). Die Größe von Anfragen und Antworten beeinflusst zwar den Energieverbrauch [[3]](#[3]), aber um diese Variablen zu bestimmen, wäre der Zugriff auf Benutzerabfragen notwendig. Um Sicherheits- und Datenschutzbedenken zu reduzieren, haben wir uns entschieden, Durchschnittswerte pro Anfrage zu verwenden. Ähnliche Methoden zur Ermittlung der CO<sub>2</sub>-Emissionen von LLMs auf Basis von Durchschnittswerten pro Anfrage sind gängige Praxis bei der Bewertung der Umweltauswirkungen von Modellen [[4]](#[4]), [[5]](#[5]). Selbst Studien, die zwischen verschiedenen Anfragetypen differenzieren, zeigen jedoch, dass die Textgenerierung und -zusammenfassung, die beiden für GPTFootprint relevanten Typen, einen vergleichbaren durchschnittlichen Energieverbrauch pro Anfrage aufweisen [[6]](#[6]).

**Weitere Schätzwerte:**
* **0,34 Wh:** Basierend auf einem Blogpost von OpenAI-CEO Sam Altman für eine durchschnittliche ChatGPT-Anfrage.
* **0,4 kWh:** Generierung von 100 Seiten Inhalt aus einem trainierten Modell mit dem vollständigen GPT-3 175B [[7]](#[7]).

### B. Akademische Berechnung
Diese Methode basiert auf akademischer Forschung zur Energieeffizienz von Large Language Models und orientiert sich an der EcoLogits-Methodik, die Modelle als Mixture-of-Experts (MoE) betrachtet und den Energieverbrauch tokenbasiert schätzt.

#### **Die Formel:**
Energieverbrauch pro Token:
energyPerToken = α × aktiveParameter + β

Gesamtenergie:
totalEnergy = Tokens × energyPerToken × PUE

#### **Parameter-Details:**
α (Alpha) = 8,91 × 10⁻⁵ Wh pro Token und Milliarde aktiver Parameter

β (Beta) = 1,43 × 10⁻³ Wh pro Token (Grundlast pro Token)

Aktive Parameter = ca. 60 Mrd.
 (Annahme: GPT-5-ähnliches MoE-Modell mit ~300 Mrd. Gesamtparametern, davon ~20 % aktiv)

PUE (Power Usage Effectiveness=Rechenzentrums-Effizienz) = 1,2
 (typischer Wert moderner Rechenzentren)

Token-Schätzung: 1 Token ≈ 4 Zeichen ≈ 0,75 Wörter

# 2. Alltagsvergleiche

Um die abstrakten Wattstunden (Wh) greifbar zu machen, rechnet die Extension den Verbrauch in bekannte Aktivitäten um:

| Aktivität | Schätzwert | Methodik | Quelle |
| :--- | :--- | :--- | :--- |
| 💡 **Glühbirne (60W)** | - | Entspricht der Laufzeit einer klassischen 60W Birne | [-] |
| 📱 **Smartphone-Ladung** | - | Kapazität eines Standard-Akkus | [-] |

Weitere Vergleichswerte, die z. B. in C0₂-Rechnern auftauchen:
- Wohnen
- Mobilitat
- Sonstiger Konsum
- Ernährung

Durchschnittlicher CO₂-Fußabdruck pro Person (Stand: 2025/2026): 10,4 Tonnen CO₂-Äquivalenten pro Jahr [[8]](#[8])

Um die CO₂-Emissionen zu berechnen, wird der spezifische CO₂-Emissionsfaktor für den deutschen Strommix verwendet. Dieser gibt an, wie viel CO₂ pro erzeugter Kilowattstunde Strom ausgestoßen wird. In Deutschland lag dieser Wert im Jahr 2024 bei durchschnittlich 363g CO₂ pro kWh [[9]](#[9]).

# 3. Wichtige Hinweise und Annahmen

* **Schätzcharakter**: Da die genauen Hardware-Spezifikationen unter Verschluss liegen, handelt es sich um mathematische Näherungswerte.
* **Durchschnittswerte**: Durch den Verzicht auf Text-Parsing (Privacy) kann es bei extrem kurzen oder extrem langen Nachrichten zu leichten Abweichungen von der Realität kommen.
* **Hardware-Annahme**: Moderne GPU-Cluster (z. B. NVIDIA H100-Klasse), hohe Parallelisierung, Batch-Inference

**Nicht enthalten**:
Training, Hardware-Herstellung („embodied energy“) und Endgeräte der Nutzer:innen

Der aktuell berechnete Energieverbrauch bezieht sich ausschließlich auf textbasierte Interaktionen (Prompts und Textausgaben). Nicht berücksichtigt werden derzeit: das Hochladen von Fotos oder Bildern die Analyse von Bildern (Vision-Modelle) das Generieren von Bildern Audio-, Video- oder Sprachfunktionen Dateiverarbeitung (z. B. PDFs, große Dokumente) 

Der Grund dafür ist, dass für multimodale Funktionen (insbesondere Bild- und Videoverarbeitung) keine belastbaren, öffentlich verfügbaren und modellübergreifend vergleichbaren Energiekennzahlen vorliegen. Eine Einbeziehung würde zusätzliche Annahmen erfordern und die Nachvollziehbarkeit der Berechnung verringern.

# 4. Diskussion

> **Vorschlag:** Tasks klassifizieren, möglich?

<img width="741" height="230" alt="image" src="https://github.com/user-attachments/assets/540051f6-cc05-405e-9bb9-87ae8b6a2959" /> <br/>
Art der Aufgabe korreliert stark mit den Emissionen [[6]](#[6]).

**Ergegbisse der Studie [[6]](#[6]):**
* **Bild schlägt Text:** Bild-Aufgaben verbrauchen massiv mehr Energie als Text-Aufgaben; Bildgenerierung ist der größte Verbraucher.
* **Generieren ist teuer:** Das Erzeugen neuer Inhalte (Generative AI) ist wesentlich energieintensiver als das bloße Einordnen von Daten (Klassifikation).
* **Ineffiziente Alleskönner:** Riesige Allzweck-Modelle für simple Aufgaben zu nutzen, verschwendet extrem viel Energie im Vergleich zu kleinen, spezialisierten Modellen.
* **Größe kostet:** Der CO₂-Ausstoß steigt direkt mit der Modellgröße (Parameter) und der Länge des generierten Textes.

**Bei Fragen-Antworten (QA) - ähnlich zu einer Websuche [[6]](#[6]):**
* **Spezialisiertes BERT-Modell:** 0,70g CO₂ pro 1.000 Anfragen
* **Allzweck-Modelle (Flan-T5 Base / BLOOMz):** ca. 2,36g CO₂ pro 1.000 Anfragen (ca. 3-mal mehr)

**Bei Text-Klassifizierung [[6]](#[6]):**
* **Spezialisiertes BERT-Modell:** 0,32g CO₂
* **Allzweck-Modelle:** 2,66g (Flan-T5-XL) bzw. 4,67g (BLOOMz-7B) (ca. 14-mal mehr)

<img width="809" height="606" alt="image" src="https://github.com/user-attachments/assets/7a25c2e3-44c1-4aad-8cf1-2fcc7f14e1ae" /> <br/>
Energieverbrauch in Wattstunden (Wh) für Llama2-70B bei unterschiedlichen Anforderungslängen, Frequenzen und Modellparallelität bei mittlerer Systemauslastung (2K Token pro Sekunde) [[10]](#[10]).

# 5. Fragen zum Datenschutz?
Ein Blick in die [Q&A](https://github.com/Gula1507/checkGPT/wiki/Privacy) lohnt sich oft! Nichts gefunden? Dann erstelle gerne ein [Issue](https://github.com/Gula1507/checkGPT/issues).

# 6. Quellen (APA)

> <a id="[1]"></a>[1] Iea. [n. d.]. Electricity 2024 – analysis. https://www.iea.org/reports/electricity-2024 <br/>
> <a id="[2]"></a>[2] Graves, N., Larrieu, V., Zhang, Y. T., Peng, J., Nagaraj Rao, V., Liu, Y., & Monroy-Hernández, A. (2025, April). GPTFootprint: Increasing Consumer Awareness of the Environmental Impacts of LLMs. In Proceedings of the Extended Abstracts of the CHI Conference on Human Factors in Computing Systems (pp. 1-16). https://doi.org/10.48550/arXiv.2505.24107 <br/>
> <a id="[3]"></a>[3] Lacoste, A., Luccioni, A., Schmidt, V., & Dandres, T. (2019). Quantifying the carbon emissions of machine learning. arXiv preprint arXiv:1910.09700. https://doi.org/10.48550/arXiv.1910.09700 <br/>
<a id="[4]"></a>[4] Luccioni, A. S., Viguier, S., & Ligozat, A. L. (2023). Estimating the carbon footprint of bloom, a 176b parameter language model. Journal of machine learning research, 24(253), 1-15. https://doi.org/10.48550/arXiv.2211.02001 <br/>
<a id="[5]"></a>[5] Semianalysis. 2023. Peeling the Onion’s Layers: Large Language Models. https://newsletter.semianalysis.com/p/peeling-the-onions-layers-large-language <br/>
<a id="[6]"></a>[6] Luccioni, S., Jernite, Y., & Strubell, E. (2024, June). Power hungry processing: Watts driving the cost of AI deployment?. In Proceedings of the 2024 ACM conference on fairness, accountability, and transparency (pp. 85-99). https://doi.org/10.1145/3630106.3658542 <br/>
<a id="[7]"></a>[7] Brown, T., Mann, B., Ryder, N., Subbiah, M., Kaplan, J. D., Dhariwal, P., ... & Amodei, D. (2020). Language models are few-shot learners. Advances in neural information processing systems, 33, 1877-1901. https://doi.org/10.48550/arXiv.2005.14165 <br/>
<a id="[8]"></a>[8] Umweltbundesamt (2025). Durchschnittlicher CO₂-Fußabdruck pro Kopf in Deutschland. Umweltbundesamt. https://www.umweltbundesamt.de/bild/durchschnittlicher-co2-fussabdruck-pro-kopf-in <br/>
<a id="[9]"></a>[9] Icha, P., & Lauf, T. (2025). Entwicklung der spezifischen Treibhausgas-Emissionen des deutschen Strommix in den Jahren 1990 - 2024. Umweltbundesamt. https://doi.org/10.60810/openumwelt-7844  <br/>
<a id="[10]"></a>[10] Stojkovic, J., Zhang, C., Goiri, Í., Torrellas, J., & Choukse, E. (2025, March). Dynamollm: Designing llm inference clusters for performance and energy efficiency. In 2025 IEEE International Symposium on High Performance Computer Architecture (HPCA) (pp. 1348-1362). IEEE. https://doi.org/10.1109/HPCA61900.2025.00102