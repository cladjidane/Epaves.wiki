Ce projet à pour but d'afficher les différentes des épaves de la zone économique exclusive française (ZEE).  
[-> Plus de détails sur les sources ](https://services.data.shom.fr/geonetwork/srv/fre/catalog.search#/metadata/BDML_EPAVES.xml)

![Démo](https://github.com/cladjidane/Epaves/blob/master/demo.gif)

## 🎨 Installation (via un terminal)

### Pré-requis
* Avoir installé [nodejs](https://nodejs.org/en)  
* (facultatif) avoir installé [git](https://git-scm.com/downloads)

### Installation
1 - Copie des fichiers en local
Via Git
```nodejs
git clone https://github.com/cladjidane/Epaves.git
cd Epaves 
```
Ou télécharger l'[archive du projet](https://github.com/cladjidane/Epaves/archive/refs/heads/master.zip)

2 - Puis installation des dépendances
```nodejs
npm install
```

3 - Démarrer le serveur de développement
```nodejs
npm run dev
```

## 📋 Composants "Pages"

1. Main.jsx - point d'entrée du site, charge App.jsx (voir ci-dessous)
2. [App.jsx](https://github.com/cladjidane/Epaves/wiki/App.jsx) - Chargement des données et gestion de l'affichage des différentes pages
3. [Home.jsx](https://github.com/cladjidane/Epaves/wiki/Home.jsx) - Page d'accueil
4. [List.jsx](https://github.com/cladjidane/Epaves/wiki/List.jsx) - Liste des épaves avec filtres

## 📦 Composants "Layout"

1. Header.jsx
2. Mapheader.jsx
3. Footer.jsx

## 💻 Composants "utilitaires"

1. Card.jsx
2. Filter.jsx

## 📚 Fixtures
Retrouvez un jeu de données au format GEOJSON dans le dossier [src/datas/epaves-zee.json](https://github.com/cladjidane/Epaves/blob/master/src/datas/epaves-zee.json)