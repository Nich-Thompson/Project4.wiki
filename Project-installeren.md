## Toelichting

In dit bestand zullen we stap voor stap door de installatie gaan om het project werkend op je computer te krijgen. Ga nauwkeurig langs alle stappen zodat er niks mis kan gaan en dat het project goed staat ingesteld.

De Softare & tools die nodig zijn voor het project, staan in het document "samenwerkingsafspraken". Om een website lokaal startend te krijgen, zijn daarvoor een aantal benodigheden. Aangezien Laravel de website kan hosten, heb je alleen nog MySql nodig om een database te maken. De enige keer dat we binnen MySql gaan werken, is letterlijk 'CREATE DATABASE'. Voor alle andere queries gaan we werken in Laravel.

## Inhoudsopgave

1. Phpstorm installeren*
1. Studentenlicensie activeren*
1. MySql installeren*
1. Database aanmaken
1. Composer installeren*
1. Laravel installeren*
1. Project binnenhalen
1. Project instellen

*= Niet verplicht

## 1: Phpstorm installeren
..

## 2: Studentenlicensie activeren
Studenten kunnen bij Jetbrains een gratis licensie via hun school-account. Hiervoor heb je jouw schoolemailadres nodig.

1. Ga naar 'Jetbrains student licensie' via de volgende link: https://www.jetbrains.com/student/
2. Druk op de grote blauwe knop 'Apply now' bij het kopje 'How do I apply?'
3. Vul het formulier in zoals op de volgende afbeelding staat aangegeven: https://drive.google.com/file/d/1hwjzl9Kud81Ndvc4yqDA9VAUGKEkMqQj/view?usp=sharing

4. Druk op de knop 'Apply for free products'
5. Als het goed is krijg je nu een licensie-key die je moet invoeren in PhpStorm

## 3: MySql installeren
1.

## 4: Database aanmaken
1. Open MySql
1. Maak een nieuwe connectie aan
1. Maak op basis van de afbeelding een nieuwe connectie *zonder* wachtwoord. We gebruiken voor nu een lokale database. 
1. Voer daarna de volgende sql-query uit `CREATE DATABASE InspectieTool;`

## 5: Composer installeren
Waarvoor zou je Composer moeten gebruiken? Laravel gebruikt composer om de dependencies te beheren. Dependencies zijn packages die worden gebruikt binnen het project.
1. Ga naar de volgende website om de composer te downloaden: https://getcomposer.org/download/ . Daar krijg je de optie om een `.exe` te downloaden en runnen of je gebruikt de command lines. Deze kun je uitvoeren in git of in `.cmd`.
2. Voer de commands uit of run de `.exe`.
3. Volg alle stappen om composer te installeren.

## 6: Laravel installeren
Om Laravel te installeren heb je de vorige stap nodig om de Composer op je computer te zetten.
1. Voer het command `composer global require laravel/installer` uit in cmd. (Type cmd in de zoekbalk van Windows)

## 7: Project binnenhalen
_Opmerking: Het was me niet helemaal duidelijk hoe je zonder dat je in een project zit een ander project kan inladen. Daarom moet je hiervoor een bestaand project/map openen om vervolgens de stappen verder te volgen_

Open Phpstorm met een bestaand project..
1. Ga naar tabje VCS | Checkout from Version Control | Git.
2. Voer in URL het git-project, dus https://github.com/Nich-Thompson/Project4.git
3. Bepaal daarna de locatie van het project
4. Als je nog niet ingelogd bent, moet je inloggen met de gegevens van Github. Gebruik daarvoor je emailadres en je wachtwoord.
5. Test de connectie, voordat je het project binnenhaalt
6. Haal het project binnen en open het

## 8: Project instellen
Als het goed is mist er één bestand, namelijk het `.env` bestand. In dit bestand staan erg persoonlijke gegevens die niet op Github mogen staan, dus dat willen we ook zo houden. Github kan het bestand ook niet uploaden, aangezien het type `.env` staat aangegeven in gitignore. Git-ignore zegt tegen Github welke bestanden wel en niet mogen worden geüpload. Dit geld ook voor alle dependecies.

1. Er bestaat misschien geen `.env`, maar wel een `.env.example`. Kopier en plak dit bestand en verander de naam naar `.env`. Het `.env.example` hoeft ook niet worden verwijderd, omdat die dan bij iedereen verwijderd wordt.