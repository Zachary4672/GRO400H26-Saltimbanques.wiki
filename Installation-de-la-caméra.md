
***
### Structure du dossier Camera:  

***

/Camera

---**K.npy** // fichier nécessaire pour enlever la distortion

---**calibration.py** _// Créer les fichier K.npy et dist.npy en fonction des images prise par capture_calibration_

---**capture_calibration.py** _// permet de prendre les images nécessaire à la calibration_

---**dist.npy** _// fichier nécessaire pour enlever la distortion_

---**integration.py** _// intégration du main_video sous forme de fonctions pour l'utilisation dans le projet_

---**jelly_bean1.pt** _// model YOLO_

---**main_video.py** _// là où se fait le traitement d'image_

---**test_video.py** _//permet de tester les fonctionnalité du main_video sans le reste du projet_

***

### Initialisation de la caméra

***

Selon le système d'exploitation (Windows ou Linux) changez l'argument du backend dans les fichier main_video et capture_calibration

`    #Initiation de la caméra
    cap = cv2.VideoCapture(0, cv2.CAP_V4L2) 
` Windows

`    #Initiation de la caméra
    cap = cv2.VideoCapture(0, cv2.CAP_DSHOW)
` Windows


***

### Calibration