### Attention
***
Certaines parties de cette page wiki comporte des termes anglais puisque se sont les termes conventionnels utilisés. De plus, ce HMI (Human-machine interface), présente beaucoup de fonctionnalitées et ces dernières dépendent parfois de modules qui sont offert gratuitement par l'application ou par des industries qui sont en partenariat avec la compagnie produisant cette application. De ce fait, il n'est pas assuré que ces modules seront disponible dans le futur puisque le partenariat peut terminer à tout moment. C'est pourquoi, avec le module utilisé, une description des fonctionnalitées recherchées sera présentée pour que vous puissiez trouver un module comparable si celui utilisé n'est plus disponible.
***

### Principe
Ce HMI travaille en temps-réel sur votre ordinateur. Cela permet de réduire la charge de travail sur le Rapsberry PI. Voici une liste de se que ce wiki présente:
 
 * Installation du HMI
 * Installation des différents modules
 * Se qui est nécessaire à installer chez le RaspberryPI
 * Comment est-ce que le HMI fonctionne?
***

### Installation de l'application
***
Pour installer l'application, visitez le site internet de "inductive automations" et suivez les étapes pour installer l'application designer de ignition.
Dès que tout est installé, ouvrez un nouveau projet dans le designer et APRÈS avoir installé et activé les différents modules, importez le fichier du projet offert sur le github (nommé: "Saltimbanque_2026-04-18_1915.zip") . NOTE: Certaines fonctionnalitées ne sont pas importé avec ce fichier, nous allons donc expliquer le fonctionnement pour que vous soyez en mesure de mettre sur votre projet ces dernières. 
<img width="1121" height="205" alt="image" src="https://github.com/user-attachments/assets/28b4ac52-596b-4030-bcb5-a475ffb6b602" />

***
### Installation des différents modules
***

Deux modules sont utilisé pour le fonctionnement de ce HMI. Pour trouver ces modules, vous pouvez visiter le site officiel de "Inductive automations" et cherchez pour ces modules. Ils sont normalement offert à cet endroit. Si ce n'est pas le cas, il est parfois possible de trouver un autre site internet qui offre ces modules. Vous allez devoir télécharger le fichier du module (.modl). Il est impossible pour nous d'offrir les modules sur github pour 2 raisons.  Premièrement, avec chaques nouvelles versions de Ignition, le fichier devient incompatible donc une nouvelle version du module doit être téléchargée. Deuxièmement, si la compagnie révoque son entente avec Ignition, alors nous n'aurons pas les droits d'offrir ces modules.

Pour activer le module, allez sur votre plateforme de travail Ignition, pour ce faire, allez sur votre "designer" et ouvrez votre projet de travail. Une icône en bas à droite devrait s'afficher. Si vous clickez sur l'icône, la plateforme de travail va s'ouvrir.
<img width="1918" height="1018" alt="image" src="https://github.com/user-attachments/assets/f49d0ef6-3c4f-4346-966c-02d74806d8ea" />

Sur la plateforme, allez sur l'onglet "Plateform" suivi de "Module" (connectez vous si vous ne voyez pas ces onglets). Dans onglet, vous allez devoir clicker sur le bouton "Install or Upgrade Modules", vous aurez la possibilitée de "drag and drop" le fichier .modl du module. 
<img width="1917" height="827" alt="image" src="https://github.com/user-attachments/assets/85feb41b-5327-4d84-9847-db25b09d6896" />

Le premier module à installer est MQTT Engine, ce dernier va permettre la communication avec le RaspberryPI en utilisant l'adresse IP de ce dernier. Après avoir installer ce module, visitez l'onglet "Connections" et vous devrez voir "MQTT Engine" apparaitre dans les choix possible.
<img width="1916" height="342" alt="image" src="https://github.com/user-attachments/assets/5d5912e7-2f93-4c2b-bd0e-86db9683b99c" />

Dans les paramètres de MQTT Engine, allez sur "Servers" et ajoutez un serveur. Nommez le "PiBroker" et mettez l'url suivant "raspberrypi:1883". Ensuite, après avoir mis ces modifications, allez sur l'onglet "Namespaces" et clickez sur "custom". Dans cet onglet, ajoutez les "Custom namespace" suivant: "Item_dropped", "J1_angle", "J1_speed", "J2_angle", "J2_speed", "J3_angle", "J3_speed" et "Robot_state" (ces noms devront être dans la case "MQTT TOPIC" et "Namespace name"). Après avoir créer ces "namespaces" clickez sur les 3 points à la droite de chaqu'un des "namespaces" et clickez sur "sets". Assurez vous, que le serveur concerné est "Default set". 
<img width="1576" height="402" alt="image" src="https://github.com/user-attachments/assets/3053c3b6-93fe-4237-9044-e69e5d9e53cb" />

Pour le dernier module, vous devrez installer "Webdev". Ce dernier va permettre d'installer les fichiers 3D des différentes parties du robot et de les utiliser dans le HMI. Dès que ce module est activé sur Ignition. Ouvrez votre fichier projet sur "Ignition designer" et allez clickez sur l'onglet "Webdev" qui devrait devenir disponible. 
<img width="1919" height="915" alt="image" src="https://github.com/user-attachments/assets/7939719b-dfac-4be9-b762-8e716ee2bd82" />

Comme vous le voyez sur l'image, vous devriez voir des fichiers dans cet onglet lors de l'importation du projet. Ces derniers contiennent les fichiers 3D du robot.

Note importante, vous allez devoir installer une extension sur "VsCode" nommé "Live Server". Ensuite, installez le fichier suivant "Robot3D.html". Mettez le fichier dans un dossier et ouvrez le dossier dans VsCode. Un onglet en bas devrait apparaitre nommé "Go Live". Si vous clickez sur cet onglet, clickez sur cet onglet seulement lorsqu'il est nécessaire d'activer le HMI (une page va s'ouvrir mais vous allez pouvoir la fermer). Cela va permettre d'activer un affichage 3D qui sera utilisé par le HMI.
<img width="1615" height="977" alt="image" src="https://github.com/user-attachments/assets/f4cd7f91-c251-4d5d-82b6-261b719e1769" />

***
### Installation sur le RapsberryPI
***

Sur le RaspberryPI vous allez devoir installer tout se qui est nécessaire pour faire fonctionner MQTT. C'est à dire, vous allez devoir installer les modules de "mosquitto". Pour être précis, dans un "command prompt" entrez la ligne de commande suivante: "sudo apt install - y mosquitto mosquitto-clients" suivi de "sudo systemctl enable mosquitto" et "sudo systemctl start mosquitto". Vous pourrez vérifier si le module fonctionne avec "sudo systemctl status mosquitto". 

***
### Comment le HMI fonctionne
***

Pour lancer le HMI, ouvrez le projet et allez dans l'onglet "Tools" suivi de "Launch Perspective" et de "Launch Session" (assurez vous d'être dans "Perspective" dans le "Project browser"). 

Le HMI est constitué de 4 pages, la page d'accueil permet simplement de présenter sommairement le projet. La page nommée "Blueprint" va permettre d'afficher les pièces du robot en 3D. La page nommée "LiveFeed" ou "Flux en direct" va afficher la vitesse des joints, les différents angles des joints, permettre le contrôle du robot, afficher l'état du robot et même représenter la position du robot en 3D. La dernière page nommée "Statistique" va permettre de montrer l'efficacité du robot sur un graphique. Un bouton permettant de repartir à zéro le graphique est disponible sur la page. 

<img width="1553" height="861" alt="image" src="https://github.com/user-attachments/assets/e213e903-de73-4924-b554-956b5435c245" />
<img width="1918" height="867" alt="image" src="https://github.com/user-attachments/assets/eed24ae5-489c-49f1-9c25-5a90d786bbef" />
<img width="1917" height="867" alt="image" src="https://github.com/user-attachments/assets/3c021701-b6c4-4a18-8778-fdc83b31f25a" />
<img width="1918" height="868" alt="image" src="https://github.com/user-attachments/assets/a9575b7c-c44f-4828-906e-f03173305240" />



