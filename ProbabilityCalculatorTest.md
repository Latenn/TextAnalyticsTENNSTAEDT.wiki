### ProbabilityCalculatorTest / ProbabilityCalculatorTestSmooth

Die Utility-Klassen [ProbabilityCalculatorTest](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/utility/ProbabilityCalculatorTest.java) und [ProbabilityCalculatorTestSmooth](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/utility/ProbabilityCalculatorTestSmooth.java) funktionieren prinzipiell genau so wie die [[klassischen Varianten|ProbabilityCalculator]]. 

Der Unterschied zwischen der Testvariante und der normalen Variante liegt in der Berechnung der Wahrscheinlichkeiten. Diese werden hier anhand der eigenen Vorkommenshäufigkeit berechnet, so wird die Wahrscheinlichkeit für den Fall positiv bspw. wie folgt berechnet:

`Häufigkeit Wort = positiv / Gesamthäufigkeit Wort`

Somit beträgt die kumulierte Wahrscheinlichkeit über alle 3 Klassen hinweg für jedes Wort immer 1.

Wie auch bei der normalen Variante erfolgt im ProbabilityCalculatorTestSmooth ein Smoothing um den Faktor 1.