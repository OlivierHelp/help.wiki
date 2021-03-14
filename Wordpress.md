[[Au sommaire|Home]] > [[Configuration outils]] > Wordpress

# HTTPS 
Ajouter dans le .htaccess
<pre>
RewriteEngine On
RewriteCond %{SERVER_PORT} 80
RewriteRule ^(.*)$ https://<your domaine>/$1 [R=301,L]
</pre>

# Support des Permalinks
* Ajouter dans le .htaccess
<pre>
# BEGIN WordPress
RewriteEngine On
RewriteBase /
RewriteRule ^index\.php$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.php [L]
# END WordPress
</pre>
* Dans le menu de gauche, choisir "Settings" ou "Paramétrages"
* Clic sur "Permalinks"
* Choisir "post name"
* Clic sur "Enregsitrer"
