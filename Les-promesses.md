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
client.get('/book/bookId', function(book) { ... }, function(error) { ... }
```