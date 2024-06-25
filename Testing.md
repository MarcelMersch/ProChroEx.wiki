Um die Funktionalität und die Langlebigkeit der meisten Funktionen ( mit Ausnahme der Wetterfunktionen) zu gewährleisten, ist Testing unabdingbar.

##Tests:

Teste die Timer-Funktionen (resetAndStartTimer, updateTimer, etc.) auf korrekte Zeitberechnung und Speicherung.
Dafür wird die Testbibliothek Jest für javascript verwendet.
Da Jest nicht standardmäßig Chrome Extensions testen kann, wird Sinon-Chrome für ein Chrome-API Mockup genutzt.
Hierfür wird die background.test.js und die jest.config.js



