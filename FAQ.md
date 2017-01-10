## Installer Uniview
* [Comment récupérer le code d'Uniview?](#recupererCode)

## Utiliser Uniview

* [J'ai un message "unable to get access to your webcam."](#erreurWebcamHttp)
* [J'obtiens le message "La session est suspendue ou terminée" en tant qu'invité.](#erreurRecupDoc)
* [J'obtiens le message "La session est suspendue ou terminée" en tant qu'animateur.](#erreurRecupDocAnim)

## Extension Chrome Uniview

* [La qualité de la vidéo est médiocre.](#qualiteVideoNulle)

---

### Installer Uniview

<h4><a name="recupererCode">Comment récupérer le code d'Uniview?</a></h4>
Il y a deux possibilités pour récupérer les fichiers d'Uniview : 
 * Cloner le projet : 

Vous aurez besoin de [Git](https://git-scm.com) pour cloner le projet. Après l'installation de Git suivez les instructions suivantes : 

 1. Ouvrez Git Bash.
 2. Changez le dossier courant vers le dossier où vous voulez cloner le projet.
 3. Entrez `Git Clone https://github.com/Pockito/Uniview.git` dans Git Bash et appuyez sur Entrer.

 * Télécharger le projet : 

 Sur la page d'accueil du projet Uniview, cliquez sur "Clone or Download", puis sur "Download ZIP"

<img src="https://github.com/Pockito/Uniview/raw/master/wiki/FAQ/clone_download_popup.jpg" width="265px" height=148px" />

---

### Utiliser Uniview

<h4><a name="erreurWebcamHttp">J'ai un message "unable to get access to your webcam"</a></h4>

Il semble que vous avez installé Uniview sur un serveur HTTP.
Pour fonctionner correctement, vous devez installer Uniview sur un serveur qui supporte le protocole HTTPS.

<h4><a name="erreurRecupDoc">J'obtiens un message "La session est suspendue ou terminée." en tant qu'invité.</a></h4>

Ce message d'erreur apparaît lorsque qu'Uniview ne parvient pas à récupérer le partage d'écran de l'animateur.
Trois cas sont possibles : 

* L'animateur n'a pas démarré le partage d'écran.
* L'animateur a terminé la session.
* L'animateur rencontre un problème de partage d’écran.

<h4><a name="erreurRecupDocAnim">J'obtiens un message "La session est suspendue ou terminée." en tant qu'animateur.</a></h4>

Ce message d'erreur apparaît lorsque qu'Uniview ne parvient pas à récupérer votre partage d'écran.
Deux cas sont possibles : 

* Vous n'avez pas installé l'extension Chrome d'Uniview.
* Vous n'avez pas démarré le partage d'écran.
* Vous rencontrez un problème sur votre réseau.

---

### Extension Chrome Uniview

<h4><a name="qualiteVideoNulle">La qualité de la vidéo est médiocre.</a></h4>

Si la qualité vidéo est médiocre, vous pouvez demander à l'animateur de l'améliorer. 

En tant qu'animateur, rendez-vous dans les paramètres de l'extension pour augmenter la résolution ainsi que la bande passante du flux vidéo.