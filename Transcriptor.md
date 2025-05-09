Transcribe-Vorgang
Endpunkt
POST /transcribe

Anfrage
Parameter:
[filepath](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) (String): Pfad zur Audiodatei.
Ablauf
Der Client sendet eine POST-Anfrage mit dem Dateipfad.
Der [SpeechService](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) verarbeitet die Datei und liefert die Transkription.
Antwort
Erfolg (200):
Fehler:
{
  "error": "Datei nicht gefunden."
}
}