Vous trouverez sur cette page, un guide afin d'installer une architecture Hadoop sous ubuntu avec 6 Instances. 

##  Installing Java 

Hadoop nécessite l'installation de Java, et Ubuntu avec l'installation minimale n'a pas Java par défaut. Vous pouvez vérifier cela avec la commande :
```
java -version

Command 'java' not found, but can be installed with:

sudo apt install default-jre            
sudo apt install openjdk-11-jre-headless
sudo apt install openjdk-8-jre-headless 
```

Nous allons ignorer ces suggestions et installer Java d'une manière différente.<br>
Hadoop fonctionne sans problème avec Java 8, mais peut rencontrer des bogues avec les versions plus récentes de Java. Nous allons donc installer Java 8 spécifiquement. Pour gérer plusieurs versions de Java, nous allons installer l'utilitaire [sdkman](https://sdkman.io/install) (au préalable, l'installation de zip & unzip est nécessaire) :<br>
`sudo apt install zip unzip -y`

On peut maintenant installer sdkman :<br>
`curl -s "https://get.sdkman.io" | bash`

Lors de l'installation de ces différents programmes, le message suivant est apparu : 
```
sudo: unable to resolve host master
```
Notre instance s'appelle master, mais il n'est pas possible de résoudre de nom d'host : 
```
ubuntu@master:~$ ping master
ping: master: Name or service not known
```

Cela va nous poser problème lors de la suite de l'installation. Pour résoudre ce problème, il suffit d'éditer le fichier `/etc/hosts` et d'y ajouter les informations suivantes `127.0.1.1 master`.
```
ubuntu@master:~$ cat /etc/hosts
127.0.0.1 localhost
127.0.1.1 master
```
Le ping fonctionnera part la suite : 
```
ubuntu@master:~$ ping master
PING master (127.0.1.1) 56(84) bytes of data.
64 bytes from master (127.0.1.1): icmp_seq=1 ttl=64 time=0.031 ms
64 bytes from master (127.0.1.1): icmp_seq=2 ttl=64 time=0.050 ms
```
