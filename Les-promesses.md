# ES05

```javascript

```
# ES06 / ES2015

```javascript
```

# Explications

JavaScript est par nature asynchrone: son implémentation est mono-threadée. Il n'est pas possible de déclencher un traitement et d'attendre qu'il se termine dans la même fonction, on doit toujours rendre la main à l'interpréteur JavaScript un fois qu'on a déclenché un traitement.

La première approche choisie par les développeurs a été d'enregistrer des callbacks: 
```javascript
client.get('/book/bookId', function(book) {...}, function(error) {});
```
Si cette approche fonctionne elle est loin de satisfaire toutes les attentes: les callbacks ainsi enregistrées sont difficiles à chaîner et l'on peut se retrouver assez rapidement avec un code difficile à comprendre.



L'approche finalement préférée des développeurs est d'utiliser le pattern Promesse. On peut ainsi chaîner plusieurs traitements via la méthode **then()**, gérer les erreurs avec la méthode **catch()**
```javascript
client.get('/book/bookId').then(function(book) {
    doSomethingWith(book);
}).catch(function(error) {
    handle(error);
});
```



En ECMAScript 5, il n'y a pas d'implémentation privilégiée des promesses: on peut citer deux implémentations : Q.js et BlueBird

En ECMAScript 6, l'API des promesses est standardisée