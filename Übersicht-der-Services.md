# Transportservice

Die Aufgabe dieses Services ist es, Transportdaten zu Ziel und ID eines zu liefernden Objekts bereitzustellen. 

Sobald ein Smoothie geclaimt wird, empfängt dieser Service die notwendigen Daten über einen Broker und legt sie in MongoDB ab. Von dort aus werden die Daten in regelmäßigen Abständen ausgelesen und mithilfe von AJAX an den Browser des Zulieferers übertragen. Dieser Zulieferer kann dann dort die Transportaufträge in einer Tabelle einsehen und die Auslieferung bestätigen. Tut er das, so wird der zugehörige Eintrag aus der Datenbank gelöscht.

***