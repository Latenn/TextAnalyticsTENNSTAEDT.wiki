# Einführung

Das vorliegende Projekt behandelt die SemEval-Task "Sentiment Analysis in Twitter" (Subtask B) und stellt einen Naive-Bayes-orientierten Lösungsansatz dar. So werden basierend auf den Tweets aus dem Trainingsset Wahrscheinlichkeiten berechnet und zur Klassifizierung der Tweets aus dem Testset verwendet. Dafür dienten insgesamt 11338 Tweets, die in Trainings- und Testset aufgeteilt wurden. Zwei leicht unterschiedliche Verfahren wurden getestet, jedes der beiden Verfahren wurde einmal ohne und einmal mit Smoothing durchgeführt.



# Inhalt

## Allgemeines

[[Datensätze|Datensätze]]

[[Lösungsansatz|Lösungsansatz]]

[[Verwendung der Pipeline|Pipeline]]

[[Evaluation|Evaluation]]

## Funktionalitäten

### Pipeline-Module

[[TrainingModule|TrainingModule]]

[[Classifier|Classifier]]

[[Printer|Printer]]

### Utility-Klassen

[[ProbabilityCalculator / ProbabilityCalculatorSmooth|ProbabilityCalculator]]

[[ProbabilityCalculatorTest / ProbabilityCalculatorTestSmooth|ProbabilityCalculatorTest]]