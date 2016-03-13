### Classifier

Der Classifier bekommt als Argument eine Textdatei überliefert, die die der Klassifizierungslogik zugrunde liegende Wahrscheinlichkeitsliste darstellt. Diese wurde zuvor durch einen Probabiliy-Calculator-Durchlauf basierend auf der aus dem [[Trainingsdurchlauf|TrainingModule]] resultierenden [AdjectivesVerbsList](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/blob/master/de.unidue.langtech.teaching.pp.example/AdjectivesVerbsList.txt) berechnet.

Die Wahrscheinlichkeitsliste wird zunächst eingelesen. Anschließend werden für alle vorkommenden Wörter die Wahrscheinlichkeiten aus der Liste gelesen und je Klasse in einem Wert (positiv, negativ, neutral) zusammenmultipliziert:

`for (int i = 0; i < words.size(); i++){
    	   for (int x = 0; x < probWords.size(); x++){
    		   if (words.get(i).equals(probWords.get(x))){ 
    			   
    			   posValue *= posProb.get(x);			 
    			   negValue *= negProb.get(x);   
    			   neuValue *= neuProb.get(x);	   
    			   matchCount += 1;
    			   System.out.println(words.get(i) + " " + posProb.get(x) + " " + negProb.get(x) + " " + neuProb.get(x));
    		   }
    	   }
       }`