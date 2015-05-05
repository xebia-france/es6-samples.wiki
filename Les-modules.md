# Explication

L’arrivée des modules avec ECMAScript 6 permet enfin de combler un manque flagrant du langage Javascript. En effet, la plupart des autres langages offrent aujourd’hui la possibilité de séparer son application en une série de plus petit fichiers communiquant entre eux. Même le CSS permet de faire des @import !

Bien sûr , la communauté avait déjà tenté de remédier à ce problème en imaginant deux standards (malheureusement incompatibles entre eux) :

·         CommonJS, utilisé notamment par Node.js et conçu pour du chargement synchrone

·         AMD, utilisé par RequireJS, configurable et conçu pour du chargement asynchrone

Le but des modules ECMAScript 6 est de créer un nouveau format répondant aux attentes des utilisateurs de ces deux solutions. De CommonJS, ils reprennent une syntaxe compacte et un support des dépendances cycliques. De AMD, ils reprennent le support du chargement asynchrone et la configurabilité (utilisée notamment pour du lazy-loading). Ainsi, la syntaxe sera uniformisée et il n’y aura plus de fragmentation.

La chose la plus importante à comprendre est que les modules ont deux composantes clés. Premièrement, il y’a les dépendances. Ce sont tout ce dont un module dépend pour fonctionner correctement. Par exemple, si on fait un carrousel utilisant jQuery, alors jQuery est une dépendance. En ES6 cela se fait avec le mot-clé import . Ensuite, il y’a les exports. Si on reprend l’exemple de jQuery, la fonction $ est un export. En ES6 cela se fait avec le mot-clé… export (vous ne vous y attendiez pas, avouez le)

 
Il est également possible d’utiliser les modules à travers une API basée sur les promesses (une autre nouveauté d’ES6).
Cela présente deux avantages: on peut utiliser les modules à l’intérieur des balises _script_ et on peut charger des modules de manière conditionnelle.

# Code ES5 avec une syntaxe CommonJS

`//------ math.js ------`

`var sqrt = Math.sqrt;`

`function square(x) {`
   `return x * x;`
`}`

`function diag(x, y) {`
   `return sqrt(square(x) + square(y));`
`}`

`function twice(x) {`
   `return x + x;`
`}`

`module.exports = {`
   `sqrt: sqrt,`
   `square: square,`
   `diag: diag,`
   `twice: twice`
`};`


`//------ main.js ------`

`var square = require('math').square;`

`var diag = require('math').diag;`

`console.log(square(11)); // 121`

`console.log(diag(4, 3)); // 5`

`console.log(twice(4)); // 8`


# Code ES6


`//------ math.js ------`

`export const sqrt = Math.sqrt;`

`export function square(x) {`
   `return x * x;`
`}`

`export function diag(x, y) {`
   `return sqrt(square(x) + square(y));`
`}`

`export function twice(x) {`
   `return x + x;`
`}`


`//------ main.js avec export ------`

`import { square, diag } from 'math';`

`console.log(square(11)); // 121`

`console.log(diag(4, 3)); // 5`

`console.log(twice(4)); // 8`


`/** Example avec l'API Javascript ES6 */`

`if (condition) {`
   `System.import('math')`
       `.then(math => {`
           `// Utilise le module 'math'`
       `})`
       `.catch(error => {`
           `// Gestion de l'erreur`
       `});`
`}`
