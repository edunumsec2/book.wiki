# Introduction

Si vous souhaitez mettre en ligne votre propre version des ressource, nous vous proposons d'utiliser la solution offerte par [GitHub Pages](https://pages.github.com/). Dans les grandes lignes GitHub Pages est une solution offerte par la plateforme éponyme pour mettre en ligne le contenu d'un dépôt sous la forme d'un site web (attention : le dépôt doit être ["public"](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/setting-repository-visibility)). 

## Marche à suivre 

1. Forker les ressources
2. Ajouter un fichier .nojekyll
3. Utiliser les paramètres adéquats dans la commande `sphinx-build` 
4. Configurer GitHub Pages
5. Se rendre sur la page https://\<username\>.github.io/\<reponame\>/

### 1. Forker les ressources

Si vous souhaitez mettre en ligne votre version des ressources, par exemple pour la partager avec vos élèves, il convient d'abord de [forker notre dépôt (https://github.com/edunumsec2/book/wiki/Fork). Pour rappel, un fork est une copie d'un dépôt qui reste liée au dépôt d'origine ; cela signifie vous pouvez encore suivre les nouvelles mises à jour dans le dépôt d'origine et mettre à jour votre nouveau dépôt. Malgré cette liaison, le nouveau dépôt reste totalement indépendant quant à la réorganisation ou transformation des fichiers qu'il contient (si tant est que la license le permette). 

À partir du moment où vous avez créé un fork de nos ressources, libre à vous d'en faire ce que vous voulez. 

### 2. Ajouter un fichier .nojekyll 

[Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll) est le générateur de sites statiques par défaut de GitHub Pages. Ce qui signifie que si vous suivez leur [marche à suivre](https://jekyllrb.com/docs/), vous pouvez très facilement construire un site web à partir de sources markdown etc., à partir de votre dépôt GitHub. 

Néanmoins, nous utilisons dans le cadre de ce projet un autre outil de génération de sites statiques, plus puissant, qui est [Sphinx](https://www.sphinx-doc.org/en/master/). La raison principale est la liberté d'action offerte par Sphinx pour la création d'extensions. 

Pour utiliser Sphinx avec GitHub Pages, il est nécessaire de créer un dossier .nojekyll à l'endroit où seront déposées les pages au format .html résultant du build. Ce dossier informe GitHub Pages que la génération de site passera par une autre pipeline que celle offerte par Jekyll. 

<img width="1280" alt="nojekyll_1" src="https://user-images.githubusercontent.com/67040832/166646182-43956d56-b146-4f1d-8c72-44f3116a4538.png">

<img width="1280" alt="nojekyll_2" src="https://user-images.githubusercontent.com/67040832/166646199-b30a0074-a2b5-4013-a74f-0bb87265c108.png">

<img width="1280" alt="nojekyll_3" src="https://user-images.githubusercontent.com/67040832/166646218-e9bc73ca-5bd1-447d-93e1-5b4f950709e3.png">

### 3. Utiliser les paramètres adéquats dans la commande `sphinx-build` 

La dernière étape, consiste à "transformer" vos sources markdown en pages html via la commande `sphinx-build`. Auparavant, il convient de construire correctement le fichier de configuration [conf.py](https://www.sphinx-doc.org/en/master/usage/configuration.html), tel que décrit dans la documentation d'utilisation de Sphinx. 

L'intérêt de notre dépôt d'origine est que les paramètres y sont pré-établis pour vous simplifier la vie. La seule chose à laquelle vous devrez être attentifs dans le déploiement de votre site via GitHub Pages est que **le dossier dans lequel se trouve l'output du build comprenne un dossier .nokekyll**. Cela correspond au paramètre <outputdir> dans la commande suivante `sphinx-build [options] <sourcedir> <outputdir> [filenames …]`. 

Par exemple, imaginons que vous ayez créé un dossier appelé "docs" à la racine de votre dépôt. Dans ce dossier "docs", il y aura un dossier .nojekyll qui cohabitera avec tous les fichiers .html résultant de l'output de la fonction `sphinx-build`. Parallèlement à ça, les sources .md à builder se trouvent dans un dossier appelé "src" à la racine du dépôt. 

<img width="942" alt="Screenshot 2022-05-04 at 10 41 49" src="https://user-images.githubusercontent.com/67040832/166648660-76a7b753-bbe1-425e-a76e-c3ee05b587ba.png">

Le paramétrage de votre commande `sphinx-build` sera le suivant `sphinx-build src docs`, où "src" correspond aux dossier dans lequel sont contenues les sources .md et "docs" correspond à l'endroit où sont stockés les fichiers résultants du build. 

### 4. Configurer GitHub Pages

La dernière étape consiste à configurer GitHub Pages dans votre dépôt. 

Pour cela, vous vous rendez dans les "Settings" de votre dépôt. 

<img width="1280" alt="Screenshot 2022-05-04 at 10 42 29" src="https://user-images.githubusercontent.com/67040832/166648811-ecaf38e7-e20a-47ee-8512-63c18d273d95.png">

Puis dans "Pages"

<img width="1280" alt="Screenshot 2022-05-04 at 10 43 16" src="https://user-images.githubusercontent.com/67040832/166648918-2d64df39-1324-4291-adbc-3ddc1a2dfe9b.png">

Et ici, vous vous assurez que la "source" pour GitHub Pages corresponde bien au dossier dans lequel sont contenus l'output du build en .html et le dossier .nojekyll. 

<img width="1275" alt="Screenshot 2022-05-04 at 10 43 55" src="https://user-images.githubusercontent.com/67040832/166648964-8c6e8216-673e-45bd-aecc-a271e66dbf74.png">

<img width="1280" alt="Screenshot 2022-05-04 at 10 45 10" src="https://user-images.githubusercontent.com/67040832/166649217-b7ef46e1-30f0-4b97-9c9a-a1ca1a9f5948.png">

⚠️ Faites attention au choix des branches dans tout ce processus. En effet, GitHub Pages est sensible à la branche sélectionnée dans tout le processus décrit plus haut. Si vous avez créé votre dossier "docs" sur le master, mais que vous avez lancé la commande `sphinx-build` sans faire exprès depuis une autre branche, le tutoriel décrit ici ne fonctionnera pas. Quand on travaille avec GitHub sur la plateforme en ligne, il arrive souvent qu'en rafraîchissant la page, la branche sélectionnée se remette par défaut sur le "master" (ou "main"). 

### 5. Se rendre sur la page https://\<username\>.github.io/\<reponame\>/

Si vous avez effectué correctement la marche à suivre, après quelques minutes, le résultat sera visible à l'adresse https://\<username\>.github.io/\<reponame\>/ où <username> et <reponame> correspondent à votre nom d'utilisateur GitHub et <reponame> le nom de votre dépôt. Comme on pouvait s'y attendre. 
  