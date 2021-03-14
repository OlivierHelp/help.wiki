[[Au sommaire|Home]] > [[Configuration-système]] > Plesk > Configuration optionnelle

# Permettre phpMyAdmin sans passer par le panel Plesk 
* Se connecter au panel Plesk
* Aller dans Extensions
* Rechercher l'extension "Panel.ini Editor"
* L'installer
* Lancer l'extension
* Clic sur l'onglet "Editor"
* Ajouter les lignes suivantes:
<pre>
[databaseManagement]
features.phpMyAdmin.loginForm.enabled = on
</pre>
* Clic Save
=&gt; Maintenant, il est possible d'accéder à phpMyAdmin selon l'url modèle suivante:
<pre>
https://<Plesk-server-host-name-or-IP>:8443/phpmyadmin
</pre>
