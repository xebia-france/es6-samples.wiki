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

Les fonctions fléchées (ou _arrows_) ont deux avantages. Elles permettent d'avoir une syntaxe plus courte et de lier la valeur this de façon lexicale. 
En ES5, chaque fonction définissait son propre this suivant son appel : 
```javascript
function Meetup() {
	'use strict';
	console.log(this);
}

var varMeetup = {
	name : 'backbone',
	func : function () {
		console.log(this);
	}
}

Meetup(); // this = undefined
var meetup = new Meetup(); // this = Meetup {}
varMeetup.func(); // this = {name: 'backbone', func: function};
```
Ceci pouvait entrainer des confusions. Avec les Arrows, la valeur this est rattaché au contexte d'éxecution comme montré dans l'exemple. Il faut donc rester vigileant au contexte d'execution, comme par exemple : 
Ces fonctions sont obligatoirement anonymes.