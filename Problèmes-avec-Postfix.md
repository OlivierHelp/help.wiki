[[Au sommaire|Home]] > [[Bugs]] > Postfix

# Les mails arrivent sur l'adresse root@stock.ovh 
Problème avec les installations Plesk par OVH. Il faut changer myhostname dans la configuration de Postfix
<pre>
cd /etc/postfix
vi main.cf
</pre>
Remplacer stock.ovh par le nom du serveur sur la ligne myhostname. Il faut également modifier le fichier mailname dans /etc.
<pre>
cd /etc
vi mailname
</pre>
On recharge la configuration.
<pre>
postfix reload
postfix stop
postfix start
</pre>
 
