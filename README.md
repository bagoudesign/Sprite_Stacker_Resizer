# 🎮 Sprite Stacker & Resizer

Un petit outil web pour préparer des sprites de jeu vidéo : assembler des frames en **spritesheet**, **tester l'animation** et **redimensionner** des images par lot.

Tout se passe **dans le navigateur** : aucune image n'est envoyée sur un serveur, rien n'est installé.

👉 **Utiliser l'outil en ligne :** https://bagoudesign.github.io/sprite-stacker-resizer/

---

## Ce que fait la page

L'outil a deux modes, accessibles par les boutons en haut de la page.

### 🧩 Mode Spritesheet

Assemble plusieurs images (les frames d'une animation) en une seule image PNG.

- **Import** : glisser-déposer les images ou cliquer pour parcourir (PNG, JPG, WebP, BMP selon le navigateur).
- **Ordre des frames** : glisser les vignettes pour les réordonner, ou utiliser les flèches ← →. Le bouton × retire une image.
- **Disposition** : horizontale (→), verticale (↓) ou en grille (▦) avec un nombre de colonnes au choix.
- **Taille des frames**, trois modes :
  - *Auto* : chaque case prend la taille de la plus grande image importée ;
  - *Par frame* : tu fixes la largeur et la hauteur d'une case en pixels ;
  - *Taille totale* : tu fixes la taille de la spritesheet entière (elle doit se diviser exactement par le nombre de colonnes et de lignes).
- **Prévisualisation animée** : joue les frames en boucle à la vitesse choisie (1 à 60 images par seconde), avec un compteur de frame.
- **Aperçu de l'assemblage** avant de générer.
- **Génération et téléchargement** : la spritesheet s'affiche avec ses dimensions (taille totale, colonnes × lignes, taille d'une frame). Tu choisis son nom, puis tu la télécharges en PNG.

### 📐 Mode Redimensionner

Redimensionne toutes les images importées à une même taille (largeur × hauteur en pixels).

- Chaque image redimensionnée s'affiche avec sa taille d'origine et sa nouvelle taille.
- Téléchargement image par image, ou toutes d'un coup (fichiers nommés `nom_resized.png`).

### Réglages communs aux deux modes

- **Adaptation de l'image** dans sa case :
  - *Étirer* : remplit la case quitte à déformer l'image ;
  - *Proportions + transparence* : garde les proportions, l'espace vide reste transparent ;
  - *Recadrer pour remplir* : garde les proportions et coupe ce qui dépasse.
- **Interpolation** :
  - *Pixels nets (nearest)* : idéal pour le pixel art, aucun flou ;
  - *Lissage (bilinear)* : adoucit les images plus détaillées.

## Limites de sécurité

Pour éviter de bloquer le navigateur :

- 500 images maximum par session ;
- 16 384 px maximum par côté ;
- 67 108 864 pixels maximum au total pour une image générée.

## Utilisation hors ligne

Le site tient dans un seul fichier, `index.html`. Tu peux le télécharger et l'ouvrir directement dans ton navigateur, sans connexion internet.
