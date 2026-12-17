# Sokken- en ondergoed-app demo

Een klikbare demo van een app voor een webshop met sokken en ondergoed, gemaakt door Stufio. Alles staat in `index.html`, zonder foto's.

Het idee: de hele winkel in een eigen app, als extra verkoopkanaal naast de webshop. Klanten kopen steeds opnieuw dezelfde sokken en hetzelfde ondergoed. De app onthoudt per gezinslid de maat, herinnert ze als het tijd is voor een nieuw pak (sokken na een halfjaar, kinderen die groeien), en opnieuw bestellen gaat met één tik, ook vanuit de melding.

De app opent in de winkel (tabblad Winkel), met bovenaan één kaart met wat het eerst nodig is. Alle herinneringen staan op het tweede tabblad, Vandaag; daarna komen Mijn gezin (per gezinslid de maten en de herinneringen) en Account (spaarpunten en bestellingen).

Een bezoeker kan naam en kleur zelf aanpassen: op een pc links naast de telefoon, op een telefoon met de knop Pas aan of onder Account. Het adres past zich dan aan, zodat de link hetzelfde laat zien. Je kunt het ook zelf in het adres zetten:

- `?beeren` is een korte link voor een bedrijf uit de lijst `BEDRIJVEN` in `index.html`; een woord dat daar niet in staat wordt zelf de naam (`?voetje` wordt Voetje)
- `?bedrijf=Naam` zet de naam van het bedrijf in de app
- `&kleur=0a6e8a` zet de huiskleur (zes tekens, zonder #)

Een paar tellen na het openen komt de eerste melding vanzelf. Meer meldingen: op een pc met de knop Toon een melding, op een telefoon met het belletje op Vandaag of de knop onder Account.

Klant Sanne, Mark en dochter Noor, de producten en de prijzen zijn verzonnen. De verpakkingen tekent de pagina zelf, zonder merken.

## Een bedrijf toevoegen

Zet één regel in de lijst `BEDRIJVEN` in `index.html`:

```js
sokkenhuis: { naam: 'Sokkenhuis Voorbeeld', kleur: '#0a6e8a' },
```

- het woord vooraan wordt de korte link: `.../?sokkenhuis`
- `naam` is de naam zoals hij in het dashboard staat; het dashboard herkent het bedrijf daaraan
- `kleur` mag weg
- `toon` mag erbij als het bedrijf zich zelf anders noemt, bijvoorbeeld `toon: 'Ondergoed en Sokken Kopen'`; die naam staat dan in de app
- bij een bedrijf uit de lijst zegt de demo er vanzelf bij dat de naam alleen als voorbeeld in de app staat

Zonder regel in de lijst werkt het ook: `?bedrijf=Naam&kleur=0a6e8a`.
