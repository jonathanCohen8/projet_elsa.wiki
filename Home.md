# Projet Elsa
## Actions
### Route
`GET /action` pour obtenir l'action.

`POST /action` pour envoyer l'action.

### Schéma
    {
        'type' : actionType,
        'options' : actionOptions
    }
`actionType` est une chaîne de caractères (`'move'`, `'fight'`, ...).

`actionOptions` est un objet décrivant les caractéristiques de l'action.

### Exemples
#### Déplacement sur la carte
    {
        'type' : 'move',
        'options' : {
           'lat' : 47.4853,
           'lng' : 4.8023,
           'oldLat' : 47.4756,
           'oldLng' : 4.7853
        }
    }
`oldLat` et `oldLng` ne sont pas forcément nécéssaires.

#### Début d'un combat avec un autre joueur
    {
        'type' : 'fight',
        'options' : {
           'idEnemy' : 5226187465123556448123489984
        }
    }