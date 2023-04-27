~~Cette page~~ Ce composant va faire 2 choses : 

1. Gérer le chargement des données
2. Gérer les ~~pages~~ composants à afficher

## Chargement des données

### Via un jeu de données statiques (fixtures)

Les données au format json sont directement exploitable en important le contenu dans une variable dédiée 
```javascript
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

```javascript
function App() {
  const [epaves, setEpaves] = useState(null);

  useEffect(() => {
    const url = "https://isenapi.koality.pw/api/epaves";
    const fetchData = async () => {
      try {
        const response = await fetch(url);
        const json = await response.json();
        setEpaves(json.epaves);
      } catch (error) {
        console.log("error", error);
      }
    };

    fetchData();
    setEpaves(sourceEpaves)
  }, []); // <- Tableau vide pour n'executer l'effet qu'une seule fois au montage du composant !
  ...
```
## A noter

Nous retrouvons dans ce composant un gestionnaire pour afficher un loader le temps de récupérer les données.
Nous définissons aussi une petite fonction qui permettra de changer de "page"
```javascript
 function App() {
  const [loading, setLoading] = useState(true);
  const [page, setPage] = useState("home");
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
  }, []);

  const changePage = (page) => {
    window.location.href = "#";
    setPage(page);
  };

  if (loading)
    return (
      <div className="flex">
        <Spinner // <- Tips ! composant issu de React-Bottsrap https://react-bootstrap.github.io/components/spinners/
          animation="border"
          variant="primary"
          className="mx-auto mt-5"
        />
      </div>
    );
  if (page === "home") {
    return <Home epaves={epaves} changePage={changePage}></Home>;
  } else if (page === "list") {
    return <List epaves={epaves} changePage={changePage}></List>;
  }
}
```