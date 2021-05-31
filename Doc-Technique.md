## Environnement de développement

### Unity Hub

Moteur de jeu, permettant la création et la gestion de contenu 3D

* Créer un compte personnel sur le site d'Unity : [https://unity.com/](https://unity.com/)
* Télécharger Unity Hub :
* Se connecter avec notre compte précédement créer sur Unity Hub. 🔴 Attention il ne faut pas être connecté au réseau DIVTEC lors de la connexion du compte sur Unity Hub 
* Ajouter la version recommandé d'Unity (pour notre part : Unity 2020.3....). 🔴 Attention il ne faut pas être connecté au réseau DIVTEC lors de l'installation de la version sur Unity Hub.
   * Lancer **Unity Hub**, dans le menu de gauche **Installs**, bouton **ADD** et installer la version recommandé. 🔴 Lors de l'installation de Unity il ne faut pas installer **Visual Studio**, nous utiliserons un autre IDE (_Rider_).
   * ![Unity Hub installs](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Unity_Hub_Installs.png)


### Rider (JetBrains)

IDE multiplateforme

* Télécharger Rider depuis ce lien : [https://www.jetbrains.com/rider/](https://www.jetbrains.com/rider/)
* Installer Rider avec les paramètres par défaut
* Ne pas ajouter d'option lors de premier démarrage de Rider
* Se connecter avec son compte JetBrains lors du premier démarrage ou activer la licence d'essai de 30 jours


### Ouvrir les scripts C# sur Unity depuis Rider 

* Dans un projet Unity suivre les étapes suivantes :
* Edit > Preferences > Exertnal Tools
* Sous la liste déroulante _External Script Editor_ choisir Rider xxxx.x.x (numéro de version)
* ![Fenêtre des preferences Unity](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Unity_external_tools.png)


***


## Matériel

Liste du matériels : 
* 10x boutons pressoirs
* 10x câbles pour connecter les boutons à la plaque _Zero Delay Arcade_
* 1x câble pour connecter la plaque _Zero Delay Arcade_ à un PC

Nous utilisons la plaque _Zero Delay Arcade_ qui permet de faire l'interface entre le PC et les boutons. La plaque se connecte en USB au PC. 

Voici comment connecter les boutons à la plaque : 

* Brancher les fils aux boutons (répétez 5 fois)
* ![Brancher les fils aux boutons](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Connection_boutons_fils.jpg)
* Connecter les boutons à la plaque et le câble USB
* ![Brancher les boutons et le câble USB sur la plaque USB Joystick](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Board_USB_Joystick.png)
* Connecter le port USB de la carte sur un PC


La carte se fait reconnecter automatiquement par Windows. Pour vérifier cela il suffit d'aller voir les propriétés de cette dernière :
* WIN + R 
* Saisir dans la boîte de dialogue qui a apparut : _joy.cpl_
* Sélectionner *Generic USB Joystick* 
* Propriétés

En appuyant sur les boutons physiques, les boutons virtuels de 1 - 5 devrait s'allumer en rouge.