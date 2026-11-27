# ESILab
🇫🇷 English version: [README.md](README.md)

ESILab permet de visualiser et de naviguer dans des nuages comprenant un très grand nombre de points.
Le logiciel se base sur des nuages de points au format **OCTI**. Format obtenu à partir de fichiers **PTS** et de l'outil de conversion [3DModelConverter](https://github.com/PerceptionRobotique/3DModelConverter).


![Interface ESILab](docs/screenshots/ESILab_main.png)

## ⚙️ Installation Windows

1. Télécharger [`ESILab_Setup.exe`](https://github.com/PerceptionRobotique/ESILAB/releases/download/latest/Esilab_Setup.exe)
2. Lancer l’installateur depuis le dossier Téléchargements  
   - Si un avertissement de sécurité Windows apparaît, cliquer sur **“Plus d’informations”**, puis **“Exécuter quand même”**
3. Suivre l’assistant d’installation

## 🚀 Utilisation

1. Cliquer sur **File/Open Model** et sélectionner un fichier **OCTI**. Veiller à ce que le fichier **`name`_LO.txt** soit dans le même dossier que le fichier **`name`.octi** et que leurs noms **`name`** soient les mêmes.
2. Utiliser les fonctionnalités d'ESILab pour naviguer dans le nuage de points, enregistrer des images, créer des coupes, générer des vidéos, etc... 

Consulter la [documentation complète](docs/Manuel_ESILab_fr.pdf).

Télécharger des exemples de [`dossiers OCTI`](https://extra.u-picardie.fr/nextcloud/index.php/s/ZPgQs8JKQ7mDKPC).


## ℹ️ À propos

ESILab est développé par le **Laboratoire MIS (Modélisation, Information & Systèmes)**  
de l’**UPJV (Université de Picardie Jules Verne)**.

👉 https://www.mis.u-picardie.fr/


## 🛠️ Support & maintenance

Pour toute demande de support technique, veuillez contacter :  
📧 esilab@u-picardie.fr


## 📦 Versions

👉 [Voir toutes les versions](https://github.com/PerceptionRobotique/ESILab/releases)

## Bibliothèques tierces

Ce logiciel utilise les composants tiers suivants :

- Qt (LGPL v3)
- FFmpeg (LGPL)
- GLM (licence MIT)
- XInput (API système Windows)
- OpenXR (Apache License 2.0)

Ces composants sont soumis à leurs propres licences.

Voir THIRD_PARTY_LICENSES.txt pour tous les détails.

### Conformité Qt et FFmpeg

Cette application utilise Qt et FFmpeg sous la licence LGPL.

Les utilisateurs sont autorisés à remplacer ou modifier ces bibliothèques et à relier à nouveau l’application en conséquence, comme l’exige la LGPL.

## Citation
Si vous utilisez **ESILab** pour vos travaux de recherche, merci de citer la publication suivante :

> El Mustapha Mouaddib, Jordan Caracotte, Dorian Kempf, Noël Villette, and Thibault Potin. **ESILab: An efficient software for immersion and exploitation of large point clouds**. In *Digital Heritage (DH) World Congress*, Siena, Italy, September 2025. The Eurographics Association. https://doi.org/10.2312/dh.20253342

### BibTeX

```bibtex
@inproceedings{mouaddib:hal-05298595,
  title = {ESILab: An efficient software for immersion and exploitation of large point clouds},
  author = {Mouaddib, El Mustapha and Caracotte, Jordan and Kempf, Dorian and Villette, No{\"e}l and Potin, Thibault},
  booktitle = {Digital Heritage (DH) World Congress},
  address = {Siena, Italy},
  organization = {Università di Siena},
  publisher = {The Eurographics Association},
  year = {2025},
  month = sep,
  doi = {10.2312/dh.20253342},
  url = {https://hal.science/hal-05298595},
  keywords = {Point cloud exploitation, 3D Visualisation, Point cloud immersion},
  hal_id = {hal-05298595}
}
```

La publication est également disponible sur HAL :
https://hal.science/hal-05298595