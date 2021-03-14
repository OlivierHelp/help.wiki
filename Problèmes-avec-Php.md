[[Au sommaire|Home]] > [[Bugs]] > Php 


# mkdir crée un répertoire avec des droits invalides 
Problème rencontré lorsque Php est utilisé en même temps que SuPhp. Si à l'exécution de la commande suivante dans un fichier php alors que vous n'êtes pas //**root**//:
<pre>
mkdir('test',0755);
</pre>
Les droits du répertoires sont du genre 0744 ou 0700, la solution est d'éditer suphp.conf
<pre>
# cd /usr/local/etc
# vi suphp.conf
</pre>
Pour y remplacer:
<pre>
umask=0033
</pre>
Par:
<pre>
umask=0022
</pre>

# Les fichiers temporaires de session ne s'effacement pas 
Ce problème se rencontre notamment sur les distributions Debian. Par défaut le paramètre "session.gc_probability" dans php.ini est 0.
Il faut le mettre à 1.
Dans Plesk, il faut:
* Aller dans la console d'admin
* Aller dans "Outils & Paramètres"
* Aller dans "Paramètres PHP"
* Clic sur la version PHP utilisée
* Clic sur l'onglet "php.ini"
* Rechercher "session.gc_probability"
* Mettre la valeur à 1
* Clic sur Ok
