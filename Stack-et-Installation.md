# Outils 
Si vous travaillez sous Windows, installer [Cmder](http://cmder.net/) pour avoir une console comme sur Linux.  
Si vous êtes sous Linux, installer **zsh** et le plugin **ohMyZSH**
Travailler sur [Visual Studio Code](https://code.visualstudio.com/) et installer le plugin **EditoriConfig for VScode**  
Pour le suivi des branches git, vous pouvez utilisez [GitKraken](https://www.gitkraken.com/)

# Prérequis
* Si pas encore fait, installer **[NodeJS](https://nodejs.org/en/) (> v 8.10.0)**  
* idem pour **NPM (> v 5.0.2)**  
* Pour le projet on utilisera **[Yarn](https://yarnpkg.com/lang/en/) (> v 1.5.1)** qui est plus performant et plus simple dans les commandes. L'installer.  

# Commandes utiles Yarn
* Avant de lancer le projet, il faut faire `yarn` qui correspond à `npm install`.  
* Ajouter un nouveau package `yarn add PACKAGE` ou ``yarn add -D PACKAGE` pour le mettre simplement en dépendance de développement. 
* Lancer le projet (developement) : **`yarn start`**
* Build le projet (production) **`yarn build`**

# **STACK**

## Webpack
Le projet utilise Webpack comme module bundler. Il est déjà configuré et utilises plusieurs loaders de bases.  
Il y a également un linter (**eslint**) pour les fichier **js** et **jsx** (on utilisera presque que des extensions en jsx)  
On dispose du hot reload, c'est-à-dire qu'on peut modifier le css et autres composants sans que la page se recharge. Le state reste le même.  
On rajoutera au fur et à mesure des alias pour éviter les chemins du style `../../../../components/App`

# React 
On utilise React donc on va utiliser du JSX. Ne pas hésiter à lire la doc.

# Redux 
Pour le management du state, on va utiliser **Redux** qui s'allie bien avec React. Il faut bien lire la doc et notamment comprendre les fonctions **connect()**, **mapStateToProps()** et **mapDispatchToProps()**  
Lire la doc à fond 

