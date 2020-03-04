# Dancing Cube Django

## Contexte

Dancing Cube est un jeu vidéo musical, de rythme et de réflexe, original se jouant jusqu’à 4 joueurs et développé avec le moteur de jeu Unity. Les joueurs se retrouvent enfermés dans un cube qui se déforme au rythme de la musique. Le jeu permet aux joueurs de visualiser et de ressentir la musique, tout en essayant de survivre aux changements que celle-ci apporte au cube. Un éditeur et un générateur automatique sont fournis aux joueurs pour qu’ils puissent créer leurs niveaux et les partager.

Le projet possède un site web temporaire pour la recherche de participants, vidéos de présentations et autres informations utiles : https://dancingcube.wordpress.com/

## Projet django

L’idée de ce projet est de créer le site web pour Dancing Cube. Le site aura 2 axes principaux:
* le premier axe permettra aux utilisateurs de comprendre le projet à l’aide notamment de la page d’accueil (vidéo d’explications, trailer, redirection sur les plateformes d’achats, etc…).
* Le second axe permettra aux utilisateurs connectés de télécharger et de publier du contenu sur le site. Le contenu correspond à un ensemble de fichiers (.txt, .ogg, .mp3, .wav, .png, .jpg, etc…) organisés dans divers dossiers. Les utilisateurs connectés ou non auront donc la possibilité de publier leurs niveaux créés dans le jeu. Les utilisateurs connectés pourront noter les niveaux en indiquant s’ils étaient bien ou non (avec un système de pouce vers le haut / positif ou un pouce vers le bas / négatif).

## Objectifs principaux (MVP en gras)

* **Structure principale du site django**
* **Comptes utilisateurs standard et admin (login, logout, register) -> email, nom d’utilisateur, mot de passe**
* **Publication des niveaux  (page de publication d’un niveau -> accessible aux users co)**
  * **Un niveau publié est un dossier contenant : un fichier audio (format .ogg, .mp3, .wav uniquement), une image (format .png, .jpg uniquement), plusieurs dossiers contenants chacun un fichier (format .dcl uniquement).**
* **Modification et suppression des niveaux personnels publiés (admin tous)**
* **Téléchargement de niveaux (user co ou non)**
* **Système de notes des niveaux (user co)**
* Recherche des niveaux par catégorie (pourcent pouce vers le haut, les plus récents, nombre de téléchargements. Exemple : https://beatsaver.com/browse/rating)
* Recherche de niveaux par texte (titre du niveau, nom de l’auteur, autre à voir)
* Prise en main de l’hébergeur (fourni en cours de projet) et tentative de publication du site

## Objectifs secondaires

* Signalemnt d'un niveau à l’aide d’un formulaire. Catégories du signalement : [droits d’auteurs, offensant, autre] et explication du signalement) les admins reçoivent une notification et peuvent ensuite modifier ou supprimer le contenu
* Le site est fonctionnel et disponible en ligne sur un hébergeur fourni par nos soins et non celui de l’école (fourni en cours de projet)
* API : Téléchargement du contenu directement depuis le jeu (application Unity de tests utilisant faisant des requêtes au serveur et permettant de prouver son fonctionnement)
* Page d’accueil du site réalisé avec les informations de bases mises en page et quelques vidéos (les informations à y inscrire seront fournies en cours de projet si ce point est entamé par les élèves), inspirations / exemples :
  * https://beatsaber.com/ 
  * http://www.justshapesandbeats.com/
  * https://invisiballs.com/ 
* L’utilisateur peut changer la langue du site avec un système centralisé dans un fichier texte facilement modifiable (le site n’est pas encore traduit, le site est en anglais de base, mais le système de traduction est en place)
* Traduction du site site en français, anglais et allemand
* Catégorie « hot » qui permet de lister les niveaux récents qui fonctionnent bien en ce moment

## Notes des mandants: Important

* _Le code doit être propre et compréhensible, ce projet est destiné à être poursuivi, ce point est particulièrement important à respecter. Les conventions et la manière de coder du cours sont adaptées et doivent être respectées._
* _Le projet doit être pensé dès le départ pour être évolutif et adaptatif dans le temps. L’ajout d’un onglet, d’une page ou d’une fonctionnalité doit être une étape simple._
* _Le code doit être correctement commenté._
* _Le site internet doit être en anglais._