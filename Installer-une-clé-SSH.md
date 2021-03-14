[[Au sommaire|Home]] > [[Configuration-système]] > Installer une clé public SSH

<pre>
# login root
# cd /root/.ssh
# cp authorized_keys authorized_keys.sav
# cp <fichier clé publique> .
# cat <fichier clé publique> >> authorized_keys
# rm <fichier clé publique>
</pre>
