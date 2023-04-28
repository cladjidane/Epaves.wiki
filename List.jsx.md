Composant de listing des épaves avec filtre de tri. Certainement le composant le plus complexe après Mapheader.

Ce composant va : 

1. Afficher la liste des épaves par 50, un bouton en voir plus en bas de liste ajoutera 50 items de plus au clic
2. Offrir un mécanisme de tri pour sortir les épaves par type de bateau et par profondeur

## Liste des épaves et bouton "readmore"

## Gestion des filtres - Tri en cours (useState)

## Gestion des filtres - Effet (useEffet()) - ligne 19

Cet effet va nous permettre d'observer les changements sur la variable d'état "Filtres". A chaque changement de celle-ci le code de l'effet va être exécuté.

Voici l'effet en entier que nous décortiquons plus bas : 
```js
  useEffect(() => {
    let newEpaves = epaves.features.filter((epave, i) => { 
      let correspondance = true; 
      for (let critere in filtres) { 
        if (filtres[critere].value === "") continue; 
        switch (filtres[critere].type) {
          case "between": 
            if (
              epave.properties[critere] < filtres[critere].value[0] ||
              epave.properties[critere] > filtres[critere].value[1]
            )
              correspondance = false;
            break;
          case "egal": 
            if (epave.properties[critere] === null) {
              correspondance = false;
              break;
            }
            if (
              !epave.properties[critere]
                .toLowerCase()
                .includes(filtres[critere].value.toLowerCase())
            )
              correspondance = false;
            break;
        }
      }

      return correspondance; 
    });
    setEpavesFiltered(newEpaves); 
  }, [filtres]);
```

### 1️⃣ Définition du tableau d'épaves filtrer
Nous parcourons toutes les lignes du tableau `epaves` et n'affectons au nouveau tableau `newEpaves` que les items qui correspondant à nos filtres.  
Nous mettons ensuite à jour notre variable d'état `epavesFiltered` avec le nouveau tableau
```js
  useEffect(() => {
    let newEpaves = epaves.features.filter((epave, i) => { 
     ... // est-ce que cette épave match avec nos filtres ?
    });
    setEpavesFiltered(newEpaves);
  }, [filtres]);
```

### 2️⃣ Du bon usage de `filter()` [voir la doc](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
La méthode `filter()` crée et retourne un nouveau tableau contenant tous les éléments du tableau d'origine qui remplissent une condition déterminée par la fonction `callback` qui est une fonction de test (ou prédicat) à appliquer à chaque élément du tableau.
Cette fonction renvoie true — ou une valeur équivalente — si l'élément doit être conservé pour le tableau résultat et false dans le cas contraire.  
Nous définissons une variable `correspondance` qui par défaut vaut true. Si nous constatons que l'item courant ne correspond pas à nos filtres, nous passons `correspondance` à false.

```js
  useEffect(() => {
    let newEpaves = epaves.features.filter((epave, i) => { 
      let correspondance = true;      
      ... // est-ce que cette épave match avec nos filtres, si non correspondance = false
      return correspondance; 
    });
    setEpavesFiltered(newEpaves);
  }, [filtres]);
```

### 3️⃣ Boucle sur les filtres
A présent nous allons parcourir notre tableau de filtres pour vérifier si, à chaque boucle sur le tableau `epaves` l'une d'elle match ou pas avec un de nos critères de filtres.
Par défaut nous court-circuitons la boucle courant si un critère possède une valeur vide `if (filtres[critere].value === "") continue;`
```js
  useEffect(() => {
    let newEpaves = epaves.features.filter((epave, i) => { 
      ...
      for (let critere in filtres) { 
        if (filtres[critere].value === "") continue; 
        ... // tests si l'épave match avec les filtres
      }
      ...
    });
    setEpavesFiltered(newEpaves);
  }, [filtres]);
```






Voici le détail de ce qu'il se passe à l'intérieur : 

### 1️⃣
Nous utilisons la fonction filter() de javascript qui va nous permettre de parcourir chaque ligne du tableau original d'épaves. 
```javascript
epaves.features.filter()
```
A chaque boucle, filter retourne uniquement les éléments si sa sous-fonction return true
```javascript
epaves.features.filter((epave, i) => {
    return true || false
})
``` 
Le résultat est stocké dans la variable "newEpaves"
```javascript
let newEpaves = epaves.features.filter((epave, i) => {...})
```

### 2️⃣
Il nous faut maintenant écrire le code qui va gérer quand unn ligne vaut true ou false.
Par défaut on considère que la ligne est true et sera donc intégrée au nouveau tableau d'épaves.
```javascript
let correspondance = true
```

### 3️⃣
Nous allons parcourir le tableau des filtres contenus dans la variable d'état "filtres" 
```javascript
for (let critere in filtres) { ... }
```
Pour rappel, filtres contient un tableaux avec les différentes informations liées à un filtre : 
```javascript
{ nom_du_champ: { value: "sa valeur", type: "between" }}
```
Donc à chaque boucle nous récupérons un objet représentant un filtre (correspondant aux champs "Filtres"). Dans notre exemple nous en avons 2.

### 4️⃣
Ici simple vérification, si la valeur est égale à "" (vide, pas null ou undefined) c'est que nous avons sélectionné dans un champ aucune valeur. Nous pouvons donc court-circuiter la boucle et renvoyer la ligne au nouveau tableau "newEpaves
```javascript
if (filtres[critere].value === "") continue; 
```

### 5️⃣
Notre tableau de filtres contient potentiellement plusieurs filtres avec différents "types". Ces types nous servent justement ici pour réaliser la bonne opération pour déterminer si l'élément du tableau d'origine (l'épave en cours dans la boucle) correspond à notre critère de filtre.
Pour cela nous utilisons un switch afin d'éviter un usage intempestif de if / elseif / else.
```javascript
switch (filtres[critere].type) {...}
```

### 6️⃣
Cas n°1 de notre exemple, le type vaut between, nous gérons donc le cas en faisant une vérification double car nous cherchons un interval. Si trop petit ou trop grand la ligne n'est pas retournée dans le nouveau tableau. Ceci est déterminé par le passage de la variable correspondance à false.
```javascript
case "between":
    if (
        epave.properties[critere] < filtres[critere].value[0] ||
        epave.properties[critere] > filtres[critere].value[1]
    )
        correspondance = false;
    break;
```

### 7️⃣

 






