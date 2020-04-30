Afin d'effectuer la comparaison de notre programme en mode local contre le mode cluster, nous allons dans un premier temps, lancer notre script en local sur une des machines du cluster (en effet, il nous paraît pas très adéquate de comparer les performances entre le lancement de notre application sur nos pc personnel et le cluster via les instances fournis par l'université. Nos machines personnelles sont bien plus puissantes et l'environnement est totalement différent). 

Pour cela, nous allons lancer la commande suivante : <br>
`spark-submit --master yarn --deploy-mode client --py-files hdfs://master:9000/scripts/incidents_corp.py hdfs://master:9000/scripts/incidents_corp.py`

On obtiens bien le résultat voulu : 
```
+-----------+--------------------+-----+
|Code_postal|             NOM_COM|count|
+-----------+--------------------+-----+
|      75016|PARIS-16E-ARRONDI...| 7584|
|      75116|PARIS-16E-ARRONDI...| 7584|
|      97410|        SAINT-PIERRE| 7428|
|      17000|         LA ROCHELLE| 6525|
|      75012|PARIS-12E-ARRONDI...| 6424|
|      31100|            TOULOUSE| 6323|
|      31400|            TOULOUSE| 6323|
|      31000|            TOULOUSE| 6323|
|      31500|            TOULOUSE| 6323|
|      31200|            TOULOUSE| 6323|
|      31300|            TOULOUSE| 6323|
|      42100|       SAINT-ETIENNE| 6123|
|      97400|         SAINT-DENIS| 5964|
|      30900|               NIMES| 5906|
|      75017|PARIS-17E-ARRONDI...| 5606|
|      75013|PARIS-13E-ARRONDI...| 5136|
|      97490|         SAINT-DENIS| 4970|
|      75018|PARIS-18E-ARRONDI...| 4966|
|      75008|PARIS-8E-ARRONDIS...| 4798|
|      75020|PARIS-20E-ARRONDI...| 4756|
+-----------+--------------------+-----+
```
Et via l'interface web de spark, on peut voir différentes informations intéressantes: <br>
![](https://github.com/daviddemacedo/sid_spark/blob/master/img/spark1.png)
On peut observer que l'application a mit 58s pour s'exécuter. 
En cliquant sur les différents onglets, on obtient le détaille de l'exécution des différentes tâches de notre programme : <br>
![](https://github.com/daviddemacedo/sid_spark/blob/master/img/spark2.png)
![](https://github.com/daviddemacedo/sid_spark/blob/master/img/spark3.png)
![](https://github.com/daviddemacedo/sid_spark/blob/master/img/spark4.png)


Nous allons maintenant exécuter notre application en mode cluster. Pour faire fonctionner notre script sur notre cluster yarn, il est nécessaire au préalable d'effectuer quelques changement à ce dernier: 
```
ubuntu@master:~/script$ cat incidents_corp2.py 
import sys
import os
import pyspark
from functools import reduce
from pyspark.sql import DataFrame 
from pyspark.sql.functions import *
from pyspark.context import SparkContext
from pyspark.sql.session import SparkSession
sc = SparkContext()
spark = SparkSession(sc)


#On importe tous les fichiers caracteristiques*.csv dans le dataframe df
df = spark.read.csv("hdfs://master:9000/jdd/caracteristiques*.csv", header = "true", inferSchema= True, encoding = "ISO-8859-1")

#On importe le fichier caracteristiques2009 dans un dataframe différent car il a un header différent
df2009 = spark.read.csv("hdfs://master:9000/jdd/2009_caracteristiques.csv", header = "true", inferSchema= True, encoding = "ISO-8859-1", sep = '\t')

# On assemble les 2 dataframes
dfs = [df, df2009]
df_complete = reduce(DataFrame.unionAll, dfs)

# On importe le fichier code-postal-code-insee-2015.csv dans la dataframe com
com = spark.read.csv("hdfs://master:9000/jdd/code-postal-code-insee-2015.csv", header = "true", inferSchema= True, encoding = "ISO-8859-1", sep = ";")

# On crée des nouvelles dataframes avec les champs qui nous intéresse
com1 = com.select("INSEE_COM", "Code_postal", "NOM_COM")
df1 = df_complete.select("an", "com", "dep")

#Le champ dep de la DF df1 à un 0 qu'on doit supprimer afin de le faire correspondre avec un champ de la DF com1, on supprime le dernier 0 
df1 = df1.withColumn('dep1', when((expr("substring(dep, 3)") == 0) | (expr("substring(dep, 2)") == 0), expr("substring(dep, 1, length(dep)-1)")).otherwise(col("dep")))
# concat de 2 colonnes : 
df2=df1.select("*", concat(col("dep1"),lit(""),col("com")).alias("code_isee"))

#On crée une DF à partir des DF df2 & com1 
dfcom = df2.join(com1, df2.code_isee == com1.INSEE_COM, 'inner')

# On groupe les données selon la problématique
final = dfcom.groupBy("Code_postal", "NOM_COM").count().sort("count",ascending=False)
final.show()
```

Nous enlevons le paramètre `local` de  `SparkContext` afin de permettre l'exécution de notre script en cluster. Cette ligne permet d'instancier un objet de typeSparkContext, qui gère les propriétés globales de notre application. 
Et enfin, nous indiquons le chemin des jeux de données dans notre cluster hadoop, par exemple : `hdfs://master:9000/jdd/2009_ca....`

Pour exécuter l'application en mode cluster, nous utilisons la commande : <br>
`spark-submit --master yarn --deploy-mode cluster --py-files hdfs://master:9000/scripts/incidents_corp2.py hdfs://master:9000/scripts/incidents_corp2.py`

On peut voir dans les lois d'exécution de l'application que cette dernière s'est exécutée avec succès : 
```
2020-04-30 23:08:14,924 INFO yarn.Client: Application report for application_1588085365280_0024 (state: FINISHED)
2020-04-30 23:08:14,929 INFO yarn.Client: 
	 client token: N/A
	 diagnostics: N/A
	 ApplicationMaster host: slave4
	 ApplicationMaster RPC port: 33039
	 queue: default
	 start time: 1588280816537
	 final status: **SUCCEEDED**
	 tracking URL: http://master:8088/proxy/application_1588085365280_0024/
	 user: ubuntu
2020-04-30 23:08:14,986 INFO util.ShutdownHookManager: Shutdown hook called
```

L'interface web de spark nous montre : 
![](https://github.com/daviddemacedo/sid_spark/blob/master/img/sparkcluster1.png)
![](https://github.com/daviddemacedo/sid_spark/blob/master/img/sparkcluster2.png)
![](https://github.com/daviddemacedo/sid_spark/blob/master/img/sparkcluster3.png)
![](https://github.com/daviddemacedo/sid_spark/blob/master/img/sparkcluster4.png)




