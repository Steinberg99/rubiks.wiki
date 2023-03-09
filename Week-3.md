# Mijn voortgang (in beelden)

## Het maken van een tweede rotatie

Ik wilde graag een tweede rotatie toevoegen aan mijn kubus zodat je bijvoorbeeld de bovenkant en daarna de voorkant kon draaien. Omdat na de eerste rotatie de kubussen niet meer in hun originele volgorde zaten moest ik voor de tweede rotatie met deze nieuwe volgorde rekening houden. Dit heb ik gedaan door naar de individuele kubussen te kijken om te zien welke wel of niet moeten draaien. Hiervoor heb ik de volgende code geschreven:

```css
body > main:has(#rotate-top:checked):has(#rotate-front:checked) > div > div > div:nth-child(2),
body > main:has(#rotate-top:checked):has(#rotate-front:checked) > div > div > div:nth-child(3) {
  --rY: 0;
}

body > main:has(#rotate-top:checked):has(#rotate-front:checked) > div > div > div:nth-child(4),
body > main:has(#rotate-top:checked):has(#rotate-front:checked) > div > div > div:nth-child(7) {
  --rZ: 90deg;
  --rY: 90deg;
}

head[data-slider-1-value="3"] ~ body > main:has(#rotate-top:checked):has(#rotate-front:checked) > div > div > div:nth-child(4),
head[data-slider-1-value="3"] ~ body > main:has(#rotate-top:checked):has(#rotate-front:checked) > div > div > div:nth-child(7) {
  --rZ: 90deg;
  --rY: 90deg;
}
```

![De kubus met meer rotatie opties](./img/rubiks-screenshot-10.png)

## Het toevoegen van een schaal optie aan de kubus

Ik wilde kijken of ik de kubus op een manier interessanter kon maken. Hiervoor heb ik de `scale cube` checkbox toegevoegd. Door op deze te klikken ziet de kubus er als volgt uit.

![De kubus zodra de scale cube checkbox is aangevinkt](./img/rubiks-screenshot-11.png)

Om dit effect te bereiken heb ik een `scale` variable aangemaakt. Deze wordt vervolgens in de transform toegepast.

```
transform:
  rotateX(var(--rX, 0))
  rotateY(var(--rY, 0))
  rotateZ(var(--rZ, 0))
  translateX(calc(var(--x, 0) * calc(var(--scale, 1)) * var(--size)))
  translateY(calc(var(--y, 0) * calc(var(--scale, 1)) * var(--size)))
  translateZ(calc(var(--z, 0) * calc(var(--scale, 1)) * var(--size)));
```

## Het roteren en bobbelen van de volledige kubus

Ik wilde graag een optie toevoegen waarmee ik de achterkant van de kubus kon bekijken. Hiervoor heb ik de `rotate cube` checkbox toegevoegd. Zodra deze wordt aangevinkt wordt de volgende animatie op de volledige kubus toegepast:

```css
@keyframes rotate {
  0% {
    transform: scale(1) rotateY(45deg) rotateX(-45deg);
  }

  50% {
    transform: scale(1) rotateY(225deg) rotateX(-225deg);
  }

  100% {
    transform: scale(1) rotateY(45deg) rotateX(-45deg);
  }
}
```

Op de onderstaande afbeelding is nu de achterkant van de kubus te zien.

![De achterkant van de kubus](./img/rubiks-screenshot-12.png)

Ook wilde ik dat de kubus wat levendiger oogde. Hiervoor heb ik de volgende bobbel animatie aan de volledige kubus toegevoegd.

```css
@keyframes bounce {
  0% {
    transform: translateY(0);
  }

  50% {
    transform: translateY(-25px);
  }

  100% {
    transform: translateY(0);
  }
}
```

## Het toevoegen van een vijf bij vijf kubus

Voordat ik de kubus vijf bij vijf kon maken moest ik eerst meer individuele kubussen toevoegen. Vervolgens heb ik een range slider toegevoegd om bij te houden welk formaat momenteel was geselecteerd. Dit heb ik met de volgende code in CSS toegepast:

```css
head[data-slider-1-value="3"] ~ body > main > div > div > div:nth-child(-n + 27) {
  display: block;
}

head[data-slider-1-value="5"] ~ body > main > div > div > div {
  display: block;
}
```

Nu klopte de posities van de kubussen echter nog niet. Hiervoor heb ik een Javascript functie geschreven die me hiervoor de correcte CSS code gaf. Met behulp van deze loop hoefde ik niet voor de 125 individuele kubussen hun positie te bepalen.

```js
const loop = () => {
  let count = 0;
  let string = "";

  for (let z = 2; z >= -2; z--) {
    for (let y = -2; y <= 2; y++) {
      for (let x = -2; x <= 2; x++) {
        count++;

        string += ` 
          head[data-slider-1-value="5"] ~ body > main > div > div > div:nth-child(${count}) {
            ${x !== 0 ? `--x: ${x};` : ""}
            ${y !== 0 ? `--y: ${y};` : ""}
            ${z !== 0 ? `--z: ${z};` : ""}
          } 
        `;
      }
    }
  }

  console.log(string);
};
```

Deze loop gaf de volgende CSS:

```css
head[data-slider-1-value="5"] ~ body > main > div > div > div:nth-child(1) {
  --x: -2;
  --y: -2;
  --z: 2;
}

head[data-slider-1-value="5"] ~ body > main > div > div > div:nth-child(2) {
  --x: -1;
  --y: -2;
  --z: 2;
}

head[data-slider-1-value="5"] ~ body > main > div > div > div:nth-child(3) {
  --y: -2;
  --z: 2;
}

// Ect.
```

![De vijf bij vijf kubus met nog een kleine bug](./img/rubiks-screenshot-13.png)

![De correcte vijf bij vijf kubus](./img/rubiks-screenshot-14.png)

# Wat ging soepel en wat was lastig

Het toevoegen van de tweede rotatie bleek toen het kwartje was gevallen een stuk makkelijker dan ik initieel had ingeschat. Ook het toevoegen van de rotatie en bobbel animaties op de volledige kubus waren vrij eenvoudig.

Het toevoegen van de vijf bij vijf kubus bleek echter wel wat lastiger dan ik had verwacht. Ik had namelijk niet bedacht dat ik dezelfde rotaties mogelijk moest maken die ook met de drie bij drie kubus mogelijk waren. Had ik dit niet gedaan was de transitie tussen de kubbusen niet soepel verlopen.

# Welke nieuwe inzichten heb ik ontdekt

Deze week heb ik heb ik uitgezocht hoe je meerdere `:has` pseudo-classes met elkaar in combinatie kan toepassen. Hiermee was het mogelijk om meerdere rotaties na elkaar uit te voeren.

# Bronnen

Deze week heb ik gebruik gemaakt van de volgende bronnen:

- [:nth-child selector](https://developer.mozilla.org/en-US/docs/Web/CSS/:nth-child)
- [:has pseudo-class](https://developer.mozilla.org/en-US/docs/Web/CSS/:has)
