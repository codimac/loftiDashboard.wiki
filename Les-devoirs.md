# Liste des devoirs
Pour la liste des devoirs, il nous les faut triés par matières elle-mêmes triées par UEs.   
Il faut nous retourner un json de ce type : (c'est un tableau)  
```
[
  {
    id: 1,
    name: 'UE1',
    subjects: [
      {
        id: 1,
        name: 'Maths',
        assignments: [
          {
            id: 1,
            name: 'DM de maths',
            description: 'Des probas',
            coefficient: 1
          },
          {
            id: 3,
            name: 'Partiel final',
            description: 'Partiel final',
            coefficient: 3
          }
        ]
      },
      {
        id: 2,
        name: 'Signal',
        assignments: [
          {
            id: 2,
            name: 'Vitesse du son',
            description: 'DM de M. Calvet',
            coefficient: 2
          }
        ]
      }
    ]
  },
  {
    id: 3,
    name: 'UE3',
    subjects: [
      {
        id: 3,
        name: 'Anglais',
        assignments: [
          {
            id: 8,
            name: 'Devoir partiel',
            description: 'TOEIC',
            coefficient: 2
          }
        ]
      }
    ]
  }
]
```
# Détails d'un devoir 
Pour le détail d'un devoir, nous avons besoin d'un json de ce format et exclusivement de ce format : 
```
{
  promotionYear: année de la promo (number),
  semesterId: id du semestre du devoir (number)
  ueId: id de l'ue du devoir (number)
  subjectId: id de la matière du devoir (number)
  assignment: {
    name: nom du devoir (string)
    description: description du devoir (string)
    coefficient: coeff du devoir (number)
  },
  grades: [
    {
      id: id du student (number)
      firstname: prénom du student (string)
      lastname: nom du student (string)
      username: username du student (string)
      td: numéro de td du student (number)
      grades: note à ce devoir (number)
    }
  ]
}
```
# Création et édition d'un devoir avec les notes  
Pour l'ajout d'un devoir puis de notes, voici comment ça se passe. Je vous renvoie un object JSON contenant à la fois le sujet et les notes pour une promo. Voici comment il est constitué :
```js
{
    promotionYear: number // Année de la promo,
    semesterId: number //Id du semestre
    ueId: number //Id de l'ue
    subjectId: number // Id de la matière
    assignment: {
        name: string // Nom du devoir
        description: string // Description du devoir,
        coefficient: number // Coefficient du devoir
    },
    grades: {
        userId: note
    }
}
```

Explication de la ligne userId: note.
En fait, userId = clé et note = value.

Imaginons l'user avec l'id 1 et un autre avec l'id 4, qui ont respectivement 12 et 14.5 au devoir, alors, on aura : 
```js
grades: {
    1: 14,
    4: 14.5
}
```
Sont envoyés seulement les notes renseignées