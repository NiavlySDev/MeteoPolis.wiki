Ce fichier python s'occupe uniquement de l'affichage…
Donc s'occupe de tout gérer via les méthodes que les boutons appellent.

# I/ Ce fichier utilise plusieurs librairies:
## A) Librairies dont les fichiers sont non accessibles
- La librairie Tkinter, une bibliothèque graphique. Vous avez un fichier documentation Tkinter (DocumentationTK) dans le dossier du projet.
- La librairie Image, permettant de charger les images que l'on utilise dans la fenêtre
- La librairie csv, permettant de charger et sauvegarder la carte que vous soumettez à la simulation
- La libraire Graphe, qui gère les calculs de la météo (code non accessible car en byte code)

## B) Librairies dont les fichiers sont accessibles
- La librairie MeteoPolis, contenant la classe Meteopolis, que vous avez dans le dossier du projet (MeteoPolis.py).
- La librairie Cases, contenant la classe Case, que vous avez dans le dossier du projet.

# II/ Les méthodes à part:
## A) parametre_modifiable() -> int
**Cette méthode stocke au début du fichier la taille des cases en pixels:**
- taille_cases = 48

## B) parametres_immuables() -> dict
**Cette méthode stocke l'ensemble des variables AUXQUELLES VOUS NE DEVEZ PAS TOUCHER!**
- Le lien vers l'image de la case NATURE
- Le lien vers l'image de la case ENERGIE
- Le lien vers l'image de la case EMPLOI
- Le lien vers l'image de la case DETRUIT
- Le lien vers l'image du LOGO de la fenêtre
- Les codes couleurs des cases pour l'affichage de leur santé
- Le title de la fenêtre
- La version du code
**PS:**
 - Si vous voulez nous cassez les noix et modifier les images: [[Comment changer les icônes?](https://github.com/NiavlySDev/MeteoPolis/wiki/2‐-Comment-Faire%3F#comment-changer-les-icônes)]

## C) Méthodes pour gérer la carte
### 1. lecture_fichier(nom_fichier : str) -> list
- Méthode de M.Lecamus, elle s'occupe de charger la carte

### 2. conversion_ligne(liste : str) -> list
- Converti le str mis en argument en liste et return cette dernière (pas du tout car la méthode de M.Lecamus est bugée)

### 3. ecriture_fichier(carte : list, nom_fichier : str) -> None
- Sauvegarde la carte en argument sous le nom du fichier passé en argument (ne rajoute pas l'extension .csv)

# III/ Classe
* <img width="354" alt="image" src="https://github.com/NiavlySDev/MeteoPolis/assets/78169329/cf36ca43-139c-486a-ab6d-a2b7236365a8">
* <img width="354" alt="image" src="https://github.com/NiavlySDev/MeteoPolis/assets/78169329/ae43b5f7-2813-4553-b7fc-7386796c84dd">
* <img width="355" alt="image" src="https://github.com/NiavlySDev/MeteoPolis/assets/78169329/60fbf2d9-0454-436a-9dc1-4ffb75476d24">