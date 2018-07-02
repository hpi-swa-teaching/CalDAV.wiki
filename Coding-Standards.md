### Formatierung

    methodName

        | var |

        expr1.
        expr2.
        x ifTrue: [ ... ].
        y 
            ifTrue: [ ... ]
            ifFalse: [ ... ].
        ^ expr3

* Möglichst nicht mehr als 7 Zeilen je Methode
* bei Blöcken Klammern in gleicher Zeile
* Leerzeichen nach Rückgabeoperator `^`
* Getter und Setter bleiben wie automatisch generiert (also ohne Leerzeilen)

### Namingconventions
* Variablen
  * Domänenspezifische Namen
* Für Iteratoren Schlüsselwort `each` benutzen  
`collection [ :each | each doSth ]`
* Methoden
  * erstes Zeichen klein
  * Camelcase
* Klassen
  * starten mit Tag CAL
* Bei unklarheiten amerikanische Schreibweise nutzen
* Keine Abkürzungen nutzen

### 
* Uniform Access (wir benutzen immer `self`)

### Tests
* setUp und tearDown benutzen