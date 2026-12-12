# Plan: Mijn Wijnkelder

## Idee

Een app om mijn eigen wijnen bij te houden, punten te geven en te onthouden waar ik ze kocht, zodat ik in de winkel snel weet of ik een wijn al eens dronk. Lijkt op Vivino, maar eenvoudiger en alleen met mijn eigen wijnen.

## Gebruikers en rollen

- Versie 1: alleen ikzelf. Geen aparte rollen.
- Later: mijn vrienden, als "connecties".
- Toestel: vooral gsm, in de winkel en aan tafel.

## Ambitie

- Nu: hobby, voor mezelf.
- Later misschien: verkopen met een abonnement (free, medium, large), omdat elke AI-vraag credits kost.
- Gevolg nu al: elke gebruiker krijgt van in het begin een eigen account.

## Versie 1 (moet)

- Een account aanmaken en inloggen.
- Een wijn zelf toevoegen, met de gegevens uit het deel "Gegevens" (inclusief punten, waar gekocht en prijs).
- Mijn lijst met wijnen bekijken en erin zoeken.
- Een wijn openen om alle gegevens te zien.

## Zou mooi zijn

- Een fles inscannen (foto van het etiket), waarna AI de gegevens invult.
- AI-suggesties: welke wijnen passen bij mijn smaak, op basis van mijn eigen wijnen.

## Later (parkeerlijst)

- Vrienden laten meedoen als "connecties". **Nu al voorbereiden:** elke wijn hoort bij een gebruiker (eigenaar), en het gedeelde commentaarveld bestaat al.
- In de AI-suggesties ook de wijnen van mijn connecties meenemen. **Nu al voorbereiden:** gegevens zo opbouwen dat een wijn later door meerdere gebruikers gedeeld kan worden.
- Abonnementen (free, medium, large). **Nu al voorbereiden:** accounts van in het begin en een teller voor AI-vragen per gebruiker.

## Nooit

- Mijn persoonlijke commentaar is nooit zichtbaar voor anderen.
- Geen wijn verkopen of bestellen via de app.
- Geen onbeperkte AI-vragen: er komt een limiet per gebruiker (het aantal bepalen we later).

## Gegevens

**Gebruiker**
- E-mailadres en naam (Supabase regelt het inloggen).

**Wijn** (hoort in versie 1 bij één gebruiker)
- Naam, jaar, kleur, land, druif, foto van het etiket.

**Mijn gegevens bij een wijn**
- Punten, waar gekocht, prijs.
- Persoonlijk commentaar: alleen voor mij, nooit zichtbaar voor anderen.
- Gedeeld commentaar: later zichtbaar voor mijn connecties. In versie 1 ziet alleen ik het.

**Nog niet:** connecties tussen gebruikers en een wijn die meerdere gebruikers delen. Zie open vragen.

## Schermen en gebruikersverhalen

- Als wijnliefhebber wil ik in de winkel snel zien of ik een wijn al dronk, zodat ik geen miskoop doe.
- Als wijnliefhebber wil ik na het proeven punten geven en noteren waar ik de fles kocht, zodat ik hem later terugvind.
- Schermen versie 1: inloggen, mijn wijnen (lijst met zoekbalk), wijn toevoegen, één wijn bekijken.
- Schermen later: scannen, AI-suggesties.

## Huisstijl

- Naam: Mijn Wijnkelder
- Sfeer: wijnrood en goud, warm en rustig.
- Grote knoppen, eerst ontworpen voor de gsm.
- Kleuren (hex-codes), lettertypes en toon: nog te bepalen.

## Tools

Claude Code, GitHub, Vercel, Supabase, Anthropic API

## Aandachtspunten en risico's

- **Te veel ineens:** versie 1 blijft klein. Scan en AI-suggesties komen pas daarna.
- **Moeilijk later:** vrienden en delen veranderen de databank. Daarom nu al accounts en een eigenaar per wijn.
- **AI-kosten:** zodra AI in de app komt, een limiet per gebruiker instellen. Dat geldt ook voor een eventueel abonnement.
- **AI leest een etiket verkeerd:** bij de scan moet ik de ingevulde velden kunnen nakijken en aanpassen.
- **Privacy (AVG):** met vrienden worden e-mailadressen en smaak zichtbaar voor anderen. Bewaar zo weinig mogelijk en toon nooit meer dan nodig.
- **Geheimen in de code:** sleutels van de AI en de databank komen nooit op GitHub.
- **Verkopen:** wie geld vraagt, heeft voorwaarden, een privacyverklaring en een ondernemingsnummer nodig. Informeer je op tijd.
- **Testen:** probeer de app op een gsm en laat iemand anders ze proberen.

## Open vragen

- Punten op 5 of op 100?
- Zien connecties later ook mijn punten, of alleen het gedeelde commentaar?
- Hoe bewaar ik dezelfde wijn bij verschillende gebruikers (één gedeelde wijn met per gebruiker eigen punten, of per gebruiker een eigen kopie)? Beslissen voor we connecties bouwen.
- Welke velden zijn verplicht en welke niet?
- Komt de foto van het etiket al in versie 1 (zonder scan), of pas bij de scan?
- Hoeveel AI-vragen per dag per gebruiker, en wat doen we als de limiet bereikt is?
- Hex-codes, lettertypes en toon ("je" of "u").
