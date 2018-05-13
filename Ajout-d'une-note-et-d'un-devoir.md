# Ajout de notes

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