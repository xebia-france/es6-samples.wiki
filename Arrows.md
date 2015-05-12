# ES05

```javascript
var bestOfWeb = {
    greetings: 'Welcome ',
    meetups: ['angularjs', 
              'backbonejs', 
              'webComponents', 
              'emberjs', 
              'nodejs', 'phoneGapCordova', 'd3js', 'parisjs'],
    sayHello: function () {
        var self = this; // on déplace le contexte dans une variable
        this.meetups.forEach(function (meetup) {
            console.log(self.greetings + meetup + ' !'); // utilisation de self pour accéder au contexte
        })
    }
}
bestOfWeb.sayHello(); // Welcome angularjs ! Welcome backbonejs ! ...
```
# ES06 / ES2015

```javascript
var bestOfWeb = {
    greetings: 'Welcome ',
    meetups: ['angularjs', 
              'backbonejs', 
              'webComponents', 
              'emberjs', 'nodejs', 'phoneGapCordova', 'd3js', 'parisjs'],
    sayHello() {
        this.meetups.forEach((meetup) => {
            console.log(this.greetings + meetup + ' !');
        })
    }
}
bestOfWeb.sayHello(); // Welcome angularjs ! Welcome backbonejs ! ...
```

# Explications

Les fonctions fléchées (ou _arrows_) ont deux avantages. Elles permettent d'avoir une syntaxe plus courte et de lier la valeur `this` de façon lexicale. 
En ES5, chaque fonction définissait la valeur `this` suivant son appel : 
```javascript
function Meetup() {
    'use strict';
    console.log(this);
}

Meetup(); // this = undefined
new Meetup(); // this = Meetup {} 

var varMeetup = {
    myFunc: function () {
        console.log(this); // this = {myFunc: function}
        ['backbonejs'].forEach(function (meetup) {
            'use strict';
            console.log(this); // this = undefined
        });
    }
}
```
Ceci pouvait entraîner des confusions. Avec les _Arrows_, la valeur `this` est rattachée au contexte d’exécution, comme montré dans l'exemple. Il faut donc rester vigilant au contexte d’exécution, comme par exemple : 
``` javascript
var BestOfWeb = {
    sayHello(){
        Builder.sayHello(whichContext);
    },
    whichContext(){
        console.log(this); // this = Builder et non BestOfWeb !
    }
}

BestOfWeb.sayHello();
```
Ces fonctions sont obligatoirement anonymes.