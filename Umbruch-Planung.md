### Anmerkungen aus dem Tom-Treffen:

- Falls Umbruch innerhalb von Sachen (Bindings, Temps, Arrays...): Lieber mit Einrückung?

--------

### Legende:

- Umbruch *ohne* Einrückung: **UoE**
- Umbruch *mit* Einrückung: **UmE**
- Einrückung in-/dekrementieren: **E++** / **E--**

--------

### Method Node

*Methodenkopf und ein SequenceNode*

- Wenn mit nächstem Arg.-Selektor-Paar die maxLineLength überschritten wird:
  - **UmE**
- Wenn Paar zu lang für maxLineLength:
  - Trotzdem in eine Zeile packen (nicht innerhalb des Paars umbrechen!)

### Sequence Node

*Temps, Pragmas, ValueNodes*

- **E++**
- Temps: 
  - Wenn mit nächstem > maxLineLength: 
    - **UoE**
  - Wenn ein Temp zu lang:
    - Einfach printen
- Pragmas (nur eventuell):
  - 1 pro Zeile
  - maxLineLength egal
- Statements:
  - Falls mehr als ein Statement: **UoE**

----------

## ValueNodes

### Array Node

- **Constant/Literal Array**: Wenn mit nächstem Element > maxLineLength: **UoE**
- **Dynamic Array**: Wie beim konstanten, außer das nächste Element möchte umbrechen. Dann **UoE** und das Element selbst machen lassen.

### Assignment Node

- **E++**
- Abhängig vom value/ValueNode
- **E--**

###  Block Node

*Bindings, SequenceNode*

- Bindings wie Temps (siehe SequenceNode) behandeln
- Wenn Sequence umbrechen will:
  - Bindings printen, dann **UmE**
  - Sequence nach ihrem Wunsch printen
  - **E--**
- Wenn mit Sequence > maxLineLength:
  - **UmE**

### Cascade Node

- **E++**
- Falls nur unäre Messages:
  - Wie Temps (siehe SequenceNode) behandeln
    - Bei Umbruch wird durch das vorherige **E++** automatisch eingerückt.
- Falls nicht alles unär: 
  - Jede Message in eigene Zeile

### Literal Node

- Einfach printen

### Message Node

*Receiver, Selector, Arguments*

- Falls Receiver umgebrochen:
  - **UmE** für Argumente
- Falls ein Argument umgebrochen:
  - Alle Argumente **UmE**
- Falls alles zusammen > maxLineLength:
  - Alle Argumente **UmE**

### Pragma Node

- Einfach printen

### Return Node

- Einfach printen

### Variable Node

- Einfach printen