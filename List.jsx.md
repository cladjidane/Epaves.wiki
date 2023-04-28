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
      let correspondance = true;    
      for (let critere in filtres) { 
        if (filtres[critere].value === "") continue; 
        ... // tests si l'épave match avec les filtres
      }
      return correspondance; 
    });
    setEpavesFiltered(newEpaves);
  }, [filtres]);
```

### 4️⃣ Vérification par critère
Dans notre tableau de filtres nous avons plusieurs critères. Dans notre exemple nous avons le critère `Type de navire` et `profondeur`.  
Pour rappel le tableau de filtres ressemble à ceci : 
```js
{
  type_obj: { value: "un valeur", type: "egal" },
  brassiage: { value: "un valeur", type: "between" },
}
````
Mais dans l'absolue le code doit-être suffisamment abstrait pour pouvoir ajouter d'autres filtres. C'est pourquoi nous utilisons un mécanisme de `type`(considérez `type` comme un opérateur de comparaison) qui permettra de préciser l'algorithme.  
En fonction du type nous comparons si la valeur d'un critère de filtre match avec la valeur du même critère de l'épave courante. Nous utiliserons un `switch` pour éviter des `if` et `else` intempestifs.

```js
  useEffect(() => {
    let newEpaves = epaves.features.filter((epave, i) => { 
      let correspondance = true;    
      for (let critere in filtres) { 
        if (filtres[critere].value === "") continue; 
        switch (filtres[critere].type) {
          case "between":
            ... // ça match pas ? correspondance = false;
            break;
          case "egal":
            ... // ça match pas ? correspondance = false;
            break;
        }
      }
      return correspondance; 
    });
    setEpavesFiltered(newEpaves);
  }, [filtres]);
```

### 5️⃣ Au coeur du `switch`

**Cas n°1** de notre exemple, le type vaut between, nous gérons donc le cas en faisant une vérification double car nous cherchons un interval. Si trop petit ou trop grand la ligne n'est pas retournée dans le nouveau tableau. Ceci est déterminé par le passage de la variable correspondance à false.
```javascript
case "between":
    if (
        epave.properties[critere] < filtres[critere].value[0] ||
        epave.properties[critere] > filtres[critere].value[1]
    )
        correspondance = false;
    break;
```

**Cas n°2** de notre exemple, le type vaut between, nous gérons donc le cas en faisant une vérification double car nous cherchons un interval. Si trop petit ou trop grand la ligne n'est pas retournée dans le nouveau tableau. Ceci est déterminé par le passage de la variable correspondance à false.
```javascript
case "between":
    if (
        epave.properties[critere] < filtres[critere].value[0] ||
        epave.properties[critere] > filtres[critere].value[1]
    )
        correspondance = false;
    break;
```
