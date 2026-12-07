# Plan voor US-102

## Doel
Voeg aan iedere berekende declaratie een goedkeuringsniveau toe dat afhangt van het uiteindelijk uit te keren bedrag, met een drempel van €250.

## Analyse
- `src/vergoeding/tarieven.js` bevat de declaratieregels en maximumbedragen per categorie (regels 10–16); hier hoort ook de goedkeuringsdrempel als constante thuis.
- `src/vergoeding/bereken.js` berekent de kilometervergoeding afzonderlijk (regels 23–29) en kapt andere declaraties af op het categor maximum (regels 31–40). Beide resultaatpaden geven een `opbouw` terug, maar bevatten nog geen goedkeuringsniveau. Voor gewone declaraties is `uitTeKeren` op regel 36 al het bedrag na aftopping.
- `test/vergoeding.test.js` bevat de unit tests voor `berekenVergoeding` (regels 5–39), waaronder een test voor aftopping (regels 26–31). De gevraagde bedraggrenzen en het hotelgeval zijn nog niet getest.
- `src/server.js` retourneert het resultaat van `berekenVergoeding` rechtstreeks (regel 15); de bestaande response kan dus het nieuwe veld doorgeven zonder aparte serverwijziging.

## Stappen
1. Voeg in `src/vergoeding/tarieven.js` een geëxporteerde constante voor de goedkeuringsdrempel van €250 toe.
2. Werk `src/vergoeding/bereken.js` bij zodat ieder resultaat in `opbouw.goedkeuring` `manager` bevat als het berekende uit te keren bedrag hoger is dan de drempel, en anders `teamleider`. Bepaal dit na afronding en na eventuele categorale aftopping; gebruik dezelfde regel ook voor de kilometerroute.
3. Breid `test/vergoeding.test.js` uit met tests voor de twee grensbedragen en een afgetopte hotelnota; controleer telkens zowel het uit te keren bedrag als `opbouw.goedkeuring`.

## Tests
- Declaratie met uitkering van exact €250,00: `opbouw.goedkeuring` is `teamleider`.
- Declaratie met uitkering van €250,01: `opbouw.goedkeuring` is `manager`.
- Hotelnota van €300,00 met maximum €250: `uitTeKeren` is €250,00 en `opbouw.goedkeuring` is `teamleider`, ongeacht het ingediende bedrag.
- Voer de bestaande vergoeding-unit-tests uit met `node --test test/vergoeding.test.js` om regressies in aftopping en bestaande berekeningen te signaleren.

## Buiten scope
- Geen wijzigingen aan workflows, `package.json`, dependencies, API-endpoints of validatieregels.
- Geen wijziging aan bestaande vergoedingsbedragen of categorale maxima.
- De implementatie-PR voert de code- en testwijzigingen uit; dit plan wijzigt alleen documentatie.

## Risico's en open vragen
- De acceptatiecriteria noemen geen expliciete behandeling van kilometerdeclaraties, maar vereisen `goedkeuring` in `opbouw` van het resultaat. Dit plan past daarom dezelfde drempelregel op die route toe.
- De PR-beschrijving bij de implementatie hoort `Plan voor #102` te vermelden en mag het issue niet sluiten.
