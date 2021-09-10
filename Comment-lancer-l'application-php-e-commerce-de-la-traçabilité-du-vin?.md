Le projet de traçabilité de vin est fait de plusiuers applications qui vivront chacun de manière independante, dans ce post, je vais faire voire pas à pas comment proceder pour lancer le site e-commerce du projet qui sera utilisé par les clients de l'entreprise viticole pour acheter les vins produits par elle, bref c'est un site e-commerce classique et ce que vous avez actuellement dans le projet n'est qu'un template qu'on va utilisé comme point de depart, pour cela il faurdrait que vous ayez dejà lu tous les précedent article [ici](https://www.facebook.com/permalink.php?story_fbid=1408772486175880&id=100011294258548) .
Donc je supposes que vous etes à mesure de pouvoir travailler avec git et github, donc vous pouvez cloner un repertoire(repository) github, vous pouvez faire un ou de pull, vous pouvez faire un push, créer une branche, faire un pull request etc.. tout cela est expliqué dans le lien plus haut.
Vous devez avoir _**WAMP(ou XAMP ou LAMP c'est al meme chose)**_ installé dans votre machine, pour ceux qui ont des difficulté avec WAMP, j'ai mis sur mon [mon google drive](https://drive.google.com/file/d/13b7C29GcodmEt9rrYnQb_7FCnehuzjnP/view?usp=sharing) une version que vous pouvez directement telecharger et installer dans votre machine, j'ai parlé du role de WAMP [ici sur ma page ](https://www.facebook.com/permalink.php?story_fbid=1387106405009155&id=100011294258548).
une fois WAMP installé dans votre machine, lancez le et rassurez vous que vous avez cette icone verte comme en image (si ce n'est pas verte, signalé en commentaire sur facebook on va essayé ensemble de voir pourquoi ce n'est pas vert)
![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/PhpClientEcommerce/Wamp1.png?raw=true)
Une fois qu'on a installé **WAMP** dans sa machine, WAMP crée un repertoire wamp64 sur le disque c par defaut (si vous avez installez sans changer le repertoire de destination), voir image suivante:
![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/PhpClientEcommerce/Wamp2.png?raw=true)
Dans ce repertoire wamp64, il y a un sous repertoire appéllé "**www**", c'est dans ce sous repertoire que generalement on met tous les sites web fait en php que l'on veut faire executer par le serveur web apache dans sa machine, donc chaque fois que vous voulez faire un site en php, il faudra créer un sous repertoire de votre site dans le repertoire www de wamp64 et ainsi il sera accessible à partir du naviageur à l'addresse **http://localhost:[PORT]//<CHEMIN DU REPERTOIRE DANS WWW>**, par defaut [PORT]=80
![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/PhpClientEcommerce/Wamp3.png?raw=true)
Vous devez normalement cloné le repository github du projet dans ce repertoire WWW de wamp comme cela on est sure que les projets php du projets seront gerés par apache sans probleme, l'image suivante c'est le projet qu'on veut lancer, c'est comme cela qu'il se presente sur github
![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/PhpClientEcommerce/ecommerce1.png?raw=true)
Comme vous voyez le projet c'est PhpClientEcommerce, dans l'image suivante, j'ai "cloné" ce projet dans www de mon repertoire wamp, bref dans le clone j'ai tous les projet du projet traçabilité vin.
![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/PhpClientEcommerce/ecommerce2.png?raw=true)
Dans le repertoire PhpClienEcommerce on a ce qu'on voit dans l'image suivante:
![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/PhpClientEcommerce/ecommerce3_bis.png?raw=true)
ouvrez ce repertoire dans VSC comme dans l'image suivante, le fichier config.php contient les parametres de connessions à la BDD qu'on va créer dans un moment, vous pouvez appellé votre BDD comme vous voulez, le mien pour ce site de ecommerce est **itinnovecommerce** , localhost signifit qu'on a mysql qui ecoute dans notre localhost, par defaut l'utilisateur c'est **root **et le mot de pass c'est rien donc pas de mot de pass
![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/PhpClientEcommerce/ecommerce3.png?raw=true)
Allez ensuite sur l'icone de WAMP(vert) et lancer PhpMyadmin comme en image (phpMyadmin c'est l'interface web pour gerer les bases de données mysql)
![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/PhpClientEcommerce/ecommerce4.png?raw=true)
Comme je vous ai dit, par defaut apache le serveur web de WAMP repond à la porte 80 donc on peut l'omettre et c'est pourquoi phpmyadmin repond à **http://localhost/phpmyadmin/**, il n'y a pas de mot de passe donc cliquez sur entré(ou executé)
![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/PhpClientEcommerce/ecommerce5.png?raw=true)
Nous allons à present crée la BDD pour notre site, pour le faire cliqué sur "Nouveaux" comme en image 1, inserrer le nom de la BDD que vous voulez ceer, le mien c'etait itinnovecommerce, et cliquez sur créer.
![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/PhpClientEcommerce/ecommerce6.png?raw=true)
Dans le repertoire du projet, vous avez remarqué qu'il y a un fichier "ecom_db.sql", ce fichier contient en fait tous les tables pour lancer notre ecommerce, donc il faut les importer dans la nouvelle BDD à peine créer, pour cela cliquer sur la BDD, puis allez sur "importer", faire un upload de ce fichier de votre repertoire du projet comme en image
![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/PhpClientEcommerce/ecommerce7.png?raw=true)
Puis en bas au font la cliquez sur "executé"(mon image est en italien)
![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/PhpClientEcommerce/ecommerce8.png?raw=true)
eh voilà la BDD contient toutes tables comme en image
![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/PhpClientEcommerce/ecommerce9.png?raw=true)
pour lancer le site ecriver juste le lien ci **http://localhost/[itinnovdesignecommerce/public/]**, j'ai mis expressement ceci [itinnovdesignecommerce/public/] entre crochet car vous pouvez avoir une chose differente de la mienne en effet, vous devez mettre votre repertoire creer dans wwww y compris le repertoir public ou il y a tous les fichiers du site ecommerce, cehz moi dans ma demo, j'ai crée "itinnovdesignecommerce" dans www et mon projet se trouve dedans, mais si vous avez directement cloné le projet comme j'ai dit dans www de wamp alors votre lien sera comme ceci: **http://localhost/ITInnovDesignWineProject/PhpClientEcommerce/public**
Vous obtenez finalement le beau site template ecommerce
![](https://github.com/Defcoq/ITInnovDesignWineProjectWiki/blob/main/PhpClientEcommerce/ecommerce10.png?raw=true)

voilà tous les projets php suivent generalement la meme logique pour etre lancer.
supposons que vous voulez faire une petite modif pour me bleuffer, allez y, créer une nouvelle branche git, faite votre modif, puis faite la pull request, je melange sur le master...
Bon coding

 
