[[Au sommaire|Home]] > [[Configuration outils]] > Rsnapshot

# Rsnapshot: la sauvegarde incrémentale 
## Installation 
* Download Rsnapshot
* Extraire les fichiers
<pre>
# su
# cd <rsnapshot directory>
# ./configure --sysconfdir#/etc
# make install
</pre>
## Configuration 
<pre>
# cp /etc/rsnapshot.conf.default /etc/rsnapshot.conf
# vi /etc/rsnapshot.conf
</pre>
Pour vérifier que le fichier de configuration est valide:
<pre>
# /usr/local/bin/rsnapshot configtest
</pre>
## Note (Sur Debian) 
Il faut installer make
<pre>
# apt-get install make
</pre>
