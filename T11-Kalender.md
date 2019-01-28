Jedes mit **Nylas** verbundene Konto kann über null oder mehr Kalender verfügen, und jeder Kalender verfügt über eine Sammlung einzelner Ereignisse. Das Kalenderobjekt ist sehr einfach und dient meistens als Container für Ereignisse. Das Flag read_only in einem Kalender gibt an, ob Sie seine Eigenschaften ändern oder Änderungen an den Ereignissen vornehmen können.

Der Kalenderendpunkt unterstützt Paginierung (obwohl die meisten Benutzer nur wenige Kalender haben) und Ansichten.

**Anbieter-unterstützte Kalender**
Der Hauptkalender des Kontos hat normalerweise den gleichen Namen wie die E-Mail-Adresse oder wird manchmal einfach als "Kalender" bezeichnet. Benutzer verfügen möglicherweise auch über andere benutzerdefinierte Kalender oder haben Zugriff auf freigegebene Teamkalender. Weitere Informationen finden Sie unter Ereignisse.

Ereignisse können in Kalendern angezeigt, hinzugefügt, geändert und gelöscht werden, wobei read_only falsch ist. Änderungen werden automatisch mit dem Anbieter synchronisiert.

**Der Kalender "E-Mail-Benachrichtigung"**
Alle Konten enthalten außerdem einen speziellen Kalender namens "E-Mail-Ereignisse", der Ereigniseinladungen enthält, die an das Postfach des Benutzers gesendet wurden. Dieser Kalender ist schreibgeschützt. Das bedeutet, dass Ereignisse nicht hinzugefügt, aktualisiert oder gelöscht werden können. Die Ereignisse können jedoch an RSVP gesendet werden. Weitere Informationen finden Sie in der Dokumentation zu Ereignissen.