## Der Lösungsansatz

Es wurden zwei leicht unterschiedliche Lösungsansätze getestet. Diese sind am Naive-Bayes-Prinzip orientiert.
Grundsätzlich erfolgt eine Berechnung von Einzelwahrscheinlichkeiten für das Auftreten der jeweiligen Wörter in den jeweiligen Klassen (positiv, negativ, neutral). Zur Klassifizierung werden die Wahrscheinlichkeiten für die im Testtweet vorkommenden Wörter (falls vorhanden) aufmultipliziert und mit einer Priori-Wahrscheinlichkeit für die jeweilige Klasse multipliziert.
Die Berechnung der Wahrscheinlichkeiten erfolgt in für jedes Verfahren in einer seperaten Utility-Klasse außerhalb der Pipeline (siehe [Utility](https://github.com/Latenn/TextAnalyticsTENNSTAEDT/tree/master/de.unidue.langtech.teaching.pp.example/utility)).