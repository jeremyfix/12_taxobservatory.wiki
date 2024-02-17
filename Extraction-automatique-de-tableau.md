
# Tabula

Outil java, disponible ici : https://github.com/tabulapdf/tabula

## Pour expérimenter

- récupérer le jar du github
- exécuter

```
java -jar tabula.jar
```

- ouvrir le navigateur sur [http://127.0.0.1:8080](http://127.0.0.1:8080)
- déposer un fichier PDF et on peut détecter automatiquement les tableau et extraire les données

## Detection automatique des tables

La détection automatique des tableau est relativement OK mais un peu à côté quand même

Sur Allianz CbCr 2017.pdf

![image](https://github.com/jeremyfix/12_taxobservatory/assets/1128418/1f61da76-07e0-45f3-a5e8-51b4bbcd0f8a)

## Extraction des données

Si on recadre la sélection 

![image](https://github.com/jeremyfix/12_taxobservatory/assets/1128418/effc2d5f-72ab-497d-8a8e-ae76bb147ac9)

On obtient alors :

![image](https://github.com/jeremyfix/12_taxobservatory/assets/1128418/9dcce754-ef4a-45c7-9423-fae4a6eac275)

