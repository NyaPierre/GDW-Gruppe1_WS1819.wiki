# **Externe APIS**
Ich habe mich für eine **Logdify-API** entschieden. 

Mit der **Lodgify-API** kann der Benutzer bestimmte Vorgänge über REST-Anforderungen ausführen, z. B. neue Buchungen erstellen oder eine Liste der neuen abrufen. Die Liste der Vorgänge, die von der API bereitgestellt werden, wird mit der Zeit immer größer. Derzeit stehen jedoch nur die verfügbaren API-Vorgänge in Verbindung zum Reservierungssystem.

Es gibt keine Anforderungslimits für die API-Aufrufe, aber jeder erkannte Missbrauch hat einen gesperrten Zugriff auf die API.

Alle Anfragen und Antworten akzeptieren nur das JSON-Format und geben dieses zurück.

## **BookingsApi**

Damit kann man alle buchungs- und anfragebezogenen Vorgänge finden. API-Schlüssel zum Authentifizieren und Autorisieren des Benutzers.
