# Mijn voortgang (in beelden)

## Het tekenen van een enkele kubus

Ik wilde de kubus opbouwen uit meerdere individuele kubussen. Hiervoor moest ik eerst een enkele kubus maken.

![Mislukte enkele kubus](./img/rubiks-screenshot-1.png)

Zoals hier te zien is was mijn eerste poging een spectaculaire mislukking, maar na wat gepriegel kwam ik tot het volgende resultaat.

![Enkele kubus](./img/rubiks-screenshot-2.png)

Voor het tekenen van de kubus gebruik ik de volgende HTML. Elke span representeert hier een zijde van de kubus.

```
<div>
  <span></span>
  <span></span>
  <span></span>
  <span></span>
  <span></span>
  <span></span>
</div>
```

## Het positioneren van meerdere kubussen:

De volgende stap was om meerdere kubussen te combineren tot een enkele Rubiks kubus. Initieel had ik de kubus met de `position` property in het midden van de scène geplaatst. Mijn eerste idee was dus om de individuele kubussen een andere positie te geven. Dit gaf het volgende resultaat.

![Eerste poging positioneren kubussen](./img/rubiks-screenshot-3.png)

![Eerste poging positioneren kubussen](./img/rubiks-screenshot-4.png)

En met nog meer kubussen nu ook gepositioneerd op de z-as.

![Tweede poging positioneren kubussen, nu ook op de z-as](./img/rubiks-screenshot-5.png)

Op dit moment vermoedde ik echter dat het roteren van de kubus extreem lastig zou zijn met deze implementatie. Na het inschakelen van de hulplijn Sanne gaf hij de tip om een de `transform` property te gebruiken om de kubussen te positioneren. Ze zouden dan initieel allemaal over elkaar heen staan met gebruik van de `position` property. Door de kubussen vervolgens verschillende transforms te geven konden ze in de scene gepositioneerd worden. Dit gaf het volgende resultaat.

![Derde poging positioneren kubussen](./img/rubiks-screenshot-6.png)

De transform die wordt toegepast op alle individuele kubussen:

```
transform: translateX(calc(var(--x, 0) * 100px)) translateY(calc(var(--y, 0) * 100px)) translateZ(calc(var(--z, 0) * 100px));
```

De CSS properties om de kubussen te positioneren:

```css
body > main > div > div > div:nth-child(1) {
  --x: -1;
  --y: -1;
  --z: 1;
}

body > main > div > div > div:nth-child(2) {
  --y: -1;
  --z: 1;
}

body > main > div > div > div:nth-child(3) {
  --x: 1;
  --y: -1;
  --z: 1;
}

// Ect.
```

## Het kleuren van de kubus

Vervolgens was het tijd om wat kleur aan mijn kubus toe te voegen. Toen kreeg ik echter te maken met het volgende `z-index` probleem:

![Eerste poging inkleuren van de kubus](./img/rubiks-screenshot-7.png)

Dit probleem kon in echter verhelpen door de volgende property toe te voegen aan de individuele kubus en de scene: `transform-style: preserve-3d;`.

![Tweede poging inkleuren van de kubus](./img/rubiks-screenshot-8.png)

## Het roteren van de kubus:

De volgende stap was het toevoegen van de rotaties aan mijn kubus. Hiervoor heb ik de volgende twee checkboxes toegevoegd:

![Checkboxes voor het roteren van de kubus](./img/rubiks-screenshot-9.png)

Voordat ik de individuele kubussen kon roteren moest ik de transform naar het volgende aanpassen.

```
transform:
  translateX(calc(var(--x, 0) * 100px))
  translateY(calc(var(--y, 0) * 100px))
  translateZ(calc(var(--z, 0) * 100px))
  rotateX(var(--rX, 0))
  rotateY(var(--rY, 0))
  rotateZ(var(--rZ, 0));
```

Met behulp van de `--rx`, `--ry` en `--rz` CSS properties is het nu mogelijk om de individuele kubussen te roteren. Hier maak ik gebruik van de `:has` pseudo-class om bij te houden of de kubus moet draaien. De volgende code draait de voorkant van de kubus.

```css
body > main:has(#rotate-front:checked) > div > div > div:nth-child(-n + 9) {
  --rZ: 90deg;
}
```

# Wat ging soepel en wat was lastig

Het tekenen van een enkele kubus bleek een grotere uitdaging te zijn dan ik initieel had ingeschat terwijl het combineren van de individuele kubussen juist makkelijker was dan ik initieel had ingeschat. Ook het maken van een enkele rotatie van de kubus bleek achteraf makkelijker te zijn dan ik had verwacht. Het maken van een tweede rotatie bleek echter wel lastiger te zijn dan ik had ingeschat.

# Welke nieuwe inzichten heb ik ontdekt

Deze week heb ik de ware kracht van CSS properties ontdekt. Ik dacht initieel dat ik elke individuele kubus een eigen transform mee moest geven. Dit bleek echter met een enkele transform mogelijk te zijn.

Ook heb de kracht van de `:has` pseudo-class ontdekt. Voor dit vak was ik er niet van op de hoogte dat het uitwerken van deze interacties mogelijk was met enkel CSS.

# Bronnen

Deze week heb ik gebruik gemaakt van de volgende bronnen:

- [3dtransforms](https://3dtransforms.desandro.com/cube)
- [Een voorbeeld van een werkende Rubiks kubus](https://github.com/ondras/rubik)
- [:has pseudo-class](https://developer.mozilla.org/en-US/docs/Web/CSS/:has)
- Sanne
