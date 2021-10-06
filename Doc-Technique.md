## Sommmaire

* [Environnement de développement](#Environnement-de-développement)
   * [Unity Hub](#Unity-Hub)
   * [Créer un nouveau projet](#Créer-un-projet-sur-Unity-Hub)
   * [Rider](#Rider)
      * [Ouvrir les scripts C# sur Unity depuis Rider](#ouvrir-les-scripts-c-sharp-sur-rider-depuis-unity)
* [Matériel](#Matériel)
* [Connecter les boutons à la plaque zero delay arcade](#connecter-les-boutons-à-la-plaque-zero-delay-arcade)
* [Récupération des inputs des 10 boutons poussoirs](#Récupération-des-inputs-des-10-boutons-poussoirs)
   * [Installation du paquet **Input System**](#Installation-du-paquet-Input-System)
   * [Faire le lien entre Unity et les boutons poussoirs](#Faire-le-lien-entre-Unity-et-les-boutons-poussoirs)
   * [Scrpit pour bouger le personnage avec les boutons](#Scrpit-pour-bouger-le-personnage-avec-les-boutons)
* [Arduino](#Arduino)
   * [Brancher les LED's à l'arduino](#Brancher-les-LEDs-à-larduino)
   * [Coder l'arduino](#Coder-larduino)
   * [Relier l'arduino et unity](#relier-larduino-et-unity)
* [Créer un cube](#créer-un-cube)
   * [Ajout d'un material au cube](#Ajout-dun-material-au-cube)
* [Test du projet](#test-du-projet)

## Environnement de développement

### Unity Hub

Moteur de jeu, permettant la création et la gestion de contenu 3D

* Créer un compte personnel sur le site d'Unity : [https://unity.com/](https://unity.com/)
* Télécharger Unity Hub :
   * Se connecter avec le compte précédement créé sur Unity Hub. 🔴 Attention il ne faut pas être connecté au réseau DIVTEC lors de la connexion du 
     compte sur Unity Hub 
   * Ajouter la version recommandé d'Unity (pour notre part : Unity 2020.3....). 🔴 Attention il ne faut pas être connecté au réseau DIVTEC lors de 
     l'installation de la version sur Unity Hub.
       * Lancer **Unity Hub**, dans le menu de gauche **Installs**, bouton **ADD** et installer la version recommandé. 🔴 Lors de l'installation de 
         Unity il ne faut pas installer **Visual Studio**, nous utiliserons un autre IDE (_Rider_).
       * ![Unity Hub installs](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Unity_Hub_Installs.png)

### Créer un projet sur Unity Hub

* Une fois **Unity Hub** ouvert, dans le volet de gauche, sélectionner **Projects** et cliquez sur **NEW** 
* Choisissez un **Templates 3D**
* Nommer le projet et choisissez un emplacement où il sera sauvegardé
* Terminer la création du projet en cliquant sur **CREATE**

![](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/nouveauProjetUnityHub.png)



### Rider

IDE multiplateforme sur lequel nous coderons.

* Télécharger Rider depuis ce lien : [https://www.jetbrains.com/rider/](https://www.jetbrains.com/rider/)
* Installer Rider avec les paramètres par défaut
* Ne pas ajouter d'options lors du premier démarrage de Rider
* Se connecter avec son compte JetBrains lors du premier démarrage ou activer la licence d'essai de 30 jours


#### Ouvrir les scripts C sharp sur Rider depuis Unity 

* Dans un projet Unity suivre les étapes suivantes :
* Edit > Preferences > Exertnal Tools
* Sous la liste déroulante _External Script Editor_ choisir Rider xxxx.x.x (numéro de version)
* ![Fenêtre des preferences Unity](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Unity_external_tools.png)


***


## Matériel

Liste du matériels : 
* 8x ou 4x Boutons poussoirs
* 8x ou 4x Câbles pour connecter les boutons à la plaque _Zero Delay Arcade_
* 1x Arduino Uno
* 8x ou 4x Anneaux LED's (seeed Grove - RGB LED Ring 24x)
* 8x ou 4x Câbles pour connecter les LED's à l'arduino

***

## Connecter les boutons à la plaque Zero Delay Arcade
Nous utilisons la plaque _Zero Delay Arcade_ qui permet de faire l'interface entre le PC et les boutons. La plaque se connecte en USB au PC. 

Voici comment connecter les boutons à la plaque : 

* Brancher les fils aux boutons (répétez 4 fois)
* ![Brancher les fils aux boutons](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Connection_boutons_fils.jpg)
* Connecter les boutons à la plaque, **bouton 1** au **connecteur 1**, **bouton 2** au **connecteur 2**, ainsi de suite
* ![Brancher les boutons et le câble USB sur la plaque USB Joystick]https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Example_Button_Connecter.jpg)
* Connecter le port USB de la carte sur le PC


La carte se fait reconnecter automatiquement par Windows. Pour vérifier cela il suffit d'aller voir les propriétés de cette dernière :
* WIN + R 
* Saisir dans la boîte de dialogue qui est apparu : _joy.cpl_
* Sélectionner **Generic USB Joystick** 
* Propriétés

En appuyant sur les boutons physiques, les boutons virtuels de 1 - 4 devrait s'allumer en rouge.


***


## Récupération des inputs des 4 boutons poussoirs

### Installation du paquet **Input System**

Grâce à la plaque **Zero Delay Arcade**, les boutons poussoirs fonctionnent comme une manette de jeu. Pour gérer des actions lorsqu'on appuie sur les boutons, on doit installer un package dans Unity.

* Dans le projet Unity : 
   * Dans le menu en haut **Window** > **Package Manager**
   * Il faut trier la liste des paquets par **Unity Registry**
   * Rechercher dans la zone de recherche **Input System**, et installez-le
   * ![Package Input System](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Unity_Window_Package_Manager_InputSystem.png)


### Faire le lien entre Unity et les boutons poussoirs

* Dans le projet >> clic droit dans **Assets** >> **Create** >> **Input Actions**
   * Nommez-le **ColorControls**
* Ouvrez-le, et ajouter **Action Maps** à l'aide du petit bouton **+**
   * Nommez-le **Gameplay**
* Dans la deuxième colonne une action s'est créée
   * Renommez-la en **Button1**
   * Faites descendre la petite flèche, un champ **<No Binding>** doit apparaître
   * Sur ce champ, dans **Properties** (troisième colonne), un champ **Path** avec une liste déroulante doit figurer
   * Cliquez sur cette dernière, et un bouton **Listen** apparaît
   * Le bouton **Listen** va écouter les ports où il recevra une entrée, appuyer sur le premier bouton de votre plaque
   * Et le nom de l'entrée du bouton doit apparaître, sélectionnez-le
   * ![Button listen](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Unity_Control_Gameplay_listen_button.png)
   * Répétez les opérations avec les boutons restants
   * ![All buttons](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Unity_Control_Gameplay_buttons.png)

Avant de fermer cette fenêtre, il faut respectivement attribuer ces touches en C#, pour ce faire il suffit de cocher la case **Generate C# Class** et ensuite **Apply**.

![Generate C# Code](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Generate_Code_C%23_Buttons.png)

Ensuite pour pouvoir utiliser les boutons dans **Unity**, il suffit d'aller dans **Eddit** (sur le ruban en haut de la fenêtre) >> **Project Settings** >> se placer sur **Player** >> déroulez **Other Settings** >> descendez jusqu'à **Configuration**, modifier le paramètre de **Active Input Handling**, déroulez la liste déroulante, et cliquez sur **Both**.

![Active Input Handling](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Active_Input_Handling_Both.png)

### Script pour interagir avec objet grâce aux boutons

Pour faire changer la couleur du cube, il faudra pouvoir appeler les 4 boutons qu'on vient au préalable de configurer dans **Input System**. Pour ce faire nous créons un script qui appelle une fonction qui interagit avec un objet lorsqu'on presse sur un des quatre boutons.

* Créer un script 
   * Dans le projet >> clic droit dans **Assets** >> **Create** >> **C# Script**
   * ![Create Script C#](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Create_Script_C%23.png)
   * Rennomer ce script **ChangeColor**
   * Ouvrez le script (double clic dessus)
   * Copier le **code** du lien suivant : [https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/ChangeColor](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/ChangeColor)
   * Coller le code que vous avez copié dans le script **ChangeColor**
  


***



## Arduino

Nous utilisons un **Arduino Uno** qui a pour but de faire l'interface entre **Unity** et les **anneaux lumineux**. Depuis Unity nous envoyons sur le __Port série__ de l'arduino quel anneau et quelle couleur doit s'afficher.

L'arduino comporte une plaque **Grove Base Shield V2.0**, sur laquelle est branchée les quatre anneaux LEDs avec un cable de 2 mètre chacun.

Pour pouvoir utiliser l'arduino, nous devons installer un IDE. Pour notre part, nous utilisons Arduino IDE, ci-dessous le lien pour le télécharger : 

[https://www.arduino.cc/en/software](https://www.arduino.cc/en/software) prenez la version **Windows Win 7 and newer**.

![Version de téléchargement du IDE Arduino](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/DownloadArduinoIDE.png)

### Brancher les LED's à l'arduino

Les câbles doivent être branchés dans un ordre précis à l'arduino. 
* Le premier anneau LED's doit être branché au connecteur **A0**
* Les anneaux LED's restants doivent être branchés de façon croissante depuis le connecteur **D2** jusqu'au connecteur **D8**
* 🔴 L'ordre des branchements des anneaux LED's doit correspondre à l'ordre des branchements des boutons pressoirs : 
   * Example : le premier bouton pressoir est connecté à la plaque **Zero Delay Arcade** au premier connecteur, le câble de la LED de ce même bouton doit être branché au port **A0** de l'Arduino.

![Grove Base Shield V2](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Plaque_Grove_Base_Shield_V2.jpg)

### Coder l'arduino
Pour allumer les LED's il faut une librarie externe d'arduino, téléchargez-la sur le github en cliquant sur le rectangle en vert **Code**, et cliquez sur **Download Zip** : [https://github.com/Seeed-Studio/Seeed_LED_Ring/](https://github.com/Seeed-Studio/Seeed_LED_Ring)

Pour ajouter la librairie qu'on vient de télécharger il suffit de suivre le tuto suivant : [https://wiki.seeedstudio.com/How_to_install_Arduino_Library/](https://wiki.seeedstudio.com/How_to_install_Arduino_Library/)

Une fois que vous avez importer la librairie, le code de l'arduino se trouve dans la branche [CodeArduino](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/tree/CodeArduino), téléchargez-le, dézippez-le, à l'intérieur doit se trouver le code pour allumer les LED's des anneaux. Ouvrez-le avec l'IDE arduino, une fois ouvert suivez les étapes suivantes : 
* Dans l'onglet **Outils** vérifier que le **Type de carte** est égal à : **Arduino Uno**, si ce n'est pas le cas, choisissez-le dans la liste déroulante.
* Dans l'onglet **Outils** sélectionnez le **Port** qui apparaît et retenez le numéro du **Port**, si aucun port ne s'affiche retirer l'arduino et rebranchez-le. Répétez l'opération.
* Une fois que le port a été spécifié, téléversez le code sur l'arduino, à l'aide de la flèche qui va vers la droite en haut à gauche.


### Relier l'arduino et Unity

Pour pouvoir contrôler l'arduino depuis Unity, il faut modifier quelques paramètres.
Dans un projet Unity, **Edit** >> **Project settings**, dans la liste déroulante à droite, se positionner sur **Player**, descendez jusqu'à voir apparaître la section **Configuration**. Modifiez **Api Compatibility Level**, en le changeant en **.NET 4.x**.

![Api compatibility level](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Project_Settings_Player_API_Compatibility_Level.png)

Pour l'instant on permet juste à Unity de communiquer sur le **Port Série**, sur lequel on va communiquer avec l'arduino.

Pour pouvoir gérer l'arduino depuis Unity, il suffit de remplacer dans la classe qu'on a créée **ChangeColor** le code suivant : 
il faut créer un **Script C#**, intialiser l'arduino avec le code suivant : https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/ChangeColorArduino




Avant de pouvoir communiquer avec l'arduino il faut ouvrir le **Port** avec le code suivant dans la méthode **Start()** : 

**SerialPort** devra être en rouge et **Rider** vous indiquera une erreur. Il suffit juste de se placer avec le curseur de la souris sur **SerialPort** et presser simultanément sur les touches **ALT** + **ENTER** et **Import type 'System.IO.Ports.SerialPort'** >> **Import type 'SerialPort' in file**.

Remplacer le *COM5* par le port que vous avez attribué à l'arduino dans l'IDE.


***

## Créer un cube

En appuyant sur les boutons avec leur couleur définie, le cube prendra la couleur du bouton pressé.

Pour créer un cube : 
* Appuyer sur le **+** en bas de l'onglet **Hierarchy**, placez-vous sur **3D Object** >> **Cube**
* ![Create Cube](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Create_Cube_Unity.png)
* Un cube apparaîtra dans la scène

### Ajout d'un material au cube

Pour pouvoir changer la couleur du cube il faut lui ajouter un **Material** : 
* Dans le projet >> clic droit dans **Assets** >> **Create** >> **Material**
* ![Create Material](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Material_Cube_Unity.png)
* Glissez ce **Material** sur le cube

***

## Test du projet
* Glissez le script **ChangeColor** sur le cube
* Appuyez sur le bouton play au milieu en haut
* ![Button play](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Button_Play.png)
* Unity vous met directement sur l'onglet **Game**
* Vous devez normalement voir le cube, si ce n'est pas le cas, arrêtez le jeu en cliquant sur le bouton play en bleu
* ![Button Pause](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Button_Pause.png)
   * Et bouger **Main Camera** pour que vous puissiez voir le cube depuis l'onglet **Game**
   * Relancez le jeu
* Si les boutons ne s'allument pas : 
   * Arrêtez le jeu et relancez-le
   * Si les LED's ne sont toujours pas allumées, arrêtez le jeu et débranchez le câble USB de l'arduino au PC et reconnectez-le
   * Relancez le jeu
   * Si les LED's ne s'allument pas vérifiez que vous ayez mis le bon port ("COM...") dans la classe **ChangeColor**

Vous pouvez changer la couleur des boutons mais chaque bouton peut prendre seulement quatre couleurs qui sont : 
* Rouge
* Vert
* Bleu
* Jaune

Si vous voulez changer la couleur des boutons, ouvrez la classe **ChangeColor**, dans la méthode **Start**, il suffit de changer les quatre lignes qui commencent part **dataStream.WriteLine("...")**. Les numéros **1 - 2 - 3 - 4** correspondent aux numéros des boutons et **r - b - g - y** correspond à la couleur que ces boutons doivent prendre.

🟡 Si vous changez la couleur des boutons, il faut aussi changer la couleur qu'on passe en paramètre dans la méthode **ChangeColorOfCube**.





