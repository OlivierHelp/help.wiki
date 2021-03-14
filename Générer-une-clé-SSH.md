[[Au sommaire|Home]] > [[Configuration-système]] > Générer une clé SSH

# Générer les clés privée et publique pour les connections SSH 
<pre>
# login root
# cd /sbin
# mkdir <répertoire clé SSH>
# cd <répertoire clé SSH>
# ssh-keygen -t rsa -b 1024 -f <répertoire clé SSH>/<nom fichier clé privée>
# > Ne pas saisir de passphrase lors de la demande
=> On obtient deux fichiers, le premier est celui de la clé privée, le second est la clé publique, il se nomme <nom fichier clé privée>.pub
</pre>

soit par exemple:

<pre>
# su
# cd /sbin
# mkdir sshkey
# cd sshkey
# ssh-keygen -t rsa -b 1024 -f /sbin/sshkey/id_rsa
=> On obtient deux fichiers: id_rsa (clé privée) et id_rsa.pub (clé publique)
</pre>
