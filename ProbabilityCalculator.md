### ProbabilityCalculator / ProbabilityCalculatorSmooth

Die Utility-Klassen [ProbabilityCalculator](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/utility/ProbabilityCalculator.java) und [ProbabilityCalculatorSmooth](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/utility/ProbabilityCalculatorSmooth.java) dienen der Berechnung der Wahrscheinlichkeitsliste für den [[Classifier|Classifier]].

Es handelt sich hierbei um die klassische Naive-Bayes-Variante. Dabei wird hier zunächst eine [OccurenceList](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/OccurrenceList.txt) erstellt, die mehrere Einträge enthält. Die Formatierung ist dabei wie folgt tab-seperated:

`Wortart, Wort, Klasse, Häufigkeit für Wort = positiv, Häufigkeit für Wort = negativ, Häufigkeit für Wort = neutral, Wahrscheinlichkeit für Wort = positiv, Wahrscheinlichkeit für Wort = negativ, Wahrscheinlichkeit für Wort = neutral, Gesamthäufigkeit positiver Wörter, Gesamthäufigkeit negativer Wörter, Gesamthäufigkeit neutraler Wörter`