# SKS Lerntrainer

Browserbasierter Trainer für den SKS Fragen- und Antwortenkatalog mit 638 Fragen. Der Übungsmodus bietet Zufallsfragen und Musterlösungen; der Klausurmodus simuliert eine 30-Fragen-Klausur mit 90 Minuten Bearbeitungszeit.

## Lernstand übertragen

Der Trainer speichert den Lernstand automatisch im lokalen Speicher des Browsers. Für den Wechsel auf ein anderes Gerät:

1. Auf dem bisherigen Gerät **„Lernstand als .txt herunterladen“** wählen.
2. Auf dem neuen Gerät dieselbe GitHub-Pages-Seite öffnen.
3. **„Lernstand .txt hochladen“** wählen und die zuvor gespeicherte Datei auswählen.
4. Den Import bestätigen. Der Stand aus der Datei ersetzt den auf diesem Gerät vorhandenen Übungsfortschritt.

Die Datei enthält nur die Lernstufen der geübten Fragen. Sie enthält weder Musterlösungen noch Antworten aus dem Klausurmodus. Bewahre sie an einem sicheren Ort auf; wer die Datei besitzt, kann den Lernstand ansehen und importieren.

## Auf GitHub Pages veröffentlichen

1. Erstelle ein GitHub-Repository und lade die Dateien dieses Ordners in den Repository-Root.
2. Öffne **Settings → Pages**.
3. Wähle **Deploy from a branch**, den Branch `main` und den Ordner `/ (root)`.
4. Rufe die angezeigte Pages-Adresse auf.

Alternativ mit Git:

```sh
git init -b main
git add .
git commit -m "SKS Lerntrainer"
git remote add origin https://github.com/DEIN-NAME/DEIN-REPO.git
git push -u origin main
```

## Lokal starten

`index.html` lässt sich direkt im Browser öffnen. Falls der Browser den Dateiupload beim direkten Öffnen einschränkt, starte einen lokalen Webserver:

```sh
python3 -m http.server 8000
```

Danach `http://localhost:8000` aufrufen.

## Speicherung und Datenschutz

Es gibt keine Anmeldung und keinen Backend-Dienst. Der Lernstand bleibt im Browser und wird nur übertragen, wenn du die Textdatei herunterlädst und auf einem anderen Gerät hochlädst. Browserdaten können beim Löschen von Website-Daten verloren gehen; sichere den Stand daher gelegentlich als Datei.

## Dateien

- `index.html` – Oberfläche und Lernlogik
- `questions.js` – Fragen und Musterlösungen aus dem bereitgestellten Katalog
