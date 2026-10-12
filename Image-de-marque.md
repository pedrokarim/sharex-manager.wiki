# Image de marque

Le module **Image de marque** (`brand-kit`, `/m/brand-kit`) donne à toutes les vidéos et à toutes les captures la même direction artistique. Une image de marque est une fiche nommée : palette, polices, styles de texte, logos, mascotte, filigrane, carton de fin, ton, règles d’écriture et réglages de publication. On peut en tenir plusieurs, une par chaîne ou par projet, et en désigner une par défaut.

> Les captures de cette page montrent une marque inventée pour l’instance de test, « Altitude Claire ».

![Liste des images de marque](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/image-de-marque.webp)

## La liste

Recherche, vue en cartes ou en tableau, aperçu des formats au survol et palette de commandes (`Ctrl K`). Une marque se crée dans un tiroir latéral, à la main ou avec l’assistant ; une marque neuve s’ouvre déjà remplie d’une maquette.

## L’éditeur

L’éditeur a trois panneaux redimensionnables : les sections à gauche, les réglages au milieu, l’**aperçu des formats** à droite, qui montre de lui-même le format concerné par la section ouverte.

| Section | Ce qu’on y règle |
| --- | --- |
| Identité | Nom, accroche, langue, ton, règles « toujours » et « jamais » données à l’assistant |
| Couleurs | Palette par rôles (fond, encre, surface, accent…), réglée par paires avec leur contraste |
| Typographie | Polices du catalogue ou importées (TTF, OTF, WOFF2), choisies en les voyant ; un style par rôle de texte (titre, sous-titre, légende, étiquette, texte sur carte) |
| Logos | Logo, emblème et autres visuels, depuis l’ordinateur, la galerie ou un SVG |
| Mascotte | Feuille de modèle et poses du personnage |
| Vidéo | Filigrane (image, coin cliqué sur un cadre, taille, opacité, marge, apparition) et carton de fin (durée, appel à l’action), joué à sa durée réelle dans l’aperçu |
| Assistant IA | Notes de style et ton des scripts, collection d’images dédiée |
| Publication | Comptes liés, modèles des textes de publication, hashtags, tags et liens |

![Éditeur d’une image de marque, section Identité](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/image-de-marque-editeur.webp)

![Section Vidéo : filigrane et carton de fin](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/image-de-marque-video.webp)

## Aperçu des formats

Les formats d’une chaîne sont dessinés par le moteur de Clip Studio : **bannière YouTube** (avec sa zone sûre), **avatar**, **filigrane YouTube**, **en-tête X**, **carton de fin** en 9:16 et en 16:9, **couverture de short**. Chacun s’exporte en PNG (ou tous d’un coup) ou part dans la galerie. Avec une chaîne YouTube connectée, la bannière et le filigrane de la chaîne peuvent être envoyés depuis la marque.

## Publication

La section **Publication** prépare les textes de chaque export :

- les **comptes liés**, cochés d’avance quand on publie un clip de cette marque ;
- des **modèles** pour le titre, la description, le texte court (légende) et le premier commentaire, avec des variables : `{title}`, `{hook}`, `{summary}`, `{cta}`, `{hashtags}`, `{tags}`, `{links}`, `{credits}`, `{date}`, `{brand}`. Une variable vide emporte la ligne qu’elle laisserait vide ;
- des **modèles propres à chaque service** (YouTube, Facebook, Instagram, Threads), avec l’aperçu tel que le texte partira, et la **règle des hashtags** par service (dans la description, la légende, le premier commentaire…) ;
- des **hashtags** visibles, distincts des **tags** cachés (YouTube), et une liste de **liens**.

![Section Publication](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/image-de-marque-publication.webp)

## L’assistant de création

Une phrase et quelques images de référence suffisent : **Codex** rédige la fiche (palette, ton, règles, textes), **AI Image Gen** crée le logo, le fond de bannière et la mascotte dans une collection dédiée, et la pose de la mascotte est comparée à sa feuille de modèle avant d’entrer dans la marque. Le travail se suit étape par étape.

## Dans Clip Studio

Les modèles (quiz, classement, diaporama, libre, avant / après) et les recettes suivent l’image de marque choisie, à la création comme après coup depuis l’inspecteur : couleurs, polices, styles, filigrane et carton de fin. L’assistant écrit dans le ton de la marque et illustre dans son style. Voir **[Clip Studio](Clip-Studio)**.

## Filigrane des captures

Le module **Watermark** sait poser le logo d’une image de marque, à son coin, à sa taille et à son opacité :

- à la main, sur une image de la galerie : visionneuse, « Modules disponibles », **Watermark**, onglet « Image de marque » ;
- à chaque envoi : « Utiliser pour chaque envoi » (administrateur).

![Filigrane avec le logo d’une image de marque](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/filigrane-marque.webp)

## Export et import

Une marque s’exporte en archive ZIP (fiche, polices, images) et s’importe sur une autre instance.

## Données

`modules/brand-kit/data/` : une fiche `brand.json` par marque, avec ses polices, ses images et ses formats exportés.
