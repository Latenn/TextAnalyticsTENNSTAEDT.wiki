### Classifier

Der [Classifier](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/src/main/java/de/unidue/langtech/teaching/pp/example/Classifier.java) bekommt als Argument eine Textdatei überliefert, die die der Klassifizierungslogik zugrunde liegende Wahrscheinlichkeitsliste darstellt. Diese wurde zuvor durch einen Probabiliy-Calculator-Durchlauf basierend auf der aus dem [[Trainingsdurchlauf|TrainingModule]] resultierenden [AdjectivesVerbsList](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/AdjectivesVerbsList.txt) berechnet.

Die Wahrscheinlichkeitsliste wird zunächst eingelesen. Anschließend werden für alle vorkommenden Wörter die Wahrscheinlichkeiten aus der Liste gelesen und in einer For-Schleife je Klasse in einem Wert (positiv, negativ, neutral) zusammenmultipliziert:
	
	  

      posValue *= posProb.get(x);			 
      negValue *= negProb.get(x);   
      neuValue *= neuProb.get(x);

Im Anschluss erfolgt die Verrechnung der Gesamtwahrscheinlichkeitswerte für den Tweet mit den zu Beginn eingelesenen [Priori-Wahrscheinlichkeiten](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/PriorProbabilities.txt).
Der entstehende Wert ist die Grundlage für die Entscheidungslogik, die für den Tweet die Klasse festlegt, deren Wahrscheinlichkeit am höchsten ist:

`
       if (posValue > negValue && posValue > neuValue){

       if (posValue > negValue && posValue > neuValue){

    	   detectedValue.setValue("positive");

       }else if (negValue > posValue && negValue > neuValue){

    	   detectedValue.setValue("negative");

       }else if (neuValue > posValue && neuValue > negValue){

    	   detectedValue.setValue("neutral");

       }else { detectedValue.setValue("neutral");}`

Kann durch die Werte keine Entscheidung erfolgen, wird die Majority-Class "neutral" ausgewählt.
