# Explication
La compréhension de tableau (array comprehension) est un syntaxe permettant de créer rapidement un tableau à partir d'un autre. Elle fait penser à la syntaxe utilisée en mathématiques pour définir un nouvel ensemble à partir d'un autre et d'une condition sur les éléments : "Quel que soit x appartenant à E, tel que x etc.".
```javascript
[for (x of itérable) x]
[for (x of itérable) if (condition) x]
[for (x of itérable) for (y of itérable) x + y]
```
Cette syntaxe peut rendre plus lisible un enchaînement filter/map simple ou les boucles imbriquées, comme le montrent les exemples.

Cette fonctionnalité a été supprimée du brouillon de la norme ES 6 (alias ES 2015), et est proposée pour ES 7.

# Code ES 5 / ES 2015

```javascript
var nums = [ 1, 2, 12, 15, 16, 27, 32, 57, 64 ];
nums.filter(function(n){
  return n % 2 == 0;
}).map(function(n){
  return n.toString(16);
})
```
```javascript
var colonnes = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'];
var lignes = [1, 2, 3, 4, 5, 6, 7, 8];
var merged = []; 
merged = merged.concat.apply(merged, colonnes.map(function(col){
  return lignes.map(function(l){
    return col+l
  })
})) //liste des positions d'un échiquier
colonnes.map(function(col){
  return lignes.map(function(l){
    return col+l;
  })
}) //"grille" avec la position de chaque case
```

# Code ES 7

```javascript
var nums = [ 1, 2, 12, 15, 16, 27, 32, 57, 64 ];
[for (num of nums) if(num % 2 == 0) num.toString(16)]
```
```javascript
var colonnes = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'];
var lignes = [1, 2, 3, 4, 5, 6, 7, 8];
[for (col of colonnes) for (l of lignes) col+l] //liste des positions d'un échiquier
[for (col of colonnes) [for (l of lignes) col+l]] //"grille" avec la position de chaque case
```

