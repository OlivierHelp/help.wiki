[[Au sommaire|Home]] > [[Configuration outils]] > MongoDB

# Installation 
Installation réalisée sur Centos 6.
## Création du fichier repository 
Il faut créer le fichier mongodb.repo dans /etc/yum.repos.d/ . Ce fichier doit contenir:
<pre>
[mongodb]
name=MongoDB Repository
baseurl=http://downloads-distro.mongodb.org/repo/redhat/os/x86_64/
gpgcheck=0
enabled=1
</pre>
## Installation des packages 
Cette opération se fait sous root ou avec sudo
<pre>
# /usr/bin/yum install mongo-10gen mongo-10gen-server
</pre>
# Configuration 
## Autoriser accès autre que localhost 
* Editer le fichier /etc/mongod.conf
* Supprimer le # de la ligne **port**
* Commenter la ligne bind_ip
* Redémarrer mongoDB
## Configurer démarrage automatique 
<pre>
chkconfig mongod on
</pre>
# Quelques commandes pour mongoDB 
## Démarrer 
<pre>
service mongod start
</pre>
## Arrêter ##
<pre>
service mongod stop
</pre>
## Redémarrer 
<pre>
service mongod restart
</pre>
# Installer le driver PHP #
<pre>
# /usr/bin/yum install php-pecl-mongo
</pre>
