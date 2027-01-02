# Mes révisions : fiche de l'appli (pour Claude)

Écrite le 22/12/2026 à partir du code de la version 3.20.2, complétée pour la 3.22.0 (26/12/2026). Les numéros de ligne bougent : chercher le nom de la fonction.
Ce dossier est copié dans un dépôt GitHub public : aucune information personnelle ici.

## Fichiers
- `index.html` (2 Mo) : toute l'appli. CSS lignes 16-910, pdf.js en texte (lignes 941 et 963, énormes : ne jamais les afficher), code JS de 964 à la fin, dans une seule fonction. `state` n'est donc pas accessible depuis la console.
- `sw.js` : mise à jour, réseau d'abord. `VERSION` doit être égal à `APP_VERSION` dans `index.html`.
- `firebase-config.js`, `firestore.rules`, `manifest.webmanifest`, `icons/`, `GUIDE-INSTALLATION.md`.
- Pour lire le code : `sed -n A,Bp index.html | cut -c1-500` (certaines lignes sont très longues).

## Règles pour modifier
1. Faire une copie de sauvegarde hors de ce dossier, changer le code, monter ensemble `APP_VERSION`, la balise `app-version` (ligne 6) et `VERSION`.
2. Vérifier la syntaxe, puis chercher les fonctions en double : tout est dans la même portée, donc la dernière définition gagne sans aucune erreur.
3. Mise en ligne = envoyer les fichiers sur GitHub (connexion faite par la personne). Les données ne sont jamais dans le dépôt.
4. Un bouton = `data-act="..."` dans le HTML et un `case` dans le grand `switch` de la section « Événements ».
5. `window.print()` doit partir directement d'un clic, sinon le Mac le bloque.

## Données
Élément : `{id, type, title, course (= dossier), chap (= chapitre), createdAt, payload, meta}`, plus `progress`, `stats`, `wrong`, `checked`, `imp`.

| type | contenu | limites à l'import |
|---|---|---|
| quiz | `questions` : question, options, answer (à partir de 0), explanation, star, image | 120 questions, 2 à 6 options, explication 700 caractères |
| flashcards | `cards` : front, back, note, group, star, image | 300 cartes |
| schema | `image`, `labels` : label, x, y (0 à 1), note, color, more, poly, y2 (zone) | 60 légendes, note 300 caractères |
| mindmap | `root` | 500 nœuds |
| synthese | `sections` | 40 sections |
| anim | `html` (page complète), `order`, `explain` | 300 000 caractères, explications 3000 |
| notes | `pages` (images), `ink`, `imgs`, `recs`, `imp`, `tpl` | 300 pages |

- **Piège :** la bibliothèque n'affiche pas le type `synthese`. Ce que l'appli appelle « Synthèse » à l'écran est du type `notes` (pages en image, venant d'un PDF). `kind:'cours'` le range dans « Prendre des notes ».
- **Import :** `"chap":"Ostéologie"` range dans le chapitre. Un élément du même type et du même nom est ignoré, même dans un autre dossier : pour remplacer, supprimer l'ancien d'abord (sa progression est perdue).
- Images et écriture : dans IndexedDB `revisions-img` ; l'élément ne garde que l'identifiant. Enregistrer par `updateItem(id, fn)`, `addNewItem`, `removeItem`.
- Compte : Firebase, `users/{uid}/data`, `images`, `meta/exams`. Les gros fichiers sont coupés en morceaux.
- La recherche de « Mes révisions » ne lit pas le contenu des pages d'une synthèse (seulement titre et dossier).

## Comment l'appli fait réviser
- **Cartes et structures de schéma :** niveaux 0 à 4, retour après 0, 1, 3, 7, 21 jours. Acquis à partir du niveau 3. Une erreur remet à 0.
- **Structures « à revoir » :** seulement celles déjà travaillées. Pour les cartes, les nouvelles comptent aussi.
- **Carnet d'erreurs (quiz) :** une question ratée sort après 3 bonnes réponses à des jours différents (retour après 1 puis 3 jours).
- **Score d'un quiz :** enregistré seulement si le quiz est fait en entier ; chaque réponse est gardée tout de suite pour le carnet.
- **Schéma :** écrire, choix multiples, oral (on se juge soi-même) ou vocal. Une petite faute de frappe est acceptée selon la longueur du mot ; les réponses séparées par « / » ou « ou » sont acceptées. À 100 %, le schéma suivant est proposé.
- **Mode vocal des schémas** (3.22.0) : fonctions `schVoice...`, reconnaissance vocale du navigateur (`fr-FR`), micro lancé par un clic à chaque question. Accepte une des 5 propositions entendues ; un autre nom du même schéma, dit exactement, reste faux. « J'avais bon » = `sch-right`. Testé avec un faux micro seulement : à vérifier sur l'iPad.
- **Examen blanc :** quiz, schémas et cartes mélangés, chronomètre, correction à la fin.
- **Examens :** nom, date, un dossier ; calcule un objectif par jour.

## iPhone (3.22.1)
- `IS_PHONE` : pas de téléchargement automatique de toutes les images (près de 2 Go, Safari coupait l'appli). Les images se chargent à l'ouverture de la fiche, 3 à la fois. « Préparer le hors ligne » ne prend que les schémas, quiz et cartes, pas les pages de notes.

## Défis de vecteurs (3.23.0)
- Bouton dans les outils de la bibliothèque (`vec-open`), vue `vec`. Tout le code est dans `vecStart(root)` : noms très courts, ne pas les sortir de cette fonction. Éléments repérés par `data-v`, pas par `id`. Aucun score enregistré.

## Cases quantiques (3.24.0)
- Bouton dans les outils (`cas-open`), vue `cases`, tout dans `casStart(root)`. Calculs repris du tableau périodique (`ptConfig`, `ptShort`, `ptLast`). Z de 1 à 38 sans 24 ni 29 ; ions des groupes principaux seulement. Aucun score enregistré.
- 3.25.0 : mode « Par étapes » (par défaut), même élément pour 4 étapes : configuration, cases (la personne ajoute elle-même les sous-couches), formes s/p/d, 4 nombres (`STEPS`, `nextStep`, `q.step`).
- Mode « Cases » = toutes les sous-couches depuis 1s, comme dans le cours ; forme abrégée [He] en option. Le même élément est gardé en passant entre Configuration, Cases et 4 nombres.

## Animations (3.26.0)
- Carte « Animations » à l'accueil et bouton dans les outils (`anims-open`) ; vues `anims` (liste par cours puis chapitre) et `anim` (lecture).
- Import habituel : `{"type":"anim","title":"…","course":"Physique","chap":"…","order":1,"html":"<!DOCTYPE html>…"}`, seul ou dans une liste `[…]`. `order` = place dans le chapitre.
- La page doit être autonome : style et code à l'intérieur, aucune adresse internet (bloquée), pas de `localStorage` ni d'accès à l'appli (cadre isolé, `animDoc`). Fond clair, pas de hauteur en `vh`.
- La hauteur s'adapte seule. Un dessin SVG trop réduit sur téléphone passe en largeur 704 px avec défilement de côté.
- `explain` (3.27.0) : texte affiché sous l'animation, à mettre à chaque fois. Une ligne = un paragraphe, `## ` = petit titre, `- ` = puce, `**gras**`, pas de HTML.
- Pour corriger : réimporter le même titre met à jour la page et les explications, sans doublon (animations seulement).

## Tableau périodique dans un quiz (3.28.0)
- Bouton au-dessus de la question (`quiz-pt`, `quizPtOpen`) si le dossier de la question contient « Chimie » (`quizIsChem`), aussi en examen blanc. Fenêtre dans `#modalRoot` : la question n'est pas redessinée. Escalier métaux / non-métaux voulu (`QPT_STAIR`, tracé de la dia 71 de chimie). Ne jamais y montrer valence, ion, configuration ni électronégativité. Clavier du quiz bloqué tant qu'elle est ouverte.

## Impression (3.27.1)
- Pages d'une synthèse : 245 mm de haut au maximum (160 en paysage), pour ne jamais déborder sur une 2e feuille. Fond blanc et encre foncée forcés pour toute impression, même en thème sombre.

## Schémas : placement des flèches
- Point = bout de la flèche. Le poser sur la structure, jamais sur l'ancien emplacement du nom.
- Image normale : noms à gauche si x < 0,5, sinon à droite, puis l'appli échange pour éviter les croisements. Image très large (rapport 1,5 ou plus, sans zone) : noms au-dessus et en dessous.
- Fenêtre étroite (moins de 560 px) : numéros au lieu de flèches.
- **Noir et blanc** (3.21.0) : `schBwToggle` ajoute la classe `sch-bw` à `body` (filtre CSS sur l'image seule, flèches en couleur). Gardé par appareil dans `revisions:schbw`.
- Toujours regarder le résultat dans l'appli avant de dire que c'est bon.

## Notes manuscrites (`ink...`)
- Page de 1000 unités de large ; coordonnées des traits multipliées par 10. Enregistrement automatique après 2,5 s sans écrire.
- Chaque enregistrement crée un nouveau fichier d'écriture ; l'ancien va dans l'historique. Ne jamais écrire une page vide par-dessus une écriture non chargée.
- Partie la plus fragile (Apple Pencil sur iPad) : ne pas y toucher sans demande, et le test final se fait sur l'iPad.

## Défauts connus, pas corrigés
- `setTab` existe deux fois : sans effet visible, car l'onglet « Générer ici » n'est jamais affiché.
- Durées : `fmtDur` prend des millisecondes (« 5 min 00 s »), `fmtChrono` des secondes (« 5:00 »). Ne pas leur redonner le même nom.

## Parties seulement survolées
Gestes et dessin de l'éditeur, mindmap, décodeur de termes, tableau périodique, lecture audio, fond d'écran, impression des schémas : les relire avant de les modifier.
