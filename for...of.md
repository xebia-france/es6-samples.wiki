# Explication
L'instruction <code>for...of</code> permet de créer une boucle qui parcourt un objet itérable et qui permet d'exécuter une instruction pour la valeur de chaque élément. À la différence de for...in, <code>for...of</code> itère sur les valeurs et non pas sur les clés. Contrairement à la méthode forEach présente sur les tableaux, les instructions break, continue, and return fonctionnent avec <code>for...of</code>.  
En standard, les types Array, Map, Set et String peuvent profiter de l’instruction <code>for...of</code>. Les objets quant à eux ne bénéficient pas de cette capacité car ils ne sont pas itérables. Il est alors nécessaire d’implémenter la méthode @@iterator pour le rendre iterable et ainsi pouvoir utiliser le <code>for...of</code>. Pour cela l'objet (ou un des objets de sa chaîne de prototypes) doit avoir une propriété avec une clé Symbol.iterator.  
Exemple d'objet itérable :
```javascript
{
  ...
  properties
  ...
  [Symbol.iterator] : function() {
    return { next: function() { return { value : <VALEUR>, done : <true|false>}}};
  }
}
```

# Code ES5

```javascript
// ### Array ###
var tab = ['x', 'e', 'b', 'i', 'a'];

// Via la méthode forEach
tab.forEach(function (value) {
  console.log(value);
});

// Via une boucle traditionnelle
for(var i = 0; i < tab.length; i++) {
  console.log(tab[i]);
}

// ### Objet ###

// Les instructions suivantes (Object.keys et for...in) ne doivent être 
// utilisées que sur des objets. Il est déconseillé de les utiliser pour 
// les tableaux car la clé est considérée comme une chaine de caractère 
// et dans certains cas l’ordre n’est pas garanti.

var obj = {"key1" : "value1", "key2" : "value2"};

// Via la méthode keys de Object
Object.keys(obj).forEach(function (key) {
  console.log(obj[key]);
});

// Via l'instruction for...in
for (var key in obj) {
   console.log(obj[key]);
}
```

# Code ES6

```javascript
let tab = ['x', 'e', 'b', 'i', 'a'];
for (let value of tab) {
   console.log(value); // affiche "x", "e", “b", "i", "a"
}
```
