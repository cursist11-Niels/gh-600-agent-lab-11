# Plan voor #2: US-102

## Doel
Geef voor elke declaratie in de opbouw aan of de teamleider of manager het uiteindelijke uit te keren bedrag moet goedkeuren.

## Analyse
- `src/vergoeding/tarieven.js:6-16` bevat het kilometertarief en de maxima per categorie; hotel is gemaximeerd op €250 en ov heeft geen maximum.
- `src/vergoeding/bereken.js:23-29` berekent en rondt kilometervergoedingen afzonderlijk af; de opbouw bevat daar nog geen goedkeuring.
- `src/vergoeding/bereken.js:31-41` leest het bedrag, past het categoriemaximum toe en rondt af; ook deze opbouw bevat nog geen goedkeuring. De vergelijking moet het geretourneerde `uitTeKeren` gebruiken, niet `ingediend`.
- `src/vergoeding/bereken.js:44-46` begrenst de vergoede kilometers op 150; tegen het huidige tarief is een kilometervergoeding maximaal €34,50.
- `test/vergoeding.test.js:5-39` test bestaande berekeningen en aftopping, maar niet het goedkeuringsniveau. `src/server.js:15` geeft het berekeningsresultaat rechtstreeks door.

## Stappen
1. Voeg eerst in `test/vergoeding.test.js` de onderstaande gerichte tests toe en controleer met `node --test test/vergoeding.test.js` dat ze falen doordat `opbouw.goedkeuring` ontbreekt.
2. Exporteer in `src/vergoeding/tarieven.js` een constante `GOEDKEURING_DREMPEL` met waarde 250.
3. Importeer de constante in `src/vergoeding/bereken.js`. Bereken in beide resultaatpaden `uitTeKeren` eenmaal, na toepassing van de bestaande maxima en afronding. Voeg aan beide `opbouw`-objecten `goedkeuring` toe: `manager` als `uitTeKeren > GOEDKEURING_DREMPEL`, anders `teamleider`. Gebruik voor beide paden dezelfde vergelijking en behoud de bestaande velden en validatie.
4. Controleer de gerichte tests en voer daarna `npm run check` uit voor lint en de volledige testsuite. Vermeld in de implementatie-PR wat en waarom is gewijzigd, de uitvoer van `npm run check` en de risico's.

## Tests
- Ov van €250,00 levert €250,00 en `teamleider`; ov van €250,01 levert €250,01 en `manager`.
- Een hotelnota van €300 levert €250, `afgetopt: true` en `teamleider`.
- Een opleiding van €1.000 levert €1.000 en `manager`.
- Een kilometerdeclaratie van 1 km levert €0 en `teamleider`; 151 km levert €34,50 en `teamleider`, met behoud van de bestaande kilometeropbouw.
- Een kilometerdeclaratie van 200 km levert 150 vergoede kilometers, €34,50 en `teamleider`.
- Ov van €250,004 rondt af naar €250,00 en geeft `teamleider`; ov van €250,006 rondt af naar €250,01 en geeft `manager`. Zo wordt getest dat het geretourneerde bedrag de doorslag geeft.
- Bestaande tests blijven ongewijzigd slagen.

## Buiten scope
- Geen wijzigingen aan server, frontend, workflows, `package.json`, dependencies, validatie of bestaande tarieven en maxima.
- Dit plan bevat geen implementatie; die volgt pas na menselijke goedkeuring.

## Risico's en open vragen
- De huidige kilometervergoeding kan de drempel niet overschrijden; de test controleert daarom de aanwezigheid van de regel op dat afzonderlijke pad.
- De bestaande acceptatiecriteria noemen alleen centbedragen; dit plan gebruikt het afgeronde, daadwerkelijk uit te keren bedrag ook bij invoer met meer decimalen. Een developer kan deze interpretatie bij de plangoedkeuring bevestigen.
