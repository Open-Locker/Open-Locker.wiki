# Weekly 28.01.2025

## Hardware

* Markus hat ein paar Bauteile zum probieren, die man sich bei einem Live Termin mal anschauen kann, und möchte sie über die Woche ausprobieren
* Bedarf für Termin im Mitwirklabor oder Discord besteht nicht
* Über die DIN konnte Kristian wegen Copyright nicht viel herausfinden

## MVP

Simon hat sich zu MVP User Stories Gedanken gemacht:

### User

A user is someone who is interested in lending items.

As a user I want to:

* see available items
* lend items
* return items
* see a list of lent items

#### Lend Items

* Angenommen der Nutzer ist im WLAN
* Der Nutzer loggt sich mit Nutzername und Kennwort ein
* Der Nutzer sieht die Liste der ausgeliehenen Gegenstände und einen Button, um Gegenstände auszuleihen
* Wenn der Nutzer auf den Button zum ausleihen drückt, bekommt er eine Liste von ausleihbaren Gegenständen
* Der Nutzer wählt einen Gegenstand aus, bestätigt die Auswahl, der Schrank springt auf und der Gegenstand gilt als ausgeliehen
* Der Nutzer wird erinnert, das Fach zu schließen
* Der Nutzer wird auf die Frontpage geleitet

#### Return Items

* Angenommen der Nutzer ist eingeloggt und im WLAN
* Der Nutzer wählt aus seiner Liste der ausgeliehenen Gegenstände einen Gegenstand aus und klickt zurückgeben an
* Der Schrank springt auf
* Der Nutzer legt den Gegenstand in den Schrank und schließt die Tür
* Der Nutzer bekommt eine Bestätigung über die erfolgreiche Abgabe

### Owner

An owner is someone who has a locker and wants to provide items to users

As the owner of the locker I want to:

* change the name of my locker
* set the compartment count
* set the content of the compartments
* see a list of lent items
* see who lent the item
* grant access to specific users

## Frontend

* Simon muss sich noch Flutter vs. React Native angucken, Sarah und Merlin gucken sich noch Flutter an

## Backend

* Java ist jetzt doch wieder auf dem Tisch, da Lukas weniger Zeit hat und die übrigen Backendentwickler 50/50 Java/PHP Entwickler sind
* Hier versuchen wir einen Termin zu finden, um beides einmal miteinander zu vergleichen

## UI

* Osama zeigt das Design vom Hameln Hack Prototypen. Es gibt viele coole Features, aber für den MVP müssen wir eine abgespecktere Version erstellen.
* Ein Ablauf der Interaktionen des Nutzers mit der App befindet sich im Abschnitt zum MVP
* Als ersten Schritt konzentrieren wir uns auf den Nutzer und simulieren Adminfunktionalität durch direkte Datenbankzugriffe. Ein Adminpanel kommt dan im nächsten Schritt.