---
title: "Créer un site statique avec Quarto"
subtitle : "Datalab MSHB Rennes"
date: 2026-06-09
author: "Oanez Helary & Damien Belvèze & Kilian Heutte"
---

Les sites statiques (par exemple celui de *[L'Attestation](https://l-attestation.github.io/)*) sont des sites web plus rapides à charger et robustes que les sites web dynamiques (par exemple celui de la [MSHB](https://www.mshb.fr/)). Les sites dynamiques sont appropriés pour du contenu changeant selon la personne le visitant (sites institutionnels ou sites commerciaux par exemple). Le contenu des sites statiques est le même pour toutes les personnes visitant le site, ils consomment moins d'énergie et sont plus simples à maintenir sur le long terme.


<img src="https://images.melonland.net/?url=https%3A%2F%2Fi.imgur.com%2F5eK7G3U.gif&w=1200&fit=inside&we&q=85&il&n=-1&default=1&notrack=1" alt="Alt Text" width="300" height="200">

# Prérequis

Afin de suivre l'atelier, il faudrait effectuer dès maintenant quelques démarches :
1. Demander l'accès à Gitlab via Huma-Num : 
    - Se **créer un [HumanID](https://humanid.huma-num.fr/)**. La création de l'HumanID est automatique et immédiate. 
    - **Demander l'accès à Gitlab** : Une fois connecté·e avec votre HumanID, cliquez sur "Demander l'accès" sous Gitlab et remplissez le petit formulaire. L'accès au service n'est pas automatique. En cas de problème, vous pouvez utiliser une autre forge pour l'atelier. Par exemple [Framagit](https://framagit.org).
2. **Installer R** (nécessaire pour RStudio) :
    - Depuis le magasin logiciels de Rennes 2 ou de l'université de Rennes
    - Sous Windows : Télécharger R-4.6.0 en [cliquant ici](https://cran.r-project.org/bin/windows/base/R-4.6.0-win.exe) (téléchargement immédiat), puis suivre les instructions du programme d’installation
    - Sous Mac :
        Télécharger R-4.6.0 (pour Intel MACS) en [cliquant ici](https://cran.r-project.org/bin/macosx/big-sur-x86_64/base/R-4.6.0-x86_64.pkg) (téléchargement immédiat), puis suivre les instructions du programme d’installation
        ou Télécharger R-4.6.0 (pour M1 MACS) en [cliquant ici](https://cran.r-project.org/bin/macosx/sonoma-arm64/base/R-4.6.0-arm64.pkg) (téléchargement immédiat), puis suivre les instructions du programme d’installation
3. **[Installer RStudio depuis internet](https://posit.co/download/rstudio-desktop) ou depuis le magasin logiciels de votre université** : RStudio est un environnement de développement, principalement utilisé comme interface pour travailler en R. Dans le cadre de l'atelier, nous allons l'utiliser comme interface pour créer les pages du site et mettre en ligne les modifications apportées facilement. Quarto (le système de publication que nous allons utiliser pour faire le site) est déjà intégré à RStudio. 
4. **[Installer git depuis internet](https://git-scm.com/install/) ou depuis le magasin logiciels de votre université** : git est un système de contrôle de versions, il permet de gérer les modifications multiples appliquées à un fichier. C'est ce que nous allons utiliser pour faire le lien entre les modifications apportées au site sur votre ordinateur et celles qui seront appliquées sur le site en ligne. C'est également ce qui permettra une alimentation collaborative du site.


## Objectifs de la formation

- Comprendre les sites statiques
- Créer un site statique localement avec Quarto
- Héberger ce site sur une forge telle que Gitlab ou Framagit
- Naviguer dans la documentation de création de site
- Personnaliser le site et ajouter du contenu

## Accès aux ressources

Accéder au support de présentation ==[CLIQUER ICI](presentation/presentation.html)==


### Contenu du répertoire


```bash
├───📁.quarto              # ❌Cache du projet 
│   └───📁project-cache
├───📁posts                # ✅ Dossier contenant les differents posts
│   ├───📁post-with-code   # ✅ Contenu d'un posts
│   └───📁welcome          # ✅ Contenu d'un posts
├───📁presentation         # ❌ Fichier contenant le support de présentation de l'atelier 
│   ├───📁css
│   └───📁images
├───📁_site                # ❌ Render des fichiers placé automatiquement ici (❌ Ne rien éditer directement dedans)
├───_quarto.yml            # ✅ Fichier de configuration
├───styles.css             # ✅ Personnalisation du site 
├───index.qmd              # ✅ Page d'accueil du site
└───about.qmd              # ✅ Page supplémentaire

```


Les fichiers servant de support à cette formation sont accessibles [sur l'instance Gitlab d'Huma-Num](https://gitlab.huma-num.fr/ardoise/atelier-site-statique). 


Pour obtenir les fichiers :

- Cloner le dépôt avec Git
- Ou télécharger le dossier en ZIP et l'extraire

---

## À propos de la formation

Cet atelier est organisé dans le cadre des [datalabs MSHB](https://www.mshb.fr/ressources/datalabs) et est destiné au personnel (y compris les doctorants et doctorantes qui ne sont pas sous contrat) de la recherche en ALL-SHS relevant de l’une des unités de recherche fédérées par la MSHB. Les ateliers des datalabs MSHB ont pour objectif de l'initier aux bonnes pratiques de gestion des données de recherche.

Cet atelier, [comme les autres proposés par ARDoISE sont disponibles en ligne.](https://gitlab.huma-num.fr/ardoise)


Voici trois exemples de sites réalisés avec Quarto : 
* [Données et protocoles dans les Humanités Numériques (UMR 8504)](https://site-fef6fe.gitpages.huma-num.fr/)
* [Méthodes d'Analyse des Données (Groupe de travail MAD)](https://sroux.gitpages.huma-num.fr/mad/)
* [Cimarrón (blog de Damien Belvèze)](https://site.dbelveze.fr/)

L’atelier s’adresse aux débutants et aucune compétence en programmation n’est requise pour cet atelier. Notez toutefois qu'il ne s'agit pas d'une solution "clé en main" de création de site web : nous utiliserons une interface en ligne de commande à certains moment et rédigerons des documents en Markdown et en YAML.


---

## Reproduire la leçon

- Récupérez l'archive complète du cours depuis le dépôt.

- Le fichier `presentation.qmd` peut être lu et modifié avec [Quarto](https://quarto.org/).


#### Configuration de l'environnement R

Pour reconstituer l'environnement de travail tel qu'il était lors de la création du cours :

```r
install.packages("renv")
```

initier Renv (`renv::init()`) dans le répertoire de fichiers et charger les dépendances dans leur version indiquées dans le lockfile (`renv.lock`)

```r 
renv::init()
renv::restore()
```

---

## Contribution

Nous encourageons les contributions pour améliorer ce cours !  Consultez le fichier [CONTRIBUTING.md](https://gitlab.huma-num.fr/ardoise/r-et-rmarkdown/-/blob/main/CONTRIBUTING.md) pour des directives plus spécifiques.

# FAQ

Comment mettre un nouveau lien vers un réseau social dans la bar de navigation ? 

https://icons.getbootstrap.com/
___

Le contenu de ce cours est placé sous [Licence MIT](https://gitlab.huma-num.fr/ardoise/atelier-site-statique/-/blob/main/LICENSE?ref_type=heads) 














