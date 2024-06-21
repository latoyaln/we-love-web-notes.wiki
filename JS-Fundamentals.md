Bij JS fundamentals ben ik bezig aan het leren/ versterken van mijn javascript kennis.
Ik gebruik hiervoor learnjavascript.online

Ik hou hier een leerlog bij van dingen die ik heb geleerd tijdens diverse lessen.

## Basis Functions

Ik ben begonnen met het leren van basic functions in javascript. 
Een van de belangrijkste concepten in JavaScript is het gebruik van functies. Functies zijn blokken code die een specifieke taak uitvoeren en kunnen hergebruikt worden in een programma. Hier zijn enkele basisfuncties in JavaScript:

**Function sum**

De functie sum neemt twee getallen als argumenten en retourneert hun som. Het telt 2 getallen bij elkaar op (+)

```js
function sum(a, b) {
    return a + b;
}

// Voorbeeld gebruik:
let result = sum(3, 4);
console.log(result); // Output: 7
```

sum(a, b): Deze functie voegt twee getallen samen en geeft het resultaat terug. Bijvoorbeeld, sum(3, 4) retourneert 7.

**Functie multiply**

functie multiply neemt twee getallen en inplaats van bij elkaar op tellen gaat ie vermenigvuldigen. (x)

```js

function multiply(a, b) {
    return a * b;
}

// Voorbeeld gebruik:
let result = multiply(3, 4);
console.log(result); // Output: 12

```

**Functie subtract**

De functie subtract doet dit met (-)

```js

function subtract(a, b) {
    return a - b;
}

// Voorbeeld gebruik:
let result = subtract(10, 4);
console.log(result); // Output: 6

```

**Functie divide**

Functie divide doet dit met delen 

## Strings

**.length**

In JavaScript wordt str.length gebruikt om de lengte van een string te krijgen.

De length eigenschap geeft de lengte van een string terug.

```js
let str = 'Hello, World!';
console.log(str.length); // Output: 13

```

**toUpperCase() en toLowerCase()**

Deze methodes zetten een string om naar hoofdletters of kleine letters.

```js
let str = 'Hello, World!';
console.log(str.toUpperCase()); // Output: HELLO, WORLD!
console.log(str.toLowerCase()); // Output: hello, world!

```

**substring()**

Deze methode haalt een deel van een string op, beginnend bij een bepaalde index en eindigend bij een andere index.

```js
let str = 'Hello, World!';
console.log(str.substring(0, 5)); // Output: Hello
```

**indexOf**

Deze methode geeft de index terug van de eerste keer dat een bepaalde tekst voorkomt in een string. Als de tekst niet gevonden wordt, geeft het -1 terug.

```js
let str = 'Hello, World!';
console.log(str.indexOf('World')); // Output: 7
console.log(str.indexOf('world')); // Output: -1 (case-sensitive)

```