# Affectation par décomposition

L'affectation par décomposition (destructuring assignment) est un moyen pratique pour extraire des valeurs de données stockées dans des objets et des tableaux. 

L'extraction d'une valeur fonctionne a n'importe quel niveau d'imbrication, par exemple soit le code suivant `let [[a,b], c] = [[1,2], [3,4]];`, les variables `a`, `b` et `c` auront les valeurs `1`, `2` et `[3, 4]` respectivement.
Grâce à l'affectation par décomposition il est maintenant possible pour une fonction de retourner plusieurs variables, par exemple
```javascript
function numbers() {
  return ["one", "two", "three"];
}

var [one, two] = numbers();
```

Si une valeur n'existe pas dans l'objet source la variable de destination aura la valeur _undefined_: `let {key: a} = {}; // a === undefiend`. Il est néanmoins possible de donner une valeur par défaut : `let {key: a = 3} = {}; // a === 3`.
Attention, les valeurs _null_ et _undefined_ de sont pas décomposables.

# Code ES5

```javascript
var numbers = ['one', 'two', 'three'];

var one = numbers[0];
var two = numbers[1];
var three = numbers[2];

console.log(one); // "one"
console.log(two); // "two"
console.log(three); // "three"

var obj = { 'a': 1, 'b': 2 };
var p = obj.a;
var q = obj.b;

console.log(p); // 1
console.log(q); // 2
```

# Code ES6

```javascript
// Décomposition d'un tableau
let numbers = ['one', 'two', 'three'];

let [one, two, three] = numbers;

console.log(one); // "one"
console.log(two); // "two"
console.log(three); // "three"

// Décomposition d'un objet
let obj = { 'a': 1, 'b': 2 };
let { 'a': p, 'b': q } = obj;

console.log(p); // 1
console.log(q); // 2
```