Composant relativement simple qui affiche 

1. Une carte (composant Mapheader) affichant l'ensemble des données sous forme de point géographique. Plus de détails sur la page du composant.
1. Une liste de 6 épaves.
3. Un bouton permettant de "changer de page"

## Carte Mapheader -> Voir la page dédiée

## Liste de 6 épaves

L'utilisation de Slice permet de retrourner uniquement 6 items du tableau d'épaves.

> La méthode slice() renvoie un objet tableau, contenant une copie superficielle (shallow copy) d'une portion du tableau d'origine, la portion est définie par un indice de début et un indice de fin (exclus). Le tableau original ne sera pas modifié. [En savoir plus](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

```js
 const lastEpaves = epaves.features
   .filter((epave) => epave.properties.nom)
   .slice(-6);
```
