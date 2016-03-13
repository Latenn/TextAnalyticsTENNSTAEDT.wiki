### Printer

Der Printer merkt sich für jedes JCas die Gold- und Detected-Klassen um daraus schließlich die Ergebniswerte zu berechnen und in einer [Output-Datei](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/tree/master/de.unidue.langtech.teaching.pp.example/output) auszugeben. 

Es ist anzumerken, dass in diesem Projekt mehrere Outputs produziert wurden, da mehrere Ansätze getestet wurden. Daher muss der Name der Output-Datei bei der Erstellung in der collectionProcessComplete-Methode für die verschiedenen Testdurchläufe entsprechend der verwendeten Wahrscheinlichkeitsliste manuell angepasst werden (hier exemplarisch für die Verwendung der [UniqueProbabilityListSmooth](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/src/test/resources/test/UniqueProbabilityListSmooth.txt)):

`PrintWriter writer = new PrintWriter("OutputSmooth.txt", "UTF-8");`


