## Die Pipeline

Die Pipeline beinhaltet im Testdurchlauf 4 Module: BreakIteratorSegmenter, StanfordPosTagger, [[Classifier|Classifier]] und [[Printer|Printer]].
Der Classifier bekommt als Argument eine der nach dem [[Trainingsdurchlauf|TrainingModule]] in den [Utility-Klassen](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/tree/master/de.unidue.langtech.teaching.pp.example/utility) berechneten Wahrscheinlichkeitslisten übergeben. Dabei sind die Listen wie folgt benannt:

[UniqueProbabilityList](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/src/test/resources/test/UniqueProbabilityList.txt) = Liste für die klassische Klassifizierung ohne Smoothing

[UniqueProbabilityListSmooth](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/src/test/resources/test/UniqueProbabilityListSmooth.txt) = Liste für die klassische Klassifizierung mit Smoothing

[UniqueProbabilityListTest](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/src/test/resources/test/UniqueProbabilityListTest.txt) = Liste für die alternative Klassifizierung ohne Smoothing

[UniqueProbabilityListTestSmooth](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/src/test/resources/test/UniqueProbabilityListTestSmooth.txt) = Liste für die alternative Klassifizierung mit Smoothing