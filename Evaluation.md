## Evaluation

### Klassisches Verfahren    
      
      (bestes SemEval 2015 Ergebnis: (f1_pos+f1_neg)/2 = 0.6484)
	  
      **Ohne Smoothing**                            **Mit Smoothing**

      Accuracy = 0.4962043                          Accuracy = 0.57280888	 
      (f1_pos+f1_neg)/2 = 0.33004245                (f1_pos+f1_neg)/2 = 0.31109318
      -------------------------------               -------------------------------
      Positive F-Measure = 0.43528563               Positive F-Measure = 0.56677073
      Negative F-Measure = 0.22479929               Negative F-Measure = 0.05541561
      Neutral F-Measure = 0.5945496                 Neutral F-Measure = 0.6581623

      Average F-Measure = 0.4182115                 Average F-Measure = 0.42678288



Bei Anwendung des Smoothings steigt die Accuracy um 7.6% an, das durchschnittliche F-Measure verändert sich nur geringfügig. Es fällt auf, dass in beiden Fällen die Werte für negative Tweets besonders schlecht sind. Das Smoothing hat besonders starke Auswirkungen auf das negative F-Measure: Precision steigt an, Recall fällt. Die Precision liegt bei 71.4% (Smooth), der Recall jedoch lediglich bei 1.3%. Es ist anzumerken, dass in den Trainingsdaten lediglich 14.8% aller Tweets negativ waren. Gegebenenfalls würde der Klassifikator mit einem größeren Trainingsset besser abschneiden.

Ausführliche Outputs:  
[Ohne Smoothing](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/output/Output.txt)  
[Mit Smoothing](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/output/OutputSmooth.txt)

### Alternatives Verfahren

      (bestes SemEval 2015 Ergebnis: (f1_pos+f1_neg)/2 = 0.6484)
  
      **Ohne Smoothing**                            **Mit Smoothing**

      Accuracy = 0.49482403                         Accuracy = 0.5606165	 
      (f1_pos+f1_neg)/2 = 0.26062137                (f1_pos+f1_neg)/2 = 0.27743882
      -------------------------------               -------------------------------
      Positive F-Measure = 0.4015474                Positive F-Measure = 0.5291044
      Negative F-Measure = 0.11969531               Negative F-Measure = 0.025773197
      Neutral F-Measure = 0.60770714                Neutral F-Measure = 0.6559756

      Average F-Measure = 0.37631664                Average F-Measure = 0.40361774


Es zeigen sich ähnliche Ergebnisse. Auch hier steigen Accuracy und durchschnittliches F-Measure durch Anwenden des Smoothing. Wieder fällt das negative F-Measure stark.

Ausführliche Outputs:  
[Ohne Smoothing](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/output/OutputTest.txt)  
[Mit Smoothing](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/output/OutputTestSmooth.txt)