# Comment faire un pull request dans VSC?
Pour commencer vous devez vous familiarisez avec tous les  [mots clés git et github](https://www.facebook.com/permalink.php?story_fbid=1407440879642374&id=100011294258548) que j'ai mentionné sur facebook.
Ceci étant dit, supposons qu'on a comme activité de créer une nouvelle fonctionalité pour le login des utilisateurs du site web admin de la traçabilité, nous voulons donc ajouté une page php au projet dans le dossier phpAdmin appellé "_**loginFunction.php**_" qui contient cette fonctionnalité, chacun de vous doit faire comme si cette activité a été assignée à lui, donc la première chose est de créer une branch git (git branch), que je vais appellé "loginfunctionJeanPierre" (_je mets ****Jean Pierre ****parceque c'est moi qui le fait vous pouvez appeller cette nouvelle branche comme vous voulez mais ça doit decrire la fonctionalité que vous voulez faire_), on procède comme suit:
1. On lance VSC et on ouvre le repertoire ou se trouve notre projet (ce lui fait [sur facebook](https://www.facebook.com/permalink.php?story_fbid=1406927656360363&id=100011294258548) dans la première partie)
![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/Pullrequest/PullRequest1.png?raw=true)

2. verifier que vous vous trouvez effectivement dans le repertoire cloner auparavant, celui du projet ou il doit dejà exister un sous repertoir "**.git**"

![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/Pullrequest/PullRequest2.png?raw=true)

3.Chaque fois que vous ouvrez un projet present sur github, prenez la peine de le re-aligner avec votre copie locale en faisant un pull comme en image,

![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/Pullrequest/PullRequest3_bis.png?raw=true)

4.Créer actuellement une nouvelle branche avec la fonctionalité que vous voulez faire comme j'ai décrit dans mon texte en haut, le mien c'est comme en image:

![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/Pullrequest/PullRequest4.png?raw=true)

5. Après la création de cette fonctionalité, votre VSC aura une nouvelle branche que vous pouvez voir en bas comme sur l'image suivante:

![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/Pullrequest/PullRequest5.png)

5. Nous allons alors ajouter notre fichier php, pour cela, rentré dans le menu des fichiers de VSC et créer le nouveau fichier dans votre branche dans le repertoire "**phpAdmin**", donnez un autre nom à votre fichier si vous voulez, l'importance ici est la comprehension

![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/Pullrequest/PullRequest6.png?raw=true)

6. Mon fichier s'appelle LoginFunction.php et j'ai un peu ecrit du code php dedans juste pour demonstration comme en image

![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/Pullrequest/PullRequest7.png?raw=true)

7.Maintenant sauveguardez la page (et je crois que vous savez au moins comment sauver une page dans VSC comme dans n'importe quel editeur de code ou de texte), ensuite on doit faire un commit, c'est à notifier à github d'écrire ou nous sommes dans son historique, faite comme en image, cela doit vous etre dejà famillier

![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/Pullrequest/PullRequest8.png?raw=true)

7. Toujours à travers les trois point, dans le menu de github de VSC, faite un click sur push et accepter tout car nous voulons mettre tout cela sur le serveur github comme en image

![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/Pullrequest/PullRequest9.png?raw=true)

8.Nous allons proceder au fameux "**Pull Request**", pour cela faite comme en image pour creer un pull request à partir de VSC (on peut aussi créer un pull request à partir de github directement mais ici on le fait à travers VSC)

![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/Pullrequest/PullRequest10.png?raw=true)

9. La page de la creation du pull request est divisé en 3 grande partie : dans le 1 on dit dans quelle branche on provient, dans le 2 on dit la branche ou on desire faire le pull request  (dans ce cas c'est le main ou le master et c'est moi qui gère cette branche vous vous ne devez rien faire dans cette branche), puis on peut mettre une belle description de tout ce qu'on a fait ou ajouter dans cette branche , bref une belle description de la fonctionalité, ceci va aider qui gere la branche master à savoir ce que vous avez fait et ainsi mieux melanger le code.

![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/Pullrequest/PullRequest11.png?raw=true)

10. Créer ensuite la pull request

![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/Pullrequest/PullRequest12.png?raw=true)

11. Eh voilà vous avez fait votre premier pull request, dans la page successive vous n'avez plus rien à faire, c'est moi en tant que responsable de la branche main ou master qui devar faire le melange, en cas de revision de code et je juge par exemple que vous devez retoucher votre code, je le fereai toujours dans ce pull request et vous aurez des notifications de github ansi vous pouvez remodifier votre code et faire un autre pull request de la meme manière jusqu'à je valide, donc dans l'image suivante vous n'avez rien a faire c'est moi qui veillera au merge.

![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/Pullrequest/PullRequest13.png?raw=true)

12. si vous partez sur [le lien du proje github](https://github.com/Defcoq/ITInnovDesignWineProject/tree/main/PhpAdmin)
et vous allez sur la branche main, puis dans le repertoire phpAdmin, vous verrez que notre fichier qu'on a crée n''existe pas encore

![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/Pullrequest/PullRequest14.png?raw=true)

13. Cependant, dans la nouvelle branche, ce fichier est bel et bien present comme en image (j'esperes que vous avez devinez comment passer d'une branche à l'autre dans github, tout est dans le menu du point 12 là)

![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/Pullrequest/PullRequest15.png?raw=true)

C'est seulement après que j'ai fait le merge sur la branche master/main que votre travail sera effectivement visible pour tous.
Amusez vous a creer beaucoup de fichiers et faite les pull request pour vous entrainer
Bon coding