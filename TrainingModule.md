### Das Trainingsmodul

Das Trainingsmodul ist sowohl für die Berechnung der Vorkommensliste aller Adjektive und Verben (für die Utility-Klassen), als auch für die Berechnung der Priori-Wahrscheinlichkeiten (für den Classifier) zuständig.
Für das Training wird die Pipeline lediglich mit dem BreakIteratorSegmenter, dem StanfordPosTagger und dem TrainingModule gelaunched. Dem Reader werden dabei die [Trainingsdaten](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/src/test/resources/test/TrainingdataFinal.txt) übergeben:
![](E:\Spiele\Uni\Textanalyse PP\Documentation\Bilder)