# Transfer Learning avec ResNet50 et GoogLeNet

## Overview

Images resized to 224×224, pretrained backbones frozen, only classification heads trained; compares accuracy, parameter counts, and training time, with automatic GPU/CPU detection.

Ce projet compare deux modèles préentraînés sur ImageNet :

- **ResNet50**
- **GoogLeNet (Inception v1)**

Les modèles sont utilisés pour classifier des images du dataset **CIFAR-10**.
Les images CIFAR-10 sont redimensionnées en `224 x 224`, puis seules les
couches de classification finales sont entraînées.

Le projet est présenté sous la forme d'un notebook Jupyter :
[test.ipynb](./test.ipynb).

## Fonctionnalités

- Téléchargement automatique de CIFAR-10 avec `torchvision`
- Prétraitement et redimensionnement des images
- Utilisation d'un sous-ensemble du dataset pour accélérer la démonstration
- Gel des backbones préentraînés
- Entraînement des têtes de classification
- Évaluation avec l'accuracy sur le jeu de test
- Comparaison du nombre de paramètres et du temps d'entraînement
- Détection automatique du GPU ; le CPU est utilisé si aucun GPU n'est disponible

## Prérequis

- Python 3.9 ou version ultérieure recommandée
- Jupyter Notebook ou JupyterLab
- Un GPU NVIDIA n'est pas nécessaire : le notebook fonctionne aussi sur CPU

## Installation

Depuis la racine du projet, créez et activez un environnement virtuel :

### Windows PowerShell

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

Installez ensuite les dépendances :

```powershell
pip install -r Requirements.txt
```

Si PowerShell bloque l'activation de l'environnement virtuel, vous pouvez
utiliser directement le chemin de l'interpréteur Python situé dans
`venv\Scripts\python.exe`.

## Lancer le notebook

```powershell
jupyter notebook
```

Ouvrez ensuite `test.ipynb` et exécutez les cellules dans l'ordre.

Vous pouvez également utiliser JupyterLab :

```powershell
jupyter lab
```

## Utilisation du CPU et du GPU

Le notebook détecte automatiquement le matériel disponible :

```python
DEVICE = "cuda" if torch.cuda.is_available() else "cpu"
```

Sans GPU, le calcul se fait sur le CPU. Le notebook réduit alors
automatiquement la taille du sous-ensemble et le nombre d'epochs afin de
limiter le temps d'exécution.

## Données

CIFAR-10 est téléchargé automatiquement dans le dossier `data/` lors de la
première exécution. Ce dossier est ignoré par Git via
[.gitignore](./.gitignore).

Les images originales ont une taille de `32 x 32`. Elles sont redimensionnées
à `224 x 224` pour être compatibles avec les modèles préentraînés sur
ImageNet.

## Organisation du notebook

1. Configuration et reproductibilité
2. Chargement de CIFAR-10 et création des `DataLoader`
3. Inspection d'un batch d'images
4. Construction de ResNet50 et GoogLeNet
5. Entraînement de ResNet50
6. Entraînement de GoogLeNet
7. Comparaison des performances
8. Affichage de prédictions et discussion

## Fichiers générés et ignorés

Le fichier [.gitignore](./.gitignore) exclut notamment :

- l'environnement virtuel `venv/`
- les données téléchargées dans `data/`
- les checkpoints Jupyter
- les fichiers de modèles entraînés (`.pt`, `.pth`, `.ckpt`)

