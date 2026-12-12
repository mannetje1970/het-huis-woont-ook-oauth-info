# Privacyverklaring

Laatst bijgewerkt: 12 december 2026

## Doel en reikwijdte

Deze verklaring geldt voor de persoonlijke Google Nest-koppeling van Het huis woont ook. De koppeling is niet-commercieel en wordt uitsluitend gebruikt door de eigenaar van het betreffende Google Home- en Nest-account.

## Gegevens die de koppeling gebruikt

Na uitdrukkelijke toestemming kan Google toegang geven tot informatie over geselecteerde Nest-apparaten en de woningstructuur. De lokale adapter gebruikt alleen thermostaatgegevens die nodig zijn voor het experiment, waaronder:

- temperatuur;
- relatieve luchtvochtigheid;
- verbindingsstatus;
- verwarmingsstatus;
- thermostaatmodus;
- setpoints en eco-status, indien beschikbaar.

Google kan binnen dezelfde toestemming ook huisnaam, ruimtenamen, postcode en technische apparaatidentificaties beschikbaar stellen. De adapter neemt deze gegevens niet op in de lokale tijdlijn.

## Opslag en beveiliging

OAuth-clientgegevens en het refresh-token worden uitsluitend lokaal opgeslagen in macOS Sleutelhanger. Genormaliseerde metingen worden lokaal bewaard op de computer waarop Het huis woont ook draait. Geheimen en meetgegevens worden niet in deze openbare repository opgeslagen.

## Delen en verkoop

Voor de optionele stem- en patroonproef kan de eigenaar per aanvraag één korte, kwalitatieve samenvatting van waargenomen temperatuur, vochtigheid en verwarmingsactiviteit naar de OpenAI API sturen. De proef toont vooraf de samenvatting. OpenAI verwerkt die samenvatting om een formulering of een onderzoeksvraag voor te stellen. Toetsing op latere metingen gebeurt lokaal. Exacte waarden, tijdstippen, de meetgeschiedenis, Google-identificaties, autorisatiegegevens en andere huisgegevens blijven buiten deze uitwisseling.

De aanvraag vraagt OpenAI de reactie niet voor later API-gebruik op te slaan (`store: false`). OpenAI gebruikt API-invoer standaard niet voor modeltraining. Onder de standaardinstellingen kunnen API-gegevens tot 30 dagen worden bewaard voor misbruikcontrole, behoudens toepasselijke uitzonderingen. Zie [OpenAI's uitleg over API-gegevens](https://developers.openai.com/api/docs/guides/your-data). De eigenaar kan de proef eenvoudig achterwege laten door de aanvraag niet te verzenden.

Nest-gegevens worden niet verkocht, verhuurd of gebruikt voor advertenties of openbare bewonersprofielen. Het gebruik van informatie ontvangen via Google API's voldoet aan het [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), inclusief de Limited Use-vereisten.

## Alleen-lezen ontwerp

Google biedt voor deze Nest-koppeling geen afzonderlijke alleen-lezen toestemming. De verleende toestemming kan technisch ook bediening toestaan. De lokale adapter beperkt dit door uitsluitend gegevens op te vragen. Er is geen commandoroute geïmplementeerd om temperatuur, modus of setpoints te wijzigen.

## Intrekken en verwijderen

De gebruiker kan de Google-koppeling op elk moment intrekken via de beveiligings- en verbindingsinstellingen van het eigen Google-account. Lokale meetgegevens en Sleutelhanger-items kunnen afzonderlijk worden verwijderd op de computer waarop het project draait.

## Contact

Het contactadres voor vragen over toestemming en gegevensverwerking staat op het officiële Google OAuth-toestemmingsscherm van de applicatie.
