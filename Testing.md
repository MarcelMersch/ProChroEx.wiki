Um die Funktionalität und die Langlebigkeit der meisten Funktionen ( mit Ausnahme der Wetterfunktionen) zu gewährleisten, ist Testing unabdingbar.

Die meisten Timer-Funktionalitäten, sowie der Fokus Mode werden aufgrund der Einfachheit manuell getestet.

Die Wetterfunktion wird auf die globale Abfragemöglichkeit geprüft mithilfe eines Unit-Tests.
Der Test funktioniert mithilfe von Puppeteer und Jest, einer JS-Bibliothek und einem Automatisierungstool.
Zu finden ist der Test in der wetter.test.js und in der Package.json



