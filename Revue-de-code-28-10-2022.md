## Structure générale

- .gitignore / .env / requirements.txt (a jour?) 👍


        
      
- pour le README.md, c'est un fichier explicatif au format markdown de ce que fait le projet, alimentez le un peu pour expliquer ce que fait votre projet. Si vous pouviez en faire un vrai ? :)
        
      
- Modules/packages : ok, vous rajouterez du coup un module pour "l'api". Il faudra que le fichier main.py/app.py contienne au bas mot : 

```python
app = FastAPI()

app.include_router(variable_router)
app.include_router(file_router)
if __name__ == "__main__":
    uvicorn.run(app, host = "127.0.0.1", port = 8000)
```

Et mettre les différents points de l'api dans un endroit a part "web" (petit refactor de début code du coup)

- Lorsque vous devez faire arrêter un traitement pour une erreur: utilisez une HttpException de fastapi, avec un status de 400 => Cela permet de renvoyer le message a l'utilisateur et d'harmoniser la gestion des erreurs.

> e.g.

https://fastapi.tiangolo.com/tutorial/handling-errors/


## Par module

### Business_object

> Le modèle je suis toujours pas fan, mais j'imagine que si vous arrivez a travailler avec c'est que c'est clair pour vous
 
Pour les cas ou vous voulez renvoyer une erreur, au lieu que la fonction renvoie un string ou un dict

```python
def delete_meta_type(nom_meta_type):
        if nom_meta_type in Meta_type.dict_meta_type : 
            del Meta_type.dict_meta_type[nom_meta_type]
            return Meta_type.dict_meta_type
        else : 
            return "Please check youre spelling" 
```

Jetez une exception
```python
def delete_meta_type(nom_meta_type):
        if nom_meta_type in Meta_type.dict_meta_type : 
            del Meta_type.dict_meta_type[nom_meta_type]
            return Meta_type.dict_meta_type
        else : 
            raise ValueError("Please check youre spelling") 
```

et plus haut dans le code : dans la couche web

```python
try:
    <Fonction>
except ValueError as e:
    raise HttpException(e,400)
```

La fonction 
Generation_donnee().generer_jeu_donnee(self) regroupe trop de complexité, pouvez vous soit la documenter comme il faut soit séparer les parties dans les if dans des fonctions privées (propres a la classe)

Pour les exports / imports : contrôlez le format en entrée dans l'extension du fichier, et construisez également un fichier avec une extension qui va bien : .xml / .json

## DAO 
OK

## Factory

TB

## Tests

Ok sauf : faites plutôt que 

```python
TestExport_to_csv().test_export_to_csv()
```

```python
if __name__ == '__main__':
    unittest.main()
```

## Bilan

C'est globalement bien ! 