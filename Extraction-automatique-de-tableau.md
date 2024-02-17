
# Microsoft DIT

- [DiT: Self-Supervised Pre-Training for Document Image Transformer](https://arxiv.org/abs/2203.02378)
- https://github.com/microsoft/unilm/tree/master/dit



## Pour expérimenter 

Le plus simple est d'utiliser les démos sur hugging face, par exemple

- Démo en ligne sur hugging face : https://huggingface.co/spaces/nielsr/dit-document-layout-analysis

mais on retrouve plusieurs liens pour les différentes 

## Classification de documents

![image](https://github.com/jeremyfix/12_taxobservatory/assets/1128418/311cb48a-b4af-41db-87be-51d0392e6e87)

## Identification des tableaux

![image](https://github.com/jeremyfix/12_taxobservatory/assets/1128418/d95d1441-4bae-4949-8d8e-36a4914ca7b4)


## Extraction des informations

Il y a un pipeline pour l'identification de texte https://github.com/microsoft/unilm/tree/master/dit/text_detection


# [A tester] Microsoft Table Transformer

- https://github.com/microsoft/table-transformer
- CVPR 2022
- https://huggingface.co/docs/transformers/main/model_doc/table-transformer
- Notebook jupyter avec pipeline complet jusqu'à OCR: https://github.com/NielsRogge/Transformers-Tutorials/blob/master/Table%20Transformer/Inference_with_Table_Transformer_(TATR)_for_parsing_tables.ipynb

## Pour expérimenter

## Identification des tableaux

## Extraction des informations


# Table detection with Yolov8s foduucom

- https://huggingface.co/foduucom/table-detection-and-extraction
- dans la catégorie "Table extraction" sur Hugging Face https://huggingface.co/models?other=table+extraction

## Pour expérimenter

C'est très simple, on suit la doc en ligne sur hugging face 

```
from ultralyticsplus import YOLO, render_result

import sys

# load model
model = YOLO("foduucom/table-detection-and-extraction")

# set model parameters
model.overrides["conf"] = 0.25  # NMS confidence threshold
model.overrides["iou"] = 0.45  # NMS IoU threshold
model.overrides["agnostic_nms"] = False  # NMS class-agnostic
model.overrides["max_det"] = 1000  # maximum number of detections per image

# set image
image = sys.argv[1]

# perform inference
results = model.predict(image)

# observe results
print(results[0].boxes)
render = render_result(model=model, image=image, result=results[0])
render.show()
```

## Détection des tableaux 

![image](https://github.com/jeremyfix/12_taxobservatory/assets/1128418/51137571-2ce0-4121-ab3b-dacecb35c448)

![image](https://github.com/jeremyfix/12_taxobservatory/assets/1128418/739a1000-2cb8-4dde-98b6-fe0db8192080)




# [A tester] CascadeTabNet

- Tâche de TableDetection https://paperswithcode.com/task/table-detection
- Disponible ici : https://github.com/DevashishPrasad/CascadeTabNet

D'un papier publié à CVPR 2020 d'un workshop sur l'analyse de structure de documents https://cvpr2020text.wordpress.com/

## Pour expérimenter

Le plus simple est d'utiliser l'image docker 

```
docker pull akadirpamukcu/tabnet
```

## Détection de tableaux

## Extraction des informations


# [A tester] Modèle de langue Mistral ou autre, en utilisant ollama2 ?

## Détection de tableaux

## Extraction des informations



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



# Camelot-py 


- Librairie python [camelot-py](https://github.com/camelot-dev/camelot/)

## Pour expérimenter

```
python -m pip install camelot-py
```

puis simplement

```
import camelot

tables = camelot.read_pdf(filepath)
```

il y a aussi une interface web Excalibur.

## Détection automatique des tableaux

- les résultats sont assez décevants. Sur l'example_set de Kane du 12/02, aucune table n'est détectée !  alors que la table du [PDF fourni en example](https://github.com/camelot-dev/camelot/blob/master/docs/_static/pdf/foo.pdf) par camelot est bien détectée. 

-  sur un plus grand jeu de PDFs, les données mises à disposition par Guliana, il y a parfois des tables détectées mais en général rien du tout.

```
Processing samples/PDFs/Yara_2020_CbCR_3-7.pdf 
<TableList n=0>
Processing samples/PDFs/Wesfarmers_2021_CbCR_5.pdf
<TableList n=0>
Processing samples/PDFs/Telenor_2019_CbCR_16.pdf                                 
<TableList n=0>                              
Processing samples/PDFs/Telenor_2018_CbCR_31.pdf                             
<TableList n=1>
Processing samples/PDFs/TKH_2020_CbCR_52.pdf
openjpeg warning: unspec CS. 3 components. Assuming data RGB.
openjpeg warning: unspec CS. 3 components. Assuming data RGB.
openjpeg warning: unspec CS. 3 components. Assuming data RGB.
openjpeg warning: unspec CS. 3 components. Assuming data RGB.
<TableList n=1>
Processing samples/PDFs/TIM_2019_CbCR_1.pdf    
<TableList n=2>
Processing samples/PDFs/TIM_2020_CbCR_1.pdf
<TableList n=2>
Processing samples/PDFs/Yara_2022_CbCR_4-13.pdf
<TableList n=0>
Processing samples/PDFs/Yokohama_2021_CbCR_2.pdf 
<TableList n=0>
Processing samples/PDFs/TotalEnergies_2020_CbCR_1-8.pdf
<TableList n=0>
Processing samples/PDFs/Vopak_2022_CbCR_1.pdf
<TableList n=0>
Processing samples/PDFs/Vodacom_2021_CbCR_27-30.pdf
<TableList n=0>
Processing samples/PDFs/Yara_2019_CbCR_2-4.pdf
<TableList n=0>
```

## Extraction automatique des valeurs

Etant donné les quelques PDFs ci-dessus pour lesquels des tableaux sont détectés. 

Si une table est détectée, on peut itérer sur ses valeurs, l'exporter en dataframe pandas, html, markdown , etc... quelques examples ci-dessous

### TIM_2021_CbCR_1.pdf

![image](https://github.com/jeremyfix/12_taxobservatory/assets/1128418/0ac5cdb3-0e00-4ec2-bb4d-249e75fba8ab)


Le format n'est pas le bon, il y a 2 colonnes détectées au lieu de 3


|    | 0                  | 1        |
|---:|:-------------------|:---------|
|  0 | 2021               | 2020     |
|    |                    | 2019     |
|  1 | Argentina          | —        |
|    | —                  | —        |
|  2 | Austria            | 0,02     |
|    |  0,06              | (0,02)   |
|  3 | Belgium            | 0,02     |
|    |  0,02              | 0,02     |
| .. | .......            | .....    |
|    | —                  | —        |
| 27 | Venezuela          | —        |
|    |  0,04              | 0,01     |
| 28 | Totali             | (223,36) |
|    |  241,57            | 117,36   |




