# 🚗 Détection de Voitures et Lecture Automatique de Plaques d’Immatriculation

**Équipe : Lamyae Tala & Israa Aqdora**

Ce projet combine la **détection de voitures** avec **YOLOv8** et la **lecture de plaques d’immatriculation** via **OpenCV** et **Tesseract OCR**. Il permet de traiter des images et des vidéos, avec la possibilité d’exporter les plaques détectées dans un fichier Excel.

---

## 🛠 Technologies Utilisées

* **Python 3.x**
* **Ultralytics YOLOv8** pour la détection de voitures
* **OpenCV** pour le traitement d’images et la détection de plaques
* **Pytesseract** pour la lecture OCR des plaques
* **Matplotlib** pour l’affichage des résultats
* **Pandas & OpenPyXL** pour l’exportation des plaques détectées

---

## ⚙️ Fonctionnalités

### Détection de voitures avec YOLOv8

* Détecte les voitures sur images et vidéos.
* Affiche un cadre autour de chaque voiture détectée avec le score de confiance.
* Filtrage pour ne détecter que les voitures (`car`).

### Détection et lecture de plaques d’immatriculation

* Détection via Haar Cascade.
* Prétraitement pour OCR : conversion en niveaux de gris, flou, seuillage.
* Lecture du texte de la plaque avec Tesseract.
* Affichage des plaques détectées sur l’image ou la vidéo.

### Exportation des résultats

* Possibilité d’enregistrer les plaques détectées dans un fichier Excel.
* Nettoyage automatique des doublons et filtrage des plaques valides.

---

## 💻 Installation

1. Installer les dépendances :

```bash
pip install opencv-python ultralytics matplotlib pytesseract pandas openpyxl
```

2. Installer **Tesseract OCR** :

* Windows : [https://github.com/tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract)
* Mac : `brew install tesseract`
* Linux : `sudo apt install tesseract-ocr`

3. Configurer le chemin de Tesseract si nécessaire :

```python
pytesseract.pytesseract.tesseract_cmd = r'C:\Program Files\Tesseract-OCR\tesseract.exe'
```

---

## 🚀 Utilisation

### Détection de voitures sur image

```python
detect_cars_on_image('chemin/vers/image.png')
```

### Détection de voitures sur vidéo

```python
detect_cars_on_video('chemin/vers/video.mp4')
```

### Détection et lecture de plaques sur image

```python
detect_and_read_plate('chemin/vers/image.jpg')
```

### Détection et lecture de plaques sur vidéo avec export Excel

```python
detect_and_read_plate_from_video('chemin/vers/video.mp4', 'detected_plates.xlsx')
```

---

## 📌 Remarques

* La qualité de l’image/vidéo influence directement la précision des détections et de l’OCR.
* YOLOv8 fonctionne plus rapidement sur GPU, sinon le traitement vidéo peut être lent.
* Les plaques floues ou très petites peuvent être mal détectées.

---

## 🔮 Perspectives d’amélioration

* Remplacer Haar Cascade par un modèle deep learning pour la détection des plaques.
* Ajouter un suivi des voitures pour éviter les doublons dans les vidéos.
* Détecter automatiquement le format/pays des plaques pour améliorer l’OCR.
