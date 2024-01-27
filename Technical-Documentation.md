Hier ist die überarbeitete Version:

## Eingesetzte Technologien:
   - *Game Engine:* Godot
   - *Programmiersprache:* GDScript (Hinweis: Godot unterstützt auch andere Sprachen wie C# und VisualScript, aber in diesem Fall wurde GDScript verwendet.)

## Benutzte Programmiersprachen:
   - Die Hauptprogrammiersprache ist GDScript.

## Datenmanagement:
   - *Lokale Speicherung:* Die App speichert Daten im standardmäßigen App-Verzeichnis auf iOS und Android.

     - *iOS:*/var/mobile/Containers/Data/Application/MESSAG/Documents
     - *Android:* /data/data/MESSAG

## Architektur und Designentscheidungen:

Das Architekturmuster dieses Projekts basiert auf dem Entity-Component-System (ECS), das Godot häufig für die Strukturierung von Spielen verwendet. Das ECS ermöglicht eine klare und modulare Organisation von Entitäten, Komponenten und Systemen.

### Grundprinzipien des ECS in Godot:

1. **Entitäten:**
   - Jedes spielbare Objekt im Spiel wird durch eine Entität repräsentiert. Entitäten sind Container, die verschiedene Komponenten enthalten können.

2. **Komponenten:**
   - Komponenten sind eigenständige Module, die bestimmte Funktionalitäten oder Daten repräsentieren. Jede Komponente kann unabhängig von anderen Komponenten entwickelt, getestet und wiederverwendet werden.

3. **Systeme:**
   - Systeme sind Verhaltensmodule, die auf Entitäten mit bestimmten Komponenten wirken. Sie steuern die Aktualisierung und Interaktionen von Entitäten im Spiel.

### Strukturierung von Entitäten, Komponenten und Systemen:

- **Entitäten:**
  - Jede Entität, wie der Spieler, ein Raumschiff oder ein Shop, hat ein eigenes Skript, das die spezifische Logik und Interaktionen für diese Entität enthält.

- **Komponenten:**
  - Komponenten sind in einzelnen Skripten organisiert, um ihre Unabhängigkeit zu gewährleisten. Zum Beispiel hat die `PlayerInput`-Komponente ein eigenes Skript, das sich ausschließlich auf die Verarbeitung von Benutzereingaben konzentriert.

- **Systeme:**
  - Systeme sind als separate Skripte oder Klassen implementiert. Jedes System agiert auf Entitäten mit bestimmten Komponenten. Zum Beispiel steuert das `PlayerMovementSystem` die Bewegung von Entitäten, die die `PlayerInput`- und `CharacterController`-Komponenten haben.

### Vorteile der ECS-Architektur:

- **Flexibilität:**
  - Entitäten können dynamisch mit verschiedenen Komponenten zusammengestellt werden, was die Flexibilität bei der Erstellung neuer Objekte im Spiel erhöht.

- **Wiederverwendbarkeit:**
  - Komponenten können leicht in verschiedenen Entitäten wiederverwendet werden, was die Entwicklung und Wartung vereinfacht.

- **Klare Trennung von Verantwortlichkeiten:**
  - Durch die klare Strukturierung von Entitäten, Komponenten und Systemen ist es einfach, Verantwortlichkeiten zu identifizieren und Änderungen vorzunehmen.

Die ECS-Architektur ermöglicht eine effiziente und skalierbare Entwicklung im Kontext der Spielentwicklung in Godot.



## Build- und Deployment-Prozesse:
   - *Continuous Integration (CI):*
      - In unserer CI-Pipeline setzen wir auf GitHub Actions. Bei jedem Pull Request wird automatisch eine CI-Pipeline ausgelöst.
    Die CI-Pipeline umfasst Schritte zur Code-Kompilierung.

   - *Continuous Deployment (CD):*
      - Der CD-Prozess wird nach erfolgreichem Abschluss der CI-Pipeline ausgelöst.
    Das CD-System erstellt automatisch .apk-Dateien für Android und das iOS-Äquivalent.
    Für die Bereitstellung auf iOS sind spezifische Schritte erforderlich, einschließlich des Signierens der App für die Veröffentlichung.
    Die generierten Artefakte werden in einem bestimmten Verzeichnis abgelegt, das für Entwickler zugänglich ist.

## Sicherheitsaspekte:
   - *Zugriffskontrolle und Datensicherheit:*
     - Da die App lokal arbeitet und keine dauerhafte Internetverbindung erfordert, liegt die Zugriffskontrolle und Datensicherheit hauptsächlich in der Verantwortung des Endnutzers und des Geräts.
     - Es ist wichtig, sicherzustellen, dass die lokal gespeicherten Daten, insbesondere sensible Benutzerinformationen, angemessen verschlüsselt sind, um unberechtigten Zugriff zu verhindern.

   - *Berechtigungen und App-Sandboxing:*
     - Auf mobilen Betriebssystemen wie iOS und Android ist die App üblicherweise in einer Sandbox-Umgebung eingeschränkt, wodurch der Zugriff auf bestimmte Ressourcen und Funktionen des Geräts begrenzt wird.
     - Stelle sicher, dass die App nur die notwendigen Berechtigungen anfordert und verwendet, um die Privatsphäre der Benutzer zu respektieren.

   - *Benutzerdatenschutz:*
     - Die App erhebt und speichert keinerlei personenbezogene Daten.
     - Da die App lokal arbeitet, werden zudem keine Informationen an externe Server übertragen.

   - *Bekannte Sicherheitsprobleme:*
     - Aktuell sind keine bekannten Sicherheitsprobleme vorhanden. Beachte jedoch, dass die lokale Sicherheit direkt von den Sicherheitsfunktionen des Betriebssystems und den Berechtigungen abhängt.

## Externe APIs oder Dienste:
   - Wir haben keine externen APIs oder Dienste verwendet.