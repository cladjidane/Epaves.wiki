Composant relativement simple qui affiche 

1. Une carte (composant Mapheader) affichant l'ensemble des données sous forme de point géographique. Plus de détails sur la page du composant.
1. Une liste de 6 épaves.
3. Un bouton permettant de "changer de page"

## Carte Mapheader

 -> Voir la page dédiée

## Liste de 6 épaves

L'utilisation de Slice permet de retrourner uniquement 6 items du tableau d'épaves.

> La méthode slice() renvoie un objet tableau, contenant une copie superficielle (shallow copy) d'une portion du tableau d'origine, la portion est définie par un indice de début et un indice de fin (exclus). Le tableau original ne sera pas modifié. [En savoir plus](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

```js
 const lastEpaves = epaves.features
   .filter((epave) => epave.properties.nom)
   .slice(-6);
```
Nous ajoutons avant le slice() un filter() afin de ne retourner que des épaves dont on connaît le nom (c'est mieux que "inconnu" !)

A noter aussi l'usage d'une fonction de render dédiée (_renderCards()) à l'affichage des 6 items sous forme de cards
```js
function Home({ epaves, changePage }) {
  const _renderCards = () => {
    const lastEpaves = epaves.features
      .filter((epave) => epave.properties.nom)
      .slice(-6);

    return lastEpaves.map((epave, i) => (
      ...
    ));
  };

  return (
    <div className="App">
      <Header></Header>
      <main>
        ...
        <div className="album py-5 bg-light">
          <div className="container">
            <h2>Dernières épaves</h2>
            <div className="row row-cols-1 row-cols-sm-2 row-cols-md-3 g-3">
              {epaves && _renderCards()} // <- function de render dediée
            </div>
            ...
```