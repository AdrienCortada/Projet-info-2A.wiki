## Retour sur le code

Pour la partie API : Vous devez renvoyer des codes erreurs et pas simplement des messages. 

Plutôt que 
```python
if nom_meta_type in Meta_type.dict_meta_type : 
            del Meta_type.dict_meta_type[nom_meta_type]
            return Meta_type.dict_meta_type
        else : 
            return "Please check youre spelling" 
```

Faites plutôt
```python
if nom_meta_type in Meta_type.dict_meta_type : 
            del Meta_type.dict_meta_type[nom_meta_type]
            return Meta_type.dict_meta_type
        else : 
            raise ValueError("Please check youre spelling")
```          

Que vous pouvez récupérer après avec le mot clé `except`:

```python
    try:
        x = fonction_qui_jette_exception()
    except ValueError as exce :
        # si c'est que côté interne
        print("erreur")
        # si c'est pour l'afficher a l'utilisateur
        HTTPException(status_code=404, detail=exce.args)
```

## Périmètre des fonctionnalités

| Fonctionnalité de base | Faite  | Prévue  |
|---|---|---|
|Définition des valeurs possibles pour un champ | x  |   |   
|Définition d'un schéma correspondant a une ligne de données à générer.| x   |   |   
|Définition d'un taux de remplissage pour un champ.| x  |   |   |
|Démarrage de l'applicatif à partir d'un fichier de règles de bases|   | x  |   
|La réalisation d'un scénario d'usage de l'API|   |  x |   |

| Fonctionnalité implicite | Faite  | Prévue  |
|---|---|---|
|Gestion des types imbriqués| x  |   |   |
|Interface présentation|   |  x |   |

| Fonctionnalité Avancée | Faite  | Prévue  |
|---|---|---|
|Génération d'un jeu de règles à partir d'un jeu de données|   |   |   
|Gestion de l'authentification à l'API|   |   |   
|Permettre l'export et l'import de schémas sous format JSON| x  |   |   
|Proposer une solution répondant à des enjeux de volumétrie (taille des jeux de données)|   |   |   
|Réalisation de rapports de statistiques sur les jeux générés.


## Jeu de données pour démarrer

```json
{
  "chemin-applicatif": "/api/v1",
  "donnees-initiales": {
    "types": [
      {"sexe": {
          "type": "M|F",
          "remplissage": 100,
          "proba d'apparition": [50, 50]
        }
      }
    ]
  }
}
```

## Fonctionnalité a tester

J'aimerai que vous repreniez: 

test_modality.py

mais en le mettant au formalisme unittest
