# Code es5

```javascript
var CONST = {
    FACTOR: 10;
};
Object.freeze(CONST);
CONST.FACTOR = 42; // échouera
console.log(CONST.FACTOR); // affiche 10
```

# Code es6

```javascript
letTest = function() {
    let variable = 10;
    if(true){
        let variable = 42;
        console.log(variable); // affiche 42
    }
    console.log(variable); // affiche 10
}
 
constTest = function() {
    const constante = 10;
    constante = 42; // échouera
    const constante = 42; // échouera
    var constante = 42; // échouera
}
```


# Explication

<code>let</code> permet de définir une variable dont la visibilité est le bloc dans lequel elle est déclarée. A la différence de <code>var</code> qui permet de définir une variable dont la visibilité est la fonction dans laquelle elle a été déclarée. De plus, <code>let</code> ne remonte pas la variable en début de portée : elle ne pourra être utilisée qu’après sa déclaration.

<code>const</code> permet de définir une constante : une fois affectée avec une valeur, la constante ne peut plus être réaffectée. 

# Picto

N/A