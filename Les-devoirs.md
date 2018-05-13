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