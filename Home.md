## Anleitung: Vergleich von zwei JSON-Dateien auf Unterschiede

In diesem Beispiel möchten wir zwei JSON-Dateien vergleichen, die ähnliche Datenstrukturen enthalten. Das Ziel ist es, alle Unterschiede zwischen den beiden Dateien zu finden und diese in einer neuen Datei unterschiede.json zu speichern. Dabei sollen Zahlen, die numerisch gleich sind (wie 1 und 1.0000000), als identisch betrachtet werden. Wenn es jedoch Unterschiede gibt, sollen diese genau aufgelistet werden.

Hier findest du eine Schritt-für-Schritt-Anleitung, wie du dies mit einem Python-Skript umsetzen kannst.
Schritt 1: Skriptvorbereitung
Erstelle eine neue Python-Datei, z.B. diff_json.py. In dieser Datei werden wir den Code schreiben, um die beiden JSON-Dateien zu vergleichen.
Du solltest zwei JSON-Dateien haben, die du vergleichen möchtest. Beispielhafte Strukturen sind:
`datei1.json`
`[`
    `{"ObjektNr": 1, "Key": "Schlüssel1", "Value": 1},`
    `{"ObjektNr": 2, "Key": "Schlüssel2", "Value": "Wert2"},`
    `{"ObjektNr": 3, "Key": "Schlüssel3", "Value": "Wert3"}`
`]`

`datei2.json:`
`[`
    `{"ObjektNr": 1, "Key": "Schlüssel1", "Value": 1.0000000},`
    `{"ObjektNr": 2, "Key": "Schlüssel2", "Value": "Wert2"},`
    `{"ObjektNr": 34, "Key": "Schlüssel3", "Value": "Wert3"},`
    `{"ObjektNr": 4, "Key": "Schlüssel3", "Value2": "Wert1"}`
`]`

Schritt 2: Python-Skript zum Vergleich erstellen
Hier ist das Python-Skript, das du in deiner Datei speichern kannst:

`import json`
`import math`

`# Funktion, um festzustellen, ob zwei Zahlen ähnlich sind`
`def sind_zahlen_ähnlich(val1, val2):`
    `if isinstance(val1, (int, float)) and isinstance(val2, (int, float)):`
        `return math.isclose(float(val1), float(val2), rel_tol=1e-9)`
    `return False`

`# Funktion, um die Unterschiede zwischen zwei JSON-Objekten zu vergleichen`
`def finde_unterschiede(datei1, datei2):`
    `unterschiede = []`
    
    `objekte1 = {obj['ObjektNr']: obj for obj in datei1}`
    `objekte2 = {obj['ObjektNr']: obj for obj in datei2}`
    
    `# Vergleich der Objekte in datei1`
    `for objekt_nr, objekt1 in objekte1.items():`
        `if objekt_nr in objekte2:`
            `objekt2 = objekte2[objekt_nr]`
            
            `for key in objekt1:`
                `if key in objekt2:`
                    `val1 = objekt1[key]`
                    `val2 = objekt2[key]`
                    
                    `if not (sind_zahlen_ähnlich(val1, val2) or val1 == val2):`
                        `unterschiede.append({`
                            `"ObjektNr": objekt_nr,`
                            `"Key": key,`
                            `"Value1": val1,`
                            `"Value2": val2`
                        `})`
                `else:`
                    `unterschiede.append({`
                        `"ObjektNr": objekt_nr,`
                        `"Key": key,`
                        `"Value1": objekt1[key],`
                        `"Value2": None`
                    `})`
        `else:`
            `unterschiede.append({`
                `"ObjektNr": objekt_nr,`
                `"Key": "Alle",`
                `"Value1": objekt1,`
                `"Value2": None`
            `})`
    
    `# Vergleich der Objekte in datei2, die nicht in datei1 sind`
    `for objekt_nr, objekt2 in objekte2.items():`
        `if objekt_nr not in objekte1:`
            `unterschiede.append({`
                `"ObjektNr": objekt_nr,`
                `"Key": "Alle",`
                `"Value1": None,`
                `"Value2": objekt2`
            `})`
    
    `return unterschiede`

`# Einlesen der JSON-Dateien`
`with open('datei1.json', 'r', encoding='utf-8') as file1:`
    `datei1 = json.load(file1)`

`with open('datei2.json', 'r', encoding='utf-8') as file2:`
    `datei2 = json.load(file2)`

`# Finde die Unterschiede (jetzt wird direkt die Liste verwendet)`
`unterschiede = finde_unterschiede(datei1, datei2)`

`# Schreibe die Unterschiede in unterschiede.json`
`with open('unterschiede.json', 'w', encoding='utf-8') as out_file:`
    `json.dump(unterschiede, out_file, ensure_ascii=False, indent=4)`

`print("Die Unterschiede wurden erfolgreich in 'unterschiede.json' gespeichert.")`

Schritt 3: Speichern der Dateien
Speichere das obige Skript unter dem Namen diff_json.py.
Speichere deine beiden JSON-Dateien als datei1.json und datei2.json im selben Verzeichnis wie das Skript.
Schritt 4: Skript ausführen
Öffne ein Terminal (bei Windows: Eingabeaufforderung oder PowerShell, bei macOS/Linux: Terminal).
Navigiere in das Verzeichnis, in dem sich deine Dateien befinden. Verwende dazu den Befehl:
bash
Code kopieren
cd Pfad/zu/deinem/Verzeichnis
Ersetze Pfad/zu/deinem/Verzeichnis durch den tatsächlichen Pfad.
Führe das Python-Skript aus, indem du folgendes eingibst:
bash
Code kopieren
python diff_json.py
Schritt 5: Ergebnis überprüfen
Nach erfolgreicher Ausführung des Skripts wird die Datei unterschiede.json im gleichen Verzeichnis erstellt. Diese Datei enthält alle Unterschiede zwischen den beiden JSON-Dateien. Du kannst die Datei öffnen, um die gefundenen Unterschiede zu überprüfen.

Erklärung des Skripts
Einlesen der Dateien: Die beiden JSON-Dateien (datei1.json und datei2.json) werden mit der Funktion json.load() eingelesen. Diese JSON-Dateien sollten Listen von Objekten enthalten.

Vergleich der Objekte: Die Objekte werden anhand der ObjektNr verglichen. Das Skript überprüft, ob:

Ein Objekt in der ersten Datei existiert, aber nicht in der zweiten (oder umgekehrt).
Ein Objekt in beiden Dateien existiert, aber unterschiedliche Werte bei den Schlüsseln hat. Wenn die Werte numerisch sind (z.B. 1 und 1.0000000), wird dieser Unterschied ignoriert.
Ergebnis speichern: Alle gefundenen Unterschiede werden in der Datei unterschiede.json gespeichert. Diese Datei enthält für jedes unterschiedliche Objekt die ObjektNr, den betroffenen Schlüssel, den Wert in der ersten Datei (Value1) und den Wert in der zweiten Datei (Value2).

Mögliche Erweiterungen:
Du kannst das Skript anpassen, um zusätzliche Schlüssel oder spezielle Logiken beim Vergleich hinzuzufügen.
Falls du mehr Informationen in den JSON-Dateien hast, kannst du die Funktionalität erweitern, um auch diese Informationen zu vergleichen.
Fazit:
Dieses Skript hilft dir dabei, zwei JSON-Dateien auf Unterschiede zu überprüfen. Es ist besonders nützlich, wenn du nur numerische Unterschiede ignorieren möchtest, aber alle anderen Abweichungen sehen willst.



















