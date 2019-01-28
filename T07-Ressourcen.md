Das zentrale Konzept von **REST** sind Ressourcen. Ressourcen sind ein relatives abstraktes, sehr generisches Konzept dafür man genauso gut die Begriffe „Ding“ oder „Objekt“ hätte verwenden können. Eine Ressource ist etwas worüber man reden kann. Sie bezeichnen sich durch zwei wesentliche Eigenschaften aus: 
o	Eine Ressource hat eine oder mehrere Repräsentationen, die sie ihrer Außenwelt zur Verfügung stellt und über die sie bearbeitet wird. Eine Repräsentation ist die Darstellung einer Ressource in einem definierten Format.
Damit ich eine Repräsentation für meinen Anwendungsfall auswerfen könnte, werde ich damit deren Schnittstelle zur Außenwelt beschreiben. Ich muss wissen, welche Informationen ich veröffentlichen will. Zur besseren Strukturierung werde ich folgende Ressourcenkategorien unterscheiden: 

**Primärressourcen:** gemeint sind damit diejenigen Konzepte, die sich in der Regel bei einem klassischen Anwendungsentwurf als zentrale Elemente entstehen. In unserem Fall sind folgendes die Primärressourcen einer Raumbuchung: BuchungsID, Buchungsdatum, Buchungsuhrzeit, Buchungsgebäude, Buchungsraum. Man kann sich die genannten Primärressourcen besser in Verbindung mit ihrer hypothetischen URI vorstellen:  http://localhost:3000/api/reservations/1
	http://localhost:3000/api/reservations
	http://example.com/reservationroomnumber/2111

**Listenressourcen:** sind Listen von Primärressourcen. In unserem Fall sind sie zum Beispiel: ****Buchungsliste****, Liste aller vorhandenen Räume, Liste aller gebuchten Räume, Liste aller angemeldeten Raumnutzer…

**Path Parameter:** der Pfad wird bezeichnet als der erste URI-Bestandteil, der auf den Hostnamen und den optionalen Port folgt. Beispiel: http://localhost:3000/api/reservations

**Query Parameter:** der Pfadanteil einer URI wird durch ein(optionales) >>? << von einem (ebenfalls optionalen) weiteren Anteil getrennt, der als Query bezeichnet wird. Beispiel: 
http://www.example.com/getbuchungids?123 

Ressourcen sind identifizierbar. Eine Ressource kann unter mehrere URIs gefunden werden.
