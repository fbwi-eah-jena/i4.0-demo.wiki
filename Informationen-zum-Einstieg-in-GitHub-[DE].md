# Repository

Ein **Repository** fasst ein Projekt zusammen und enthält alle zugehörigen Dateien. Das Repository dieses 
Projektes heißt "i4.0-demo". 

***

# Branch

Mithilfe von **Branches** können verschiedene Softwareversionen gleichzeitig bearbeitet und verwaltet werden. Der "master"-Branch ist hierbei der Branch für fertigen, funktionierenden Code, der jederzeit ausführbar sein sollte.

Erstellt man einen neuen Branch, so erstellt man eine Kopie des master-Branches zum Zeitpunkt des Erstellens. Wenn jemand Veränderungen im master-Branch vornimmt, während ein weiterer Branch existiert, so kann man sich diese Änderungen herunterladen. 


## Einen Branch erstellen

1. Zur Startseite des Repositorys wechseln
2. Das Dropdown mit "branch: master" öffnen
3. Den neuen Branch-Namen in das edit-Feld eintippen
4. "Create branch" auswählen oder auf Enter drücken

***

# Commits

Änderungen, die man nach dem Bearbeiten speichern will, werden **Commits** genannt.
Zu jedem Commit gehört noch eine Commit message. Dies ist eine Beschreibung des Commits, in der man bspw.
erklären kann, wieso welche Änderungen vorgenommen wurden.

Die Commits sind dann auch nach dem commit noch alle in der "History" einer Datei vorhanden.
Sieht man sich einen solchen commit dann an, so werden gemachte Veränderungen angezeigt. Eine rot markierte
Zeile steht für etwas, das entfernt wurde und in einer grün markierten Zeile wurde etwas hinzugefügt.

Commits, sie nicht im master-Branch vorgenommen wurden, werden nicht automatisch in ihn übernommen sondern 
bleiben zunächst nur im jeweiligen Branch. _Siehe Pull Request_

## Veränderungen vornehmen und committen

1. Die zu verändernde Datei anklicken
2. Auf das Stift-Symbol in der oberen rechten Ecke zum Bearbeiten klicken
3. Veränderungen vornehmen
4. Einen Commit-Namen und eine Commit-Beschreibung verfassen
5. Auf "Commit changes" klicken

***

# Pull Request

Öffnet man einen **Pull Request**, schlägt man seine Veränderungen, die man gemacht hat, zur
Übernahme vor. Gleichzeitig bittet man um Feedback und darum, die Änderungen in die anderen Branches zu übernehmen.

Ähnlich wie bei Commits werden bei Pull Requests Änderungen in grün und rot hervorgehoben.

Sobald man einen Commit gemacht hat, kann man einen Pull Request öffnen. Dazu muss der Code noch nicht fertig sein,
es kann bereits eine Diskussion gestartet werden.

## Einen Pull Request öffnen

1. Auf den "Pull Request"-Tab klicken
2. Auf "New pull request" klicken
3. Den eigenen, veränderten Branch auswählen, um ihn mit z.B. "master" zu vergleichen
4. Die Änderungen werden nun farblich hervorgehoben
5. Auf "Create Pull Request" klicken
6. Einen Titel und eine Beschreibung eingeben
7. Bestätigen

## Einen Pull Request mergen

Hiermit übernimmt man die Änderungen des Pull Requests in den master-Branch

1. Auf "Merge pull request" klicken
2. Auf "Confirm merge" klicken

Nun kann auch der Branch gelöscht werden, da seine Änderungen in den master-Branch übernommen wurden.

***

# Dateien hoch- und herunterladen
## Dateien hochladen

1. In der Repository-Übersicht "Upload files" auswählen
2. Dateien in das Feld ziehen oder Ordnerpfad auswählen
   (Anm.: Die Anzahl der gleichzeitig hochzuladen Dateien darf 100 nicht überschreiten)
3. Einen Commit-Titel und -Message eingeben
4. Unter den Eingabefeldern auswählen, in welchen Branch die Dateien hochgeladen werden sollen
5. Mit "Commit changes" bestätigen

(Anm.: Dateien können auch über die command line und GitHub Desktop hochgeladen werden)

Am einfachsten ist es, die gewünschte Ordnerstruktur zunächst auf dem Rechner abzubilden und dann nur noch den fertigen Ordner z.B. in das Feld zum Hochladen zu ziehen.

## Dateien herunterladen

Alle Dateien eines Repositorys können heruntergeladen werden.

1. In der Übersichtsseite des Repositorys auf "clone or download" klicken
2.  a) "Open in Desktop" _(siehe GitHub Desktop)_ (Dateien werden in GitHub Desktop geöffnet)
   
    b) "Download ZIP" (eine ZIP-Datei mit allen Dateien aus dem Repository wird erstellt und kann gedownloadet werden)

***

# Issues

Mit **Issues** ist es möglich, Bugs oder Probleme eines Repositorys anzulegen, um sie dann zu bearbeiten.

## Issues anlegen

1. Auf die Hauptseite des Repositorys navigieren
2. In der oberen Leiste "Issues" auswählen
3. Auf "New issue" klicken
4. Titel und Beschreibung eingeben
5. Auf "Submit new issue" klicken

***

# GitHub Desktop

GitHub Desktop ist eine Software, die man auf seinem Computer installieren kann, um lokalen Code mit GitHub.com 
zu synchronisieren. 

GitHub Desktop kann [hier](https://desktop.github.com/) heruntergeladen werden. 

Nachdem man sich mit seinem GitHub-Konto bei GitHub Dekstop angemeldet hat, kann man Code hoch- oder herunterladen.

Der einfachste Weg, seinen Code in GitHub Desktop einzufügen, ist, die Dateien in den Startscreen zu ziehen.
Dabei wird ein _Repository_ aus den Dateien erstellt.

## Commit mit GitHub Desktop

1. Zum "Changes"-Tab navigieren
2. Auf "commit" klicken

Bevor man seinen Code uf GitHub.com hochladen kann, muss man mindestens einen commit gemacht haben.
Nach jeder Änderung sollte man einen neuen commit anlegen. 

Diese commits werden lokal gespeichert und können erst auf GitHub.com gesehen werden, wenn sie hochgeladen
werden.


## Code hochladen ("Push") mit GitHub Desktop

1. Auf "Publish" in der rechten oberen Ecke klicken
2. GitHub Desktop fragt nun, welche Art von _Repository_ man erstellen möchte
   (Nur public Repository ist kostenlos)
3. Nach dem Push existiert das Repository lokal auf dem Computer und auf GitHub.com

Lokal kann auch ohne Internetverbindung gearbeitet werden. Gemachte Veränderungen müssen synchronisiert werden, 
um sowohl lokal als auch online gleich zu sein. Der zugehörige Button ist rechts oben in GitHub Desktop.


## Code herunterladen mit GitHub Desktop

Hier gibt es zwei Möglichkeiten:

### Pull changes

Mit Klick auf den "Sync"-Button oben rechts in GitHub Desktop kann Code, der online vorhanden ist, auf 
GitHub Desktop heruntergeladen werden. So werden z.B. online vorhandene Änderungen lokal übernommen.
Hierbei werden allerdings auch automatisch alle eigenen lokalen Veränderungen hochgeladen, die man noch
nicht gepusht hatte.

### Clone a repository

Mit Klick auf den "Clone in Desktop"-Button auf GitHub.com wird eine Kopie des Repositorys auf GitHub Desktop 
übernommen.

***

# Wiki

Mit Wiki-Einträgen können Sachverhalte erklärt oder eine Dokumentation vorgenommen werden. 

## Eine Wiki-Seite erstellen

1. Auf die Startseite des Repositorys wechseln
2. In der oberen Leiste "Wiki" auswählen
3. Rechts oben auf "New Page" klicken
4. Titel und Seiteninhalt eingeben
5. Auf "Save Page" klicken

## Eine Wiki-Seite bearbeiten

1. Auf die Startseite des Repositorys wechseln
2. In der oberen Leiste "Wiki" auswählen
3. Auf den Namen der zu bearbeitenden Seite klicken
4. Rechts oben auf "Edit" klicken
5. Seite bearbeiten
6. Auf "Save Page" klicken

## Eine Wiki-Seite löschen

1. Auf die Startseite des Repositorys wechseln
2. In der oberen Leiste "Wiki" auswählen
3. Auf den Namen der zu bearbeitenden Seite klicken
4. Rechts oben auf "Edit" klicken
5. Rechts oben auf "Delete Page" klicken
