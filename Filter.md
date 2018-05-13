# Comment ça marche ? 
Avec FilterInput, quand on tape du texte dedans, le state filter se met à jour, ainsi que le store global donc. 
`filter.value` se met à jour avec la valeur tapée.  
Ensuite, tout se joue dans les containers. Là où avant on récupérer toute la liste et on l'envoyait, on va avant de renvoyer à la vue faire le filtrage.  
Pour comprendre, voir le details.containers du module promotions. 

Dans la fonction `mapSateToProps`, on appelle une méthode `getVisibleStudents` qui a besoin du state de la promotion ainsi que celui du filtre. `getPromotion(state)` renvoie :
```js
{
  isFetching: false,
  promotion: [tableau étudiants],
  tempPromotion: [tableau étudiants]
}
```
Le tempPromotion est important car il est la sauvegarde de ta promotion. Il le faut sinon quand promotion est modifiée, impossible de revenir en arrière. Du coup, on filtre tempPromotion que l'on met dans promotion. Ainsi, seul promotion est mutable.  
Dans un second temps, je renvoie le state, donc `isFetching et tempPromotion` et je modifie promotion en appelant la fonction de filtrage des valeurs.  
Elle prend un paramètre le state de promotion (cf plus haut), la valeur du filtre. Le td est propre pour le filtre de td.  
Dans ce cas précis, je concatène prénom et nom pour faire la recherche. Je passe tout en minuscule et je filtre d'abord avec la valeur et ensuite par td si une valeur (1 pour td1 ou 2 pour td2) est fournie. Sinon, le filtrage se fait seulement par la valeur tapée et non par le td.  
Finalement, quand le component se démonte, les filtres sont réinitialisés.  