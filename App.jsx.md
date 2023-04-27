~~Cette page~~ Ce composant va faire 2 choses : 

1. Gérer le chargement des données
2. Gérer les ~~pages~~ composants à afficher

## Chargement des données

### Via un jeu de données statiques (fixtures)

Les données au format json sont directement exploitable en important le contenu dans une variable dédiée 
```
// Data fake
import sourceEpaves from "./datas/epaves-zee.json";
...

function App() {
  ...
  const [epaves, setEpaves] = useState(sourceEpaves);
  ...

```
Est précisé ici "Fake", car généralement les données ne sont pas statiques dans l'application, elles viennent d'un appel API ↓

### Via un appel API (fetch)

Ici nous devons faire appel à un effet qui s'exécutera une seule fois au montage du composant (grâce au tableau de dépendance vide en second argument de useEffect())

```

function App() {
  const [epaves, setEpaves] = useState(null);

  useEffect(() => {
    const url = "https://isenapi.koality.pw/api/epaves";
    const fetchData = async () => {
      try {
        const response = await fetch(url);
        const json = await response.json();
        setEpaves(json.epaves);
        setLoading(false);
      } catch (error) {
        console.log("error", error);
      }
    };

    fetchData();
    setEpaves(sourceEpaves)
    setLoading(false);
  }, []); // <- Tableau vide pour n'executer l'effet qu'une seule fois au montage du composant !
  ...
```


