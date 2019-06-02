### Gedanken aus dem Spike-Meeting am 29. Mai:
##### Wir brauchen Folgendes:
- Anzahl der Kinder/Statements (aus Node selbst)
- Verschachtelungstiefe (Präprozessor)
- Zeichenlänge (ohne Punkte) (Präprozessor)
- Flag für: Werde ich umgebrochen? (oder eines meiner Kinder) (Präprozessor)
- Anzahl der Argumente einer Message (in MessageNode)
- aktuelle Einrückung (beim Printen)


### Findings:
- Man kann zwischen temporären Variablen umbrechen und der Code bleibt valide.
  - Innerhalb von Pragmas gilt dasselbe.

### TODO:
- Pragma Nodes so refactoren, dass sie Argumente haben