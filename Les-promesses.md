# ES05
```javascript
var client = new Client();

var cleanup = function (error) {
    handleError(error);
    client.close();
}
client.get('/book/bookId', function (book) {
    displayCover(book.coverUrl);

    client.get(book.contentURL, function (content) {
        displayChapter(content);
        client.close();
    }, cleanup);
}, cleanup);

```
# ES06 / ES2015

```javascript
var client = new Client();

client.get('/book/bookId)
    .then((book) => {
        displayCover(book.coverUrl);
        return client.get(book.contentURL);
    }).then((content) => {
        displayContent(content);
    }).catch(((error) => {
        handleError(error);
    }).finally(() => {
        client.close()
    });
```

# Explications

JavaScript est par nature asynchrone: son implémentation est mono-threadée. Il n'est pas possible de déclencher un traitement et d'attendre qu'il se termine dans la même fonction, on doit toujours rendre la main à l'interpréteur JavaScript un fois qu'on a déclenché un traitement.

La première approche choisie par les développeurs a été d'enregistrer des callbacks: 
```javascript
client.get('/book/bookId', function(book) {...}, function(error) {});
```
Si cette approche fonctionne elle est loin de satisfaire toutes les attentes: les callbacks ainsi enregistrées sont difficiles à chaîner et l'on peut se retrouver assez rapidement avec un code difficile à comprendre.



L'approche finalement préférée des développeurs est d'utiliser le pattern Promesse. On peut ainsi chaîner plusieurs traitements via la méthode **then()**, gérer les erreurs avec les méthode **catch()** et **finally()**
```javascript
client.get('/book/bookId').then(function(book) {
    doSomethingWith(book);
}).catch(function(error) {
    handle(error);
}).finally(function() {
    client.close()
});
```



En ECMAScript 5, il n'y a pas d'implémentation privilégiée des promesses: on peut citer deux implémentations : Q.js et BlueBird.js ainsi que la spécification Promises A+ qui permet de standardiser ce pattern.

En ECMAScript 6, l'API des promesses est fournie dans l'implémentation JavaScript via la classe Promise.