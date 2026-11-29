<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="BLGEA Pins"></p>

[English](README.md) · **Français** · [Español](README.es.md) · [Deutsch](README.de.md) · [Türkçe](README.tr.md)

# BLGEA Pins

Images de pins pour la boutique numérique BLGEA. Chaque image est un pin vertical de 1000x1500 réalisé par code à partir des propres images d'aperçu du produit. Pinterest les lit depuis ce dépôt via leurs URL brutes (raw).

Ce dépôt ne contient que des images. Il n'y a ni code, ni données personnelles, ni clés.

## Pourquoi ce projet

Pinterest a besoin d'une URL d'image publique pour chaque pin. La boutique BLGEA vend des produits numériques, et chaque produit demande des images promotionnelles verticales au bon format. Ce dépôt stocke ces pins et les sert par des URL brutes, sans hébergeur d'images séparé.

## Ce que ça fait

- Contient 96 images de pins dans le dossier `pins/`, toutes de 1000x1500 pixels (vertical 2:3).
- Utilise une paire par produit, nommée `NN-a-...` et `NN-b-...` : l'image `a` montre le titre du produit et son aperçu, l'image `b` une ligne d'avantage.
- Nomme chaque fichier d'après son produit ou son message, pour reconnaître le contenu au nom du fichier.
- Sert les fichiers par des URL brutes que Pinterest lit.

## À quoi ça sert

- Alimenter Pinterest avec des pins verticaux prêts à l'emploi pour chaque produit.
- Garder toutes les images promotionnelles de la boutique au même endroit.
- Vérifier quels produits ont déjà des pins grâce aux noms numérotés.
- Réutiliser les mêmes images pour d'autres formats verticaux.

## Pistes d'amélioration

- Ajouter un manifeste (CSV ou JSON) qui relie chaque pin à son produit, son tableau, son titre et sa description.
- Ajouter le script de génération, ou une note à son sujet, pour pouvoir refaire les pins ; les images sont décrites comme faites par code, mais le code n'est pas dans ce dépôt.
- La numérotation a des trous (par exemple 04, 06 et 07) ; une note pourrait dire s'ils sont inutilisés ou supprimés.
- Ajouter des fichiers de texte alternatif pour l'accessibilité et pour les descriptions Pinterest.
- Créer une variante par langue lorsque le produit est vendu en plusieurs langues.
- Compresser davantage les fichiers JPEG pour réduire la taille du dépôt.

## Aperçu

![Planche de neuf pins BLGEA](docs/images/contact-sheet.png)

*Neuf des 96 pins : un titre de produit en haut, un aperçu du produit et une ligne comme Instant download BLGEA en bas.*

