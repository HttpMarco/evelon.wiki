# Germany | 🇩🇪
Wenn der Konfigurationspfad nicht geändert wird, wird die Datei `evelon-connection-credentials.json` im Home-Verzeichnis erstellt.

![Standardpfad](https://github.com/HttpMarco/evelon/assets/57632174/a326e9a9-2f69-48bb-a2ba-78066826e4ac)

## Informationen für Paper, Spigot, Velocity, Bungeecord, etc.

Bei Verwendung von Evelon mit Plattformen wie Paper, Spigot, Velocity, Bungeecord, etc., wird die Datei `evelon-connection-credentials.json` im gleichen Verzeichnis wie die `runnable.jar` erstellt.

![Plattform-Spezifischer Pfad](https://github.com/HttpMarco/evelon/assets/57632174/5ed4153b-ba7f-4460-8729-93f5c40e0138)

## Pfad ändern

Um einen benutzerdefinierten Pfad anzugeben, verwenden Sie den folgenden Code-Schnipsel:

```java
// Pfad definieren
var path = Path.of("/path/to/file/evelon.json").toAbsolutePath();
path.toFile().mkdirs();

// Pfad für Evelon setzen
ConnectionAuthenticationPath.set(path.toString());
```

Stellen Sie sicher, dass das Verzeichnis erstellt wird, bevor Sie den obigen Code ausführen. 🥇