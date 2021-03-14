[[Au sommaire|Home]] > [[Configuration-système]] > Sauvegarder une machine distante par SSH

# La théorie 
Il est supposé que la clé publique a été installée sur la machine distante.
<pre>
# Login root
# cd <repertoire cle privée ssh>
# rsync -avz -e "ssh -i <fichier clé privée>" <nom ou ip machine distante>:<repertoire distant> <repertoire local>
</pre>
# Exemple 
<pre>
# su
# cd /sbin/watch/ssh
# rsync -avz -e "ssh -i id_rsa" nsxxxx.tutu.com:/home/ /backup/home/
</pre>
