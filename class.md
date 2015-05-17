#Explications

Le mot réservé `class` introduit une manière standardisée de définir un objet de “type” class, instantiable, qui encapsule ses membres et ses méthodes et permet l’héritage à d’autres objets. C’est un sucre syntaxique car l’héritage reste prototypal et dynamique, mais son utilisation rend le code plus déclaratif et encourage l’interopérabilité.

Il existe deux formes pour définir une class :

**La déclaration :**
```javascript
class MyClass { }
``` 
**L’expression**, qui permet d'omettre le nom de la class en assignant une expression de class anonyme ou non: 
```javascript
const MyClass = class { }
// ou
const OtherClass = class Other { }
``` 
Quelque soit le type de définition, à contrario de la définition de fonction, elle n’est pas “hoistée” (hoisted) et une erreur sera retournée si une instantiation est tentée avant la définition. `constructor` spécifie la fonction... constructeur et les membres. Les méthodes n’ont pas besoin du mot clé `function`. Il est possible d’utiliser `static` pour définir une méthode de class :
```javascript
  constructor(prop) {
    this.prop = prop;
  }
  doThings() { // ... }
  static doStaticThings() { // ... }
```
Une class fille peut hériter d’une autre grâce à l’utilisation d’`extends`. Il faudra alors utiliser `super()` dans son constructeur pour faire appel au constructeur parent (avant tout appel à `this`). Il est possible d’exécuter une méthode parente par `super.methode()` ou de la surchargée en la redéfinissant.
```javascript
class MyNewClass extends MyClass {
  constructor(prop, otherProp) {
    super(prop);
    this.otherProp = otherProp;
  }
  doThings() {
    //...do other things
    super.doThings();
  }
}
```
Les autres formes d’héritage et de polymorphisme permises par le langage restent cependant utilisables si le use case le nécessite.

#ES5
```javascript
function LanguageSpec (name, majorVersion) {
    this.name = name;
    this.majorVersion = majorVersion || 0;
}
LanguageSpec.prototype.getName = function getName() {
    return this.name;
}
LanguageSpec.prototype.getFullRelease = function getFullRelease() {
  return this.getName() + " - " + this.getFullVersion();
};
LanguageSpec.prototype.getFullVersion = function getFullVersion() {
  return this.majorVersion;
};
// exemple d'héritage
function ECMA (majorVersion, customVersion) {
  this.name = "ECMA-262";
  LanguageSpec.call(this, this.name, majorVersion);
  this.customVersion = customVersion;
  this.prototype = Object.create(LanguageSpec.prototype);
}
ECMA.prototype.constructor = ECMA;
ECMA.prototype.getFullRelease = function getFullRelease() {
  return LanguageSpec.prototype.getName.call(this) + " - " + this.getFullVersion();
};
ECMA.prototype.getFullVersion = function getFullVersion() {
  return this.majorVersion + " - " + this.customVersion;
};

var es6 = new ECMA(6, "2015 Rev 38 Final Draft");
es6.getFullRelease(); // ECMA-262 - 6 - 2015 Rev 38 Final Draft
```

#ES 6 / 2015
```javascript
class LanguageSpec {
  constructor (name, majorVersion = 0) {
    this.name = name;
    this.majorVersion = majorVersion;
  }
  getName() {
    return this.name;
  }
  getFullRelease() {
    return `${this.getName()} - ${this.getFullVersion()}`;
  }
  getFullVersion() {
    return this.majorVersion;
  }
}
// exemple d'héritage
class ECMA extends LanguageSpec {
  constructor (majorVersion, customVersion) {
    super("ECMA-262", majorVersion);
    this.customVersion = customVersion;
  }
  getFullRelease() {
    return `${super.getName()} - ${this.getFullVersion()}`;
  }
  getFullVersion() {
    return `${this.majorVersion} - ${this.customVersion}`;
  } 
}
let es6 = new ECMA(6, "2015 Rev 38 Final Draft");
es6.getFullRelease(); // ECMA-262 - 6 - 2015 Rev 38 Final Draft
es6.getName(); // ECMA-262
let js = LanguageSpec(); // TypeError: Classes can’t be function-called
```