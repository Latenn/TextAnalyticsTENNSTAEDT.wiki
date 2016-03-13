### ProbabilityCalculator / ProbabilityCalculatorSmooth

Die Utility-Klassen [ProbabilityCalculator](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/utility/ProbabilityCalculator.java) und [ProbabilityCalculatorSmooth](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/utility/ProbabilityCalculatorSmooth.java) dienen der Berechnung der Wahrscheinlichkeitsliste für den [[Classifier|Classifier]]. Als Grundlage dient die im vorher angewandten [[Trainingsdurchlauf|TrainingModule]] produzierte [AdjectivesVerbsList.txt](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/AdjectivesVerbsList.txt).

Es handelt sich hierbei um die klassische Naive-Bayes-Variante. Dabei wird hier im ersten Schritt zunächst eine [OccurenceList](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/OccurrenceList.txt) bzw. [OccurenceListSmooth](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/OccurrenceListSmooth.txt) erstellt, die mehrere Einträge enthält. Die Formatierung ist dabei wie folgt tab-seperated:

`Wortart, Wort, Klasse, Häufigkeit des Vorkommens des Worts, Häufigkeit für Wort = positiv, Häufigkeit für Wort = negativ, Häufigkeit für Wort = neutral, Wahrscheinlichkeit für Wort = positiv, Wahrscheinlichkeit für Wort = negativ, Wahrscheinlichkeit für Wort = neutral, Gesamthäufigkeit positiver Wörter, Gesamthäufigkeit negativer Wörter, Gesamthäufigkeit neutraler Wörter`

Die letzten drei Einträge fallen bei der [[Alternativ-Version|ProbabilityCalculatorTest]] weg, da diese dort für die Berechnung nicht relevant sind.

Im zweiten Schritt wird die Liste dann überarbeitet, sodass jedes Wort nur ein einziges Mal vorkommt. Ergebnis ist die [UniqueProbabilityList](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/src/test/resources/test/UniqueProbabilityList.txt) bzw. [UniqueProbabilityListSmooth](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/src/test/resources/test/UniqueProbabilityListSmooth.txt). Die Formatierung ist dabei wie folgt tab-seperated:

`Wort, Wahrscheinlichkeit für Wort = positiv, Wahrscheinlichkeit für Wort = negativ, Wahrscheinlichkeit für Wort = positiv`

In der Smoothing-Variante wurde um den Faktor 1 "gesmoothed". Dies hat zur Folge, dass keine Nullwerte vorkommen, die die Klassifizierung behindern.