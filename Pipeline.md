## Die Pipeline

### Testdurchlauf

Die Pipeline beinhaltet im Testdurchlauf 4 Module: BreakIteratorSegmenter, StanfordPosTagger, [[Classifier|Classifier]] und [[Printer|Printer]]. Als Testdatensatz dient hierbei [Testdata.txt](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/src/test/resources/test/Testdata.txt).  
`


    public static void main(String[] args)
        throws Exception
    {
        SimplePipeline.runPipeline(
                CollectionReaderFactory.createReader(
                        MyReader.class,
                        MyReader.PARAM_INPUT_FILE, "src/test/resources/test/Testdata.txt"
                ),
                AnalysisEngineFactory.createEngineDescription(BreakIteratorSegmenter.class),
                AnalysisEngineFactory.createEngineDescription(StanfordPosTagger.class, StanfordPosTagger.PARAM_LANGUAGE, "en"),
                AnalysisEngineFactory.createEngineDescription(Classifier.class, Classifier.PARAM_INPUT_FILE, "src/test/resources/test/UniqueProbabilityListSmooth.txt"),
                AnalysisEngineFactory.createEngineDescription(Printer.class)
        );
    }
 `  

Der Classifier bekommt als Argument eine der nach dem [[Trainingsdurchlauf|TrainingModule]] in den [Utility-Klassen](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/tree/master/de.unidue.langtech.teaching.pp.example/utility) berechneten Wahrscheinlichkeitslisten übergeben. Dabei sind die Listen wie folgt benannt:

[UniqueProbabilityList](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/src/test/resources/test/UniqueProbabilityList.txt) = Liste für die klassische Klassifizierung ohne Smoothing

[UniqueProbabilityListSmooth](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/src/test/resources/test/UniqueProbabilityListSmooth.txt) = Liste für die klassische Klassifizierung mit Smoothing

[UniqueProbabilityListTest](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/src/test/resources/test/UniqueProbabilityListTest.txt) = Liste für die alternative Klassifizierung ohne Smoothing

[UniqueProbabilityListTestSmooth](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/src/test/resources/test/UniqueProbabilityListTestSmooth.txt) = Liste für die alternative Klassifizierung mit Smoothing

Die [Outputs](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/tree/master/de.unidue.langtech.teaching.pp.example/output) wurden für die jeweiligen Listen auf den Testdaten berechnet. Bei Ausführung der Pipeline wird eine Output-Datei in der [obersten Ebene](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/tree/master/de.unidue.langtech.teaching.pp.example) des Projektordners erstellt. Standardmäßig ist diese als "OutputSmooth.txt" benannt, da die Pipeline im Normalstatus mit der [UniqueProbabilityListSmooth](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/src/test/resources/test/UniqueProbabilityListSmooth.txt) gelaunched wird. Die Benennung für die übrigen Output-Varianten erfolgt analog, muss jedoch manuell vorgenommen werden (siehe [[Printer|Printer]]).

### Trainingsdurchlauf

Im Trainingsdurchlauf bekommt der Reader als Trainingsdatensatz [TrainingdataFinal.txt](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/src/test/resources/test/TrainingdataFinal.txt) übergeben.  
In der Pipeline befinden sich im Trainingsdurchlauf lediglich BreakIteratorSegmenter, StanfordPosTagger und [[TrainingModule|TrainingModule]]:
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

