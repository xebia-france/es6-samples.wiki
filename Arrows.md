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