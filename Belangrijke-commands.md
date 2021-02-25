Om het project op het best te laten draaien, moet je alle commands uitvoeren die hieronder staan aangegeven.

## Composer
De composer gebruiken we om dependecies binnen te halen van het project. Hiervoor gebruiken we `composer install` of `composer i`. Hierdoor worden alle packages opgehaald, die staan aangegeven in het bestand `package.json`.

##  Npm
Npm compileert bestanden die naar de public map worden gezet. Als je bijvoorbeeld 10 losse Javascript bestanden hebt, wordt daarvan één gemaakt waaraan alles terecht komt. Een website doet er langer over om meerdere bestanden in te laden, dan maar één groter bestand.

Voor npm hoef je bij dit project maar een command te kennen, namelijk `npm run watch`. Dit betekent dat `npm` blijft opletten of je Javascript, css, ect aanpast. Wanneer dat het geval is, dan doet het automatisch die bestanden compileren.

## Artisan
Migration zijn gemaakt om makkelijk de database aan te passen, zodat het op elke computer hetzelfde staat. Dit betekent dat je geen oudere migration-scripts mag aanpassen. Als je een tabel wilt aanpassen, dan moet je hiervoor een aparte migration voor schrijven. Dit is omdat je een migration-script maar eenmalig uitvoert. Tenzij je het met opzet doet, bijvoorbeeld als je de database helemaal opnieuw wilt maken.

Om alle commands te zien van migration, type je in de terminal `php artisan` en scroll je naar de migration. Om alle migrations uit te voeren die nog nooit zijn uitgevoert, doe je `php artisan migrate`.

Als je wilt dat de database wordt gevuld met testdata, dan kan je het command `php artisan db:seed` uitvoeren. Dit doe je dan na de migration, want anders bestaan de tabellen nog niet.