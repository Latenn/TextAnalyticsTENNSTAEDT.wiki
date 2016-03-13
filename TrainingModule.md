### Das Trainingsmodul

Das [Trainingsmodul](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/src/main/java/de/unidue/langtech/teaching/pp/example/TrainingModule.java) ist sowohl für die Berechnung der Vorkommensliste aller Adjektive und Verben (für die [Utility-Klassen](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/tree/master/de.unidue.langtech.teaching.pp.example/utility)), als auch für die Berechnung der Priori-Wahrscheinlichkeiten (für den [[Classifier|Classifier]]) zuständig.
Für das Training wird die Pipeline lediglich mit dem BreakIteratorSegmenter, dem StanfordPosTagger und dem TrainingModule gelaunched. Dem Reader werden dabei die [Trainingsdaten](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/src/test/resources/test/TrainingdataFinal.txt) übergeben:
`


    public static void main(String[] args)
        throws Exception
    {
        SimplePipeline.runPipeline(
                CollectionReaderFactory.createReader(
                        MyReader.class,
                        MyReader.PARAM_INPUT_FILE, "src/test/resources/test/TrainingdataFinal.txt"
                ),
                AnalysisEngineFactory.createEngineDescription(BreakIteratorSegmenter.class),
                AnalysisEngineFactory.createEngineDescription(StanfordPosTagger.class, StanfordPosTagger.PARAM_LANGUAGE, "en"),
                AnalysisEngineFactory.createEngineDescription(TrainingModule.class)
        );
    }
 `

Das Trainingsmodul hat zwei Outputs: [PriorProbabilities.txt](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/PriorProbabilities.txt) und [AdjectivesVerbsList.txt](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/AdjectivesVerbsList.txt).
PriorProbabilities.txt enthält lediglich 3 Priori-Wahrscheinlichkeitswerte für das generelle Auftreten der drei Klassen. Sie wird später vom Classifier verwendet.
AdjectivesVerbsList.txt enthält alle Adjektive und Verben die in den Trainingsdaten vorkamen, zuzüglich ihrer Gold-Klassen. Dabei wird jedes Wort so oft gelistet, wie es vorkommt. Sie dient als Grundlage für die Wahrscheinlichkeitsberechnung in den  [ProbabilityCalculators](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/tree/master/de.unidue.langtech.teaching.pp.example/utility).