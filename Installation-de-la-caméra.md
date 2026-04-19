
***
# Structure du dossier Camera:  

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

# Initialisation de la caméra

***

Selon le système d'exploitation (Windows ou Linux) changez l'argument du backend dans les fichier main_video et capture_calibration

`    #Initiation de la caméra
    cap = cv2.VideoCapture(0, cv2.CAP_V4L2) 
` Windows

`    #Initiation de la caméra
    cap = cv2.VideoCapture(0, cv2.CAP_DSHOW)
` Windows


***

# Calibration
***

La calibration doit être fait lors de la première utilisation de la caméra ou lorsque la caméra est changée.

Cette étape consiste à prendre en photo un échiquier pour permettre à OpenCV de calculer une matrice de facteur de déformation et de distance pour contrer l'effet "fish-eye" de la lentille. Cet effet vient fausser les mesure de position que la caméra permet d'obtenir, en particulier dans les coins où l'effet est plus important

**capture_calibration.py** est seulement un programme permettant la sauvegarde d'image sous forme : calib_{i}.jpg

Les images sont ensuite utilisées par **calibration.py**. 

À noter que n'importe quel plateau quadrillé peut être utilisé, mais les dimension doivent être modifier pour que la fonction `cv2.findChessboardCorners` puisse le détecter. Les dimensions correspondent au nombre de case -1.

`# Dimmension du plateau quadrillé`

`lar =7` //valeur à modifier

`haut= 7` //valeur à modifier

`chessboard_size = (lar,haut)`


### Détection des cases

<img width="291" height="327" alt="image" src="https://github.com/user-attachments/assets/06b31048-22c0-4e27-ba82-0ac46f8841e2" />




Les fichier enregistré sont :


`np.save("Camera/K.npy", K)`

`np.save("Camera/dist.npy", dist)`

Faire attention à changer le nom des fichier si la calibration doit être refait plusieurs fois pour ne pas écraser les anciens.

###  Exemple de calibration

Avant calibration

<img width="471" height="353" alt="image" src="https://github.com/user-attachments/assets/3fb55d46-c131-4fea-9663-465b859f8318" />


Après calibration 

<img width="471" height="353" alt="image" src="https://github.com/user-attachments/assets/a57cc19e-5289-4daf-8df2-7c109ea2c052" />


***

# Model de reconnaissance

***
Le model de reconnaissance utilisé dans le projet est **jelly_bean1.pt**

Ce model permet d'identifier des Jelly Bean de différente couleurs

### Exemple de détection
<img width="556" height="417" alt="image" src="https://github.com/user-attachments/assets/51863be8-b526-49c1-bf84-83804a73b425" />

Pour modifier ou entrainer un autre model, voir https://docs.ultralytics.com/modes/train/
