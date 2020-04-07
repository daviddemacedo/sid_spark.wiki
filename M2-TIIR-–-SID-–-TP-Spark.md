Le but de ce TP est d’expérimenter avec Spark pour vous familiariser avec la programmation répartie selon le modèle « Map Reduce ».
Vous serez notés sur une démo et sur le rendu d’un compte-rendu de TP. Vous y indiquerez la démarche que vous avez suivie, les lignes de commande utilisées et les problèmes rencontrés. Le but est que quelqu’un qui prendrait votre suite puisse comprendre ce que vous avez fait et pourquoi vous l’avez fait.
Les étapes du travail à réaliser sont décrites ci-dessous. Allez jusqu’où vous pouvez.
1. Installation locale<br>
(a) Installez Spark sur votre machine locale ;<br>
(b) choisissez un ou plusieurs jeux de données sur http://data.gouv.fr/, https://opendata.lillemetropole.fr/ ou autre (ex: Twitter) ;<br>
(c) décrivez le problème que vous choisissez de résoudre à partir de ces don- nées ;<br>
(d) exprimez un algorithme de résolution de ce problème ;<br>
(e) codez cet algorithme avec Spark dans le langage de votre choix (Scala, Python ou Java) ;<br>
(f) testez ce programme avec votre installation locale.<br>

2. Parallélisation sur un cluster<br>
(a) créez 4 machines virtuelles sur openstack (http://cloud.univ-lille. fr/) ;<br>
(b) installez un cluster Hadoop avec HDFS et YARN sur ces machines ;<br>
(c) portez votre programme sur le cluster YARN, les données seront stockées sur le système de fichier HDFS ;<br>
(d) comparez les performances des différentes versions de votre programme.<br>
