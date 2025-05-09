### Hauptprogramm: Transkriptions- und Datenverarbeitungsprozess

#### Ablauf
1. **Factory-Initialisierung**:
   - Ein `PitchFactory`-Objekt wird erstellt, das verschiedene Komponenten bereitstellt:
     - `SoundFileProvider`: Liefert den Pfad zur Audiodatei.
     - `Transcriptor`: Führt die Transkription der Audiodatei durch.
     - `DataExtractor`: Extrahiert relevante Daten aus dem transkribierten Text.
     - `DataValidator`: Validiert die extrahierten Daten.
     - `DataSender`: Sendet die validierten Daten an einen Zielserver.

2. **Prozessschritte**:
   - **Dateipfad abrufen**: Der Pfad zur Audiodatei wird vom `SoundFileProvider` abgerufen.
   - **Transkription**: Der `Transcriptor` transkribiert die Audiodatei.
   - **Datenextraktion**: Der `DataExtractor` extrahiert relevante Informationen aus dem transkribierten Text.
   - **Validierung**: Der `DataValidator` überprüft die extrahierten Daten.
   - **Datenübertragung**: Wenn die Daten gültig sind, werden sie mit dem `DataSender` übertragen.

3. **Fehlerbehandlung**:
   - Bei einem HTTP-Fehler während der Datenübertragung wird der Fehler ausgegeben und das Programm beendet.
   - Wenn die Datenvalidierung fehlschlägt, wird eine Fehlermeldung ausgegeben und das Programm beendet.

#### Beispielausgabe
- Erfolgreiche Verarbeitung: