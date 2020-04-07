Le but de ce TP est d’expérimenter avec Spark pour vous familiariser avec la programmation répartie selon le modèle « Map Reduce ».
Vous serez notés sur une démo et sur le rendu d’un compte-rendu de TP. Vous y indiquerez la démarche que vous avez suivie, les lignes de commande utilisées et les problèmes rencontrés. Le but est que quelqu’un qui prendrait votre suite puisse comprendre ce que vous avez fait et pourquoi vous l’avez fait.
Les étapes du travail à réaliser sont décrites ci-dessous. Allez jusqu’où vous pou- vez.
1. Installation locale

(a) Installez Spark sur votre machine locale ;

(b) choisissez un ou plusieurs jeux de données sur http://data.gouv.fr/, https://opendata.lillemetropole.fr/ ou autre (ex: Twitter) ;

(c) décrivez le problème que vous choisissez de résoudre à partir de ces don- nées ;

(d) exprimez un algorithme de résolution de ce problème ;

(e) codez cet algorithme avec Spark dans le langage de votre choix (Scala, Python ou Java) ;

(f) testez ce programme avec votre installation locale.

2. Parallélisation sur un cluster

(a) créez 4 machines virtuelles sur openstack (http://cloud.univ-lille. fr/) ;

(b) installez un cluster Hadoop avec HDFS et YARN sur ces machines ;

(c) portez votre programme sur le cluster YARN, les données seront stockées sur le système de fichier HDFS ;

(d) comparez les performances des différentes versions de votre programme.
