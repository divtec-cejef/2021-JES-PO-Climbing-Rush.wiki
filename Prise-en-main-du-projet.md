# Introduction
Cette prise en main du projet servira à comprendre et à manipuler les différentes technologies utilisées.

# Technologies utilisées
* Arduino
* Zero Delay Arcade

# Inventaire 
* x1 PC de production
* x1 Arduino
* x1 Plaque Grove Base Shield V2.0,
* x1 Plaque zero delay arcade
* x4 Boutons
* x4 Anneaux LED's (seeed Grove - RGB LED Ring 24x)

# Logiciels
Il faudra installer les logiciels suivants (se référencer à  la doc technique en cliquant sur les liens ci-dessous) :
* Unity : [https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/wiki/Doc-Technique#unity-hub](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/wiki/Doc-Technique#unity-hub)
* Rider : [https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/wiki/Doc-Technique#rider](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/wiki/Doc-Technique#rider)
* Arduino IDE : [https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/wiki/Doc-Technique#arduino](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/wiki/Doc-Technique#arduino)

# Mise en place du matériel
* Brancher les câbles dont les couleurs des fils sont : **noirs**, **rouges**, **jaunes** et **blancs** à l'Arduino
* Brancher les câbles dont les couleurs des fils sont : **jaunes**, **orange** à la plaque zero delay arcade 
* Connecter l'Arduino au pc
* Connecter la plaque zero delay arcade au pc

# Créer un projet sur Unity
[Création d'un projet Unity](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/wiki/Doc-Technique#cr%C3%A9er-un-projet-sur-unity-hub)

# Ajouter un cube dans la scène
* Ajouter un cube, pour ce faire, cliquer sur le petit **+**, positionnez-vous sur **3D Object** et dans la liste déroulante cliquez sur **Cube**. Un cube apparaît dans la scène. 

![Create cube unity](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Create_Cube_Unity.png)


* Ajouter un **Material** au cube, il permet au cube de prendre une couleur si on change la couleur du **Material**. Clique droit dans **Assets** >> **Create** >> **Material**. Un **Material** se crée, glissez-le sur le cube depuis la scène.

![Material cube unity](https://github.com/divtec-cejef/2021-JES-PO-Climbing-Rush/blob/main/img/Material_Cube_Unity.png)

* Ajouter un script au cube

