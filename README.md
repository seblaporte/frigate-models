# frigate-models

Modèles de détection d'objets au format ONNX pour [Frigate](https://frigate.video), exportés par la CI de ce repo.

Ce sont des poids génériques (COCO, 80 classes), sans donnée propre à une installation. Chaque modèle est publié en asset de release, sous un nom qui contient le début de son sha256 : un nouveau modèle a toujours un nouveau nom.

## Exporter un modèle

Actions → **Export d'un modèle** → *Run workflow*, en choisissant la taille (`t`, `s`, `m`, `c`, `e`) et la résolution (`320` ou `640`).

Le workflow suit la procédure d'export YOLOv9 de la documentation de Frigate, avec le code [WongKinYiu/yolov9](https://github.com/WongKinYiu/yolov9) épinglé par commit (`YOLOV9_COMMIT`). L'export n'est pas reproductible au bit près, car toutes les dépendances Python ne sont pas épinglées. C'est le sha256 du fichier publié qui fait foi, et il est épinglé côté consommateur.

Les notes de chaque release donnent le sha256, la provenance (commit yolov9, empreinte des poids d'origine, lien vers le run) et la ligne `models.lock` prête à copier.

## Utilisation avec Frigate

```yaml
model:
  model_type: yolo-generic
  width: 320   # = résolution de l'export
  height: 320
  input_tensor: nchw
  input_dtype: float
  path: /config/model_cache/<fichier>.onnx
  labelmap_path: /labelmap/coco-80.txt
```

## Licence

Les poids et le code d'export viennent de [YOLOv9](https://github.com/WongKinYiu/yolov9) (GPL-3.0) et sont redistribués sous la même licence.
