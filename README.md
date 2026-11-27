# ESILab

🇫🇷 Version française : [README.fr.md](README.fr.md)

ESILab allows you to visualize and navigate through point clouds containing a very large number of points.  
The software is based on point clouds in **OCTI** format. This format is generated from **PTS** files using the [3DModelConverter](https://github.com/PerceptionRobotique/3DModelConverter) tool.

![ESILab Interface](docs/screenshots/ESILab_main.png)


## ⚙️ Installation Windows

1. Download [`ESILab_Setup.exe`](https://github.com/PerceptionRobotique/ESILAB/releases/download/latest/Esilab_Setup.exe)
2. Run the installer from your Downloads folder  
   - If a Windows security warning appears, click **“More info”**, then **“Run anyway”**
3. Follow the installation wizard

## 🚀 Usage

1. Click **File/Open Model** and select an **OCTI** file. Make sure that the file **`name`_LO.txt** is in the same folder as the **`name`.octi** file and that both share the same base name **`name`**.
2. Use ESILab features to navigate through the point cloud, take screenshots, create cross-sections, generate videos, etc.

See the full [documentation](docs/Manuel_ESILab.pdf).

Download sample [`OCTI folders`](https://extra.u-picardie.fr/nextcloud/index.php/s/ZPgQs8JKQ7mDKPC).

## ℹ️ About

ESILab is developed by the **MIS Laboratory (Modélisation, Information & Systèmes)**  
at **UPJV (University of Picardie Jules Verne)**.

👉 https://www.mis.u-picardie.fr/

## 🛠️ Support & maintenance

For any technical support requests, please contact:  
📧 esilab@u-picardie.fr

## 📦 Versions

👉 [See all releases](https://github.com/PerceptionRobotique/ESILab/releases)

## Third-Party Libraries

This software uses the following third-party components:

- Qt (LGPL v3)
- FFmpeg (LGPL)
- GLM (MIT license)
- XInput (Windows system API)
- OpenXR (Apache License 2.0)

These components are subject to their own licenses.

See THIRD_PARTY_LICENSES.txt for full details.

### Qt and FFmpeg compliance

This application uses Qt and FFmpeg under the LGPL license.

Users are allowed to replace or modify these libraries and relink the application accordingly, as required by the LGPL.


## Citation

If you use **ESILab** in your research, please cite the following publication:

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
````

The publication is also available on HAL:
https://hal.science/hal-05298595