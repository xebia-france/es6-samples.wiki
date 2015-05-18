## Map

L'objet Map représente un dictionnaire, autrement dit une collection de paires clef/valeur. N'importe quelle valeur valable en JavaScript peut être utilisée comme clé ou comme valeur. Historiquement, les objets étaient utilisés pour implementer une Map. La différence principale entre une Map et un objet Javascript classique est que dans une Map n'importe quelle valeur peut être une clef, nous ne sommes plus restreints aux clefs de type string. 

## Set

L'objet Set permet de créer un ensemble enumerable de valeurs uniques. Il peut contenir n'importe quelle valeur valable en Javascript. 

## WeakMap

L'objet WeakMap représente un dictionnaire de la meme manière qu'une Map avec la différence que les clefs ne peuvent être que des objets. Ces clefs sont retenues avec une référence faible.

## WeakSet

L'objet WeakSet permet de créer un ensemble d'objets uniques. Contrairement à un Set, un WeakSet peut contenir uniquement des objets. Ces objets sont retenus avec des référence faibles: si aucune autre référence vers l'objet existe, il pourra être nettoyé par le ramasse-miette.


## ES5

```javascript
// Map
var map = {};
map.a = 1;
console.log('a' in map); // true
delete map.a;
console.log('a' in map); // false

// Set
var set = ["a", "b", "c"];
if (set.indexOf("b") === -1) {
  set.push("b");
}
if (set.indexOf("d") === -1) {
  set.push("d");
}

console.log(set.length); // 4
console.log(set.indexOf("a") !== -1); // true
set.splice(set.indexOf("a"), 1);
console.log(set.indexOf("a") !== -1); // false
```

## ES6

```javascript
// Map
let map = new Map();
map.set('a', 1);
console.log(map.has('a')); // true
map.delete('a');
console.log(map.has('a')); // delete

// Set
let set = new Set(["a", "b", "c"]);
set.add("b");
set.add("d");

console.log(set.size); // 4
console.log(set.has("a")); // true
set.delete("a");
console.log(set.has("a")); // false
```