 ### Initialisation
***
Structure du dossier Camera:
 *    Camera
 *     |--- K.npy // fichier nécessaire pour enlever la distortion
 *     |--- calibration.py // Créer les fichier K.npy et dist.npy en fonction des images prise par capture_calibration
 *     |--- capture_calibration.py // permet de prendre les images nécessaire à la calibration
 *     |--- dist.npy // fichier nécessaire pour enlever la distortion
 *     |--- integration.py // intégration du main_video sous forme de fonctions pour l'utilisation dans le projet
 *     |--- jelly_bean1.pt // model YOLO
 *     |--- main_video.py // là où se fait le traitement d'image
 *     |--- test_video.py //permet de tester les fonctionnalité du main_video sans le reste du projet

***
### 