[[Au sommaire|Home]] > [[Configuration-système]] > Se connecter sur une machine distante en SSH

# La théorie 
Cela suppose que la clé publique a été installée sur la machine distante. Et que sur la machine servant à la connexion, il y a la clé privée correspondante à la clé publique.
<pre> 
# Login root
# Aller dans le répertoire de la clé privée
# ssh <nom ou ip de la machine> -i <nom du fichier de la clé privé>
</pre>

# Un exemple 
<pre>
# su
# cd /sbin/sshkey
# ssh nsxxxxx.tutu.com -i id_rsa
</pre>

# Un exemple de script 
Voici un exemple de script sh qui prend en paramètre le nom de la machine
<pre>
if [ $1 ]
then
/usr/bin/ssh $1 -i /sbin/watch/ssh/id_rsa
fi
</pre>
