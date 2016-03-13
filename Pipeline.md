## Die Pipeline

Die Pipeline beinhaltet im Testdurchlauf 4 Module: BreakIteratorSegmenter, StanfordPosTagger, [[Classifier|Classifier]] und [[Printer|Printer]].
Der Classifier bekommt als Argument eine der nach dem [[Trainingsdurchlauf|TrainingModule]] in den [Utility-Klassen](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/tree/master/de.unidue.langtech.teaching.pp.example/utility) berechneten Wahrscheinlichkeitslisten übergeben.